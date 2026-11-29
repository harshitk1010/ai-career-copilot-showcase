# AI Career Copilot

> An AI-powered SaaS for job seekers, with a **tool-using career agent** and an **MCP server**.
> Built and deployed end to end by [Harshit Kumar](https://www.linkedin.com/in/harshitkumarai/).

**This repository is a showcase.** The source code is private. Code walkthroughs are available on request for hiring conversations.

![Architecture](docs/architecture.png)

## What it does

AI Career Copilot helps job seekers get more interviews from the same applications:

- **Resume builder** with AI-written summaries, bullets and skills, version history and PDF import
- **ATS analyzer** that compares a resume with a job description: match score, matched and missing keywords, format issues
- **Resume scorer** with dimension scores and concrete fixes
- **Cover letters**, **interview prep**, **job tracker** and **salary insights**
- **PDF export**, a **public demo** that needs no login, and an **admin dashboard** with metrics, users and audit logs

## Career agent

The agent takes a goal in plain language, for example:

> *"Here is a job description for a Forward Deployed Engineer role at Acme. Pick my best resume, tell me how well it matches, what to fix, and draft a cover letter."*

It plans the steps itself using Claude tool use. It lists the user's resumes, runs an ATS match, explains the gaps and drafts the cover letter. It returns the answer together with a full trace of each step it took.

| Tool | Kind | Purpose |
|------|------|---------|
| `list_resumes` | read | Resumes with target role and latest score |
| `get_resume` | read | Full content of one resume |
| `ats_match` | read | Match score and keyword gaps against a job description |
| `score_resume` | read | Quality score with suggested fixes |
| `list_tracked_jobs` | read | Jobs already being tracked |
| `draft_cover_letter` | write | Writes and saves a tailored cover letter |
| `track_job` | write | Adds a job to the tracker |

**Guardrails built in**
- **Human in the loop:** write actions are proposed, not executed, until the user approves them.
- **User scoping and quotas:** every tool runs as the signed-in user, within their plan's limits.
- **Input whitelisting:** model-generated arguments are validated field by field before they reach the database.
- **Bounded runs:** a step budget, size-capped tool output, and errors returned to the model so it can recover.
- **One tool registry** powers both the in-app agent and the MCP server, so permissions live in one place.

## MCP server

The same tools are exposed over the **Model Context Protocol** (stdio). Claude Desktop, Claude Code or Cursor can then work directly with a user's Career Copilot data. The server is read-only by default, and write tools need explicit opt-in.

## Engineering highlights

- **Multi-LLM provider layer:** Claude, OpenAI, Gemini and DeepSeek behind one interface, switchable by config. The public demo runs on a cheaper model to control cost.
- **Auth:** email OTP, Google and GitHub OAuth, short-lived JWT access tokens with hashed refresh tokens.
- **Billing:** Stripe (checkout, webhooks, billing portal, invoices) and Razorpay for INR, with per-plan usage quotas.
- **Cost and abuse protection:** response caching, per-device and global daily caps on the public demo.
- **Security fixes found in self-review:** for example, closed an IDOR in resume version restore by adding an ownership guard.
- **Testing:** Jest unit tests, including the agent loop with a mocked model; Playwright end-to-end tests.

## Tech stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js 14 App Router, TypeScript, Tailwind CSS, Redux Toolkit, TanStack Query, Framer Motion |
| Backend | NestJS, TypeScript, Prisma ORM, PostgreSQL, Redis |
| AI | Claude tool use (agent), Model Context Protocol server, Claude / OpenAI / Gemini / DeepSeek |
| Auth | Email OTP, Google OAuth, GitHub OAuth, JWT + hashed refresh tokens |
| Payments | Stripe, Razorpay |
| Storage | AWS S3 with presigned URLs, Puppeteer PDF generation |
| Deploy | Railway (backend, Docker), Vercel (frontend); Docker Compose + Nginx for self-hosting |
| Quality | Jest, Playwright, Sentry, Winston structured logging |

## Screenshots

<!--
  Add screenshots to docs/screenshots/ and reference them here, e.g.:
  ![Dashboard](docs/screenshots/dashboard.png)
  ![ATS match](docs/screenshots/ats.png)
  ![Agent run](docs/screenshots/agent.png)
-->

*Screenshots coming soon.*

## Contact

Harshit Kumar · Forward Deployed Engineer · Full Stack (Java, Spring Boot, React) · Agentic AI
[LinkedIn](https://www.linkedin.com/in/harshitkumarai/)

---

© 2026 Harshit Kumar. All rights reserved.
