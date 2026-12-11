# Contributing

Thanks for your interest in the lab! Below is the minimal set of rules
that keeps contributions fast and safe for the computational core.

## Development environment

```bash
# Python 3.10+ (tested on 3.12–3.13; numba works under regular CPython,
# not the free-threaded *t build)
py -3.13 -m pip install -r requirements.txt

# run the GUI
python BB_LAB_GUI.py
```

For the exe build: `build_exe.bat` (PyInstaller, `BB_LAB.spec`).

## Before proposing changes — run the self-tests

Any PR touching `BB_LAB_FIXED.py` or `BB_LAB_FAST.py` must preserve
the canonical reference numbers:

```bash
python BB_LAB_FIXED.py selftest --skip-bb4   # fast
python BB_LAB_FAST.py --skip-enum4           # accelerations R1–R7
```

Full runs (without `--skip-bb4` / `--skip-enum4`) — once at the end of
your work: the BB(4) enumeration must produce exactly **183,983**
halt machines, the champion `1RB1LB_1LA0LC_1RZ1LD_1RD0RA` — 107 steps
/ 13 ones; the hunt (30,000 machines, threshold 1500, seed 7) —
13,072 halt · 1,139 exact cycles · 5,842 shift cycles. If your change
alters these numbers **honestly** (you fixed a real detector/canonization
bug) — describe it in the PR: a deviation from the bbchallenge canon
almost always means a regression.

## What CI checks

GitHub Actions (`.github/workflows/selftest.yml`) runs `py_compile` of
both cores and the GUI, the fast core self-test and the accelerations
self-test on Ubuntu and Windows (Python 3.12/3.13) on every push. A
green CI is necessary but not sufficient: for algorithm changes run
the full self-tests locally as well.

## Code conventions

- **One file — one layer.** `BB_LAB_FIXED.py` is pure math (no tkinter),
  `BB_LAB_FAST.py` holds the numba/numpy/PIL accelerations,
  `BB_LAB_GUI.py` is the interface. The engine must never drag the GUI
  along.
- **Numba kernels** follow the existing `_sim_kernel`, `_enum_kernel`,
  `_hunt_batch_kernel` style: only numpy arrays and scalars inside
  `@njit` functions (no objects, dicts or strings inside JIT code);
  compile with `cache=True` — the `*.nbi/*.nbc` cache files never enter
  git (see `.gitignore`).
- **Threads.** All computation runs in background threads (JobRunner);
  Tk variables are read in the main thread only. Long jobs must react
  to the "Stop" button.
- **Localization.** Every UI string goes through `T("russian",
  "english")`; both branches are mandatory. Never leave text outside
  `T()`.
- **Naming and style.** Keep the existing module style: snake_case,
  docstrings in Russian for public functions, short comments where the
  "why" matters rather than the "what".
- **Documentation screenshots** must be taken on a system with correct
  fonts (Tk without Xft in Linux sandboxes breaks non-ASCII text) and
  stored in `screenshots/` with the `gui_v…` / `en_…` prefix.

## Bug reports

The template lives in `.github/ISSUE_TEMPLATE/bug_report.md`. The key
items:
1. LOG tab → "Save .txt" — attach the whole file (it already contains
   the Python version and the error text).
2. The machine in TNF notation (`1RB0LC_…`) and the failing mode.
3. Expected vs actual ("BB(3) enumeration gave 1378 halt").

Core-calculation bugs (verdicts, counters, cycle detectors) are
priority №1: attach the machine table and the `selftest` output.

## Pull requests

- One PR — one topic; in the description state what, why and which
  self-tests were run;
- do not touch `favorites.tnf`, `__pycache__/`, the numba cache
  (`*.nbi`, `*.nbc`) — git ignores them;
- update `CHANGELOG.md` (the Unreleased/version section) and, if the
  interface behavior changed, the README and the user guide.

## Ideas, not code

Also welcome: open an issue with the "feature request" template —
the detailed form is in
`.github/ISSUE_TEMPLATE/feature_request.md`. Suggestions about
"interestingness" metrics and missing BB(6) cryptids for the holdout
presets are especially valuable.
