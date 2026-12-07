# Agent architecture (first proposal)

Status: proposal for discussion (Issue: agent architecture decision). December 7, 2026.

## Short answer

- **Start with one owner-facing agent, not a router with industry sub-agents.** Industry differences are mostly *knowledge* (tools, vocabulary, typical problems), not *behavior*. One agent that pulls the right industry knowledge at the right time is faster, cheaper, easier to test, and doesn't lose context between handoffs.
- **Add a small, fast "tagger" that runs alongside it** to label industry, problem category and sensitive data. It decides which knowledge to load. It doesn't hand the conversation off.
- **Put specialist agents behind the scenes,** where speed doesn't matter: saving records, drafting proposals, planning builds, monitoring client agents, rolling up insights.
- **Yes, start building the agent's knowledge now.** Day-one quality depends far more on a good library of problems, tools and playbooks than on the architecture.

## Why not a router plus industry sub-agents (yet)

| Concern | Router + sub-agents | One agent + knowledge lookup |
|---|---|---|
| Wide net (any industry) | Misroutes are common when the industry is unclear or the problem spans industries | Handles mixed and unclear cases naturally |
| Speed | Each handoff adds another model call, often 1 to 3+ seconds | One main call per turn |
| Context | Handoffs can drop details the owner already gave | Full conversation stays in one place |
| Testing | Every sub-agent and the router need their own tests | One prompt, one test set |
| Maintenance | Many prompts to keep consistent in tone and offers | One voice, one offer logic |
| Where it wins | Very different jobs, regulated domains, or too many tools for one agent | Most of what we need at launch |

**When we'd split it later:**
- Tests show the single agent underperforms in a specific domain (for example, healthcare offices where privacy rules change the advice)
- The agent needs more than about 15 to 20 tools, making mistakes more likely
- Clearly different jobs appear, such as "new visitor asking a question" vs "paying client asking for support". Route those by **who the user is** (a simple rule), not by a model guess.

## The pieces

```
                         OWNER-FACING (must be fast)
 Owner message
      |
      +--> Tagger (small, fast model, runs in parallel)
      |      industry, problem category, urgency, sensitive-data flag
      |
      +--> Knowledge lookup (in parallel)
      |      similar past problems, industry primer, matching playbooks,
      |      tools the owner already uses and their built-in AI features
      v
 Concierge agent (strong model, streaming)
   - answers, or asks ONE follow-up question when something important is missing
   - recommends: DIY steps, tools they already own, other tools, our service
   - tools it can call: look up tool details, look up our service and price,
     save answer / capture email, book a call
      |
      v
 Answer streams to the owner
 ............................................................................
                        BEHIND THE SCENES (no one waiting)
 After each conversation:
   - Record keeper: redacts, writes the anonymized problem record
   - Lead scorer: urgency, fit with our services, consent status
 For the team (admin dashboard):
   - Proposal drafter: scope, tools, price, timeline from playbooks
   - Build planner: per-client setup checklist and a client CLAUDE.md for builds
   - Support helper: suggested replies to client questions
 Ongoing:
   - Agent monitor: checks client agents, alerts us when something breaks
   - Insights builder: nightly rollups, only groups of 10+ businesses
   - Library curator: suggests new or improved playbooks from recent conversations (a human approves)
```

## Speed and wait time

What owners will feel:

| Moment | Target |
|---|---|
| First words of an answer appear | Under about 1.5 seconds |
| A short follow-up question | Under about 3 seconds total |
| A full first answer finishes streaming | About 8 to 15 seconds is acceptable if words appear right away |

How we get there:
- **Stream every response.** Owners tolerate a 10-second answer if it starts immediately.
- **One main model call per turn.** Every extra model call in a row adds noticeable delay. Run the tagger and knowledge lookup at the same time, not one after another.
- **Ask first when unsure.** A quick, specific follow-up question feels fast and leads to a better answer than a long, generic one.
- **Reuse the big, unchanging part of the prompt** (instructions, service catalog) with prompt caching. This cuts both delay and cost.
- **Match the model to the job.** Small, fast models for tagging and redaction; the strongest model only for the owner-facing answer; background jobs can run in batches.
- **No live web search during an answer.** Use our own tool catalog, kept fresh by a background job. Live search is slow and unpredictable.
- **Do the paperwork after.** Saving records, scoring leads and drafting proposals happen once the owner has their answer.
- **Set limits and fallbacks.** Time limits on every call, a simpler fallback answer if something fails, and caps on conversation length (see free limits issue).
- **Track it.** Time to first word, total time, and cost for every conversation, from day one.

## What the agent needs on day one

Architecture matters less than knowledge. Start building these now, as plain files in the repo (`knowledge/`), so they can be reviewed and improved like code:

1. **Problem playbooks** (30 to 50 to start): for each common problem, the symptoms owners describe, the questions to ask, DIY steps, tool options, our service, and typical results. Seed from owner interviews, public sources and our own experience (Cravin, Taskbar IT clients).
2. **"Tools they already own" guide** (the heart of the bridge idea): for the platforms owners most often use (Google Business Profile, Google Workspace, Microsoft 365, QuickBooks, Square, Toast, Shopify, Clover, popular booking tools), what AI and automation features exist, what they cost, whether they're on by default, and how to turn them on.
3. **Tool catalog** (100 to 200 tools): category, price, who it fits, what it connects to, setup effort, and whether we resell it.
4. **Industry primers** (15 to 20 industries): typical tools, workflows, common problems, words owners use, and rules that matter (for example, patient privacy for medical offices).
5. **Our service catalog**: what we offer, prices, guarantee, what's included.
6. **Rules**: privacy, when to suggest a human, what we won't advise on, how to talk about competitors and partners fairly.
7. **Test set**: 50 to 100 realistic owner problems across industries, with what a good answer must include. Run it before every change to instructions or knowledge.

Freshness: prices and features change constantly. Plan a monthly review of the tools guide and catalog, with a background job flagging changes.

## Open questions
- Which model(s) for the concierge and the tagger (cost vs quality)? Decide with real test results.
- How much memory of returning owners do we keep, and how do we let them see and edit it?
- Do we connect to owners' tools (for example, Square's connection for outside assistants) inside the free experience, or only for paying clients? Recommendation: paying clients only at first.
