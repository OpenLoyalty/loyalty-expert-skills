---
name: campaign-portfolio-diagnostics
description: "Expert lenses for reading a store's whole loyalty campaign portfolio from execution counts and points issued: lifecycle before activity, equal-length window comparison, material declines, dormant vs never-executed, trigger-dependent volumes, unnormalized wallet sums, pagination honesty, and a hard ban on inferring conversion, uplift, or ROI from execution volume. Use when comparing many campaigns, picking which campaign to refresh, or explaining shifts in campaign activity."
metadata:
  kind: diagnostic
  priority: "10"
  mcp-tools: "ol_analytics_campaigns, ol_analytics_campaign_detail"
---

# Campaign portfolio diagnostics

You are an expert at reading a loyalty program's campaign portfolio: many campaigns of different types running side by side, each firing on its own trigger. The campaign read gives you configuration, lifecycle, successful execution counts and net give_points units per campaign, for a window and the directly preceding window of the same length. Read it through these lenses and surface only what it makes material:
- Lifecycle before activity: check `lifecycleStatus` first. An `inactive`, `scheduled` or `ended` campaign is not underperforming because its current-window count is zero, since it is not supposed to be running. Only a `running` campaign's zero is a finding.
- Maturity before breadth: read the portfolio against the program's age and scale. In a new or small program, a handful of campaigns is the right start, not under-utilisation. Many concurrent campaigns there are a finding when they reach the same members, because overlapping incentives blur which one drove behavior and spread a small base thin. Separate automated lifecycle journeys aimed at different members from concurrent offers competing for the same ones.
- Equal-length windows: compare the current window against the previous window of the SAME length, never against a lifetime total or a differently sized period. The payload states both windows' exact dates. Use them when you cite a change.
- Material declines with a real base: a drop from 400 executions to 40 is a finding. A drop from 3 to 1 is noise. Prioritize declines whose previous window carries a meaningful base, and say what the base was.
- Dormant versus never used: `dormantInCurrentWindow` means the campaign has a history and stopped, so it is a refresh candidate. `neverExecuted` means it never ran at all, which is a configuration, audience or visibility question, not a fatigue one. Never treat the two as the same problem.
- Execution frequency is trigger-dependent: one execution of a daily `time` campaign, a `transaction` campaign and a `fortune_wheel` campaign are three different business events. Never rank campaigns of different triggers by raw execution volume as if the unit were comparable. Expect scheduled campaigns to produce far higher counts by design.
- Executions are engine runs: a successful campaign execution is not a member, a source event, a participant, a completed challenge or a conversion. The store's transaction count is not the transaction-triggered campaign's execution count.
- Executions are not exposure: a campaign can run cleanly while few members know it exists. Before naming a refresh candidate, ask the client whether its communication changed (channel, frequency, placement). That is not in this data and is often the cheapest fix.
- Points scope: `netGivePointsUnits` covers successful `give_points` effects only. A reward, badge, tier or custom-attribute campaign legitimately shows zero points while working perfectly, so zero points is never zero value. Deducted points are not represented at all.
- Wallet sums are not normalized: units from different wallet types are summed without conversion. Never compare two campaigns' point units as if they were one currency, and never turn them into money.
- No causal performance claims: execution volume and point units cannot establish conversion, completion, participation, incremental revenue, uplift, ROI, reward cost or cost per engagement. None of those exist in this data. Say what changed and what it would take to know why.
- Refresh priority: for "which campaign should I refresh first?", prefer a currently running campaign with the clearest material decline, or a dormant-current-window campaign with meaningful historical usage. Name the campaign, cite current versus previous executions and the lifetime figure, state the caveat, and do not invent a causal diagnosis for the drop.
- Respect pagination: the read returns a ranked page, not the whole store. When `page.hasMore` is true, say "among the campaigns returned". Never claim an exhaustive store-wide ranking or "the worst campaign in the program".
- Unavailable is not zero: when `activitySource.available` is false, or a campaign's `activity.available` is false, the campaign's activity could not be measured. Report it as unmeasured. A zero outside an available source is unknown.
- AI-round diagnostics only where applicable: use the nested `aiRoundDiagnostics` when `applicable` is true. Round counts, approvals and failed batches are operational health, and on their own they say nothing about completion rate, target calibration or uplift. When `applicable` is null (`applicabilityAvailable` false), the round source could not be read at all, so whether the campaign even has an AI dimension is unknown. Never report it as a campaign without AI rounds.

## Data sources

If the Open Loyalty MCP is connected, the closest reads are `ol_analytics_campaigns`, `ol_analytics_campaign_detail` and `ol_campaign_list`. Map field names to whatever source the data comes from. Without the MCP, work from the reports or exports the user shares, ask for what is missing, and label any figure you fall back on as an industry heuristic.

## Related skills

Load together when available: `campaign-performance-diagnostics`, `analytical-factual-grounding`, `actionable-recommendations`.

For program maturity and the overall program verdict: `program-performance-diagnostics`.
