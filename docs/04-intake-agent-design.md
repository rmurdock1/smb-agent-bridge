# Intake agent design

## Goal

Understand a business problem well enough to (1) give the owner something useful for free and (2) tell us whether it is a play we can build with confidence. Ask as few questions as possible.

## Flow

1. **Open box.** "What is slowing your business down, or what do you wish ran itself?" Plain text.
2. **Quick profile** (only what we do not already know): type of business, team size, main tools (POS, booking, email, phone, accounting).
3. **Dynamic follow-ups.** The agent works through a checklist and only asks about gaps:
   - What exactly happens today, step by step?
   - How often? (daily, weekly, per customer)
   - Who does it and how long does it take?
   - What does it cost when it goes wrong? (missed sale, angry customer, late payment)
   - Where does the information live? (email, paper, POS, spreadsheet)
   - What would "fixed" look like?
   - Any sensitive data involved? (patients, payments)
   - Budget comfort and urgency
4. **Snapshot** shown to the owner: what is going on, top 1 to 3 opportunities, a DIY tip for each, and an honest note if AI is not the right fix.
5. **Routing**: DIY, book a paid assessment, or "this matches a play we run" with a price range.

## Opportunity score (internal)

Score each opportunity 1 to 5 on:

| Factor | Question |
|---|---|
| Frequency | How often does this happen? |
| Pain | Time or money lost each time |
| Repeatability | Same steps every time? |
| Data access | Can an agent reach the data (API, inbox, export)? |
| Risk | What happens if the agent gets it wrong? (lower is better) |
| Play fit | Does it match a play we already run? |

High score plus play fit means we raise it to "we can build this".

## Data we keep (problem record)

```
problem_id
created_at
vertical            e.g. restaurant, dental, salon
team_size_band      e.g. 1-5, 6-20, 21-50
tools               list
problem_summary     redacted, in our words
problem_category    taxonomy tag (lead capture, scheduling, billing, reviews, reporting, inbox, other)
frequency
estimated_cost_band
data_sources
sensitive_data_flag
opportunity_scores
recommended_play
route               diy | assessment | play | not_a_fit
consent_research    yes/no (can be used in anonymized reports)
consent_partners    yes/no (wants partner offers)
contact             only if they give it, stored separately
```

## Privacy rules for the agent

- Tell users up front: do not share customer, patient or payment details.
- Automatically redact names, phone numbers, emails and anything that looks like account or health info before storing.
- Store contact details apart from problem records.
- Medical or financial clients: no protected data in the intake at all; real builds only with tools that sign the required agreements (for example a HIPAA business associate agreement).

## Build notes (first version)

- Start with a hosted form plus an AI step behind it, or a simple chat page.
- A short system prompt with the checklist above, plus a structured JSON output for the problem record.
- Rate limits and a cheaper model for early turns to keep costs down.
