# SmartDesk AI

A first-line IT and HR help desk agent for employees. SmartDesk answers common questions from a company knowledge base, opens a support ticket when it can't answer, and lets employees check the status of tickets they've raised.

> **Status:** PRD v1.4.1 in review ([docs/PRD.md](docs/PRD.md)). No application code yet.

## What it will do

- **Answer from the knowledge base.** Hybrid retrieval (dense + sparse, fused and re-ranked) over IT, HR, onboarding and payroll documents. Answers are grounded and cite their sources.
- **Escalate when unsure.** If the knowledge base doesn't cover a question, the agent offers to raise a ticket, gathers the details and asks the employee to confirm before creating it.
- **Check ticket status.** Looks up an employee's tickets by email and reports status and updates.
- **Specialist agents.** A supervisor routes each request to IT, HR or ticketing specialist agents.
- **Agent visualization.** A live view that shows which agent is working, which tools it calls and which documents it retrieved.
- **Sign-in and roles.** Sign up with Google or email. Each account (employee, support agent or reviewer) has a role: admin, unlimited or limited. Accounts with the limited role get a set number of queries per rolling 24 hours.
- **Safety guardrails.** Self-hosted classifiers screen messages, retrieved text and answers for prompt injection, hate, violence and self-harm. Distress gets a supportive reply with crisis resources, not a refusal.
- **Evaluation and monitoring.** Labelled question sets run against the deployed app through an evaluation API, on demand and nightly, to catch regressions and outages.
- **Admin panel.** Manage the LLM connection (endpoint, model, key), users, roles, query limits and other runtime settings without editing code.

## Architecture

SmartDesk is a stateless web app on **Vercel**, open to the internet behind sign-in. Its data and sign-in live in **Supabase**, tickets go to **Jira Cloud**, and all the AI work (the language model, the search index and the embedding models) runs on **self-hosted infrastructure in a private home lab**. Nothing in the home lab is exposed directly to the internet.

```mermaid
flowchart LR
    U[Browser<br/>chat, Agent View, admin panel]

    subgraph Vercel [Vercel: FastAPI app]
        G[Sign-in, role, quota<br/>and safety checks]
        S{Supervisor}
        A[IT, HR and Ticket agents]
        R[Hybrid retriever and<br/>confidence gate]
    end

    subgraph Hosted [Hosted services]
        DB[(Supabase<br/>Postgres + Auth)]
        J[(Jira Cloud<br/>tickets)]
    end

    subgraph Lab [Private home lab]
        P[Reverse proxy + VPN<br/>API key on every route]
        L[LiteLLM<br/>Qwen 4 35B]
        Q[(Qdrant<br/>dense + sparse index)]
        E[Infinity<br/>embeddings + re-ranker]
    end

    U <-- HTTPS, SSE --> G --> S --> A --> R
    G & A -.-> DB
    A --> J
    S & A & R --> P
    P --> L & Q & E
```

### Components

| Layer | What it is | What it does |
|---|---|---|
| Web app | **FastAPI** on Vercel's Python runtime, with a plain HTML/JS front end | Chat, the Agent View and the admin panel. Answers and agent steps stream to the browser over server-sent events. |
| Agents | **LangGraph** supervisor with IT, HR and Ticket agents | The supervisor routes each message; specialists answer from the knowledge base or handle tickets. Ticket creation always waits for the user's explicit yes. |
| Language model | **Qwen 4 35B (Q4)**, self-hosted behind a **LiteLLM** proxy | Routing, answers and tool calls, over an OpenAI-compatible API. SmartDesk has its own key with a capped share of the shared model pool. |
| Search index | **Qdrant**, self-hosted | Stores each knowledge base chunk as a dense vector and a sparse (BM25) vector, and fuses the two result lists in one query. |
| Embeddings and re-ranker | **Infinity**, self-hosted, CPU | Turns text into dense vectors and re-scores the top results with a cross-encoder. |
| Safety | Small self-hosted classifiers | Screen messages, retrieved text and answers for prompt injection, hate, violence and self-harm before and after the agents run. |
| Data and sign-in | **Supabase** (Postgres and Auth) | Accounts, roles and query counts; sessions, settings, traces and evaluation results. Google or email sign-in. |
| Tickets | **Jira Cloud** | Tickets in a dedicated project, created by a least-privilege bot account. A local SQLite tracker is used for offline development. |

