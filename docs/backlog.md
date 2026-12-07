# Backlog

The roadmap after study #1 and ideas that are **not** part of it (docs/spec.md v1.0). They change the hypothesis, so they wait for its
answer and get their own spec, selection blocks and checking blocks.

## Success criterion for any EA (decided by Piotr, 3 Dec 2026)

Real money will go either into a monthly S&P 500 purchase plan, gold + S&P 500, or an EA - and an EA only if it has
a real edge. An EA is worth running (VPS, maintenance, the risk of a frozen terminal) only if, on the same years and
costs, it beats **monthly S&P 500 purchases by at least 4 percentage points a year** with a **maximum drawdown of at
most 30%**. If nothing reaches that, the answer is the monthly S&P 500 plan and forex is dropped - an acceptable
result. Study #3's monthly-purchase backtest is therefore the benchmark and is run early.

## Roadmap (decided by Piotr, 1 and 3 Dec 2026)

### Study #1 (this repository, docs/spec.md v1.0 + amendment 1)

1. Selection maps S1-S3 and the grid extension (amendment 1).
2. **Family choice, done twice and compared:** Claude ranks and proposes the best families from the maps; Piotr
   analyses the same runs on his own and chooses; the two choices are compared and Piotr decides. The families and a
   "no drama" criterion are written into this repository before any checking block is run.
3. Checking blocks C1-C4 (H2) and the families on the full period. The full-history map (spec step 4) is dropped
   (Piotr, 3 Dec 2026): 40-60 h of MT5 for an answer the blocks already give (stop-outs 27% in S3, 16-27% in 2026).

### Conclusion of study #1 (4 December 2026)

Full period 16 Oct 2013 - 9 Oct 2026, 10,000 USD, 1:30, real ticks, net after spread, commission and historical
financing day by day; every run checked by the checker (all consistent). Details: `results/full-period/README.md`.

| Variant (multiplier / trigger mode / add-on trigger % / basket TP % / divergence %) | 10,000 USD -> | CAGR | Max DD (relative) | Net / max DD | Stop-outs | Positions | Baskets |
|---|---|---|---|---|---|---|---|
| Buy and hold of the whole 10,000 | 30,545 | 8.98% | 31.5% | 2.63 | 0 | 2 | 1 |
| A 1.5 / 0 / 2.25 / 1.25 / 3.0 | 27,037 | 7.96% | 42.4% | 1.59 | 0 | 1,468 | 522 |
| B 1.75 / 0 / 2.5 / 0.75 / 6.0 | 27,562 | 8.12% | 50.9% | 1.33 | 0 | 1,664 | 649 |
| C 1.5 / 0 / 3.5 / 0.5 / 3.0 | 23,541 | 6.82% | 28.1% | 2.19 | 0 | 1,864 | 818 |
| D 1.0 / 0 / 4.0 / 1.0 / 7.5 | 20,588 | 5.72% | 16.7% | 3.44 | 0 | 686 | 278 |
| E 1.25 / 0 / 4.5 / 0.75 / 7.5 | 20,812 | 5.81% | 21.6% | 3.03 | 0 | 830 | 357 |
| F 1.0 / 0 / 5.0 / 1.5 / 6.0 | 18,099 | 4.68% | 19.6% | 2.64 | 0 | 398 | 164 |
| G (Codex) 1.0 / 0 / 4.5 / 0.75 / 7.5 | 19,609 | 5.32% | 18.9% | 3.29 | 0 | 758 | 326 |

Where each variant comes from:
- **Buy and hold:** gold + S&P basket bought with the whole 10,000 on 16 Oct 2013 and held to the end (no parameters).
- **A, B, C:** optimisation on S1 2013-14, S2 2016-18, S3 2020-22 -> families frozen on 3 Dec -> checking blocks
  C1 2015, C2 2019, C3 2023-25, C4 2026 (all FAIL in 2026) -> full period.
