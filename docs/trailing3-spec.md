# Study T3 spec: three-leg trailing exit and lot sizing by balance (families B, C, D)

Fixed on 6 December 2026, before any T3 number is computed. Piotr's request (6 Dec, about 00:20): after the
giveback test (results/giveback, PR #36) closed the single-trail line, test a trailing exit split into three
legs (fast, medium, slow trend-follower) with a maximum holding time for the slow leg, and add lot sizing as a
percentage of the balance. Method: an offline screen in the giveback simulator (validated for D), then the new EA
v1.05 in MT5 via Factory for the configurations the screen selects.

## 1. EA v1.05 rules (additions to spec.md; v1.04 behaviour is unchanged when the new inputs are off)

New inputs:

| Input | Meaning | Off |
|---|---|---|
| `InpTrailMode` | 0 = v1.04 exits; 1 = three legs, version A; 2 = three legs, version B (runner) | 0 |
| `InpTrailArmPct` | arming level, % of the basket's invested notional (basket P/L incl. swap and commission estimate) | - |
| `InpLeg1TrailPct`, `InpLeg2TrailPct`, `InpLeg3TrailPct` | trailing distance of each leg, % of invested notional | - |
| `InpLeg3MaxHours` | the remaining legs close this many hours after arming; 0 = no limit | 0 |
| `InpLotPctOfBalance` | base basket size as % of the balance at the basket's first fill; 0 = `InpBaseGoldLots` | 0 |

Trailing (modes 1 and 2):
- **Arming.** In place of the take-profit check, the basket arms when its P/L >= `InpTrailArmPct` % of its
  invested notional (it does not close at `InpBasketTPPct`). From arming on: no additions, the
  breakeven exit is off, the divergence cut still closes everything that is still part of the basket.
- **Legs.** At arming every open position is split into three legs in volume steps: with n = volume / step,
  leg 1 = n div 3, leg 2 = n div 3, leg 3 = the rest (so leg 3 is never smaller). A leg with zero volume counts as
  closed at arming. In MT5 the legs are partial closes of the same positions (hedging account; the EA refuses to
  start on a netting account in modes 1-2).
- **Stops.** r = P/L of the still-open part of the basket / its invested notional (the legs are proportional, so
  one ratio serves all three). The peak of r is tracked from arming. Leg k closes when r <= peak - X_k / 100,
  X_k = `InpLegkTrailPct` (inputs must satisfy X1 <= X2 <= X3).
- **Maximum time.** `InpLeg3MaxHours` after arming every remaining leg closes (reason `max_hold`).
- **Version A (mode 1).** No new basket while any leg is open (Piotr's rule). The cycle ends when the last leg
  closes; the restart delay counts from then.
- **Version B (mode 2).** When legs 1 and 2 are closed, leg 3 becomes a *runner*: it leaves the basket, so a new
  basket may start after the restart delay. A runner has no divergence cut. It closes when
  r_runner <= max(peak - X3 / 100, 0), so its stop never sits below break-even, or at `max_hold`. Several runners
  may be open at once. Runners count in equity, margin and the margin check of new entries.

Lot sizing: with `InpLotPctOfBalance` = p > 0, at each new basket the gold base volume =
round_to_step(balance x p / 100 x `InpGoldWeightPct` / 100 / (contract size x gold ask)), at least one step; the
index leg and the additions (base x multiplier^level) follow the v1.04 rules from that base, fixed for the cycle.
Balance = account balance (closed results only; open runners do not count).

## 2. Screen (offline simulator, research-b `tools/scratch/trail3_*.py`)

Simulator = `giveback_sim.py` (EA v1.04 mode 0 on 10-second bars; gate PASS for D, NOT VALIDATED for B and C)
extended with section 1. Period 2013-10-16..2026-10-09; deposit **30,000 USD**, 1:30, base gold **0.03 lot**
(proportions as study #2 at 10,000 / 0.01, and the smallest base that splits into three legs). Each family uses
its study #2 parameters and protection (B 1.75/0/2.5/0.75/6.0 cap 1; C 1.5/0/3.5/0.5/3.0 cap 2;
D 1.0/0/4.0/1.0/7.5 no cap). Financing and commission as in the giveback test.

Grid per family, lot sizing off: X1 {0.1, 0.25, 0.5} x X2 {0.5, 1, 1.5} x X3 {2, 3, 5} x `InpLeg3MaxHours`
{168, 720, 4380} x arming {0.5 x TP, 1 x TP} x version {A, B} = 324 configurations, plus the baseline (mode 0 at
30,000 / 0.03). Lot sizing check: for the 3 best configurations per family and version, p = {15, 25, 35}%
(25% is about base 0.03 at the start: 0.03 x 100 oz x ~1,280 USD x 2 / 30,000).

Regression checks (must hold before the grid runs): mode 0 reproduces `giveback_sim.simulate` deal for deal;
version A with X1 = X2 = X3 = X, arming = TP and no time limit reproduces the giveback variant
`trail_X_arm_1_keep` deal for deal (same exits, the three partial closes at the same bar).

## 3. Metrics and verdict (fixed now)

Per configuration: final balance, CAGR, max relative equity DD % (10-second equity, runners included), CAGR/DD,
trades, worst full year, stop-outs, longest holding of a leg; on two bases (tester swap rates; official =
historical financing). **The verdict number is CAGR/DD on the official basis; threshold 0.5**, as in the decision
after study #2 (PR #34). References: study #2 B 0.28, C 0.27, D 0.35; giveback best D 0.38.

Plateau rule: a configuration passes the screen if its CAGR/DD >= 0.5 and at least half of its one-step neighbours
(one of X1, X2, X3, maximum time, arming moved by one grid step; same version and family) are also >= 0.5. Only D
can pass (validated simulator); B and C rows are indicative.

## 4. MT5 confirmation (EA v1.05 via Factory, 30,000 USD, 1:30, real ticks, full-period swaps as in study #2)

- If any configuration passes the plateau rule, or the best D row reaches 0.45: the best passing (or best)
  configuration per family and version plus its two strongest neighbours, at most 18 runs.
- Otherwise: the best configuration per family and version only (at most 6 runs), so that the EA is seen working
  on real ticks; the line stays closed.
- MT5 results are final and override the screen. Reported next to them: simulator vs MT5 trades and net
  (agreement within 5% expected for D).
- Closed data stays closed: nothing before 2013-10-16 or after 2026-10-09.

## Amendment 1 (6 December 2026, 13:25; before any MT5 number of families B and C was seen)

Recorded after the screen and after the first three MT5 optimisations (family D). Piotr's decisions in brackets.

1. **MT5 grid** (Piotr: a narrowed MT5 optimisation of about 8 hours instead of the 6-18 single runs of §4):
   per family and version, `InpLeg3TrailPct` x `InpLeg3MaxHours` around the screen's best configuration, with the
   arming level fixed per run at two values; the grid goes past the screen's edges (X3 up to 10%, arming down to
   0.25 x TP, time limit up to 8,760 h); X1 and X2 fixed at the screen's best (they changed little). 12 runs of 6
   passes (RAM: at most about 7 agents). Orders: research-b `orders/glfx-t3opt.json`.
2. **Two answers, both reported** (Piotr: "i tak, i tak" - the best point and the family; he decides later which
   one is likelier to repeat):
   - *Best point*: the highest CAGR/DD.
   - *Trailing family*: the configuration with the highest **neighbourhood score** = the lowest CAGR/DD of the
     configuration and all its one-step neighbours (simulator: X1, X2, X3, time limit, arming; MT5: X3, time limit,
     arming), among configurations whose every full calendar year 2014-2025 has a non-negative official result.
     Ties: higher CAGR. The family's .set is that centre, not the best point.
3. **Official basis for MT5 passes**: optimisation reports carry no deal list, so the official number = MT5 tester
   basis + (simulator official - simulator tester) of the same configuration (nearest simulator configuration when
   the MT5 point lies outside the simulator grid; marked so). Single MT5 runs of the chosen .set files are left to
   Piotr (his request: he runs the best parameters himself).

## Amendment 2 (6 December 2026, 13:30; Piotr: replan runs at the edges so that the final report is solid)

Family D, before the last D run (version B, arming 0.5 x TP) and before any B or C number: the best points sit on
the MT5 grid edges, so four more optimisations go past them (research-b `orders/glfx-t3ext1.json`): version A at
arming 0.125 x TP (X3 5-10, 168-336 h) and at 0.25 x TP with X3 10-15 (168-336 h); version B at arming 0.125 and
0.25 x TP with X3 3-5 and 2,190-4,380 h. Points that repeat an earlier pass are a reproducibility check. The same
best-point / family rule (amendment 1) applies to the union of all passes of a family and version. Families B and C
get the same treatment after their runs if their best points sit on an edge (amendment 3, written before their
extension runs).

## Amendment 3 (6 December 2026, 19:15; before any number of family C version B)

Best points on MT5 grid edges: B version B (lowest X3 5, arming 1 x TP the lower of its two values) and C version A
(arming 0.5 x TP the higher of its two values, 168 h the longer time). Four more optimisations
(research-b `orders/glfx-t3ext2.json`): B version B at arming 0.5 and 1 x TP with X3 3-5 and 4,380-8,760 h; C version A
at arming 0.5 and 0.75 x TP with X3 5-10 and 168-336 h. C version B is judged when its runs end (amendment 4 only if
it also sits on an edge). B version A gets no extension (0.32-0.35 everywhere, no better than without trailing).

## Amendment 4 (6 December 2026, 20:08; Piotr's request)

Family D was tested without a cap on additions, which needs the most capital to survive a joint 40% fall of gold and
the S&P 500 (stress table in the report). Two more optimisations (research-b `orders/glfx-t3ext3.json`): family D with
its trailing family centres (runner: arming 0.25%, X1 0.5, X2 1, 4,380 h, X3 4-5; waiting: arming 0.25%, X1 0.5, X2
1.5, 168 h, X3 5-7.5) and `InpMaxLevels` 1-3. Reported next to the uncapped results with the capital each cap needs.
C version B (best 0.43, family floor 0.41, on the arming and X3 edges) gets no extension: it is below 0.5 and the
study ends with this report (Piotr: trailing is the last study).

## Amendment 5 (6 December 2026, 23:35)

After amendment 2 the family D runner reads 0.55-0.64 over arming 0.125-0.5% x X3 3-5% x 4,380-8,760 h, best at
X3 = 3, again the lowest value tested. One more optimisation (research-b `orders/glfx-t3ext4.json`): arming 0.25%,
X3 1.5-2.5, 4,380-8,760 h, queued after amendment 4.
