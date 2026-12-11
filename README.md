# BB Lab · Busy Beaver Laboratory (BB_LAB)

A Windows desktop laboratory for finding, verifying and visualizing
Turing machines in the **Busy Beaver** problem (n states, 2 symbols).
Exhaustive search over the canonical TNF tree, hunting for random
machines on a JIT core, step-by-step replay with a floating player,
a "position × time" carpet with zoom down to individual head zigzags,
PNG export and GIF/MP4 animations, plus analysis of "undecided"
machines (holdouts) from [bbchallenge.org](https://bbchallenge.org).

![Machine inspector: the BB(4) champion plays on the tape, a live BB(5) carpet grows in the center, dock on the right](screenshots/en_01_inspector.png)

> **Busy beaver** — a Turing machine with n states that runs longer
> (or writes more ones) than any other machine before halting. It is
> one of mathematics' most famous unknown values: the BB(5) record was
> proven only in 2024, and BB(6) is an open problem. In this lab
> everything is computed on your own machine, and every result can be
> watched live: the tape, the state graph and the carpet grow in real
> time.

## How the interface is organized (v6)

A "result and visuals first, details on demand" layout:

* **the carpet is the center of the screen (~72% of the area)**: on
  startup it directly grows a live BB(5) champion carpet
  (47,176,870 steps; numba required — without it the app honestly
  auto-runs BB(4));
* **toolbar**: two modes — "1 · Machine Inspector" and
  "2 · Search & Records", a one-click preset selector and the "?"
  button — a four-hint guided tour overlaid on the interface;
* **dock on the right** (width adjustable by dragging) with
  collapsible sections: MACHINE (tape, chips, rule grid, TNF, replay) /
  STATE GRAPH (live automaton diagram, the active arc flashes) /
  ★ FAVORITES / SEARCH & RECORDS (enumeration, hunt, holdouts) /
  RENDER & EXPORT;
* **style bar above the carpet**: theme ("Neon"/"Paper"), visit-count
  heatmap, "zoom director" (freezing the final frame for video);
* **floating replay player**: |< < ▶ > >|, ×N speed, step sound ♪;
* **HUD right on the carpet**: hover the mouse — "Step · Cell ·
  State — writes 1, shifts →, goes to D"; at zoom >2× a minimap
  navigator appears;
* **single status line at the bottom**: progress, speed, "Stop" and a
  drawer (Log / Results / Holdouts / Speed) that takes no space while
  closed.

## Features

| Mode | What it does |
| --- | --- |
| **Exhaustive BB(n) search** | Canonical lazy TNF tree (bbchallenge-compatible): BB(2)=15, BB(3)=1379, BB(4)=183,983 halt — counters match the canon exactly |
| **BB(5)/BB(6) records** | Exact run of the BB(5) champion: HALT 47,176,870 steps / 4,098 ones; honest estimate of the Kropitz BB(6) machine (~10↑↑15 via L2/L3 compression) |
| **Random machine hunt** | numba JIT batch core with proving detectors of exact and shift (translated) cycles — hundreds of thousands of machines per second, up to 5 million per run; ones champions + top-10 "candidates"; engines auto / numba JIT / python, the seed pins the sample |
| **Machine replay** | Step-by-step tape animation with a player, 1–100 steps/frame speeds, step sound and active-transition highlighting; supports partial TNF tables (`---`) |
| **Carpet render** | Step-by-step and symbolic (L1/L2 macro-steps) modes, wheel zoom down to head zigzags, heatmap, color by state A–F, PNG export with machine metadata, **GIF/MP4 animation**: the carpet grows over time, then a smooth "video zoom" into the most active head region |
| **bbchallenge holdouts** | Batch analysis of "undecided" machines: presets (Antihydra and other BB(6) cryptids, top BB(6) machines, lab benchmarks), loading lists from a file, verdicts + "interestingness" metrics, CSV export, double click — replay the machine |
| **TNF import/export** | The `1RB0LC_…` format (Z = halt, `---` = undefined transition): validation, state canonization, exchange with the bbchallenge database |
| **Favorites** | The ★ button saves machines to `favorites.tnf` next to the program; favorites live in the dock and in the preset menu |

Also: dark "Neon" and light "Paper" themes (switchable on the fly; the
light carpet is ready for direct export into papers), record cards
("LONGEST RUN", "MOST PATTERNED", "DENSEST"), pattern-complexity
stars, a live speed chart, an event log with copy/save, background JIT
warm-up, stopping any computation via the "Stop" button, and a
bilingual interface (English by default via `BB_LAB_LANG`; Russian is
the built-in alternative).

<table>
  <tr>
    <td><img src="screenshots/en_02_enum_progress.png" alt="BB(4) enumeration at 678,115 machines/s, speed chart"/><br><sub>BB(4) enumeration on the JIT core — 678,115 machines/s, the SPEED tab</sub></td>
    <td><img src="screenshots/en_05_symbolic_carpet.png" alt="Symbolic carpet of the BB(5) champion"/><br><sub>The symbolic carpet of the BB(5) champion: the whole 47,176,870-step run compressed into one picture (L1/L2 macro-steps)</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/en_04_holdouts.png" alt="bbchallenge holdouts"/><br><sub>bbchallenge holdouts: BB(6) cryptids, verdicts, CSV export</sub></td>
    <td><img src="screenshots/en_07_paper_theme.png" alt="Light Paper theme"/><br><sub>The light "Paper" theme: BB(4) champion carpet, state graph</sub></td>
  </tr>
</table>

![BB(5) champion carpet, 60,000 steps](bb5_carpet_60k.png)

## Quick start (Windows)

```bat
:: 1. Python 3.10+ and packages (numba works under regular CPython,
::    not the free-threaded *t build — the launcher finds a suitable one)
py -3.13 -m pip install numba "numpy<2.6" pillow

:: 2. Double click run_gui_jit.bat  (or:)
py -3.13 BB_LAB_GUI.py
```

`run_gui_jit.bat` walks over the installed Python builds and starts the
program under the one where numba actually imports. `check_env.bat` is
a diagnostic: which builds have a working numba.

The canvas opens immediately: a live BB(5) demo carpet grows while the
BB(4) champion already plays on the tape in the dock. The "?" button
in the toolbar launches a short guided tour. The LOG tab (the drawer at
the bottom) shows which interpreter runs the program and whether JIT
warm-up finished. Newcomers get a detailed user guide —
[docs/User_Guide.md](docs/User_Guide.md) (the Russian edition lives in
the companion package); the short cheat sheet is
[README.txt](README.txt).

## Installing from sources

```bash
pip install -r requirements.txt
python BB_LAB_GUI.py
```

The core dependencies: Python standard library only (tkinter).
Optional accelerators plug in automatically when the files sit nearby:

| Module / package | Provides | Without it |
| --- | --- | --- |
| `BB_LAB_FAST.py` | carpet render, animations, symbolic carpet, heatmap, "interestingness", TNF I/O, numba enumeration, fast hunt filter, holdout analysis | everything else still works |
| `numba` | JIT for render/enumeration/hunt | numpy engine (slower) |
| `pillow` | PNG/GIF export | no carpet visualization |
| `imageio` + `imageio-ffmpeg` | MP4 export | GIF stays available |

## Hotkeys and environment variables

| Key | Action |
| --- | --- |
| `Space` | pause / resume the replay |
| `←` / `→` | one step back / forward |
| `1`–`5` | player speed (×1, ×2, ×5, ×20, ×100) |
| `R` | reset the carpet view (double click also works) |
| `F` | "Zen" mode — carpet only, all panels hidden |
| `Esc` | leave "Zen" / close the guided tour |

Hotkeys are not intercepted while you type in an input field.

| Environment variable | Value |
| --- | --- |
| `BB_LAB_LANG=ru` | Russian interface (English is the default in this package's builds; the program itself defaults to Russian) |
| `BB_LAB_THEME=paper` | start in the light "Paper" theme (default "Neon") |

## Self-checks and reference numbers

```bash
python BB_LAB_FIXED.py selftest --skip-bb4   # fast core self-test
python BB_LAB_FIXED.py selftest              # + exhaustive BB(4) search
python BB_LAB_FAST.py --skip-enum4           # accelerations self-test R1–R7
python BB_LAB_FAST.py                        # + exhaustive BB(4) search
```

The core also has a console mode: `demo`, `bb4`, `enum`, `hunt`, `sim`
(`python BB_LAB_FIXED.py demo` — the BB(5)/BB(6) champions with result
cards).

Canonical reference numbers (match wiki.bbchallenge.org):

- enumeration BB(2): **15** halt; BB(3): **1379**; BB(4): **183,983**
  halt; champion `1RB1LB_1LA0LC_1RZ1LD_1RD0RA` — 107 steps / 13 ones;
- BB(5) records: HALT **47,176,870** steps / **4098** ones
  (`1RB1LC_1RC1RB_1RD0LE_1LA1LD_1RZ0LA`, proven by the bbchallenge
  project in 2024);
- BB(6) — open problem; the current mxdys (2025) record
  `1RB1RA_1RC1RZ_1LD0RF_1RA0LE_0LD1RC_1RA0RE` exceeds 10↑↑10↑↑10↑↑8
  steps, the Kropitz machine `1RB0LD_1RC0RF_1LC1LA_0LE1RZ_1LF0RB_0RC0RE`
  exceeds 10↑↑15.6;
- the BB(4) hunt with a fixed seed reproduces machine by machine:
  30,000 machines, threshold 1500, seed 7 → halt 13,072 · exact cycles
  1,139 · shift cycles 5,842 (verified by the `BB_LAB_FAST.py` self-test).

## bbchallenge holdouts

The "Holdouts" mode ships with machine presets from
[wiki.bbchallenge.org/wiki/BB(6)](https://wiki.bbchallenge.org/wiki/BB(6)):

- **cryptids** (the halting question reduces to Collatz-like problems):
  Antihydra `1RB1RA_0LC1LE_1LD1LC_1LA0LB_1LF1RE_---0RA`, "Space Needle",
  Lucy's Moonlight and others — partial tables, `---` transitions are
  honestly marked as undefined;
- **top BB(6) machines** — record holders running in tetration scale
  (10↑↑k);
- **lab benchmarks** — the BB(4)/BB(5) champions, Kropitz BB(6),
  the L0-detector counterexample.

Each machine is analyzed by the JIT core (a step-by-step run up to the
step budget; for full tables also the symbolic simulator with proving
CYCLE / CYCLE_TRANSLATED detectors), then ranked by "interestingness"
(carpet entropy, L2/L3 jumps, head reversals, tape span). Results are
exported to CSV; double click sends a machine to the replay.

## Performance

| Task | Speed (reference) |
| --- | --- |
| BB(4) enumeration, threshold 200 | ~700,000 machines/s (numba JIT) |
| BB(5) hunt, threshold 2000 steps | ~100,000–200,000 machines/s → 1 million machines in 6–12 s |
| 200,000-step carpet render | < 1 s (after JIT warm-up) |
| 150-frame animation + video zoom | 2–5 s (GIF) |

Exact numbers depend on the CPU; the bundled self-tests reproduce the
reference counters.

## Repository layout

```
BB_LAB_GUI.py     interface (v6: carpet in the center, dock, player, themes)
BB_LAB_FIXED.py   core: symbolic L1/L2/L3 simulator, TNF enumeration,
                  hunt, console CLI (demo/bb4/enum/hunt/sim)
BB_LAB_FAST.py    accelerations: JIT kernels (_sim_kernel, _enum_kernel,
                  _hunt_batch_kernel), render/animations, holdout_metrics,
                  TNF canonization, R1–R7 self-test
run_gui_jit.bat   double-click launcher (finds the numba-ready build)
run_gui.bat       fallback launcher
check_env.bat     numba/numpy/pillow environment diagnostics
numba_probe.py    the same diagnostics for one build
build_exe.bat     exe build via PyInstaller
BB_LAB.spec       PyInstaller specification
README.txt        short user cheat sheet
requirements.txt  dependencies
docs/             user guide (md with pictures)
screenshots/      interface snapshots
favorites.tnf     created by the program: your favorite machines (not in repo)
```

## Documentation

- **[docs/User_Guide.md](docs/User_Guide.md)** — a detailed
  illustrated guide "from zero": what a busy beaver is, how to read
  the carpet, what the HALT / CYCLE / LIMIT / Candidate verdicts mean,
  a 15-minute lesson. Note: the `.pdf`/`.docx` editions and the
  extended Russian-language documentation live in the companion
  (Russian) package.
- [README.txt](README.txt) — short cheat sheet and recipes for fixing
  a broken environment (numba/numpy/pillow across Python builds).

## Development

- [CONTRIBUTING.md](CONTRIBUTING.md) — how to set up the environment,
  which self-tests a PR must pass, code and localization conventions;
- GitHub Actions (`selftest.yml`) runs the core and acceleration
  self-tests on Ubuntu and Windows (Python 3.12/3.13) on every push;
- [SECURITY.md](SECURITY.md) — how to report a vulnerability;
- [CHANGELOG.md](CHANGELOG.md) — version history.

## Links

- [bbchallenge.org](https://bbchallenge.org) — the distributed project
  proving BB(5)/BB(6), the TNF machine database;
- [wiki.bbchallenge.org](https://wiki.bbchallenge.org) — TNF notation,
  cryptids, holdouts, current BB(6) records;
- Pascal Michel, "The Busy Beaver Competition: a historical survey" —
  the history of records.

## License

MIT — see [LICENSE](LICENSE).
