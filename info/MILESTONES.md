# MILESTONES — the critical-findings ledger

Every load-bearing claim this project makes, with its receipts. One entry per finding: what we
claim, the measured numbers, **where to see it**, **what code produces it**, **from what data**,
and its **validation status**. The point is trackable veracity: any entry can be re-derived by
running the named module — if a regeneration ever contradicts an entry, the entry (not the
memory of it) gets corrected. Keep this file current per the standing workflow (root CLAUDE.md):
when a finding is measured, it lands here in the same turn.

**Validation-status vocabulary** (weakest → strongest):
`in-sample` (fitted and judged on the same window) → `OOS modern` (walk-forward, 2009–2026,
net of 10 bps costs) → `OOS windows` (holds across shifted-start window variants, A2) →
`century-scale` (holds on the 1926+/1962+ proxy universe including the real 1970s).

---

## M1 — No optimizer beats 1/N on the modern MSCI menu; min-variance is the OOS winner
**Claim:** on 21 equity sleeves × 330 months, no construction rule reliably beats equal weight;
min-variance takes the best OOS Sharpe (1.06 vs 1/N 0.84); the balanced slider blend (0.70) and
the rule strategies (momentum 0.77, vol-target overlays) do not clear 1/N net of costs.
**See:** `outputs/analytics/optimizer/REPORT_optimizer.md` (walk-forward table) · viz chart 02.
**Code:** `portfolio/validation.py::walk_forward` (+ `portfolio/rules.py` for
momentum/vol-target). **Data:** `data/processed/levels_wide.csv` (MSCI, 1999–2026).
**Status:** OOS modern. Consistent with DeMiguel 2009 (break-even ≈ 3,000 months).

## M2 — Min-variance's win is era-specific; HRP/ERC are the rules that generalize
**Claim:** over ~90 years (OOS 1936–2026) min-variance drops to LAST among the structural rules
(0.71) while HRP (0.76) and ERC (0.75) match/edge 1/N (0.74); across shifted-window variants
**HRP and ERC beat 1/N in 100% of windows** (HRP top rule in 75%), min-variance in only 25%.
**See:** `outputs/analytics/proxy_backtest/REPORT_proxy_backtest.md` and
`REPORT_window_robustness.md` · viz "Evidence · the 90-year race / window robustness".
**Code:** `portfolio/proxy_backtest.py` (`run`, `run_dispersion`). **Data:**
`ff_portfolios_monthly.csv` (6 FF size×value long-only portfolios, Ken French, 1926+).
**Status:** century-scale + OOS windows. Explains M1's winner: the low-volatility/Quality
decade (see `literature/classics/low-volatility-anomaly.md`).

## M3 — Constraints are implicit shrinkage: capping IMPROVED out-of-sample results
**Claim:** the geo-capped maximin beat the unconstrained maximin OOS (Sharpe 0.84 vs 0.73);
the fully diversified preset (sleeve ≤25% / geo ≤40% / factor ≤40%) holds that edge (0.84,
maxDD −28%); in the 54-year multi-asset proxy race the capped maximin (0.59) again beats the
unconstrained (0.56). Unconstrained maximin is structurally a corner solution (LP vertices on
noisy per-quadrant means).
**See:** `REPORT_optimizer.md` walk-forward table · `REPORT_proxy_backtest.md` ·
`REPORT_window_robustness.md`. **Code:** `portfolio/optimizer.py` (`geo_cap`, `factor_cap`,
diversified preset), `portfolio/validation.py`, `portfolio/proxy_backtest.py`.
**Data:** MSCI levels + factsheet country weights; FF portfolios + asset proxies.
**Status:** OOS modern + century-scale. Matches Jagannathan-Ma 2003.

## M4 — Our per-quadrant regime patterns are structural, not a 28-year artifact
**Claim:** 15/16 factor×quadrant sign cells agree between the modern window and 1960–2026
(789 classified months): Value-in-Stagflation (+6.6%/yr over 66y) and Momentum's quadrant
pattern are real. The one flip: the MARKET factor in Stagflation (+0.5%/yr long vs −5.4%
modern) — "equities always crash in stagflation" is a 2021-22 artifact.
**See:** `outputs/analytics/long_history/REPORT_long_history.md` · viz appendix "the 66-year
reality check". **Code:** `analytics/long_history.py` (+ `classify_states(start=)`).
**Data:** `ff_factors_monthly.csv` (Ken French 1926+) × FRED macro (`macro_monthly.csv`).
**Status:** century-scale (sign agreement across eras).

## M5 — The BL regime views are now anchored on 66 years where the eras agree
**Claim:** blending each quadrant's modern excess toward β·f_long (β: Mom 0.28, HML 0.19)
tempered the Enhanced-Value view from +0.44% to +0.15%/month — the modern value-premium read
was window-inflated. Blend OOS Sharpe unchanged (0.70): the gain is input robustness, not
headline performance.
**See:** `REPORT_optimizer.md` "Active regime views" (per-view anchoring note) · viz chart 05.
**Code:** `analytics/long_history.py::msci_factor_prior` + `portfolio/views.py::regime_views`.
**Data:** FF factors × macro states × MSCI excess returns. **Status:** mechanism unit-tested;
effect measured in-sample; OOS-neutral by design (tilts are confidence-bounded).

## M6 — The all-weather menu transforms the maximin floor; equity-only cannot have both
**Claim:** adding bond/gold/cash proxies more than doubles the worst-quadrant floor
(+0.31→+0.73%/mo unconstrained; +0.59 diversified) at half the volatility (23.9→13.5%,
maxDD −61→−34%/−28%), for −1.5/−2.0pt CAGR. On equities alone, forcing full diversification
ERASES the stagflation floor (+0.31→+0.015%/mo) — it WAS the concentrated Value bet.
Century-scale support for the SHAPE: static all-weather archetype through OPEC stagflation
1973-74 = **+9.8% vs 60/40 −28.5% vs pure equity −44.6%**; 2022 replay: −16.9% vs −25/−27%.
**See:** `REPORT_optimizer.md` flagships · `REPORT_stress.md` · viz roster + "a century of
storms". **Code:** `ingest/asset_classes.py`, `portfolio/optimizer.py`
(`include_asset_classes`), `portfolio/stress.py`. **Data:** `asset_class_monthly.csv`
(bond TR constructed from FRED `ust_10y` per Swinkels 2019 — sanity: 2008 +21%, 2022 −16%;
gold LBMA mirror; FF rf).
**Status:** floor/vol numbers **in-sample**; shape century-scale (stress + proxy race).
~~The specific flagship weights lack an OOS verdict~~ → see M7.
**Reinforced by M32 (2026-07-21):** the placebo shows the labels are NOT what produces this —
which makes M6 the surviving explanation rather than a companion to it. The floor transformation
is a property of the MENU (holding assets that behave differently), not of knowing the regime.
Read together with M27's menu-level measurement (adding the proxies takes minimum pairwise
correlation 0.53 → −0.14), M6 is now the load-bearing claim it was always closest to being.

## M7 — The all-weather flagship SURVIVES out of sample
**Claim:** as a walk-forward contestant on its own extended universe (choosing
equities/bonds/gold/cash each year from TRAINING data only, diversified caps, net of 10 bps):
**OOS Sharpe 0.94, 2009–2026** — above every equity construction (HRP 0.88, ERC 0.86,
equity-diversified maximin 0.84, 1/N 0.84) — with the LOWEST volatility in the table (10.6%)
and maxDD −22.5%. Only min-variance (1.06 — era-flagged by M2) and its vol-target overlay rank
higher. M6's in-sample promise holds out of sample on the modern window.
**See:** `REPORT_optimizer.md` walk-forward table (row "Maximin (all-weather div)") · viz
charts 01–02 (new line/bar) · its `current_conditions` scenario cone now in chart 07.
**Code:** `portfolio/validation.py::walk_forward` (all-weather contestant on `rets_aw`),
`analytics/scenario.py::build_universe(include_asset_classes=True)` + `portfolio_cone`.
**Data:** `levels_wide.csv` + `asset_class_monthly.csv`. **Status:** OOS modern; the SHAPE is
additionally century-scale via M6's stress/proxy evidence. Caveat: 2009–2026 contains no
prolonged bear market; the proxy race (M2/M3) is the longer-track complement.
**Update (M10):** with the long-anchored objective the flagship improves further — OOS Sharpe
0.954, vol 8.7%, maxDD −16.7%.
**Attribution corrected by M32 (2026-07-21):** every number above stands — it was measured and
re-measured. What does NOT stand is the implied explanation. Under 40 scrambled-label replicates
the flagship's Sharpe null mean is **1.006** (real 0.933, p 0.659) and its realized worst-real-
quadrant floor null mean is **+0.005%/mo** (real −0.090%, p 0.756). The flagship survives out of
sample because of WHAT IT HOLDS (M6/M27), not because of what the classifier knew. Everywhere
this entry is cited, the sentence must be "a capped worst-case objective over a regime-diverse
MENU", never "a regime-aware portfolio".

## M10 — Anchoring the maximin OBJECTIVE on long history improves every variant OOS
**Claim:** blending the maximin's per-quadrant means toward long-history values (proxy sleeves:
their own 1962+ quadrant means, sign-agree rule, month-weighted; factor sleeves: β-scaled FF
excess as in the views; **cash excluded on principle** — its quadrant "mean" is the era's
policy-rate level, not transferable behavior) improved the OOS Sharpe of every maximin variant:
all-weather 0.942→**0.954** with vol 10.6→**8.7%** and maxDD −22.5→**−16.7%**; unconstrained
0.729→0.754. Concrete corrections that drove it: gold-in-bust tempered +1.20→+0.71%/mo (the
modern number was the 2008-11 artifact), Treasuries-in-bust raised +0.43→+0.66%/mo (six decades
of flight-to-quality).
**See:** `REPORT_optimizer.md` walk-forward table · MILESTONES M7 superseded numbers.
**Code:** `analytics/long_history.py::asset_class_prior` +
`portfolio/optimizer.py::_anchor_mu_q`/`_objective_mu_q` (objectives consume `mu_q_obj`;
reporting keeps the empirical `mu_q`). **Data:** `asset_class_monthly.csv` (1962+),
`ff_factors_monthly.csv`, macro states. **Status:** OOS modern (walk-forward, net of costs);
prior clipped to each training window (no look-ahead).
**SUPERSEDED BY M35 (2026-07-22): the A/B improvement is NOT resolvable at this sample size.**
Paired placebo test: every real-arm Δ is under half a null standard deviation, and the estimator
"helps" in 45-60% of replicates. The +0.012 claimed below was always smaller than this entry's
own acknowledged ±0.01-0.02 menu-shift band — read that caveat as the warning it was. Do not cite
this entry's deltas as evidence of anything without M35 next to them. The paragraph below is kept
verbatim as the record of what was claimed and when.
**Interpretation once revised by M32 (2026-07-21), now moot:** the A/B improvement is untouched — the estimator
still helps every variant on three universes including the pre-registered one. But since the
labels themselves are placebo-equivalent (M32), the mechanism cannot be "better regime
information": it is **shrinkage of noisy conditional means toward a long sample**, which reduces
estimation error regardless of whether the conditioning variable informs. The decisive
disambiguation — re-run this A/B under scrambled labels — is recorded in TODO. Note the concrete
corrections quoted above (gold-in-bust +1.20→+0.71) are exactly what a shrinkage reading
predicts: the modern cell was an artifact and the long sample tempered it.
**Re-measured 2026-07 after the B2 menu expansion (+USA Enhanced Value, Japan Momentum, EM
Quality via `msci_api`):** flagship OOS Sharpe 0.93 on the 24-sleeve menu — numbers shift by
~0.01-0.02 with the menu, every ranking and conclusion unchanged.
**SIGN CORRECTION 2026-07-21 (found while setting up the M35 estimator A/B): the claim
"improves EVERY maximin variant" no longer holds on the shipped 28-sleeve menu.** Re-measured
Δ (anchor ON − OFF) in net OOS Sharpe: worst-quadrant **+0.0050**, diversified **+0.0014**,
**all-weather −0.0036** (0.9362 → 0.9326). The magnitude sits inside the ±0.01–0.02 menu-shift
band this entry already acknowledged, but "improves every variant" is a claim about SIGNS, and
on the flagship the sign flipped. 1/N's Δ is exactly 0.0000 (invariance control). The honest
restatement pending M35: *the estimator's effect on the current menu is within noise of zero on
the flagship and mildly positive on the equity variants* — which, note, is itself more
consistent with a shrinkage reading (a variance-reduction device has no reason to help a
portfolio whose cells are already dominated by the proxy sleeves' long records) than with a
regime-information one. Do NOT quote M10's "+0.012 on the flagship" in the paper without this
correction.

## M8 — The price of preferences is measurable (profiles)
**Claim:** preference bundles cost measurable CAGR vs their unrestricted twins: the owner's
"Pure equity — diversified growth" −0.8pt for 7-sleeve factor/geo spread; "All-weather —
defensive" −2.0pt CAGR for −2.4pt vol. Preferences stay personal; their cost is a number.
**See:** `REPORT_optimizer.md` "price of preferences" · viz "Evidence · the price of
preferences". **Code:** `portfolio/optimizer.py::run_profiles` (+ `config.OPTIMIZER_PROFILES`).
**Data:** MSCI levels (+ proxies for the defensive profile). **Status:** in-sample by
construction (it prices constraint sets); the caps themselves are OOS-supported (M3).

## M9 — Recency is a trap, measured
**Claim:** EM Enhanced Value's trailing 3y return was −4.4%/yr seen from 2020-06, +39.7%/yr
seen from 2026-06 — ranking assets by recent returns points backwards at multi-year horizons
(momentum horizon is 3-12 months; 3-5y shows reversal). This motivates judging RULES
walk-forward, never assets by their current trailing numbers.
**See:** viz chart 03 foldable (window note) · this conversation's EM analysis (reproducible:
trailing 36m windows on `levels_wide.csv`). **Code:** one-liner on `levels_wide.csv`; the
protocol answer is `portfolio/validation.py`. **Status:** descriptive fact + literature
(Jegadeesh-Titman 1993; De Bondt-Thaler 1985).

## M11 — Japan is a full region; the mixed-window trap dodged by manual export
**Claim:** the 4 owner-exported xlsx (2026-07-19) complete the menu 24 → **28 sleeves** with
the 330-month common window INTACT: Japan Reference's manual web export starts 1998-12-31 —
exactly the window start — where the graph-service copy (rejected earlier) only had 2000-12+.
Japan is now a full 4-factor region and AC Asia ex Japan is complete. First measurement:
Japan factor excess over Reference 1998-12→2026-06 — **Enhanced Value +3.6%/yr** (the
deflation-decades Value market delivers), Quality +0.3, Momentum +0.03. Walk-forward
re-run on 28 sleeves: rankings unchanged (min-variance 1.03 net OOS Sharpe leads; all-weather
diversified maximin 0.93, lowest vol/maxDD in the table).
**See:** `outputs/analytics/factor_vs_reference.csv` (Japan rows) · `REPORT_optimizer.md`
walk-forward table. **Code:** `ingest/returns.py` (`msci_local`, empty `weights_file` =
returns-only) + registry rows 145817/145829/706026/939200. **Data:** owner MSCI web exports
in `data/raw/msci_indexes/Japan/` + `AC_Asia_ex_Japan/` (NETR USD monthly, verified in-file).
**Status:** full-sample descriptive (excesses); walk-forward net-of-costs OOS (rankings).
Look-through for all 7 factsheet-less sleeves stays approximated (caveat #18).

## M12 — The equity maximin's OOS record is largely an EM ride (owner suspicion, confirmed)
**Claim:** Maximin (diversified) holds ~48% EM at its caps (corner solution, flagged in the
report) and its walk-forward OOS monthly returns correlate **0.93 with EM Reference** — the
highest EM loading in the table after unconstrained maximin (0.96). Split at 2023-12: its
pre-2024 OOS Sharpe is **0.70 — indistinguishable from 1/N (0.68) / ERC (0.71) / HRP (0.73)**;
the 2024+ EM boom (EM sleeve Sharpe 0.43→1.40) lifts it to 1.68 along with everyone else.
Min-variance's edge, by contrast, exists in BOTH halves (0.94 / 1.71). Conclusion: the equity
maximin variant has no demonstrated skill beyond its structural EM tilt; the all-weather
variant (0.72 / 2.79, corr 0.88) remains the defensible flagship. Recommendation unchanged
but sharpened: never quote the equity maximin's full-period OOS Sharpe without this split.
**See:** this entry's numbers (reproducible: split-Sharpe + corr on
`optimizer_walkforward_returns.csv` × `levels_wide.csv` EM column). **Code:** ad-hoc
one-liner; promotion to a standing report section is a TODO (sub-period + leave-region-out).
**Data:** cached walk-forward OOS returns (2009-01..2026-06, net of costs).
**Status:** descriptive decomposition of OOS results; not yet a significance test (that is
paper-track item 1).

