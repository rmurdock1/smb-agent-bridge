# Admin dashboard and data view (requirements)

December 7, 2026. Two internal views the team needs from day one: one to **serve clients fast**, one to **see what we're learning**. AI does the first draft of nearly everything; a person reviews and approves.

## 1. Admin dashboard (serving clients)

### Stories
- As a founder, I want new conversations and leads ranked by how ready and how good a fit they are, so that I spend time on the right owners first.
- As a founder, I want an AI-drafted proposal for each lead, so that I can send a quote in minutes instead of hours.
- As a builder, I want a ready setup plan and client context for every job, so that any of us (or a contractor) can deliver it consistently.
- As a founder, I want to see every client's agents in one place with alerts, so that we catch problems before the owner does.

### What it includes
| Area | What it shows or does | AI's job |
|---|---|---|
| **Lead inbox** | New conversations with consent to follow up, ranked | Summary, fit score, urgency, suggested next step |
| **Client profile** | Business details, tools they use, access status, conversation history, services bought | Keeps a running summary |
| **Proposal builder** | Scope, tools, price, timeline, guarantee terms | Drafts from playbooks; we edit and send |
| **Job board** | Stages: new, scoped, proposed, won, building, live, maintaining | Flags stuck jobs |
| **Build workspace** | Setup checklist for the service, client notes, a generated client CLAUDE.md for AI-assisted builds | Drafts the checklist and CLAUDE.md |
| **Access handoff** | Which client accounts we have access to and how | No passwords stored in plain text; use a password manager or the platform's own staff or partner access |
| **Agent health** | Every live client agent: working, warning, broken | Monitors and alerts |
| **Support queue** | Client questions and requests | Suggested replies |
| **Results** | Before and after numbers per client (for case studies and the guarantee) | Monthly "what to automate next" report draft |
| **Billing** | Plan, status, guarantee window | Flags failed payments and renewals |

### Done when (first version)
- [ ] Lead inbox with AI summaries and ranking
- [ ] Proposal drafter that pulls from the service catalog
- [ ] Job board with stages
- [ ] Client profile with tools and access status
- [ ] Agent health list (even if checks are manual at first)

## 2. Data view (what we're learning)

### Stories
- As a founder, I want to see which problems come up most, by industry and location, so that we decide which services to build next.
- As a founder, I want to see the funnel from question to paying client, so that we know where owners drop off.
- As a founder, I want to see answer quality and cost per conversation, so that we keep the free experience good and affordable.

### What it includes
| Area | Metrics |
|---|---|
| **Volume** | Conversations by day, industry, city and state |
| **Problems** | Top categories overall, by industry, by location; rising and falling trends; sample (redacted) owner quotes |
| **Tools** | Tools owners already use, and how often they're underused (feeds the "set up what you own" service) |
| **Funnel** | Started, finished, email given, call booked, purchased; by industry and source |
| **Quality** | Helpful ratings, test-set scores, conversations escalated to a person |
| **Cost and speed** | Cost per conversation, time to first word, total response time |
| **Leads** | Consented leads by category and urgency (future partner offer) |
| **Library explorer** | Search anonymized problem records |

### Rules
- Internal view can show smaller groups; anything shared outside follows the 10+ businesses rule.
- No contact details in the data view; those stay in the admin dashboard.

### Done when (first version)
- [ ] Volume, problems and funnel charts
- [ ] Cost and speed tracking
- [ ] Library explorer with search
- [ ] Export of anonymized counts (for the sample report and partners later)
