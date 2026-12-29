# Project instructions (auto-loaded every session)

This file is read automatically by Claude Code at the start of every session in this repo.
It exists to make the workflow below happen **without the user having to ask each time.**

For what the code does and how it's structured, read **[info/CLAUDE.md](info/CLAUDE.md)** first
(architecture, module map, data flow, caveats). Also see **[info/vision.md](info/vision.md)**
(product roadmap) and **[info/TODO.md](info/TODO.md)** (task backlog).

## Standing workflow — do this on every change, without being asked

1. **Keep `info/CLAUDE.md` current.** If a change adds/renames/moves a module, changes the data
   flow, adds a config constant, or introduces a new caveat/gotcha — update the relevant section
   of `info/CLAUDE.md` in the same turn you make the change, not as an afterthought later.

2. **Keep `info/MILESTONES.md` current.** When a critical finding is MEASURED (a rule wins or
   loses a race, a claim gains or loses a validation level, a number that changes what we'd
   recommend), record it there in the same turn — claim, numbers, where to see it, what code
   produces it, from what data, validation status. If a regeneration contradicts an entry,
   correct the entry.

3. **Keep `info/TODO.md` current.**
   - If you notice a needed follow-up while working (a gap, a rough edge, a deferred piece),
     add it as a checklist item in the right section — don't just mention it in chat and drop it.
   - When a TODO item is completed, mark it `[x]` or remove it (whichever keeps the file
     readable) in the same turn you finish the work.

4. **Commit and push automatically once a change is implemented and verified working** — i.e.
   after the relevant tests pass (`python tests/test_pipeline.py`,
   `python tests/test_optimizer.py` and `python tests/test_v2.py`) and, if applicable, the pipeline runs clean
   (`python scripts/run_pipeline.py`). Do not ask for permission to commit/push
   for routine work in this repo — that confirmation is pre-authorized here. Write a descriptive
   commit message (what changed and why, not just "update"). Push to `main` (this repo's
   established workflow — solo owner, no branch/PR process yet).
   - Exception: still ask first for anything destructive or irreversible beyond a normal commit
     (force-push, history rewrite, deleting data, etc.) — this pre-authorization covers ordinary
     commit + push only.
   - **The paper drafts are never pushed.** `paper/v2.0/`, `paper/v2.1/` and `paper/v2.2/` are
     gitignored and untracked (owner decision, 2026-11-30): they live only on the owner's disk, and on 2026-12-07
     they were purged from the whole git history (the GitHub repo was recreated). Never
     `git add -f` them. `paper/v1.0/` (SSRN) stays tracked.

## Quick reference
```bash
python scripts/run_pipeline.py      # rebuild processed data, analytics, optimizer, dashboard
python tests/test_pipeline.py       # data-integrity checks — must pass before committing
python tests/test_optimizer.py      # optimizer-stack unit tests — must pass before committing
python tests/test_v2.py             # v2.0 unit tests — must pass before committing
python scripts/run_v2.py            # v2.0 experiments (collaborator review) -> outputs/v2.0, paper/v2.0/tables
python paper/v2.0/build_v2_tex.py   # regenerate paper_v2.tex (v1 text + marked changes)
python3 scripts/build_paper_assets.py  # every table + figure of the current paper (v2.2)
```
The interpreter is the system `python3` (the `.venv` has no packages). The paper lives in
`paper/v1.0/` (frozen SSRN version), `paper/v2.0/` (colour-coded diff against v1), `paper/v2.1/`
(condensed, superseded) and `paper/v2.2/` (CURRENT: reader-first restructuring; edit `paper_v2_2.tex`
by hand); v2.0, v2.1 and v2.2 are local-only (gitignored, see step 4). The owner compiles
the LaTeX — write the `.tex`, do not deliver PDFs.
