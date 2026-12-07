# Study #7: S&P 500 alone or with gold, and how much; 1× or 2×; when to rebalance; a monthly decision tool

Version 1.0, 7 December 2026. Written by Claude from Piotr's request of 7 Dec 2026 (~18:00: "optimise investing and
get tools for ETF investing: S&P alone or S&P + gold, whether / when 2×, when 1×, when to rebalance, to come out best
in the long run"; "yes, after #5"). Pure Python on daily data, no MT5, no Factory. **Fixed before any number of this
study was computed.** Not investment or tax advice: a historical simulation with simplified rules; the tool of §9
shows what a researched rule says, the decision stays with the investor.

Phase 0 (this spec, the fund list of Appendix A, the tool design of §9) is written before study #5's results exist.
Phase 1 (all computation) starts only after the study #5 report and an amendment (§2.3) that fixes the rule families
taken from it.

## 1. Questions

Study #4 compared S&P 500 alone and gold + S&P 500 half/half; study #5 (`docs/study5-spec.md`) adds risk rules (#8
trend filter, #9 volatility targeting, #12 drawdown floor, #11 rebalancing) on the same two portfolios. Both fix the
gold share at 0% or 50%. This study asks:

1. **Gold share**: with gold weight w ∈ {0, 20, 30, 40, 50, 60, 70}% (w = 0 is the S&P 500 alone), which w gives the
   best return/risk trade-off, without rules and with the 1-3 best rule families of study #5? The report answers in
   one sentence: "S&P 500 alone, or with gold, and how much".
2. **1× or 2×, and when**: for each w and family, base leverage 1× against 2×; and whether a practical constraint
   changes it (the only 2× gold product found for a Polish account is a non-UCITS Jersey ETC, Appendix A, so every 2×
   variant is also run with the gold leg capped at 1×).
3. **When to rebalance**: at the chosen weights, none / yearly / band / deposits only, before and after Polish tax.
4. **Realism**: do the model's costs match real UCITS funds a Polish investor can buy (Appendix A)?
5. **A tool**: a deterministic monthly script that applies a chosen rule to the investor's current holdings (§9).

