# Specification: EA and first experiment

Version 1.05 (implemented in `MQL5/Experts/GreenLabFx_GoldSpxBasketMartingale.mq5`). Written by Claude (Claude Code) from Piotr's design; Piotr approves every change.

## 1. Terms

| Term | Meaning |
|---|---|
| Leg | All EA positions on one symbol: gold (`InpGoldSymbol`) or the S&P 500 index (`InpIndexSymbol`) |
| Basket | Both legs together. The EA only ever holds buy positions |
| Cycle | From the first basket entry to the moment every EA position is confirmed closed |
| Level | 0 = the initial entry; each addition raises the level by 1 |
| B0 | `ACCOUNT_BALANCE` at the moment the cycle's first entry is sent (reported per cycle) |
| Invested notional | Notional of all open EA positions at their entry prices: what has been put into the basket so far (it grows with every addition) |
| Notional per lot | `price / SYMBOL_TRADE_TICK_SIZE * SYMBOL_TRADE_TICK_VALUE`, read from the symbol at run time (works for any contract size and account currency) |
| Basket P/L | Sum over EA positions of `POSITION_PROFIT + POSITION_SWAP` (swap optional, §4) minus the commission estimate: lots × `InpCommission*PerLotSide` (account currency, USD in this study) × 2 sides, for every open position. The configured rate is used in the tester and on a live account alike, so decisions are identical in both |
| Leg move % | `(Bid - volume-weighted average entry price) / average entry price × 100` |

## 2. Trading rules (mode 0, martingale)

All checks run on every tick of the chart symbol (gold, with far more than one tick per second in active hours), and only when both symbols have a quote no older than
`InpMaxQuoteAgeSec`. Exits are checked before additions.

**Entry (level 0).** When the EA holds no position, `InpRestartDelaySec` has passed since it confirmed the previous
cycle closed, trading is allowed on both symbols and the server time is outside the rollover window
(`InpRolloverBlockMin` minutes either side of 00:00), the EA buys:
- gold: the base volume (§3);
- index: the volume whose notional equals the gold leg's notional × (100 − `InpGoldWeightPct`) / `InpGoldWeightPct`
  (50/50 by value by default), rounded to the nearest volume step.

**Exits** (any of them closes the whole basket at market; the reason is logged):
1. **Take profit:** basket P/L ≥ `InpBasketTPPct` % of the invested notional ("the whole basket is up X%").
2. **Divergence cut** (only if `InpDivergencePct` > 0): one leg's move ≥ +`InpDivergencePct` % and the other leg's move
   ≤ −`InpDivergencePct` %, whatever the basket P/L.
