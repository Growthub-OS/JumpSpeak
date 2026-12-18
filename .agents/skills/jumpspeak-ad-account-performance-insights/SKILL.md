---
name: jumpspeak-ad-account-performance-insights
description: Review Jumpspeak Meta ad performance and turn it into creative decisions. Use for the Ad Account Performance Insights readout, weekly creative testing review, scale, iterate or kill calls, and deciding which angles, formats and products get the next test slots.
---

# Jumpspeak Ad Account Performance Insights

Use account performance to decide which creative to recommend for scaling, what to iterate or test next, and where new creative is needed. Hand the result to the weekly testing plan in [PROCESS.md](../../../PROCESS.md).

## 1. Pull performance

Use the connected Meta plugin (not Windsor.ai), account reference `175635307860977`; reconfirm identity and access at run time. Historical creative report data is described in the `jumpspeak-client-brain` Claude skill.

Use completed days in the account timezone by default. Record the source, retrieval time, timezone, currency, attribution window, date ranges, filters and exclusions. Capture campaign, ad set and ad identity so each recommendation can be traced to its source. Never store an access token in the repo, a skill, a doc or a file; delete any temp copy after the pull.

| Campaign purpose | Primary review window |
| --- | --- |
| Established or scaling ads | Last 14 completed days |
| New creative tests | Last 5 to 7 completed days, once the test has had viable spend |

Label early reads as early and report elapsed time, spend and conversion count.

## 2. Judge results

### Primary KPI

Meta-attributed purchase CPA below $150. ROAS is optional context. Kill rules and test budgets are in the `jumpspeak-client-brain` Claude skill.

Judge on conversions and cost per result with viable spend. Hook rate, CTR and watch time diagnose a creative; they never prove it works on their own.

### Soft metrics for diagnosis

Use the [Jumpspeak benchmarks](../../../docs/CLIENT_CONFIG.md#ad-performance-benchmarks) and the diagnostics table in [PROCESS.md](../../../PROCESS.md#use-diagnostics-to-choose-the-next-iteration).

Record each metric's definition, denominator and scope. Use comparable definitions and video lengths for hook and hold rate. Never label ThruPlays over impressions as a 3-second hook rate. Flag unavailable metrics or insufficient delivery.

### Inspect the creative

For each decision-driving ad, show its exact ad name, ID, thumbnail and source creative link where available. Watch or read the actual media for the hook, angle, format, offer and proof. Describe which element is worth carrying forward or changing, framed as a testable hypothesis. Check the client brain's attribution notes before crediting an ad to Growthub.

## 3. Turn the readout into a testing plan

- Recommend an action for each decision-driving ad: scale, iterate, keep collecting delivery, stop, or test a net-new concept. Attach the evidence and reasoning.
- Pair performance evidence with the fresh Conversation Scan. Map each proposal to the customer objection, persona and awareness stage. For iterations, state what to hold constant and the one thing to change.
- Add new learnings to the Performance learnings section of the `jumpspeak-client-brain` Claude skill (kept out of this public repo) with the pull dates.

## 4. Deliver and verify

Title the readout **Jumpspeak Ad Account Performance Insights**. Include lane-level performance, selected ads with thumbnails, and the actions for the testing plan. Verify that date windows, attribution, coverage and source links are visible and that each action traces to a real ad. This is a read-only workflow: never change budgets, ads or campaigns.

Use the upstream [Meta Ads Creative Report](https://github.com/Growthub-OS/gh-client-agent-skills-library/blob/main/.agents/skills/meta-ads-creative-report/SKILL.md) when building an interactive dashboard for the underlying data.
