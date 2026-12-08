# smb-agent-bridge (working name)

Bridge the gap between small business problems and agentic solutions.

A simple, modern prompt box asks business owners one thing: what problem do you want AI to solve? Our agent answers right away (like ChatGPT, but informed by problems other businesses have faced), asks follow-up questions when needed, and offers ways we can build the solution through a one-off build or a subscription. Every conversation is anonymized and added to a problem library, so we learn which problems are most common by industry and location.

> Inspiration: "Your software factory should optimize for quality not quantity." The front end collects quantity (a wide net of problems across every industry). The build side is about quality (a human team building the right agent, the right way, and keeping it running).

## Status

Idea stage. Brainstormed December 2026. Nothing built yet.

## What is in here

| File | What it covers |
|---|---|
| [docs/00-raw-notes.md](docs/00-raw-notes.md) | The original brainstorm, kept as written |
| [docs/01-concept.md](docs/01-concept.md) | The idea, cleaned up: who it is for, how it works, the flywheel |
| [docs/02-critique-and-risks.md](docs/02-critique-and-risks.md) | Honest list of flaws, how bad each one is, and how to get around it |
| [docs/03-business-model.md](docs/03-business-model.md) | How money comes in, with pricing guesses to test |
| [docs/04-intake-agent-design.md](docs/04-intake-agent-design.md) | How the agent answers, asks follow-ups, learns, and what anonymized data we keep |
| [docs/05-mvp-plan.md](docs/05-mvp-plan.md) | Phased plan, first experiments, success and kill criteria |
| [docs/06-market-scan.md](docs/06-market-scan.md) | What already exists and what the 2026 surveys say |
| [docs/07-hard-questions.md](docs/07-hard-questions.md) | Challenges to the current direction we need to answer together |
| [docs/08-alignment-and-data-bet.md](docs/08-alignment-and-data-bet.md) | Where we landed, differentiators, tiers, and how we test the data bet |
| [docs/09-competitors-and-differentiation.md](docs/09-competitors-and-differentiation.md) | Competitor map, ways to stand apart, threats |
| [design/README.md](design/README.md) | First-pass mockups: landing, answer, plans, owner dashboard, problem index |
| [docs/10-agent-architecture.md](docs/10-agent-architecture.md) | Proposed agent design, speed targets, and what the agent needs on day one |
| [docs/11-admin-and-data-views.md](docs/11-admin-and-data-views.md) | Requirements for the internal admin dashboard and data view |
| [knowledge/](knowledge/) | The agent's knowledge base: tools they already own (first draft), templates for playbooks, industries and tests |
| [docs/12-direction-week.md](docs/12-direction-week.md) | This week's plan: decisions to lock by Friday Dec 11 and first-version scope |
| [docs/research/](docs/research/) | Research: competitor follow-ups, data buyers and interview kit, owner interview guide |
| [docs/decisions.md](docs/decisions.md) | Decision log (proposed and agreed) |

## Open decisions and next steps

Tracked as GitHub Issues:

- **Decisions** (label `decision`): name, founders' agreement, data policy, free limits, guarantee, lead routing, starter services, positioning, 90-day checkpoint
- **Design** (label `design`): answer page flow, landing placeholder, mobile layouts
- **Next steps** (label `next-step`): founders' checklist, buyer and owner interview scripts, agent instructions, problem categories, tech plan, competitor follow-ups

## How we work in this repo

- Ideas and debates go in GitHub Issues. One idea per issue.
- When we agree on something, add it to `docs/decisions.md` with the date.
- Keep docs short. If a section grows past a page, split it into its own file.
