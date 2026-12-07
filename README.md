# smb-agent-bridge (working name)

Bridge the gap between small business problems and agentic solutions.

Small and medium business owners describe a problem in plain language. An AI intake agent asks smart follow-up questions, gives them a useful snapshot of where AI could help, and, when the fix is something we can build well, offers to have us build and maintain it. Every conversation also teaches us which problems come up most, so we know which solutions to productize.

> Inspiration: "Your software factory should optimize for quality not quantity." The intake side collects quantity (lots of problems, lots of signal). The build side is about quality (a human team building the right agent, the right way, and keeping it running).

## Status

Idea stage. Brainstormed December 2026. Nothing built yet.

## What is in here

| File | What it covers |
|---|---|
| [docs/00-raw-notes.md](docs/00-raw-notes.md) | The original brainstorm, kept as written |
| [docs/01-concept.md](docs/01-concept.md) | The idea, cleaned up: who it is for, how it works, the flywheel |
| [docs/02-critique-and-risks.md](docs/02-critique-and-risks.md) | Honest list of flaws, how bad each one is, and how to get around it |
| [docs/03-business-model.md](docs/03-business-model.md) | How money comes in, with pricing guesses to test |
| [docs/04-intake-agent-design.md](docs/04-intake-agent-design.md) | How the dynamic question flow works and what data we keep |
| [docs/05-mvp-plan.md](docs/05-mvp-plan.md) | Phased plan, first experiments, success and kill criteria |
| [docs/06-market-scan.md](docs/06-market-scan.md) | What already exists and what the 2026 surveys say |
| [docs/decisions.md](docs/decisions.md) | Decision log (proposed and agreed) |

## Next decisions (needs both of us)

1. Pick a name.
2. Pick one or two starting industries (proposal: restaurants and small medical or professional offices).
3. Agree on the three "plays" we are confident building first.
4. Agree on the data policy (proposal: we never sell raw conversations, see decisions.md).
5. Each of us checks our day-job outside-work and IP policies.
6. Write a simple partnership agreement (who owns what, who does what, how money splits).

## How we work in this repo

- Ideas and debates go in GitHub Issues. One idea per issue.
- When we agree on something, add it to `docs/decisions.md` with the date.
- Keep docs short. If a section grows past a page, split it into its own file.
