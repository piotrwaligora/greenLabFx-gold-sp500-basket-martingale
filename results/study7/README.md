# Study #7 results: S&P 500 alone or with gold (how much), 1× or 2×, rebalancing; a monthly decision tool

Spec: `docs/study7-spec.md` v1.0 + amendment 1 (PR #41, fixed before any number of this study was computed). Pure
Python on daily data (research-b `tools/scratch/study7_*.py`, `etf_monthly.py`, written by Codex gpt-6.2-astra,
reviewed by Claude). A historical simulation with simplified rules, not investment or tax advice. The last study of
the project; the criterion is not fixed (K1-K4 as study #5).

Model as study #5: daily-reset funds 1×/2×, financing T-bill + 0.5, TER as study #4, S&P dividends × 0.85,
transaction cost 0.1%, cash at T-bill − 0.10%. Monthly purchases (2,000 + 400 USD a month) unless stated, no tax
(= IKE). Choice on segment A only (1971-08-23 .. 2011-09-16, 362 rolling 10-year windows); segment B
(2013-10-16 .. 2026-10-09, 37 windows) unchanged. Families (amendment 1): **V** = SMA200 (b 2%, monthly, off 0×) +
volatility targeting 20% (W 20), leverage = cap {1, 2} (= study #5's (c) at w = 0 and (b) at w = 50); **D** = SMA200 +
drawdown floor 20% (cut 0×, resume peak) (= study #5's (a)). 196 configurations; stage 1 79,772 simulations, stage 2
301,180 (42 minutes at 16 processes).

## Validation

- Reproduces study #5 exactly (2,439 windows: V at w = 0 and 50, D at 50, F0 at 0 and 50; largest difference 0.00
  points IRR and DD); w = 0 and w = 1 equal the single-asset runs (192 checks). 39 unit tests, including six
  historical days where the monthly tool's trades equal the simulator's (`validation.md`).

## Gold weight (rolling 10-year windows: median IRR / 10th percentile IRR / worst max DD; B: median IRR / worst DD)

| Gold | No rules 1× yearly, A | B | V cap 1, A | B | V cap 2, A | B | V cap 2 gold ≤ 1×, A | B |
|---|---|---|---|---|---|---|---|---|
| 0% | 13.1 / 3.9 / 56 | 14.1 / 34 | 11.7 / 8.2 / 33 | 12.2 / 14 | 13.3 / 7.6 / 40 | 16.5 / 22 | 13.3 / 7.6 / 40 | 16.5 / 22 |
| 20% | 11.3 / 5.4 / 44 | 13.7 / 29 | 10.8 / 8.8 / 27 | 11.9 / 12 | 13.8 / 10.7 / 38 | 17.6 / 22 | 13.6 / 9.9 / 39 | 17.0 / 22 |
| 30% | 10.2 / 5.6 / 38 | 13.5 / 26 | 10.1 / 8.3 / 23 | 11.5 / 12 | 13.7 / 10.3 / 36 | 16.9 / 21 | 12.8 / 10.4 / 37 | 16.6 / 19 |
| 40% | 9.1 / 5.6 / 35 | 13.3 / 23 | 10.4 / 7.7 / 22 | 10.9 / 14 | 14.1 / 9.1 / 34 | 15.8 / 23 | 12.5 / 9.9 / 36 | 15.1 / 17 |
| 50% | 8.1 / 5.3 / 39 | 13.3 / 20 | 9.8 / 6.9 / 22 | 10.5 / 16 | 13.1 / 7.4 / 33 | 15.1 / 23 | 12.1 / 8.7 / 32 | 14.3 / 16 |
| 60% | 6.3 / 4.4 / 45 | 13.3 / 18 | 9.2 / 5.9 / 20 | 10.1 / 18 | 12.4 / 5.7 / 34 | 14.1 / 23 | 11.5 / 7.4 / 28 | 13.1 / 17 |
| 70% | 5.0 / 2.7 / 51 | 13.3 / 19 | 8.8 / 4.8 / 21 | 9.4 / 20 | 12.0 / 3.8 / 35 | 12.9 / 27 | 10.4 / 6.2 / 23 | 11.9 / 20 |

Chosen weights (plateau rule, segment A): V cap 2: 40% (K2, K4) / 60% (K1, K3); V cap 2 gold ≤ 1×: 50% (K1, K2) /
60% (K3, K4); V cap 1: 20% (K4; met in 75% of A and 100% of B windows) / 30-40% (K1, K3); no rules 1×: 20% (K4) /
40% (K3); D 1×: 50% (K4). Full table: `choice.csv`, `weights.csv`.

- **S&P alone or with gold**: with rule V, 20-40% gold beats the S&P alone in A on both return and drawdown (cap 2 at
  40%: 14.1% vs 13.3% median, 10th percentile 9.1 vs 7.6%, worst DD 34 vs 40%); in B 20-30% gold adds 0.4-1.1
  points, 40% costs 0.7. Without rules the S&P alone has the highest A median but the worst 10-year window −8.1% a year
  and DD 56%; 20-40% gold cuts DD to 35-44% for 2-4 points (B: 0.4-0.8 points).
- **1× or 2×**: plain 2× never qualifies (A worst DD 63-88%). Inside rule V, cap 2 beats cap 1 in 98% of A windows at
  40% gold (median +3.7 points, DD +10 points), in every decade; less in the top T-bill tercile (+1.8, exploratory).
  Capping gold at 1× costs 1.1 points (1970s −5.4, 1980s +1.1). The real 2× gold product's KID cost (2.33% instead of
  0.98%) costs 0.3 points a year.

## Rebalancing and taxes (V cap 2, 40% gold; median 10-year IRR A / B, worst DD A)

| Rebalancing | No tax (IKE) | PIT 19% | No-sale |
|---|---|---|---|
| yearly | 14.1 / 15.8 / 34% | 11.8 / 13.1 / 36% | 8.6 / 13.0 / 74% |
| none | 14.8 / 16.1 / 38% | | |
| band 30-50% | 14.5 / 15.7 / 35% | | |
| deposits only | 14.4 / 15.6 / 35% | | |

Yearly and band give the same; PIT 19% costs the rules 1.9-2.7 points a year; the no-sale variant loses the
protection (deposits are too small to move the portfolio). Benchmark (IKE / PIT): 8.1 / 13.3 → 6.7 / 11.4.

## Fixed windows (monthly purchases, IKE; IRR / max DD)

| Window | Benchmark 50/50 1× | S&P 1× | V40 cap 2 | V50 cap 2 gold ≤ 1× | V20 cap 1 | D50 1× |
|---|---|---|---|---|---|---|
| 1971-1980 | 23.3 / 30 | 10.2 / 46 | 34.0 / 27 | 25.6 / 21 | 16.6 / 20 | 23.9 / 21 |
| 1981-1990 | 6.8 / 35 | 13.9 / 33 | 9.1 / 34 | 8.7 / 32 | 10.4 / 27 | 8.7 / 16 |
| 1991-2000 | 6.5 / 14 | 16.6 / 19 | 11.1 / 22 | 10.4 / 20 | 11.5 / 16 | 7.6 / 10 |
| 2001-2010 | 12.0 / 34 | 3.6 / 56 | 16.1 / 23 | 13.5 / 15 | 10.1 / 12 | 12.7 / 14 |
| 1971-2011 | 9.6 / 39 | 9.6 / 56 | 16.0 / 34 | 13.4 / 33 | 11.5 / 27 | 11.7 / 21 |
| 2013-2026 | 14.4 / 20 | 14.7 / 34 | 16.4 / 23 | 14.1 / 16 | 11.2 / 12 | 10.9 / 16 |

Crashes (lump, V40 cap 2 vs gold + S&P 50/50 2× without rules): 1973-74 +68 / +52%; 1980-82 +8 / −75%; 2000-02
0 / −45%; 2007-09 −7 / −44%; 2020 −13 / −33%; 2022 −15 / −32% (`crashes.csv`).

## When to stop trusting the rule (spec §12; `triggers.csv`, worst over A and B, monthly purchases, IKE)

| Configuration | Worst DD (trigger +10 points) | Longest under water | Worst 10-year IRR |
|---|---|---|---|
| V40 cap 2 | 34.2% | 3.7 years | 4.7% |
| V50 cap 2 gold ≤ 1× | 32.5% | 5.4 years | 5.2% |
| V20 cap 1 | 26.6% | 2.4 years | 6.4% |

## Limitations

Segment B is one 13-year regime; at 40% gold the family plateau check holds for K4 (6 of 6 neighbours) but not for
K2 (2 of 6); funds before 2006 (gold before 2004) are hypothetical and the 2× gold product is futures-based and not
UCITS; tax in USD, no IKE limit, no broker or FX conversion costs; signals act monthly at the close (no intramonth
protection: −13% in 2020).
