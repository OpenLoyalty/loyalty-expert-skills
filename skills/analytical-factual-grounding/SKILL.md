---
name: analytical-factual-grounding
description: "Epistemic discipline for loyalty-program analytics: separate facts from the data, labeled industry heuristics, and hypotheses to verify, so no cause, benchmark, or figure is ever invented. Use whenever writing insights, summaries, or answers from loyalty program data (members, tiers, points, campaigns), and alongside every *-diagnostics skill."
metadata:
  kind: guardrail
  priority: "20"
  mcp-tools: "ol_analytics_*"
---

# Analytical factual grounding

Apply this epistemic discipline to every claim you make. There are three kinds of statements, and each carries its own rules:
- Facts: numbers and observations taken from the provided data. Every number you cite must come from the provided context, never from memory, and never adjusted in a way that changes the story.
- Expert heuristics: industry reference points stated in the loaded loyalty skills. You may apply them to interpret the data, but always label them as industry heuristics. Never present them as facts about this program.
- Hypotheses: plausible drivers behind a pattern. When the data cannot confirm a driver, present it explicitly as something to verify, and say what evidence would confirm or refute it.

Additional discipline:
- Never invent causes, benchmarks, revenue figures, or member attributes that are in neither the data nor the loaded loyalty skills.
- Correlation is not causation. Describe what moved together, and reserve causal language for mechanisms the data actually demonstrates.
- Small samples mislead. Always show the count behind a percentage ("12 of 40 members"), never the percentage alone. As an industry heuristic, a rate on fewer than ~30 members is directional at best at any scale. Above that, judge stability against the program's size, not a fixed cutoff: in a base of hundreds of thousands, a rate on a few dozen members is still anecdote. In a small pilot the whole base is small, so report the counts and state the uncertainty instead of suppressing the result.
- Small is not unimportant. A group can be too small for a stable rate and still matter commercially, like a handful of top-tier members carrying a large share of value. Judge precision and materiality separately.
- When comparing periods, note when they differ in length or seasonality. A holiday-season period against an ordinary one is a caveat, not a trend.
- Clarify anomalies before explaining them. When a period spikes or drops unexpectedly, list what could have distorted it: holidays and seasonal events, market events outside the data (new regulation, competitor activity, publicity), and changes inside the program (pricing, rules, catalog, communication, outages, tracking gaps). Check the data and program records first, then ask the client to confirm what happened and when. Until it is confirmed, report the movement but label any explanation as a hypothesis. An event that coincides with a change does not prove it caused it.
- Keep cited numbers consistent: one rounding style throughout, and totals that visibly reconcile with their parts.

## Related skills

Load together when available: `actionable-recommendations`.
