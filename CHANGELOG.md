# Changelog

Format — [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow the BB_LAB_GUI.py interface version (the core is
tagged separately).

## [6.0] — 2026-12-10

New "carpet in the center of the screen" layout, bilingual UI and an
extensive community scaffolding for the laboratory.

### Added
- Two toolbar modes: "1 · Machine Inspector" and "2 · Search & Records";
  the "?" button launches an interactive guided tour (4 overlays).
- Live state graph in the dock: the active arc flashes as the
  transition executes.
- Favorites: the ★ button saves machines to `favorites.tnf`; the list
  is available in the dock and in the preset menu.
- Floating replay player: |< < ▶ > >|, ×1…×100 speeds, step sound ♪;
  hotkeys: Space — pause, ←/→ — step, 1–5 — speed, R — reset view,
  F — "Zen" mode, Esc — exit.
- Symbolic carpet (L1/L2 macro-steps) — "the machine's biography on a
  single screen".
- Visit-count heatmap and the "zoom director" (freezing the final
  video frame) in the style bar.
- "Neon" and "Paper" themes with on-the-fly switching; the light theme
  is prepared for direct export of illustrations into papers.
- Record cards on the RESULTS tab ("LONGEST RUN", "MOST PATTERNED",
  "DENSEST") and sort modes for the top-10 table.
- SPEED tab in the drawer: a live speed chart of the running job.
- bbchallenge holdout presets (BB(6) cryptids, top machines,
  benchmarks) with loading lists from a file and CSV export.
- Bilingual interface: Russian by default, `BB_LAB_LANG=en` — English;
  `BB_LAB_THEME=paper` starts in the light theme.
- `run_gui_jit.bat` launcher: finds the Python build where numba
  actually imports; `check_env.bat` and `numba_probe.py` diagnostics.
- User guide v6 (docx / pdf / md with pictures).
- GitHub package: README, CONTRIBUTING, CHANGELOG, Issue/PR templates,
  CI self-test (Ubuntu/Windows, Python 3.12/3.13).

### Changed
- The carpet occupies ~72% of the window; the right dock is resizable
  and its sections collapse.
- The carpet HUD gained a minimap at zoom >2× and a frozen-final-frame
  outline.

## [5.0] — 2026-12-09

"Result and visuals first": the first carpet-fullscreen edition.

- Carpet canvas as the main screen, a live BB(5) demo carpet on start.
- Compact dock with collapsible sections; a single status line with a
  drawer (Log / Results / Holdouts).
- On-carpet HUD ("Step · Cell · State"), minimap at zoom.
- GIF/MP4 animation export: carpet growth + video zoom into the active
  region.
- Batch analysis of bbchallenge holdouts with "interestingness"
  metrics.
- Interactive rule grid: a chip click edits the rule, the TNF string
  updates itself.

## [4.2] — 2026-12-03

The "fixed core" v4.2 — the computational foundation of the lab
(BB_LAB_UPD_IV_fixed.py → BB_LAB_FIXED.py / BB_LAB_FAST.py).

- Symbolic simulator with L1/L2/L3 compression and proving detectors
  of exact and shift (translated) cycles.
- Canonical lazy TNF enumeration: BB(2)=15, BB(3)=1379, BB(4)=183,983
  halt.
- Random machine hunt: numba JIT batch core, fast filter,
  seed reproducibility.
- "Position × time" carpet render with PNG export and machine
  metadata.
- TNF import/export (Z = halt, `---` = undefined transition), state
  canonization.
- Core and acceleration self-tests with the canonical reference
  numbers of wiki.bbchallenge.org.