## M13 — LORO verdict: the podium is method, not region — and EM was a net DRAG on maximin
**Claim:** the leave-one-region-out walk-forward (9 full re-runs, one per dropped region)
shows the top ranks survive every drop: min-variance is #1 in 8/9 menus (#2 only without EM,
at an unchanged 1.03), the all-weather flagship never leaves the podium, HRP/ERC stay
mid-table above 1/N in every menu, and no overlay/momentum contestant beats 1/N anywhere.
**The correction to M12's narrative:** dropping EM does not hurt the maximin family — it
IMPROVES every variant (all-weather 0.93→**1.18, taking #1**; equity maximin 0.84→0.94;
worst-quadrant 0.71→1.00). EM exposure was a net OOS drag 2009–2026 (2009-23 losses larger
than the 2024+ rally gains); the maximin objective's flaw is that modern per-quadrant means
systematically ATTRACT it into EM corners. M12 (period effect on the full-period Sharpe)
stands; "it rode EM to a good number" does not — it paid for EM, then the rally repaid part.
**Estimator gap exposed (paper-relevant):** the M10 long-history anchor disciplines FACTOR
cells via Fama-French β-mapping, but REGIONAL means (EM's premium) have no anchor — the
undisciplined cell is exactly where the objective got hurt. Candidate refinement recorded in
TODO (paper track).
**See:** `REPORT_exposure_robustness.md` (full 11×9 Sharpe/rank matrix) · `optimizer_loro.csv`.
**Code:** `portfolio/validation.py::leave_one_region_out` (CLI `--loro`), `_drop_region`,
`exposure_diagnostics` (standing report section + `optimizer_exposure.csv`).
**Data:** MSCI 28-sleeve menu + proxies, net of 10 bps. **Status:** OOS modern (walk-forward
protocol, training-only estimation, same warmup/refit/costs as the honesty table).

## M14 — The honesty table now has p-values: NOTHING beats 1/N significantly
**Claim:** with the Ledoit-Wolf (2008) studentized circular-block-bootstrap test on the
walk-forward net OOS returns (B=4999, b≈T^⅓), **no contestant's Sharpe edge over 1/N is
significant at 5%** — min-variance, the OOS winner with +0.20 annualized Sharpe over 1/N,
lands at p_boot **0.055** (HAC z-test 0.034 — the bootstrap is the honest one under heavy
tails). Downside significance IS detectable: vs 1/N, the 1/N+vol-target overlay is
significantly worse (p=0.009); vs Min-variance, four contestants lose significantly
(1/N+vol-target 0.003, balanced sliders 0.025, min-var+vol-target 0.027, momentum 0.032).
The all-weather flagship is statistically indistinguishable from min-variance (p=0.70)
while running at ~⅔ of its volatility — which is precisely its case. Deflated Sharpes (N=11 contestants) are
all ≥0.98 — every fielded record survives multiplicity vs zero skill (a low bar in a
2009-2026 OOS window with no prolonged bear). DeMiguel's verdict, replicated on our menu
with our own inference: the estimation advantage the optimizers claim is not statistically
demonstrable in 210 OOS months — which is WHY the product's preferences tilt a structural
anchor instead of trusting estimated edges.
**See:** `REPORT_optimizer.md` "Are the Sharpe differences real?" · `optimizer_inference.csv`.
**Code:** `portfolio/inference.py` (LW test + DSR; unit-tested against synthetic
same-Sharpe/different-Sharpe cases, scale-invariance and antisymmetry). **Data:** walk-forward
net OOS monthly returns (2009-01..2026-06). **Status:** the test itself is the validation
layer; remaining paper items: PBO (CSCV) and block-size sensitivity.

## M15 — The regional anchor CANNOT bite, by the estimator's own rule (measured no-op)
**Claim:** extending the M10 long-history anchor to REGIONAL per-quadrant means (each region
Reference blended toward β_region · the FF market's 66y quadrant mean, same agree gate,
month-weighted, factor excesses riding the anchored base) is a measured NO-OP for the equity
maximin and slightly NEGATIVE for the all-weather: equity walk-forward results are IDENTICAL
to 4 decimals (weights unchanged, floor quadrant unchanged), all-weather OOS Sharpe
0.933→0.898 (vol 8.7→8.3%, maxDD −17.9→−19.8%). The mechanism works (cells move by up to
0.8%/mo where the gate opens) — but the equity maximin's binding quadrant is Stagflation,
**the market's one era-flipped cell (M4), so the agree gate correctly refuses the transfer
exactly where discipline was wanted.** The estimator is self-limiting by design: where the
eras disagree there is nothing transferable, and no anchoring variant can fix EM's corner
attraction without breaking the gate principle. The EM problem's real mitigations remain the
caps + the M12/M13 standing diagnostics. Default `OPTIMIZER_ANCHOR_REGIONAL = False`; the
mechanism stays in the codebase behind the flag for reproducibility.
**See:** A/B table in the 2026-07-19 session (reproducible: toggle the flag, re-run
`walk_forward()`); scratch CSV regenerable in one command. **Code:**
`analytics/long_history.py::market_prior` + `portfolio/optimizer.py::_anchor_mu_q` (two-pass)
+ `config.OPTIMIZER_ANCHOR_REGIONAL`; unit test `test_regional_anchor_mechanics`.
**Data:** FF market total return 1960+ × macro states × MSCI menu. **Status:** OOS modern
(walk-forward A/B, net of costs); negative result recorded per the honesty principle — for
the paper this is the "we tried the obvious refinement and show why it cannot work" section.

## M16 — The confirmatory test: the frozen estimator CONFIRMS on a virgin universe
**Claim:** with the protocol declared and committed BEFORE the first run (fixed thresholds,
one A/B, no re-tuning), the frozen long-history estimator improves both maximin variants on
9 Ken French international sleeves (Europe/Japan/Asia-Pacific × Reference/Value/Momentum,
1990-11→2026-05) that were NEVER touched during development: worst-quadrant 0.582→0.584
(Δ+0.002), diversified 0.597→0.614 (**Δ+0.016**) — net OOS Sharpe over 307 OOS months
(2000-11→2026-05) containing the dot-com bust AND the GFC. Declared verdict: **CONFIRMS**
(every Δ≥0, one >+0.005). The estimator's record now: improves or leaves unchanged on three
universes, one of them virgin, never degrades.
**The secondary readouts are just as load-bearing (reported ungated):** (a) on this
two-bear window the maximin FAMILY ranks last (0.58-0.61 vs 1/N 0.68, maxDD −63/−65%) —
equity-only regime-maximin through real bears is bad, consistent with M6's "equity-only
cannot have both" and M2's era-specificity; the estimator improves it, but cannot rescue it.
(b) The hierarchy compresses: min-var +0.019, HRP +0.022, ERC +0.001 over 1/N — signs
consistent with M2, magnitudes ~noise. (c) Ledoit-Wolf on the third universe: **nothing
beats 1/N significantly (best p=0.246)** — the DeMiguel verdict now holds with p-values on
all three universes. The paper's humility thesis is now triple-confirmed.
**See:** `outputs/analytics/ff_intl/REPORT_ff_intl.md` (+ `ff_intl_ab.csv`,
`ff_intl_inference.csv`). **Code:** `portfolio/ff_intl_test.py` (protocol in docstring,
pre-registration commit precedes the results commit in git history),
`ingest/ff_international.py`. **Data:** Ken French international library, fetched
2026-07-19; frozen snapshot committed at
`data/raw/ff_intl/ff_intl_monthly_snapshot_2026-07-19.csv` (the library restates history —
the snapshot is what this verdict was computed on). **Status:** OOS on a pre-registered
virgin universe, net of costs — the strongest validation level in this ledger.
**POWER POST-MORTEM, added 2026-07-22 (M35).** This test is not falsified — its declared
thresholds were met on the virgin universe exactly as measured, and the pre-registration
discipline stands as an example. But M35 now shows that a Δ of +0.002/+0.016 sits INSIDE the
noise band of menu composition (paired placebo null sd 0.03-0.10 on the MSCI menu). **The
thresholds were set below the noise floor**, so clearing them was not evidence of much. The
honest description is: a correctly-run pre-registered test of a question it did not have the
power to answer. Any future confirmatory test in this project must declare its thresholds
against a MEASURED null, not against a hoped-for effect size — recorded as the methodological
lesson.

## M17 — The sensitivity grids: a plateau, with one honestly-reported frontier
**Claim:** varying one dimension at a time around the shipped configuration (MSCI menu),
NO ledger conclusion flips in any of the 9 walk-forward grid cells: min-variance stays #1
at costs 0/10/25 bps, refits 6/12/24m and caps 20/35/35–30/45/45 (C1); the capped maximin
beats the unconstrained in every cell, +0.115 to +0.132 (C3 — constraints-as-shrinkage is a
plateau, not a tuned point); the all-weather flagship stays on the podium (#2–#3) in every
cell (C4). The one frontier, reported not hidden (C2): the headline p-value (min-variance
vs 1/N) crosses 5% with the bootstrap block length — p=0.042 (b=3) / 0.055 (b=6, shipped) /
0.066 (b=10). Smaller blocks under-respect autocorrelation, so the CONSERVATIVE reading
stands: **borderline, not significant** — the claim is specification-sensitive at the 5%
line and is stated as such wherever it appears.
**See:** `REPORT_sensitivity.md` (+ `optimizer_sensitivity.csv`) · viz "Referee's checklist ·
sensitivity grids". **Code:** `portfolio/sensitivity.py` (CLI, like `--loro`; cost grid
re-netted from the walk-forward's own gross/turnover — no re-optimization, weights are
cost-independent). **Data:** MSCI menu walk-forward (5 full runs + re-netting).
**Status:** OOS modern across the declared grid. Out of scope by design: the agreement-rule
variant grid (estimator specification, not result robustness — post-M16 it would need a
fresh confirmatory universe).
**CORRECTION 2026-07-21 (M33 re-run): C4 as originally worded no longer holds, and not because
of any grid dimension.** The contestant field grew 12 → 17 (M26/M28/M29/M30) and Brodie 2009
landed at 0.9335 against the all-weather's 0.9326 — **a 0.0009 Sharpe margin** — so the flagship
is rank #4 in the SHIPPED cell itself. C4 is restated, not re-thresholded: *"the all-weather
flagship stays within 0.001 Sharpe of the podium in every grid cell, at two-thirds of the
volatility of everything above it."* C1, C2 and C3 are unchanged, and `sensitivity.py` now
separates "false in the shipped cell" (a stale conclusion) from "flips in a grid cell" (a
robustness failure) so this cannot be misattributed again.

## M18 — The 28-sleeve equity menu contains ~3 real bets (the KISS verdict, measured)
**Claim:** the full MSCI menu's monthly returns have mean pairwise correlation 0.76 (min
0.49); the first principal component explains 77% of variance, 4 components reach 90%, and
the eigenvalue-entropy effective number of bets is **2.8**. Equity region×factor sleeves are
one big bet with small tilts: adding equity index #29 adds paperwork, not diversification —
consistent with LORO (M13: dropping entire regions barely moves the structural rules) and
with M6 (one new ASSET CLASS — bonds/gold — was worth more than any number of equity sleeves:
it doubled the stagflation floor). Menu-design principle for product and paper: selection =
spanning distinct RISK SOURCES; within a source, redundancy is harmless for ERC/HRP (shared
risk budgets) and harmful for 1/N (silent double-counting).
**See:** this entry (reproducible one-liner: PCA/entropy on `levels_wide.csv` returns).
**Code:** ad-hoc on cached CSV. **Data:** 28-sleeve common window. **Status:** descriptive,
full-sample; the actionable consequences (B1b commodities as the next distinct source) were
already OOS/century-tested where they land (M6/M7).

## M19 — Real-time discipline test: no look-ahead subsidy — lagged labels do BETTER
**Claim:** re-running the walk-forward with state labels lagged 2 months (at month t you
only know t−2's label — the realistic macro-publication constraint; instrument
`config.OPTIMIZER_STATE_LAG_MONTHS`), every regime-dependent contestant improves or holds:
all-weather 0.933→**1.114** (vol 8.7→6.6%, maxDD −17.9→−14.7%), worst-quadrant maximin
0.713→0.885, diversified 0.837→0.849, balanced/BL 0.700→0.699; all non-regime contestants
are bit-identical (the instrument touches only the regime layer — sanity check passed).
Conclusion: the maximin/all-weather results carry NO look-ahead subsidy from knowing macro
prints early — the shipped as-published labels are, if anything, the CONSERVATIVE
specification, plausibly because boundary months (freshest, still-revising data) are the
classifier's noisiest and lagging avoids trading on them (mechanism = hypothesis, not
claim). Defaults deliberately stay lag-0: switching to the better post-hoc number would be
tuning on the test; the paper states both. Remaining real-time gap (stated): FRED serves
revised values — a full ALFRED-vintage replay is future appendix work.
**See:** A/B table (reproducible: set the flag, re-run `walk_forward()`).
**Code:** `optimizer._load_states` (shift) + `config.OPTIMIZER_STATE_LAG_MONTHS`.
**Data:** MSCI walk-forward, net of costs. **Status:** OOS modern; closes pre-draft check 1.

## M20 — The hierarchy survives the live-index era (backfill-bias check)
**Claim:** MSCI's factor indices were launched ~2013-15 with backfilled history (providers
launch what backtested well). Restricting the walk-forward OOS record to 2015+ months only
(138 live-era months, every index computed in real time by then): the hierarchy holds —
min-variance #1 (0.963), all-weather #2 (0.916), HRP 0.857 > ERC 0.831 > 1/N 0.812; capped
maximin still beats unconstrained (0.804 vs 0.694). No ledger conclusion flips; the only
movement is the equity maximin sliding a hair below 1/N (0.804 vs 0.812), consistent with
M12. Together with the FF replications (M2, M16 — academic data computed continuously, no
launch-selection bias), the backfill critique is answered with measurements, not words.
**See:** split table (reproducible one-liner on `optimizer_walkforward_returns.csv`).
**Code:** ad-hoc on cached CSV. **Data:** walk-forward net OOS returns. **Status:**
descriptive sub-period read; closes pre-draft check 2.

## M21 — PBO 33%, and min-variance is measured to be a Quality bet in disguise
**Claim:** (a) the probability of backtest overfitting for our contestant selection (CSCV,
Bailey et al. 2017; S=16, 12,870 half-splits, 11 trials on the walk-forward net OOS matrix)
is **33.2%** — the in-sample winner carries real OOS information (well below the 50%
coin-flip), but one split in three would have crowned a below-median contestant: moderate
selection risk, coherent with M14's borderline significance. (b) Per-sleeve attribution
(arithmetic Brinson shares, weights per refit × sleeve returns): **min-variance earns 82%
of its OOS return from the Quality sleeves** (USA Quality 52%, World Quality 30%) — the
M2/low-vol hypothesis is now a measurement: min-variance is a defensive-Quality factor bet
wearing an optimizer's name, and the paper/product must describe it as such. The
all-weather flagship's gold sleeve is structural, not decorative (33% of its OOS return,
plus EM Enhanced Value 32%, bonds 6%); HRP is the only rule that actually spreads (top
sleeve 9%).
**See:** `REPORT_optimizer.md` PBO line + attribution section · `optimizer_attribution.csv`.
**Code:** `inference.pbo_cscv` (unit-tested null≈0.5 / dominant-trial→low),
`validation.sleeve_attribution` (+ per-refit weights in walk-forward meta).
**Data:** walk-forward net OOS returns + per-refit weights. **Status:** OOS decomposition;
closes the last two paper-track appendix items.

