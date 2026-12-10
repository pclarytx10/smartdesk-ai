# SmartDesk AI — Product Requirements Document

| | |
|---|---|
| **Status** | v1.0, approved 2026-12-10 |
| **Owner** | Patrick Clary |
| **Last updated** | 2026-12-10 |
| **Context** | Week 10 capstone, Applied Agentic AI program (IT and HR help desk agent) |

---

## 1. Summary

SmartDesk AI is a first-line help desk for employees' IT and HR questions. An employee chats with it in a browser. It answers from a curated company knowledge base when it can, opens a ticket on an external tracker when it can't, and reports the status of tickets the employee has already raised.

On top of the capstone's core requirements, this build has three goals of its own:

1. **Hybrid retrieval with measured gains.** Dense and sparse search, fused and re-ranked, with an evaluation that shows hybrid beating either method alone.
2. **A visible multi-agent system.** A supervisor and specialist agents, plus a live **Agent View** that shows which agent is working, what it called and what it retrieved.
3. **Runs on a self-hosted model.** The LLM is **Qwen 4 35B (Q4 quantization)** behind the user's LiteLLM proxy. Its connection settings can be managed from an **admin panel**.

## 2. Problem

IT and HR teams spend much of their time answering repeat questions (password resets, VPN setup, leave balances, reimbursements, payday) whose answers are already documented. Employees raise tickets because finding the right document is harder than asking. When a ticket is raised, the person who picks it up often has to ask the same clarifying questions again.

SmartDesk sits between the employee and the support team. It resolves what the documentation covers. Everything else it hands off as a ticket with enough context that nobody has to ask again.

## 3. Users

| User | Needs |
|---|---|
| **Employee** | Quick, correct answers. A painless way to raise a ticket. A way to check on it later. |
| **Support agent (IT or HR)** | Tickets that arrive with a clear title, description, category, priority and the employee's email. |
| **Administrator** | Configure the LLM connection, retrieval thresholds and ticket backend. Re-index the knowledge base. See whether everything is healthy. |
| **Reviewer / demo audience** | See *how* the system reached an answer: which agent, which tools, which documents. |

## 4. Goals and non-goals

### Goals
- G1. Answer knowledge-base questions accurately, with citations and without hallucinating.
- G2. Reliably detect questions the knowledge base doesn't cover and offer a ticket instead.
- G3. Create tickets only after collecting the required fields and getting explicit confirmation.
- G4. Retrieve ticket status by email, including when an employee has several tickets or none.
- G5. Route each request to the right specialist agent (IT, HR, ticketing) and keep context across turns.
- G6. Make the agents' work observable in real time (Agent View).
- G7. Let an admin change the LLM and runtime settings without editing code or restarting by hand.
- G8. Show with numbers that hybrid retrieval outperforms dense-only and sparse-only retrieval.

### Non-goals (v1)
- Employee login or SSO. Employees are identified by the email they give in the conversation.
- Acting on systems directly (actually resetting a password, approving leave).
- Multi-tenant or internet-facing deployment. v1 runs locally or on the home lab LAN.
- Voice, or languages other than English.
- Fine-tuning the model.

## 5. Scope at a glance

| Capability | Capstone weight | In v1 |
|---|---|---|
| Knowledge base and RAG pipeline | 25 | ✅ |
| Ticket creation (write) | 20 | ✅ |
| Ticket status (read) | 15 | ✅ |
| Orchestration and routing | 15 | ✅ |
| Code quality and documentation | 15 | ✅ |
| Error handling and robustness | 10 | ✅ |
| Bonus: hybrid search with a re-ranker | + | ✅ |
| Bonus: IT and HR specialist sub-agents | + | ✅ |
| Bonus: evaluation pipeline | + | ✅ |
| Bonus: user-facing web app | + | ✅ (chat, Agent View, admin) |
| Bonus: caching | + | Stretch |
| Bonus: cross-session memory | + | Stretch |

