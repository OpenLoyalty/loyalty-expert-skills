# Report guide

The report is read by a loyalty or CRM lead and forwarded to their boss. It has to stand alone without the chat. Target four to six printed A4 pages; the length budgets below get you there. Cut words, not sections.

## Sections, in order

1. **Header.** Logo, "[Company] Loyalty Program Audit", program name, objective, date, and the data basis in one line (for example "Exports: members, tiers, points, Oct 2025 – Sep 2026 · Interview · 4 heuristics ◆").
2. **Verdict.** Four fields from `program-performance-diagnostics`: maturity stage, trajectory (growing, plateauing or eroding), the main bottleneck, and the primary play in one line. Then at most three sentences that justify them with the strongest numbers. When the data can't support a field, say so instead of guessing: trajectory "Not enough history" when there is no comparable earlier period, bottleneck "Unclear: data gaps" when no mechanic stands out. In that case the primary play may be a data play (see Judgement calls).
3. **Scorecard.** One row per area: Members and activation, Tiers, Points and rewards, Campaigns, Referrals, and Program economics when average order value and gross margin were given. Status (Healthy, Watch, Act, Not assessed) plus a one-line reason with a number. Leave out areas for mechanics the program does not run.
4. **Findings.** Per assessed area, one or two findings (three only for an area rated Act), each built the same way:
   - headline: the finding as a plain sentence with its number,
   - fact: what the data shows, with the counts behind every rate,
   - reference ◆: the industry heuristic it was read against, if any,
   - to verify: the hypothesis behind it and the evidence that would confirm or refute it.
   Skip any sub-part that does not apply instead of padding it.
5. **Recommendations.** Exactly one primary play and at most two secondary plays, each as who, lever, why now, success metric (`actionable-recommendations`). Each secondary play's order says when it starts (for example "second, once the primary play reads out"). One sequencing sentence says why the others wait. A play that reduces what members hold (shorter expiry, a higher threshold, a lower point value) names the members affected and the value they lose (`program-change-management`). Then a short watchlist for everything else.
6. **Data gaps.** What could not be assessed, and the specific report that would close each gap. This doubles as the to-do list for a sharper second audit.
7. **Method.** Sources and periods used, the activity definition, comparability breaks, data mismatches the user could not resolve, and approximations used. The template adds the heuristic legend and the "directional, not a forecast" line itself.
8. **Call to action.** The template's closing panel (delete it for Open Loyalty customers). Keep its wording.

## Length budgets

| Element | Budget |
|---|---|
| Stage, trajectory | 1–3 words |
| Main bottleneck | 6 words |
| Primary play (verdict line) | 15 words |
| Verdict summary | 3 sentences, about 60 words |
| Scorecard reason | 1 sentence, about 15 words |
| Finding headline | 1 sentence with its number |
| Fact | 2 sentences |
| Reference ◆, To verify | 1 sentence each |
| Play fields (who, lever, why now, success metric) | about 25 words each |
| Watchlist item, data gap | 1 line |

## Writing rules

- Every number comes from the user's data or interview, or is marked ◆. Interview-only numbers carry "as reported".
- Counts beside percentages: "12 of 40 members (30%)".
- One rounding style; totals that reconcile with their parts.
- Observed revenue and spend may be reported as facts. No uplift, incrementality or ROI figure unless the user supplied a measured result from a holdout or control group.
- Effective give and break-even lift (`loyalty-economics-modeling`) are requirements computed from stated inputs, not results. They may appear when average order value and gross margin were given; name the inputs beside the figure ("at 42 average order value and 35% gross margin, as reported").
- Name the mechanic in every recommendation (points multiplier, pre-downgrade outreach, first-action challenge), never "improve engagement".
- No banned verbs in recommendations: monitor, review, consider, keep an eye on, explore, look into.
- Short sentences. No exclamation marks, no emoji.

## Judgement calls

- **Maturity.** Use the stage definition in `program-performance-diagnostics`; do not set your own. In short, a cycle is one full earn-to-redeem cycle or one tier qualification window, and it counts only if it is comparable (no migration, relaunch or rule change inside it). Launch: less than one full cycle of history. Developing: at least one and fewer than three full cycles. Established: at least three full comparable cycles of history. Mechanics can sit at different stages; name the stage of the one that drives the verdict.
- **Data that ends before today.** Say the data end date in the header and Method. Don't extrapolate into the missing months. Count time-sensitive items (days to an expiry date) from today and say so.
- **Approximations.** When monthly aggregates force an approximation (breakage as 12 months expired ÷ 12 months issued, which mixes cohorts), use it, name it in Method, and call the figure directional.
- **Success-metric baselines.** No control group: compare against the same period a year earlier, or the previous period of the same length, and say the read is directional. When the play is big enough to justify a holdout, recommend one and size it with `incrementality-measurement`.
- **Routing a finding.** File each finding under the area where its cause lives, so every problem has one home. Never-activated and lapsed members go under Members and activation; an unreachable catalog under Points and rewards. A rule or abuse problem (a promotion that pays on every purchase, points that survive a return) goes under the area where the rule sits, usually Campaigns or Points and rewards, with "rule problem" in its headline.
- **Anonymous purchases.** If most transactions are not tied to a member, put that first in Members and activation and let it cap the confidence of every behavioral finding. Fixing identification can be the primary play.
- **Cost of free levers.** If a free lever raises reward cost (an expiry warning lifts redemptions and so liability burn), say so in the play's why-now or metric.
- **Dated events.** When a fixed date (a tier reset, an expiry batch) falls inside the primary play's window, fold the action it needs into the primary play or put it on the watchlist with its date. Don't launch a second play in the same window; the results would be unattributable.
- **Data plays.** A data-collection step may take a secondary slot when the primary play or a later decision depends on it, and the primary slot only when the data supports no other play. Phrase it as a concrete action with a date ("Export monthly tier flows before the 1 January reset"), never as monitoring.

## Status colours

The template maps status to a tag class: `tag-healthy`, `tag-watch`, `tag-act`, `tag-na`. Use exactly these four.