3. **Basket cut** (`basket_cut`, only if `InpBasketCutPct` > 0). The EA closes both legs when basket P/L falls to
   or below −`InpBasketCutPct` % of account equity recorded just after both legs of the initial entry filled.
   The `InpCutPauseHours` pause starts when the EA confirms the basket is flat. A new basket can open once both
   the pause and `InpRestartDelaySec` have elapsed. See [study #2, section 2](study2-spec.md#2-protections-ea-v104).
4. **Breakeven exit** (only if `InpDivergencePct` > 0, level ≥ 1): basket P/L ≥ 0.

`InpDivergencePct` is Piotr's param1 switch and its threshold in one input: 0 turns both the divergence cut
and the breakeven exit off. The take profit, any enabled basket cut and the broker's stop-out still apply.

**Addition** (level n → n+1), when no exit fired:
- `InpAddTriggerMode = 0` (basket loss): basket P/L ≤ P/L at the last entry or addition − `InpAddTriggerPct` % of the
  invested notional;
- `InpAddTriggerMode = 1` (average price drop): the mean of the two legs' price moves since their last fills
  ≤ −`InpAddTriggerPct` %.

Addition volume: gold = base volume × `InpMultiplier`^(n+1), rounded to the nearest step. Index leg sized as at entry
(equal notional at current prices). Before sending, the EA checks the margin of both orders (`OrderCalcMargin` against
free margin). If the margin is not there, the addition is skipped, logged once per level and rechecked at most once a
minute (a wiped-out basket can sit for months at its last level; a check on every tick would slow the optimisation): this is the "nothing
left to double with" state. `InpMaxLevels = 0` means no limit (the base test); a positive value caps the level.

**No stop loss** in the base version. The broker's stop-out (the margin level set for the account; the tester applies it too) is the only forced end.
When even the base basket can no longer be opened, the EA logs it and stays idle. After a stop-out deal the EA closes
what is left of the basket and stops trading for the rest of the run (also when the stop-out happens while it is flat), so nothing after a
wipe-out is mistaken for a recovery.

**Incomplete basket.** Legs are sent gold first, then index (sized from the gold volume actually filled), each with at most `InpMaxRetries` attempts
`InpRetryDelayMs` apart (requote, price changed, off quotes; every attempt logged). If the second leg still fails, the
first leg of that entry or addition is closed at market, the level is not raised, and the EA waits
`InpRetryCooldownSec` before trying again. If that first leg cannot be closed either, the whole basket is liquidated
(exit reason `incomplete_basket`). After a reported failure the EA checks its positions, so an order that executed
anyway counts as filled.

## 3. Position size

Gold base volume = `InpBaseGoldLots` (0.01 lot in this study: the smallest tradable basket). The index leg is sized
to equal notional (§2).

Money management (position size scaled with the account balance) is **deliberately out of scope** in this study:
fixed volumes isolate the effect of the martingale itself. It will be added only if H1 and H2 hold, before any demo.

Volumes are rounded to `SYMBOL_VOLUME_STEP` and clamped to `SYMBOL_VOLUME_MIN` / `SYMBOL_VOLUME_MAX`. When rounding
up to the minimum volume makes the exposure larger than requested, the EA logs a warning with the actual exposure.

## 4. Benchmark (same EA, same costs)

`InpMode = 1` (buy and hold): the base basket bought once at the first possible moment, held to the end of the test.
A monthly-purchase variant was considered and dropped: the tester cannot add new cash, so monthly purchases from the
same deposit would only add leverage.

`InpIncludeSwap` (default `true`) keeps swap in the basket P/L, as on a real account. The cost variants of §6 remove
it afterwards from the deal list for the report.

## 5. Inputs

Enums are defined in the main `.mq5` file and always set **numerically** in test orders.

| Input | Type | Default | Meaning |
|---|---|---|---|
| `InpMode` | enum | 0 | 0 martingale, 1 buy and hold |
| `InpGoldSymbol` | string | `XAUUSD_2` | Gold symbol (`XAUUSD` on a broker account) |
| `InpIndexSymbol` | string | `USA_500_Index_2` | Index symbol (`US500` on a broker account) |
| `InpGoldWeightPct` | double | 50 | Gold share of the basket by value |
| `InpBaseGoldLots` | double | 0.01 | Gold base volume |
| `InpMultiplier` | double | 2.0 | Volume multiplier per addition (param2) |
| `InpAddTriggerMode` | enum | 0 | 0 basket loss % of the invested notional, 1 average price drop % (param4 mode) |
| `InpAddTriggerPct` | double | 5 | Addition trigger (param4) |
| `InpMaxLevels` | int | 0 | 0 = unlimited |
| `InpBasketCutPct` | double | 0.0 | Basket loss threshold as a percentage of first-fill equity, from 0 inclusive to 100 exclusive. Zero disables the cut. |
| `InpCutPauseHours` | int | 24 | Hours to wait after a confirmed basket cut. Zero allows entry after the usual restart delay. |
| `InpBasketTPPct` | double | 1.0 | Take profit, % of the invested notional (param3) |
| `InpDivergencePct` | double | 3 | Divergence threshold per leg; 0 = divergence cut and breakeven exit off (param1) |
| `InpRestartDelaySec` | int | 10 | Wait after a cycle is confirmed closed |
| `InpIncludeSwap` | bool | true | Swap counted in the basket P/L |
| `InpCommissionGoldPerLotSide` | double | 3.0 | Per lot per side, gold, account currency (USD in this study) |
| `InpCommissionIndexPerLotSide` | double | 0.0 | Per lot per side, index, account currency (USD in this study) |
| `InpMaxQuoteAgeSec` | int | 10 | Both quotes must be this fresh to act |
| `InpRolloverBlockMin` | int | 10 | No entries or additions this close to 00:00 server time |
| `InpMagic` | long | 260101 | Magic number; the EA only touches its own positions |
| `InpDeviationPoints` | int | 30 | Allowed slippage |
| `InpMaxRetries` | int | 3 | Attempts per order |
| `InpRetryDelayMs` | int | 500 | Pause between attempts |
| `InpRetryCooldownSec` | int | 60 | Wait after a failed basket entry or addition |
| `InpMaxLogLines` | int | 20000 | Hard cap on printed lines per run (§6) |
| `InpRunTag` | string | `""` | A non-empty tag enables the per-pass tester CSV in `Common\Files\glfx_s2\<tag>_<maxlevels>_<cut>.csv`. |

Take-profit and basket-loss addition thresholds are relative to the invested notional since EA v1.03 (1 Dec 2026). v1.02 measured them against the account
balance B0: with a 0.01-lot basket worth about a quarter of a 10,000 USD account, a 2% threshold meant an 8% basket
move, so the first S1 map showed almost no additions; it was stopped.

### EA v1.05

| Input | Default | Unit or meaning |
|---|---:|---|
| `InpTrailMode` | 0 | 0 uses v1.04 exits, 1 selects version A, 2 selects version B |
| `InpTrailArmPct` | 1.0 | Arming threshold as a percentage of invested entry notional |
| `InpLeg1TrailPct` | 0.1 | First leg's distance below peak, percentage points |
| `InpLeg2TrailPct` | 0.5 | Second leg's distance below peak, percentage points |
| `InpLeg3TrailPct` | 2.0 | Third leg's distance below peak, percentage points |
| `InpLeg3MaxHours` | 0 | Hours from arming to mandatory exit of all remaining legs, zero disables |
| `InpLotPctOfBalance` | 0 | Percentage of closed balance allocated to the basket, zero uses the fixed base |

In martingale mode, trailing replaces the take-profit exit. A basket arms when its P/L, including the configured swap and commission estimate, reaches the arming threshold. Arming freezes additions and disables the breakeven exit. Each ticket with *n* volume steps allocates *floor(n/3)* steps to each of the first two legs and the remainder to leg 3. Empty legs close at arming. From arming, track the peak ratio of remaining P/L to remaining invested notional. Each leg closes on a drawdown of its configured distance from that peak. Distances must be positive and ordered from smallest to largest. A divergence cut closes all legs still in the active basket. Timed exits use the first tradable fresh quote at or after the deadline.

Version A starts the restart delay when the basket is flat. Version B detaches the remaining third leg once legs 1 and 2 have closed and starts the delay at detachment. Each runner retains its peak and arming time. Its stop is the greater of break-even and its peak minus the third distance. Runners are exempt from the divergence cut and remain in account equity and margin. The EA tracks tickets separately across cycles and restores the original step counts and pending closes on restart. Partial closes require a hedging account.

For a positive sizing percentage (up to 100), the initial gold lots equal the balance times the allocation fraction times the gold weight fraction, divided by the gold contract size times the current ask. Round to the symbol's volume step and apply its volume limits. The cycle retains that base for additions. Index sizing follows ?2.

## 6. Engineering rules (demo- and live-ready)

- No tester-only lock; identical trading logic in the tester and on an account. `OnInit` checks that trading is
  allowed, both symbols exist and are selected, algorithmic trading is on, both symbols accept market buy orders, and the account is retail hedging without FIFO
  close; it fails with a clear message otherwise.
- Filling mode taken from `SYMBOL_FILLING_MODE`; prices normalised to `SYMBOL_DIGITS`; return codes handled with
  bounded retries.
- State after a terminal restart is rebuilt from open positions (magic + symbol): level and last fill prices from
  positions, B0, first-fill equity, the P/L at the last addition, any pending close reason and the cut pause deadline from terminal global variables.
- **Disk safety (a past EA filled 150 GB of tester folders with its own journal file):**
  - state lives in positions and terminal global variables. With a non-empty `InpRunTag`, `OnTester` overwrites one small CSV per tag, maximum level and integer cut percentage, with a header and one data row;
  - it prints only on events (entry, addition, exit, skipped addition, refused order attempt), never per tick;
    a refusal or "cannot add" condition is printed once per state, not on every retry or tick;
  - hard cap `InpMaxLogLines` (default 20,000 lines, about 2 MB): after it, one line "log limit reached" and silence
    until the `OnDeinit` summary;
  - in an optimisation pass (`MQL_OPTIMIZATION`) the EA prints nothing (MT5 suppresses it anyway);
  - the first diagnostic run reports the size of the tester log and agent folders, and the Codex review checks every
    `Print` and file call against these rules.
- `OnDeinit` prints a summary: cycles, exit reasons, maximum level, maximum exposure (notional / balance), lowest
  margin level, additions skipped for margin.
- MT5 prints nothing from optimisation passes, so in an optimisation the per-pass answer is the `OnTester` value.
- `OnTester` returns net profit / maximum equity drawdown, **−10 if no basket was ever opened**, and **−100 if any
  stop-out deal occurred** (the ratio itself is never
  below −1, because a final loss cannot exceed the maximum drawdown), so every row of
  the optimisation table says whether that parameter set wiped out the account.

### Known limitations (accepted)

Restart hardening for live trading is basic. These cases were reviewed (Codex rounds 1-2) and accepted for a research
EA run in the tester; they are revisited before any live account:
- a terminal restart in the middle of a two-leg opening, or right after an addition filled but before its state was
  saved, may restore the previous level's fill prices and P/L baseline; retry and cooldown deadlines are not restored;
- if positions of a higher level are closed by hand, the restored level is the higher of the saved level and the
  level in the remaining positions' comments;
- terminal global variables expire after four weeks without access, which can drop the buy-and-hold "done" flag of a
  very long benchmark on a live account;
- an order the server executes after reporting a failure is detected only before the next retry or rollback;
- retries do not re-check quote freshness or the rollover window between attempts; refusals of two different tickets
  with different persistent errors can each be printed again on every close pass (bounded by the close back-off and
  the line cap);
- a gold leg that is rolled back after a failed index order leaves no exposure sample.

## 7. Experiment design

Selection and checking use interleaved blocks, so every market regime is either in a block where parameters are
chosen or in a block where they are checked, and the checking years sit between the selection years. No year is
dropped after the fact: 2026 (a gold bubble and its burst) stays in, as a checking block.

| Step | Period | What | MT5 jobs |
|---|---|---|---|
| 0. Diagnostics | 2018-01-15..2018-03-31, 2018-10-01..2018-12-31, 2020-02-01..2020-04-30 | Mode 0 with a small trigger (`InpAddTriggerPct` = 1) so additions certainly fire; deal list checked by hand and by script; time per pass and log size measured | 3 backtests |
| 1. Selection maps | S1 2013-10-16..2014-12-31, S2 2016-01-01..2018-12-31, S3 2020-01-01..2022-12-31 | One native full-grid optimisation per block (grid below); the top row of each re-run as a backtest and matched to the cent; buy and hold per block | 3 optimisations (3 × 1,320 passes) + 6 backtests |
| 2. Families | - | Chosen by the rule below and committed to this repository **before** step 3 or step 4 is ordered | - |
| 3. Checking blocks (H2) | C1 2015, C2 2019, C3 2023-01-01..2025-12-31, C4 2026-01-01..2026-10-09 (end of the US500 data) | Each family and buy and hold, one backtest per block | about 16 backtests |
| 4. Full history (H1) | 2013-10-16..2026-10-09, one continuous run | The same 1,320-point map; each family and buy and hold re-run on the full period; each family at 1,000 USD as a control | 1 optimisation (1,320 passes) + about 8 backtests |

Grid (5 × 2 × 11 × 4 × 3 = 1,320 points), everything else at the defaults of §5. The native MT5 optimiser takes
only evenly spaced ranges (start, step, stop), so every axis has a constant step:

| Input | Values |
|---|---|
| `InpMultiplier` | 1.0 to 2.0, step 0.25 (5 values) |
| `InpAddTriggerMode` | 0 to 1 (2 values) |
| `InpAddTriggerPct` | 0.5 to 3.0, step 0.25 (11 values) |
| `InpBasketTPPct` | 0.25 to 1.0, step 0.25 (4 values) |
| `InpDivergencePct` | 0 to 3, step 1.5: off, 1.5%, 3% (3 values) |

The ranges come from a trade-frequency calibration (1 Dec 2026, EA v1.03, 2014 Q1, 128 passes; only trade counts
were read, not profits): a take profit of 0.25-0.5% of the invested notional and an addition trigger up to 2% give
hundreds of trades a year, as Piotr expects of this strategy; a 1-4% take profit gives only tens. Order:
`orders/glfx-calib1.json`.

Common settings: deposit 10,000 USD, leverage 1:30, real ticks, 0 ms delay, financing per [costs.md](costs.md)
(MT5 swap as annual interest on the current price, block rate = average federal funds rate + broker markup), M1 chart on `XAUUSD_2` with
`USA_500_Index_2` traded in the same run. Every block starts flat with a fresh deposit.

### Family rule (fixed now, before any map is seen)

1. A grid point **qualifies** if, in all three selection maps, it has no stop-out and traded (`OnTester` > −10), and in at least
   two of the three blocks its net profit / maximum equity drawdown is higher than that of buy and hold in the same
   block (the same ratio, computed by the EA in mode 1). A block's comparison counts only if its buy-and-hold run
   opened its basket and has a valid ratio (`OnTester` > −10); otherwise that block is a diagnostic failure and is
   re-run before families are chosen.
2. A qualifying point is a **plateau centre** if every direct neighbour in the grid (one step up or down in one input,
   within the grid; `InpAddTriggerMode` neighbours only within the same mode) also qualifies.
3. Piotr chooses **up to three families** among the plateau centres. If there is no plateau centre, step 3 is
   skipped and H2 is answered "no" for this grid.

### Amendment 1: grid extension (2 December 2026, after the three selection maps; Piotr's go-ahead)

The three maps (results/S1-S3) put the most robust plateau centres at edges of the grid: the divergence cut at its
upper value (3%: 327 of 586 centres), the addition trigger at its upper end (2.25-3%: 336 centres) and the take profit
at its upper value (1%). In S3 (2020-2022) the stop-out share falls from 86% at a 0.5% trigger to 3-4% at 2.25% and
3%, and from 53% without a divergence cut to 14% with one. The extension asks whether the robust region continues
beyond those edges, so that a family is not chosen at a border it may only seem to sit on.

Extension grid, run as one native full-grid map in each of S1, S2 and S3 with everything else as in §7
(5 × 1 × 9 × 5 × 3 = 675 points per block):

| Input | Values |
|---|---|
| `InpMultiplier` | 1.0 to 2.0, step 0.25 (5) |
| `InpAddTriggerMode` | 0 only (basket loss): the strongest centres are mode 0; mode 1 is not extended |
| `InpAddTriggerPct` | 2.0 to 4.0, step 0.25 (9) |
| `InpBasketTPPct` | 0.5 to 1.5, step 0.25 (5) |
| `InpDivergencePct` | 3.0 to 6.0, step 1.5 (3) |

- **Overlap as a check:** 75 points (mode 0, multiplier 1.0-2.0, trigger 2.0-3.0, TP 0.5-1.0, cut 3%) are in both grids (erratum: first written as 100). MT5 runs are
  deterministic, so each must match the original map exactly; any difference is reported and stops the selection.
- **Family rule on the union:** the rule above applies unchanged to the union of the two grids. A neighbour is one
  step in one input along the union's evenly spaced values (trigger step 0.25 up to 4.0, TP step 0.25 up to 1.5, cut
  0 / 1.5 / 3 / 4.5 / 6); a neighbour that was never computed (e.g. mode 1 above a 3% trigger, or any point outside
  both grids) counts as outside the grid, as at the original edges.