## M22 — The constant-mix assumption is not load-bearing (rebalancing schemes measured)
**Claim:** re-implementing every contestant's SAME per-refit weight schedule three ways —
shipped constant-mix (drift trades free), constant-mix with all drift turnover costed at
10 bps, and within-interval buy-and-hold (no monthly trades) — the free-drift Sharpe
overstatement is **≤0.002** (mean drift turnover 0.55–1.21%/month ⇒ ~0.6–1.4 bps/month of
uncharged cost) and the buy-and-hold ranking is IDENTICAL to the shipped one; the
all-weather is actually slightly better under drift (0.933→0.957 — the buy-and-hold
momentum tilt meeting the 2024+ trend). The "within-interval drift turnover is uncosted"
limitation is quantified and immaterial; annual-refit buy-and-hold is the cheapest
implementable scheme and loses nothing.
**See:** `REPORT_rebalancing.md` + `optimizer_rebalancing.csv` · deep dive
`info/literature/classics/rebalancing.md` (C1). **Code:** `portfolio/rebalancing.py` (CLI; reuses
the walk-forward's per-refit weights, no re-optimization). **Data:** walk-forward weights ×
sleeve returns. **Status:** OOS re-implementation of identical decisions; closes C1's
empirical half and the drift-turnover limitation.

## M23 — Horizon is now a measured input: the equity/all-weather loss-probability gap is 10×
**Claim:** per-profile scenario cones at 5/10/20 years (current_conditions, re-sequenced
history — stated assumption, not a forecast): the equity profiles carry **~14% probability
of cumulative loss at 5 years** (7.2-7.5% at 10y, ~1.2% at 20y) while the all-weather
defensive profile carries **1.4% / 0.1% / 0.0%** — a 10× gap at short horizons that
converges with time. Investment horizon therefore selects between the profiles as strongly
as risk appetite does: below ~10 years the all-weather's floor is the dominant argument;
at 20 years the equity profiles' higher median CAGR (~9.6-9.8% vs 7.3%) comes with nearly
the same loss probability. The applied thesis gains its horizon axis with numbers.
**See:** `REPORT_optimizer.md` "User profiles" horizon tables. **Code:**
`portfolio/optimizer.py::_profile_cones` (+ `_profiles_section`), reusing
`scenario.portfolio_cone(years=…)`. **Data:** scenario universes (equity + extended).
**Status:** simulation under the stated re-sequenced-history assumption (validator layer,
same caveat as every cone).

## M24 — The verdicts survive the currency seat: unhedged EUR re-statement (B3, half 1)
**Claim:** re-stating every contestant's walk-forward net OOS returns in unhedged EUR
(FRED DEXUSEU month-end, EUR return = (1+r_USD)(1+r_FX)−1): the podium is unchanged —
min-variance #1 (1.21), HRP #2 (1.12), all-weather #3 (1.11) — and every construction
conclusion holds. All Sharpes RISE (USD appreciation 2009-2026 paid the EUR seat; FX vol
8.5%/yr partially diversifies). The one real movement: **vol-target overlays lose their
edge** (min-var+VT #2→#5) — their volatility control is diluted by unhedged FX noise, so
for a EUR investor the overlay's USD result was partly a currency artifact. Hedged
re-statement (needs EUR short-rate data, pairs with the C2 deep dive) remains open.
**See:** this entry's table (reproducible: DEXUSEU × `optimizer_walkforward_returns.csv`).
**Code:** ad-hoc on cached CSV + keyless FRED fetch. **Data:** walk-forward OOS returns,
DEXUSEU 1999+. **Status:** descriptive currency re-statement of OOS results; closes the
unhedged half of B3.
**Update (same day, hedged half — B3 CLOSED):** hedged EUR ≈ USD return + (rf_EUR − rf_US)
(covered interest parity; euro-area 3m interbank from FRED, mean carry −0.56%/yr over the
OOS window): rankings are virtually the USD table (top-5 identical; 1/N and equity maximin
swap #6/#7). Across all three seats — USD, EUR unhedged, EUR hedged — every construction
conclusion holds; the seat moves levels, never decisions. Caveats stated: CIP basis
post-2008, frictionless monthly hedge, 3m rate as the 1m proxy.

## M25 — Anchor decision closed: ERC stays the prior, HRP is the (insignificantly) better construction
**Claim:** with all accumulated evidence, HRP edges ERC in every table by a hair — modern
0.87 vs 0.85, 90y race 0.76 vs 0.75, virgin universe 0.70 vs 0.68, above it in every LORO
menu and in the EUR seat — but the edge is NOT significant (LW p_boot 0.119 on the modern
OOS pair) and costs 12× the turnover (5.0% vs 0.4% per refit). Decision, recorded: **ERC
remains the BL anchor** (the prior's job is neutrality and stability, where ERC's near-zero
turnover and clean risk-balance interpretation win); **HRP remains the marginally better
standalone construction** and is described as such wherever rules are ranked. Revisit only
if a future universe makes the HRP-ERC gap significant.
**See:** the tables cited (M1/M2/M13/M16/M24) + this entry's LW test (reproducible
one-liner on the cached walk-forward returns). **Code:** decision — no code change.
**Data:** all accumulated walk-forward evidence. **Status:** design decision grounded in
OOS measurements + significance test; closes the standing TODO item.

## M26 — The strongest published challenger to the humility claim, fielded: it loses, as its own theory predicted
**Claim:** Yuan & Zhou (2023, *JFQA*) is the direct attack on "nothing beats 1/N" — they give
the humility result a THEORY (the plug-in Sharpe haircut τ = √((1−η)/(1+η/SR²)), η = N/T) and
then beat 1/N with a closed-form combination rule ŵ_λ = λ·Σ̂⁻¹1/(1'Σ̂⁻¹1) + (1−λ)·1_N/N. We
fielded it. **Pre-registered prediction, declared in `literature/frontier/beating-1N-yuan-zhou.md`
and TODO before the run: no significant win on our menu**, because their own Proposition 3 makes
1/N asymptotically optimal on a one-factor-dominated menu (ours: first PC 77%, M18) and their
empirics require T = 360 ("smaller is not sufficient") against our T = 120 warmup.
**Measured (walk-forward, 210 OOS months, net of 10 bps):** GMV combo **net Sharpe 0.735 vs
1/N's 0.830** — Δ = **−0.095** annualized, LW p_boot **0.449** (p_hac 0.442): it does not beat
1/N, and it is significantly WORSE than min-variance (Δ −0.296, p_boot 0.016). Gross Sharpe
0.749, so **the loss is the rule, not the cost charge**.
**The mechanism, visible in λ\*:** λ\* = 0.000 at the first three refits (η = 0.23→0.19 — their
formula itself refuses the GMV and returns pure 1/N), then rises to a 0.61 mean as T grows.
Where it does trust the GMV, the unconstrained plug-in produces a **13.4× mean gross exposure**
(up to 23.3×, 9–14 short sleeves) — what an unconstrained GMV does to 28 correlated equity
sleeves. **Sensitivity (reported, not fielded — one contestant, one specification):** re-run with
our Ledoit-Wolf Σ instead of their plug-in S, i.e. the version a practitioner would actually
trade, λ\* drops to a 0.296 mean, gross exposure to 1.6×, and net Sharpe rises to **0.825 — a
dead heat with 1/N (0.830), still not a win.** So the verdict is not an artifact of handicapping
them with the raw sample covariance.
**⇒ the humility claim survives its strongest published challenger, adjudicated with the
challenger's own mathematics** — and C2 ("nothing beats 1/N significantly") is now a statement
about a table that CONTAINS the rule designed to break it.
**See:** `outputs/analytics/optimizer/optimizer_walkforward.csv` + `optimizer_inference.csv`
(row "GMV combo (Yuan-Zhou)"), `REPORT_optimizer.md`. **Code:** `portfolio/rules.py::
gmv_combo_weights` (λ\* re-derived from their five stated scalars — the derivation is in the
docstring, their eq. 29 was not transcribable from the deep dive), fielded in
`portfolio/validation.py::_contestants`. **Data:** the 28-sleeve MSCI menu, 1998-12→2026-06.
**Status:** `OOS modern`, with the outcome PRE-DICTED by the challenger's theory before the run.

## M27 — DR² lands: the 28-sleeve equity menu is 1.3 independent risk bets, and min-variance's 4 sleeves are the same 1.3
**Claim:** the Choueifaty-Coignard Diversification Ratio (DR = Σwᵢσᵢ/σ_p; **DR² = the effective
number of independent RISK bets**) is now a standing number next to the look-through
effective-bets counts, because the two answer different questions and only one of them is about
diversification. Look-through counts EXPOSURE spread (how many sectors/countries/stocks the
money touches); DR² counts RISK spread. **Measured on the shipped menu:** the 28-sleeve equity
menu at 1/N has **DR² = 1.31** — against look-through bets in the dozens. **Min-variance, which
holds FOUR sleeves, has DR² = 1.28.** Holding 28 equity sleeves instead of 4 buys **0.03 of an
independent bet.** ERC 1.32, HRP 1.31 — the whole podium is the same single bet, differently
sliced. This is M18's KISS verdict in the practitioner's own metric, and it is harsher than the
eigenvalue-entropy number (3.0 on the shrunk correlation; M18's 2.8 was on the raw one — both
promoted from an ad-hoc one-liner to `optimizer.menu_diagnostics`, a standing report section).
**The asset-class contrast, at menu level:** adding the three non-equity proxy sleeves moves
mean pairwise correlation 0.76→0.61, **minimum pairwise correlation 0.53→−0.14** (the first
genuinely negative pair the project has ever had on its menu), PC1 77%→69%, components-for-90%
4→7, entropy bets 3.0→4.1 and **DR² 1.31→1.43** — three sleeves buying more than twenty-eight
did. That is M6's "one new asset class beat any number of equity sleeves" measured on the MENU,
before any optimizer touches it, which makes it a statement about the opportunity set rather
than about our weighting scheme. **⇒ the B1/B1b sourcing items are the highest-value open work
in the backlog, and the paper's menu-design paragraph now has its number.**
**See:** `REPORT_optimizer.md` §"The menu itself" + the DR² column in the benchmark table and a
DR² clause on every flagship. **Code:** `portfolio/optimizer.py::diversification_ratio` /
`::menu_diagnostics`; unit-tested against both known endpoints (DR² = N for N uncorrelated
equal-vol sleeves, DR² = 1 for perfectly correlated). **Data:** shrunk Σ on the 28-sleeve MSCI
common window (and the 31-sleeve extended menu). **Status:** descriptive, full-sample — a
property of the opportunity set, not a backtested claim.

## M28 — Brodie 2009's "significantly outperforms 1/N" does not replicate once you test it
**Claim:** the owner spotted the claim in Brodie-Daubechies-De Mol-Giannone-Loris (2009, *PNAS*)
that their sparse-and-stable Markowitz portfolios "outperform 1/N significantly and
consistently" (FF48 Sharpe 0.41 vs 0.27, 1976-2006). Reading the paper closed two gaps: (a) under
the budget constraint their ℓ1 penalty is a short-position penalty and is **inert long-only**
(‖w‖₁ ≡ 1), so their FF48 winner IS long-only minimum variance at the trailing-1/N target
return; (b) "significantly" is used colloquially — there is **no Sharpe-difference test and no
transaction-cost charge** anywhere in the paper. Fielded here with both.
**Measured (210 OOS months, net of 10 bps):** **net Sharpe 0.933 — third in the table, ahead of
HRP, ERC and 1/N**, Δ vs 1/N = **+0.104 annualized, LW p_boot 0.149** (p_hac 0.132). So: a real
point estimate, and **not statistically significant** — the same verdict our own min-variance
gets (+0.201, p 0.055) on a menu with far less variance-reduction room than their 48 dispersed
industry portfolios. It is also NOT significantly worse than min-variance (p 0.111), and it is
cheap (0.086 turnover per refit vs min-var's 0.041). Sparsity: 4-6 of 28 sleeves, the constraint
set's doing, exactly as they observe.
**⇒ they are an ALLY, not a challenge, and the adjudication is symmetric**: the family that wins
their experiment (positivity-constrained variance minimization) is the family that wins ours;
what does not survive is the word "significantly", in their table and in ours alike. Brodie is
the SELECTING sibling of our SPREADING caps — both are Jagannathan-Ma regularization — and that
is the paper's related-work paragraph.
**See:** `optimizer_walkforward.csv` / `optimizer_inference.csv`, row "Sparse Markowitz (Brodie
2009)". **Code:** `portfolio/rules.py::brodie_weights` (sample covariance and the raw mean
vector — their specification, faithfully; caveat #19 governs OUR optimizer, not a replicated
challenger), fielded in `validation._contestants`. **Data:** 28-sleeve MSCI menu.
**Status:** `OOS modern`.

## M29 — HERC measured: the hybrid lands BELOW both its parents, and the linkage does not matter
**Claim:** HERC (Raffinot 2018) is literally "ERC on HRP's topology" — both sides of the M25
anchor decision in one rule — so it was the natural frontier contestant. Declared prior,
recorded in TODO before the run: *statistically indistinguishable from HRP/ERC*.
**Measured:** **HERC (Ward) 0.800, HERC (single) 0.797** net OOS Sharpe — **below 1/N (0.830),
below ERC (0.848) and below HRP (0.870)**. Versus 1/N: Δ −0.030 (p_boot 0.573) and −0.033
(p 0.576) — indistinguishable, as predicted. Versus min-variance both are significantly worse
(p 0.033 / 0.012). **The prior was right about the statistics and wrong about the direction:
combining the two structural rules is not better than either.** Linkage — the hyperparameter the
CBS thesis insists on reporting — moves the answer by **0.003 Sharpe**, so the Ward-vs-single
question that the HERC literature makes much of is, on this menu, not a question.
**The third finding, and the most useful one: Raffinot's early stopping is INOPERATIVE here.**
The gap index rises monotonically to its ceiling (Gap = 1.41 at k=1 → 3.69 at k=21, s ≈ 0.01
throughout), so the 1-standard-error rule never fires and the rule descends the full hierarchy.
The reason is mechanical and worth stating rather than hiding: the permutation null has
near-zero correlation everywhere, so its dispersion falls only through the arithmetic
0.25·(n−k) term while the real menu's falls faster at every k. **There is no scale at which our
sleeves stop looking more clustered than nothing at all** — M18/M27 from a third angle, and a
caution for anyone reporting a gap-index cluster count on a one-factor-dominated menu.
**See:** `optimizer_walkforward.csv` / `optimizer_inference.csv`, rows "HERC (…)".
**Code:** `portfolio/anchors.py::herc_weights` + `::gap_index` (exact ERC solves at every split
and inside every terminal cluster — the recursion never leaves the ERC family). **Data:**
28-sleeve MSCI menu. **Status:** `OOS modern`. **Decision:** HERC is NOT promoted; ERC stays the
anchor and HRP the better standalone construction (M25 unchanged).

## M30 — the trend family joins the losing overlays: Faber buys drawdown, not Sharpe; dual momentum is significantly worse
**Claim:** trend-following was the one overlay family the table lacked (vol-targeting scales
exposure by turbulence; trend switches it by direction). Declared prior, recorded before the
run: *helps drawdowns, struggles net of costs.* Both halves measured.
**Measured:** **1/N + Faber 10-month SMA: net Sharpe 0.656 vs 1/N's 0.830** (Δ −0.174,
p_boot 0.326 — worse, not significantly so) — but **max drawdown −19.9% against 1/N's −26.9%,
the shallowest of any equity rule in the table**, at 12% volatility instead of 15%. So the prior
is confirmed on both counts and the honest summary is that Faber trades Sharpe for drawdown, at
1.67 turnover per refit. **Antonacci dual momentum** (the cross-sectional momentum contestant
gated by absolute momentum — the rule as defined, both legs): **0.460, Δ −0.371, p_boot 0.034 —
SIGNIFICANTLY WORSE than 1/N**, the third overlay to earn that label alongside 1/N+vol-target
(p 0.009) and, at 7%, the balanced sliders.
**⇒ the overlay family verdict is now complete and one-directional: on this menu, over this
window, every timing overlay tested — volatility targeting, cross-sectional momentum, trend
switching, dual momentum — fails to beat the thing it overlays, and three of them lose
significantly to doing nothing.** The window is stated honestly: 2009-2026 is a 17-year bull
with two short crashes, the least hospitable arena imaginable for rules whose payoff is
sidestepping prolonged bears — which is exactly why the FF-international universe (two bears)
is the fair arena and the next place to read these rows.
**See:** `optimizer_walkforward.csv` / `optimizer_inference.csv`, rows "1/N + trend (Faber 10m
SMA)" and "Dual momentum (Antonacci)". **Code:** `portfolio/rules.py::trend_overlay`, wired via
`validation.TREND_OVERLAYS`. **Data:** 28-sleeve MSCI menu. **Status:** `OOS modern`.

