# Assumptions and Limitations

## 1. Olist take rate (scenario assumption, NOT verified)
Olist's official marketplace fee page could not be found. The figures below come from a
third-party source (a YouTube video: https://www.youtube.com/watch?v=FmPTAZdYCeo,
accessed 16 Dec 2026) and have NOT been confirmed by Olist.

| Item | Value used |
|---|---|
| Commission, base case | 21% |
| Commission, high case | 23% |
| Commission, low case | 15% (stress case for shipping subsidies and other costs not captured in the data) |
| Fixed fee per item | R$5 |
| Monthly fee | R$49, excluded from the main case, tested as a sensitivity |

Because the true fee is uncertain, every result is shown under low, base and high cases.
The conclusions rest on whether the channel ranking stays the same across all three.

## 2. Verified fact
Olist sells subscription plans to sellers (R$55 to R$758 per month on annual billing for its
management system plans). Source: olist.com/planos, accessed 16 Dec 2026.
This page does not show marketplace commission, so it is not used in the model.

## 3. Other assumptions
- LTV = Olist income from a seller in the first 90 days (commission x sales + per-item fee).
- Sellers must have at least 90 days of observation to be included.
- Target LTV:CAC ratio of 3:1 (common rule of thumb).
- All money values are in Brazilian reals (BRL).
- Marketing spend is not in the data, so costs are handled through break-even analysis
  (the most Olist could pay per lead), not through observed spend.

## 4. Limitations
- Fees are from 2026 sources; the data covers 2016-2018 when pricing may have differed.
- Channel is the recorded lead source, not proof of what caused the signup.
- "Unknown" origin is a data gap, not a channel, and is excluded from rankings.
- Channels with fewer than about 30 deals are too small to judge.
- 90-day LTV is conservative and ignores later revenue.
