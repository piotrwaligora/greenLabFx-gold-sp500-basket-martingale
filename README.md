# greenLabFx: Can diversification save a martingale?

**A gold + S&P 500 basket martingale, tested on 13 years of real tick data**

A **greenLabFx** research project by greenLab. Research lead: **Piotr**. Data October 2013 - October 2026; research
done 1-7 December 2026, in the open.

> **Status: closed (7 December 2026).** The answer is **no**. Holding the two assets beats the martingale, even
> though the assets themselves turned out to be an excellent pair. Studies, data, code and every MT5 run are below.
> This is not investment advice. Martingale position sizing can lose the whole account. This repository is research.

---

## Abstract

Gold and the S&P 500 both rose over the long run and move almost independently. The idea was that a buy-only
martingale on a 50/50 basket of the two might recover from every drawdown. We tested it in the MetaTrader 5 strategy
tester on Dukascopy tick data from 16 October 2013 to 9 October 2026, with realistic costs: spread from the ticks, a
raw-account commission and historical day-by-day financing. Each spec was fixed before its first number was
computed, and two data windows were never touched.

1. **The pair is real.** Daily gold and S&P 500 returns correlate at **+0.08** in the tick data (2013-2026) and at
   **−0.02** over 1971-2011. A 50/50 basket has a smaller drawdown than either asset alone at every leverage tested.
2. **H1, survival, is rejected for the plain martingale.** Without a cap on additions, **52%** of the parameter grid
   blew the account in 2026 and **27%** in 2020-2022. A cap of 1-2 additions removes every stop-out in every test
   block.
3. **H2, beating buy and hold, is rejected.** The best variant earned 8.1% a year at a 51% drawdown. Buying the basket
   with the whole deposit earned 8.98% at 31.5%. Per unit of risk the dip-buying family D beat buy and hold (CAGR /
   max DD 0.34 vs 0.29), but not in dollars.
4. **A three-leg trailing exit, designed by Piotr, is the one exit change that worked.** It lifts family D from 0.35
   to a **0.55-0.64 plateau** of CAGR / max drawdown. With a cap of 2 additions it scores **0.62** (7.5% a year, 12%
   drawdown). Surviving a 40% joint crash then needs about 28,000 USD of capital.
5. **The same assets in plain funds do as well, with no margin call.** A 50/50 gold + S&P 500 fund scores 0.50-0.64
   at 1×. Every bit of value the strategy delivered came from the assets and their low correlation, not from the
   martingale.

<p align="center"><img src="docs/figures/summary-ratio.svg" alt="CAGR / max drawdown of every variant" width="860"></p>

---

## 1. Question and hypotheses

A martingale ("add after a loss") wins in theory until it runs out of money. The thesis: two rising, weakly correlated
assets make that moment rare enough to matter.

| | Hypothesis | Verdict |
|---|---|---|
| **H1** | A buy-only 50/50 gold + S&P 500 basket martingale **does not wipe out the account** from October 2013 to October 2026 under realistic costs. | **Rejected** for the plain martingale; holds only with a cap on additions |
| **H2** | If it survives, it **beats buy and hold** of the same basket on return and on return per unit of risk. | **Rejected** in dollars; partly met per unit of risk (family D, three-leg trailing) |

Success criterion for going live, set by Piotr before the results: beat monthly S&P 500 purchases by at least
**4 points a year** at a drawdown of at most **30%**. No variant came close.

## 2. Data and costs

