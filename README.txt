================================================================
  BUSY BEAVER LABORATORY (BB_LAB) — short cheat sheet
================================================================

WHAT IT IS
  The program finds record-setting machines ("busy beavers") among
  Turing machines: exhaustive search, hunting for random machines,
  step-by-step replay, "carpet" rendering with PNG export and
  GIF/MP4 animation, analysis of "undecided" machines (holdouts)
  from bbchallenge. Detailed guide with pictures — the user guide
  (docs/User_Guide.md in this package).

WHAT IS NEW IN V6
  The interface (v6) is rebuilt around the carpet: it occupies the
  center of the window, with two toolbar modes "1 · Machine
  Inspector" and "2 · Search & Records", bbchallenge holdouts, the
  symbolic carpet, "Neon"/"Paper" themes, GIF/MP4 animation, step
  sound and favorites.

FILES (all sit side by side)
  BB_LAB_GUI.py    — the program window (this is the application)
  BB_LAB_FIXED.py  — the computation core (required)
  BB_LAB_FAST.py   — acceleration: JIT carpet render and animations,
                     hunt filter, "interestingness", TNF import/
                     export, numba enumeration (x20-30), holdout
                     analysis
  run_gui_jit.bat  — LAUNCH by double click: finds the Python build
                     where numba actually works
  run_gui.bat      — fallback launch without the numba check
  check_env.bat    — diagnostics: which builds run numba
  numba_probe.py   — the same for one build (py -3.13 numba_probe.py)
  README.txt       — this cheat sheet

LAUNCH
  1) Double click run_gui_jit.bat — the launcher walks over builds
     (3.13, 3.14, …) and starts the GUI under the one where numba
     really imports.
     Packages: py -3.13 -m pip install numba "numpy<2.6" pillow
     (install under the same build you will run the GUI with.
      Remember: builds installed into one directory share
      site-packages, and numba binaries work only under one ABI —
      regular cp313 or free-threaded cp313t.)
  2) The MACHINE section opens at once: the BB(4) champion plays.
  3) The LOG tab — check:
     the "Python: …" line — which build and path;
     the "numba JIT engine …" line — enumeration and hunt are fast;
     if it says "numba unavailable …" — run check_env.bat.

FIVE MODES (dock sections) AND THE DRAWER TABS
  Exhaustive BB(n) search — honest count of every machine of the
                          canonical TNF tree: BB(2)=15, BB(3)=1379,
                          BB(4)=183,983 halt.
  BB(5)/BB(6) records    — HALT 47,176,870 steps and an honest
                          estimate of the Kropitz machine ~10^^15
                          (power tower).
  Hunt                   — random machines on the JIT core: millions
                          per second, proving detectors of exact and
                          shift cycles; ones champions and
                          "candidates" in the results (engines auto /
                          numba JIT / python; a seed pins the sample).
  Machine replay         — step-by-step tape animation, your own
                          tables (including partial TNF with '---').
  Carpet render          — "position x time" picture, wheel zoom down
                          to head zigzags, PNG export with machine
                          metadata and GIF/MP4 animation (carpet
                          growth + video zoom into the head).

DRAWER TABS: LOG, RESULTS, HOLDOUTS, SPEED.
  HOLDOUTS — lists of "undecided" bbchallenge machines (Antihydra,
  cryptids, top BB(6) machines): presets and loading from a file,
  batch analysis (verdicts + "interestingness"), CSV export,
  double click on a row — replay the machine.

HOTKEYS
  Space — pause/resume the replay; ←/→ — one step; 1–5 — player
  speed (×1, ×2, ×5, ×20, ×100); R — reset the carpet view;
  F — "Zen" mode (carpet only); Esc — leave Zen / close the tour.
  In input fields the hotkeys are not intercepted.

REFERENCE NUMBERS FOR SELF-CHECKING
  enumeration BB(2), threshold 200  ->  halt 15
  enumeration BB(3)                 ->  halt 1379; champion
                                        21 steps / 5 ones
  enumeration BB(4)                 ->  halt 183,983; champion
      1RB1LB_1LA0LC_1RZ1LD_1RD0RA — 107 steps / 13 ones
  BB(5) records                     ->  HALT 47,176,870 steps /
                                        4,098 ones
  BB(6) records (Kropitz)           ->  ESTIMATE (compression limit)
  holdouts: Antihydra               ->  step limit (partial table,
                                        '---' unreachable within the
                                        budget)
  hunt BB(4), 30,000 machines, threshold 1500, seed 7 ->
      halt 13,072 · exact cycles 1,139 · shift cycles 5,842
      (the BB_LAB_FAST.py self-test reproduces these numbers)

IF SOMETHING BREAKS (symptom -> fix)
  Log: "numba unavailable…", enumeration/hunt "fallback to
    python"                 -> run check_env.bat: it shows which
                              build really imports numba. Launch the
                              GUI via run_gui_jit.bat. If numba works
                              under 3.13 but not under 3.14 (or vice
                              versa) — builds in one directory share
                              site-packages: py -3.13 -m pip install
                              --force-reinstall numba "numpy<2.6"
  "Pillow not installed", "numba not found", "BB_LAB_FAST import
    failed"                 -> launch via run_gui_jit.bat;
                              cross-check the "Python: …" log line.
  "NumPy broken"            -> py -3.13 -m pip install
                              --force-reinstall --no-cache-dir
                              "numpy<2.6"
  Broken Pillow             -> py -3.13 -m pip install
                              --force-reinstall --no-cache-dir pillow
  Broken numba/llvmlite     -> py -3.13 -m pip install
                              --force-reinstall --no-cache-dir
                              llvmlite numba
  Render: "HEAD LEFT THE    -> increase "window width" (1601/3201)
  WINDOW"                     or keep "auto".
  "MP4 unavailable"         -> py -3.13 -m pip install imageio
                              imageio-ffmpeg (or save as GIF).
  Still broken? LOG tab -> "Save .txt" — send the whole file: it
  already contains the Python version and the error text.

HINTS
  STOP stops any computation; the window never "freezes".
  Double click a row in RESULTS — open the machine in the replay.
  Do not change the enumeration step threshold (200): for BB(4) it is
  a proof of infinity (Brady's theorem, record 107).
  Reading order for a newcomer: LOG -> the 15-minute lesson (section
  4 of the user guide) -> the rest by the table of contents.

Core version: fixed core v4.2 (numba JIT + fast hunt filter +
GIF/MP4 animation + bbchallenge holdouts)