- **D, E, F:** optimisation on 2026 -> the same grids on S1, S2, S3 (four-block rule) -> full period (Claude's choice).
- **G:** as D, E, F, chosen independently by Codex.

**Parameters of the variants** (EA `GreenLabFx_GoldSpxBasketMartingale.mq5` v1.03; every other input at its
default: `InpMode` martingale, gold weight 50%, `InpBaseGoldLots` 0.01, `InpMaxLevels` 0 = unlimited, swap counted in
the basket P/L):

| Variant | `InpMultiplier` | `InpAddTriggerMode` | `InpAddTriggerPct` | `InpBasketTPPct` | `InpDivergencePct` | Where it comes from |
|---|---|---|---|---|---|---|
| A | 1.5 | 0 (basket loss) | 2.25 | 1.25 | 3.0 | selection blocks S1-S3, frozen 3 Dec (`results/families/DECISION.md`) |
| B | 1.75 | 0 | 2.5 | 0.75 | 6.0 | as A |
| C | 1.5 | 0 | 3.5 | 0.5 | 3.0 | as A |
| D | 1.0 | 0 | 4.0 | 1.0 | 7.5 | task 1c: 2026 optimisation, then the four-block rule (Claude) |
| E | 1.25 | 0 | 4.5 | 0.75 | 7.5 | as D (Claude) |
| F | 1.0 | 0 | 5.0 | 1.5 | 6.0 | as D (Claude) |
| G | 1.0 | 0 | 4.5 | 0.75 | 7.5 | as D, picked independently by Codex |

**How A-C were checked** (checking blocks, one backtest each, fresh 10,000; net USD, max equity DD, net/DD;
`results/checking/README.md`):

| Block | Buy and hold (26% of capital) | A | B | C |
|---|---|---|---|---|
| C1 2015 | −175, 3.2%, −0.55 | −5, 9.8%, −0.00 | −98, 10.3%, −0.09 | +57, 3.4%, 0.16 |
| C2 2019 | +488, 1.1%, 4.54 | +596, 1.0%, 5.92 | +653, 1.5%, 4.23 | +523, 1.0%, 5.01 |
| C3 2023-25 | +2,884, 5.4%, 4.62 | +5,495, 22.3%, 1.93 | +5,513, 20.7%, 2.06 | +4,516, 13.4%, 2.67 |
| C4 2026 (to 9 Oct) | +57, 16.8%, 0.03 | −6,916, 75.7%, −0.72 | +4,322, 77.0%, 0.45 | +4,105, 51.5%, 0.65 |

Verdict under the frozen criterion: A, B and C all **FAIL** in 2026 (DD above 35%). That led to task 1c.

**Task 1c: optimisation on 2026, then the families on the other years** (selection blocks S1-S3 and 2026, one
optimisation per block over the same grids; ratio, max equity DD, net USD, trades per block, from the maps):

| Family | S1 2013-14 | S2 2016-18 | S3 2020-22 | 2026 |
|---|---|---|---|---|
| D | 0.92, 2.8%, +265, 34 | 1.91, 3.0%, +603, 78 | 1.34, 18.3%, +2,506, 246 | 0.84, 26.5%, +2,623, 104 |
| E | 0.78, 2.7%, +219, 32 | 2.16, 2.9%, +640, 96 | 1.03, 24.3%, +2,554, 262 | 0.79, 29.4%, +2,781, 130 |
| F | 0.62, 2.7%, +172, 16 | 1.02, 3.7%, +400, 62 | 0.76, 21.2%, +1,645, 114 | 0.60, 22.4%, +1,562, 52 |
| G | 0.78, 2.7%, +219, 32 | 2.16, 2.9%, +640, 96 | 0.61, 19.5%, +1,450, 230 | 0.73, 25.3%, +2,202, 110 |

All seven variants were then run once over the whole period (table above).

- **Decision (Piotr, 4 Dec 2026): no variant goes live in its present form.**
  - **A, B, C** never go live as they are: full-period DD 28-51%, 52-77% in the 2026 block started from zero, and all
    three FAIL the frozen criterion (C's 28% over the full period is the luck of starting in 2013). They get a chance
    only after study #2 (protections: a limit on additions, a cut at x% of the account).
  - **D, E, F, G** are candidates, not ready: they were chosen on 2026 data and checked on the same years, so no
    untouched data is left and their result is inflated.
  - **Every family A-G** goes through study #2 first (protections as a safety limit, decided by Piotr on 4 Dec 2026,
    23:15), then the trailing exit and money management with the protections on: for A-C the protections are
    necessary (multiplier 1.5-1.75); for D-G they cut the tail before a growing lot multiplies it, since reaching the
    fund row of study #3 (about 12% a year for a lump) needs roughly twice their return.
  - The more variants are tested, the easier a lucky one; the final check is on something new: a forward test on demo
    or another broker's data (final stage).
- **Answer:** the best variant within a 30% drawdown earns 6.82% a year (C, DD 28.1%), 2.2 points a year below buy and
  hold of the whole deposit (8.98%, DD 31.5%). No variant beats buy and hold in dollars; B comes closest (8.12%) at a
  50.9% drawdown. Piotr's criterion (+4 points a year over monthly S&P 500 purchases at DD <= 30%) is out of reach
  for this strategy as it is: about 6 points a year short.
- **Why:** with a fixed 0.01 lot the EA uses a small fraction of the capital most of the time (1.1-1.4 entries per
  basket on average) and closes baskets at a small profit, so the strong trends go to buy and hold. With multiplier
  1.0 (D, F, G) it is no longer a martingale but buying on dips.
- **Per unit of risk** families D, E and G beat buy and hold (net/max DD 3.0-3.4 against 2.6), so money management
  at equal drawdown (a lot that grows with the account) may reverse the comparison, and a trailing exit may catch the
  trends; both are later steps of this roadmap.
- **Search:** 2026 map on the original grid (1,320 points): stop-out in 52% of points, median DD 69%. Four blocks (S1
  2013-14, S2 2016-18, S3 2020-22, 2026) with the extension grid (324 points per block, written down before running):
  of 2,236 points 828 have a stop-out somewhere, 1,403 qualify (no stop-out, ratio better than buy and hold in >= 3 of
  4 blocks), 926 are plateau centres, 251 pass the robustness filters (worst block DD <= 30%, neighbours <= 35%,
  >= 2 steps from a stop-out). Codex, independently, got the same counts and would trade none of the points (the best
  point earns about 220 USD in its weakest block); it named family G.
- **Sensitivity:** 2026 raised the drawdown of A, B and C from 13-16% to 28-51% (D-G nearly unchanged); a 0.1-point
  different swap moved D from 21.2% to 16.7% DD on the same prices.
- **Limitations:** 1c is exploratory - 2026 took part in choosing D-G, and picking the best of 2,236 points inflates
  the result; S2, S3 and the 2026 grid carry Factory's PASS_BUDGET flag (data of all points complete, shared points
  agree to the cent); buy and hold's worst year and time under water come from a daily valuation (approximation).
