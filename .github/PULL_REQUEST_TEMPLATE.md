# What and why

<!-- Briefly: what this PR does and which problem it solves.
     Issue link: Fixes #NN -->

## Change type

- [ ] computational core fix (verdicts, cycle detectors, TNF)
- [ ] acceleration / numba kernel (BB_LAB_FAST.py)
- [ ] interface (BB_LAB_GUI.py)
- [ ] documentation
- [ ] infrastructure (CI, exe build, launchers)

## Self-tests

Check what you actually ran locally (commands — in CONTRIBUTING.md):

- [ ] `python BB_LAB_FIXED.py selftest --skip-bb4` — passed
- [ ] `python BB_LAB_FAST.py --skip-enum4` — passed
- [ ] full BB(4) enumeration = **183,983** halt (core changes only)
- [ ] hunt seed 7 (30,000 machines, threshold 1500):
      halt 13,072 · exact cycles 1,139 · shift cycles 5,842
      (hunt/detector changes only)

If the canonical numbers changed **intentionally** — explain why;
this is the most important part of the review.

## Misc

- [ ] `CHANGELOG.md` updated
- [ ] with interface changes — README and/or the user guide updated,
      screenshots stored in `screenshots/`
- [ ] new UI strings wrapped in `T("russian", "english")`
- [ ] numba code: no objects/strings/dicts inside `@njit`; cache `cache=True`
- [ ] `.gitignore` respected (no `favorites.tnf`, `__pycache__`, `*.nbi`, `*.nbc`)
