# Olist-seller-channel-analysis
## Business question
Which lead channels bring in sellers who actually sign up, start selling, and generate revenue for Olist, and where should the next marketing rupee go?

## Hypotheses (to be tested)
1. The channel with the most leads is not the one with the best conversion rate.
2. The channel with the best conversion is not the one with the most valuable sellers.
3. Many sellers who sign up never receive a single order, so conversion alone overstates channel quality.

## Data
Not stored in this repo. Download from Kaggle:
- Brazilian E-Commerce Public Dataset by Olist
- Marketing Funnel by Olist

## Important note
The data has no marketing spend, so CAC will be modeled using clearly labeled assumptions with sensitivity analysis.

## Status
Completed: conversion, sales cycle, seller activation, retention, 90-day revenue. Next: CAC and LTV assumptions.

## Early findings (leads from 2017-2018, revenue in BRL)

| Channel | Leads | Deals | Conversion | Median days to close | Active sellers | Activation | Revenue per closed seller |
|---|---|---|---|---|---|---|---|
| Paid search | 1,586 | 195 | 12.3% | 15 | 101 of 195 | 51.8% | 784 |
| Organic search | 2,296 | 271 | 11.8% | 14 | 112 of 271 | 41.3% | 764 |
| Direct traffic | 499 | 56 | 11.2% | 10 | 31 of 56 | 55.4% | 391 |
| Referral | 284 | 24 | 8.5% | 18.5 | 9 of 24 | 37.5% | 745 |
| Social | 1,350 | 75 | 5.6% | 30 | 31 of 75 | 41.3% | 579 |
| Email | 493 | 15 | 3.0% | 21 | 6 of 15 | 40.0% | 566 |
| Display | 118 | 6 | 5.1% | 8.5 | 2 of 6 | 33.3% | 154 |
| Other publicities | 65 | 3 | 4.6% | 35 | 0 of 3 | 0.0% | 0 |
| Other | 150 | 4 | 2.7% | 9 | 2 of 4 | 50.0% | 1,722 |
| Unknown | 1,099 | 179 | 16.3% | 11 | 81 of 179 | 45.3% | 1,193 |

**Key takeaways**
- Hypothesis 1 supported: organic search has the most leads, but paid search converts better.
- Hypothesis 3 supported: only 375 of 828 closed sellers (45%) received an order after joining, so conversion overstates channel quality.
- Social is the weakest channel: 5.6% conversion, the slowest close (30 days), and below-average revenue per seller.
- Hypothesis 2 is not clearly supported: paid search is strong on both conversion and revenue.

**Caveats**
- "Unknown" is a data-quality gap, not a channel.
- Channels with fewer than about 30 deals (referral, email, display, other, other publicities) are too small to judge.
- Revenue is item price, not Olist's income, and sellers who joined later had less time to receive orders.

## Retention and fair comparison (first 90 days after joining)

![Retention heatmap](outputs/seller_retention_heatmap.png)

- Sellers ramp up slowly: only 10-20% receive an order in their first 30 days, activity peaks in months 1-3 (about 30-38% of closed sellers), then fades by months 5-6.
- Paid search retains best (21% still active in month 6); social starts slowest and fades.
- On a fair 90-day window, revenue per seller: organic search 509 BRL (234 sellers), paid search 481 (166), social 260 (65), direct traffic 197 (53).
- Direct traffic closes fast and activates well but brings the smallest sellers, which supports Hypothesis 2.
- Caveat: later months rest on fewer sellers, so they are noisier. Revenue is item price in BRL, not Olist's income.

 Important note
 **Take rate:** Olist's commission is assumed (15% / 21% / 23%) from an unverified third-party source. See ASSUMPTIONS.md. Results are tested under all three cases.


 ## Economics: what can each channel afford? (base case, 3:1 LTV:CAC target)

| Channel | Olist income per closed seller, first 90 days (BRL) | Max affordable cost per closed seller | Max affordable cost per lead |
|---|---|---|---|
| Paid search | 125 (166 sellers) | 42 | 5.2 |
| Organic search | 123 (234 sellers) | 41 | 4.8 |
| Social | 71 (65 sellers) | 24 | 1.3 |
| Direct traffic | 53 (53 sellers) | 18 | 2.0 |

- The channel ranking is identical under the low (15%), base (21%) and high (23%) commission cases, so the conclusion does not depend on the unverified fee.
- Paid and organic search are about equal in value. Social is the weakest once conversion and seller value are combined.
- Caveat: commission is an assumption (see ASSUMPTIONS.md); 90-day income is a conservative window.
