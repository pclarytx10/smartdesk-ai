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

## LLM

SmartDesk is hosted on **Vercel** and is reachable from the internet. It runs against **Qwen 4 35B (Q4)** (the `Qwen4_35B_Q4` model group), self-hosted behind a [LiteLLM](https://docs.litellm.ai/) proxy and reached through an API-key-protected reverse proxy over its OpenAI-compatible API. Tickets go to **Jira Cloud**, with a local SQLite tracker for offline development. In production, settings are Vercel environment variables. Locally they go in a `.env` file, which is never committed. See [.env.example](.env.example).

## Repository layout

```
docs/          Product requirements and design notes
```

More will be added as the build starts.
