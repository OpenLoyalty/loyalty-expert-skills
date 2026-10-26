# Loyalty Expert Skills by Open Loyalty

Loyalty-program expertise for AI agents, packaged as [Agent Skills](https://agentskills.io). Works in Claude Code, Claude.ai, the Claude API, Codex, Gemini CLI, Cursor and any agent that reads the open `SKILL.md` format.

## Start here: a free loyalty program audit

Ask your agent:

> Audit our loyalty program.

The `loyalty-program-audit` skill asks a few short questions and for whatever reports you can share (exports, CSVs or screenshots from any loyalty platform). It then writes a branded audit report you can print to PDF:

- where the program stands: maturity stage, trajectory and the main bottleneck,
- a scorecard for growth and activation, tiers, points and campaigns,
- findings that keep your numbers, industry heuristics (marked ◆) and open questions apart,
- one primary play and at most two secondary plays, each with who, lever, why now and a success metric,
- the data gaps that would make the next audit sharper.

Aggregated numbers are enough. Leave out names, emails and other personal data.

## Skills

| Skill | Use it for |
|---|---|
| [`loyalty-program-audit`](skills/loyalty-program-audit/SKILL.md) | A full program audit with a written report. The entry point. |
| [`program-performance-diagnostics`](skills/program-performance-diagnostics/SKILL.md) | Overall development since launch: maturity, growth, retention, and which mechanic is the bottleneck |
| [`tier-health-diagnostics`](skills/tier-health-diagnostics/SKILL.md) | Tier distribution, movement, thresholds and downgrade policy |
| [`points-economy-diagnostics`](skills/points-economy-diagnostics/SKILL.md) | Breakage, expiry, redemption, liability and earn/burn balance |
| [`campaign-portfolio-diagnostics`](skills/campaign-portfolio-diagnostics/SKILL.md) | Comparing many campaigns by executions and points issued |
| [`campaign-performance-diagnostics`](skills/campaign-performance-diagnostics/SKILL.md) | Goal-based challenge campaigns run in rounds |
| [`analytical-factual-grounding`](skills/analytical-factual-grounding/SKILL.md) | Keeping facts, labeled heuristics and hypotheses apart in any loyalty analysis |
| [`actionable-recommendations`](skills/actionable-recommendations/SKILL.md) | Turning a diagnosis into one primary play plus up to two secondary plays |
| [`member-goal-setting`](skills/member-goal-setting/SKILL.md) | Computing personalized member targets |
| [`tier-lifecycle-communications`](skills/tier-lifecycle-communications/SKILL.md) | The five-trigger tier communication matrix |
| [`sports-fan-loyalty-context`](skills/sports-fan-loyalty-context/SKILL.md) | Sports clubs and fan programs |
| [`regulated-cpg-loyalty-context`](skills/regulated-cpg-loyalty-context/SKILL.md) | Regulated CPG and restricted-advertising categories |

The skills compose: the audit loads the diagnostics and both guardrails it needs, and each skill lists the ones to pull in next.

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

Connect the Open Loyalty MCP and these skills read your program data directly. The diagnostics attach themselves to the matching analytics calls.

## About Open Loyalty

Open Loyalty is a loyalty platform for tiers, points, campaigns and gamification. To see a play from your audit built, launched and measured on it, [book a demo](https://www.openloyalty.io/book-a-demo-contact?utm_source=claude-skills&utm_medium=github&utm_campaign=loyalty-program-audit&utm_content=readme).

Industry numbers in these skills are heuristics from loyalty practice, labeled as such, not facts about any program. Outputs are directional analysis, not forecasts.

## License

MIT. See [LICENSE](LICENSE).