---

## 6. Functional requirements

Priorities: **P0** must ship · **P1** should ship · **P2** stretch.

### 6.1 Knowledge base (KB)

| ID | Requirement | Pri |
|---|---|---|
| KB-1 | A knowledge base for one fictional company, covering four domains: **IT support**, **HR policy**, **onboarding**, **payroll and compensation**. | P0 |
| KB-2 | At least **50 entries** (target 80–120 chunks) across the domains. They mix simple facts ("how many sick days?"), procedures ("how do I set up MFA?") and policy interpretation ("can I carry over unused leave?"). | P0 |
| KB-3 | **Deliberate gaps:** a documented list of topics that are intentionally missing (e.g. monitor flickering, office parking, printer jams). They're used to test escalation. | P0 |
| KB-4 | Source documents are stored in the repo as Markdown, one file per policy area, with front matter for `domain`, `title`, `doc_id` and `last_reviewed`. | P0 |
| KB-5 | An **evaluation set** of 40 or more labelled questions, each with its relevant `doc_id`s and a reference answer, plus 10 or more questions about the gap topics. Evaluation questions must **not** appear word for word in the indexed text, to avoid leakage. | P0 |
| KB-6 | Content mixes synthetic company policies with adapted public datasets (e.g. an HR policy Q&A dataset on Hugging Face), rewritten for the fictional company. | P1 |

### 6.2 Retrieval

| ID | Requirement | Pri |
|---|---|---|
| RET-1 | **Chunking:** split Markdown by heading. Target about 300–500 tokens per chunk with a small overlap, and keep the section heading and document title in each chunk. The README must justify this choice. | P0 |
| RET-2 | **Dense retrieval** with a local embedding model. | P0 |
| RET-3 | **Sparse retrieval** (BM25 or SPLADE) for exact terms such as product names, form numbers and policy codes. | P0 |
| RET-4 | **Fusion** of the two result lists with Reciprocal Rank Fusion (k = 60). Each result records where it came from: dense, sparse or both. | P0 |
| RET-5 | A **cross-encoder re-ranker** re-scores the fused top N (default 20) and keeps the top K (default 4). | P0 |
| RET-6 | Metadata filter by `domain`, so the IT agent searches IT and onboarding content and the HR agent searches HR, onboarding and payroll content. | P1 |
| RET-7 | An **ingest command** that rebuilds the index from `kb/`. It can also be triggered from the admin panel. | P0 |
| RET-8 | The retrieval mode (dense, sparse, hybrid, or hybrid with re-ranking) can be switched at runtime, for evaluation and demos. | P1 |

### 6.3 Answering and escalation

| ID | Requirement | Pri |
|---|---|---|
| ANS-1 | Answers use only the retrieved context, cite the `doc_id`s or titles used, and never invent policy details. | P0 |
| ANS-2 | **Confidence gate**, applied in this order: (a) no chunks returned → unanswerable; (b) top re-ranker score below a configurable threshold → unanswerable; (c) the LLM judges the context insufficient and says so in a structured field → unanswerable. The threshold is tuned on the evaluation set. | P0 |
| ANS-3 | When a question is unanswerable, the agent says so plainly and **offers** a ticket. It doesn't create one without being asked. | P0 |
| ANS-4 | Greetings, small talk and thanks get brief, friendly replies without retrieval. | P0 |
| ANS-5 | Out-of-scope requests (e.g. "write me a poem", "what's the weather") are politely declined, with a reminder of what SmartDesk can help with. | P0 |
| ANS-6 | Tone is professional, concise and empathetic. | P0 |

### 6.4 Ticket creation (write)