## M31 — the joint test agrees with the pairwise one: Friedman rejects, Nemenyi names nobody above 1/N
**Claim:** the honesty table is a stack of pairwise Ledoit-Wolf tests, which is a multiplicity
problem the deflated Sharpe only partly covers. The Demšar (2006) protocol answers the joint
question directly: rank all 17 contestants inside each of 17 non-overlapping 12-month OOS
blocks, then test the average ranks.
**Measured:** **Friedman χ² = 46.6 (p = 0.0001)**, Iman-Davenport F = 3.31 (p < 0.0001) — **the
ordering is NOT noise**; something in this table is genuinely better than something else.
**Nemenyi critical difference at 5% = 5.99 rank units**, and against it: **no contestant differs
from 1/N** (best gap: min-variance at −2.97, half the threshold), while the two worst — the
unconstrained equity maximin (+3.18) and dual momentum (+4.41) — do differ from the top.
**⇒ two claims that are easy to conflate, now separated with evidence: the ranking is real, and
the gap to 1/N is not.** C2 survives the simultaneous-comparison test as well as the pairwise
one, which is the stronger statement.
**See:** `REPORT_optimizer.md` §"All contestants at once" + `optimizer_nemenyi.csv`.
**Code:** `portfolio/inference.py::friedman_nemenyi` / `::block_ranks`. **Data:** the walk-forward
net OOS returns (common panel — rows with any NaN dropped, so all contestants face the same
months). **Status:** `OOS modern`.

## M33 — The covariance estimator IS load-bearing, for exactly one contestant: nonlinear shrinkage costs min-variance 0.084 Sharpe
**Claim:** every risk number in the engine rides on one matrix, so the covariance estimator is
now a sensitivity dimension rather than a hard-coded assumption (`config.OPTIMIZER_SIGMA_ESTIMATOR`
→ `shrinkage.estimate_covariance`). **Declared expectation, recorded in TODO before the run: "no
material change at N≪T". That expectation was WRONG, and the way it is wrong is the finding.**
**Measured (full walk-forward per estimator, 17 contestants):** swapping our constant-correlation
Ledoit-Wolf for **Ledoit-Wolf 2020 analytical NONLINEAR shrinkage costs min-variance
1.031 → 0.947 (−0.084)** — the largest single move any sensitivity cell has ever produced here,
five times the next largest — and its vol-target overlay −0.085, HRP −0.019, ERC −0.001. The
scaled-identity LW variant moves min-variance only −0.008. HERC *improves* (+0.008 Ward,
+0.018 single). Every μ_q-driven and rule-based contestant is bit-identical, as it must be
(they never touch Σ except through the caps) — a free correctness check on the harness.
**The mechanism, and why it is not a defect in either estimator:** at p/n = 0.085 nonlinear
shrinkage correctly does almost nothing (measured directly: smallest eigenvalue 3.4e-7 against
the sample matrix's 2.8e-7 — on 28 sleeves at 0.76 mean correlation the near-null direction is
real structure, not noise). Nonlinear shrinkage is built for p/n near 1 and, out of that regime,
it faithfully declines to shrink. **Min-variance is the contestant that wanted the shrinking**:
it is the only Σ⁻¹-driven rule in the table, so it is the only one that notices. So the correct
statement is not "nonlinear shrinkage is worse" but **"our headline winner's edge is partly the
crude estimator's doing, and the more sophisticated estimator withholds the help"** — which is
Jagannathan-Ma's constraints-as-shrinkage lesson (M3) arriving through a third door.
**C1 does NOT flip:** min-variance is still rank #1 under all three estimators — but its margin
over the next contestant collapses from 0.098 to **0.014**, one more reason the humility verdict
(M14/M31) is the right headline.
**See:** `REPORT_sensitivity.md` §"sigma_estimator" + `optimizer_sensitivity.csv`.
**Code:** `portfolio/shrinkage.py::shrink_nonlinear` (closed-form Epanechnikov kernel + Hilbert
transform, p ≤ n enforced; unit-tested to cut Frobenius loss to the true identity by 4× against
the sample matrix) + `::estimate_covariance` dispatcher; grid in `portfolio/sensitivity.py`.
**Data:** MSCI menu walk-forward, 3 full runs. **Status:** `OOS modern`.
**Second finding, from the same run — a reporting bug this grid exposed:** `sensitivity.py` was
attributing to grid dimensions a conclusion (C4) that had become false in the SHIPPED cell,
purely because the contestant field grew. Fixed: the report now separates *stale conclusions*
from *sensitivity flips*, and says explicitly that a stale conclusion must be restated or
retired, never re-thresholded to make it pass. M17 corrected accordingly.

## M32 — THE PLACEBO KILLS THE REGIME SIGNAL'S ALLOCATION CLAIM: scrambled labels do as well, on both metrics, under both nulls
**Claim (a negative result, and the most consequential entry in this ledger):** the macro-state
labels contribute **nothing measurable** to what the maximin family achieves out of sample. The
mechanism — "maximize the worst of four partitions of history" — works. The macro information
that was supposed to define those four partitions does not.
**Protocol:** the identical walk-forward re-run **80 times** with the state labels scrambled,
40 replicates under each of two nulls. **circular** (primary) rotates the whole label frame by a
random offset: marginal frequencies, run lengths and the transition matrix are preserved
EXACTLY, so the ONLY thing destroyed is the correspondence between a month's label and that
month's returns. **iid** permutes the rows, destroying persistence too. Two scores, because
grading on Sharpe alone would test the maximin on a target it never claimed: `sharpe` (net OOS)
and **`floor`** — the realized worst mean monthly return across the four **REAL** quadrants for
whatever weights each arm chose, i.e. the quantity `max_w min_q w'μ_q` actually optimizes.
Always real labels for scoring: grading a scrambled-label portfolio against its own scrambled
quadrants would be circular and would hand the placebo the result by construction.

| contestant | metric | real | placebo mean ± sd (circular) | p | placebo mean (iid) | p |
|---|---|---|---|---|---|---|
| Maximin (worst quadrant) | Sharpe | 0.713 | 0.784 ± 0.127 | 0.610 | 0.711 | 0.488 |
| Maximin (diversified) | Sharpe | 0.837 | 0.856 ± 0.041 | 0.659 | 0.840 | 0.463 |
| Maximin (all-weather div) | Sharpe | 0.933 | **1.006** ± 0.140 | 0.659 | 0.930 | 0.512 |
| Maximin (worst quadrant) | floor | −0.813% | −0.615% ± 0.377% | 0.659 | −0.812% | 0.537 |
| Maximin (diversified) | floor | −0.455% | −0.528% ± 0.156% | 0.341 | −0.595% | **0.195** |
| Maximin (all-weather div) | floor | −0.090% | **+0.005%** ± 0.194% | 0.756 | −0.121% | 0.488 |

**Nothing comes close to significance. The best p in twelve cells is 0.195**, and with twelve
comparisons one p at 0.195 is exactly what noise produces. The real labels sit BELOW the
scrambled mean in **7 of the 12 cells**, including the flagship's own objective: the average
RANDOMLY-labelled all-weather portfolio achieved a **positive** worst-real-quadrant floor
(+0.005%/mo) against the real-labelled one's −0.090%.
**Harness verified:** 1/N consumes no labels, so its score must be bit-identical across all 81
arms — placebo sd **1.1e-16**. And the Sharpe column reproduced EXACTLY when the whole study was
re-run with the floor metric added (same seed), so the experiment is deterministic.
**Why "worse than the placebo" is mechanically sensible, not a paradox:** real labels correlate
with returns, so "maximize the worst quadrant" becomes "maximize performance in this particular
set of historically bad months" — a specific bet on the past. Rotated labels give four
persistent-but-arbitrary slices of time, and "do least badly across four arbitrary slices" is a
PURER robustness device — closer to diversifying across time, less prone to fitting what
happened to be bad. A second reading points the same way: the diversified variants' null
distributions are half as wide as the unconstrained one's (sd 0.13–0.16pp vs 0.25–0.38pp) —
**the caps, not the labels, are what stabilize the floor.**

### What this does and does not overturn
- **UNTOUCHED — M1, M2, M3, M13, M14, M25, M31 and everything about 1/N, min-variance, ERC, HRP
  and the caps.** None of those consume labels. The humility result and the
  structure-beats-estimation result stand exactly as measured.
- **UNTOUCHED — every NUMBER in M6/M7/M10.** The flagship really did deliver Sharpe 0.95 at 8.7%
  vol and −16.7% maxDD; its floor really is −0.09%/mo against 1/N's −0.61%. What changes is the
  EXPLANATION, not the measurement.
