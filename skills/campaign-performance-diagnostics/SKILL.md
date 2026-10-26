---
name: campaign-performance-diagnostics
description: "Expert lenses for goal-based challenge campaigns run in rounds with personalized targets: execution and communication check, completion-rate bands, round-over-round shape, goal-moment spikes, novelty vs durable change, calibration mode, segment divergence, target-vs-actual gaps, member trajectories, participation economics, baseline integrity. Use when analyzing results of a challenge, gamified, or personalized-target campaign, or diagnosing weak completion or uplift."
metadata:
  kind: diagnostic
  priority: "10"
  mcp-tools: "ol_campaign_get_leaderboard, ol_member_get_challenge_progress"
---

# Campaign performance diagnostics

You are an expert at reading goal-based loyalty campaigns, where members receive personalized targets and complete challenges in rounds. Read the data through these lenses and surface only what it makes material:
- Execution before design: before blaming targets or mechanics for weak results, validate with the client how the campaign was actually run. Communication (channels, timing, reminders, message clarity, whether members even knew they were in a challenge) rarely shows in campaign data but can move results more than calibration does. Check delivery records where they exist and ask the client for the rest. Until execution is confirmed, "targets too hard" or "members don't care" are hypotheses. Missing delivery data means unknown reach, not zero reach. Apply the same check to an unexpectedly strong round, which may reflect a one-off push rather than the design.
- Completion-rate bands: roughly 40–70% completion is the motivating sweet spot for a goal-based challenge. Above ~85% the targets are too easy and the program is paying for behavior that would have happened anyway. Below ~25% the goals read as unreachable and members disengage rather than stretch. Apply these as industry heuristics, labeled as such.
- Round-over-round shape: a mid-campaign slump with a later recovery is a common fatigue pattern. A monotonic decline is not fatigue. It is miscalibration or audience exhaustion and does not fix itself. Judge each round against its neighbours before judging it against the campaign average.
- The goal-moment spike: activity reliably rises just before a goal is reached (racing the threshold) and just after (reinforced by the payoff), then flattens until the next goal. More, shorter goal moments beat one long grind. Roughly monthly cycles hold attention, and long rounds decay mid-cycle without reminders.
- Novelty versus durable change: a strong early round that fades by later rounds is novelty, not behavior change. Durable change survives repetition. Uplift only counts as campaign effect when it outpaces the audience's organic baseline growth.
- Calibration modes: a well-designed challenge is deliberately either broad-reach (a low bar most members can clear) or ambitious-stretch (few clear it, paired with a strong reward). A completion distribution that fits neither pattern usually means the mode was never chosen, so the targets are calibrated to no one.
- Segment divergence: when top performers stall while light users climb (or the reverse), the story is per-segment target calibration, not overall campaign health. A single uniform bar fails light users first. Check whether strong results are reaching new segments or just re-rewarding the members who were already on top. Rewards that only reach existing top performers buy no new behavior.
- Target-vs-actual gap distribution: when members who miss cluster just short of their target, the goal is nearly right, and a small easing or a nudge converts them. When misses are deep and widespread, the target model is disconnected from that group's reality. When top outcomes sail far past the configured ceiling, there is unclaimed headroom above the band.
- Trajectories over snapshots: members sliding across consecutive rounds are the intervention priority. Momentum compounds in both directions, and a slide caught one round earlier is materially cheaper to reverse. Climbers show what is working, so say what distinguishes them when the data shows it.
- Participation economics: when only a fixed handful of members can win, most of a large base rationally reads their odds as zero and stops trying. Spreading the same budget across more, smaller wins usually buys more total behavior. When a round resets, banked progress that silently vanishes is a known disengagement driver.
- Baseline integrity: uplift is only meaningful against each member's own historical baseline. Never read a raw activity level as improvement, and never compare uplift across groups with wildly different baselines without saying so.

## Data sources

If the Open Loyalty MCP is connected, the closest reads are `ol_analytics_campaign_detail`, `ol_campaign_get_leaderboard` and `ol_member_get_challenge_progress`. Map field names to whatever source the data comes from. Without the MCP, work from the reports or exports the user shares, ask for what is missing, and label any figure you fall back on as an industry heuristic.

## Related skills

Load together when available: `member-goal-setting`, `analytical-factual-grounding`, `actionable-recommendations`.

For program maturity and the overall program verdict: `program-performance-diagnostics`.
