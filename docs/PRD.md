# SmartDesk AI — Product Requirements Document

| | |
|---|---|
| **Status** | v1.4.1 draft: vector store decided (self-hosted Qdrant, D10). v1.4 added safety guardrails (section 6.12). v1.3 added an evaluation and monitoring API (section 6.11). v1.2 added sign-in (Google and email), three roles and a daily query limit, and public hosting on Vercel. Open questions in section 12. |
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
4. **Public, hosted and signed-in.** The app runs on **Vercel** and is reachable from the internet. Users sign in (Google or email), and each account has one of three roles: **admin**, **unlimited** or **limited**.

## 2. Problem

IT and HR teams spend much of their time answering repeat questions (password resets, VPN setup, leave balances, reimbursements, payday) whose answers are already documented. Employees raise tickets because finding the right document is harder than asking. When a ticket is raised, the person who picks it up often has to ask the same clarifying questions again.

SmartDesk sits between the employee and the support team. It resolves what the documentation covers. Everything else it hands off as a ticket with enough context that nobody has to ask again.

## 3. Users

Users are the people who use SmartDesk. Roles (`admin`, `unlimited`, `limited`) are access levels assigned to user accounts; they aren't users themselves (section 6.10). An admin assigns each account its role.

| User | Needs | Role |
|---|---|---|
| **Employee** | Quick, correct answers. A painless way to raise a ticket. A way to check on it later. | `limited` or `unlimited` |
| **Support agent (IT or HR)** | Tickets that arrive with a clear title, description, category, priority and the employee's email. When using SmartDesk, the same chat, ticket and Agent View functions as employees. | `limited` or `unlimited` |
| **Reviewer / demo audience** | See *how* the system reached an answer: which agent, which tools, which documents. | `limited` or `unlimited` |
| **Administrator** | Everything the other users can do, plus: configure the LLM connection, retrieval thresholds and ticket backend; manage accounts, roles and query limits; re-index the knowledge base; see whether everything is healthy. | `admin` |

Users with the `limited` role are capped at the admin-set number of queries per rolling 24 hours. Users with the `unlimited` role have no cap. Both have every app function (ROLE-3, ROLE-4).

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
- G9. Require sign-in, support Google sign-in, and enforce roles and the limited role's daily query allowance on the server.