- **OVERTURNED — the attribution.** We can no longer say the flagship's record comes from knowing
  which regime we were in. The explanation that survives is the one M6 and M27 already measured
  independently: **it comes from HOLDING assets that behave differently** (bonds and gold take
  the menu's minimum pairwise correlation from 0.53 to −0.14, M27), and any four-way partition
  pushes a worst-case objective toward them. The labels do not select; the menu offers.
- **RE-INTERPRETED — the candidate contribution (M5/M10/M16).** The estimator's measured A/B
  improvement is untouched: it still improves every regime-dependent construction on three
  universes including the pre-registered virgin one. But its INTERPRETATION shifts from "better
  regime information transfers across eras" to "**shrinking noisy conditional means toward a
  long sample reduces estimation error**" — which is true whether or not the conditioning
  variable carries information. That is a more modest but still real and still measured claim.
  **The decisive test is recorded in TODO: re-run the estimator's on/off A/B under scrambled
  labels.** If the estimator still improves things there, it is a shrinkage device and the paper
  should say so; if it only improves under real labels, the conditioning matters after all and
  this entry needs revisiting.
- **NOT TESTED HERE — the classifier's DESCRIPTIVE value.** Which quadrant we are in now,
  per-state performance, the dashboard's regime tab: different claims, not in scope. The placebo
  asks only whether the labels should move WEIGHTS.

**Power, stated:** 40 replicates put the smallest attainable p at 0.024, so only a large effect
was detectable. But there is no effect to detect in the point estimates either — the real arm is
not consistently on one side of the null, which is a stronger reading than a null result at low
power.
**See:** `REPORT_placebo.md` + `optimizer_placebo.csv`. **Code:** `portfolio/placebo.py`
(`scramble_states`, `_regime_walk_forward`, `_realized_floor`); `optimizer.build_inputs(states=)`
exists solely to feed it. **Data:** 28-sleeve MSCI menu + the extended 31-sleeve universe, 81
full walk-forwards. **Status:** `OOS modern`, permutation-tested, harness-verified.

## M34 — Why nothing is significant, measured two ways: the sleeves are one bet, and so are the portfolios
**Claim:** the humility result (M14/M31) is usually reported as a fact about statistical power.
On this menu it is better described as a fact about the OBJECTS being compared. Two measurements,
both cheap, both new:

**(a) Long-only factor tilts do NOT decorrelate — they are the most correlated cut of the menu.**
Mean pairwise correlation of monthly returns, 1998-2026:

| cut | mean corr | min |
|---|---|---|
| **same country, different factors** (Ref/Value/Momentum/Quality) | **0.885** | 0.766 |
| same factor, different countries | 0.786 | 0.555 |
| Reference across countries (pure market beta) | 0.821 | 0.629 |

Diversifying by FACTOR inside a country diversifies **less** than diversifying by COUNTRY.
Against the three non-equity proxies: Treasuries **−0.115**, gold **−0.007**, cash +0.018 vs the
28 equity sleeves. **⇒ this qualifies Ilmanen-Kizer (2012) for our case rather than contradicting
them.** Their near-zero cross-factor correlations are for LONG-SHORT factor portfolios, where the
market beta has been sold off; a long-only factor index is ~95% its parent market and ~5% tilt,
so the beta dominates and the correlations go to 0.885. They say the benefit is largest
long-short and "meaningful" long-only; on our menu the long-only version is not meaningful. This
is the practitioner-facing sentence the paper's menu-design section needed: **for an investor who
cannot short, the asset-class route delivers the decorrelation the factor route promises.**

**(b) The contestants themselves are 93–99.8% correlated.** OOS net monthly return correlations:
Brodie vs Min-variance **0.975**, Brodie vs 1/N 0.955, Min-variance vs 1/N 0.929, HRP vs ERC
**0.998**. **A Sharpe-difference test cannot separate series that move together this closely —
which is the mechanical reason the p-values sit at 0.05-0.2 and not lower**, and it is DR² = 1.31
(M27) showing up a third time. HRP and ERC at 0.998 are, for practical purposes, the same
portfolio wearing two names (consistent with M25's decision to stop arguing about them).
**Corollary for the paper's multiplicity accounting:** Brodie (M28) is not independent evidence —
it is minimum variance with a return floor, it earns from the same place (USA Quality 47% vs
min-var's 52%, M21 attribution), and it inflates the deflated-Sharpe trial count without adding
an independent test. The honesty table should be read as **~4 distinct strategies wearing 17
labels**, and the paper must say so rather than let the row count imply breadth.
**See:** reproducible one-liners on `levels_wide.csv` / `optimizer_walkforward_returns.csv` /
`optimizer_attribution.csv`. **Code:** ad-hoc on cached CSVs (the correlation cuts) +
`validation.sleeve_attribution`. **Data:** 28-sleeve common window; 210 OOS months.
**Status:** descriptive, full-sample — a property of the opportunity set and of the contestant
field, not a backtested claim.

## M35 — The candidate contribution has no measurable effect on the shipped menu — in EITHER arm
**Claim (the hardest entry in this ledger to write, and the one it exists for):** the
era-agreement-gated estimator's benefit on the 28-sleeve MSCI menu is **indistinguishable from
zero**, and so is the placebo's. M32 asked whether the LABELS matter; this asked what the
ESTIMATOR is. The answer is neither of the two outcomes declared in advance — **there is no
effect to attribute.**
**Protocol:** paired difference of differences. Within each replicate the `OPTIMIZER_ANCHOR_LONG`
switch is run OFF and ON on the SAME labels, so that replicate's noise cancels in the Δ.
20 replicates, circular null, both metrics (net OOS Sharpe and the realized worst-REAL-quadrant
floor). Pairing is what makes it readable at all: an unpaired design would drown a ±0.01 Δ in a
null with sd 0.09.

| contestant | metric | Δ_real | Δ_placebo mean ± sd | \|Δ_real\| in null sd | placebo mean in SE |
|---|---|---|---|---|---|
| Maximin (worst quadrant) | Sharpe | +0.0050 | +0.0156 ± 0.0866 | 0.06 | 0.8 |
| Maximin (diversified) | Sharpe | +0.0014 | −0.0028 ± 0.0276 | 0.05 | 0.5 |
| Maximin (all-weather div) | Sharpe | −0.0036 | +0.0053 ± 0.0991 | 0.04 | 0.2 |
| Maximin (worst quadrant) | floor | −0.154% | +0.095% ± 0.318% | 0.48 | 1.3 |
| Maximin (diversified) | floor | +0.060% | +0.015% ± 0.129% | 0.46 | 0.5 |
| Maximin (all-weather div) | floor | −0.027% | +0.078% ± 0.195% | 0.14 | 1.8 |

**Every real-arm Δ is under half a null standard deviation; no placebo mean clears two standard
errors of zero. The estimator "helps" in 45–60% of replicates, and with B = 20 that share carries
a ±22-point interval — a coin flip in every cell.** 1/N's Δ is exactly 0.0000 (invariance
control).

### The reading that matters, and it was always visible in this ledger
M10 claimed +0.012 on the flagship and simultaneously carried the note that *"numbers shift by
~0.01–0.02 with the menu"*. **The claimed effect was never larger than the acknowledged
menu-composition noise.** The 24→28 sleeve expansion then flipped the flagship's sign (−0.0036,
corrected in M10 on 2026-07-21), and this test shows the whole thing sits inside a null with
sd 0.03–0.10. So the honest statement is not "the estimator stopped working" — it is **"the
estimator's measured benefit was never resolvable at this sample size, and we should have read
our own caveat as the warning it was."**
### Consequences, stated without softening
- **The paper's candidate headline contribution does not survive.** It cannot be presented as an
  estimator that improves regime-conditioned allocation, because on the shipped menu it does not
  measurably do anything. Nor can M32's "it is really a shrinkage device" re-interpretation be
  asserted — that also requires an effect.
- **M16 (the pre-registered confirmatory test) is not falsified, but its POWER is now known to
  have been inadequate.** Its declared thresholds (every Δ ≥ 0, at least one > +0.005) were met on
  the FF-international universe as measured. We now know Δ of that size is inside the noise band
  of menu composition, so passing them was not evidence of much. **This is the correct
  post-mortem: a pre-registered test with thresholds below the noise floor is a well-run test of
  a question it could not answer.** Recorded here rather than quietly dropped.
- **What survives is unaffected:** M1/M2/M3/M13/M14/M25/M27/M31/M34 and everything about 1/N,
  min-variance, ERC, HRP, caps, and the menu measurements. None involve the estimator.
- **The paper's spine becomes the negative results + the adjudication apparatus + the menu
  measurement** (see the re-framing item in TODO). Four published or in-house claims that do not
  survive proper testing — Yuan-Zhou (M26), Brodie (M28), HERC (M29), and our own regime layer
  (M32) and estimator (M35) — is a contribution, and a rarer one than another positive result.
**See:** `REPORT_estimator_ab.md` + `optimizer_estimator_ab.csv`. **Code:**
`portfolio/placebo.py::estimator_ab` / `::estimator_verdicts`. Note the report's verdict logic was
FIXED in the same session: it was assigning directional labels ("shrinkage" / "conditioning
matters") to differences well inside the null, the same failure mode caught in `sensitivity.py`
the day before; it now tests both Δs against the null's dispersion first and says "no measurable
effect" when neither clears. **Data:** 42 full walk-forwards on the 28-sleeve menu + the extended
universe. **Status:** `OOS modern`, paired permutation design, harness-verified.

## M36 — The reconciliation: the 1/N debate has TWO answers, and menu dispersion decides which one applies
**Claim (synthesis, not a new measurement — it is the paper's spine, so it belongs in the
ledger where its supports can be checked):** the twenty-year argument over whether optimization
beats equal weight has stayed open because both camps are right about different opportunity
sets, and the literature has argued it as though it had a single answer.
- **"Optimization wins":** Kritzman-Page-Turkington (2010, *FAJ*, "In Defense of Optimization:
  the Fallacy of 1/N") blame 1/N's apparent edge on short-window sample means;
  Kirby-Ostdiek (2012, *JFQA*) blame the extreme turnover of the strategies DeMiguel tested.
  Both demonstrate wins **on dispersed academic datasets** (industry and factor portfolios).
- **"Optimization does not win":** DeMiguel-Garlappi-Uppal (2009) and its most recent
  replication, Gelmini-Uberti (2024, +20 years incl. GFC and COVID), find no systematic win.
- **What decides it is the MENU, and DeMiguel said so himself** — quoted approvingly by
  Gelmini-Uberti: mean-variance improves relative to 1/N when idiosyncratic volatility is high,
  because the covariance is then further from singular and easier to invert.

**Our contribution is to put the retail factor investor on that axis with a number.** Fixing
the five levers the debate actually turns on — menu dispersion, estimation inputs/window,
turnover, shorting/leverage, and the significance bar — at the position a real long-only
index investor occupies, the answer is "no", and the reason is measured rather than asserted:
**DR² = 1.31 independent bets (M27), long-only factor tilts co-moving at 0.885 (M34), a
near-singular covariance (smallest eigenvalue 3e-7), and min-variance's four sleeves holding
1.28 bets — no more than the whole 28-sleeve menu.** The practical consequence, and the
sentence the paper exists to support: **on this menu the choice of weighting rule cannot help
you** — it moves you 2.7pt of volatility and 0.8pt of return, against 13.9pt and 8.1pt on the
asset-class-extended menu. Effort belongs in selection and in the horizon/preference decision,
not in the optimizer.

**Honesty about novelty, recorded so the paper never oversells:** the MECHANISM is not ours
(DeMiguel stated it; DR² is Choueifaty-Coignard 2008; the inference tools are others'). What is
ours is (a) measuring it on the investable menu a retail factor investor can actually buy,
which nobody had adjudicated with the modern checklist, (b) debunking one published
"significantly and consistently" with the test and costs its authors never applied (Brodie,
M28), and (c) the two placebos against our own signature feature (M32, M35). That is a
solid practitioner-journal contribution, not a new law. **The step that WOULD be novel — the
DR²-vs-optimization-edge curve and its threshold DR²\* — is recorded as paper 2's candidate
headline in TODO, deliberately not claimed here on two data points.**
**See:** `paper/draft.md` §1, §2 ("The debate, and its five levers"), §5.4, and Figures F0/F0b.
**Code:** `optimizer.diversification_ratio` / `menu_diagnostics` (M27); correlation cuts and
contestant-correlation reproducible one-liners (M34). **Data:** the 28-sleeve MSCI menu and its
31-sleeve extension. **Status:** synthesis of measured entries M18/M27/M34 + the cited
literature; every component number carries its own ledger entry and validation status.

## M37 — The value/momentum hedge, measured: real in excess space, gone in the space you can buy
**Claim (and it qualifies a PROJECT PREMISE, not just an outside paper):** Asness, Moskowitz &
Pedersen (2013) report value and momentum long-short returns correlating ≈ **−0.50** within a
market — the academic basis for holding both, and the stated core of this project's own
`factor-diversification-thesis.md` ("the reason to hold Enhanced Value *and* Momentum is not
that both are good, it's that their excess returns hedge each other's regimes"). Measured on our
six regions with both sleeves, 330 months:

| space | Value–Momentum correlation |
|---|---|
| **long-only, as an investor buys them** | **+0.820** |
| excess over the parent index (market beta stripped) | **−0.088** |
| AMP (2013), true long-short | ≈ −0.50 |

**Three findings.** (1) The DIRECTION survives — in excess space the correlation is negative, so
the mechanism is real. (2) The MAGNITUDE does not: we recover about **one fifth** of AMP's −0.50.
Our "excess" (long-only tilt minus parent) is a diluted proxy for a true long-short, and MSCI's
index construction carries turnover/capacity constraints academic factor portfolios do not.
(3) **In the space that can actually be held, the hedge is not merely weakened but reversed:
+0.82.** Regional spread is wide and worth reporting: Europe −0.301 and Japan −0.217 approach
AMP; EM +0.017 and AC Asia +0.069 are indistinguishable from zero.
**⇒ Consequence for the project:** `factor-diversification-thesis.md` overstates its case and
must be corrected — the value/momentum pairing cannot be justified to a retail long-only
investor as a *hedge*. It remains justifiable as two independently documented RETURN PREMIA
(M-series factor evidence), which is exactly the ground the v0.2 paper already stands on after
M34. This is the **third independent instance of the same mechanism**: the long-only wrapper
keeps the parent market's beta and discards most of what makes factor premia diversifying —
alongside M34 (within-region cross-factor correlation 0.885, not Ilmanen-Kizer's ≈0) and the
Quality measurement (beta 0.91, falls in 6/6 regions in the worst decile, cushions only 0.91pt).
Beta dominance is not an incidental caveat in this paper; it is the finding.
**See:** reproducible one-liner on `levels_wide.csv` (per region: corr of the two sleeves, and
corr of each minus its Reference). **Code:** ad-hoc on the cached CSV. **Data:** 6 regions with
both sleeves, common window 1999-01→2026-06. **Status:** descriptive, full-sample — a property
of the investable wrapper, not a backtested strategy claim.

---

## M38 — The headline test has 56% power: the modern race is UNRESOLVED, not settled
**Claim (measured, and it weakens our own headline):** the paper's central "nothing beats 1/N"
rests on `min-variance vs 1/N: p_boot = 0.055` — a *failure to reject*. Failing to reject
licenses "no effect" only if the design could have detected one, and ours largely could not.
On the same Ledoit-Wolf HAC standard error the test itself uses (se = 0.0275/month):

| quantity | value |
|---|---|
| observed gap | **+0.201** annualized Sharpe |
| **power to detect it at α=0.05** | **56.2%** |
| **MDES at 80% power** | **+0.266** annualized Sharpe |
| observed / MDES | 0.755 |

**⇒ Consequence.** Every "nothing beats 1/N" sentence in the paper is downgraded to **"no rule
beats 1/N *resolvably at this sample size*"**. Whether a +0.20 edge exists is a question 210
monthly observations cannot answer either way. This is the same error the paper caught itself
committing in M16/M35 (thresholds declared below the noise floor) — applied, this time, to the
main result rather than the estimator. It also reframes the paper for the better: the race was
never going to settle the question, which is *why* the menu measurement (M18/M39) is the
contribution.
**Corroborating (not new):** the modern winner earns 82% of its return in Quality (M21), the
defensive factor a post-2009 window rewards, and the same rule ranks LAST over 90 years and
beats 1/N in only 25% of shifted-start windows (M2). The modern lead is regime-shaped.
**See:** `inference.sharpe_power`. **Code:** `portfolio/inference.py::sharpe_power`, on the
cached walk-forward returns. **Data:** 210 OOS months, 2009–2026. **Status:** measured,
deterministic (closed-form from the test's own s.e.); tests in `tests/test_optimizer.py`.

---

## M39 — DR² now carries inference, and the menu effect clears what the method effect cannot
**Claim (measured):** DR² was reported as a bare point estimate while every Sharpe comparison in
the study carried a p-value — the paper's actual contribution held to a lower evidentiary
standard than its replications. Circular block bootstrap (B=4999, block 7, months resampled and
the covariance **re-shrunk inside every replicate**, so the variability measured is that of the
whole estimate-then-summarize chain):

| menu | DR² | 95% CI |
|---|---|---|
| 28-sleeve equity, 1/N | **1.310** | **[1.242, 1.399]** |
| + Treasuries/gold/cash (31 sleeves) | **1.430** | — |
| **paired difference** | **+0.120** | **[+0.101, +0.144]**, **p = 0.0002** |

Point estimates reproduce the optimizer's `dr2_equal_weight` exactly (1.310 / 1.430).

**⇒ Consequence, and it is the paper's argument in one line.** Put M38 and M39 side by side:
the **method** effect (+0.20 Sharpe) cannot be resolved at p<0.05 on a design with 56% power,
while the **menu** effect (+0.120 independent bets) is resolved at p=0.0002. At this data scale
the opportunity set is measurable and the weighting rule is not. "Dispersion, not method" stops
being a rhetorical frame and becomes the inferential finding.
**See:** `inference.dr2_bootstrap`. **Code:** `portfolio/inference.py::dr2_bootstrap` (+
`_dr2_equal_weight`, which calls the engine's own `diversification_ratio` and
`estimate_covariance`). **Data:** 329 shared months, 1999-01→2026-06. **Status:** measured;
4 unit tests in `tests/test_optimizer.py` (CI brackets the point estimate, a genuinely
uncorrelated sleeve tests significant, a redundant clone does not).

---

## M40 — CORRECTION: the paper reported rf=0 Sharpes while claiming excess-over-T-bill
**Claim (a correction to the record, found by reading the compiled PDF):** the walk-forward
table and every headline number in the paper are computed with a **zero risk-free rate**, but
§4.2 asserted the opposite — that Sharpe ratios were excess over Treasury bills, with the
headline p moving 0.055→0.067 under that convention. The table and the text were in different
conventions. Verified against the cached walk-forward returns:

| | 1/N | Min-variance | Δ | p_boot |
|---|---|---|---|---|
| cached returns, rf=0, 210 months | **0.830** | **1.031** | +0.201 | **0.0554** |
| Table 1 as printed | 0.83 | 1.03 | +0.20 | 0.055 |

Exact match. The table is rf=0.

**Origin of the error.** The TODO entry from 2026-07-19 recorded the excess-convention check and
declared "paper tables *will* use the excess convention (standard)". The prose was written as if
that switch had happened. It never did.

**The 0.067 is NOT reproducible from the repo as it stands.** Both risk-free series available
(`asset_class_monthly` T-bill proxy and Ken French `rf`) cover only **148 of the 210 OOS
months**, so a full-window excess restatement cannot be computed from cached data. Whatever run
produced 0.067 used a fuller series than what is cached.

**The underlying robustness claim survives, restated honestly.** Isolating the convention on a
COMMON window (the 148 months where rf exists):

| convention, same 148 months | Δ Sharpe | p_boot |
|---|---|---|
| rf = 0 | +0.163 | 0.180 |
| excess over T-bill | +0.151 | 0.209 |

Switching convention moves p by 0.03. What moves it away from 0.055 is the **shorter window**,
not the convention. §4.2 now states this instead of the unverifiable 0.067.
**⇒ Consequence.** Every headline in the paper is rf=0 and now says so. No number in Table 1,
M38 or M39 changes. **Open:** obtaining a risk-free series covering 2009-01→2026-06 would let
the full-window excess restatement be computed for real; until then the paper does not claim it.
**See:** `inference.sharpe_diff_test` on `optimizer_walkforward_returns.csv`. **Status:**
measured and corrected in the LaTeX source.

---

## M41 — The DR² result is not an artefact of nested indices
**Claim (measured, pre-empting the obvious referee objection):** the 28-sleeve menu spans eight
MSCI regions that overlap heavily — ACWI ⊃ World ⊃ {USA, Europe, Japan}, ACWI ⊃ EM, World ex-USA
⊃ {Europe, Japan}. A referee can therefore argue that DR² = 1.31 measures nothing but the fact
that the same stocks were included three or four times over, making the headline a tautology
rather than a finding about factor investing. Tested by dropping every aggregate region:

| menu | sleeves | DR² | 95% CI |
|---|---|---|---|
| full, nested (8 regions) | 28 | **1.311** | [1.242, 1.399] |
| disjoint regions only (USA, Europe, Japan, EM, AC Asia ex-Japan) | 19 | **1.368** | [1.284, 1.471] |

**The objection fails, and fails in the informative direction.** Removing the nested aggregates
moves DR² *up* by 0.057, not down — the intervals overlap almost entirely, so the menu holds
about 1.3 to 1.4 independent bets either way. The within-region cross-factor correlation is
**0.884** on disjoint regions against 0.885 on all eight, i.e. that number never depended on
nesting at all, which is what one would expect since it compares factors *within* a region.
**⇒ Consequence.** The §6 headline survives its most obvious attack, and the paper now says so
in §6 rather than leaving the reader to wonder.
**Correction (2026-11-29, owner):** this entry, and the paper up to v2.0 (SSRN included), said the
four absent combinations (Europe Quality, World Enhanced Value, World ex-USA Momentum and Quality)
"are missing from MSCI's coverage". FALSE: the indices exist; they were not collected when the data
were first assembled for personal research. The further claim that adding them "would push DR²
DOWN" was never measured — withdrawn. The indirect check that replaces it is M65.
**See:** `inference.dr2_bootstrap` on the disjoint column subset. **Data:** 330 months,
1999-01→2026-06. **Status:** measured.

---

# v2.0 — the collaborator's review (2026-10-29)

A portfolio-optimization researcher read the SSRN version and asked for: alphas against a
one-factor (CAPM, the minimum) and a multi-factor model (SMB/HML/WML) on Ken French's GLOBAL
factors; a shorter training window (60–80 months) so the race starts before 2009; measures other
than Sharpe (Sortino, Treynor; later the owner added information and appraisal ratios);
descriptive statistics; a contestant annex; one figure fewer; and NO regional sub-analysis.
Everything below is produced by `scripts/run_v2.py` (code in `src/portfolio_lab/v2/`) into
`outputs/v2.0/` and `paper/v2.0/tables/` (`numbers.json` holds every quoted value). v1 code is
untouched; the v2 120-month baseline reproduces v1's cached OOS returns exactly
(`tests/test_v2.py::test_v2_baseline_reproduces_v1_walkforward`).

## M42 — M40 closed: the "missing" risk-free months were a date-alignment artefact
**Claim (measured):** M40 said the T-bill covers only 148 of the 210 OOS months, so a
full-window excess-return restatement was impossible. False: MSCI levels are stamped on business
month-ends (2009-01-30), Ken French on calendar month-ends (2009-01-31); an exact-date join keeps
only the 148 months where the two coincide. Matched by month PERIOD, rf covers all 210.

| full window, 210 months | rf = 0 (v1) | excess over T-bill (v2) |
|---|---|---|
| min-variance / 1/N Sharpe | 1.031 / 0.830 | **0.935 / 0.745** |
| Δ, p_boot (b=6) | +0.20, 0.055 | **+0.19, 0.065** |
| p by block 3 / 6 / 10 | 0.042 / 0.055 / 0.066 | **0.054 / 0.065 / 0.079** |
| power at observed / MDES | 56% / 0.27 | **52% / 0.27** |
| Friedman χ² / PBO | 46.6 / 33% | **38.4 (p 0.001) / 30%** |

**⇒ Consequence.** v2 uses excess returns throughout. No conclusion changes; the one
borderline cell of M17 (block = 3 crossing 5%) no longer crosses. Two overlays stay
significantly worse (1/N + vol-target p 0.005, dual momentum 0.030). **Rule kept for good:**
every join of MSCI data with any calendar-stamped series goes through `v2.factors.align`
(period match), same as `optimizer.load_returns` already did for the proxies.
**See:** `outputs/v2.0/race_excess_warmup120.csv`, `paper/v2.0/tables/tab_race_excess.tex`.
**Code:** `v2/factors.py::align`, `v2/report.py::race_table`. **Status:** OOS modern, measured.

## M43 — Sortino and Treynor change nothing at the top; Treynor rewards holding bonds
**Claim (measured, 2009–2026, excess, net of costs):** min-variance leads on Sortino (1.49 vs
1/N 1.20, paired block-bootstrap p 0.167) and among equity-only rules on Treynor (14.9% vs 11.9%,
p 0.077). The highest Treynor is the all-weather maximin (16.6%, β 0.40) — the measure crediting
a low beta that comes from holding bonds/gold, not a better portfolio. Only significant
differences: 1/N + vol-target WORSE (Sortino p 0.005, Treynor p 0.014).
**Code:** `v2/risk_adjusted.py::ratio_table`. **See:** `tab_riskadj.tex`. **Status:** OOS modern.

## M44 — THE v2 HEADLINE: min-variance's alpha over 1/N is resolvable once EM exposure is netted out
**Claim (measured):** alpha of (min-variance − 1/N), Ken French global factors, Newey-West (4 lags):

| model | α vs 1/N (%/yr) | p (HAC) | p (pairs block bootstrap) |
|---|---|---|---|
| CAPM (developed mkt) | +2.5 | 0.081 | 0.087 |
| CAPM (MSCI ACWI) | +2.6 | 0.062 | 0.071 |
| Carhart 4F | +2.4 | 0.062 | 0.072 |
| **4F + EM market** | **+2.4** | **0.0015** | **0.0012** |
| FF5 + WML | +1.4 | 0.260 | 0.273 |
| FF5 + WML + EM | +1.5 | 0.049 | 0.047 |

Mechanism: the difference loads +0.27 on developed (t 11.6) and **−0.40 on EM (t −15.0)** — 1/N
holds ~30% in EM/Asia sleeves, min-var ~0 (2009 refit: 84% USA+World Quality). That regional bet
adds little mean and most of the variance; the EM factor removes the variance and the same +2.4%
becomes precise. Robust: t 3.1–3.7 for NW lags 0–12; Holm over 16 contestants → p 0.024; 60/80
warmups → bootstrap p 0.0004/0.0006; pre-2009 alpha same sign (+1.8%, t 1.4, 60 months).
Own RMW (profitability) loading 0.25 (t 3.5) absorbs ~2/5 of it. Own CAPM alpha vs the market
+3.0% (t 2.7) — the low-vol anomaly. Other "wins": Brodie (4F+EM only, p 0.04), all-weather
(4F and 4F+EM, p 0.04/0.03 — bonds/gold equity factors do not price, R² 0.52); none survives a
multiplicity correction. Losers robust: 1/N + vol-target significantly worse under all 6 models;
dual momentum under the 4 multifactor ones.
**⇒ Consequence.** Qualifies M14/M38: "nothing beats 1/N" holds in TOTAL-RISK terms (what a
long-only investor experiences), not in factor-adjusted terms. The resolvable edge is a defensive
quality/low-vol tilt (M21's 82% Quality, now in regression form), not optimizer skill — the menu
thesis (M27/M36/M39) stands. Open: no low-vol (BAB) factor in the model, so part of the residual
+1.5% may be the low-vol premium (TODO).
**Code:** `v2/risk_adjusted.py::alpha_table`, `alpha_block_bootstrap`. **See:**
`tab_alpha_vs_1n.tex`, `tab_loadings.tex`, `outputs/v2.0/alphas_warmup*.csv`. **Status:** OOS
modern + OOS windows (60/80/120 warmups).

## M45 — Information ratio: consistent but small; it penalizes low beta. Fees change nothing
**Claim (measured):** vs 1/N, min-variance's active return +1.2%/yr, tracking error 5.7%, IR 0.22
(HAC p 0.43) — yet ahead of 1/N in 96% / 97% / 100% of rolling 3/5/10-year windows (overlapping;
descriptive). IR's blind spot measured: all-weather IR −0.48 (p 0.04) with a Sharpe level with
1/N — raw-return gaps punish low beta. Appraisal ratio (α/σ_ε) of (min-var − 1/N) under 4F+EM:
0.77, highest. **Fees:** illustrative TERs (`config.V2_TER_BPS`: plain 15 bps, factor 30, +10
EM/Asia; proxies 10–15) on the weights held lower every Sharpe by ~0.02; min-var vs 1/N p 0.065 →
0.070. Equal weight over the 28 sleeves vs a plain ACWI fund (15 bps): IR 0.09 (p 0.72) 2009–26,
0.34 (p 0.14) 2004–26 — factor premia survive fees as point estimates, unresolved.
**Code:** `v2/risk_adjusted.py::information_table`, `v2/fees.py`. **See:** `tab_active.tex`,
`tab_fees.tex`. **Status:** OOS modern; fee levels are assumptions.

## M46 — CORRECTION: v1's Exhibit 1 all-weather row and §7.1 figures were stale
**Claim (measured):** v1 Exhibit 1 was typed by hand. Its all-weather row (CAGR 8.0%, Sharpe 0.93,
p 0.611) did not match the cached run behind the paper (7.8%, 0.91, p_boot 0.691 — Exhibit 2 had
0.691 right); 0.611 is the HAC p against MIN-VARIANCE, a different column. §7.1's "Sharpe 0.95,
−16.7% maxDD, p = 0.70 vs min-variance" came from an earlier run (cached: 0.91, −17.9%,
p 0.62). The placebo's "80 runs" vs Exhibit 6's "40 replicates" is consistent (40 per scrambling
scheme × 2) but unexplained in v1. No conclusion depended on any of these.
**⇒ Consequence.** v2 exhibits are `\input` from generated tables, so they cannot drift; v2
§7.1 says excess Sharpe 0.76, −18%, p 0.48. **Status:** corrected in paper_v2.tex (red/green).

## M47 — Bringing 2008 into the race: the construction verdict holds, the overlay verdict flips
**Claim (measured, same protocol, warmup 120 / 80 / 60 → OOS 2009-01 / 2005-09 / 2004-01,
210 / 250 / 270 months):** min-variance first in all three; vs 1/N p 0.065 / **0.050** / 0.068 (the
80 value on the boundary — read as not resolved); power 52 / 52 / 48% (MDES 0.27 → 0.22, the gap
shrinks too). Shorter training costs structural rules nothing: on the shared 2009+ months
min-var's Sharpe is 0.935 in both the 60 and 120 races. The added months flip the overlays:
1/N + vol-target (p 0.005 → 0.61) and dual momentum (0.030 → 0.60) are no longer significantly
worse; GFC (2007-11→2009-02) cumulative: trend −22%, dual momentum −24%, all-weather −32%,
min-var −45%, 1/N −55%. 2004–2008: min-var Sharpe 0.10 vs 1/N 0.18 (missed the EM rally, MSCI
EM +37%/yr 2004–07). Alphas on the 60 race: nothing on CAPM/4F, min-var under 4F+EM p 0.0004.
**⇒ Consequence.** The v1 limitation "one post-crisis regime" is answered for the
construction-rule verdict; the overlay verdict of v1 §5.1 was a property of a bull-only window.
**Code:** `v2/short_warmup.py` (uses `validation.walk_forward(warmup=...)`), `v2/report.py`.
**See:** `tab_warmup.tex`, `outputs/v2.0/subperiods.csv`. **Status:** OOS windows.

---

## PR-2 — PRE-SPECIFICATION (2026-10-29, committed before the run): the alpha question, settled one way

> **Round-2 caveat (R3):** not a blind test. Round 1 had already shown P-without-BAB
> (α 0.73%, p 0.18) and the beta-neutral result before this commit, so the prediction was close
> to certain. PR-2 blocks further specification search; it is not confirmatory evidence.
> Rule (ii)'s "HAC p" should read "studentized bootstrap p" (round-2 R4).

**Why:** an adversarial review of v2 (round 1) showed M44's headline model (4F + EM) was chosen
after seeing results, and that the alpha it reports needs three things at once — an EM hedge,
crediting the difference's negative net beta (low-beta anomaly), and leaving out RMW. Before
computing anything with new data, the primary model and the decision rule are fixed here.

- **Primary model P:** contestant − 1/N regressed on the MSCI Reference sleeves of the five
  disjoint regions (USA, Europe, Japan, AC Asia ex Japan, EM; excess of the T-bill — the menu's
  own markets, which net out any regional allocation in investable units) + Ken French developed
  SMB, HML, RMW, CMA, WML + AQR global BAB. Newey-West, 4 lags. (`config.V2_PRIMARY_*`)
- **Family-wise inference:** Romano-Wolf step-down (studentized max-|t| circular block bootstrap,
  b = 6, B = 4999) over the 16 contestants under P (primary); over contestants × all models
  (secondary, reported).
- **Decision rule:** "resolvable alpha over 1/N" is claimed only if (i) the Romano-Wolf p < 0.05
  under P on the 120-month expanding race AND (ii) the same sign with HAC p < 0.10 on the rolling
  60-month race. Otherwise the claim is "no alpha beyond the documented premia".
- **Declared prediction:** min-variance's alpha under P is below +1%/yr and not significant
  (the round-1 mechanism: low beta + profitability).
- **Also fixed before the run:** the overlay signal bug and the cash-earns-T-bill convention
  (round-1 F1, F6). Rolling 36/60/80/120-month estimation windows scored 2009-01 → 2026-06.

---

# v2.0 round 2 — after the adversarial review (2026-10-29)

An adversarial reviewer agent (read-only, re-implemented the walk-forward and reproduced the
shipped numbers exactly) returned 12 findings. Verified and acted on below; every number is
generated by `scripts/run_v2.py` into `outputs/v2.0/` and `paper/v2.0/tables/numbers.json`.
Round-1 walk-forward caches are kept in `outputs/v2.0/round1_superseded/`.

## M48 — CORRECTION (v1 bug): the trend overlays sat in cash for their whole warm-up; overlay cash now earns the T-bill
**Claim (verified):** `rules.trend_overlay` compared the level with a not-yet-defined SMA /
trailing return; pandas returns False (not NaN) on a NaN comparison (caveat #14), so both trend
overlays were OUT for months 2–10 (Faber) and 2–12 (dual momentum) of every walk-forward — in
the 120 race, Feb–Oct 2009, while 1/N gained +41%. Also, once v2 measures everything in excess
of the T-bill, overlay cash earning 0 charged them −rf. Fixed: masked comparison, signals seeded
with the base portfolio's causal 12-month pre-sample history (`validation._base_history`), cash
earns the Ken French rf (period-aligned). Regression test
`test_trend_overlay_invested_until_signal_exists_and_cash_earns_rate`.

| 120 race, excess | v1 / round 1 | fixed |
|---|---|---|
| Faber trend Sharpe, p vs 1/N | 0.539, 0.245 | **0.672, 0.692** |
| Dual momentum Sharpe, p | 0.362, **0.030** | **0.428, 0.083** |
| 1/N + vol-target Sharpe, p | 0.599, **0.005** | **0.614, 0.067** |

**The vol-target p is fragile, measured:** same Sharpe (0.614) and gap (−0.131), p = 0.009 if
the first six months are forced to full exposure (v1's `fillna(max_lev)`) vs 0.067 when the
leverage is seeded with 2008's volatility (lev 0.44 in Jan 2009 — what a real investor would
have held). Without the GFC months (60 race) it is p 0.044 again.
**⇒ Consequence.** v1 M30's "dual momentum significantly worse (p 0.034)" was the bug; the
"two overlays significantly worse" headline of v1 §5.1 does not survive a correct
implementation. Nothing is significantly worse than 1/N on Sharpe in the 120 race any more.
**Status:** corrected, OOS modern.

## M49 — PR-2 RESOLVED: no RESOLVABLE alpha over 1/N beyond min-variance's stable exposures (supersedes M44; wording amended after round 2, see M54)
**Claim (pre-registered model P, run after the PR-2 commit):** min-variance − 1/N under P (five
regional MSCI markets + SMB/HML/RMW/CMA/WML + AQR BAB): **α = +0.24%/yr, t 0.33, HAC p 0.75**.
Romano-Wolf over the 16 contestants under P: smallest adjusted p 0.47 (120 expanding) and 0.21
(rolling 60). Decision rule → "no alpha beyond the documented premia". The declared prediction
(< 1%/yr, not significant) held. Stable across spans: 2009–17 +0.03%, 2018–26 +0.19%,
2004–08 (60 race) +0.60%, all p > 0.45. Full family (16 contestants × 11 models): the M44 cell
(4F + EM) has Romano-Wolf p **0.28**; no cell of any model survives.
**Mechanism (round-1 F2, verified):** the raw gap is +1.23%/yr; the 4F+EM "alpha" of +2.4% was
the raw gap plus a credit for the difference's negative net beta (low-beta anomaly) plus an
unpriced RMW exposure, made precise by hedging EM. With (dev − EM) alone α = +0.69% (t 0.61).
**⇒ Consequence.** M44's headline and the v2 draft's abstract/takeaway 2/§5.3/§10 claims of a
"resolvable 2.4% alpha" are withdrawn. ~~What survives: min-variance's edge is fully accounted for
by its regional allocation, low beta and profitability tilt — documented premia, not
construction skill.~~ Over-claimed (round 2, R2) — the null is wide and the regional terms net
to ~0; restated in M54. **Status:** pre-specified after exploratory evidence (round 2, R3),
OOS modern + rolling.

## M50 — Estimation window: rolling 60–120 months cost ~0.02–0.03 Sharpe, 36 months the whole edge (replaces M47's tautology)
**Claim (measured):** round 1's "shorter training costs nothing" was an identity — expanding
windows with aligned refit dates coincide after 2009. The design the collaborator most likely
meant is a ROLLING estimation window (DeMiguel et al.). Scored 2009-01→2026-06:

| min-variance vs 1/N | expanding | roll 120 | roll 80 | roll 60 | roll 36 |
|---|---|---|---|---|---|
| Sharpe (1/N 0.745) | 0.935 | 0.930 | 0.907 | 0.909 | 0.752 |
| p | 0.065 | 0.090 | 0.114 | 0.113 | 0.944 |

Rolling 60 scored from 2004: 0.761 vs 0.605, p 0.088. Expanding races: warmup 80 p 0.0496 (the
only cell below 5%, on the boundary), 60 p 0.068, 36 (from 2002, dot-com tail) p 0.196, power
27–52%. Nested windows are not independent votes. **⇒ Consequence.** "No rule resolvably beats
1/N in total-risk terms" holds in every window; shorter estimation windows weaken, never
strengthen, the leader. The overlay flip of M47 is superseded by M48. **Status:** OOS windows.

## M51 — Certainty equivalent: risk aversion decides the sign, multiplicity removes the significance
**Claim (measured, 120 race, paired block bootstrap):** at γ = 1 (DeMiguel's choice) no rule beats
1/N; the overlays lose (1/N + vol-target −3.6%/yr p 0.009, dual momentum −5.5% p 0.032). At
γ = 10 the low-volatility rules gain: min-variance +3.8% (p 0.014), HRP +0.95% (0.013), ERC
+0.5% (0.020), Brodie +2.4% (0.032), while the worst-quadrant maximin loses −5.3% (0.002). Holm
over the 16 contestants within γ = 10 leaves only that loss. Min-variance's CER gap is positive
at every γ (round-1 F8). **⇒ Consequence.** The "left of the risk-return plane" concern has a
precise answer: whether lower volatility is worth it depends on risk aversion; for a very
risk-averse investor the risk-based rules are better point estimates, not resolvably so.
**Round-2 caveat:** a γ = 10 investor would not hold a fully-invested equity portfolio; with
optimal T-bill mixing the high-γ ranking collapses to the Sharpe ranking. The γ = 10 column
compares portfolios such an investor would not hold. **Status:** OOS modern.

## M52 — CORRECTION of M45's fee reading: region-neutral factor premia are resolved net of fees in index history INCLUDING back-fill; borderline in the live era
**Claim (measured):** M45 tested 1/N against ACWI, which mixes the factor tilts with equal-
weighting the regions (equal-weighted regional Reference sleeves minus ACWI: −1.0%/yr since
2009). The clean test — each region's factor sleeves minus its own Reference, minus the 15 bp
fee gap, pooled — gives **+2.08%/yr (t 3.42) from 2004, +1.67% (t 2.30) from 2009, +1.96%
(t 1.86) in the live-index era from 2015**. **⇒ Consequence.** The factor premia of §3 survive
ETF fees and are resolved except in the post-launch era; M45's "unresolved net of fees" is
withdrawn. **Round-2 caveat (R6):** the 2004+/2009+ windows are mostly MSCI's pre-launch
back-test; the live-era cell (2015+) is t 1.86, p 0.062, and the 15 bp TER gap understates the
trading cost of high-turnover factor ETFs (momentum). **Code:** `v2/fees.py::factor_premium_net`.
**Status:** descriptive premia, back-fill-dependent.

---

# v2.0 round 3 — after the second review (2026-10-29)

## M53 — CORRECTION (v1 bug): returns of contestants skipped at early refits were misdated
**Claim (verified):** `validation.walk_forward` stamped each contestant's concatenated OOS chunks
from the FIRST OOS month. A contestant skipped at early refits (maximins need ≥ 2 quadrants)
had every later return shifted earlier — in the warmup-36 race by 24 months (correlation with
the 60 race on the same dates −0.03 before, **1.00 after**). Fixed: each chunk carries its own
dates. No ledger number cited a skipped contestant (all 120/80/60 runs have every contestant at
every refit; v1's FF-international run re-checked by the reviewer: 26/26).
**Code:** `validation.py` (chunk dates). **Status:** corrected.

## M54 — What min-variance's edge is, restated with its uncertainty (amends M49; round-2 R2, F8, F10)
**Claim (measured, 120 race, min-variance − 1/N):**
- Under P: **α = +0.24%/yr, percentile-t 95% CI [−1.43, +1.77]**, studentized bootstrap p 0.76,
  minimum detectable alpha at 80% power **2.3%/yr** from the bootstrap t* (2.0% on the HAC s.e.,
  ~10% optimistic — round 3) — non-rejection, not "zero" (M38's lesson in the other direction).
- Decomposition of the **+1.23%/yr raw gap** under P: regional terms **net +0.12** (USA +3.47,
  Japan +0.72; EM −1.84, Asia −1.31, Europe −0.91), **RMW +0.66**, **BAB +0.51** (loading 0.07,
  t 1.4), WML −0.38, SMB +0.08, α +0.24. Realised regional returns are not a premium; the
  explained part is profitability + low beta.
- Naive ex-ante tilts (`v2/benchmarks.py`): 1/N over the 6 Quality sleeves (corrected 2026-12-29: six, not seven;
  Europe and World ex USA have none) Sharpe 0.824 (vs 1/N
  p 0.26); min-variance vs it **p 0.17** (0.16 in the 60 race); inverse-variance 0.778, min-var vs
  it p 0.063 (**0.038** in the 60 race); the hindsight USA+World Quality pair 0.957 (min-var vs it
  p 0.63).
- Power, not redundancy, explains the leader's non-significance (round-1 F8): risk-based rules
  collapse onto 1/N (ERC TE 0.9%, HRP 1.7%) because of the menu (DR² 1.31), but min-variance
  departs with a 5.7% tracking error over 17.5 years.
**⇒ Consequence.** Correct wording: *"no resolvable alpha beyond min-variance's stable
profitability, low-beta and regional exposures (α +0.24%/yr, 95% CI ≈ −1.4 to +1.8)"*. Whether
the tilt is "skill" is NOT settled: min-variance is not distinguishable from an ex-ante Quality
tilt, nor that tilt from 1/N. **Status:** OOS modern.

## M55 — The overlays, one consistent reading; and a second crash
**Claim (measured):** 1/N + vol-target: Sharpe vs 1/N p 0.067 (seeded start; 0.009 with v1's
forced full exposure — the reviewer verified the seeded version is what a running overlay would
have held, bit-identical to the 60 race through 2009); without H1-2009 p 0.020, without the GFC
(60 race) p 0.044; live era only (2015+) p 0.018; CER γ = 1 −3.6% (p 0.009); studentized alpha
p 0.049 under P but Romano-Wolf 0.47 over the pre-specified family (16 contestants under P) and
0.76 over the full 16 × 11 family. Reading: **it loses steadily outside crashes, one crash compensates, and nothing survives
multiplicity.** Dual momentum with Antonacci's own T-bill gate: Sharpe 0.467 vs 1/N p 0.12 (the
zero-threshold contestant 0.428, p 0.083). Second crash, dot-com tail (warmup-36 race,
2002-01→2003-03, cumulative): trend −5.6%, vol-target −10.3%, **1/N −14.3%, min-variance −19.1%**,
dual momentum −23.2%; GFC: trend −21%, all-weather −32%, vol-target −39%, min-var −45%, 1/N −55%.
Min-variance's crash protection is not universal — though in that race it was fitted on only 36
months, the setting M50 shows wipes out its edge, so the two are confounded. Live-index era only (2015+): min-var 0.824 vs
1/N 0.681, p 0.25; the hierarchy holds as point estimates. Single-cell alpha p-values are now
studentized-bootstrap (HAC-normal was ~2× anti-conservative with 11 regressors, R4); the only
cells below 5% are min-var/Brodie/all-weather under 4F+EM and vol-target under P/P-QMJ, none
surviving Romano-Wolf (minimum family p 0.28). **For any exhibit:** the warmup-36 race scores the
maximins over 270 months (they start 2004-01) against 294 for the rest — label it; in the
rolling-36 race the unconstrained GMV combination is outside its own domain (η = 28/36: Sharpe
−0.10, maxDD −83%) and the maximins are absent (14 contestants) — footnote it.
**Review status:** the adversarial reviewer's round-3 verdict (2026-10-29): "the research is now
sound enough to rewrite the paper from the ledger"; residual items were wording only, applied
here. **Status:** OOS modern + windows.

---

# v2.0 computation audit (2026-10-30)

Run by `src/portfolio_lab/v2/audit.py` (outputs in `outputs/v2.0/audit/`). Asked by the owner:
"what could a referee criticize, above all in the calculations?" Three of these change what the
paper can say; M56 and M57 are the most serious findings of the project.

## M56 — CORRECTION (v1 bug): the whole regime layer ran on 235 of 330 months
**Claim (verified):** `optimizer._load_states` joined the macro-state labels (calendar month-ends)
onto MSCI returns (business month-ends) by EXACT DATE, the M40/M42 mistake in the place it
mattered most. 95 of 330 months (29%, those ending on a weekend) silently had no regime, in
`_state_mean_returns`, the transition matrix, the outlook, Black-Litterman views, the maximin
objective, the placebo floor, `macro_state.state_performance` / `factor_attribution`,
`scenario` (cones and bootstrap blocks) and the betas of `long_history.msci_factor_prior` /
`market_prior`. Fixed in one helper, `portfolio_lab/dates.py::align_months`; regression test
`test_regime_labels_reach_every_month_of_the_menu`. Now: Reflation 101, Stagflation 82,
Deflationary bust 76, Goldilocks 71 months.
**Not affected:** 1/N, min-variance, ERC, HRP, HERC, Brodie, GMV, momentum (no labels), and the FF
international universe (calendar-stamped, so its pre-registered Δ +0.002/+0.016 reproduces).
**Changes (120 race, excess):** all-weather Sharpe 0.762 → **0.775**, vol 8.7% → **7.3%**, maxDD
−18% → **−17%**; diversified maximin 0.757 → **0.722**; worst-quadrant maximin 0.644 → **0.669**.
Equity stagflation floor +0.31 → **+0.08%/mo**, capped −0.09 (the "+0.31 to +0.02" of the paper was
the bug's). Horizon cones: equity 5y P(loss) ~11% vs all-weather 0.9%; 20y 1.1% vs 0.0%; median
CAGR 9.8% vs 6.4%. β 0.21 (value), 0.26 (momentum). **Consequences downstream:** M3 weakened
(capped beats uncapped by +0.05, p 0.41, and flips without EM: "in every cell, +0.115 to +0.132"
is withdrawn); the live-era statement "all-weather still second" is false (0.61, below 1/N 0.68).
**Status:** corrected. Placebos re-run (M60).

## M57 — THE CENTRAL CLAIM DOES NOT SURVIVE ITS OWN TEST: menu dispersion does not decide
**Claim (measured):** the paper said optimization wins where there is dispersion and loses where
there is not, "the disagreement in the literature concerns the opportunity set". M36 recorded this
as a synthesis on two data points. Same rules (long-only, shrunk covariance, annual refit, 10 bps)
on 12 menus, 1999–2026, and 6 US menus over 1963–2026 (`audit.job_menus`,
`menus_reconciliation.csv`):
- **1999–2026, min-variance's Sharpe gap to 1/N vs DR²: Spearman −0.69 (p 0.014), the WRONG sign.**
  Largest gaps on the most redundant menus (FF 6/25/100 size-value: +0.17 to +0.25, p 0.03–0.04,
  unadjusted, nested); the dispersed industry menus (DR² 1.7–2.0) +0.04 to +0.08, p > 0.57.
- **1963–2026: Spearman +0.89 (p 0.02, n = 6, nested) but the gaps are ~0:** −0.03 to +0.05, every
  p > 0.5. Right sign, no economic size.
- ERC and HRP stay within ±0.05 of 1/N on every equity menu.
**⇒ Consequence.** "The menu decides" / "both sides are right on their own data" / "the cause is
the menu" are withdrawn as findings. We did NOT test the optimization side's engines (shorting,
means), so the reconciliation is unproven rather than refuted. What holds: on no menu and era do
these long-only rules resolvably beat 1/N durably; the recent low-vol edge appears across equity
menus (2009-era), including redundant ones, and is gone over 1963–2026. M36 superseded.
**Status:** measured; menus nested, n small.

## M58 — "Three assets add more than 28 indices" is arithmetically false; the correct version is stronger
**Claim (measured, `dr2_menus.csv`):** DR² at 1/N: 28 sleeves 1.31 (+0.31 over one index); adding
Treasury, gold, cash 1.43 (**+0.12: less**, because 1/N gives them only 3/31 of the weight). The
v1 abstract, takeaway and §6 were wrong. Correct and stronger: **ACWI + Treasury + gold + cash =
2.78 at equal weight; one index + Treasury = 2.01**; at each menu's maximum, 1.46 (28 sleeves) vs
**3.79** (28 + 3). Also: DR² at 1/N ≈ 1/ρ̄ (1.31 vs 1/0.756 = 1.32): it is the mean correlation
restated, and it describes the weights as well as the menu (1.31 → 1.46 at max on the same menu).
**Status:** measured.

## M59 — The "menu effect vs method effect" contrast compared different quantities; performance test added
**Claim (measured, `widen_*.csv`, Sharpe gap to the same baseline, same months):** v1 set a DR² gap
(p 0.0002) against a Sharpe gap (p 0.055) and concluded the menu matters more; a DR² gap is nearly
mechanical. Same yardstick: **2009–2026** ACWI + T + gold 1/N Sharpe 0.96 vs 28-sleeve 1/N 0.75
(+0.22, **p 0.35**), vol 7.2% vs 15.3%, maxDD −16% vs −27%; 28 + T + gold 1/N +0.02 (p 0.07).
**1972–2026 (653 months, 6 FF portfolios + proxies):** 1/N +0.07 (**p 0.017**), ERC +0.19
(**p 0.032**), maxDD −22/−40% vs −54%. **⇒** Widening has a resolved Sharpe gain only at long
horizon, on proxies; over 17 years it is large, unresolved, and clear only in risk. "The only move
with measurable evidence" becomes "the move with the longest evidence". **Status:** measured.

## M60 — Other referee objections, measured
- **One-sided test (`sharpe_romano_wolf`):** min-variance p 0.025 one-sided, 0.065 two-sided, but
  **0.47 family-wise** over 16 contestants; both tails: no rule resolvably better or worse.
- **"Power at the observed gap" (M38's 56%) is a restatement of p** (Hoenig-Heisey 2001). Replaced
  by power against gaps fixed in advance: +0.10 18%, +0.20 56%, +0.30 88%; MDES 0.27.
- **Annual momentum is a straw man:** refit monthly 0.74, quarterly 0.76, annual 0.64 (1/N 0.75);
  none significant. Dual momentum's base is still annual.
- **Nested indices in 1/N:** on the 19 non-overlapping sleeves min-var 0.95 vs 1/N 0.73, p 0.064.
- **90-year race in excess, with p:** HRP 0.56, 1/N 0.56, ERC 0.56, min-var 0.50 (p 0.21). "Falls to
  last" holds as a point estimate only; "HRP and ERC edge 1/N" does not (p 0.53, 0.46).
- **Stale figures corrected:** Treasuries −0.115 → −0.114 and gold −0.007 → **+0.047** against 1/N
  (the old values used an exact-date join); best-worst CAGR spread 10.7 → **9.5** points; contestant
  correlations "0.93–0.998" → 0.78–0.999 among equity rules without overlays.
- **Open, cannot be settled here:** `rules.gmv_combo_weights` re-derives λ* rather than transcribing
  Yuan-Zhou's eq. (29) — must be checked against the published formula before saying "adjudicated
  with that challenger's mathematics". Vol-targeting uses 12 monthly observations, not Moreira-Muir's
  daily realized variance. The estimator double-counts modern months (they are inside the long
  sample) and its gate compares a sample with its own subset.
**Status:** measured.

## M61 — Regime layer re-tested on all 330 months: the negative results stand
**Claim (measured after M56):** placebo, 40 rotations + 40 permutations, 12 cells: best p **0.24**
(was 0.195), real labels below the scrambled mean in 7 of 12; 1/N identical across all runs (leak
check). "The average random flagship had a better floor" is withdrawn: the real all-weather floor
(−0.06%/mo) now beats the scrambled means (−0.10, −0.14), not significantly (p 0.44, 0.41).
Estimator A/B, 20 paired replicates: Δ Sharpe +0.032, +0.031, −0.051, every effect ≤ 1.1 null sd,
helps in 30–65% of replicates; virgin universe unchanged at Δ +0.002/+0.016. The estimator's
real-arm effects are larger than before the fix (+0.005, +0.001, −0.004) and still inside the noise.
**⇒ Consequence.** M32 and M35 stand on correct data. **See:** `outputs/v2.0/audit/placebo_summary.csv`,
`estimator_ab_summary.csv`. **Status:** OOS modern; rf = 0 in the placebo, each rule against itself.

---

# v2.0 final coherence review of data and experiments (2026-11-12)

Independent re-derivations of the inputs and of the stated facts, not of the prose. What was
checked and held: the 28 MSCI series (330 months, no gaps, duplicates or stale values; calendar-
year returns match published figures: ACWI 2008 −42.2%, 2022 −18.4%; USA 2008 −37.6%); 1/N's
excess Sharpe recomputed from raw levels (0.7453, identical to the shipped series to 1e-16); the
race reproduced by a second code path (`audit.simple_race`: min-var +0.190, p 0.065); DR² and the
max-DR solver on known cases; the Treasury construct against an investable 7–10y fund (IEF,
total return, 2002+: correlation 0.989, same mean); §6.1's facts (Quality β 0.912, worst-decile
−7.95% vs −8.87%, 6 of 6; value/momentum excess correlations by region; full-sample min-var 4
sleeves, DR² 1.283, vol floor 13.4% with shrunk covariance, 13.3% with the sample covariance the
frontier figure uses; `audit/paper_facts.json`). Two things did not hold.

## M62 — CORRECTION (data): the gold sleeve was MONTHLY-AVERAGE prices, not month-end
**Claim (verified):** the gold "LBMA mirror" is, from 1960, the World Bank Pink Sheet: monthly
AVERAGE prices (documented by the dataset; confirmed numerically: its calendar-year returns match
average-to-average, e.g. 2008 +1.6% vs +4.3% year-end fixing). Returns of averages are smoothed
and straddle two months. Against the investable gold fund (GLD, month-end, 2004-12→2026-06):

| | monthly averages | month-end fund |
|---|---|---|
| annual volatility | 13.7% | **17.0%** |
| correlation with 1/N equity | 0.06 | **0.24** |
| correlation with the Treasury construct | 0.18 | 0.32 |
| lag-1 autocorrelation | +0.11 | −0.09 |

**Fix:** `ingest/asset_classes.py` now uses GLD's month-end adjusted close (expense ratio added
back, so gross of fees like the index sleeves) from 2004-12; averages remain only before, saved
alone in `gold_monthly_average_returns.csv`. Everything holding the proxies was re-run (9 walk-
forwards, 15 robustness races, the menu tests, placebo, estimator A/B, v1 optimizer/stress/proxy
stages). Pre-correction outputs: `outputs/v2.0/round4_avg_gold/`, `outputs/v2.0/audit/avg_gold/`.

| changed result | averages | corrected |
|---|---|---|
| DR², ACWI + Treasury + gold + cash, at 1/N | 2.78 | **2.40** |
| DR², 28 + 3 at its maximum | 3.79 | **3.53** |
| ACWI + T + gold 1/N vs 28-sleeve 1/N, Sharpe (2009–26) | 0.96 vs 0.75, p 0.35 | **0.77 vs 0.75, p 0.89** |
| its volatility / worst loss | 7.2% / −16% | **8.9% / −17%** (vs 15.3% / −27%) |
| long panel 1972–2026, 1/N with T + gold, ΔSharpe | +0.07, p 0.017 | **+0.065, p 0.028** (quarterly 0.055) |
| long panel, ERC with T + gold, ΔSharpe | +0.19, p 0.032 | **+0.17, p 0.052** (quarterly 0.095) |
| all-weather contestant: Sharpe / vol / maxDD | 0.775 / 7.3% / −17% | **0.677 / 8.5% / −17%** (below 1/N's 0.745) |
| all-weather without EM (LORO) | 1.02, first | **0.84**; min-variance first in 9 of 9 menus |
| Friedman χ² / PBO (17 contestants) | 30.7 / 36% | **29.9 (p 0.019) / 24%** |

**⇒ Consequence.** M58/M59 are restated: widening the menu nearly halves volatility and cuts the
worst loss by a third — robust, immediate — but a higher SHARPE ratio is **not shown** over
2009–2026 and only suggested over 54 years (p 0.03–0.10 depending on rule and horizon; the long
panel still uses averaged gold before 2005, which flatters it). Not affected: every equity-only
result (race, alphas, rolling windows, 10 of 12 menus). Still on averages: the 1972–2004 part of
the long panel, the 1973–74 stress episode (+9.8% all-weather static), early all-weather training
years. A month-end LBMA series from 1968 would settle those (TODO; the two public sources tried
block automated downloads). **Status:** corrected for 2004-12 onward.

## M63 — Coherence corrections to earlier entries
- **M57's rank correlation was carried by two degenerate menus.** −0.69 (p 0.014) over 12 menus
  includes the two with cash, where min-variance collapses into T-bills. **Across the ten equity
  menus it is −0.53 (p 0.12).** The finding stands in its correct form: no positive relation
  between dispersion and the optimizer's edge; "significantly the wrong sign" is withdrawn.
  `menus_spearman.json` now reports both scopes.
- **Bootstrap p-values carry Monte Carlo noise of about ±0.006** (B = 4999). Min-var vs 1/N over
  12 seeds: 120 race 0.052–0.065 (the shipped 0.065 is the top of that range; mean 0.059); 80 race
  0.050–0.062, below 0.05 in 1 of 12 seeds; 60 race 0.068–0.075. No table bolds a p that prints as
  0.050 any more. Read every p near 0.05 as "about 0.06".
- **Era sign-agreement is 14 of 16 cells, not 15** on current data with the 1997–2026 window; **13 of
  16** on the paper's 1999–2026 window (flips: market and size in
  stagflation). Size is not used by the estimator; no downstream effect. Corrects M4.
- **"No overlay beats 1/N on any menu" was never literally true** (min-var + vol-target 0.85 > 1/N
  0.75, in v1 too). True statement, verified on the baseline and all 8 leave-one-out menus: no
  overlay beats its OWN BASE portfolio.
- **Numbers in earlier entries superseded by M48/M56/M62** (current values in `numbers.json`):
  all-weather Treynor 16.6% → 15.3% (β 0.38) and IR −0.48 → −0.53 (M43, M45); worst-quadrant
  maximin CER at γ = 10 −5.3% (p 0.002) → −3.7% (p 0.034), so nothing in M51 survives Holm in
  either direction; GFC all-weather −32% (M55); live-era all-weather 0.57 (M56 said 0.61);
  scenario cones: all-weather 5y P(loss) 1.2%, median 6.5%.
**Status:** recorded; entries above this section are historical where they conflict.

**M61 after M62 (regime layer on corrected gold):** placebo, 40 + 40 replicates: best p 0.24, real
labels below the scrambled mean in 8 of 12 cells, 1/N identical in all 86 runs. Estimator A/B:
Δ Sharpe +0.032, +0.031, −0.027, every effect ≤ 1.1 null sd, helps in 30–65% of replicates. The
negative results on the regime layer stand.

## M64 — Condensing the paper: text-vs-results corrections, and when min-variance's lead arose (2026-11-29)
**Corrections (prose or table formatting that disagreed with the run behind it; all fixed in
`paper/v2.1/`, still present in the v2.0 text):**
- "Every other rule sits at p ≥ 0.17" was false: only those AHEAD of 1/N (laggards reach 0.067).
- Correlation among the twelve equity rules without overlays is 0.78–0.999 on the 2009–2026 race
  (re-derived 2026-12-29; an earlier version of this line said 0.74).
- Min-var alpha over 1/N: the text quoted Newey-West p (0.08 CAPM, 0.06 Carhart) while the table
  showed bootstrap p (0.12, 0.096). Bootstrap is the one to quote.
- `report.tex_alpha_vs_1n` bolded on the Newey-West p while printing the bootstrap p (cells with
  p 0.06–0.09 in bold). Fixed in code; `tab_alpha_vs_1n.tex` regenerated.
- DR² at the ratio-maximizing weights on the 28 sleeves is 1.45, not 1.46. Proxy 1936–2026 min-var
  Sharpe 0.49, not 0.50. All-weather without EM 0.83, not 0.84. Long-menu 1/N gain +0.06, not +0.07;
  quarterly-return p 0.06 and 0.09, not 0.10.
- Appendix said overlay cash earns zero; the code pays the T-bill (M48).
- "Sixteen FRED series feed the regime classifier" is wrong: 16 are downloaded, the classifier uses
  NINE (`config.MACRO_STATE_GROWTH_COMPONENTS` 5 + `_INFLATION_COMPONENTS` 4). Same error in v1.0
  (SSRN). No result changes.
**New reading (60-month-warmup race, scored from 2004):** min-variance trails 1/N in cumulative
wealth until 2014-09 (−20% at worst, 2007-10), peaks 50% ahead (2024-11) and ends 23% ahead
(2026-06). In 2022 its drawdown equals 1/N's (−28% vs −27%); all-weather and 1/N + trend ≈ −13%.
**See:** `paper/v2.1/figures/F_time_path.pdf`, `tables/time_path_facts.json`.
**Code:** `scripts/build_paper_assets.py` (then `paper/v2.1/build_assets.py`) from `outputs/v2.0/wf_returns_warmup60.csv`.
**Validation:** descriptive (one path, no test); tests 23/53/17 pass.

## M65 — Four of the 32 combinations are not in the menu: removing four at random barely moves it (2026-11-29)
**Claim (measured, indirect):** we cannot score the absent four without their data, so the check runs
the other way: drop 4 of the 28 sleeves at random, 500 draws (491 distinct sets).

| | full menu | 95% of draws | min / max |
|---|---|---|---|
| DR² under 1/N | 1.31 | 1.28 – 1.33 | 1.26 / 1.34 |
| 1/N Sharpe (excess) | 0.745 | 0.72 – 0.77 | 0.70 / 0.78 |
| Min-var Sharpe | 0.935 | 0.87 – 0.95 | 0.85 / 0.97 |
| Min-var minus 1/N | +0.19 | +0.12 – +0.22 | +0.10 / +0.25 |
| its p (unadjusted) | 0.065 | 0.04 – 0.16 | 0.035 / 0.25 |

Min-var, ERC and HRP are ahead of 1/N in every draw. **The p-value is the fragile figure:** below
0.05 in **11.6%** of draws (ERC 0%, HRP 0.4%). Family-wise p was not computed per draw.
**⇒ Consequence.** Redundancy and ranking do not depend on the exact menu; "min-var not significant"
is a close call at the single-test level. Removal is a proxy for addition, not the same experiment.
**See:** `outputs/v2.0/audit/drop4.csv`, `drop4_summary.json`; v2.1 §3.
**Code:** `python -m portfolio_lab.v2.audit drop4` (light 4-rule race, `simple_race`; it reproduces
the full-menu 0.93 / 0.75 / p 0.065). **Data:** 28 MSCI sleeves, 1999-01→2026-06.
**Validation:** measured; tests pass.

## M66 — Rewriting the paper for the reader (v2.2): what the claims can carry (2026-12-29)
**No new experiment; the same results, read against each other.** Corrections to how earlier entries
and drafts phrased them:
- **"What you hold matters, how you weight it does not" compared two yardsticks** (volatility for the
  menu, Sharpe for the rules). On the Sharpe ratio the menu change gives +0.03 (p 0.89) and min-variance
  +0.19 (p 0.065). Bills lower volatility as well (6.7%, same Sharpe 0.7725), and T + gold added to the
  28 sleeves at 1/N only reach 14.4%. Supported claim: *the share held outside equities sets the risk; a
  higher Sharpe ratio is not shown.*
- **Min-variance's +1.23%/yr over 1/N, by source** (primary model; M54's regional +0.12 split in two,
  valued at the world index): tilt between regions **+0.90**, RMW +0.66, BAB +0.51, size/value/investment
  +0.08, less equity exposure **−0.78**, WML −0.38, α +0.24. The split depends mildly on the reference
  (tilt +0.82 to +0.93). "Profitability above all" is not what the models show: five regional markets
  alone take the CAPM difference from 2.48 to 0.85 (p 0.29).
- **95% interval of min-variance's Sharpe gap over 1/N: −0.02 to +0.40** (inverts the same studentized
  bootstrap as the p of 0.065).
- 1/N + vol-target's information ratio on 1/N (−0.83, p 0.003) becomes 0.052 after Holm over 16 rules.
- Two unadjusted p < 0.05 not mentioned before: min-variance without Asia ex Japan (0.038) and the
  worst-quadrant maximin with a 60-month rolling window (+0.21, p 0.036; not at 36, 80 or 120 months).
- The maximin rules never use the current regime, so M32/M35/M61 test the value of the LABELS, not timing.
- **The headline p depends mildly on the test version:** block bootstrap 0.054 / **0.065** / 0.079 for blocks
  of 3 / 6 / 10 months; asymptotic Ledoit-Wolf 0.045 (t 2.0009). Bonferroni over 16 leaves none below 0.05.
- **436 Sharpe comparisons with 1/N** (main race + variants + 1936 and international samples; 354 distinct):
  6 below 0.05, three gains and three losses, about 22 expected by chance. A description, not a test: they
  overlap, and the 54 of the menu exhibit (8 below 0.05, all gains) are apart.
- Sleeve correlations, one definition for both: two styles of the same region 0.885, same style in two
  regions 0.786 (0.769 if the plain index is left out). The most correlated pairs are World and ACWI in the
  same style (0.997), so "the most correlated pairs are different factors in one region" was false.
- Redundancy (M57): on the 1963 menus all three rules have the predicted sign (+0.89, +0.83, +0.77);
  verdict is "no clear evidence", not "refuted".
**See:** `outputs/v2.0/audit/paper_facts.json`, `alphas_exp120.csv`, `audit/widen_modern.csv`,
`audit/race_loro_AC_Asia_ex_Japan.csv`, `race_excess_roll60_w120.csv`.
**Code:** `scripts/build_paper_assets.py` (`facts`, `fig_decomposition`). **Data:** 28 MSCI sleeves,
2009-01→2026-06. **Validation:** recomputed independently by hand and by a referee pass (621 exhibit
cells against the result files, no mismatch); tests 23/53/17 pass.
