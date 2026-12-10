# SmartDesk AI

A first-line IT and HR help desk agent for employees. SmartDesk answers common questions from a company knowledge base, opens a support ticket when it can't answer, and lets employees check the status of tickets they've raised.

> **Status:** PRD approved ([docs/PRD.md](docs/PRD.md)). Build starting; no application code yet.

## What it will do

- **Answer from the knowledge base.** Hybrid retrieval (dense + sparse, fused and re-ranked) over IT, HR, onboarding and payroll documents. Answers are grounded and cite their sources.
- **Escalate when unsure.** If the knowledge base doesn't cover a question, the agent offers to raise a ticket, gathers the details and asks the employee to confirm before creating it.
- **Check ticket status.** Looks up an employee's tickets by email and reports status and updates.
- **Specialist agents.** A supervisor routes each request to IT, HR or ticketing specialist agents.
- **Agent visualization.** A live view that shows which agent is working, which tools it calls and which documents it retrieved.
- **Admin panel.** Manage the LLM connection (endpoint, model, key) and other runtime settings without editing code.

## LLM

SmartDesk runs against **Qwen 4 35B (Q4)**, self-hosted behind a [LiteLLM](https://docs.litellm.ai/) proxy, using its OpenAI-compatible API. Tickets go to **Jira Cloud**, with a local SQLite tracker for offline development. Connection details go in a local `.env` file, which is never committed. See [.env.example](.env.example).

## Repository layout

```
docs/          Product requirements and design notes
```

More will be added as the build starts.
