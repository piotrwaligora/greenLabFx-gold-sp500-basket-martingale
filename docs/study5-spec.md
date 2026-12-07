# Study #5: gold + S&P 500 ETFs with risk rules (SMA filter, volatility targeting, drawdown floor, rebalancing)

Version 1.0, 7 December 2026. Written by Claude from Piotr's request of 7 Dec 2026 (~17:15, "write the spec and let
it compute"). Pure Python on daily data, no MT5, no Factory. **Fixed before any number of this study was computed.**
Not investment or tax advice: a historical simulation with simplified rules.

## 1. Questions

Study #4 showed that plain leverage on gold + S&P 500 (daily-reset funds, 2×) raises the return in most decades but
roughly doubles the drawdown (36-91%), and that no 2× variant meets Piotr's criterion (+4 points, DD ≤ 30%). Do simple
rules that cut the exposure in bad times change that? Rules from the 13-strategy board:

- **#8 trend filter**: hold the leveraged exposure only while the price is above its N-day moving average.
- **#9 volatility targeting**: leverage = target volatility / recent volatility, capped.
- **#12 drawdown floor**: when the portfolio has fallen X% from its high, cut the exposure until the market recovers.
- **#11 rebalancing with leverage**: none / yearly / 40-60 band / deposits only (buy the under-weight asset with new
  money, never sell).

Portfolios: **P1** S&P 500 alone, **P2** gold + S&P 500 half/half. Base leverage 1× and 2× (3× for comparison only).

**The success criterion is not fixed.** Piotr will choose after the report (7 Dec: "+4 may not be realistic ... maybe
DD 37% with a reliable recovery is not so bad if it gives an extra 3%"). The study reports the return/risk frontier and,
for every variant, which of four candidate criteria it meets (§7). All criteria are pre-tax (Piotr, 6 Dec).

**Benchmark** (Piotr, 6 Dec): monthly purchases of gold + S&P 500 half/half in 1× ETFs, rebalanced yearly. Second
reference: S&P 500 1× monthly purchases.

## 2. Data

Exactly study #4's data, loader and fund model (`docs/study4-spec.md` §2-3; research-b `data/study4/`,
`tools/scratch/study4_data.py`, `study4_model.py`), extended by:

- **P1 long segment**: S&P 500 daily closes from `fja_SP500.csv` from 1927-12-30 (study #4 used them from 1971).
- **Short rate before 1954** (DTB3 starts 1954-01-04): FRED TB3MS monthly (3-month T-bill, research-b
  `data/study4/raw/TB3MS.csv`) for 1934-01 .. 1953-12 (the month's value for each day of the month); before 1934 the
  Shiller long interest rate of the month (`shiller_monthly.csv`, 3.3-3.7% in 1928-1933; no daily short-rate series
  is in the data; a stated limitation: actual T-bills were higher in 1928-29 and near 0 in 1932-33).

**Closed data (binding): 2011-09-19 .. 2013-10-15 and everything after 2026-10-09.** No computation, statistic,
signal or chart touches them; the scripts assert it. No moving average or volatility window crosses the closed gap.

| Segment | Dates | Use |
|---|---|---|
| **A1** (P1) | S&P data 1927-12-30 .. 2011-09-16; windows start on or after 1929-01-02 (the first 251 sessions are the warm-up of the longest average) | tuning P1 |
| **A** (P2, and P1 from 1971) | 1971-08-23 .. 2011-09-16 (study #4 segment A) | tuning P2 |
| **B** | 2013-10-16 .. 2026-10-09 (study #4 segment B) | test only, no tuning |

**Signals use only open data before the decision day.** A decision on day t uses closes up to t−1 and is executed at
the close of day t. Warm-up: a signal needs N (or W) earlier sessions of the same segment. Until then the rule is
inactive: a trend filter counts as "on" (base exposure), volatility targeting uses leverage 1.0; the drawdown floor
uses the portfolio's own value and is active from the first day. Consequences, stated in the report: in segment B the
trend filter starts on the 151st-251st session (2014-05 .. 2014-10, depending on N) and volatility targeting on the
21st/61st; in segment A the S&P 500 signals use S&P history back to 1927 (open data), the gold signals and the
gold + S&P volatility start from 1971-08-23 (gold was pegged at 35 USD before 15 Aug 1971).

## 3. Funds, holdings and costs

- Daily-reset funds 1×/2×/3× per asset, NAV formula, TER, dividends × 0.85: study #4 §3, **financing spread s = 0.5**.
- **Cash** = a money-market fund earning the short rate minus 0.10% a year
  (`NAV_t = NAV_{t−1} × (1 + R_{t−1} × d/360 − 0.10% × d/365)`), taxed like an ETF.
- **Fractional exposure** e of an asset leg is built from two adjacent funds by value at the moment of trading:
  e ∈ [0, 1]: e in the 1× fund, 1 − e in cash; e ∈ [1, 2]: 2 − e in 1×, e − 1 in 2×; e ∈ [2, 3]: 3 − e in 2×,
  e − 2 in 3×. Between trades the mix drifts with prices (no daily rebalancing). Integer exposures use one fund.
- **Transaction cost 0.1% of traded value** on every purchase and sale (deposits, switches, rebalancing, tax sales,
  final liquidation). Purchases at the day's close, fractional units.
- Plans as study #4 §4: **uśrednianie** 2,000 USD on the first day, then 400 USD on the first trading day on or after
  the 15th of every later month; **lump** 10,000 USD on the first day. Each window starts from zero.

## 4. Rules

Rule state is evaluated on **check days**; trades happen only when the target holdings change (and for deposits and
rebalancing). Notation: B = base leverage (1, 2; 3 comparison only).

### 4.1 #8 trend filter (SMA)
- Signal on a price series: on a check day t, with C = close of t−1 and M = mean of the N closes t−N .. t−1:
  turns **off** if C < M × (1 − b), turns **on** if C > M × (1 + b), otherwise keeps its state (hysteresis band b).
  Initial state on.
- Check days: **W** = the first trading day of each calendar week; **M** = the first trading day of each month.
- P1: signal on the S&P 500 price index. On: exposure B. Off: action **1×** (exposure 1; only for B ≥ 2) or **0×**
  (cash).
- P2: a separate signal per leg on its own price (S&P 500 price index; gold price). Each leg on: exposure B. A leg off:
  **1×** (that leg at 1×), **0×** (that leg in cash) or **switch** (the leg's money moves into the other leg at the
  other leg's exposure if that leg is on, otherwise into cash). When a switched leg turns on again, both legs are set
  back to half/half of the portfolio at that close.

### 4.2 #9 volatility targeting
- On the first trading day of each month: σ = standard deviation of the daily returns of the reference series over
  the last W sessions (up to t−1) × √252; exposure e = min(cap, target / σ), applied to every leg. A change smaller
  than 0.1 is not traded (no-trade band).
- Reference series: P1 the S&P 500 1× fund NAV; P2 a half/half basket of the two 1× funds rebalanced daily (computed,
  not held).

### 4.3 #12 drawdown floor
- Drawdown = fall of the portfolio's unit value (time-weighted, §8) from its highest close since the window start or
  since the last resume. Checked daily: if the drawdown at the close of t−1 is ≥ X, the exposure of every leg is cut to
  **1×** (B ≥ 2 only) or **0×** at the close of t (a cut never raises an exposure: min of the two).
- Resume to the rule's normal exposure: **peak** = the 1× reference (P1: S&P 500 1× fund; P2: half/half 1× basket
  rebalanced yearly, computed, not held) closes above its highest close up to the trigger day; **signal** (combined
  variants only) = the trend signal of §4.1 computed on the same 1× reference with the variant's N and b turns on at a
  check day after having been off at some check day since the trigger (P2: one signal on the basket, not per leg). On
  resume the high-water mark of the unit value restarts at that close.

### 4.4 #11 rebalancing (P2)
- **none**; **yearly** (first trading day of each calendar year back to half/half); **band** (any close where one leg
  is outside 40-60% of the invested legs, back to half/half); **flow** (deposits only: each deposit goes wholly to the
  leg below its target weight; no sales). Rebalancing keeps each leg's fund mix. In stage 1 (§6) every rule variant of
  P2 uses **yearly**.

### 4.5 Combinations
- **#8+#12**: the trend filter's exposure, further cut by the floor when it fires.
- **#9+#12**: the volatility exposure, cut by the floor.
- **#8+#9**: while the signal is on, the leg's exposure = the volatility exposure (P2: the same e for every leg that is
  on); off actions as §4.1 (0× or switch).
- No full product of all rules: three pairs on a reduced grid, chosen so that each rule's main parameter stays free.

## 5. Grids (per portfolio; "eligible" = B ≤ 2 and cap 2; 3× and cap 3 only for comparison)

| Family | Parameters | P1 | P2 |
|---|---|---|---|
| F0 none | B {1, 2, 3}; P2 rebalancing {none, yearly, band, flow} | 3 | 12 |
| F8 SMA | N {150, 200, 250} × b {0, 1, 2}% × check {W, M} × off {1×, 0×, switch (P2)} × B {1, 2, 3}; off 1× needs B ≥ 2 | 90 | 144 |
| F9 vol target | target {10, 15, 20}% × W {20, 60} × cap {2, 3} | 12 | 12 |
| F12 floor | X {15, 20, 25}% × cut {1×, 0×} × B {1, 2, 3}; resume peak; cut 1× needs B ≥ 2 | 15 | 15 |
| F8+12 | N 200 × b {0, 2}% × check {W, M} × off {0×, switch (P2)} × X {15, 20, 25}% × cut 0× × resume {peak, signal} × B {1, 2, 3} | 72 | 144 |
| F9+12 | target {10, 15, 20}% × W {20, 60} × cap {2, 3} × X {15, 20, 25}% × cut {1×, 0×} × resume peak | 72 | 72 |
| F8+9 | N {150, 200, 250} × b {0, 2}% × check M × off {0×, switch (P2)} × target {10, 15, 20}% × W {20, 60} × cap {2, 3} | 72 | 144 |
| Total | | 336 | 543 |

## 6. Stages and windows

**Stage 1 (tuning and test, the whole grid)**: uśrednianie, no tax, P2 yearly rebalancing (except F0).
- Rolling 10-year windows starting on the first trading day of every month (study #4 §6): P1 in A1 (starts
  1929-01 .. 2001-09, about 873) and in B (37); P2 in A (362) and in B (37). Windows lie wholly in one segment.
- Fixed windows: P1 S29 1929-01-02 .. 1938-12-31, S39 1939-1948, S49 1949-1958, S59 1959-1968; both portfolios D70,
  D80, D90, D00, L40, P13a, P10, P13 (study #4 §6); P1 also L83 1929-01-02 .. 2011-09-16.

**Stage 2 (the chosen variants of §7, the F0 baselines and the benchmark)**: plan {uśrednianie, lump} × tax {none,
PIT19, no-sale (uśrednianie only)} × P2 rebalancing {none, yearly, band, flow}, every fixed window; rolling windows
for uśrednianie × tax {none, PIT19, no-sale} at yearly, and for every rebalancing mode at tax none. Plus the crash
table (§8).

## 7. Candidate criteria, frontier and choice (all on stage 1, pre-tax)

Per window w, with the benchmark computed in the same window, plan, costs and tax treatment (benchmark = half/half 1×
yearly; for P1 windows starting before 1971-08-23 the reference is S&P 500 1× monthly purchases, stated in every table):

| | Meets when |
|---|---|
| **K1** | IRR ≥ benchmark + 4 points and max DD ≤ 30% (Piotr's criterion so far) |
| **K2** | IRR ≥ benchmark + 3 points, max DD ≤ 37% and longest time under water ≤ 5 years |
| **K3** | IRR ≥ benchmark and max DD ≤ 25% |
| **K4** | IRR / max DD ≥ benchmark's ratio + 0.25 × \|benchmark's ratio\| (= 1.25 × when positive) |

Per variant and segment: share of rolling windows meeting each K, median and 10th percentile of the IRR excess over the
benchmark, median, 90th percentile and worst max DD, median longest time under water.

**Frontier**: eligible variants of each portfolio not dominated in segment A on (higher median IRR excess, lower 90th
percentile max DD); listed with their segment B values.

**Choice per family and criterion** (segment A only): score = share of A windows meeting K. **Best point** = highest
score. **Family centre** = highest score among eligible configurations of which at least half of the one-step
neighbours score ≥ own score − 0.10 (one step = one parameter moved to its adjacent value in the table of §5; for
categorical parameters every other value is adjacent; B {1, 2} is a parameter). Ties: higher median IRR excess, then
lower 90th percentile DD, then grid order. A family where no eligible variant meets K in any A window has no choice for
that K ("none"). Segment B then shows the same configurations unchanged; nothing is re-chosen on B.

## 8. Measures

Study #4 §8 (IRR, max DD of the unit value, longest time under a previous high, worst calendar year, return/DD, final
value, below paid in, tax paid) plus: rule switches per year (trades caused by a change of target exposure, not
deposits or rebalancing), share of days with exposure > 1, average exposure, transaction costs paid.

**Crash table** (stage 2 variants, lump, no tax, the long window containing the episode: P1 L83, P2 L40, both P13):
episodes 1929-09-16 .. 1932-06-01, 1973-01-11 .. 1974-10-03, 1980-01-21 .. 1982-08-12 (gold), 1987-08-25 ..
1987-12-04, 2000-03-24 .. 2002-10-09, 2007-10-09 .. 2009-03-09, 2020-02-19 .. 2020-03-23, 2022-01-03 .. 2022-10-12.
Per episode: unit-value change from start to end, max drawdown inside the episode, first day the exposure was cut
(or none), exposure at the episode end, against the same base without rules.

## 9. Validation gate (before any result is used)

1. **Reproduce study #4**: F0 with transaction cost 0 must reproduce research-b `out/study4/measures.csv` (P1 = S&P
   alone; P2 = half/half none and yearly; B 1, 2, 3; both plans; tax none and PIT19; every fixed window): IRR within
   0.1 point, max DD within 0.5 point. Otherwise the difference is explained first.
2. **Bridge**: the same with transaction cost 0.1%.
3. Hand checks in the review: a few trend-filter switch days, one month of volatility targeting, one floor trigger and
   resume, one no-sale month.

## 10. Implementation and outputs

Deterministic stdlib-only Python in research-b `tools/scratch/study5_*.py` reusing `study4_data.py` and
`study4_model.py` (implemented by Codex, reviewed by Claude), unit tests `tests/test_study5.py`. Outputs: research-b
`out/study5/`, this repository `results/study5/` (README + CSV), the conclusion in `docs/backlog.md`, Piotr's report in
Polish.

Simplifications (as study #4 plus): funds before 2006 (and gold before 2004, US gold ownership before 1975) are
hypothetical; signals act at the next close (no intraday stops); one financing spread; tax in USD; no IKE limit.