**The success criterion is not fixed** (as study #5): the report gives the frontier and, for every variant, the
candidate criteria K1-K4 it meets (§7); Piotr chooses after the report. All criteria are pre-tax.

**Benchmark** (as study #5): monthly purchases of gold + S&P 500 half/half in 1× funds, rebalanced yearly. Second
reference: S&P 500 1× monthly purchases (= w = 0, F0, B = 1).

## 2. Data, segments, families

### 2.1 Data and model
Exactly study #5's data, fund model, costs and plans (study #5 §2-3; study #4 §2-4): daily-reset funds 1×/2× per
asset, financing T-bill + 0.5 points, TER S&P 0.07 / 0.60%, gold 0.15 / 0.98% (1× / 2×), S&P dividends × 0.85, cash
fund at T-bill − 0.10%, fractional exposure from two adjacent funds, transaction cost 0.1% of traded value.
Plans: **uśrednianie** 2,000 USD on the first day then 400 USD a month (first trading day on or after the 15th);
**lump** 10,000 USD. Every window starts from zero.

### 2.2 Segments
**Closed data (binding): 2011-09-19 .. 2013-10-15 and everything after 2026-10-09.** No computation, statistic,
signal or chart touches them; the scripts assert it. No moving average or volatility window crosses the closed gap
(warm-up at the start of B exactly as study #5 §2).

| Segment | Dates | Use |
|---|---|---|
| **A** | 1971-08-23 .. 2011-09-16 (gold is pegged before 15 Aug 1971) | every choice of this study |
| **B** | 2013-10-16 .. 2026-10-09 | test only, nothing chosen or tuned |

Study #5's P1 segment A1 (S&P from 1929) is not used: a gold weight needs gold prices. S&P 500 signals still read
S&P history back to 1927 as in study #5.

### 2.3 Rule families from study #5 (amendment before phase 1)
Before any computation of this study, amendment 1 records the 1-3 families taken from the study #5 report and their
configurations, and nothing in it is changed afterwards. Default, if Piotr names none: for each criterion K2, K3, K4
(study #5 §7) the eligible P2 family centre with the highest segment-A score (study #5 tie rules); duplicates removed;
at most 3, in that order; a family with no choice ("none") is skipped. A family is used **at its study #5 family
centre** (the plateau configuration, never the best point), every rule parameter unchanged; only w, B and the gold cap
vary. Piotr may replace the default before phase 1; the amendment states who chose.

## 3. Weights and rules at weight w

- Two legs, gold and S&P 500, target weights w and 1 − w of the invested legs; w = 0 is a single-leg portfolio.
- **Base leverage** B ∈ {1, 2}; **gold cap** G ∈ {full, 1×} for B = 2 (G = 1× holds the gold leg at exposure
  min(e, 1) whatever the rule says; the S&P leg follows the rule).
- **#8 trend filter**: one signal per leg on its own price (study #5 §4.1, P2 form). Off actions as the family:
  1×, 0× or switch; when a switched leg turns on again both legs return to w / 1 − w. At w = 0 "switch" becomes 0×
  (there is no other leg) and the report says so.
- **#9 volatility targeting**: reference = a basket of the two 1× funds at weights w / 1 − w rebalanced daily (computed,
  not held); at w = 0 the S&P 1× fund, at w = 50 study #5's half/half basket.
- **#12 drawdown floor**: the portfolio's unit value as study #5 §4.3; the "peak" and "signal" resume use a 1× basket
  at w / 1 − w rebalanced yearly (computed, not held).
- **Rebalancing** (§4.4 of study #5 with target w): **none**; **yearly** (first trading day of each year back to
  w / 1 − w); **band** (any close where the gold leg's share of the invested legs leaves w ± 10 points; at w = 50 this
  is study #5's 40-60 band; at w = 20 the band is 10-30); **flow** (each deposit goes wholly to the leg below its
  target; no sales). Rebalancing keeps each leg's fund mix. In stage 1 every rule family uses yearly (as study #5).
- A family whose centre has B = 1 is also run at B = 2 and vice versa; an off or cut action "1×" at B = 1 becomes 0×
  (stated). Everything else follows the family centre.

## 4. Grid (stage 1)

| Group | Configurations | Count |
|---|---|---|
| F0 none, w = 0 | B {1, 2} | 2 |
| F0 none, w ∈ {20..70} | 6 w × [B 1 × reb {none, yearly, band, flow} + B 2 × G {full, 1×} × reb 4] | 72 |
| Family f (each of 1-3), w = 0 | B {1, 2} | 2 |
| Family f, w ∈ {20..70} | 6 w × [B 1, B 2 G full, B 2 G 1×], yearly | 18 |
| Neighbours of f | every one-step neighbour of the family centre (study #5 §7 definition), each w, centre's B, G full, yearly | ≤ 7 × n_f |

Total ≤ 74 + 3 × 20 + neighbours (about 300 configurations). Each runs on every rolling window of A (362) and B (37)
and every fixed window: D70, D80, D90, D00, L40, P13a, P10, P13 (study #4 §6). Stage 1: uśrednianie, no tax.

**Stage 2** (the configurations chosen in §7, F0 at w = 0 and w = 50, the benchmark): plan {uśrednianie, lump} × tax
{none (= IKE), PIT19, no-sale (uśrednianie only)} × rebalancing {none, yearly, band, flow}, every fixed window;
rolling windows for uśrednianie × the three tax modes at the configuration's own rebalancing and for every
rebalancing mode at tax none. Plus the crash table (§8).

## 5. Measures

Study #5 §8: IRR (money-weighted; = CAGR for lump), CAGR of the unit value, max drawdown of the unit value, longest
time under a previous high, worst calendar year, IRR / max DD, final value, below paid in, tax paid, rule switches per
year, share of days with exposure > 1, average exposure, transaction costs. Rolling windows: median, 10th percentile
and worst IRR; median, 90th percentile and worst DD; median time under water.

## 6. Comparisons the report must answer

1. **Gold share**: for every (family or F0, B, G) a table across w: median IRR, 10th percentile IRR, median and 90th
   percentile DD, worst DD, median time under water, K1-K4 shares; segment A then B. The sentence of §1 Q1 is written
   from the choice of §7 and the comparison with w = 0 (share of A windows where the chosen w beats w = 0 on IRR, and
   on DD).
2. **1× vs 2×**: for each w and family, the share of A windows where B = 2 beats B = 1 on IRR, the median IRR gain and
   the DD cost; by decade; and by the 3-month T-bill rate at the window start (A windows in rate terciles; exploratory,
   labelled so). Same with G = 1× to show what the gold cap costs.
3. **Rebalancing**: at the chosen configurations, none / yearly / band / flow, pre-tax and under PIT19 (realised gains
   from rebalancing pay tax) and no-sale.
4. **Crash table** (§8).

## 7. Criteria and choice (segment A only, stage 1, pre-tax)

K1-K4 exactly as study #5 §7 (benchmark computed in the same window, plan and costs). **Frontier**: eligible
configurations (B ≤ 2) not dominated in A on (higher median IRR excess over the benchmark, lower 90th percentile max
DD), listed with their B values.

**Weight choice per (family or F0, B, G, rebalancing for F0) and criterion K**: score(w) = share of A windows meeting
K. **Chosen w** = the highest score among weights whose neighbouring weights (the adjacent values in {0, 20, 30, 40, 50,
60, 70}; 0 and 70 have one neighbour) all score ≥ score(w) − 0.10. Ties: higher median IRR excess, then lower 90th
percentile DD, then the lower gold weight. No weight meeting K in any A window: "none". The **best point** (highest
score, no plateau condition) is reported next to it, never used. Segment B shows the chosen configurations unchanged.

**Plateau check of the families**: at the chosen w, the family centre should still sit on a plateau (at least half of
its one-step neighbours within 0.10 of its score); if not, the report flags that the study #5 choice does not carry to
that weight. Nothing is re-chosen.

## 8. Crash table

Stage 2 configurations, lump, no tax, the long window containing the episode (L40 or P13): 1973-01-11 .. 1974-10-03,
1980-01-21 .. 1982-08-12, 2000-03-24 .. 2002-10-09, 2007-10-09 .. 2009-03-09, 2020-02-19 .. 2020-03-23, 2022-01-03 ..
2022-10-12. Per episode: unit-value change, max drawdown inside, first day the exposure was cut (or none), exposure at
the end, against w = 0 and w = 50 without rules.

## 9. The monthly tool (`tools/scratch/etf_monthly.py` in research-b; design, written in phase 1)

Stdlib-only, deterministic, no network access in version 1. It applies one researched configuration (a family centre
or F0, with w, B, G and the rebalancing mode) to the investor's own holdings and prints what the rule says to do now.
It computes no statistics and runs no backtest on prices after 2026-10-09: it only evaluates the rule on the latest
prices the investor supplies.

**Inputs** (a folder given by `--dir`):
- `config.json` (set once): configuration id from the study 7 results, w, B, G, rebalancing mode, tax mode (IKE /
  PIT19), band width, and the fund map: for each holding its ticker, asset (sp500 / gold / cash), leverage (1 / 2) and
  quote currency.
- `prices.csv` (appended once a month by Piotr or Claude): one row per trading day, columns `date, sp500, gold,
  <ticker>...`: S&P 500 price index close, gold price in USD, and each fund's close. The longest signal needs N + 1
  daily closes (up to 251; vol targeting 61), so the file keeps at least the last 300 trading days.
- `holdings.csv`: one row per purchase lot: `ticker, date, units, price` (lots are needed for the PIT19 estimate,
  FIFO), plus a `CASH` row.
- `journal.csv` (written by the tool with `--commit`): date, portfolio value, deposit, target exposures; the drawdown
  floor needs the portfolio's unit value history and the trend filter's hysteresis state is replayed from prices.
- Command line: `--deposit 400` (this month's money), `--date YYYY-MM-DD` (default: last row of prices.csv),
  `--commit` (append the journal after the investor has traded).

**Output** (Polish, about 15 lines):
1. Data date and whether today is a check day for the rule (monthly / weekly; a weekly family tells the user to run it
   every week).
2. Signal state: S&P 500 vs SMA N (value, distance %, state with the hysteresis band), the same for gold; 20/60-day
   volatility and the vol-target exposure; portfolio drawdown from its high and whether the floor is active.
3. Target exposure per leg (e.g. S&P 2.0×, gold 1.0×), target weights and the fund mix (e.g. "S&P: 100% fund 2×";
   "exposure 1.6× = 40% fund 1× + 60% fund 2×"), against the current holdings.
4. What to buy with the deposit (units, rounded down to whole units when the fund has no fractional trading, the
   remainder as cash).
5. Whether to rebalance: by the configured mode (yearly in the first session of January; band when outside; flow:
   the deposit only); if a sale is needed: which lots (FIFO), estimated PIT19 tax (19% of the gain, in the fund's
   currency, no PLN conversion in version 1) or 0 in IKE; estimated transaction cost 0.1%.
6. One line: "Wynik reguły z badania #7, nie porada inwestycyjna; decyzja należy do Ciebie."

Example (illustrative layout, not a result):
```
Dane: 2027-01-15 (dzień sprawdzenia: TAK, miesięczny)
S&P 500: 5 900 vs SMA200 5 600 (+5,4%) -> sygnał WŁ.
Złoto:   4 150 vs SMA200 4 300 (-3,5%) -> sygnał WYŁ. (próg 2%)
Obsunięcie portfela od szczytu: 6,1% (podłoga 20%: nieaktywna)
Cel: S&P 2,0x (fundusz 2x), złoto 0x (gotówka); wagi 70/30
Wpłata 400 USD: kup 3 j. funduszu S&P 2x (≈ 396 USD), reszta 4 USD gotówki
Rebalans: nie (styczeń - roczny wykonany 2027-01-04)
Sprzedaż: brak -> podatek 0
Wynik reguły z badania #7, nie porada inwestycyjna; decyzja należy do Ciebie.
```

**Tests** (`tests/test_etf_monthly.py`): (1) for at least six historical check days in A and B (including a trend
switch, a vol-target change, a floor trigger and a floor resume, a January rebalance and a band rebalance), feeding the
tool the prices up to that day and the backtest's own holdings must give exactly the backtest's target exposures and
trades (units within 1e-9); (2) FIFO tax on a hand-made lot set; (3) the closed-data guard: a prices file with rows in
2011-09-19 .. 2013-10-15 is accepted only as input for a live decision, never fed to the study scripts.

## 10. Validation gate (before any result is used)

1. **Study #5 reproduced**: w = 50 with each family centre (yearly) and F0 must reproduce research-b
   `out/study5` stage 1 rows of the same configurations: IRR and max DD within 0.1 point. w = 0 F0 must reproduce
   study #5 P1 F0 in the same windows (S&P alone, studies #4/#5).
2. **Weight consistency**: w = 0 and w = 100 (computed only for this check) equal the single-asset S&P and gold runs.
3. Hand checks in the review: one band rebalance at w = 20, one switch at w = 70, one gold-capped month.

## 11. Implementation and outputs

Deterministic stdlib-only Python in research-b `tools/scratch/study7_*.py` extending `study5_*.py` /
`study4_*.py` (weights as a parameter, no copies), tests `tests/test_study7.py` and `tests/test_etf_monthly.py`;
implemented by one Codex gpt-6.2-astra run (high effort), reviewed by Claude. Heavy stage-1 computation runs only on
Piotr's signal and when neither his MT5 nor studies #5/#6 are computing. Outputs: research-b `out/study7/`; this
repository `results/study7/` (README + CSV), the conclusion in `docs/backlog.md`; Piotr's report in Polish.

## 12. Final deliverable: a self-contained mechanism (Piotr, 7 Dec 2026 ~19:07)

Study #7 is the last study of the project: Piotr wants a mechanism he can use for years without further research.
Phase 1 therefore ends in three parts, all in plain Polish, presented as research results, not personal advice:

1. **One-page recipe** (`Desktop\forex\glfx-etf-narzedzie\PRZEPIS.txt`, also in RAPORT-7): which funds (ticker /
   ISIN from Appendix A, rechecked at writing time), what weights, 1× or 2× and the switching rule in one or two
   sentences, when to rebalance, taxes (IKE / PIT19 / no-sale variant and what each costs in the study), and the
   monthly checklist (5-6 points). When the study gives no clear winner, the recipe shows the 2-3 configurations Piotr
   chooses between, with one line each on what he gains and gives up.
2. **The tool** of §9 with `JAK-UZYWAC.txt` (installation-free: one Python command, the CSV formats, how to add a
   month of prices, one worked example with input files and output).
3. **"Kiedy przestać ufać regule"**: triggers fixed in the report from the study's own numbers before any live use,
   checked by the tool from `journal.csv` (thresholds only, no statistics on live data): (a) the live drawdown of the
   portfolio's unit value exceeds the configuration's worst drawdown in A and B by more than 10 points; (b) the
   portfolio stays under a previous high longer than the configuration's longest time under water in A and B;
   (c) over a completed 10-year live window, the IRR is below the configuration's worst 10-year window in A and B;
   (d) structural changes that break the model: a fund closes or changes index or leverage, TER or swap cost rises by
   more than 0.5 point, the 2× product becomes unavailable, financing (overnight rate + spread) exceeds T-bill + 1.5,
   or Polish tax rules for IKE / PIT change. Each trigger states what to do: (a)-(c) re-examine the rule, not trade on
   it blindly; (d) re-map the fund or fall back to the 1× version of the same configuration.

The scope stays S&P 500 + gold + cash unless Piotr extends it (bonds or world equities would need an amendment
before computing).

Simplifications (as study #5 plus): gold funds before 2004 and daily-reset funds before 2006 are hypothetical; the 2×
gold product is futures-based (Appendix A) while the model uses spot gold minus T-bill + 0.5 financing; no PLN
currency effect, broker commissions or FX conversion fees (0.1-0.5% per conversion at typical Polish brokers would
add to the 0.1% transaction cost); IKE yearly limit ignored.

## Amendment 1 (7 December 2026, ~19:20, after the study #5 report, before any computation of this study)

Piotr's GO for phase 1: 7 Dec 2026 ~19:13 ("Tak, start #7"), scope S&P 500 + gold + cash, with the families named
from the study #5 report (`results/study5`, research-b `out/study5/choice.csv`). They replace the default of §2.3.

| Family | Study #5 configuration (family centre) | Study #5 label |
|---|---|---|
| **V = F8+9** | N 200, b 2%, check M, off 0×, W 20, target 20%, cap 2, yearly | (c) at w = 0 (P1 centre, A1) and (b) at w = 50 (P2 centre, A) |
| **D = F8+12** | N 200, b 2%, check M, off 0×, X 20%, cut 0×, resume peak, B 1, yearly | (a) defensive, w = 50 |

(b) and (c) are one configuration at two gold weights, so this study has two families. Consequences, fixed now:

- **Leverage dimension of V**: F8+9 has no base leverage B (exposure = target / σ up to the cap), so for V the
  leverage parameter is the **cap {1, 2}** instead of B {1, 2}; G {full, 1×} applies to cap 2. The §4 counts per
  family are unchanged (w = 0: cap 1, 2; w > 0: cap 1, cap 2 G full, cap 2 G 1×).
- **D**: B {1, 2} as §3 (cut 0× and off 0× are defined at both); at B = 2 it is study #5's (f') with resume peak
  instead of signal (the study #5 report shows the signal resume can stay in cash for years; peak has no such trap).
- **Neighbours** (study #5 §5 grid, one step, eligible only): V: N 150, N 250, b 0, off switch (w > 0), target 15%,
  W 60 (6); D: b 0, check W, off switch (w > 0), X 15%, X 25%, resume signal, B 2 (7).
- **Gold 2× cost sensitivity** (stage 2, chosen configurations with a gold leg above 1×): gold 2× TER 2.33% (the
  WisdomTree Gold 2x PRIIPs KID total cost noted in the study #5 report) instead of 0.98%.
- Validation §10.1 uses study #5 rows: V at w = 0 = (c) on the A windows starting 1971-09 or later and on B; V at
  w = 50 = (b); D at w = 50 = (a); F0 w = 50 B 1 yearly = the benchmark; within 0.1 point (IRR and max DD).

## Appendix A. Funds available to a Polish investor (searched 7 Dec 2026; not a recommendation)

Sources: issuer pages and justETF / extraETF / analizy.pl profiles, accessed 7 Dec 2026; fund sizes are approximate
and change daily; tickers and availability must be checked at the broker.

| Role | Fund | ISIN | Listings (currency) | TER | Replication / form | Size |
|---|---|---|---|---|---|---|
| S&P 500 1× | iShares Core S&P 500 UCITS ETF (Acc) | IE00B5BMR087 | LSE CSPX (USD), Xetra SXR8 (EUR) | 0.07% | physical, Irish UCITS | ~USD 155bn |
| S&P 500 1× | Vanguard S&P 500 UCITS ETF (Acc) | IE00BFMXXD54 | LSE VUAA (USD), Xetra VUAA (EUR) | 0.07% | physical, Irish UCITS | ~EUR 33bn |
| S&P 500 1× | Invesco S&P 500 UCITS ETF (Acc) | IE00B3YCGJ38 | LSE SPXS (USD), Xetra SC0J (EUR) | 0.05% (+ swap fee reported separately) | swap, Irish UCITS | ~EUR 35bn |
| S&P 500 1×, PLN | Beta ETF S&P 500 PLN-Hedged FIZ | PLBETFS00017 | GPW ETFBSPXPL (PLN) | total costs ~0.8-0.9% | Polish closed-end fund, PLN-hedged | small |
| S&P 500 2× | Xtrackers S&P 500 2x Leveraged Daily Swap UCITS ETF 1C | LU0411078552 | Xetra DBPG (EUR), LSE XS2D, Borsa Italiana XS2L | 0.60% | swap, Luxembourg UCITS, accumulating | ~EUR 500m |
| US 2× (not S&P) | Amundi MSCI USA Daily (2x) Leveraged UCITS ETF Acc | FR0010755611 | Xetra 18MF (EUR) | 0.50% | swap, French UCITS | ~EUR 1.1bn |
| Gold 1× | iShares Physical Gold ETC | IE00B4ND3602 | LSE IGLN (USD), Xetra PPFB (EUR) | 0.12% | physical, ETC (debt security) | ~EUR 34bn |
| Gold 1× | Invesco Physical Gold ETC | IE00B579F325 | LSE SGLD (USD), Xetra 8PSG (EUR) | 0.12% | physical, ETC | ~EUR 26bn |
| Gold 1× | Xetra-Gold | DE000A0S9GB0 | Xetra 4GLD (EUR) | 0.00% (broker custody fee may apply) | physical, German bond, delivery right | large |
| Gold 2× | WisdomTree Gold 2x Daily Leveraged | JE00B2NFTL95 | LSE LBUL (USD), Xetra 4RT8 (EUR), Borsa Italiana | 0.98% | swap on gold futures (Bloomberg Gold Subindex ER), Jersey ETC, **not UCITS**, no KNF notification per analizy.pl | ~USD 80-160m |

Findings:
- **S&P 500 1× and 2× and gold 1× exist in liquid, cheap UCITS / ETC form**; the model's TERs match (S&P 0.07%
  = 0.07%; S&P 2× 0.60% = 0.60%; gold 1× model 0.15% vs real 0.12%, slightly conservative).
- **Gold 2×** exists only as a non-UCITS Jersey ETC with issuer risk, backed by collateral, on futures, TER 0.98%
  (= the model). Analizy.pl lists it as available at Polish brokers in USD; a leveraged ETP is a complex product
  (appropriateness test, PRIIPs KID required; WisdomTree publishes Polish-language KIDs for several of its ETCs, the
  2× one was not checked). Hence the gold cap G = 1× in §3.
- **No single UCITS fund holds S&P 500 + gold** (with or without leverage) in the searched sources; a mix is built from
  two funds.
- **Financing**: the swap-based 2× funds embed an overnight rate plus a swap spread in the index; the model's
  T-bill + 0.5 points is in the same range; for gold futures the roll cost replaces the financing (close to T-bill
  minus the gold lease rate), so the model is not optimistic for gold 2×.
- **Dividends**: physical Irish S&P funds lose 15% US withholding (the model's × 0.85); swap funds can receive the
  index's net or better return; the model's × 0.85 is the conservative case.
- **Not in the model**: broker commission and PLN → USD/EUR conversion (both depend on the broker), and the PLN
  currency effect; IKE/IKZE: foreign ETFs and ETCs can be held where the broker offers foreign markets in its IKE/IKZE
  account; leveraged products depend on the broker. No tax advice.