- **Next:** the benchmark for the success criterion is the monthly purchase of a real S&P 500 fund with dividends
  (study #3).

### Study #2: the same basket martingale with protections, for every family A-G (done 5 Dec 2026)

Spec: `docs/study2-spec.md` v1.1 (4 Dec 2026); run 4-5 Dec 2026 on Piotr's go; results `results/study2/README.md`.

A new EA version and a new spec with two parametrised protections, then the whole backtest flow again on the same
selection and checking blocks as study #1 (S1-S3, C1-C4), with families and criterion frozen before any checking
block:

- **Maximum number of additions** as a parameter (`InpMaxLevels`, already in the EA; 0 = no cap in study #1).
- **Account stop:** close the basket when the account is down x% (x a parameter) - the exact reference (from the
  deposit, the balance at basket entry or the equity peak) is fixed in the new spec.

Families: all seven of study #1 (A-G), with the same protection grid. For D-G the protections are a safety limit
for the money management step, not a source of profit. Question: does the martingale have an edge once its tail is
cut? An earlier martingale family lost even with limits
and a maximum level and was rejected (15 Oct 2026); this one rests on gold and the S&P 500 both rising in the long run
without strong correlation, so a basket of the two may recover where the earlier one did not.

### Conclusion of study #2 (5 December 2026)

All controls pass (off = study #1 to the cent for A-G; cap 4 = no cap for B-G; the cut and its 24-hour pause work).
Chosen protection and full-period result (10,000 USD from 16 Oct 2013 to 9 Oct 2026, net after historical financing):

| Family | Cap / cut | 10,000 → | CAGR | Max DD | Net/DD (study #1) | Verdict |
|---|---|---|---|---|---|---|
| A | 1 / 5% | 16,071 | 3.72% | 18.5% | 2.64 (1.59) | PASS |
| B | 1 / off | 19,751 | 5.38% | 19.1% | 2.60 (1.33) | PASS |
| C | 2 / off | 22,124 | 6.31% | 23.2% | 2.43 (2.19) | PASS |
| D | none / off | 20,588 | 5.72% | 16.7% | 3.44 (3.44) | PASS |
| E | none / off | 20,812 | 5.81% | 21.6% | 3.03 (3.03) | PASS |
| F | none / off | 18,099 | 4.68% | 19.6% | 2.64 (2.64) | PASS |
| G | none / off | 19,609 | 5.32% | 18.9% | 3.29 (3.29) | PASS |

- The cap on additions is what helps A-C (DD 42-51% -> 18-23%), at a cost of 0.5-4.2 points a year; the basket cut
  is chosen only for A and costs profit wherever it fires often. D-G need no protection.
- From a fresh 10,000 on all 7 blocks: no stop-out; in 2026 A and B fall from 76-77% to 30% DD, C from 52% to 41%.
- Every variant stays at 3.7-6.3% a year, far below the gold + S&P fund of study #3 (about 12% lump sum at 1×). The
  protections make A-C safe enough to go on, they do not create an edge. Next (roadmap): trailing take profit and money
  management with these protections on, both compared at equal drawdown.

### Decision after study #2 (Piotr, 5 December 2026)

Cross-family analysis of studies #1 and #2 (research-b `tools/scratch/s2_analysis.py`):
- With a 0.01-lot base the EA rounds every addition to 0.01, so the multiplier is quantised: 1.5 and 1.75 both give
  0.02 at the first addition, 1.25 gives 0.01 (E cap 1 equals G cap 1 to the cent). After the protections the
  families are two strategies: fixed lot (D, E, F, G; yearly results correlated 0.95-0.99) and a capped martingale
  1-2(-2) (A, B, C).
- CAGR / max DD: D 0.34, others 0.20-0.28, buy and hold in MT5 0.29, the gold + S&P fund of study #3 0.50-0.64.
  84-93% of every family's profit was made in 2020-2026; up to 2025 A-C ranked above D-G, 2026 reverses the order
  (D-G were chosen on 2026).
- D dominates A, B, F and G on the full period (higher CAGR and lower DD); C has the highest CAGR.

**Decision:** the next steps use families **B (cap 1), C (cap 2) and D (no protection)** only; A, E, F and G are
dropped. The basket cut is not optimised any more (a fixed catastrophe cut is tested only under money management);
caps tested only as {1, 2, none}; multiplier, trigger, TP and divergence stay frozen. **Stop rule:** if the trailing
take profit does not lift CAGR / max DD of B, C or D to about 0.5 (the 1x fund's level), the martingale line is closed
before money management. Note for money management: with larger lots the rounding disappears and the multiplier acts
at its nominal value, so B and C must be rerun there, not carried over.

### Giveback test: stop rule applied (5 December 2026)

Measured on study #2's full-period backtests, no new MT5 runs; full numbers in
[results/giveback/README.md](../results/giveback/README.md).
- Take-profit baskets give nothing back while held (they close at the first touch); a trailing stop after the take
  profit has a negative median gain at every distance, and in a validated offline simulator (D) the best of 24
  variants lifts CAGR / max DD only from 0.35 to 0.38 (B and C: 0.34 and 0.32 in a simulator that failed its gate).
- Upper bound "each basket closed at its own maximum profit": B 0.40, C 0.41, D 0.41.

**Result: the stop rule fires. The martingale line is closed;** the trailing take profit and money management steps
below are not run. The reference for any later EA stays the gold + S&P fund of study #3 (CAGR / DD 0.50-0.64 at 1×).

### Step after study #2: trailing take profit (decided by Piotr, 3 Dec 2026; not run, see the giveback test)

1. **Measure first:** a diagnostic EA change logs, per basket, its best floating profit and its profit at the close.
   If baskets regularly give back a large part of their best profit (as some MT5 equity curves suggest), a trailing
   exit is worth testing; if not, it is dropped.
2. **Design discussed with Piotr before any code** (activation level, trailing distance, how it interacts with the
   basket take profit and the breakeven exit).
3. Then the same flow: selection maps, families, checking blocks, full period.

### Step after that: money management (every family that passes, protections on)

- The base lot grows with the account (e.g. a lot per 10,000 USD of equity, a parameter).
- Compared with buy and hold of the whole deposit **at equal maximum drawdown**, plus an order-of-events check (a bad
  year at the start or at the equity peak).
- Common table for every variant (buy and hold, study #1 and #2 families, with trailing, with money management):
  annual return, maximum drawdown, return / drawdown, worst year, time under water, stop-outs.
- Finally a demo forward test of the finalist: the only data nobody has seen.

### Study #3: monthly purchases, a separate EA for comparison

- Start with 2,000 USD; for 10 years, on the 15th of every month, deposit and buy (MT5 `TesterDeposit`):
  gold only for 400 USD, the S&P 500 only for 400 USD, or both for 200 USD each (three variants).
- Then **leverage as a parameter**, from the smallest to the largest the broker allows, on the same backtests.
- Questions: (1) how many percent a year does the account grow with gold / S&P 500 / both; (2) does leverage on gold /
  S&P 500 / both wipe the account out over the long run.
- To fix in its spec: how leverage changes the position (e.g. buying notional = cash × leverage, since a fixed
  400 USD purchase is not changed by the account leverage alone), the 10-year window within the data (2013-10 to
  2026-10), and long-term financing costs, which decide question (2).

### Conclusion of study #3 (4 December 2026)

Done: spec `docs/study3-spec.md` (v1.0 + amendments 1-3), full numbers in `results/study3/README.md`. Piotr's
decisions after the report: **from now on gold + S&P 500 only, leverage at most 3×**, leverage diversification closed;
the reference is the daily-reset fund (ETF) over 2013-2026, the same period as study #1.

Gold + S&P 500 half each, ETF, 2013-2026 (final value · IRR a year · max unit-value drawdown; S&P dividend yield
1.3-1.8% a year):

| Plan | 1× | 2× | 3× |
|---|---|---|---|
| Monthly purchases (2,000 + 400 a month, 64,000 deposited) | 174-178k · 14.0-14.3% · 22% | 314-331k · 21.8-22.5% · 41-42% | 465-506k · 27.0-28.1% · 57-58% |
| Lump 10,000 | 43-44k · 11.8-12.2% · 24% | 96-105k · 19.0-19.9% · 48% | 163-190k · 24.0-25.5% · 67-68% |

- Every calendar year from zero (MT5, 1-3×): no stop-out, most years positive; worst year -5.8% (1×), -12.5% (2×),
  -18.8% (3×) of the money deposited.
- Gold and S&P returns are practically uncorrelated here (0.08 daily, -0.04 monthly): together they have a smaller
  drawdown than either alone at every leverage.
- For every later EA: it runs on MT5 CFDs, which pay financing on the whole notional and get no dividends - 2-4 points
  a year below a fund on the same assets. An EA has to beat the fund row above, not the MT5 result.

### Conclusion of study #4 (5 December 2026)

Gold + S&P 500 half/half in daily-reset funds 1×/2×/3× over 1971-2011 and 2013-2026 (spec `docs/study4-spec.md`,
numbers `results/study4/README.md`; T-bill + 0.5 financing, dividends net of 15%, monthly purchases). Study #3's
results are reproduced exactly; 2013-2026 turns out to be the best regime in the data for leverage.

| Monthly purchases, half/half | 1× | 2× | 3× |
|---|---|---|---|
| D70 / D80 / D90 / D00, IRR (no rebalancing) | 23.7 / 8.2 / 9.2 / 13.6% | 34.4 / 6.6 / 15.0 / 23.2% | 36.9 / 2.4 / 20.8 / 31.3% |
| 2013-2026 (P13), no rebalancing | 14.0%, DD 22% | 21.3%, DD 42% | 26.0%, DD 58% |
| 40 years 1971-2011, no rebalancing / yearly | 8.9 / 9.6%, DD 54 / 39% | 8.8 / 11.4%, DD 91 / 76% | 7.7 / 12.2%, DD 99 / 91% |
| 10-year windows 1971-2011: median IRR, worst DD | 9.4%, 52% | 10.0%, 90% | 8.9%, 98% |

- 2× beats 1× in 3 of 4 historical decades (not the 1980s) and in 63% of the 1971-2011 10-year windows, by a small
  median margin, at about twice the drawdown; in 2013-2026 it wins in every window. Worst fall 1980-1982 (−91% at 2×
  without rebalancing), up to 16-17 years below a previous high.
- Over 40 years yearly rebalancing turns 2×/3× from no gain into +1.8/+2.6 points over 1×; over 10 years it helps in
  about half the windows.
- PIT 19% costs 0.5-4.4 points a year at 2× (IKE none); physical gold (tax-free after 6 months) beats a taxed gold ETF
  when gold rises, and its 2-6% dealer spread costs only 0.2-0.6 points a year with monthly purchases.
- Piotr's criterion (+4 points over S&P 1×, DD ≤ 30%): never met by 2× or 3×; by 1× half/half with rebalancing only
  in the 1970s decade (and 5-7% of the rolling windows).

### Study T3: three-leg trailing exit (done 7 December 2026; spec docs/trailing3-spec.md, results/trail3)

Piotr reopened the trailing line on 6 Dec (three legs of 1/3: fast, medium, slow trend follower, a time limit on the
slow leg; version A "waiting" = no new basket while a leg is open, version B "runner" = leg 3 detaches with a
break-even floor). EA v1.05; simulator screen (1,029 configurations) then 138 MT5 passes (22 optimisations, grid
extended at the edges by pre-recorded amendments 1-5). 30,000 USD, base 0.03 lot, full period.

- **Family D runner passes the plateau rule:** CAGR/DD 0.55-0.64 (7.0-7.8% a year, DD 10.9-13.9%) over arming
  0.125-0.5% x leg-3 distance 3-5% x holding >= 4,380 h; no trailing 0.35. B runner 0.52-0.54. First result of the
  project above 0.5 on a plateau (MT5, tester swap basis; official estimate within 0.03).
- **A cap of 2 additions keeps D runner at 0.62 (uncapped 0.63)** and halves the capital needed to survive a joint
  40% fall of gold and the S&P 500 (28,000 instead of 61,000 USD at 0.03 lot).
- Version A (waiting): high single points (D 0.68) with neighbours at 0.11-0.34 and 3-4% a year: not robust.
  One leg instead of three (simulator, 10,000 / 0.01): worse (D at most 0.39).
- **Risk:** at the 2026-10-09 prices a fixed 0.03 lot is a basket worth 84% of 30,000 (26% at the 2013 start). A
  joint fall like 1980-82 (-37%) or 2008 (-30%) would stop out C and uncapped D; trailing does not change the loss
  phase. Three legs need >= 0.03 lot, so they cannot be run safely at 10,000.
- Same 13 years searched many times: the closed data remain the real test. Piotr: trailing is the last study of
  greenLabFx; a final project report follows.

### Conclusion of study #5 (7 December 2026)

ETF rules on S&P 500 alone and gold + S&P 500 (spec `docs/study5-spec.md`, numbers `results/study5/README.md`):
trend filter SMA, volatility targeting, drawdown floor, rebalancing and three pairs, 879 variants, tuned on
1929/1971-2011 and tested unchanged on 2013-2026. The success criterion is open (candidate criteria K1-K4).

- In the tuning segment the rules beat the benchmark by 2-7 points at a 20-34% bad-window drawdown and cut crash
  losses several-fold; in the 2013-2026 test most of them lose to plain leverage (fast V-shaped falls; a monthly SMA
  exits late and re-enters late). The tuning winner meets no criterion in the test.
- Holding in both segments, weaker in the test: SMA200 + volatility target 20% (cap 2×) on the S&P alone (test +2.4
  points, DD 22%) and on gold + S&P (+1.4, DD 21%); the defensive gold + S&P 1× with SMA200 + 20% floor (−2.9 points,
  DD 15%, K4 in 84% of test windows).
- The floor's "signal" resume can lock the portfolio in cash for years (2023-2026 in the test); "peak" resume does not.
- PIT 19% costs the rules 0.5-1.5 points; switching by deposits only loses almost all protection.
- Plain gold + S&P 2× yearly meets K2 in every test window but in 2% of 1971-2011 windows (DD up to 76%).

### Conclusion of study #7 (7 December 2026; the last study of the project)

Gold weight 0-70%, 1×/2×, rebalancing and taxes for the SMA200 + volatility-target rule (V) and the defensive floor
rule (D) from study #5 (spec `docs/study7-spec.md` + amendment 1, numbers `results/study7/README.md`), chosen on
1971-2011, tested unchanged on 2013-2026; plus a monthly decision tool (research-b `tools/scratch/etf_monthly.py`).

| Monthly purchases, no tax | 1971-2011 | 2013-2026 | 10-year windows A: median / 10th pct |
|---|---|---|---|
| Benchmark gold + S&P 50/50 1× yearly | 9.6%, DD 39% | 14.4%, DD 20% | 8.1 / 5.3% |
| V, 40% gold, leverage 0-2× | 16.0%, DD 34% | 16.4%, DD 23% | 14.1 / 9.1% |
| V, 50% gold, S&P 0-2×, gold ≤ 1× (UCITS only) | 13.4%, DD 33% | 14.1%, DD 16% | 12.1 / 8.7% |
| V, 20% gold, 0-1× | 11.5%, DD 27% | 11.2%, DD 12% | 10.8 / 8.8% |

- With rule V, 20-40% gold beats the S&P 500 alone on return and drawdown in 1971-2011; the chosen weight is 40%
  (gold 2×), 50-60% (gold ≤ 1×) or 20% (no leverage).
- 2× only inside the rule (leverage = 20% / volatility, cash below SMA200): +3.7 points over 0-1× in 98% of the
  1971-2011 windows at +10 points of drawdown. Plain 2× never qualifies.
- Yearly and band rebalancing are equal; IKE matters (PIT 19% costs 1.9-2.7 points); no-sale switching fails.
- K1 (+4 points, DD ≤ 30%) is not met in the test by any variant; the rules are insurance against long bear markets
  (1973-74, 2000-02, 2008) that costs return in calm regimes such as 2013-2026.

## Considered, low priority

- **Both-legs profit exit** (close when each leg is up at least Y%): a stricter form of the basket take profit. It
  gives up the offset between the two legs, keeps baskets open longer (more financing, more additions) and so works
  against "safety first". At most a cheap control variant.
- Splitting `InpDivergencePct` into a separate divergence cut and breakeven switch: discussed on 1 Dec 2026 and
  rejected; param1 stays as specified.

## Evidence so far

S1 map: the take profit barely changes the profit/drawdown ratio (medians 1.03-1.14 across its four values); the
multiplier and the addition trigger drive both the result and every stop-out. Exit tuning is therefore expected to
matter less than limiting the tail.
