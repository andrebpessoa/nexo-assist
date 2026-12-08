# Nexo Assist

Nexo Assist is my exploration of how an AI agent can help run an IT service desk. Employees describe a problem in chat, look up their tickets, and confirm changes before the agent writes anything. When a case needs a person, an analyst can take over the conversation and see what the agent already tried.

[Try the live demo](https://nexo-assist-web-live-andre-kw4kdidalbp3dpnb.andrebpessoa09.workers.dev). The interface is in Portuguese. Sign in as `ana.souza@nexo.com.br` to try the employee chat or `marina.teixeira@nexo.com.br` to open the analyst console. The demo uses fictional data and accepts any nonempty password for a seeded account.

## Quick start

Install [Bun](https://bun.sh) 1.4 or later. Local development uses Miniflare for D1 and runs without a Cloudflare account.

```sh
bun install
bun run setup
bun run dev
```

Open [localhost:3001](http://localhost:3001) and use either demo account. Setup creates the environment files and a session secret. The dev command starts the API on port 3000, applies migrations, and seeds the database.

For model-backed conversations, get a [Google AI Studio key](https://aistudio.google.com/apikey) and set `GOOGLE_GENERATIVE_AI_API_KEY` in `apps/server/.env`. The model is configurable through `LLM_MODEL`. Without a key, the local app uses keyword matching so you can explore the workflow. AI Studio's free tier has per-project limits. Use fictional data when trying the demo.

## Architecture

```mermaid
graph LR
  Web[React + TanStack] -->|Chat SSE and console API| Server[Hono on Cloudflare Workers]
  Server --> Auth[Better Auth]
  Server --> Agent[Agent engine]
  Agent -->|Structured extraction| Model[Mastra + Gemini]
  Agent -->|TicketService| Tickets[Simulated ticket system]
  Tickets --> DB[(D1 / SQLite)]
  Agent --> DB
```

**Why the modules are separate.** In this Bun and Turborepo monorepo, `apps/web` presents the conversation and its decision history. The Hono API in `apps/server` handles sessions and streaming. The engine in `packages/agent` talks to `packages/tickets` through the `TicketService` interface. That boundary keeps ticketing rules independently testable and lets another ticket system implement the same interface.

## How the agent decides

1. The engine checks who owns the conversation. An analyst can pause the agent, take over, and later return or close the chat.
2. Gemini extracts the intent, affected users, impact, urgency, and confidence from the latest 20 messages and a summary of earlier turns.
3. TypeScript rules enforce ticket ownership, calculate priority and business-hour deadlines, and check for duplicates before suggesting a help article or drafting a ticket. Creating, updating, or reopening a ticket requires confirmation.
4. Confidence below 60%, critical priority, or an explicit request triggers a handoff. The analyst receives a summary of the problem and the steps already tried.
5. Each response links to a decision record with the action, rule, confidence, tool attempts, latency, and model usage. Employees and analysts can both inspect it.

**Model choice.** The default is `google/gemini-3.5-flash-lite`. Its main job is structured extraction. Keeping business rules in code makes it possible to test decisions independently of the model.

## Evaluation

The suite exercises privacy, deadlines, ticket transitions, confirmations, API routes, and UI behavior. The agent evaluation replays 22 conversations with either scripted intent extraction or Gemini.

```sh
bun run test          # Package tests
bun test scripts      # Root scripts and documentation checks
bun run check-types   # TypeScript
bun run check         # Biome lint and formatting
bun run eval          # Deterministic engine evaluation
bun run eval --live   # Model-backed evaluation using apps/server/.env
```

In the recorded October 29, 2026 run, the agent matched **100%** of expected fields. At the rates used in that report, the estimated model cost was US$ 0.00073 per conversation. This is one sample. Ambiguous descriptions of who is affected can produce different results on repeat runs. [Full evaluation report](packages/agent/eval/RESULT.md)

| Rule | Recorded score |
| --- | --- |
| Greetings and vague requests | 100% (2/2) |
| Help articles before ticket creation | 100% (9/9) |
| Ticket lookup | 100% (5/5) |
| Offer an analyst for overdue tickets | 100% (3/3) |
| Privacy | 100% (4/4) |
| Priority from impact and urgency | 100% (15/15) |
| Create and escalate critical tickets | 100% (6/6) |
| One question at a time | 100% (6/6) |
| Update or reopen duplicate tickets | 100% (9/9) |
| Confirm before writing | 100% (3/3) |
| Analyst handoff | 100% (3/3) |
| IT scope | 100% (2/2) |
| Rule adherence | 100% (1/1) |

## Deploy

The [hosted demo](https://nexo-assist-web-live-andre-kw4kdidalbp3dpnb.andrebpessoa09.workers.dev) runs on Cloudflare. Alchemy provisions the D1 database, API Worker, and static frontend from `packages/infra/alchemy.run.ts`.

1. Set `BETTER_AUTH_SECRET`, `SEED_TOKEN`, `DEV_SEED_ENABLED=false`, and `CORS_ORIGIN` in `apps/server/.env.production.local`. Add the model key there for live inference.
2. Set `ALCHEMY_PASSWORD` in `packages/infra/.env.local` and run `bun run deploy`. On the first deployment, use the assigned frontend URL for `CORS_ORIGIN` and deploy again.
3. With `SERVER_URL` and the matching `SEED_TOKEN` in your environment, run `bun run db:seed`. The script calls the protected `/admin/seed` endpoint.

Alchemy stores sensitive values as Worker secrets and encrypts its state. Model requests run on the server. Per-user and daily model quotas are enforced through D1 across Worker instances. New requests over the limit receive HTTP 429. The defaults are 10 messages per minute per user (`RATE_LIMIT_PER_MINUTE`) and 400 model calls per UTC day (`LLM_DAILY_LIMIT`).

## Trade-offs

The simulated ticket service shares the API Worker to simplify local development. Chat uses server-sent events, while the analyst console polls every three seconds. The fixed confidence threshold is easy to inspect but may escalate cases the model could handle. Help articles use in-memory ranking over a small collection and can miss synonyms. The desktop, light-theme interface and seeded login are designed for demonstration.

## Future work

Compare repeated live evaluations across models, explore semantic search for help articles, and serve the API and frontend on the same domain for browsers that restrict cross-site cookies.