| ID | Requirement | Pri |
|---|---|---|
| TKT-1 | Collect before creating: **employee email** (required, format-validated), **summary** (required, one line), **description** (required; the agent drafts it from the conversation and the employee can add to it), **category** (IT or HR, inferred), **priority** (Low, Medium, High or Critical; inferred, the employee can change it). | P0 |
| TKT-2 | **Human-in-the-loop:** show the full ticket and ask for explicit confirmation. Only an explicit yes creates the ticket. A no or an edit loops back. | P0 |
| TKT-3 | After creation, reply with the ticket ID and a link. | P0 |
| TKT-4 | Ticketing goes through an **adapter interface** with two implementations: **Jira Cloud** (REST API) and a **local SQLite tracker** for offline development and tests. The admin chooses which one is active. Category maps to a Jira label (`it` / `hr`); priority maps to Jira priority. Status checks read the Jira status and the latest comment. | P0 |
| TKT-5 | Keep a local email → ticket ID index if the tracker can't search by email. | P1 |
| TKT-6 | Don't ask again for an email already given in the session. | P0 |

### 6.5 Ticket status (read)

| ID | Requirement | Pri |
|---|---|---|
| STS-1 | Find the employee's tickets by email, asking for the email only if it isn't known yet. | P0 |
| STS-2 | One ticket: show status (Open, In Progress, Resolved or Closed), last updated, and the latest comment from support. | P0 |
| STS-3 | Several tickets: list them briefly (ID, summary, status) and let the employee choose one for details. The choice can be made by ID, by number in the list, or by description ("the VPN one"). | P0 |
| STS-4 | No tickets: say so clearly and offer to create one. | P0 |
| STS-5 | A seed script that pre-populates sample tickets with comments for demos. | P0 |

### 6.6 Orchestration and agents