- **Not extended:** a multiplier above 2.0 (stop-outs rise with the multiplier in S3) or below 1.0 (shrinking
  additions are a different strategy), and triggers below 0.5%.
- **Limitation:** more points means more chances for a lucky plateau; the checking blocks C1-C4, which no map has
  seen, remain the test. The S2 and S3 maps ran all 1,320 sets, but Factory marked those jobs INTERRUPTED because MT5
  re-ran a few passes that had failed (no disk space, history processing error); the data are used on Piotr's
  decision and each map's top row was re-run and matched by hand (results/S2, results/S3).

Budget: 2,025 passes (about 1.5 h for S1, 7 h for S2 and 10 h for S3 on 21-22 agents).

### Answers

- **H1:** the share of the 1,320 parameter sets that end in a stop-out on the full continuous history (step 4), shown
  next to the same share in each selection block.
- **H2:** the families against buy and hold in the four checking blocks (step 3) and on the full history, in the
  three cost variants of the README.

## 8. Decisions and budget

Decided by Piotr: fixed 0.01 gold lot (money management only after an edge), no monthly-purchase benchmark, breakeven
exit tied to the param1 switch, the 1,320-point grid with even steps (1 Dec 2026; replaces an uneven 600-point grid the optimiser cannot run), interleaved selection and checking blocks with 2026 kept, a
full-history map for H1.

Budget: 5,280 optimisation passes (4 maps × 1,320) and about 33 single backtests. Measured in step 0: about 2-3
minutes per year of data per pass on one agent. With 22 local agents about 7-8 hours per 3-year selection map and
about 35 hours for the full-history map, **about 2.5 days of MT5 time** in total. The memory use of 22 agents (15 GB
RAM, each holding the ticks of two symbols) is checked on the first map and the plan revised if it limits the agents.
