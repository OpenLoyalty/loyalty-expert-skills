# Loyalty Expert Skills by Open Loyalty

Loyalty-program expertise for AI agents, packaged as [Agent Skills](https://agentskills.io). Works in Claude Code, Claude.ai, the Claude API, Codex, Gemini CLI, Cursor and any agent that reads the open `SKILL.md` format.

## Start here: a free loyalty program audit

Ask your agent:

> Audit our loyalty program.

The `loyalty-program-audit` skill asks a few short questions and for whatever reports you can share (exports, CSVs or screenshots from any loyalty platform). It then writes a branded audit report you can print to PDF:

- where the program stands: maturity stage, trajectory and the main bottleneck,
- a scorecard for members and activation, tiers, points and rewards, campaigns, referrals and, when you share order value and margin, program economics,
- findings that keep your numbers, industry heuristics (marked ◆) and open questions apart,
- one primary play and at most two secondary plays, each with who, lever, why now and a success metric,
- the data gaps that would make the next audit sharper.

Aggregated numbers are enough. Leave out names, emails and other personal data.

## Skills

| Skill | Use it for |
|---|---|
| [`loyalty-program-audit`](skills/loyalty-program-audit/SKILL.md) | A full program audit with a written report. The entry point. |
| [`program-performance-diagnostics`](skills/program-performance-diagnostics/SKILL.md) | Overall development since launch: maturity, growth, retention, and which mechanic is the bottleneck |
| [`member-lifecycle-diagnostics`](skills/member-lifecycle-diagnostics/SKILL.md) | Finding the stage where members leak: enrolment to activation, first to second purchase, slowing, lapsed |
| [`tier-health-diagnostics`](skills/tier-health-diagnostics/SKILL.md) | Tier distribution, movement, thresholds, qualification rules, downgrade policy and per-tier benefit cost |
| [`points-economy-diagnostics`](skills/points-economy-diagnostics/SKILL.md) | Breakage, expiry, redemption, liability and earn/burn balance |
| [`reward-catalog-diagnostics`](skills/reward-catalog-diagnostics/SKILL.md) | Whether the reward catalog is attainable, valued, fresh and affordable |
| [`referral-program-diagnostics`](skills/referral-program-diagnostics/SKILL.md) | Whether referral buys retained customers or just sign-ups: reach, reward ceiling, pay-out event, abuse |
| [`campaign-portfolio-diagnostics`](skills/campaign-portfolio-diagnostics/SKILL.md) | Reading all live campaigns together: activity shifts, lifecycle coverage gaps, overlap, stacking and promotions that teach members to wait |
| [`campaign-performance-diagnostics`](skills/campaign-performance-diagnostics/SKILL.md) | Goal-based challenge campaigns run in rounds: completion, calibration, near misses, uplift and cost per incremental action |
| [`program-integrity-review`](skills/program-integrity-review/SKILL.md) | Rule bugs and abuse: double-paid multipliers, unconditional promos, return-window leaks, gaming |
| [`loyalty-program-design`](skills/loyalty-program-design/SKILL.md) | Whether a program makes sense, which mechanic, and a minimal first version with policies set before launch |
| [`loyalty-economics-modeling`](skills/loyalty-economics-modeling/SKILL.md) | The business case for an earn/burn/tier design: point value, reward cost, effective give, break-even lift, scenarios |
| [`loyalty-launch-readiness`](skills/loyalty-launch-readiness/SKILL.md) | Pilot, rollout waves, cutover, reading schedule and shutdown criterion |
| [`lapse-and-winback`](skills/lapse-and-winback/SKILL.md) | A lapse threshold from your own data and a win-back that does not turn into a standing discount |
| [`member-goal-setting`](skills/member-goal-setting/SKILL.md) | Personal stretch targets from each member's own history, including cold start and next-round calibration |
| [`tier-lifecycle-communications`](skills/tier-lifecycle-communications/SKILL.md) | Tier messages gated on what each member can realistically do: progress, tier-up, benefit reminders, pre-downgrade warnings, downgrade and save |
| [`analytical-factual-grounding`](skills/analytical-factual-grounding/SKILL.md) | Keeping facts, labeled heuristics and hypotheses apart in any loyalty analysis |
| [`actionable-recommendations`](skills/actionable-recommendations/SKILL.md) | Turning a diagnosis into one primary play plus up to two secondary plays |
| [`incrementality-measurement`](skills/incrementality-measurement/SKILL.md) | Keeping lift claims honest: holdout design, method ladder, sizing and kill condition |
| [`program-change-management`](skills/program-change-management/SKILL.md) | Any change that reduces what members hold: devaluation, expiry, threshold rises, tier removal |

The skills compose: the audit loads the diagnostics and guardrails it needs, and each skill lists the ones to pull in next. No program yet? Start with `loyalty-program-design` and `loyalty-economics-modeling`.

The skills are vendor-neutral: they work on exports from any loyalty platform, a spreadsheet, or an interview.

## Install

### Claude Code

```
/plugin marketplace add OpenLoyalty/loyalty-expert-skills
/plugin install loyalty-expert@loyalty-expert-skills
```

### Other agents

Copy or symlink the folders in `skills/` into your agent's skills directory, for example `~/.claude/skills/`, `~/.agents/skills/` or a project's `.claude/skills/`.

### Claude.ai and the Claude API

Zip one skill folder (for example `cd skills && zip -r loyalty-program-audit.zip loyalty-program-audit`) and upload it under Settings → Capabilities → Skills, or through the Skills API. The audit works best with the diagnostics and guardrails uploaded too.

## Already on Open Loyalty?

Connect the [Open Loyalty MCP](https://www.openloyalty.io/ai-labs/mcp?utm_source=claude-skills&utm_medium=ai-skill&utm_campaign=mcp-note&utm_content=readme) and these skills read your program data directly. The diagnostics attach themselves to the matching analytics calls. Without it, each skill may mention the MCP once per conversation, at the end of an answer; with it connected, they say nothing.

## About Open Loyalty

Open Loyalty is a loyalty platform for tiers, points, campaigns and gamification. To see a play from your audit built, launched and measured on it, [book a demo](https://www.openloyalty.io/book-a-demo-contact?utm_source=claude-skills&utm_medium=ai-skill&utm_campaign=loyalty-program-audit&utm_content=readme).

Industry numbers in these skills are heuristics from loyalty practice, labeled as such, not facts about any program. Outputs are directional analysis, not forecasts.

## License

MIT. See [LICENSE](LICENSE).

The Open Loyalty name and logo are trademarks of Open Loyalty Sp. z o.o. and are not covered by the MIT license.