| Item | Value |
|---|---|
| Platform | MetaTrader 5 strategy tester, **every tick based on real ticks** |
| Data | Dukascopy tick history imported as MT5 custom symbols `XAUUSD_2` and `USA_500_Index_2` (GMT+2 server clock with EU DST). The data is licensed and **not included** |
| Period | 16 Oct 2013 - 9 Oct 2026, 13 years. The index data before it has no spread or has day-long gaps |
| Closed data | **2011-09-19..2013-10-15 and everything after 2026-10-09** were never used for any run, chart or statistic; they are kept as a future out-of-sample test |
| Account | 10,000 USD at 0.01 lot (studies #1-#2), 30,000 USD at 0.03 lot (study T3); leverage 1:30 |
| Costs | Spread from the ticks; commission of a raw ECN account (3 USD per lot per side on gold, 0 on the index); **financing rebuilt day by day from the historical federal funds rate** plus the broker's markup ([docs/costs.md](docs/costs.md)) |
| Long history (fund studies) | S&P 500 daily since 1927 with Shiller dividends, gold fixing since 1968, 3-month T-bill (FRED) |

**A methodological finding:** applying a broker's *current* swap to *past* prices overstates financing **3-10 times**.
The tester's swap was therefore rebuilt from historical rates. Every result is reported in four cost variants: spread;
spread + commission; spread + commission + tester swap; spread + commission + historical financing. A configuration
profitable only on spread is rejected.

## 3. Method

- **Pre-registration.** Every study has a spec committed before its first run: questions, grids, selection rule and
  pass/fail rule ([docs/](docs/)). Amendments are recorded before the runs they add.
- **Selection blocks and checking blocks.** Parameters were chosen on interleaved blocks (Oct 2013-2014, 2016-2018,
  2020-2022) and judged on blocks not used for selection (2015, 2019, 2023-2025, 2026). Each family was then run once
  over the whole period, because a martingale's risk depends on the order of events.
- **Families, not golden shots.** The pick is a **plateau**: a parameter point whose one-step neighbours score almost
  as well, never the single best cell of a grid. Every report shows the best point and the family centre side by
  side.
- **Evidence.** Every MT5 run goes through a local execution harness: compile, tester, report, SHA-256 of the
  evidence ([experiment-ledger.csv](experiment-ledger.csv), orders in [orders/](orders/)). Optimiser rows were re-run
  as single backtests and matched to the cent.
- **Independent review.** Nobody approves their own code (section 8).

## 4. Results

### 4.1 Gold and the S&P 500 really are a pair

Correlation of log returns; the last two columns give the price change over the period (S&P: price index, without
dividends).

| Period | Dates | Daily | Monthly | Gold | S&P 500 |
|---|---|---|---|---|---|
| 1971-2011 (London/Frankfurt fixing) | 1971-08-23 .. 2011-09-16 | −0.02 | −0.01 | +4048% | +1125% |
| **2013-2026 (tick data)** | 2013-10-16 .. 2026-10-09 | **+0.08** | **+0.06** | +227% | +353% |
| 1971-80 | | −0.02 | +0.03 | +1263% | +37% |
| 1981-90 | | +0.01 | −0.01 | −35% | +142% |
| 1991-2000 | | −0.03 | −0.07 | −30% | +304% |
| 2001-10 | | −0.05 | +0.03 | +426% | −2% |
| 1973-74 bear market | 1973-01-11 .. 1974-10-03 | +0.03 | +0.11 | +137% | −48% |
| 1980-82 bear market | 1980-11-28 .. 1982-08-12 | +0.18 | +0.33 | −46% | −27% |
| 2000-02 bear market | 2000-03-24 .. 2002-10-09 | −0.16 | +0.01 | +12% | −49% |
| 2007-09 bear market | 2007-10-09 .. 2009-03-09 | −0.08 | +0.08 | +26% | −57% |
| 2020 COVID crash | 2020-02-19 .. 2020-03-23 | +0.20 | n/a | −4% | −34% |
| 2022 bear market | 2022-01-03 .. 2022-10-12 | +0.07 | +0.17 | −7% | −25% |

- Over half a century the correlation is **practically zero**. Even over a single year it stays between about −0.37
  and +0.35 (chart below). The two assets take turns: gold led in the 1970s and 2000s, stocks in the 1980s and 1990s.
- **The hedge is not guaranteed.** Gold rose in 3 of the 6 bear markets (1973-74, 2000-02, 2007-09). It fell slightly
  in 2020 and 2022, and in **1980-82 both fell hard together** (gold −46%, S&P −27%). This matches the literature:
  gold is a safe haven only briefly and not in every crisis ([Baur & Lucey,
  2010](https://econpapers.repec.org/RePEc:bla:finrev:v:45:y:2010:i:2:p:217-229);
  [PMC9013628](https://pmc.ncbi.nlm.nih.gov/articles/PMC9013628)).
- Since 2020 the one-year correlation has drifted up to +0.2..+0.35: diversification still works, but less than
  before.
- Study #3 measured −0.04 monthly for 2013-2026 with samples on the 15th of each month; this table samples at month
  end. Both are close to zero.

<p align="center"><img src="docs/figures/rolling-correlation.svg" alt="Rolling one-year correlation 1972-2026" width="860"></p>
<p align="center"><img src="docs/figures/growth-2013-2026.svg" alt="Growth of gold, S&P 500 and the 50/50 basket" width="860"></p>

Worst joint fall of a half/half basket in the history studied: 1980-82 **−37%**, 2008 **−30%**, 1974 **−25%**;
2013-2026 at most **−18%**.

### 4.2 H1: when the martingale survives and when it does not

| Setting | What happened |
|---|---|
| No cap on additions, 2026 block from zero (1,320 grid points) | **52% of points hit a stop-out**, median drawdown 69% |
| No cap, 2020-2022 block | 27% of points hit a stop-out |
| Family A (multiplier 1.5, no cap), 2026 from 10,000 USD | −6,916 USD, drawdown **75.7%** (chart below) |
| Families A-C over the full period from 2013 | Survived with drawdowns of 28-51%, helped by the starting point; started fresh in 2026, the same families reached 52-77% |
| Cap of 1-2 additions (study #2) | **No stop-out in any of the 7 blocks**; 2026 drawdown of A and B down from 76-77% to 30% |

<p align="center"><img src="docs/figures/mt5/check-2026-A-balance.png" alt="MT5 balance, family A, 2026 block" width="820"><br>
<sub>MT5 tester balance curve (x axis: trades), family A without a cap, checking block 2026, from 10,000 USD: months of
small profits, then the gold bubble and its burst.</sub></p>

**Stress test at the 9 Oct 2026 prices** (gold 4,193, S&P 7,774). An equal joint fall with no bounce, until the
margin level reaches 50%. Joint fall the account survives, 30,000 USD at 0.03 lot:

| Family (cap on additions) | Survives a joint fall of | A repeat of 1980-82 (−37%)? |
|---|---|---|
| B (1) | 45% | yes |
| C (2) | 26% | **no** |
| D (none) | 27% | **no** |
| D (2) | 42% | yes |

Capital needed to survive a **40%** joint fall at a 0.03-lot base:

| Family | cap 1 | cap 2 | cap 3 | cap 4 | no cap |
|---|---|---|---|---|---|
| B | 27k | 54k | 100k | 173k | never |
| C | 26k | 46k | 72k | 107k | never |
| D | 20k | 28k | 36k | 42k | 61k |

**Answer to H1:** diversification does **not** save an uncapped martingale. Survival needs a hard cap on additions
and then enough capital that the strategy no longer fits a small account.

### 4.3 H2: does it beat buy and hold?

Full period, 10,000 USD, net after historical financing (studies #1 and #2;
[results/full-period](results/full-period/README.md), [results/study2](results/study2/README.md)):

| Variant | 10,000 → | CAGR | Max DD | CAGR / DD |
|---|---|---|---|---|
| **Buy and hold** of the basket with the whole deposit | 30,545 | **8.98%** | 31.5% | 0.29 |
| B, multiplier 1.75, no cap (study #1) | 27,562 | 8.12% | 50.9% | 0.16 |
| C, multiplier 1.5, cap 2 (study #2) | 22,124 | 6.31% | 23.2% | 0.27 |
| D, multiplier 1.0 = buying on dips, no cap | 20,588 | 5.72% | 16.7% | **0.34** |

- **No variant beats buy and hold in dollars.** With a fixed small lot the EA keeps most of the capital idle and
  closes baskets at small profits, so the strong trends go to the plain holder.
- Per unit of risk the dip-buying family D was better (0.34 vs 0.29). That raised the next question: can a better
  exit or position sizing turn this into more dollars?

<p align="center"><img src="docs/figures/mt5/study2-full-D-balance.png" alt="MT5 balance, family D, full period" width="820"><br>
<sub>MT5 balance curve, family D, 16 Oct 2013 - 9 Oct 2026, 10,000 → 20,588 USD (686 trades).</sub></p>
<p align="center"><img src="docs/figures/mt5/full-buy-and-hold-balance.png" alt="MT5 balance, buy and hold" width="820"><br>
<sub>MT5 balance curve, buy and hold of the basket with the whole deposit, same period.</sub></p>

### 4.4 The three-leg trailing exit (study T3)

A first test ([results/giveback](results/giveback/README.md)) showed that a simple one-distance trailing stop barely
helps (0.35 → 0.38). Piotr then designed a different exit, tested in study T3
([docs/trailing3-spec.md](docs/trailing3-spec.md), [results/trail3](results/trail3/README.md)).

**The design.** When the basket's profit reaches an **arming level** (a % of the invested notional), the position is
split into three equal legs, each with its own trailing stop:

| Leg | Role | Trailing distance |
|---|---|---|
| 1 | **fast**: locks in the profit already made | X1 (0.25-0.5%) |
| 2 | **medium**: rides a normal swing | X2 (0.5-1.5%) |
| 3 | **slow trend follower**: stays for the big move | X3 (1.5-10%), plus a maximum holding time |

There are two versions. In the *waiting* version no new basket starts until the last leg has closed. In the *runner*
version leg 3 is detached and a new basket may start at once. EA v1.05 also adds lot sizing as a % of the balance
(0 = off).

**Search.** A 10-second-bar simulator first screened 324 configurations per family; it was validated against MT5 for
family D. Then MT5 ran **22 native optimisations with 138 passes**, each over the full 13 years on real ticks, and
every pass completed. Wherever the best point sat on the border of the grid, the grid was extended past that edge
(spec amendments 2-5).

**Why this family.** The pick is not the best cell. It is the region where the result stays **above 0.5**, the level
of a plain 1× gold + S&P fund, for every neighbouring setting. For family D in the runner version, every arming of
0.125-0.5% and leg-3 distance of 3-5% at 4,380-8,760 hours lands at **0.55-0.64**. Outside that window (X3 below 3% or
above 5%, or a shorter holding time) the result falls back to 0.36-0.50. A plateau like this is far more likely to
repeat on unseen data than an isolated peak.

<p align="center"><img src="docs/figures/t3-plateau-D-runner.svg" alt="Plateau of the three-leg trailing for family D" width="860"></p>

| Family, version | Pick | Arming % / X1 / X2 / X3 / hours / cap | CAGR | Max DD | CAGR / DD | Weakest neighbour |
|---|---|---|---|---|---|---|
| **D runner** | **cap 2 (candidate)** | 0.25 / 0.5 / 1 / 4 / 4380 / 2 | **7.46%** | **12.1%** | **0.62** | (cap 1: 0.51) |
| D runner | best point | 0.25 / 0.5 / 1 / 3 / 4380 / none | 6.97% | 10.9% | 0.64 | 0.41 |
| D runner | family centre | 0.5 / 0.5 / 1 / 5 / 4380 / none | 7.76% | 13.9% | 0.56 | 0.49 |
| B runner | family centre | 1.125 / 0.5 / 0.5 / 5 / 4380 / 1 | 7.35% | 14.6% | 0.50 | 0.42 |
| C runner | best = family | 0.25 / 0.5 / 1 / 7 / 4380 / 2 | 8.37% | 18.2% | 0.46 | 0.43 |
| D waiting | family centre | 0.25 / 0.5 / 1.5 / 5 / 168 / none | 3.61% | 6.9% | 0.52 | 0.34 |
| No trailing, same scale | | | | | D 0.35, B 0.36, C 0.33 | |

30,000 USD, 0.03 lot, 16 Oct 2013 - 9 Oct 2026, tester swap basis; the historical-financing estimate differs by
0.00-0.03.

- **Controls.** One trailing leg instead of three tops out at 0.39 for D, so the three legs matter. Caps on additions
  for D runner score: cap 1 0.51, cap 2 **0.62**, cap 3 0.63, none 0.63. Cap 2 keeps almost all of the result and
  survives a crash the size of 1980-82.
- **Lot as % of the balance** did not scale linearly at 30,000 USD. Gold's minimum lot step quantises the position:
  0.01 lot is about 4,000 USD of notional at 2026 prices.
- **What it means.** Three-leg trailing roughly doubles the return per unit of risk of the dip-buying family. It
  crosses the 0.5 threshold that a simple trailing exit could not reach. It still only equals what a plain fund on
  the same two assets gives, and it needs a 28-30k USD account.

### 4.5 The same assets in funds (studies #3-#5)

Every strategy's value came from gold and the S&P themselves, so the last studies measured plain holding directly:
daily-reset funds at 1×, 2× and 3×, monthly purchases and lump sums, Polish taxes. The history goes back to 1971, and
to 1928 for the S&P alone.

| Plan, gold + S&P half each, 2013-2026 | 1× | 2× | 3× |
|---|---|---|---|
| Monthly purchases, IRR / max DD | 14.0-14.3% / 22% | 21.8-22.5% / 41-42% | 27.0-28.1% / 57-58% |
| Lump sum, CAGR / max DD | 11.8-12.2% / 24% | 19.0-19.9% / 48% | 24.0-25.5% / 67-68% |

- 2013-2026 is the **best regime for leverage in the whole history**. Over 1971-2011, 2× beats 1× in only 63% of
  10-year windows, with drawdowns up to 76-91% and up to 16-17 years under water
  ([results/study4](results/study4/README.md)).
- Fund rules (200-day moving average, volatility targeting, a drawdown floor) look excellent on 1929/1971-2011. Tested
  unchanged on 2013-2026, most of them lose to plain leverage. Two families hold in both periods, at +1 to +2.5
  points over the benchmark ([results/study5](results/study5/README.md)).
- An MT5 CFD lags a fund on the same assets by 2-4 points a year: it pays financing on the whole notional and gets no
  dividends.

### 4.6 Choosing the fund portfolio (study #7)

The last study asked the practical question: S&P 500 alone or with gold, and how much gold; 1× or 2×, and when;
how often to rebalance. Gold weights 0-70% were run through plain holding and through the two rule families that held
in study #5, at their middle settings, with no tuning: **V** = 200-day moving average + volatility targeting at 20%
(exposure 0-1× or 0-2×), and **D** = moving average + a 20% drawdown floor. The weight was chosen by the plateau rule
on 1971-2011 only (362 ten-year windows) and then tested unchanged on 2013-2026. The simulator reproduces study #5
to 0.00 points on 2,439 windows.

| Monthly purchases, no tax | Gold | Exposure | 1971-2011 IRR / max DD | 2013-2026 IRR / max DD |
|---|---|---|---|---|
| Variant 1, main | 40% | 0-2×, gold 2× | 16.0% / 34% | 16.4% / 23% |
| Variant 2, UCITS only | 50% | S&P 0-2×, gold 0-1× | 13.4% / 33% | 14.1% / 16% |
| Variant 3, calm | 20% | 0-1× | 11.5% / 27% | 11.2% / 12% |
| Benchmark: gold + S&P 50/50, 1× | 50% | 1× | 9.6% / 39% | 14.4% / 20% |
| S&P 500 alone, 1× | 0% | 1× | 9.6% / 56% | 14.7% / 34% |
| Gold + S&P 50/50, 2×, no rules | 50% | 2× | 11.3% / 76% | 23.0% / 36% |

- **Gold helps inside the rule.** With rule V at 0-2×, 20-40% gold beats the S&P alone over 1971-2011: a median
  ten-year IRR of 14.1% instead of 13.3%, 9.1% instead of 7.6% in the worst tenth of windows, and a 34% instead of a
  40% drawdown. In the 2013-2026 test, 20-30% gold added 0.4-1.1 points and 40% cost 0.7 points.
- **2× belongs inside the rule, not outside it.** Plain 2× drew down 63-88% in history. Volatility-targeted 0-2× beat
  0-1× in 98% of 1971-2011 windows (median +3.7 points), in every decade, for 10 more points of drawdown. Full 2× is
  taken only above the moving average and at volatility of 10% or less; below the average the sleeve goes to cash.
- **Rebalancing: once a year or at a ±10-point band, the result is the same.** Not rebalancing earns 0.3-0.7 points
  more with a deeper drawdown. Switching by new contributions only, with no sales, removes the protection: the drawdown
  goes back to 69-74%.
- **Taxes decide a lot.** In a Polish tax-free IKE account the rule keeps its numbers; with 19% capital-gains tax every
  exit to cash is a taxable sale and costs 1.9-2.7 points a year.
- **No variant clears +4 points over the benchmark in the test period**, the strict criterion K1. Over 1971-2011 all
  three beat it by 1.9-6.4 points with a smaller drawdown. The rule works as insurance against a long bear market, and
  that insurance costs something in calm years like 2013-2026.

The study also produced a monthly tool, a one-page recipe and a list of UCITS funds, kept in the private workspace.
Each variant comes with thresholds that say when to stop trusting the rule, such as a drawdown above 44% or more than
3.7 years under the peak for variant 1 ([results/study7](results/study7/README.md)).

## 5. Conclusions

1. **Gold and the S&P 500 are a genuinely good pair.** Their correlation is about zero over 55 years, and a 50/50
   basket has a smaller drawdown than either part. The hedge can fail when both fall together, as in 1980-82.
2. **Diversification does not save a martingale.** Without a cap it blows up in a large part of the parameter space;
   with a cap it survives but does not beat holding.
3. **The exit can matter more than the entry.** A three-leg trailing exit with fast, medium and slow legs is the only
   change in this project that crossed CAGR / DD 0.5, and it did so on a broad plateau, not on a single point.
4. **Holding the assets is the better instrument.** The same return per unit of risk is available in plain funds from
   a few hundred dollars, with no margin call, no VPS and no code to maintain. A clear negative result is still a
   result: it saves real money.
5. **For a fund portfolio, the rule matters more than the leverage.** 20-50% gold with a moving-average filter and
   volatility-targeted 0-2× exposure gave the best long-run trade-off over 1971-2011. In 2013-2026 the main variant
   stayed ahead of the benchmark (16.4% vs 14.4%) and the calmer ones trailed it with smaller drawdowns, so none met
   the strict criterion of +4 points.

## 6. Limitations

- **One market history.** All MT5 work uses the same 13 years, searched many times. The closed windows
  (2011-09-19..2013-10-15, after 2026-10-09) are untouched and remain the real out-of-sample test; no demo forward test
  was run.
- **Ticks from one source.** Dukascopy ticks are not a given broker's ticks; spreads and slippage around news may be
  worse elsewhere.
- **Costs are modelled.** Commission follows one raw-account profile; financing is rebuilt from historical rates plus
  a fixed markup.
- **Simplified stress test.** It assumes an equal joint fall with no bounce, swap or commission.
- **Optimisation basis.** T3 values are on the tester swap basis; the official historical-financing basis differs by
  up to 0.03. B and C in T3 rest on MT5 only (their simulator failed its validation gate).
- **Fund studies are simulations,** with simplified fund mechanics and taxes modelled by general rules (not tax
  advice).

## 7. Studies and files

| Study | Question | Spec | Results |
|---|---|---|---|
| #1 | Survival (H1) and edge (H2) of the basket martingale, families A-G | [docs/spec.md](docs/spec.md) | [full period](results/full-period/README.md), [families](results/families/README.md), [checking blocks](results/checking/README.md) |
| #2 | Cap on additions and basket cut for every family | [docs/study2-spec.md](docs/study2-spec.md) | [results/study2](results/study2/README.md) |
| Giveback | Do baskets give back profit? A simple trailing stop | | [results/giveback](results/giveback/README.md) |
| #3 | Monthly purchases and lump sum in MT5 and in funds, leverage | [docs/study3-spec.md](docs/study3-spec.md) | [results/study3](results/study3/README.md) |
| #4 | Gold + S&P funds 1×/2×/3× over 1971-2026, taxes | [docs/study4-spec.md](docs/study4-spec.md) | [results/study4](results/study4/README.md) |
| T3 | Three-leg trailing exit, families B, C, D | [docs/trailing3-spec.md](docs/trailing3-spec.md) | [results/trail3](results/trail3/README.md) |
| #5 | Fund risk rules: moving average, volatility target, drawdown floor, rebalancing | [docs/study5-spec.md](docs/study5-spec.md) | [results/study5](results/study5/README.md) |
| #7 | Fund portfolio: gold weight, 1× or 2×, rebalancing, taxes | [docs/study7-spec.md](docs/study7-spec.md) | [results/study7](results/study7/README.md) |

Decisions and the reasoning between studies: [docs/backlog.md](docs/backlog.md).

```
MQL5/Experts/            the EA (GreenLabFx_GoldSpxBasketMartingale.mq5, v1.05) and the monthly-purchase EA
orders/                  one JSON order per test series: the single source of truth for every MT5 run
results/                 summaries, deal-list cost variants, maps, CSVs of every pass
docs/                    specs, costs, backlog, reviews; docs/figures = the charts on this page
experiment-ledger.csv    every MT5 run: order, task id, status, verdict
```

The correlation charts and the T3 plateau chart come from open data only. They were made with a stdlib Python
script, kept in the private research workspace together with the simulator and the data loaders. The balance curves
are the MT5 tester's own report images.

## 8. How the project was run

| Role | Who | Responsibility |
|---|---|---|
| **Research lead** | **Piotr** | The thesis, every research decision and criterion, the three-leg trailing design, the choice of families, the decision to close the line |
| Research assistant and developer | Claude (Anthropic, via Claude Code) | Draft study designs, the EA in MQL5, test orders, simulators, result checks and write-ups |
| Independent reviewer and implementer | Codex (OpenAI, `gpt-6.2-astra`) | Independent review of every EA change; analysis scripts, reviewed by Claude |
| Test execution | Local MT5 execution harness (private) | Compiles the EA, runs the tester and the optimiser, stores reports with SHA-256 evidence |

One branch and one pull request per step, reviewed before merge. Every number above can be traced to an order, a
pull request and an MT5 report.

## Licence

Copyright (c) 2026 greenLab (Piotr). All rights reserved. The source is public for review and portfolio purposes; no
licence to use, copy or sell the EA is granted.

---
Research design and code co-written with [Claude Code](https://claude.com/claude-code); reviewed by Codex.
