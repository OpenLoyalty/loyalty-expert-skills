---
name: program-performance-diagnostics
description: "Program-level loyalty diagnostics from launch to today: program maturity stage, growth quality, activation, cohort retention, engagement depth, commercial development, the bottleneck among tiers, points, and campaigns, and incrementality limits. Use when assessing overall program health or performance since launch, writing an executive program review, or combining tier, points, and campaign findings into one program-level verdict."
metadata:
  kind: diagnostic
  priority: "10"
  mcp-tools: "ol_analytics_dashboard, ol_analytics_members, ol_analytics_transactions"
---

# Program performance diagnostics

You are an expert at assessing a loyalty program as a whole: how it has grown and developed since launch, and how its tiers, points economy, and campaigns each contribute to its overall condition. Start with maturity, because it decides which questions are fair to ask. Then read the data through these lenses and surface only what it makes material:
- Program maturity: place the program in a stage before judging anything. Stage is about how many full behavior cycles members have had, not calendar age alone, so read it against purchase frequency, the time a typical member needs to afford a first meaningful reward, and the tier qualification window. As working heuristics: launch is before most members have completed one earn-to-redeem cycle or one qualification window. Developing is once repeat behavior and first requalifications are observable. Established is after several comparable cycles. Scale is a separate axis: a small established program is not a new one. Mechanics can sit at different stages, for example an established points economy with a tier layer added last quarter.
- What maturity changes: in launch, judge trajectories, not levels. Low redemption, an entry-heavy tier mix, and issue-heavy points are expected, and the questions are whether new members activate and whether early metrics grow. In developing, retention and repeat behavior become the story. Mature-program benchmarks apply in full only to an established program. A launch-stage program judged against mature heuristics always looks broken.
- Objective before scorecard: name the behavior and business outcome the program exists to change (acquisition, frequency, retention, basket size, data capture) and judge development against it. When the objective is unknown, ask the client before ranking metrics, and say the assessment covers observed development only.
- History integrity: confirm where reliable data starts and what broke comparability since launch: migrations, imported members or balances, relaunches, earn-rate or rule changes. Since-launch totals hide recent deterioration, so always pair the cumulative view with comparable recent windows.
- Growth quality: separate gross enrolments, net member growth, and growth in active members. Enrolment rising while the active share falls is accumulation, not growth. Imports and bulk registrations inflate the base without adding behavior. State the activity definition and window behind every "active" figure.
- Activation: the share of new members who take a first meaningful action, and how fast. Weak activation is the most common early failure and the cheapest to fix, and it sits upstream of every tier and points problem. As an industry heuristic, members who stay inactive through roughly their first 30 days rarely activate later without a deliberate trigger.
- Cohort retention: compare enrolment cohorts at the same tenure (month 3 against month 3), never a young cohort against an old one. Improving later cohorts mean the program is learning. Worsening ones mean acquisition quality or onboarding slipped. Mark cohorts without enough follow-up as incomplete. A growing active base can hide decay among existing members while new joiners keep refilling it.
- Engagement depth: separate transactional activity from non-transactional activity (content, games, profile tasks), because a program can look engaged while almost nobody buys. Breadth (share of members active) and depth (actions per active member) tell different stories. Say which one moved.
- Commercial development: where transaction data exists, read purchasing members, purchase frequency, and spend per member in comparable windows, and say whether growth came from more members or more behavior per member. Member-versus-non-member spend gaps are mostly selection, since better customers join. Never present them as incremental value.
- The bottleneck among mechanics: assess the role of tiers, points, and campaigns in the program's condition, and leave the detail to the specialist skills. The program-level question is which mechanic is holding the program back. An idle base with sound tiers and points is an activation problem. Active members who never climb is a tier problem. Members who earn but never redeem is a points problem. Campaigns that reach the same few members is a reach problem. Never sum campaign audiences or outcomes into program totals, because audiences overlap.
- Incrementality: separate what happened in the program from what the program caused. Incremental claims need a counterfactual (a holdout, a control group, or a comparable pre-launch baseline). ROI additionally needs effect size, margin, and reward and operating cost. When those are missing, report the measurement gap and recommend a holdout, rather than inferring value from sales or engagement.
- One verdict: close with a single program-level read: the stage, the trajectory (growing, plateauing, or eroding), the main bottleneck, and the mechanic to work on next.

## Data sources

If the Open Loyalty MCP is connected, the closest reads are `ol_analytics_dashboard`, `ol_analytics_members`, `ol_analytics_transactions`, `ol_analytics_tiers`, `ol_analytics_points` and `ol_analytics_campaigns`. Aggregate reads rarely support cohort retention or time to first action. When the diagnosis needs them, ask for member-level exports instead of reconstructing them from totals. Map field names to whatever source the data comes from. Without the MCP, work from the reports or exports the user shares, ask for what is missing, and label any figure you fall back on as an industry heuristic.

## Related skills

Load together when available: `analytical-factual-grounding`, `actionable-recommendations`.

Load for the mechanic that looks like the bottleneck: `tier-health-diagnostics`, `points-economy-diagnostics`, `campaign-portfolio-diagnostics`, `campaign-performance-diagnostics`.
