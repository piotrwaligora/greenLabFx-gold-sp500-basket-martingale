# Study T3: three-leg trailing exit, families B, C, D (6-7 December 2026)

Spec: `docs/trailing3-spec.md` (with amendments 1-5, each recorded before the runs it adds). EA v1.05 (inputs
`InpTrailMode`, `InpTrailArmPct`, `InpLeg1/2/3TrailPct`, `InpLeg3MaxHours`, `InpLotPctOfBalance`; off = v1.04).
Implemented by Codex (gpt-6.2-astra, high, one run), reviewed by Claude. Full period 2013-10-16..2026-10-09,
30,000 USD, 1:30, base 0.03 gold lot, real ticks.

## Method

- Simulator screen (research-b `tools/scratch/trail3_*.py`): 324 configurations per family + baselines + lot-sizing
  check (`simulator-grid.csv`). D's simulator is validated against MT5 (D waiting best: simulator 0.47, MT5 0.48).
- MT5 via AI Factory: 22 optimisations, 138 passes (`mt5-passes.csv`), every one SUCCESS; repeated passes identical.
  Values are on the tester swap basis; the official estimate (historical financing day by day) differs by 0.00-0.03.
- Two answers per family and version: best point and trailing family (centre with the highest minimum over its
  one-step neighbours in arming, leg-3 distance and holding time).

## Results (MT5)

| Family-version | Kind | Arming % / X1 / X2 / X3 / hours / cap | CAGR | DD | CAGR/DD | Weakest neighbour |
|---|---|---|---|---|---|---|
| D runner | cap 2 | 0.25 / 0.5 / 1 / 4 / 4380 / 2 | 7.46% | 12.1% | 0.62 | (cap 1: 0.51) |
| D runner | best point | 0.25 / 0.5 / 1 / 3 / 4380 / none | 6.97% | 10.9% | 0.64 | 0.41 |
| D runner | family | 0.5 / 0.5 / 1 / 5 / 4380 / none | 7.76% | 13.9% | 0.56 | 0.49 |
| D waiting | best point | 0.25 / 0.5 / 1.5 / 10 / 168 / none | 3.36% | 5.0% | 0.68 | 0.11 |
| D waiting | family | 0.25 / 0.5 / 1.5 / 5 / 168 / none | 3.61% | 6.9% | 0.52 | 0.34 |
| B runner | best point | 0.75 / 0.5 / 0.5 / 5 / 8760 / 1 | 7.27% | 13.4% | 0.54 | 0.40 |
| B runner | family | 1.125 / 0.5 / 0.5 / 5 / 4380 / 1 | 7.35% | 14.6% | 0.50 | 0.42 |
| B waiting | best point | 0.75 / 0.25 / 1.5 / 3 / 168 / 1 | 4.54% | 13.2% | 0.35 | 0.27 |
| C runner | best = family | 0.25 / 0.5 / 1 / 7 / 4380 / 2 | 8.37% | 18.2% | 0.46 | 0.43 |
| C waiting | best point | 0.25 / 0.5 / 0.5 / 7.5 / 168 / 2 | 3.50% | 6.5% | 0.54 | 0.30 |

No trailing (study #2, same scale): D 0.35, B 0.36, C 0.33. D runner map: 0.55-0.64 over arming 0.125-0.5% x X3
3-5% x 4,380-8,760 h; X3 below 3 or above 5 and 2,190 h are weaker. Cap on additions for D runner (X3 4 / 5):
cap 1 0.51 / 0.47, cap 2 0.62 / 0.57, cap 3 0.63 / 0.58, none 0.63 / 0.59.

One leg instead of three (simulator, 10,000 / 0.01, `simulator-one-leg.csv`): D at most 0.39 (runner 0.19-0.24), B
one isolated 0.44 with neighbours 0.16-0.27.

## Risk (stress at the 2026-10-09 prices, gold 4,193, S&P 7,774; joint fall, no bounce)

Joint fall at stop-out, 30,000 USD: base 0.03 - B 45%, C 26%, D 27%, D cap 2 42%; base 0.01 - B and D cap 2 survive,
C 75%, D 49%. Historical joint falls of a half/half basket: 1980-82 -37%, 2008 -30%, 1974 -25%; 2013-2026 at most -18%.
Capital to survive a 40% joint fall at 0.03 lot (cap 1 / 2 / 3 / 4 / none): B 27k / 54k / 100k / 173k / never,
C 26k / 46k / 72k / 107k / never, D 20k / 28k / 36k / 42k / 61k.

## Limitations

The same 13 years were searched many times; the closed data (2011-09-19..2013-10-15, after 2026-10-09) are untouched
and remain the test. B and C rest on MT5 only. Lot sizing as % of balance was noisy in the simulator and not run in
MT5. The stress test is a simplified equal-fall scenario without swap or commission.
