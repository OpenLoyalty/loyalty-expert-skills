# Lapse threshold recipe: full method

Companion to `../SKILL.md`. Purchase interval, member interval and segment interval are as defined in `member-lifecycle-diagnostics`.

## 1. Prepare the gaps

- One segment at a time, repeat members only (two or more qualifying actions).
- Gaps between consecutive qualifying actions per member, after merging same-day split orders and dropping pure return or refund events.
- Use a reference period with no win-back running, or only the control group of a past win-back. Gaps from treated members are shortened by the offer and pull the threshold earlier.
- Each member's final, still-open silence is an episode too. Leaving it out keeps only people who came back and makes return look more likely than it is.

## 2. Censoring rule

An episode counts at cutoff T only if the data's end date is at least T + the follow-up window after the episode's last purchase, whatever the outcome. Counting a member who came back on day T + 20 while dropping a still-silent member at the same position biases unaided return upward.

## 3. Two numbers per cutoff

For each candidate cutoff T (multiples of the segment interval):
- False-alarm share = completed gaps longer than T ÷ all completed gaps. The false-alarm cost: these returns would have been flagged although they happened unaided.
- Unaided return = episodes that reached T days of silence and ended in a purchase between day T and day T + window ÷ all eligible episodes that reached T. Keep the window fixed across cutoffs (for example 90 days, or one lapse threshold once known).

## 4. Illustrative table

Invented numbers for one segment with a 30-day interval and a 90-day follow-up window. The 75th percentile of gaps is about 47 days and the 90th about 72 days.

| Cutoff (days) | × interval | False-alarm share | Unaided return within 90 days |
|---|---|---|---|
| 45 | 1.5× | 27% | 62% |
| 60 | 2× | 15% | 49% |
| 75 | 2.5× | 9% | 37% |
| 90 | 3× | 5% | 26% |
| 120 | 4× | 2% | 13% |
| 180 | 6× | under 1% | 6% |
| 240 | 8× | under 0.5% | 4% |
| 360 | 12× | about 0% | 4% |

Reading:
- At risk from about 45 days (near the 75th percentile).
- Lapsed at 75 days: only 9% of completed gaps run longer, yet 37% of members silent that long return unaided within 90 days. A win-back starting here spends much of its offer on members already on their way back, so it needs a control group to show any effect.
- Deep-lapsed from 75 to about 240 days, while unaided return keeps falling.
- Gone from about 240 days: return stops falling (4% at 240 and at 360 days), so more silence adds little information and paid effort has little left to change.

## 5. Adjust with the economics

The 90th percentile is a starting point. Use the break-even in `../SKILL.md` per band: if the band's expected incremental return × member value does not cover the cheapest effective step, move the paid step later or drop it for that band and keep only free reminders.

## 6. Personal thresholds

For members with three or more gaps of their own: member lapse point = member interval × (segment lapse threshold ÷ segment interval). In the table above the ratio is 75 ÷ 30 = 2.5, so a member with a 12-day interval lapses after 30 silent days and one with a 50-day interval after 125. Members with fewer gaps use the segment threshold.

## 7. When to re-derive

After any change that moves rhythm (earn-rate or catalog change, new channel, store openings or closures), when a segment's interval shifts materially, and at least once a seasonal year. Seasonal segments compare a member's current silence with the same season last year instead of with a single threshold.