### Agent routing

Every message passes the account checks and safety screening, then the supervisor hands it to one specialist. Safety screening runs alongside the supervisor's routing call, so it adds little delay.

```mermaid
flowchart TD
    M[User message] --> C{Signed in, role and<br/>daily allowance OK?}
    C -- no --> X[Polite refusal, no LLM call]
    C -- yes --> SAFE{Safety screening}
    SAFE -- flagged --> F[Fixed reply<br/>self-harm gets crisis resources]
    SAFE -- passed --> SUP{Supervisor<br/>classifies the request}
    SUP -- IT question --> IT[IT agent]
    SUP -- HR question --> HR[HR agent]
    SUP -- new ticket or status --> TK[Ticket agent]
    SUP -- small talk or out of scope --> SM[Brief reply, no retrieval]
    IT --> KB[Knowledge base search]
    HR --> KB
    KB --> GATE{Enough to answer?}
    GATE -- yes --> ANS[Answer with citations]
    GATE -- no --> OFFER[Offer a ticket]
    OFFER -- user accepts --> TK
    TK -- new ticket --> DRAFT[Draft the ticket]
    DRAFT --> CONF{User confirms?}
    CONF -- yes --> JIRA[(Ticket created in Jira)]
    CONF -- no or edit --> DRAFT
    TK -- status --> STATUS[Look up the user's tickets<br/>by signed-in email]
```

### Retrieval flow

Dense search finds passages with the same meaning; sparse (BM25) search finds exact terms such as product names and form numbers. Qdrant runs both and fuses them in a single query, and a cross-encoder re-ranks what's left.

```mermaid
flowchart LR
    Q[Question] --> EMB[Embed the question<br/>768-dim dense vector]
    Q --> BM[BM25 sparse<br/>query vector]
    subgraph QD [Qdrant: one hybrid query, filtered to IT or HR]
        D[Dense search<br/>top 20]
        S[Sparse search<br/>top 20]
        RRF[Reciprocal rank fusion<br/>k = 60]
    end
    EMB --> D
    BM --> S
    D --> RRF
    S --> RRF
    RRF --> RR[Cross-encoder re-rank]
    RR --> TOP[Keep the best 4]
    TOP --> G{Confidence gate}
    G -- passes --> A[Answer with citations]
    G -- no chunks, low score<br/>or judged insufficient --> E[Offer a ticket]
```

### How a question is answered

1. The browser sends the message to the app, which checks the user's session, role and daily allowance.
2. Safety screening runs alongside the supervisor's routing step. A flagged message stops here with a fixed reply.
3. The IT or HR agent searches the knowledge base: the question is embedded, Qdrant runs dense and sparse search and fuses the results, and the re-ranker keeps the best few.
4. The confidence gate decides whether there's enough to answer. If there is, the agent answers with citations. If not, it offers to raise a ticket, which is created in Jira only after the user confirms.
5. Every step streams to the Agent View as it happens.

### Security boundary

- Everything needs sign-in, and every request is checked on the server for role and limits.
- The home-lab services are reached only through one reverse proxy and a VPN. Each route needs two keys: one checked by the proxy and one by the service itself. Only the endpoints SmartDesk uses are allowed through; admin endpoints are never exposed.
- Keys stay on the server. In production they are Vercel environment variables; locally they go in a `.env` file, which is never committed. See [.env.example](.env.example).
- Because the model, index and embeddings all run in the home lab, an outage there pauses answers but not the rest of the app: sign-in, history and the admin panel still load.

## Repository layout

```
docs/          Product requirements and design notes
```

More will be added as the build starts.
