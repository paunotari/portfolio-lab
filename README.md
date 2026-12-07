# portfolio_lab

Code, data pipeline and findings ledger behind the paper *Naive Diversification and the Opportunity
Set: Long-Only Equity Factor Indices* (Pau Notari Martí; SSRN:
[ssrn.com/abstract=7378879](https://ssrn.com/abstract=7378879)). The paper tests seventeen weighting
rules against equal weighting (1/N) on twenty-eight long-only MSCI regional factor indices, out of
sample and net of costs, with a significance test for every ranking claim.

The same code base is the empirical foundation for a broader goal, a macro-aware portfolio planner
for individual investors: see [info/vision.md](info/vision.md).

## Quick start

```bash
pip install -r requirements.txt     # installs the package (editable) + its deps
cp .env.example .env                 # optional: add a FRED_API_KEY for macro data
python scripts/run_pipeline.py      # processed data, analytics, optimizer, dashboard
python tests/test_pipeline.py       # data-integrity checks
python tests/test_optimizer.py      # optimizer-stack unit tests
python tests/test_v2.py             # unit tests of the paper's experiments
open outputs/dashboard.html         # 8 tabs: Performance, Factor vs Reference, Regimes, Correlations,
                                    # Macro, Macro State, Diversification, Optimizer
```

Without a FRED key the macro steps fall back to the keyless endpoint; skip them entirely with
`python scripts/run_pipeline.py --no-macro` (this also skips the macro-link study, the 4-quadrant
macro-state classifier and the scenario simulation, which depend on FRED data).

## Reproducing the paper

```bash
python scripts/run_pipeline.py                 # processed data and the walk-forward inputs
python -m portfolio_lab.v2.audit <job>         # audit jobs (facts, dr2, menus, widen, worked, ...)
python scripts/run_v2.py                       # the paper's experiments -> outputs/v2.0/
python scripts/build_paper_assets.py           # the paper's exhibits (tables and figures)
```

Run from the repository root with `src/` on the path (`export PYTHONPATH=src`) for the `-m` form.
Every load-bearing number, with the code and data that produce it and its validation status, is in
the critical-findings ledger, [info/MILESTONES.md](info/MILESTONES.md). The August 2026 SSRN
version of the paper is frozen in `paper/v1.0/` (git tag `v1.0-ssrn`); later drafts are not part
of the repository.

## Where things are

- **How the code works, module map, caveats:** [info/CLAUDE.md](info/CLAUDE.md)
- **Findings ledger:** [info/MILESTONES.md](info/MILESTONES.md); synthesis: [info/THESIS.md](info/THESIS.md)
- **The regime-gated estimator:** [info/estimator.md](info/estimator.md)
- **Literature notes:** [info/literature.md](info/literature.md) and `info/literature/`
- **Code:** `src/portfolio_lab/` (`ingest` → `analytics` / `portfolio` / `v2` → `dashboard`)
- **Generated output:** `data/processed/` and `outputs/` (regenerable; not committed)

## Data

Three of the four sources are public and free, and the pipeline fetches them at run time:
**FRED** (macro indicators), the **Ken French data library** (research factors) and gold prices
(an LBMA mirror and a gold fund's month-end prices). The frozen Ken French snapshot behind the
pre-registered confirmatory test is the one data file committed here, so that run reproduces exactly.

The fourth is not. **MSCI index levels and factsheets are licensed and are deliberately not
committed here**; redistributing them is not ours to do. Everything else, including all the code
and the findings ledger, is present, so the pipeline runs end to end once you supply your own copies:

```
data/raw/msci_indexes/<REGION>/*.xlsx   # monthly net-USD index levels
data/raw/msci_indexes/<REGION>/*.pdf    # factsheets, for look-through weights
```

`<REGION>` is one of ACWI, World, World_ex_USA, USA, EM, Europe, AC_Asia_ex_Japan, Japan, and
`data/index_registry.csv` lists exactly which index each file should be. Without them the
macro, long-history and Fama-French stages still run; the MSCI stages do not.

## Coverage

28 monthly return series, net USD: 8 regions × 4 styles (Reference, Momentum, Enhanced Value,
Quality), four combinations not collected. Common window 1998-12-31 to 2026-06-30 (330 months).
Factsheet sector, country and top-10 weights as of 2026-06-30.

> Note: returns and weights label EM differently: **join on `region`+`factor_type`, not
> `index_name`**. Details in [info/CLAUDE.md](info/CLAUDE.md) §7.
