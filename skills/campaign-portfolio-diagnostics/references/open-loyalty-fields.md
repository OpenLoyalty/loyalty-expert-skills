# Open Loyalty campaign payload: field guide

How the fields in the Open Loyalty campaign analytics reads (`ol_analytics_campaigns`, `ol_analytics_campaign_detail`) map to the lenses in `../SKILL.md`, and the trap each one carries. The payload gives, per campaign, its configuration, lifecycle, successful execution counts and net points credited, for a current window and the directly preceding window of the same length.

## Field map

| Field | Lens | Read it as | Do not infer |
|---|---|---|---|
| `lifecycleStatus` | Status before activity | `running` is live. `inactive`, `scheduled` and `ended` are not meant to run in the window. | A zero on anything but `running` is not underperformance. Only a `running` campaign's zero is a finding. |
| Current and previous window dates | Equal-length windows | Both windows are the same length and their exact dates are stated in the payload. Cite them with any change. | Do not compare against the lifetime figure or a period of another length. |
| Successful execution counts | Units depend on the trigger; runs are not exposure | Engine runs that completed successfully. | An execution is not a member, a source event, a participant, a completed challenge or a conversion. The store's transaction count is not a `transaction`-triggered campaign's execution count. |
| Lifetime execution figure | Refresh priority | Context for how much use a campaign has had. | Not a comparison base for the current window. |
| `dormantInCurrentWindow` | Stopped versus never started | Has history, ran nothing this window: a refresh or fatigue candidate. | Not the same problem as `neverExecuted`. |
| `neverExecuted` | Stopped versus never started | Has never run: a configuration, audience or visibility question. | Not fatigue. |
| Trigger type (for example `time`, `transaction`, `fortune_wheel`) | Units depend on the trigger | A daily `time` campaign fires on schedule and produces high counts by design; `transaction` fires per qualifying purchase; `fortune_wheel` per play. | Do not rank campaigns of different triggers by raw execution volume. |
| `netGivePointsUnits` | Points issued is a partial value measure | Net units from successful `give_points` effects only. | Reward, badge, tier and custom-attribute campaigns legitimately show zero points while working, so zero points is not zero value. Deducted points are not represented. Units from different wallet types are summed without conversion: never compare two campaigns' units as one currency, and never turn them into money. |
| `page.hasMore` | Partial reads stay partial | `true` means the read returned one ranked page. | Say "among the campaigns returned". No exhaustive store-wide ranking, no "worst campaign in the program". |
| `activitySource.available` | Partial reads stay partial | `false` means activity for the whole read could not be measured. | Report it as unmeasured. A zero outside an available source is unknown. |
| Per-campaign `activity.available` | Partial reads stay partial | `false` means that campaign's activity could not be measured. | Same as above, for that campaign. |
| `aiRoundDiagnostics` | Operational logs are not outcomes | Use it only when its `applicable` is `true`. Round counts, approvals and failed batches describe operational health. | On their own they say nothing about completion rate, target calibration or uplift. |
| `aiRoundDiagnostics.applicable` = `null` with `applicabilityAvailable` = `false` | Operational logs are not outcomes | The round source could not be read, so whether the campaign has an AI dimension at all is unknown. | Never report it as a campaign without AI rounds. |

## What none of these fields establish

Execution volume and point units cannot establish conversion, completion, participation, incremental revenue, uplift, ROI, reward cost or cost per engagement. None of those exist in this payload. Report what changed, then say what it would take to learn why (communication history, eligible audience size, rule edits, a holdout).

## Refresh question on this payload

For "which campaign should I refresh first?", prefer a `running` campaign with the clearest material decline from a meaningful previous-window base, or a `dormantInCurrentWindow` campaign with meaningful lifetime usage. Name it, cite current against previous executions with the window dates and the lifetime figure, state the caveat, and do not invent a cause for the drop.

## Related reads

`ol_campaign_list` gives configuration (trigger, dates, audience rules) when the analytics read does not; use it for the coverage map and the overlap check. For per-round challenge results, `ol_campaign_get_leaderboard` and `ol_member_get_challenge_progress` belong to `campaign-performance-diagnostics`.
