# Agent design

## Goal

Give the owner a useful answer right away, ask follow-up questions only when they make the answer better, capture an anonymized problem record, and offer ways we can help.

## Experience

1. **One prompt box.** "What problem do you want AI to solve for your business?" Clean, modern, no form fields up front.
2. **Instant answer.** The agent answers right away with what it knows.
3. **Smart follow-ups.** When the answer would improve, the agent asks one or two questions at a time, for example:
   - What kind of business is it, and roughly how many people?
   - What city and state?
   - What tools do you use today (POS, booking, email, spreadsheets)?
   - How often does this happen, and what does it cost you when it goes wrong?
   - What would "fixed" look like?
4. **The answer includes:**
   - What is going on, in plain words
   - DIY steps and recommended tools (with rough costs)
   - "We can build this for you": one-off or subscription, with a price range
5. **Funnel hooks:** save or email the answer, get related tips, book a call, buy.

## The agent's three jobs

| Job | How |
|---|---|
| Answer well | Language model plus lookup of similar past problems and our playbook answers |
| Ask the right questions | A checklist of missing details (industry, size, location, tools, frequency, cost, data, goal); ask only about gaps |
| Capture data | Turn every conversation into a structured, anonymized problem record |

## Learning loop

1. Store each anonymized problem record with tags.
2. On new questions, find similar records and the answers and services that worked.
3. Every week or two, review the top problems and improve the playbook answers.
4. Track which answers lead to saves, calls and purchases, and favor those.

## Problem record (anonymized)

```
problem_id
created_at
industry            e.g. restaurant, salon, dental, landscaping, retail
size_band           1-5, 6-20, 21-50, 51-200
city
state
problem_category    lead capture, scheduling, customer service, billing,
                    reviews and marketing, reporting, inventory, hiring, inbox, other
problem_summary     short, redacted, in our words
tools_mentioned
frequency
cost_band
solution_offered    diy | tool | our_service | custom
outcome             saved | emailed | call_booked | purchased | none
helpful_rating
```

Contact details (if given) are stored separately and never included in insights.

## Insights we can produce

- Number of businesses facing each problem category, by industry
- Same, by city and state
- Trends over time (what is rising)
- Which solutions owners pick

**Rule:** only show a number when the group has at least 10 businesses. Otherwise merge into a wider area or category.

## Privacy rules

- Tell users not to share customer, patient or payment details.
- Automatically redact names, phone numbers, emails, addresses and account or health info before storing.
- Plain-language notice: we learn from anonymized, combined data and never sell individual conversations.
- Consent checkbox when an email is collected.

## Build notes (first version)

- Simple web page with a chat box.
- Language model with a system prompt, the follow-up checklist, and a structured output for the problem record.
- A database for problem records, with search over similar problems.
- Rate limits, bot protection, cost tracking per conversation.
- Email capture connected to an email tool for the follow-up funnel.
