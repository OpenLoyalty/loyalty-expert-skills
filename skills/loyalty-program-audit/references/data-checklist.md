# Data checklist

Ask for the minimum set first. Any loyalty platform, BI tool or spreadsheet works; field names differ, so map them yourself and confirm anything ambiguous. Aggregates only: if a file carries names, emails or phone numbers, ignore those columns and do not repeat them.

Ideal window: monthly figures for the last 12 months, plus the same months a year earlier when they exist. Note any months that differ in length or season. Without the prior year, seasonal and cycle claims ("the January drop repeats") rest on one occurrence: label them as such.

## Economics and identification (the intake gates)

- Minimum: average order value; gross margin, even as a range; how purchases are tied to members and roughly what share is.
- Better: identified share of transactions by channel or location; reward cost of goods (not face value).
- Unlocks: effective give and break-even lift (`loyalty-economics-modeling`); how far behavioral findings can be trusted (`program-performance-diagnostics`).

## Members and activity

- Minimum: enrolments per month; active members per month, with the activity definition and window.
- Better: retention by enrolment cohort at the same tenure (month 1, 3, 6, 12); share of new members who make a first purchase within 30 days, and a second; member-level purchase dates under an anonymous ID.
- Unlocks: growth quality, activation, cohort retention (`program-performance-diagnostics`); purchase interval, member states and where members leak (`member-lifecycle-diagnostics`).

## Transactions

- Minimum: purchasing members, purchases and spend per month.
- Better: the same split by tier.
- Unlocks: commercial development; the value-inversion check across tiers.

## Tiers

- Minimum: members per tier today and 12 months ago; tier names, thresholds and status validity.
- Better: per tier and month, the four flows (upgrades in, downgrades in, upgrades out, downgrades out); time in tier (median and average); member counts just below each threshold.
- Check: members at the start + upgrades in + downgrades in − upgrades out − downgrades out + joins − leaves ≈ members at the end. If the user shares fewer flows, reconcile only what they cover, and ask before using flows that don't reconcile.
- Unlocks: entry-tier gravity, momentum, leaky steps, top-tier health, threshold calibration (`tier-health-diagnostics`).

## Points and rewards

- Minimum: points issued, redeemed and expired per month; outstanding active balance; expiry policy.
- Better: pending or locked points; balance distribution (how many members hold how many points); reward catalogue with point prices, cost of goods and redemptions per reward.
- Unlocks: breakage, expiry cliffs, redemption drift, liability, earn and burn balance (`points-economy-diagnostics`); attainability, price ladder against balances, catalog mix and freshness (`reward-catalog-diagnostics`).

## Campaigns

- Minimum: list of campaigns with type or trigger, status, dates, and executions or participants for the current and previous period of the same length.
- Better: points or rewards issued per campaign; target audience per campaign; for challenges, targets, completions per round, and how members progressed.
- Unlocks: portfolio, lifecycle coverage and overlap (`campaign-portfolio-diagnostics`); round-based challenge diagnostics (`campaign-performance-diagnostics`).

## Referrals

- Minimum: members who invited, invitations, referred sign-ups and referred first orders per month; reward per side and when it is paid.
- Better: referred customers' second orders and returns; rewards blocked as suspected abuse.
- Unlocks: reach, reward ceiling, qualifying event and abuse (`referral-program-diagnostics`).

## What never comes from this data

Observed revenue and spend (what members bought) are facts and fine to report. Revenue uplift, incrementality and ROI are causal claims: they need a holdout or control group, and ROI also needs margins and reward costs. If the user has a holdout result, use it. If not, list it as a data gap in the report, and use `incrementality-measurement` to say what test would close it.
