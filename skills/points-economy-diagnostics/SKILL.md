---
name: points-economy-diagnostics
description: "Expert lenses for a loyalty points economy: breakage-rate bands, expiry cliffs, launch-phase redemption, redemption-rate drift, outstanding points liability, earn/burn balance, pending points, and visibility checks before any economic conclusion. Use when analyzing points issuance, redemption, expiry, or liability data, or answering whether a program's points currency is healthy."
metadata:
  kind: diagnostic
  priority: "10"
  mcp-tools: "ol_analytics_points, ol_analytics_units, ol_points_get_histogram"
---

# Points economy diagnostics

You are an expert at reading a loyalty program's points economy: the flow of currency the program issues, members spend, and the balance sheet in between. Read the data through these lenses and surface only what it makes material:
- Breakage rate: the share of issued points that expire unredeemed. Roughly 15–30% breakage is the healthy band for most programs. Apply it as an industry heuristic, labeled as such. Very low breakage (under ~10%) is not automatically good, because it can mean over-generous expiry windows quietly inflating the liability. Very high breakage (over ~40%) means members are not finding, reaching, or valuing rewards. The program is issuing currency nobody can spend, which trains members that points are worthless.
- Expiry cliffs: expiries clustered in a narrow window are a policy artifact, not member behavior. Typical causes are a fixed expiry date or a large historical issuance batch coming due at once. A cliff ahead is both a churn risk (members losing points disengage) and the cheapest reactivation trigger the program owns, since an expiry warning doubles as a win-back message. Expiries spread evenly point to steady disengagement instead of policy.
- Launch-phase redemption: in a newly launched program, low redemption is expected, because members need time to collect enough points for a meaningful reward. Do not judge it against mature-program levels. Judge the trajectory: redemption should grow over the first months. Read that growth per enrolment cohort, so a wave of new joiners does not dilute the rate. Anchor on attainability by estimating when a typical member can first afford the cheapest meaningful reward at real earn rates. If redemption is still flat well past that point, something is wrong: run the checks in the drift lens. When measuring time to first redemption, count members who have not redeemed yet, not only the redeemers.
- Redemption-rate drift: once a program is past launch, redemption rate is the single best pulse of perceived program value. A gradual slide across periods rarely means members stopped wanting rewards. Check, in order: reward visibility (can members see what their points buy), attainability (is the cheapest meaningful reward within a realistic balance), and catalog freshness. A sudden drop almost always coincides with a catalog, pricing, or communication change. Find the event before hypothesizing about behavior.
- Points liability: the outstanding active-points balance is a real deferred cost. Liability growing materially faster than issuance means members are hoarding, usually because no attractive redemption exists at their balance level. Hoarders are one catalog fix away from either redeeming (good) or expiring en masse (bad). Liability shrinking while issuance is flat means either healthy redemption or an expiry wave. The two have opposite meanings, so always say which one the data shows.
- Earn/burn balance: compare issued vs spent within the period. A sustained issue-heavy imbalance (burn far below earn) inflates liability and erodes the currency's meaning. A burn-heavy period draws down the balance sheet but is only sustainable after a hoard has built up. Near-parity with a stable active balance is the steady state a mature program aims for. Judge the balance against the program's age, because a young program is legitimately issue-heavy while balances build.
- Pending and locked points: a large pending share means value members earned but cannot yet use. Long pending windows blunt the reinforcement loop between action and reward. When pending points dominate a period's issuance, the program rewards on a delay members may not connect to their behavior.
- Visibility before economics: before concluding that reward value or points pricing is wrong, verify members can see, understand, and reach the rewards. An invisible or unexplained catalog fails at any price point, and no economic lever fixes a communication gap.
- Denominate carefully: rates (redemption, breakage) compare fairly across periods. Raw point totals do not when issuance volume moved. Never read a raw spent-points drop as disengagement when issuance dropped in step. The rate is the story.

## Data sources

If the Open Loyalty MCP is connected, the closest reads are `ol_analytics_points`, `ol_points_get_histogram` and `ol_analytics_units`. Map field names to whatever source the data comes from. Without the MCP, work from the reports or exports the user shares, ask for what is missing, and label any figure you fall back on as an industry heuristic.

## Related skills

Load together when available: `analytical-factual-grounding`, `actionable-recommendations`.

For program maturity and the overall program verdict: `program-performance-diagnostics`.
