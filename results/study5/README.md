# Study #5 results: gold + S&P 500 ETFs with risk rules

Spec: `docs/study5-spec.md` (v1.0, fixed before any number was computed). Pure Python on daily data (research-b
`tools/scratch/study5_*.py`, written by Codex gpt-6.2-astra, reviewed by Claude). A historical simulation with
simplified rules, not investment or tax advice. The success criterion is not fixed: the tables show the candidate
criteria K1-K4 (spec §7) for Piotr to choose from.

Defaults: monthly purchases (2,000 + 400 USD a month), daily-reset funds, financing T-bill + 0.5, transaction cost
0.1%, no tax. "Excess" = median over 10-year rolling windows of the IRR minus the benchmark's (gold + S&P 500 half/half
1×, yearly rebalancing); "DD" = 90th percentile of the windows' max drawdown (test: median). Tuning segment: P2
1971-2011 (362 windows), P1 1929-2011 (873 windows); test 2013-10-16 .. 2026-10-09 (37 overlapping windows).
Stage 1: 531,129 simulations; stage 2 (taxes, rebalancing, lump, crashes): 171,168.

## Validation

- F0 (no rules) with transaction cost 0 reproduces study #4 in all 288 fixed-window cases (largest difference
  2e-14 points IRR); cost 0.1% moves IRR by at most 0.11 points (`validation.md`).
- Hand checks (Claude, from the raw files): all nine SMA200 monthly switches 2001-2010 to the day; one volatility
  month (2008-10-01: 55.8% → exposure 0.269 at a 15% target); one floor trigger and resume (2001-03-13 / 2006-01-10).

## Main variants (monthly purchases, no tax)

