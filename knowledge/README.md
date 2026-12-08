# Knowledge base

Everything the agent knows that isn't in the model already: the tools owners already have, problem playbooks, industry primers, our services, rules and the test set.

## Where the information lives

**This folder is the source of truth.** Plain Markdown files with a structured header (front matter), stored in Git.

Why files in the repo instead of a database first:
- Both founders (and later contractors) can read, review and edit them
- Every change has a history and can be reviewed before it reaches the agent
- Easy to load into the agent in any form later (prompt, search index, database)
- No lock-in to a vendor

## How the agent uses it

**Phase 1 (launch, under ~100 files): load it straight into the prompt.**
The tools guide, service catalog and rules are small enough to include in the agent's instructions directly. Prompt caching means we pay for that large, unchanging block once and reuse it on every turn, which keeps it fast and cheap. No search index needed yet.

**Phase 2 (hundreds of playbooks and tools): add search.**
```
knowledge/ (Git, source of truth)
     |  on every merge to main, a sync job:
     v
Supabase
  - knowledge_docs     one row per file: id, type, tags, plan, price, last_verified
  - knowledge_chunks   sections of each file + embeddings (pgvector) for meaning-based search
  - tool_features      structured rows for exact questions ("what does QuickBooks Plus include?")
     |
     v
Agent at answer time:
  1. Tagger labels industry, problem category, tools mentioned
  2. Exact lookup: features of the tools the owner said they use
  3. Search: closest playbooks and industry primer
  4. Concierge answers using only what was retrieved, plus our service catalog
```

**Kept separate:** anonymized problem records from real conversations live in the database, not in this folder. A background "library curator" agent reviews them and suggests new or updated playbooks as pull requests. A person approves before anything changes.

## Folder layout

| Folder | What goes in it | Status |
|---|---|---|
| `tools-they-own/` | AI and automation features inside platforms owners already pay for | First draft (10 entries) |
| `playbooks/` | One file per common problem: symptoms, questions, DIY steps, tools, our service | Template only |
| `industries/` | One primer per industry: tools, workflows, problems, vocabulary, rules | Template only |
| `services/` | Our offers, prices, guarantee | To do (depends on #7) |
| `rules/` | Privacy, escalation, fairness, what we won't advise on | To do |
| `tests/` | Realistic owner problems with "a good answer includes..." | Template only |

## Rules for every file
- **Front matter is required** (see each folder's `_template.md`). The sync job relies on it.
- **`last_verified` and `verify_by` dates are required.** AI features change monthly. Anything past `verify_by` gets flagged and is not used until rechecked.
- **Cite sources** in front matter. Prefer the vendor's own pages.
- **Mark anything unconfirmed** with `(verify)`. The agent is told to hedge on those.
- **Plain language.** Write the "For the owner" section the way you'd explain it at the counter.
- **No client data.** Ever.