| ID | Requirement | Pri |
|---|---|---|
| ORC-1 | A **supervisor** classifies each turn into one of: `it_question`, `hr_question`, `create_ticket`, `ticket_status`, `smalltalk`, `out_of_scope`. It returns structured output and routes accordingly. | P0 |
| ORC-2 | Specialist agents: **IT agent** and **HR agent** (each has its own prompt and filtered retrieval tool), and a **Ticket agent** (handles creation and status, and owns the confirmation step). | P0 |
| ORC-3 | Handoff: when a specialist decides a question is unanswerable and the employee accepts a ticket, control passes to the Ticket agent along with the conversation summary and inferred category. | P0 |
| ORC-4 | Session state lives in a checkpointer keyed by session ID: messages, known email, pending ticket draft, last ticket list. | P0 |
| ORC-5 | Ambiguous requests ("it's broken") get a clarifying question, not a guess. | P0 |
| ORC-6 | Mixed requests ("what's the leave policy, and is my laptop ticket done?") are handled across both agents within one reply. | P1 |
| ORC-7 | Every agent loop has an iteration cap (default 5) and a graceful fallback message. | P0 |
| ORC-8 | Cross-session memory (e.g. remembering the employee's email on a return visit, with their consent). | P2 |

The planned framework is **LangGraph**, matching the course material. Its event stream also feeds the Agent View directly.

### 6.7 Agent View (visualization)

The goal is to *see* the AI working: which agent is active, what it decided, which tools it called and what came back.

| ID | Requirement | Pri |
|---|---|---|
| VIZ-1 | An **agent graph** beside the chat: nodes for Supervisor, IT agent, HR agent, Ticket agent and the tools (KB search, create ticket, ticket lookup), with edges for the possible routes. | P0 |
| VIZ-2 | **Live highlighting** while a turn runs: the active node lights up, the edge just taken animates, and finished nodes show a check mark, all as events stream from the server. | P0 |
| VIZ-3 | A **trace timeline** for each turn: one row per step (routing decision with its label, tool call with arguments, tool result, confidence-gate outcome, final answer), each with its latency. | P0 |
| VIZ-4 | A **retrieval inspector** for each KB search: the chunks returned, with source tag (dense / sparse / both), dense rank, sparse rank, RRF score, re-ranker score, and which chunks passed the threshold. | P0 |
| VIZ-5 | Token counts per step and per turn, where the LLM server reports them. | P1 |
| VIZ-6 | **Replay:** pick an earlier turn and step through its trace again. | P1 |
| VIZ-7 | The Agent View can be collapsed, so the chat also works as a plain employee-facing interface. | P0 |
| VIZ-8 | Updates use server-sent events or a WebSocket. The UI must not poll. | P0 |

### 6.8 Admin panel

| ID | Requirement | Pri |
|---|---|---|
| ADM-1 | **LLM connection:** base URL, model name and API key. Supports multiple named profiles (e.g. "Local Qwen", "Fallback") and lets the admin choose the active one. | P0 |
| ADM-2 | **Test connection** button: sends a short prompt and a tool-call check, then shows latency, the model ID the server reports, and whether tool calling or structured output works. | P0 |
| ADM-3 | **Secrets handling:** the key is write-only in the UI. It shows masked (`••••last4`) and is never sent back to the browser. The app never writes to `.env`; it only supplies starting values. Edits made in the panel are saved to a git-ignored SQLite settings store (`data/settings.db`). Secret values in it are encrypted (Fernet) with `SETTINGS_ENCRYPTION_KEY` from `.env`. **Precedence:** a value saved in the store overrides `.env`. "Reset to .env" removes the override. The panel shows which source each value comes from. If the encryption key is missing or wrong, the app starts with `.env` values and flags the problem on the health page. | P0 |
| ADM-4 | **Runtime settings:** retrieval mode, top-K, re-rank N, confidence threshold, temperature, max agent iterations. Changes take effect on the next turn without a restart. | P0 |
| ADM-5 | **Ticket backend:** choose local SQLite or the real tracker, enter its credentials (same secrets handling as ADM-3), and test the connection. | P0 |
| ADM-6 | **Knowledge base:** document and chunk counts, last-indexed time, and a "Re-index now" button with progress. | P1 |
| ADM-7 | **Health:** status of the LLM, embedding model, vector index and ticket backend. | P1 |
| ADM-8 | The admin panel is protected by an admin password set in `.env`. It's separate from the employee chat. | P0 |
| ADM-9 | **Audit log:** changes to settings are recorded (who, when, what changed; secret values are never logged). | P2 |

---

## 7. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Grounding:** 0 fabricated policy facts on the evaluation set. Faithfulness ≥ 0.85. |
| NFR-2 | **Latency** on the local model: first token within about 3 s and a full KB answer within about 15 s at p50. Routing must not add more than one extra LLM call per turn. *(Targets to confirm against the real hardware.)* |
| NFR-3 | **Resilience:** LLM calls retry with exponential backoff (3 attempts). If the tracker is unreachable, the agent says so politely, keeps the ticket draft and suggests trying again. Nothing crashes the chat. |
| NFR-4 | **Secrets:** no secrets in code or git. `.env` and the settings store are git-ignored, and `.env.example` documents every variable. |
| NFR-5 | **Local-first:** with the SQLite tracker everything runs on the LAN. Embeddings and the re-ranker run locally, with no paid API calls. |
| NFR-6 | **Model robustness:** a quantized local model may produce invalid tool calls or JSON. Structured outputs are validated, invalid ones get one repair retry, and then the agent falls back safely (routes to a clarifying question; never creates a ticket). |
| NFR-7 | **Code quality:** modular packages (`agents/`, `retrieval/`, `tickets/`, `api/`, `ui/`, `admin/`), type hints, lint-clean, unit tests for tools and routing, at least one end-to-end test per main flow using a fake LLM. |
| NFR-8 | **Setup:** clone → `uv sync` → copy `.env` → `make ingest` → `make run` in under 10 minutes on a fresh machine. |

## 8. Proposed architecture

```mermaid
flowchart LR
    subgraph Browser
        CHAT[Chat]
        VIEW[Agent View]
        ADMIN[Admin panel]
    end
    subgraph Server [FastAPI server]
        API[Chat API + SSE stream]
        ADMAPI[Admin API]
        SUP{Supervisor}
        IT[IT agent]
        HR[HR agent]
        TK[Ticket agent]
        GATE[Confidence gate]
        RET[Hybrid retriever<br/>dense + sparse → RRF → re-rank]
        SET[(Settings store)]
        CKPT[(Session checkpointer)]
    end
    LLM[(LiteLLM proxy<br/>Qwen 4 35B Q4)]
    IDX[(Vector index)]
    TRK[(Ticket tracker<br/>Jira Cloud or SQLite)]

    CHAT --> API --> SUP
    SUP --> IT & HR & TK
    IT & HR --> RET --> IDX
    IT & HR --> GATE
    GATE -- unanswerable --> TK
    TK --> TRK
    SUP & IT & HR & TK -.-> LLM
    API -. events .-> VIEW
    ADMIN --> ADMAPI --> SET
    SET -.-> SUP & RET & TK
    SUP -.-> CKPT
```

**Stack** (see the decisions in section 12):

| Layer | Choice | Why |
|---|---|---|
| Orchestration | LangGraph | Course standard. Checkpointer, interrupts for the confirmation step, and an event stream for the Agent View. |
| LLM client | OpenAI-compatible client pointed at LiteLLM | Works with any model the proxy serves. |
| Embeddings and sparse | FastEmbed (BGE-small dense; BM25 or SPLADE sparse) | Runs on CPU locally, no API costs. |
| Re-ranker | FastEmbed cross-encoder (MiniLM ms-marco) | Small and runs on CPU. |
| Vector store | Qdrant (local or embedded mode) with named dense and sparse vectors | Course standard. Hybrid queries and metadata filters are built in. |
| API and UI | FastAPI + SSE, plain HTML/JS with an SVG agent graph | No build step. Full control over the visualization. |
| Settings and local tickets | SQLite | Zero setup. Git-ignored. |
| Evaluation | Custom retrieval metrics + Ragas or DeepEval, with the local model as judge | Bonus marks. Same evaluation set throughout. |

## 9. Key user flows

1. **Answered from the KB.** "How do I set up MFA?" → Supervisor routes to the IT agent → KB search (hybrid) → gate passes → grounded answer with citations. The Agent View shows Supervisor → IT agent → KB search → answer, and the retrieval inspector lists the chunks.
2. **Escalated to a ticket.** "My monitor keeps flickering." → IT agent → KB search → gate fails (low re-ranker score) → "I don't have a guide for that; shall I open an IT ticket?" → yes → Ticket agent asks for email → drafts the ticket → shows it for confirmation → yes → creates it → "Ticket IT-0042 created: [link]".
3. **Status, several tickets.** "Any update on my tickets?" → Ticket agent uses the email already known in the session → lists 3 tickets → "the VPN one" → shows status and the latest comment.
4. **Admin switches model.** The admin opens the panel → adds a profile → Test connection → makes it active → the next chat turn uses the new model, and the Agent View shows its name.

## 10. Evaluation plan and success metrics

| Metric | Target |
|---|---|
| Retrieval Hit Rate@4 (hybrid + re-rank) | ≥ 0.90 |
| MRR, hybrid vs best single method | Hybrid higher, reported for dense-only, sparse-only, hybrid and hybrid + re-rank |
| Escalation accuracy on gap-topic questions | ≥ 90% escalated |
| False escalation on answerable questions | ≤ 10% |
| Faithfulness (LLM judge) | ≥ 0.85 |
| Routing accuracy on a labelled intent set (30+) | ≥ 90% |
| Ticket flow: tickets created without confirmation | 0 |

Results are written to `eval/results/` and summarized in the README with a comparison table.

## 11. Milestones

| # | Milestone | Done when |
|---|---|---|
| M0 | Repo, PRD approved, environment and `.env` working against LiteLLM | Test-connection script passes |
| M1 | Knowledge base and evaluation set written | 50+ entries, gap list, 40+ labelled questions |
| M2 | Hybrid retrieval and its evaluation | Metrics table comparing all 4 modes |
| M3 | Single agent: RAG with confidence gate, in the CLI | Flow 1 and the escalation offer work |
| M4 | Ticket adapter (SQLite, then Jira Cloud) with HITL | Flows 2 and 3 work end to end |
| M5 | Supervisor with IT, HR and Ticket agents | Routing evaluation ≥ 90% |
| M6 | Web chat and Agent View | Live graph, timeline and retrieval inspector |
| M7 | Admin panel | Profiles, test connection, runtime settings, re-index |
| M8 | Hardening, generation evaluation, README, diagram, demo recording | Submission checklist complete |

## 12. Decisions

All decided 2026-12-10.

| # | Topic | Decision |
|---|---|---|
| D1 | LLM | **Qwen 4 35B Q4** on the LiteLLM proxy (OpenAI-compatible). The proxy's model-group name goes in `LLM_MODEL` in `.env`; nothing is hard-coded. |
| D2 | Ticket tracker | **Jira Cloud** through its REST API, authenticated with an API token from `.env`. A local SQLite tracker is kept for offline development and tests. |
| D3 | Jira setup | A new project with key **`SD`**. The employee's email goes in the ticket description and in a local email → ticket index (TKT-5), so no custom field is needed. Category maps to a label (`it` / `hr`). |
| D4 | Embeddings | Run **locally with FastEmbed** (dense, sparse and the re-ranker). No embedding calls go through LiteLLM. |
| D5 | Admin settings | **Separate store.** `.env` supplies starting values and is never written by the app. Admin edits go to a git-ignored SQLite store with encrypted secrets, and they override `.env` (ADM-3). |
| D6 | Fictional company | **Northwind Labs**, 400 employees, US-based. Detailed policy values (leave days, payday and so on) are set while writing the KB in M1. |
| D7 | Agent View access | Every user can see it. A **toggle** in the chat UI starts **on** (for demos). |
| D8 | Hosting | **Laptop** for development. Deploying to the home lab next to LiteLLM is a stretch goal. |
| D9 | Python | **Python 3.12**, installed and managed with `uv`. |

**Still to verify, in M0:** whether Qwen 4 35B Q4 supports native tool calling and JSON mode through the proxy. The "Test connection" check (ADM-2) detects this. If they aren't supported, the agents fall back to prompt-based structured output (NFR-6).

## 13. Risks

| Risk | Mitigation |
|---|---|
| A quantized local model makes unreliable tool calls or JSON | Validation and a repair retry (NFR-6). Keep each agent's tool list small. Test the model in M0. |
| Local inference latency makes the multi-agent hops feel slow | A single routing call. Stream tokens. Answer greetings and small talk without the LLM where possible. |
| The confidence threshold is badly tuned (too many or too few escalations) | Tune it on the labelled evaluation set, including gap topics. Expose it in the admin panel. |
| Evaluation leakage inflates retrieval scores | Evaluation questions are written separately from the KB text and checked for overlap. |
| Secrets leak through the admin UI or logs | Write-only key fields, masking, redaction in logs and traces. |

## Appendix A. Traceability to the capstone rubric

| Rubric area | PRD requirements |
|---|---|
| KB and RAG (25) | KB-1…6, RET-1…8, ANS-1…2 |
| Ticket creation (20) | TKT-1…6 |
| Ticket status (15) | STS-1…5 |
| Orchestration (15) | ORC-1…7, ANS-4…5 |
| Code and docs (15) | NFR-7, NFR-8, section 8 |
| Robustness (10) | NFR-3, NFR-4, NFR-6, ORC-7 |
| Bonus | RET-3…5, ORC-2, section 10, VIZ-*, ADM-*, ORC-8 |