| Variant | Tuning: excess / DD | Test: excess / DD | Test K1/K2/K3/K4 (% windows) |
|---|---|---|---|
| Benchmark gold+S&P 1× yearly | 0.0 / 39% | 0.0 / 20% | 0/0/100/0 |
| S&P 1× | 0.0* / 52%* | −0.1 / 34% | 0/0/0/0 |
| gold+S&P 2× yearly | −0.1 / 76% | +8.0 / 36% | 0/100/0/0 |
| S&P 2× | +5.2* / 82%* | +7.6 / 59% | 0/0/0/0 |
| (a) P2 1×, SMA200 b2% M off 0× + floor 20% cut 0× peak | +2.3 / 21% | −2.9 / 15% | 0/0/0/84 |
| (b) P2, SMA200 b2% M off 0× + vol target 20% W20 cap 2 | +5.5 / 33% | +1.4 / 21% | 0/22/81/5 |
| (c) P1, SMA200 b2% M off 0× + vol target 20% W20 cap 2 | +3.1* / 56%* | +2.4 / 22% | 41/46/76/41 |
| (d) P2, SMA250 b2% M switch + vol target 15% W20 cap 2 (best in tuning) | +7.2 / 34% | −2.6 / 30% | 0/0/0/0 |
| (e) P2 2×, SMA250 b2% M off 0× | +6.1 / 56% | +1.6 / 28% | 35/35/0/0 |
| (f) P2 2×, SMA200 b2% M off 0× + floor 25% resume signal (best point K2) | +4.9 / 34% | +4.2 / 27% | 57/70/78/49 |
| (f') same, floor 20% (family centre K2) | +3.0 / 33% | −5.6 / 20% | 0/0/0/0 |

\* P1 tuned on 1929-2011; before 1971 the reference is S&P 500 1×.

Fixed windows, IRR / max DD (monthly purchases, no tax):

| Window | Benchmark | gold+S&P 2× | (a) | (b) | (c) | (f) |
|---|---|---|---|---|---|---|
| D70 | 23.3 / 30 | 38.2 / 56 | 23.9 / 21 | 36.5 / 27 | 11.4 / 23 | 40.5 / 33 |
| D80 | 6.8 / 35 | 2.6 / 67 | 8.7 / 16 | 8.1 / 32 | 12.9 / 40 | 8.2 / 34 |
| D90 | 6.5 / 14 | 6.2 / 29 | 7.6 / 10 | 8.9 / 20 | 17.9 / 24 | 8.9 / 22 |
| D00 | 12.0 / 34 | 17.7 / 59 | 12.7 / 14 | 17.3 / 25 | 8.9 / 20 | 16.9 / 32 |
| L40 1971-2011 | 9.6 / 39 | 11.3 / 76 | 11.7 / 21 | 15.9 / 33 | 12.5 / 40 | 17.0 / 34 |
| P13a 2013-2023 | 8.5 / 20 | 12.4 / 36 | 5.5 / 9 | 6.5 / 20 | 12.1 / 22 | 8.5 / 21 |
| P10 2016-2026 | 16.2 / 20 | 26.4 / 36 | 12.5 / 16 | 18.5 / 23 | 16.0 / 22 | 21.8 / 27 |
| P13 2013-2026 | 14.4 / 20 | 23.0 / 36 | 10.9 / 16 | 15.8 / 23 | 15.2 / 22 | 18.6 / 27 |

(c) on the S&P alone before 1971: 1929-38 8.1 / 35 (S&P 1× 5.9 / 84, 2× 3.2 / 99); 1929-2011 11.6 / 60 (1× 9.7 / 84,
2× 11.5 / 99).

## Findings

- **Tuning vs test.** In 1929/1971-2011 the trend filter, alone or with volatility targeting or the floor, beats the
  benchmark by 2-7 points at a 20-34% bad-window drawdown (plain 2×: 76-82%). In 2013-2026 most of these rules lose
  to plain leverage: the period's falls were short and recovered fast (2015-16, 2018, 2020, 2022, 2025), so a monthly
  SMA exits after the fall and re-enters after the rebound (S&P 2× 22.8% vs S&P 2× with SMA200 13.0%, P13).
  The tuning-segment winner (d) meets no criterion in the test.
- **What holds.** (b) and (c), family centres under the plateau rule, keep +1.4 / +2.4 points over the benchmark in the
  test at about the benchmark's drawdown (21-22%). (a) trades 3 points of return for a lower drawdown in both segments
  (K4 met in 73% / 84% of windows).
- **Crashes** (`crashes.csv`, lump): 2007-09 (c) −12% vs −85% for S&P 2×, (b) −6% vs −44%; 1929-32 (c) −20% vs −99%;
  1980-82 (b) +12% vs −75%. Fast crashes are caught late by a monthly check: 1987 (c) −31% (2×: −61%), 2020 −14% (−59%).
- **Floor resume "signal" can lock the portfolio in cash.** (f') triggered on 2023-02-27 while the reference trend was
  already on; the resume needs an off-then-on transition, which did not come before 2026-10, so it sat in cash for
  3.5 years (P13 6.8%). (f) escaped only because its 25% floor fired later (2026-03-23); with PIT19 its path also locks
  (P13 5.7%). (f)'s test result is luck, not a rule. Resume "peak" does not have this failure.
- **Taxes.** PIT 19% costs the rules 0.5-1.5 points a year; the no-sale variant (switching by deposits only, tax at the
  end) loses almost all protection (1971-2011 DD 74-80% for the leveraged variants), because 400 USD a month cannot
  move an existing leveraged holding.
- **Rebalancing** of plain 2×: yearly and 40-60 band are equal (test +8.0 / +8.2 points, DD 76 / 75% in 1971-2011);
  none and deposits-only are worse (85-89%). Rebalancing does not replace a protective rule.
- **Candidate criteria in the test**: K1 (+4, DD ≤ 30%) only (c) 41%, (e) 35%, (f) 57% (luck); K2 (+3, DD ≤ 37%,
  ≤ 5 years under water) plain 2× 100% (but 2% of tuning windows), (c) 46%, (b) 22%; K3 (b) 81%, (c) 76%; K4 (a) 84%.

## Files

`headline.md` (the variants above, all windows, taxes, crashes), `choice.csv` (best point and family centre per
portfolio × family × criterion, with tuning and test statistics), `frontier.csv` (tuning-segment Pareto frontier with
test values), `stage1_summary.csv` / `stage2_summary.csv` (every variant × segment), `crashes.csv`, `validation.md`.
Per-window results (310 MB) stay in research-b `out/study5/`.

## Limitations

The test is one 13-year regime (37 overlapping windows); 2020 and 2022 decide much of it. Funds before 2006 (gold
before 2004) are hypothetical; short rates 1928-33 use the Shiller long rate; tax in USD, paid in January; no IKE
limit; signals act at the next close; the modelled gold 2× fund (TER 0.98%) is cheaper than the available WisdomTree
Gold 2× ETC (about 2.33% a year). Closed data (2011-09-19 .. 2013-10-15, after 2026-10-09) untouched.
