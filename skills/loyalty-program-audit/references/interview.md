# Interview

Ask batch 1, then ask for reports (batch 2), then ask only the questions in batches 3 and 4 that the reports did not answer. Skip anything the website research or a shared report already answers, and say what you inferred so the user can correct it. If the user answers several batches at once, take it and move on. Every question has a fallback so a missing answer never stalls the audit.

## Batch 1: the company and the program

| # | Question | Options or default | Powers |
|---|---|---|---|
| 1 | What's your company website? | free text | Research: industry, markets, program name and promise, vertical lens |
| 2 | When did the program launch? | Under 6 months · 6–18 months · 1.5–3 years · Over 3 years | Maturity stage, which decides every later judgement |
| 3 | Which mechanics does it run? (multi-select; recurring promotions count as campaigns, a one-off sign-up offer does not) | Points · Tiers · Campaigns or challenges · Referrals · Paid membership | Which diagnostics to load; which areas appear in the report |
| 4 | What is the program mainly for? | Acquisition · Purchase frequency · Retention · Basket size · Customer data | Objective the scorecard is judged against. Fallback: "observed development only" |

## Batch 2: reports

Ask for the minimum set in `data-checklist.md`. Offer the "better" set only after the minimum arrives or when an area would otherwise be "Not assessed".

Prompt to use:

> Could you share any of these, as exports, CSVs or screenshots? Aggregated numbers are enough, so please leave out names, emails and other personal data. Monthly figures for the last 12 months are ideal; whatever you have is fine.

## Batch 3: scale and rhythm (only what the reports don't answer)

| # | Question | Options or default | Powers |
|---|---|---|---|
| 5 | Roughly how many members are enrolled? | free number | Scale, sample-size caveats |
| 6 | How many were active in the last 90 days, and what counts as active? | number + definition. Fallback: ask for the definition they report on | Growth quality; activation |
| 7 | How often does a typical member buy? | Weekly · Monthly · Quarterly · Once or twice a year | Maturity in behaviour cycles; tier validity and threshold fit |
| 8 | Any migrations, imports, relaunches or rule changes since launch? | free text with dates, or "none" | History integrity: what breaks period comparisons |

## Batch 4: mechanics detail (only for mechanics they run, and only what the reports don't answer)

| # | Question | Options or default | Powers |
|---|---|---|---|
| 9 | Tiers: how many, what does it take to reach each, how long does status last, and is requalification on a fixed date for everyone or a rolling window per member? | free text + Fixed date · Rolling per member | Threshold calibration, downgrade-policy lens |
| 10 | Points: do points expire, and how? | Fixed date for everyone · Rolling from each earn · Rolling from last activity · Never | Expiry-cliff lens |
| 11 | Points: what does the cheapest meaningful reward cost, and how many points does a typical purchase earn? | free text | Attainability: time to first redemption |
| 12 | Campaigns: roughly how many are live, and of what kinds? | free text | Portfolio breadth against maturity |

## Platform (optional, last)

If it helps map their report fields: "Which platform runs the program today?" Accept "in-house" or "prefer not to say" without follow-up.