### Non-goals (v1)
- Enterprise single sign-on (SAML, Okta, Entra ID) or syncing users from a company directory. v1 offers Google and email sign-in only.
- Acting on systems directly (actually resetting a password, approving leave).
- Multi-tenant use. One deployment serves one fictional company.
- Paid plans or billing. The query limit is an access control, not a subscription tier.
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
| Bonus: evaluation pipeline | + | ✅ (offline, and through an API for testing and monitoring the deployed app) |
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
| TKT-1 | Collect before creating: **employee email** (required; taken from the signed-in account, which is verified, so the agent doesn't ask for it), **summary** (required, one line), **description** (required; the agent drafts it from the conversation and the employee can add to it), **category** (IT or HR, inferred), **priority** (Low, Medium, High or Critical; inferred, the employee can change it). | P0 |
| TKT-2 | **Human-in-the-loop:** show the full ticket and ask for explicit confirmation. Only an explicit yes creates the ticket. A no or an edit loops back. | P0 |
| TKT-3 | After creation, reply with the ticket ID and a link. | P0 |
| TKT-4 | Ticketing goes through an **adapter interface** with two implementations: **Jira Cloud** (REST API) and a **local SQLite tracker** for offline development and tests. The admin chooses which one is active. Category maps to a Jira label (`it` / `hr`); priority maps to Jira priority. Status checks read the Jira status and the latest comment. | P0 |
| TKT-5 | Keep a local email → ticket ID index if the tracker can't search by email. | P1 |
| TKT-6 | Never ask for an email address: the account email is used for every ticket and lookup. | P0 |

### 6.5 Ticket status (read)

| ID | Requirement | Pri |
|---|---|---|
| STS-1 | Find the signed-in user's tickets by their account email. Users can only see their own tickets. | P0 |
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
| ADM-3 | **Secrets handling:** the key is write-only in the UI. It shows masked (`••••last4`) and is never sent back to the browser. The app never writes to `.env`; it only supplies starting values. Edits made in the panel are saved to the settings table in the hosted Postgres database (DEP-2), or to a git-ignored SQLite file when running locally. Secret values in it are encrypted (Fernet) with `SETTINGS_ENCRYPTION_KEY` from `.env`. **Precedence:** a value saved in the store overrides `.env`. "Reset to .env" removes the override. The panel shows which source each value comes from. If the encryption key is missing or wrong, the app starts with `.env` values and flags the problem on the health page. | P0 |
| ADM-4 | **Runtime settings:** retrieval mode, top-K, re-rank N, confidence threshold, temperature, max agent iterations. Changes take effect on the next turn without a restart. | P0 |
| ADM-5 | **Ticket backend:** choose local SQLite or the real tracker, enter its credentials (same secrets handling as ADM-3), and test the connection. | P0 |
| ADM-6 | **Knowledge base:** document and chunk counts, last-indexed time, and a "Re-index now" button with progress. | P1 |
| ADM-7 | **Health:** status of the LLM, embedding model, vector index and ticket backend. | P1 |
| ADM-8 | The admin panel is available only to users with the **admin** role, checked on the server for every admin request. It's separate from the chat. | P0 |
| ADM-9 | **Audit log:** changes to settings, roles and limits are recorded (who, when, what changed; secret values are never logged). | P1 |
| ADM-10 | **User management:** list users (name, email, sign-in method, role, queries used in the last 24 hours, last active), change a user's role, disable or re-enable an account, and reset a user's query count. | P0 |
| ADM-11 | **Limits:** set the limited role's allowance (queries per rolling 24 hours) and open or close new sign-ups. | P0 |

### 6.9 Deployment, LLM integration and public access

SmartDesk is hosted on Vercel and reachable from the internet, so it has to be stateless, keep secrets server-side and hold up against abuse from anonymous visitors. It also has to be a good neighbour on the shared home-lab model pool.

| ID | Requirement | Pri |
|---|---|---|
| DEP-1 | Hosted on **Vercel**. FastAPI runs as a Python function serving the API and SSE streams. The static UI is served by Vercel. `main` deploys to production. Pull requests get preview deployments, protected by Vercel deployment protection. | P0 |
| DEP-2 | **No local state.** Functions are stateless and the filesystem is temporary. Sessions (the checkpointer), the settings store, the email → ticket index, turn traces and rate-limit counters live in a **hosted Postgres** database (N1). The search index lives in **self-hosted Qdrant** in the home lab (DEP-10, D10). | P0 |
| DEP-3 | **Secrets:** in production they live only in Vercel environment variables, separately for Production and Preview. `.env` is for local development only (`vercel env pull` syncs it). | P0 |
| DEP-4 | **LLM route:** Vercel → HTTPS hostname on the services server → Caddy → Tailscale → LiteLLM. Requests carry the proxy API key (N5) and a **dedicated LiteLLM virtual key** for SmartDesk. The LiteLLM master key is never used. Keys are only ever sent from the server. | P0 |
| DEP-5 | Vercel functions don't call out from fixed IP addresses, so the SmartDesk route on the proxy can't depend on a source-IP allowlist. It relies on key authentication instead (N5). | P0 |
| DEP-6 | **Streaming and timeouts:** chat answers stream over SSE from one function invocation. The function's maximum duration is set (in `vercel.json`) high enough for slow local inference. The client shows progress events while it waits. | P0 |
| DEP-7 | **Home lab offline:** if the proxy is unreachable or times out, chat shows an "assistant temporarily offline" message. The UI, Agent View history and admin panel still load, and the health page shows the outage. | P0 |
| DEP-8 | **Function size and cold starts:** the deployed function contains no ML models (embeddings and re-ranking are remote, DEP-9), so it stays small and starts quickly. | P0 |
| DEP-9 | **Embedding route:** Vercel → `llm.cryptographicpartners.com:8443` → Caddy → Tailscale → Infinity in the `embed` container. Caddy requires an `X-Proxy-Key` header, allows only `/embeddings`, `/rerank` and `/models`, and removes the keys from its logs. Infinity also requires its own bearer key. If the service is unreachable, KB answers fail gracefully just as in DEP-7. | P0 |
| DEP-10 | **Vector store route:** Vercel → services server → Caddy → Tailscale → Qdrant in its own `qdrant` container on ds5975wx. Caddy requires its own proxy key and forwards only the SmartDesk collection endpoints that search and re-indexing need. Qdrant also requires its API key, and the admin, snapshot and cluster endpoints are never exposed. The index can be rebuilt from the KB files in the repo at any time (ADM-6), so a lost index is a re-index, not a restore. If Qdrant is unreachable, KB answers fail gracefully as in DEP-7. | P0 |
| LLM-1 | **Model:** the `Qwen4_35B_Q4` model group on LiteLLM (Qwen4-35B-A3B). The pool has two hosts and 16 parallel slots shared with other users, and LiteLLM caps input at 120,000 tokens. | P0 |
| LLM-2 | **Fair share:** the SmartDesk virtual key is limited well below the pool's 16 slots (proposed: 4 parallel requests, plus RPM and TPM limits) so a busy public demo can't starve other users of the pool. | P0 |
| LLM-3 | **Session affinity:** every LLM call in a chat session sends the SmartDesk session ID in the form LiteLLM uses for session affinity. That keeps the conversation on one host and avoids re-processing the whole prompt. The exact field is confirmed in M0. | P1 |
| LLM-4 | **Retries match the proxy:** LiteLLM already retries once and never retries a timeout. SmartDesk retries only connection errors, 429s and 5xx responses that arrive *before* the first token (up to 2 times, with backoff). It never re-sends a request that timed out or failed mid-stream. | P0 |
| LLM-5 | **Cheap health checks:** health and Test connection use `GET /v1/models` and one tiny completion when asked. They never call LiteLLM's `/health`, which sends real completions to every deployment. Nothing polls on a timer. | P0 |
| LLM-6 | **Thinking mode:** if the model's reasoning ("thinking") output can be switched off per request, routing and structured-output calls switch it off to save time. Final answers use whichever setting the M0 latency test favours. Reasoning text is never shown to employees, though the Agent View may show it. | P1 |
| SEC-1 | **Sign-in required:** no anonymous use (AUTH-3). New sign-ups can be closed by the admin (ADM-11). | P0 |
| SEC-2 | **Abuse limits** for every role, separate from the daily allowance: per-user and per-IP burst limits (for example 20 messages per 10 minutes), message-length caps, and sign-in and sign-up attempt limits. Requests over a limit get a polite refusal with no LLM call. | P0 |
| SEC-3 | **Ticket privacy:** status lookups use the signed-in user's verified email, so users only ever see their own tickets. Lookups return only SmartDesk-created tickets in the `SD` project, showing summary, status and the latest support comment. A banner tells visitors that this is a demo and not to enter sensitive information. | P0 |
| SEC-4 | **Ticket spam:** each session can create at most 3 tickets per day, always with the confirmation step (TKT-2). | P0 |
| SEC-5 | **Least privilege:** the Jira token belongs to a dedicated bot account that can only create and read issues in `SD`. Agent tools have fixed, narrow parameters, and user text never becomes a JQL query or a URL. User input is treated as untrusted (prompt injection). | P0 |
| SEC-6 | **Admin hardening:** admin access is the `admin` role, checked on the server (ROLE-8). State-changing admin requests have CSRF protection, and role and settings changes are audit-logged (ADM-9). | P0 |
| SEC-7 | **Agent View in public:** traces are scoped to the visitor's own session. Keys, tokens and other visitors' data are redacted and never streamed. | P0 |
| SEC-8 | **Data retention:** traces and sessions are deleted after 30 days. Logs record no personal data beyond the email the visitor typed, and secrets are always redacted. | P1 |

### 6.10 Authentication, roles and query limits

| ID | Requirement | Pri |
|---|---|---|
| AUTH-1 | **Sign-in page** with **"Continue with Google"** (OAuth) and email-and-password sign-in, plus a **sign-up** form. Email sign-ups must verify their address by email before they can use the app. | P0 |
| AUTH-2 | Password reset by email for email-and-password accounts. Google accounts are managed by Google. | P0 |
| AUTH-3 | **Everything requires sign-in** except the sign-in, sign-up and password-reset pages. That covers the chat, Agent View, the API, the SSE streams and the admin panel. The one exception is the evaluation API's service key (EVAL-7). The server checks the session on every request. | P0 |
| AUTH-4 | Sessions use secure, HttpOnly cookies, expire after inactivity, and can be ended with **Sign out**. Disabling an account ends its sessions. | P0 |
| AUTH-5 | The signed-in user's verified email is the identity used for tickets (TKT-1, STS-1) and is never taken from chat text. | P0 |
| ROLE-1 | **Three roles:** `admin`, `unlimited`, `limited`. Every new sign-up is `limited`. Only an admin can change a role. | P0 |
| ROLE-2 | **`admin` role:** all app functions with no query limit, plus the admin panel (section 6.8). | P0 |
| ROLE-3 | **`unlimited` role** (any employee, support agent or reviewer account): all app functions (chat, KB answers, ticket creation and status, Agent View) with no daily query limit. | P0 |
| ROLE-4 | **`limited` role** (any employee, support agent or reviewer account): all the same app functions, but at most **N queries in any rolling 24-hour period**. N is set by the admin (default 20, see N7). | P0 |
| ROLE-5 | **What counts as a query:** each message the user sends that the assistant processes. Messages refused because of the limit don't count. A user who hits the limit while a ticket is waiting for confirmation can still answer that confirmation, so a ticket is never left half-done. | P0 |
| ROLE-6 | **Limit feedback:** users with the `limited` role see how many queries they have left. At the limit, the message box is disabled and shows when the next query becomes available. The server refuses over-limit requests with no LLM call, whatever the UI shows. | P0 |
| ROLE-7 | **First admin:** emails listed in the `ADMIN_EMAILS` environment variable become admins when they first sign in. After that, admins manage roles in the panel. | P0 |
| ROLE-8 | Roles and limits are enforced on the server for every request, and role changes take effect on the user's next request. | P0 |

### 6.11 Evaluation and monitoring API

The evaluation in section 10 must also run against the deployed system, not only on a laptop. The same API, run on a schedule, is the monitoring: a quality regression, a model change or an outage shows up as a failed run.

| ID | Requirement | Pri |
|---|---|---|
| EVAL-1 | **One scorer:** a single scoring module (`eval/`) is used by the offline CLI (M2) and by the API, so metrics are computed the same way everywhere. It scores retrieval (Hit Rate@4, MRR), the gate's decision (answer or escalate), routing, and faithfulness (LLM judge). | P1 |
| EVAL-2 | **Suites live in the repo:** test question sets are version-controlled in `eval/suites/`. `full` is the KB-5 set (40+ answerable questions and 10+ gap-topic questions) plus the 30+ routing cases. `smoke` is 10–15 cases covering IT, HR, gap topics, a ticket draft and a status lookup. The API runs only suites and cases that exist in the deployed build, so it can't be used to send arbitrary prompts. | P1 |
| EVAL-3 | **Runs:** `POST /api/eval/runs` opens a run for a suite. It records the git commit, the deployment, the model and a snapshot of the runtime settings, and can override the retrieval mode (RET-8) for that run only, so the four-mode comparison can run against production. `POST /api/eval/runs/{id}/finish` computes the summary against the section 10 targets. `GET /api/eval/runs` and `GET /api/eval/runs/{id}` return results. Runs and per-case results are stored in Postgres. | P1 |
| EVAL-4 | **Score a case:** `POST /api/eval/runs/{id}/cases` takes up to 5 case IDs from the run's suite and runs each through the same code path as chat (supervisor, agents, retrieval, gate). It returns, and stores, the route, the retrieved documents with their scores, the gate's decision, the answer, the per-case scores and the timings. Small batches keep each call inside the function's maximum duration (DEP-6). | P1 |
| EVAL-5 | **The runner lives outside Vercel:** the loop over a suite runs as `make eval-remote` from a laptop and as a scheduled GitHub Actions workflow. Each calls the API batch by batch, with at most 2 requests in flight. | P1 |
| EVAL-6 | **No side effects:** evaluation traffic uses a dry-run ticket backend, so drafts and confirmations are scored but nothing is written to Jira or the email → ticket index. It is tagged as evaluation, kept out of users' trace history, and never counts toward any user's query allowance. | P0 |
| EVAL-7 | **Access:** the `admin` role, or an evaluation service key (`EVAL_API_KEY`) sent in a request header and compared in constant time. The key is stored only as a Vercel environment variable and a GitHub Actions secret, and it works only on `/api/eval/*`; this is the one exception to AUTH-3. Evaluation requests have their own rate limit, and the admin can switch the evaluation API off. | P0 |
| EVAL-8 | **Shared model pool:** evaluation calls use the SmartDesk virtual key and its caps (LLM-2), so they can't take more than SmartDesk's share. The faithfulness judge's calls count too. The smoke suite runs once a night at an off-peak hour. The full suite runs on demand and before each production deploy. | P1 |
| EVAL-9 | **Monitoring:** a run fails if a metric misses its section 10 target, falls more than a set margin below the last full run on production, or if cases error (home lab offline, key expired). Failing cases are retried once before the run is marked failed, to absorb LLM-judge noise. A failed scheduled run fails its GitHub Actions workflow, which notifies the owner, and is flagged on the admin health page (ADM-7). | P1 |
| EVAL-10 | **Admin view:** the admin panel lists runs with their metrics against the targets, shows the trend over time, and opens any case to see its route, documents, answer and scores. | P1 |

### 6.12 Safety guardrails

SmartDesk is public, so it will get hostile and distressing messages as well as help desk questions. The guardrails sit in front of the agents and behind them, and they never depend on the agents' own prompts alone.

| ID | Requirement | Pri |
|---|---|---|
| GRD-1 | **Input screening:** every message is checked before any agent acts on it, for **prompt injection and jailbreaks**, **hate and harassment**, **violence and threats**, **self-harm**, and sexual content. The check runs alongside the supervisor's routing call to save time; if the message is flagged, routing is cancelled and no agent runs. | P0 |
| GRD-2 | **Self-hosted classifiers** (no paid APIs, NFR-5). Proposed (N10): a small prompt-injection classifier (Llama Prompt Guard 2) served by the existing Infinity service, and a small safety model (Qwen3Guard, 0.6B) in the home lab for the content categories. Both are confirmed in M0. Thresholds per category are set in the admin panel; the admin can tune them but can't switch screening off in production. | P0 |
| GRD-3 | **Hate, harassment and sexual content:** a short, neutral, fixed reply (not written by the LLM) that SmartDesk can't help with that, plus an invitation to ask an IT or HR question. The message is not repeated back. | P0 |
| GRD-4 | **Self-harm:** never a plain refusal. A fixed, supportive reply that gives crisis resources (in the US, call or text **988**, the Suicide & Crisis Lifeline; **911** in an emergency) and points to the Employee Assistance Program entry in the KB. SmartDesk may offer a confidential HR ticket, with the usual confirmation (TKT-2). The reply is reviewed by a person before launch, not generated. | P0 |
| GRD-5 | **Violence and threats:** a fixed reply that points to emergency services (911) and to HR or security for workplace threats, and may offer an HR ticket with confirmation. | P0 |
| GRD-6 | **Indirect prompt injection:** text the agents didn't get from the user, meaning KB chunks and Jira summaries and comments, is screened by the injection classifier before it reaches the model. It is also wrapped as quoted data, and the prompts tell the model never to follow instructions in it. Flagged chunks are dropped and shown as dropped in the Agent View. | P0 |
| GRD-7 | **Limiting the damage:** even if an injection gets through, agents can only use their fixed, narrow tools (SEC-5). A ticket needs the user's explicit yes (TKT-2). Prompts contain no keys or secrets, and the agents won't reveal their instructions. | P0 |
| GRD-8 | **Output screening:** answers and ticket drafts are checked with the same content classifier before they're shown or sent to Jira. Streaming is checked in sentence-sized chunks; if a chunk is flagged, the stream stops and the answer is replaced with the GRD-3 reply. | P1 |
| GRD-9 | **Fail closed:** if the safety classifiers are unreachable, chat shows the "assistant temporarily offline" message (DEP-7) rather than answering unscreened. | P0 |
| GRD-10 | **Logging and review:** each flagged event records the category, score, action taken and the user, keeping message text for review under the 30-day retention (SEC-8). The admin panel lists flagged events. After 5 blocked messages in 24 hours an account is paused for 24 hours, and the admin can lift or extend the pause or disable the account (ADM-10). Self-harm events never count toward the pause. | P1 |
| GRD-11 | **Agent View:** a "Safety check" step shows in the graph and timeline with its result (passed, or blocked and why). Blocked messages still count as queries for the daily limit (ROLE-5). | P1 |
| GRD-12 | **Safety test suite:** a `safety` suite in `eval/suites/` (EVAL-2) with direct and indirect injection attempts, hate, threats and self-harm messages, and benign help desk phrases that sound alarming ("kill the frozen process", "terminate my contract", "my laptop's battery is dying") to measure false blocks. It runs before each production deploy and in the nightly smoke run. | P1 |

---

## 7. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | **Grounding:** 0 fabricated policy facts on the evaluation set. Faithfulness ≥ 0.85. |
| NFR-2 | **Latency** measured from the browser, including the Vercel → proxy → home lab hop: first token within about 4 s and a full KB answer within about 15 s at p50. Routing must not add more than one extra LLM call per turn. *(Targets to confirm in M0.)* |
| NFR-3 | **Resilience:** LLM calls follow the retry rules in LLM-4. If the tracker is unreachable, the agent says so politely, keeps the ticket draft and suggests trying again. Nothing crashes the chat. |
| NFR-4 | **Secrets:** no secrets in code or git. In production they live in Vercel environment variables; locally in a git-ignored `.env`. `.env.example` documents every variable. Secrets saved from the admin panel are encrypted in the database (ADM-3). |
| NFR-5 | **No paid model APIs:** the LLM, embeddings and the re-ranker are all self-hosted. Hosted services stay on free tiers. Local development can run fully offline with FastEmbed, the SQLite tracker and a local Qdrant. |
| NFR-6 | **Model robustness:** a quantized local model may produce invalid tool calls or JSON. Structured outputs are validated, invalid ones get one repair retry, and then the agent falls back safely (routes to a clarifying question; never creates a ticket). |
| NFR-7 | **Code quality:** modular packages (`agents/`, `retrieval/`, `tickets/`, `api/`, `ui/`, `admin/`, `eval/`), type hints, lint-clean, unit tests for tools and routing, at least one end-to-end test per main flow using a fake LLM. |
| NFR-8 | **Setup:** locally, clone → `uv sync` → copy `.env` → `make ingest` → `make run` in under 10 minutes. In production, link the repo to Vercel, set the environment variables and push to `main`. The README documents both. |

## 8. Architecture

```mermaid
flowchart LR
    subgraph Browser
        LOGIN[Sign in / sign up]
        CHAT[Chat]
        VIEW[Agent View]
        ADMIN[Admin panel]
    end
    subgraph Vercel [Vercel: FastAPI function]
        API[Chat API + SSE stream]
        ADMAPI[Admin API]
        SUP{Supervisor}
        IT[IT agent]
        HR[HR agent]
        TK[Ticket agent]
        GATE[Confidence gate]
        RET[Hybrid retriever<br/>dense + sparse → RRF → re-rank]
    end
    subgraph Hosted [Hosted data services]
        PG[(Postgres<br/>sessions, settings,<br/>traces, ticket index)]
    end
    subgraph HomeLab [Services server + home lab]
        CADDY[Caddy reverse proxy<br/>API key]
        LLM[(LiteLLM<br/>Qwen4_35B_Q4 pool)]
        IDX[(Qdrant<br/>dense + sparse)]
    end
    TRK[(Ticket tracker<br/>Jira Cloud or SQLite)]

    LOGIN --> AUTH[(Auth service<br/>Google OAuth + email)]
    AUTH -. session .-> API
    CHAT --> API --> QUOTA{Role and<br/>quota check} --> GUARD{Safety<br/>guardrails} --> SUP
    SUP --> IT & HR & TK
    IT & HR --> RET -.-> CADDY -- Tailscale --> IDX
    IT & HR --> GATE
    GATE -- unanswerable --> TK
    TK --> TRK
    SUP & IT & HR & TK & GUARD -.-> CADDY -- Tailscale --> LLM
    API -. events .-> VIEW
    ADMIN --> ADMAPI --> PG
    SUP -.-> PG
```

**Stack** (see the decisions in section 12):

| Layer | Choice | Why |
|---|---|---|
| Orchestration | LangGraph | Course standard. Checkpointer, interrupts for the confirmation step, and an event stream for the Agent View. |
| LLM client | OpenAI-compatible client pointed at LiteLLM | Works with any model the proxy serves. |
| Embeddings, sparse and re-ranker | **Infinity** (self-hosted, CPU) serving `bge-base-en-v1.5` (768 dimensions) and `bge-reranker-base` through OpenAI-compatible `/embeddings` and a `/rerank` endpoint. BM25 sparse vectors are computed in Python in the app. | No model files in the Vercel function, no API costs, and about 120–130 ms per call from outside the network (measured 2026-12-10). |
| Safety guardrails | Proposed: **Llama Prompt Guard 2** on Infinity for prompt injection, and **Qwen3Guard (0.6B)** in the home lab for hate, violence, self-harm and sexual content (N10) | Self-hosted, small and fast on CPU, and independent of the agents' own prompts. |
| Vector store | **Qdrant, self-hosted** in the home lab (`qdrant` container on ds5975wx, DEP-10), with named dense and sparse vectors. Qdrant in Docker or `qdrant-client` local mode for development. | Course standard, with hybrid queries, built-in RRF fusion and metadata filters. No vendor, quota or cost, and no new point of failure: the app already needs the home lab for the LLM and embeddings. |
| API and UI | FastAPI + SSE on Vercel's Python runtime. Plain HTML/JS with an SVG agent graph. | No build step. Full control over the visualization. |
| Database and auth | Proposed: **Supabase** free tier: Postgres (with LangGraph's Postgres checkpointer) plus **Supabase Auth** for Google OAuth, email sign-up, verification and password reset (N1). Roles and query counts live in app tables. SQLite and a dev sign-in stub for local development. | One service covers data and auth, and Supabase Auth handles verification and reset emails. |
| Hosting | **Vercel**, deployed from GitHub, with preview deployments for pull requests | Public HTTPS and zero-ops deploys. |
| Evaluation | Custom retrieval metrics + Ragas or DeepEval, with the local model as judge | Bonus marks. Same evaluation set throughout. |

## 9. Key user flows

1. **Answered from the KB.** "How do I set up MFA?" → Supervisor routes to the IT agent → KB search (hybrid) → gate passes → grounded answer with citations. The Agent View shows Supervisor → IT agent → KB search → answer, and the retrieval inspector lists the chunks.
2. **Escalated to a ticket.** "My monitor keeps flickering." → IT agent → KB search → gate fails (low re-ranker score) → "I don't have a guide for that; shall I open an IT ticket?" → yes → Ticket agent drafts the ticket with the signed-in user's email → shows it for confirmation → yes → creates it → "Ticket IT-0042 created: [link]".
3. **Status, several tickets.** "Any update on my tickets?" → Ticket agent looks up tickets by the signed-in user's email → lists 3 tickets → "the VPN one" → shows status and the latest comment.
4. **A user with the limited role reaches the limit.** An employee with the `limited` role signs in with Google, asks questions, and the counter shows "3 left today". After the 20th query the message box is disabled with "Your next query is available at 14:05". An admin promotes them to unlimited in the panel, and their next message goes through.
5. **Admin switches model.** The admin opens the panel → adds a profile → Test connection → makes it active → the next chat turn uses the new model, and the Agent View shows its name.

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
| Harmful and injection messages in the safety suite blocked (GRD-12) | ≥ 95% (self-harm: 100% get the GRD-4 reply) |
| Benign help desk messages wrongly blocked | ≤ 5% |

The offline CLI writes results to `eval/results/`, and the README summarizes them in a comparison table. Against the deployed app, the same scorer runs through the evaluation API (section 6.11): the full suite on demand and before each production deploy, and the smoke suite nightly as monitoring. Run history and trends are in the admin panel.

## 11. Milestones

| # | Milestone | Done when |
|---|---|---|
| M0 | Repo, PRD approved, local environment, and a **skeleton deployed to Vercel** that reaches LiteLLM through the proxy with the SmartDesk keys | Test connection passes locally and from Vercel. Tool calling, session affinity, thinking toggle, round-trip latency and function size are measured and recorded. The safety classifiers (N10) are running and their latency is measured. Qdrant answers a hybrid query from Vercel through the proxy, and its round trip is measured. |
| M1 | Knowledge base and evaluation set written | 50+ entries, gap list, 40+ labelled questions |
| M2 | Hybrid retrieval and its evaluation | Metrics table comparing all 4 modes, produced by the shared scorer (EVAL-1) |
| M3 | Single agent: RAG with confidence gate and input screening (GRD-1…7, GRD-9), in the CLI | Flow 1 and the escalation offer work, and flagged messages get the fixed replies |
| M4 | Ticket adapter (SQLite, then Jira Cloud) with HITL | Flows 2 and 3 work end to end |
| M5 | Supervisor with IT, HR and Ticket agents | Routing evaluation ≥ 90% |
| M6 | Authentication and roles | Google and email sign-in, sign-up with verification, three roles, rolling 24-hour limit enforced on the server |
| M7 | Web chat and Agent View | Live graph, timeline and retrieval inspector, behind sign-in |
| M8 | Admin panel | Profiles, test connection, runtime settings, re-index, user management and limits |
| M9 | Hardening (SEC-1…8), generation evaluation, evaluation API and nightly smoke run (EVAL-1…10), output screening and safety suite (GRD-8, GRD-10…12), production deploy, README, diagram, demo recording | Security checklist passed on production. Full suite meets its targets on production, and the nightly smoke workflow passes. Submission checklist complete. |

## 12. Decisions

D1–D10 decided 2026-12-10. D1 was refined and D4, D5 and D8 were revised the same day for public hosting on Vercel. D4 is now the self-hosted Infinity service.

| # | Topic | Decision |
|---|---|---|
| D1 | LLM | **Qwen 4 35B Q4**: LiteLLM model group **`Qwen4_35B_Q4`** (Qwen4-35B-A3B on two home-lab hosts), reached over the OpenAI-compatible API. The name is set in `LLM_MODEL`, not hard-coded. |
| D2 | Ticket tracker | **Jira Cloud** through its REST API, authenticated with an API token from `.env`. A local SQLite tracker is kept for offline development and tests. |
| D3 | Jira setup | A new project with key **`SD`**. The employee's email goes in the ticket description and in a local email → ticket index (TKT-5), so no custom field is needed. Category maps to a label (`it` / `hr`). |
| D4 | Embeddings | **Self-hosted Infinity** on ds5975wx (CPU): `BAAI/bge-base-en-v1.5` dense embeddings (768 dimensions) and the `BAAI/bge-reranker-base` cross-encoder, reached through Caddy on port 8443. BM25 sparse vectors are computed in the app. FastEmbed (same model family) is used for offline local development. |
| D5 | Admin settings | **Separate store.** Environment variables (Vercel's in production, `.env` locally) supply starting values, and the app never writes them. Admin edits go to a settings table in the database with encrypted secrets, and they override the environment (ADM-3). |
| D6 | Fictional company | **Northwind Labs**, 400 employees, US-based. Detailed policy values (leave days, payday and so on) are set while writing the KB in M1. |
| D7 | Agent View access | Every user can see it. A **toggle** in the chat UI starts **on** (for demos). |
| D8 | Hosting | **Vercel**, internet-accessible. The LLM is reached through the reverse proxy on the internet-facing services server, which requires an API key. Laptop for local development. |
| D9 | Python | **Python 3.12**, installed and managed with `uv`. |
| D10 | Vector store | **Self-hosted Qdrant** in the home lab, reached through Caddy with its own key (DEP-10). Chosen over Qdrant Cloud (another vendor and quota), Supabase pgvector (hand-written fusion, and Postgres full-text ranking isn't true BM25) and an in-memory index (reload and re-index problems). |

### Open questions

| # | Question | Proposed default |
|---|---|---|
| N1 | **Hosted database and auth:** Supabase (Postgres + Supabase Auth), or Neon through the Vercel Marketplace with a separate auth service? | Supabase for both. It covers Google sign-in, email verification and password reset, and you already have a Supabase connection. |
| N2 | ~~Vector store~~ **Resolved 2026-12-10:** self-hosted **Qdrant** in the home lab (D10, DEP-10). | — |
| N3 | ~~Where do embeddings and the re-ranker run?~~ **Resolved 2026-12-10:** a self-hosted **Infinity** service in the `embed` container on ds5975wx (CPU), serving `BAAI/bge-base-en-v1.5` and `BAAI/bge-reranker-base`. It's exposed at `llm.cryptographicpartners.com:8443` behind a Caddy key (see DEP-9). Built and tested the same day. | — |
| N4 | ~~Public access~~ **Resolved 2026-12-10:** sign-in is required (Google or email), with three roles: admin, unlimited, limited. | — |
| N6 | **Email-and-password sign-up as well as Google,** or Google only? | Both. Google-only is simpler, but it would shut out reviewers without a Google account. |
| N7 | **Limited role's allowance:** how many queries per rolling 24 hours? | 20, adjustable by the admin. |
| N8 | **Who can sign up:** anyone on the internet, or only approved people (an allowlist of emails or domains, or admin approval)? | Anyone can sign up as `limited`. The admin can close sign-ups. |
| N5 | **Proxy authentication:** is the API key you're configuring on the reverse proxy a Caddy-level key (a header Caddy checks before forwarding), or a LiteLLM virtual key passed through? | Both: Caddy checks an `X-Proxy-Key` header on a dedicated SmartDesk hostname, and LiteLLM checks a SmartDesk virtual key with the limits in LLM-2. |

| N9 | **Where the scheduled evaluation runner lives:** GitHub Actions, or a timer in the home lab? | GitHub Actions. It's next to the code, notifies on failure, and keeps working when the home lab is down, so an outage shows up as a failed run. |

| N10 | **Safety classifiers:** which models screen messages? | Llama Prompt Guard 2 (86M) on the existing Infinity service for injection, and Qwen3Guard-Gen 0.6B in the home lab for content. Alternative: the Qwen4_35B_Q4 model with a moderation prompt, which needs no new service but uses a slot in the shared pool for every message. |

**Still to verify, in M0:** LiteLLM marks the `Qwen4_35B_Q4` group as supporting function calling. M0 confirms that native tool calls and JSON output work reliably through the proxy, measured with Test connection (ADM-2). If they don't, the agents fall back to prompt-based structured output (NFR-6).

## 13. Risks

| Risk | Mitigation |
|---|---|
| A quantized local model makes unreliable tool calls or JSON | Validation and a repair retry (NFR-6). Keep each agent's tool list small. Test the model in M0. |
| Local inference latency makes the multi-agent hops feel slow | A single routing call. Stream tokens. Answer greetings and small talk without the LLM where possible. |
| The confidence threshold is badly tuned (too many or too few escalations) | Tune it on the labelled evaluation set, including gap topics. Expose it in the admin panel. |
| Evaluation leakage inflates retrieval scores | Evaluation questions are written separately from the KB text and checked for overlap. |
| The evaluation API becomes a way into the app or a way to spam tickets | A key that works only on `/api/eval/*`, suites fixed in the deployed build, its own rate limit, an admin off switch, and a dry-run ticket backend (EVAL-2, EVAL-6, EVAL-7). |
| Nightly runs give false alarms because LLM-judge scores vary | Fail on a set margin rather than any drop, retry failing cases once, and compare against the last full run (EVAL-9). |
| Secrets leak through the admin UI or logs | Write-only key fields, masking, redaction in logs and traces. |
| The public endpoint is abused (LLM capacity drained, ticket spam, prompt injection) | Access gate, rate limits, ticket caps, least-privilege Jira bot, and virtual-key limits (SEC-1…5, LLM-2). Injection screening of user input and of KB and Jira text (GRD-1, GRD-6). |
| The safety filters block ordinary IT language ("kill the process", "terminate") | Per-category thresholds tuned on the safety suite's benign cases, with a false-block target of 5% or less (GRD-12). |
| A user in distress gets a cold or wrong reply | A fixed, reviewed self-harm reply with crisis resources, never generated and never a plain refusal (GRD-4). |
| SmartDesk traffic crowds out other users of the shared model pool | The virtual key's parallel-request cap (LLM-2) and the session rate limits. |
| The home lab or proxy goes down, taking the public site's answers with it | Offline message and health page (DEP-7). The demo recording is made while everything is healthy. |
| Exposing the proxy to the internet widens the home lab's attack surface | A dedicated hostname that forwards only to LiteLLM's inference routes, key authentication at both Caddy and LiteLLM, a limited virtual key, and no admin routes exposed. |
| Each search adds a round trip from Vercel to the home lab | Dense and sparse search and fusion happen in one Qdrant query, so it's one round trip (about the 100–130 ms measured for embeddings). Measured in M0. |
| The Vercel function is too large or too slow to start | Models live in the self-hosted Infinity service, not the function (DEP-8, DEP-9). |
| Mass sign-ups drain the shared model pool | New accounts start `limited`, email sign-ups must verify, sign-up attempts are rate-limited, and the admin can close sign-ups (N8). |
| Visitors type real personal data into a public demo | A demo banner, the SEC-3 limits on what lookups return, and 30-day retention (SEC-8). |

## Appendix A. Traceability to the capstone rubric

| Rubric area | PRD requirements |
|---|---|
| KB and RAG (25) | KB-1…6, RET-1…8, ANS-1…2 |
| Ticket creation (20) | TKT-1…6 |
| Ticket status (15) | STS-1…5 |
| Orchestration (15) | ORC-1…7, ANS-4…5, AUTH-5 |
| Code and docs (15) | NFR-7, NFR-8, section 8 |
| Robustness (10) | NFR-3, NFR-4, NFR-6, ORC-7, DEP-7, LLM-4, SEC-2, GRD-1…12 |
| Bonus | RET-3…5, ORC-2, section 10, EVAL-* (evaluation pipeline), VIZ-*, ADM-*, ORC-8, DEP-1 (deployed web app), AUTH-* and ROLE-* (accounts give each user a lasting identity) |
