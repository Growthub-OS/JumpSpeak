---
name: jumpspeak-customer-personas
description: Build, refresh or audit Jumpspeak customer personas for creative strategy. Use for persona maps, buyer and discovery research across social, search and AI, creative coverage gaps, first-party customer evidence and persona-led testing plans.
---

# Jumpspeak customer personas

Build each persona around a purchase decision. Identify what started the search, what the buyer wants, what might stop the purchase, and what proof would help. The same person can enter several buying situations.

## Current persona baseline

Seven buyer situations from PROCESS.md: Deadline-Driven Traveler; Relationship Bridge-Builder; App-Graduate / Speaking Plateau Learner; Private-Practice / Low-Social-Energy Learner; Midlife Self-Renewer; Career-Mobility English Speaker; Skeptical AI-App Buyer. Behavioral overlays and awareness stages are in PROCESS.md section 3. Status: research-led, not validated by purchase cohort data.

Treat these as the starting map, not settled fact. Update their status as evidence arrives and record the change in [PROJECT_STATUS.md](../../../PROJECT_STATUS.md).

## 1. Scope the evidence

- Read [WORKFLOW.md](../../../WORKFLOW.md), [PROCESS.md](../../../PROCESS.md), the `jumpspeak-client-brain` Claude skill (kept out of this public repo), the latest persona map and Conversation Scan, and the current testing plan in their authorized locations. Record product, geography when relevant, dates and source access.
- Reuse the canonical Conversation Scan linked in PROCESS.md. Use the client's normal scan window for a weekly refresh. For a baseline, use a declared longer lookback suited to the evidence, such as roughly 90 days of category or ad history.
- Include exact products and relevant formats, with enough exposure to distinguish a coverage gap from a thin audit. Note which campaigns, channels and source types were unavailable.

## 2. Research discovery and purchase behavior

| Source | Inspect | Record |
| --- | --- | --- |
| First-party buyer language | Jumpspeak ad comments, reviews, post-purchase or intake responses, support reasons when authorized | Short quote or labeled paraphrase, evidence ID, source, date, product or context, and objection. Attribute a remark to a buyer only when supported. |
| Public social | Relevant Reddit threads, TikTok or YouTube videos and comments, accessible Instagram or Facebook comments | Observed buyer wording separately from creator hooks, captions and hashtags. Record video and comment access separately. Keep snippet-only material as a research lead. |
| Search | Explicit product, problem and situation queries. Competitor pages, review pages, guides and visible result formats. | The exact query, date and locale. Label suggested searches as candidates. Report volume or momentum only with supporting measurements. |
| AI discovery | Public examples of people asking AI assistants about this category | Label public examples, commercial demos and proposed prompts distinctly. |
| First-party sales or booking data | purchases, trials and quiz completions when the client shares them | Exact grouping, period, sample and denominator. |
| Paid creative | Use [Ad Account Performance Insights](../jumpspeak-ad-account-performance-insights/SKILL.md). Inspect the creative, opening, proof, landing page and message. | Ad name, product, lane, primary persona and message, awareness stage, spend, conversions, cost per result, date range and attribution. |

Customer statements establish the reported motive or objection. Transactions establish what sold. Ads establish which messages received delivery and how the creative performed. Treat links between those sources as hypotheses until the data joins them.

Treat a job, income, age, family situation or routine as a casting hypothesis unless directly supported. Casting must still follow the client brain (for example age ranges, AI-talent rules and who may appear on screen). Avoid segment sizes or demographic certainty based on a few comments, ad delivery or purchases.

## 3. Deliver the map and testing handoff

- Give each persona a buying trigger, desired outcome, purchase objection, candidate product or offer, required proof, awareness stage for the proposed message, existing coverage and a testable gap. Include source IDs, dates, confidence and what evidence would change the assessment.
- Map existing creatives to personas and link their evidence. Label what's addressed, under-addressed or unverified. Keep queued, launched and measured work distinct.
- Translate the priority gaps into testing cards with product, persona, awareness stage, hook, proof, what to hold constant and decision criteria. Use Foreplay for execution references. Hand each card to [Jumpspeak Emotional Triggers](../jumpspeak-emotional-triggers/SKILL.md) before briefing.
- Record the next validation needed: why the buyer bought, who it was for, what nearly stopped them.

## Repository boundary

Commit reusable methodology and templates only. Keep live account data, private artifact links, raw customer records and credentials in their authorized systems.
