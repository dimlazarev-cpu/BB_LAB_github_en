<table>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><blockquote>
<p>B U S Y B E A V E R L A B U S E R G U I D E</p>
<p><strong>User</strong></p>
<p><strong>Guide</strong></p>
<p>The Busy Beaver Laboratory BB_LAB: from the first launch to reading
the results</p>
<p>Program: BB_LAB_GUI.py + the BB_LAB_FIXED.py core + the
BB_LAB_FAST.py accelerator</p>
<p>Platform: Windows · Python 3.10+ · numba · numpy · Pillow</p>
<p>Level: for beginners — every term is explained along the way</p>
<p>Version: interface v6 · fixed core v4.2 · numba JIT</p>
<p>BB_LAB · user guide, December 2026</p>
</blockquote></td>
</tr>
</tbody>
</table>

**Contents**

- [1. About the program: what it is and why](#1-about-the-program-what-it-is-and-why)
- [2. Installation and launch](#2-installation-and-launch)
  - [2.1. What you need](#21-what-you-need)
  - [2.2. Program files](#22-program-files)
  - [2.3. First launch](#23-first-launch)
  - [2.4. What to check in the log after the start](#24-what-to-check-in-the-log-after-the-start)
  - [2.5. English interface and light theme (if needed)](#25-english-interface-and-light-theme-if-needed)
- [3. How the program window is organized](#3-how-the-program-window-is-organized)
- [4. The 15-minute lesson: a walkthrough scenario](#4-the-15-minute-lesson-a-walkthrough-scenario)
- [5. The "Machine Inspector" mode: step-by-step replay](#5-the-machine-inspector-mode-step-by-step-replay)
  - [5.1. Ready-made machines and your own table](#51-ready-made-machines-and-your-own-table)
  - [5.2. How to read the inspector dock](#52-how-to-read-the-inspector-dock)
  - [5.3. The replay remote: player, speed, sound](#53-the-replay-remote-player-speed-sound)
- [6. Search: the "Exhaustive BB(n) enumeration" mode](#6-search-the-exhaustive-bbn-enumeration-mode)
  - [6.1. What the mode does](#61-what-the-mode-does)
  - [6.2. Parameters](#62-parameters)
  - [6.3. The workflow and what appears on the screen](#63-the-workflow-and-what-appears-on-the-screen)
  - [6.4. Self-check: reference values](#64-self-check-reference-values)
- [7. Search: the "Random machine hunt" mode](#7-search-the-random-machine-hunt-mode)
- [8. Search: the bbchallenge holdouts](#8-search-the-bbchallenge-holdouts)
  - [8.1. How to analyze a list](#81-how-to-analyze-a-list)
- [9. The BB(5) and BB(6) records](#9-the-bb5-and-bb6-records)
- [10. The carpet: render, themes and export](#10-the-carpet-render-themes-and-export)
  - [10.1. What the carpet is and how to use it](#101-what-the-carpet-is-and-how-to-use-it)
  - [10.2. The step-by-step carpet: parameters](#102-the-step-by-step-carpet-parameters)
  - [10.3. The symbolic carpet: a biography on one screen](#103-the-symbolic-carpet-a-biography-on-one-screen)
  - [10.4. The "Neon" and "Paper" themes, PNG export and animation](#104-the-neon-and-paper-themes-png-export-and-animation)
- [11. The RESULTS and LOG tabs: exchanging machines](#11-the-results-and-log-tabs-exchanging-machines)
  - [11.1. The RESULTS tab and the record cards](#111-the-results-tab-and-the-record-cards)
  - [11.2. The LOG tab](#112-the-log-tab)
  - [11.3. Favorites: favorites.tnf](#113-favorites-favoritestnf)
  - [11.4. TNF files: exporting and importing machines](#114-tnf-files-exporting-and-importing-machines)
- [12. How to read the results: verdicts and numbers](#12-how-to-read-the-results-verdicts-and-numbers)
  - [12.1. Verdicts](#121-verdicts)
  - [12.2. Where the numbers come from: L1–L3 compression](#122-where-the-numbers-come-from-l1l3-compression)
  - [12.3. Reference values for self-checking](#123-reference-values-for-self-checking)
- [13. If something went wrong](#13-if-something-went-wrong)
- [14. Appendix: the machine notation cheat sheet (TNF)](#14-appendix-the-machine-notation-cheat-sheet-tnf)
  - [14.1. What the notation consists of](#141-what-the-notation-consists-of)
  - [14.2. Allowed symbols](#142-allowed-symbols)
  - [14.3. Examples of correct and incorrect notations](#143-examples-of-correct-and-incorrect-notations)
  - [14.4. A mini-FAQ about the notation](#144-a-mini-faq-about-the-notation)

---

# 1. About the program: what it is and why

The "Busy Beaver Laboratory" (BB_LAB) is a program for exploring one of
the most famous riddles of mathematics — the **busy beaver** problem.
The computer runs tiny imaginary devices — **Turing machines** — on the
screen and counts how long each of them works before halting. The
program's mission: find record-setting machines, verify the records
already known, analyze the unsolved "cryptid" machines and show you the
machine's very "life" step by step.

A **Turing machine** is an infinite tape divided into cells. Each cell
holds a 0 (empty) or a 1. A **head** rides along the tape: it reads the
cell under itself, writes a 0 or a 1, shifts one cell left or right and
changes its internal **state** — a letter A, B, C and so on. The whole
behavior of the machine is written as one short string, for example
1RB1LB_1LA0LC_1RZ1LD_1RD0RA (the notation is dissected in appendix,
section 14). If the machine enters the special state Z, it stops — this
is called HALT.

The **busy beaver problem** sounds simple: among all machines with a
given number of states N, find the one that runs longest but still
halts. Its record is called BB(N). The more states, the more monstrous
the numbers grow: the four-state champion halts after 107 steps, the
five-state one after 47,176,870 steps, while the six-state Kropitz
machine runs for a power tower of steps that cannot be written down the
usual way. Finding the record holders by hand is impossible — an
exhaustive computer search is needed. That is exactly what this program
does.

The program window is organized around two big modes (switched by the
toolbar buttons): **"1 · MACHINE INSPECTOR"** — the machine itself:
tape, rule grid, step-by-step replay and the big carpet; and
**"2 · SEARCH & RECORDS"** — three kinds of search: the exhaustive
BB(2)…BB(4) enumeration, the hunt for random machines (including the
"smart" TNF generation) and the analysis of bbchallenge holdouts, plus
the show of the BB(5) and BB(6) record holders. Details in both modes
live in collapsible sections on the right, and the results — in the
drawer at the bottom.

A quick summary of what the program can do: the space-time **carpet**
occupies the center of the screen and is redrawn in real time on every
machine change; the **themes** "Neon" and "Paper" switch on the fly;
the **export** — PNG with machine metadata and GIF/MP4 animation; the
**step sound** speaks the machine's states aloud; the **favorites**
keep your findings between sessions. All computations run in the
background — the interface never "freezes".

**Table 1. Glossary of terms**

| **Term**          | **What it means**                                                                                |
|-------------------|--------------------------------------------------------------------------------------------------|
| Tape              | A strip of cells infinite in both directions; each cell holds 0 or 1. The tape starts all empty. |
| Head              | The "carriage" that reads and writes cells. In the carpet its track is drawn as a separate line. |
| State (A…F)       | The machine's "mood" that defines its rules. The start is always from state A.                   |
| HALT / Z          | The halting state. Whether the machine ever reaches it is the main question of the problem.      |
| Step              | One action: read a cell, write, shift, change state.                                             |
| Macro-step        | A compressed "super-action": a series of ordinary steps computed in one go (L1–L3 compression).  |
| BB(N)             | The record: the longest running time among machines with N states that halt.                     |
| Champion          | A record-setting machine: it halts, but runs longer than all its "siblings".                     |
| TNF               | Transition Normal Form — the canonical notation of the transition table (the bbchallenge.org standard). |
| Carpet            | A picture of the whole history: horizontally the position on the tape, vertically time.          |
| Symbolic carpet   | A carpet of macro-steps: the machine's whole biography fits on one screen, even at 10↑↑15 steps. |
| Holdouts          | Lists of "undecided" BB(5)/BB(6) machines from wiki.bbchallenge.org: cryptids, Antihydra and others. |
| Cryptid           | A BB(6) machine for which nobody knows whether it will ever halt.                                |
| Halt counter      | How many machines halted during the enumeration. The main sign that the search is correct.       |
| Record cards      | Three tiles above the results table: "Longest run", "Most patterned", "Densest".                 |
| Zen               | The "carpet only" mode: the F key hides all panels, Esc brings them back.                        |

> **Tip.** You do not have to memorize all the terms: the program almost
> always writes in plain language, and this glossary is always at hand
> in section 1.

# 2. Installation and launch

## 2.1. What you need

The program runs on Windows (Linux/macOS work too, but this guide
describes Windows). You need **Python 3.10 or newer** and three
packages: numba (tens-fold computation speedup), numpy (carpet math)
and pillow (PNG and GIF images). Everything else — tkinter, the
program's "window" — comes with Python itself. Installing the packages
is one console command: py -3.15 -m pip install numba "numpy\<2.6"
pillow.

**Important, about numba and Python builds.** Numba does not yet work
under "free-threaded" Python builds (file names with the letter t, e.g.
python3.15t.exe): the package may be installed but will refuse to
import. Install the packages and run the laboratory under a **regular
(non-\*t) build** — the run_gui_jit.bat launcher checks the real import
itself and finds a suitable Python. If numba never comes up, the
program honestly warns in the log and continues on pure Python:
everything is computed correctly, just slower.

Optional features: imageio and imageio-ffmpeg enable MP4 animation
export (without them GIF is available); on Linux/macOS the step sound
requires simpleaudio or sounddevice — on Windows the sound is built in
(winsound). If a package is missing, the program does not stay silent:
the log shows the reason and the fixing command.

## 2.2. Program files

**Table 2. Package contents**

| **File**         | **Role**                                                                                                                                             | **Required?**   |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|
| BB_LAB_GUI.py    | The program window itself: carpet, section dock, drawer, replay player.                                                                              | Yes             |
| BB_LAB_FIXED.py  | The computation core: simulator, enumeration, hunt, symbolic simulation.                                                                             | Yes             |
| BB_LAB_FAST.py   | The accelerator: JIT carpet render, symbolic carpet, heatmap, complexity score, TNF import/export, numba enumeration, fast hunt, holdout analysis.  | Recommended     |
| run_gui_jit.bat  | Launcher with automatic Python selection: walks over installed builds and starts the lab under the one where numba really imports.                   | Recommended     |
| run_gui.bat      | Plain launcher: always runs under one fixed Python (py -3.15t).                                                                                      | Fallback        |
| check_env.bat    | Diagnostics: for every Python build shows the state of numba, numpy and Pillow.                                                                      | Recommended     |
| requirements.txt | Package list: install with one command py -3.15 -m pip install -r requirements.txt.                                                                 | Recommended     |
| README.txt       | A short cheat sheet next to the program: launch, reference numbers, error fixes.                                                                     | Recommended     |

Put all files into one folder, e.g. d:\BB. If a file is missing, the
program writes to the log what exactly is absent and what will be
unavailable. Without BB_LAB_FAST.py all computations still work in pure
Python, but there will be no carpet render, no symbolic carpet, no
complexity score, no TNF import, no accelerated enumeration, no hunt
and no holdout analysis.

## 2.3. First launch

**Step 1.** Open the folder with the program files and **double click**
**run_gui_jit.bat**. The launcher picks a Python build with a working
numba and starts the laboratory under it.

**Step 2.** Wait a couple of seconds: the dark "BB LAB" window appears.
The carpet filling the center of the screen starts drawing by itself:
with numba — the "staircase" demo of the BB(5) machine from 80 thousand
up to all 47,176,870 steps of its life; without numba — the BB(4)
champion carpet in the background.

**Step 3.** At the same time the BB(4) champion already plays on the
tape in the dock on the right — the program is alive from the very
first second. Click the **?** button in the top right corner: four
short hint overlays will walk you through the interface. Then take the
lesson in section 4.

> **Why two bat files.** run_gui_jit.bat checks the real numba import
> in turn under 3.15, 3.15t, 3.14, 3.14t, 3.13, 3.12 and starts the GUI
> under the first suitable one. run_gui.bat is the "rigid" variant that
> always starts the fixed interpreter. If neither finds numba, the lab
> still opens via run_gui.bat: enumeration and hunt will run on the
> python engine, several times slower.

## 2.4. What to check in the log after the start

Click the **LOG ▼** button in the status line at the bottom — the
drawer with the program's diary opens. In the first seconds lines
appear there that show everything is fine:

**Table 3. Startup log lines and their meaning**

| **Log line**                                                                       | **What it means**                                                                                                           |
|------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Lab ready. The carpet canvas is the main screen; details live in the dock and the drawer. | The interface is built, the program works.                                                                           |
| Python: 3.15.2 — D:\Python\python3.15.exe                                          | Which Python runs the window. Check the path — it must be the Python where the packages are installed.                      |
| BB_LAB_FAST: engine numba JIT 0.61.0, Pillow present, NumPy present.               | The full feature set is connected. If it says numpy instead of numba — the render works, but enumeration and hunt are slower. |
| JIT warm-up: done — the carpet will now be drawn instantly.                        | The accelerated kernels are compiled in advance: the very first enumeration and render run without delay.                    |
| Demo: the BB(5) champion is drawing its biography — 47,176,870 steps — right on the canvas… | The startup demo carpet: a staircase of renders from 80 thousand steps to the full 47.1 million.                     |
| Canonical TNF enumeration: BB(2)=15, BB(3)=1379, BB(4)=183,983 halt                | A reminder of the reference values — the program checks itself against them (section 12).                                    |
| BB(4) champion: 1RB1LB_1LA0LC_1RZ1LD_1RD0RA — 107 steps, 13 ones.                  | The record machine is loaded and already playing in the dock.                                                                |

## 2.5. English interface and light theme (if needed)

The interface is bilingual. In this package the screenshots show the
English UI: run `set BB_LAB_LANG=en` in the console before starting
(and launch **run_gui_jit.bat** from the same window); the program's
built-in default language is Russian, `BB_LAB_LANG=ru` brings it back.
The theme is also chosen in advance: `set BB_LAB_THEME=paper` — the
light "Paper", `set BB_LAB_THEME=neon` — the dark "Neon" (the default).
The theme can also be switched in the running program — see section
10.4.
# 3. How the program window is organized

The window follows the "result at once, details on demand" principle.
**The center of the screen (about three quarters of the area) is the
carpet** — the space-time picture of the machine's life. **At the top —
the toolbar** with two modes ("1 · MACHINE INSPECTOR" and
"2 · SEARCH & RECORDS"), the preset selector, the engine badge (numba
JIT or numpy) and the **?** button for the guided tour. **Above the
carpet — the style bar**: the theme selector, the "Heatmap (visit
counts)" checkbox and the "◉ Lock final frame" button for the video
zoom.

**On the right — the dock**, 400 px wide, with collapsible sections:
MACHINE (tape, rule grid, TNF string, replay remote), STATE GRAPH (the
live automaton diagram), ★ FAVORITES, SEARCH & RECORDS (the
Enumeration / Hunt / Holdouts tabs) and RENDER & EXPORT. The strip
between the carpet and the dock can be dragged — the dock width changes
from 280 to 640 px. **At the bottom — the status line**: the working
light, the phase ("BB(4) enumeration — seed 4/36"), the progress bar,
the speed, the "LOG ▲" and "STOP" buttons. The LOG button opens the
**drawer** with four tabs — LOG, RESULTS, HOLDOUTS and SPEED; the
drawer height is draggable too (140–560 px), and while you do not need
it, it takes not a single pixel.

<img src="media/image1.png"
style="width:5.83333in;height:3.64583in" />

*Figure 1. The main window: the "Inspector" mode, the BB(4) champion on
the tape, the rule grid, the state graph; on the carpet — the demo
biography of the BB(5) champion*

**Table 4. Elements of the main window**

| **Element**                              | **Purpose**                                                                                                           |
|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Segments "1 · Inspector" / "2 · Search"  | Switching the big modes: working with one machine or hunting for records.                                             |
| PRESET: (toolbar)                        | Ready-made legends BB(2)…BB(6), the infinite runner and your ★ favorites. A click loads the machine into the inspector and auto-renders the carpet. |
| Style bar (above the carpet)             | The "Neon"/"Paper" theme, the heatmap, "◉ Lock final frame".                                                          |
| Floating player (on the carpet)          | The replay remote: \|\< \< \|\| \> \>\|, position, ×N speed and the step sound ♪.                                     |
| Dock on the right                        | The MACHINE / STATE GRAPH / ★ FAVORITES / SEARCH & RECORDS / RENDER & EXPORT sections. Width is draggable (280–640 px). |
| Drawer (at the bottom)                   | LOG, RESULTS (with record cards), HOLDOUTS, SPEED (the run chart). Height is draggable (140–560 px).                  |
| Status bar                               | Working light, phase, time, progress bar, machines/s speed, STOP button.                                              |
| Carpet HUD                               | Hover the mouse — "Step · Cell · State"; at zoom above 2× a minimap with the visible-area frame appears.               |

**Table 5. Hotkeys**

| **Key**     | **Action**                                                |
|-------------|-----------------------------------------------------------|
| Space       | Pause/resume the replay.                                  |
| ← / →       | One frame back / forward.                                 |
| 1–5         | Replay speed: 1, 2, 5, 20 or 100 steps per frame.         |
| R           | Reset the carpet view (fit the whole carpet into the window). |
| F           | "Zen" mode: hide all panels, keep only the carpet.        |
| Esc         | Leave "Zen" or close the guided tour.                     |

> **Hint.** The hotkeys never disturb your typing: while the focus is
> in an input field, the rule grid or the log, the program ignores
> them. In "Zen" the button captions disappear together with the panels
> — the same F key or Esc brings everything back.

# 4. The 15-minute lesson: a walkthrough scenario

Here is one continuous scenario: from the first look at the window to
exchanging a machine via a TNF file. Follow the steps and keep an eye
on the clock; look up unfamiliar terms in the glossary (section 1). At
the end of the lesson there is a "check yourself" table: it shows what
you can already do and what is worth re-reading.

**Minutes 0–2 — launch and a look around.** Double click
**run_gui_jit.bat**. The carpet in the center draws the demo biography
of the BB(5) champion, and the BB(4) champion plays on the tape in the
dock. Try **\|\|** (pause) and **\<**/**\>** on the replay remote in
the dock, look at the **state graph** — the state circles and the
transition arcs; during the replay the active arc flashes. Click **?**
in the toolbar — the guided tour will show the four main points of the
interface.

**Minutes 2–4 — the first enumeration.** In the toolbar choose
"2 · SEARCH & RECORDS": the section with the Enumeration / Hunt /
Holdouts tabs opens in the dock. On the "Enumeration" tab set the
**number of states** = **2** and press **RUN ENUMERATION**. Two states
are computed instantly, and the log writes "BB(2) enumeration
finished… halt 15". Compare with the reference in section 6.4: if halt
equals 15, the program computes correctly.

**Minutes 4–6 — results and cards.** The **LOG ▲** button opens the
drawer; the RESULTS tab holds the top-10 table and three record cards:
"Longest run", "Most patterned", "Densest". The first row is the
champion (the two-state record — 6 steps). A click on a card or a
double click on a row opens the machine in the inspector together with
its carpet. Change the sorting to **by pattern complexity** — machines
with the trickiest geometry rise to the top (the ●○ stars show the
row's place).

**Minutes 6–9 — the BB(4) champion carpet.** In the toolbar choose the
preset "BB(4) — Brady's record (107 steps)": the machine loads into the
inspector and the carpet builds itself. Zoom with the mouse wheel down
to individual head zigzags (a minimap appears on the right), drag for a
panorama, double click to fit the whole carpet. In the RENDER & EXPORT
section enable the **Color by state (A–F)** checkbox and press
**RENDER CARPET** — the head track will be colored by states. The
**Export PNG…** button saves a file with the machine metadata inside,
and **Animation…** — a GIF where the carpet grows before your eyes.

**Minutes 9–11 — the hunt with a repeatable seed.** The SEARCH &
RECORDS section, the "Hunt" tab: keep 2000 machines, enter **42** into
the **seed** field and press **RUN HUNT**. In a few seconds the log
writes "Ones champion: …", the record cards fill in live during the
hunt with carpet thumbnails of their leaders. Remember the seed: the
same 42 and the same parameters will give exactly the same machine
sample — the experiment can be repeated and shown to someone else.

**Minutes 11–12 — holdouts.** The "Holdouts" tab in the same section:
press the **Cryptids** preset — the TNF strings of the unsolved BB(6)
machines (Antihydra and "Antihydra-like") appear in the field. Press
**ANALYZE LIST**: the drawer switches to the HOLDOUTS tab and fills
with a table — verdict, steps, ones, complexity and a note for every
puzzle machine.

**Minutes 12–13 — the records.** The **BB(5) & BB(6) RECORDS** button
at the bottom of the search section. Two rows appear in the RESULTS:
the BB(5) champion — HALT on step 47,176,870 with 4,098 ones; the
Kropitz BB(6) machine — ESTIMATE (compression limit): the number of
steps is a power tower of about 10↑↑15. These are the two most famous
results of the problem, and both are obtained by honest computation.

**Minutes 13–15 — exchanging a machine and the final touches.** In the
RESULTS select a row: **Copy TNF** puts the machine string into the
clipboard, **Export TNF…** saves a .tnf file. On the MACHINE tab the
**Import…** button accepts the string back — the circle is closed.
Finally: the **F** key — "Zen", carpet only (Esc — bring the panels
back); the "Paper" theme in the style bar — the light look for papers;
the **♪** button on the player — the step sound; and **Save .txt** in
the log — the session diary on disk.

**Table 6. Check yourself: what you should be able to do after the lesson**

| **Skill**                                                                              | **Described in detail in** |
|----------------------------------------------------------------------------------------|----------------------------|
| Start the program and check which Python runs it                                       | section 2                  |
| Find your way around the window: toolbar, dock, drawer, style bar, hotkeys             | section 3                  |
| Drive the replay: player, pause, frames, speed, sound                                  | section 5                  |
| Verify the enumeration against the reference (halt 15 for two states)                  | section 6                  |
| Repeat a hunt with a fixed seed, enable the TNF template                               | section 7                  |
| Analyze a holdout list and export CSV                                                  | section 8                  |
| Show the BB(5) and BB(6) records                                                       | section 9                  |
| Build a carpet, zoom in, switch to the symbolic mode and export PNG/animation          | section 10                 |
| Read the record cards and exchange machines via TNF                                    | section 11                 |
| Explain the HALT and ESTIMATE (compression limit) verdicts                             | section 12                 |
| Find the fix for a typical error in the log                                            | section 13                 |

# 5. The "Machine Inspector" mode: step-by-step replay

This is the most illustrative mode: the program plays the chosen
machine's work like a cartoon — moving the head along the tape frame by
frame. A newcomer should spend the first five minutes right here to
understand how a machine "lives". The inspector fills the whole
"1 · MACHINE INSPECTOR" mode, but the tape, the rule grid and the
replay remote are always available — they live in the dock on the right
and do not depend on the mode.

## 5.1. Ready-made machines and your own table

**Step 1.** Open the **PRESET:** list in the toolbar and choose a
ready-made machine: "BB(2) — the first record holder" (6 steps);
"BB(3) — the classic" (21 steps); "BB(4) — Brady's record" (107 steps);
"BB(5) — the champion" (47,176,870 steps); "BB(6) — the Kropitz
machine" (the ~10↑↑15 record); the "Infinite runner" — an example of a
machine that never halts. A click on a preset loads the machine into
the inspector and immediately starts rendering its carpet.

**Step 2.** Or assemble **your own machine in the rule grid**: every
"State × Symbol" cell is edited by clicks — write the symbol (0/1), the
direction (L/R) and the new state (A…F, Z — stop). The new number of
states is set by the "STATES (A…)" counter and the "apply" button
(2–6 allowed); the added rows appear as "—" and are defined by the same
clicks.

**Step 3.** Or type the **canonical string** into the "CANONICAL FORM
(TNF)" field, for example 1RB1RZ_0LA1RZ, and press Enter. The rules of
the notation are dissected in the appendix (section 14). Next to it sit
the **Copy**, **Export…** and **Import…** buttons — about exchanging
machines in section 11.4.

**Step 4.** Press **\|\|** on the replay remote (or Space) — the
machine starts to live. The **★** star next to the remote adds the
machine to the favorites (section 11.3).

## 5.2. How to read the inspector dock

The **tape** — a window of cells around the head. Amber cells are ones,
dark cells are zeros; positions are labelled under the cells, the teal
arrow is the head. During the replay every step is visible: a cell
flashes, the head shifts. The **tiles** under the tape: "step" — the
current frame and the recording length; "ones" — how many ones are on
the tape; "state" — the current letter, red Z at the moment of halting;
"status" — what is happening: "replay", "HALT", "recording limit" or
"undefined transition".

The **rule grid** — the same transition table as in the machine string:
a row is a state, two columns are "if reads 0" and "if reads 1". A
click on a cell edits the rule, and the TNF string updates itself. The
transition being executed right now is highlighted; the **state graph**
below draws the machine as a diagram: circles — states arranged in a
ring, arcs — transitions (dashed — reads 0, solid — reads 1, the arc
color — the target state). During the replay the active arc flashes,
and hovering over a node highlights all of its outgoing paths — a handy
way to "read" an unfamiliar machine at one glance.

## 5.3. The replay remote: player, speed, sound

The replay remote lives in two places: in the dock (the MACHINE
section, the **\<** \|\| **\>** buttons and the "POSITION" and
"STEPS/FRAME" sliders) and right on the carpet — the floating **player**
with the **\|\<** **\<** **\|\|** **\>** **\>\|** buttons, the position
counter, the **×N** speed button (the 1, 2, 5, 20, 100 steps-per-frame
presets) and the **♪** sound button. The keys duplicate the player:
Space — pause, ←/→ — frames, 1–5 — speed.

The **step sound** — quiet tonal clicks, a note of its own for every
state A…F; the machine halting sounds as a double tone. On Windows the
sound is built in; on Linux/macOS install pip install simpleaudio or
sounddevice — if neither is present, the program honestly warns in the
log. The replay recording keeps the first 5,000 steps of the machine:
for long runners (the BB(5) champion) that is normal — you will watch
the first thousands anyway, and the full biography is shown by the
carpet (section 10).

**Table 7. Final replay statuses**

| **Status**             | **What it means**                                                                                                                                |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| HALT                   | The machine reached state Z and honestly stopped. This event is the main goal of the hunt.                                                       |
| recording limit        | The 5,000 steps of the replay recording ran out. This run says nothing about whether the machine halts — the recording simply ended. Watch the carpet next. |
| undefined transition   | The machine's table has no rule for the "state + read symbol" pair. Happens only with partial '---' tables.                                      |

> **Hint.** A double click on any row in the RESULTS tab (or a click on
> a record card) also loads the machine into the inspector together
> with the carpet — a convenient way to look at every machine found by
> the enumeration or the hunt.

# 6. Search: the "Exhaustive BB(n) enumeration" mode

## 6.1. What the mode does

The enumeration is the strictest mode: the program builds the
**canonical TNF tree** of all machines with the given number of states
and runs each of them in turn. "Canonical" means duplicates are cut off
in advance: machines differing only by a renaming of states count as
one machine (the wiki.bbchallenge.org standard). For four states the
tree holds about 2.95 million machines — on the numba JIT engine they
fly by in seconds at hundreds of thousands of machines per second.
Thanks to canonization the halt counters of the enumeration match the
official figures exactly — and they can be used to verify the program.

The stopping rule of the enumeration is the **step budget**, 200 by
default. If a machine has not halted within the budget, it is declared
infinite — and that is a proof, not a guess: for four states the record
is 107 steps, so any machine that survives to step 200 will never halt
(Brady's theorem). Do not change the budget without need: the allowed
range is 50–400.

## 6.2. Parameters

**Table 8. Enumeration parameters**

| **Parameter**        | **Defaults**              | **Explanation**                                                                                                              |
|----------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------|
| number of states     | 4 (2–4 available)         | The machine size: BB(2), BB(3) or BB(4). The bigger — the longer the enumeration.                                            |
| step budget          | 200 (50–400)              | How many steps each machine gets. Machines surviving the budget are declared infinite.                                       |
| workers              | all cores                 | How many threads/processes run machines simultaneously.                                                                      |
| enumeration engine   | auto                      | "auto" picks numba JIT when installed (many times faster), otherwise pure Python with an honest reason in the log.           |

## 6.3. The workflow and what appears on the screen

**Step 1.** In the toolbar choose "2 · SEARCH & RECORDS", the
**Enumeration** tab and, for the first acquaintance, **2 states** (it
takes seconds).

**Step 2.** Press **RUN ENUMERATION**. The status bar shows the phase
("BB(2) enumeration — seed 1/6") and the progress bar.

**Step 3.** Open the drawer with the LOG ▲ button and the **SPEED**
tab: the blue line is the machines/s speed, the green line is the
accumulated number of halts. The green line shows the halt counter
approaching its final value.

**Step 4.** The **STOP** button in the status line stops the run
cleanly at any moment (the results will show the processed part).

**Step 5.** When the enumeration finishes, the log writes the outcome
("BB(4) enumeration finished: … halt … — in so many s"), the RESULTS
tab fills with the top-10 by steps with the record cards, and the
champion automatically loads into the inspector with its carpet.

<img src="media/image2.png"
style="width:5.83333in;height:3.64583in" />

*Figure 2. The BB(4) enumeration is running: seed 4/36, 1.47 million
machines checked, 92,027 halts, 678 thousand machines/s; at the bottom —
the live speed chart from the drawer*

## 6.4. Self-check: reference values

It is handy to verify the first enumeration against the reference — it
takes seconds and immediately shows the program computes correctly.

**Table 9. Enumeration reference values (step budget 200)**

| **Enumeration**     | **Expected halt machines** | **Champion (top-1)**   |
|---------------------|----------------------------|------------------------|
| BB(2), 2 states     | 15                         | the two-state record holder |
| BB(3), 3 states     | 1,379                      | 21 steps, 5 ones       |
| BB(4), 4 states     | 183,983                    | 107 steps, 13 ones     |

If the numbers match, the program works correctly: these values were
verified against the wiki.bbchallenge.org database. The time of the
full enumeration depends on the engine: BB(2) — instant, BB(3) —
seconds, BB(4) — a few seconds on numba JIT (about 2.95 million
machines) and noticeably longer on pure Python.

> **Note.** A double click on a row in the RESULTS opens that machine
> in the inspector — watch with your own eyes how the BB(3) record
> holder earns its 21 steps.

# 7. Search: the "Random machine hunt" mode

Enumerating all machines is only possible for small N. For big spaces
(5–6 states) the **hunt** works: the program generates random tables,
runs each through a fast JIT filter with a built-in proving cycle
detector, and hands the surviving "candidates" to the symbolic simulator
with time compression. Champions are ranked by the number of ones on
the tape. Every machine either honestly halts or honestly admits to be
undecidable within the limit — there are no "guessed" verdicts. On
numba the hunt checks millions of machines in seconds.

**Table 10. Hunt parameters**

| **Parameter**                        | **Default**         | **Explanation**                                                                                                                   |
|--------------------------------------|---------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| states                               | 4 (2–6 available)   | The size of the random machines.                                                                                                  |
| machines in the sample               | 2000 (up to 5,000,000) | How many random machines to fire in one run.                                                                                   |
| hunt engine                          | auto                | "auto" picks numba JIT when available; the fast filter — numba only.                                                              |
| table generation                     | Random              | "TNF template (smart)" — see the note below.                                                                                      |
| fast filter (steps)                  | 2000 (100–50,000)   | How many steps each random machine gets in the JIT filter: no halt — rejection or "candidate".                                    |
| time acceleration (RLE + progressions) | 2000 (100–50,000) | The compressed macro-step limit of the symbolic simulator for candidates: block repeats and arithmetic progressions count as one step. |
| seed (empty = random)                | empty               | The number pinning the randomness. The same seed — the same set of machines.                                                      |

> **What the "TNF template (smart)" gives.** Smart generation builds
> tables like the canonical tree: the first transition is always 1RB,
> state Z is forbidden in the first two steps, new states are introduced
> as they become reachable. As a result all states are reachable in 100%
> of machines (about 25% with plain random generation), you get more
> candidates, and trivial "runners" three times fewer. The mode requires
> the numba engine.

The workflow is the same: the "Hunt" tab, the parameters,
**RUN HUNT**. During the run the three record cards in the RESULTS
update in real time: "Longest run", "Most patterned" and "Densest"
receive carpet thumbnails of their leaders — a click on a card
instantly opens the leader in the inspector. After the finish the
RESULTS tab shows the top-10 by ones, and the log — the line "Ones
champion: …". For the first hunt the defaults are enough: 2000 machines
with four states fly by in seconds.

> **Tip.** Set a seed (say 42) and the same parameters — the run can be
> reproduced exactly. Handy if you want to show the same machine sample
> to colleagues later.
# 8. Search: the bbchallenge holdouts

For machines with six states there are problems mathematicians have not
solved to this day. The wiki.bbchallenge.org site publishes lists of
such "undecided" machines: **BB(6) cryptids** (including the
"Antihydra-like" family) and other famous candidates. Their tables are
partial — some transitions are marked as --- ("not set"), because the
simulation simply never reached them. **Holdouts** is the mode where
you paste such machines as a list and the program honestly runs each
one: where the defined transitions suffice it computes a verdict, where
they do not it stops at the first "hole" with an honest flag.

## 8.1. How to analyze a list

**Step 1.** In the toolbar choose "2 · SEARCH & RECORDS" and the
**Holdouts** tab in the SEARCH & RECORDS section.

**Step 2.** Fill the list with TNF strings (one per line, comments
after \# are allowed). The simplest way is to press a ready preset:
**Cryptids** — the unsolved BB(6) machines from wiki.bbchallenge.org;
**Top BB(6)** — the record machines by the known metrics; **Classics** —
the classic machines for verification. The **From file…** and **×**
buttons load a list from a file and clear the field.

**Step 3.** Set the **budget per machine** (200,000 steps by default,
range 1,000–2,000,000) and press **ANALYZE LIST**. The program
recognizes up to 300 machines in the text, removes duplicates and runs
each with the given budget of compressed steps.

**Step 4.** The results live on the **HOLDOUTS** tab of the drawer:
name, canonical machine string, verdict, steps, ones, pattern
complexity, L2/L3 and a note. A double click on a row opens the machine
in the inspector; the **Export CSV…** button saves the whole table to a
file for Excel.

<img src="media/image3.png"
style="width:5.83333in;height:3.64583in" />

*Figure 3. Holdout analysis: the "Cryptids" preset is loaded in the
dock, the drawer shows the results table with verdicts and notes*

**Table 11. How to read the holdout verdicts**

| **Verdict**            | **What it means**                                                                                                                                   |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| HALT                   | The machine halted within the budget: the transitions were defined, everything is honest.                                                           |
| candidate (step limit) | The defined transitions carried through the whole budget, but the machine did not halt. A "candidate" is food for thought, not a proof of infinity. |
| reached '---'          | The simulation reached an unset transition and honestly stopped: the machine's further behavior is unknown.                                          |
| ESTIMATE (compression limit) | Time compression grew into a power tower — the machine lives "inconceivably" long (like Antihydra).                                            |

> **Note.** Full tables (without '---') in the holdout list are analyzed
> as ordinary machines: with the proving HALT / CYCLE / ESTIMATE
> verdicts of section 12. Partial ones — with the honest flags from the
> table above.

# 9. The BB(5) and BB(6) records

The **BB(5) & BB(6) RECORDS** button at the bottom of the SEARCH &
RECORDS section shows the two celebrities. The **BB(5) champion** is
run exactly: the program simulates all 47,176,870 steps and confirms
the halting — a row with the HALT verdict, the number of steps and 4,098
ones appears in the results. Thanks to L1 compression (one "macro"
iteration replaces thousands of ordinary steps) such a run takes
seconds, although "by hand" it would stretch into years.

The **Kropitz BB(6) machine** — a completely different case. It halts,
but after so many steps that direct simulation is impossible even on a
supercomputer: the number of steps is a power tower the program
estimates as ~10↑↑15 (a tower of fifteen tens). The program does not
pretend to precision: it honestly writes the verdict **ESTIMATE
(compression limit)** — meaning the L2/L3 extrapolation grew beyond
anything representable, and the exact number of steps cannot be named,
but the estimate itself is strictly derived, not "off the top of the
head".

**Step 1.** Press **BB(5) & BB(6) RECORDS** — this mode needs no
parameters.

**Step 2.** Open the RESULTS tab in the drawer: two rows with the HALT
and ESTIMATE verdicts. The run details (time, macro-steps, the L2/L3
compression levels) are in the log.

**Step 3.** A click on a row (or a double click) opens the machine in
the inspector: the BB(5) champion can be watched in the replay, and for
the Kropitz machine you can build the carpet — the ordinary one for the
first steps or the symbolic one for the whole biography (section 10.3).

> **Why the verdicts are "honest".** HALT means a halting proven by
> actually running the machine; ESTIMATE is a deliberate admission that
> the extrapolation went beyond representable numbers. The program
> never passes an estimate off as an exact result.

# 10. The carpet: render, themes and export

## 10.1. What the carpet is and how to use it

The carpet is a photograph of the machine's entire history.
Horizontally — the position on the tape, vertically — time (each row is
a snapshot of the next step). A bright spot means a one written into
that cell at that moment; therefore any behavior becomes visible at one
glance: the head's pendulum walking — vertical stripes, carrying a
block of ones — stepped "fans", halting — a sharp edge. The carpet
occupies the center of the window and redraws itself on every machine
change — v6 has no separate "render mode": the RENDER & EXPORT section
in the dock controls what you see right now.

The render works in two passes: first the **reconnaissance** — a fast
simulation finding which tape cells the machine visited at all; then
the **drawing** — the carpet with a window centered on the visited
area. Both passes are accelerated by JIT compilation (numba). If the
log said "JIT warm-up: done" at the start, the very first render starts
instantly; otherwise the first run takes up to 10 seconds of
compilation.

**View controls:** the mouse wheel — **zoom** down to individual head
zigzags (above 2× a **minimap** appears with the visible-area frame and
the locked final frame); mouse dragging — **panorama**; double click —
fit the whole carpet; the **Reset view** button or the R key restores
the original scale. Hovering the mouse shows the **HUD**: "Step · Cell ·
State" under the cursor. A right click opens a menu: copy the step and
cell as text, and in the symbolic mode — "Expand step-by-step around
this place".

## 10.2. The step-by-step carpet: parameters

**Table 12. Render parameters (the RENDER & EXPORT section)**

| **Parameter**        | **Default**                | **Explanation**                                                                                                                                                                                                             |
|----------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| render steps         | 200,000 (1,000–60,000,000) | How many steps of the machine to draw. For a machine that halts, any value above its record is enough — the carpet automatically ends at the halting step. The full biography of the BB(5) champion is 47,176,870 steps (numba required). |
| window width (cells) | auto (or 201–13001)        | The width of the tape window in columns. "auto" picks the width from the reconnaissance by itself.                                                                                                                          |
| carpet rows          | auto (128–3072)            | The picture height; "auto" picks it so the steps spread without empty fields. For long runners the rows are thinned — the HUD step will show a "~".                                                                        |
| carpet mode          | Step-by-step               | "Symbolic (L1/L2 macro-steps)" — a separate mode, see 10.3.                                                                                                                                                                 |
| PNG upscale          | 8 (1, 2, 4, 8, 16)         | How many times to enlarge the pixels in the exported PNG (without blur). The output is limited to about 64 megapixels.                                                                                                      |

Two checkboxes under the parameters: **Color by state (A–F)** changes
the coloring of the head track: off — the track is drawn in one teal
color; on — every snapshot is colored by the machine's current state,
and the last snapshot before halting becomes white. This makes it
immediately visible where the machine "switches" between states.
**Crop PNG** trims the empty margins on export. A third checkbox — the
**Heatmap (visit counts)** — lives in the style bar above the carpet:
cells are colored by how often the head visited them, the "hot spots"
of the computation flash at once. The heatmap requires re-running the
render and is unavailable in the symbolic mode.

<img src="media/image4.png"
style="width:5.83333in;height:3.64583in" />

*Figure 4. The BB(5) champion, 20,000 steps, color by state enabled:
the head track is colored by the current state*

**Table 13. Step-by-step render verdicts in the status line**

| **Verdict**          | **What it means and what to do**                                                                                                                                  |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| HALT                 | The machine halted within the given number of steps — the carpet shows its whole life.                                                                            |
| STEP LIMIT           | The machine did not halt within the "render steps". That is not an error: infinite machines look exactly like this. To watch further — increase the number of steps. |
| HEAD LEFT THE WINDOW | The machine drove out of the chosen "window width". An honest flag: part of the track fell out of the frame. Fix — pick a wider window (1601 or 13001) or keep "auto". |

## 10.3. The symbolic carpet: a biography on one screen

Switch the **carpet mode** to "Symbolic (L1/L2 macro-steps)" — and the
program compresses time: every carpet row becomes one **macro-step**
with logarithmically wide RLE blocks. Machines living 10↑↑15 or more
ticks (Kropitz BB(6), Antihydra) fit their whole biography on one
screen: however many steps there really are, there will be no more rows
than the given budget. The **render steps** field in this mode means
the macro-step budget (up to 200,000), the "carpet rows" — the maximum
number of rows (auto = 288, 32–512 allowed). The symbolic mode requires
a full transition table: partial machines with --- are not supported.

A right click on the symbolic carpet offers **"Expand step-by-step
around this place"** — the program takes the macro-step row under the
cursor and draws the corresponding interval as an ordinary step-by-step
carpet: first you see the whole biography, then any fragment of it in
detail. For machines that grew into a power tower, the status line
shows the honest ESTIMATE mark — the exact number of steps cannot be
named, but the pattern of the life is before you in full.

<img src="media/image5.png"
style="width:5.83333in;height:3.64583in" />

*Figure 5. The symbolic carpet of the BB(5) champion: the whole
47,176,870-step life compressed into macro-steps — the staircase of the
run fits on one screen*

## 10.4. The "Neon" and "Paper" themes, PNG export and animation

The **THEME** drop-down list in the style bar switches the look on the
fly: "Neon" — deep obsidian with acid accents; "Paper" — a light cream
background and terracotta ones, the carpet ready for direct export of
illustrations into papers without color inversion. The rebuild is
instant: the run, the replay, the results and even the current carpet
are recolored to the new palette.

<img src="media/image6.png"
style="width:5.83333in;height:3.64583in" />

*Figure 6. The "Paper" theme: the BB(4) champion inspector and the
recolored carpet — the light variant for papers and presentations*

**PNG export. Export PNG…** in the RENDER & EXPORT section saves the
carpet to a file in its native resolution honoring the "PNG upscale",
and the machine metadata (tEXt) are written inside the PNG: the file
can be handed to another person, and it will keep the machine name, the
number of steps and the verdict. The "Crop PNG" checkbox trims the
empty margins.

**Animation export. Animation…** opens a dialog: the **GIF** or
**MP4** format (MP4 appears if imageio and imageio-ffmpeg are
installed) and the number of evolution frames (60, 120, 150, 240, 360).
The frames are built like this: first the carpet grows in time from top
to bottom, then the camera smoothly zooms in. Where exactly the camera
flies is decided by the **"zoom director"**: zoom into a beautiful
fragment of the carpet with the mouse and press **◉ Lock final frame**
— a frame outline appears on the minimap, and the video builds a smooth
flight from the wide shot to your frame. Without a lock the camera
flies to the most active area of the head track.

# 11. The RESULTS and LOG tabs: exchanging machines

## 11.1. The RESULTS tab and the record cards

The top of the RESULTS tab is occupied by three **record cards**:
"Longest run" (the steps record), "Most patterned" (the maximum pattern
complexity) and "Densest" (the ones-density record). During the
enumeration and the hunt they update in real time and show the carpet
thumbnail of the leader; a click on a card instantly opens the leader
in the inspector together with the carpet.

Below — the table of the last run. The sorting is changed by the list
on the right: "by steps", "by ones", "by pattern complexity". A double
click on a row opens the machine in the inspector. The buttons on the
right: **★** — add the selected machine to the favorites; **Score
complexity** — compute the scores for the rows where they are not yet
computed; **Copy TNF** — the machine string into the clipboard;
**Export TNF…** — save to a file; **To inspector** — the same as a
double click.

**Table 14. Columns of the results table**

| **Column**      | **Contents**                                                                                                                                  |
|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| \#              | The row number in the current sorting.                                                                                                        |
| machine         | The transition table in TNF notation (1RB1LB\_…); you can read it with the cheat sheet from section 14.                                       |
| steps           | How many steps the machine made before halting (tens of millions for the record holders).                                                     |
| ones            | How many ones are on the tape at the moment of halting.                                                                                       |
| verdict         | HALT / CYCLE / ESTIMATE and others — the full list in section 12.                                                                             |
| pattern complexity | The integral geometry score with the ●○ stars (the place in the list): pattern entropy, head reversals, L2/L3 jumps. "—" means the score is not computed yet. |
| L2/L3           | How many second- and third-level jumps were found in the machine.                                                                             |
| entropy         | A measure of the carpet's "colorfulness": 0 — a monotonous pattern, higher — more complex.                                                    |

<img src="media/image7.png"
style="width:5.83333in;height:3.64583in" />

*Figure 7. The RESULTS tab: the record cards and the BB(4) enumeration
outcome — the top-10 by steps, the leader halted on step 107 with 13
ones*

## 11.2. The LOG tab

The log is the full diary of the program, useful both for self-control
and for bug reports. The lines are colored by event type: gray —
information, green — successes, amber — warnings, red — errors; blue,
teal and purple — the enumeration, hunt and render/replay events
respectively. The buttons on top: **Save .txt** — the diary of the
whole session to disk; **Clear** — erase.

The text can be copied: select with the mouse and press Ctrl+C, or
Ctrl+A — select all, or a right click — a menu with "Copy selected",
"Copy all", "Copy the line under the cursor" and "Save the log to a
file…". Scrolling up does not "jerk" with new lines — reading the old
records is comfortable.

## 11.3. Favorites: favorites.tnf

What you found should not vanish when the program closes. The **★**
button next to the replay remote (or in the RESULTS for the selected
row) adds the current machine to the **favorites** — the favorites.tnf
file next to the program. The favorite machines are visible in the
★ FAVORITES section of the dock and in the preset menu with the "★"
prefix: a click — load into the inspector and the carpet. Up to 20
machines are stored; a right click on the star shows the list from
which a machine can be removed.

## 11.4. TNF files: exporting and importing machines

TNF is the universal text format of machines (the bbchallenge.org
standard). An exported file looks like this: comment lines with the
hash sign (name, date, steps, ones, verdict, origin) and the machine
string itself at the end. Such a file can be pasted into a letter, put
into an archive or imported back.

**Step 1.** Export: the **Export…** button in the MACHINE section
(saves the current machine) or **Export TNF…** in the RESULTS (saves
the selected row).

**Step 2.** Import: the **Import…** button in the MACHINE section.
Paste a string like 1RB0LC\_…, the export text into the window or open
a file with the "From file…" button. The program finds all correct
tables in the text by itself.

**Step 3.** The **canonize states (TNF order)** checkbox renames the
states by order of first use — the machine's behavior does not change,
and the string becomes canonical (as in the bbchallenge database).

**Step 4.** Press **LOAD INTO REPLAY** — the machine goes to the
inspector and the animation starts. Partial tables (with ---) load with
a warning: the bbchallenge database needs a full machine.
# 12. How to read the results: verdicts and numbers

## 12.1. Verdicts

Every verdict of the program is either proven by an actual run or by a
cycle detector, or honestly marked as an estimate. Below is the full
list with the "degree of confidence".

**Table 15. All verdicts of the program**

| **Verdict**                        | **What it means**                                                                                      | **How reliable**                     |
|------------------------------------|--------------------------------------------------------------------------------------------------------|--------------------------------------|
| HALT                               | The machine reached state Z and halted.                                                                | Proven by a direct run.              |
| CYCLE (on-the-spot cycle)          | The full configuration (tape + head + state) repeated exactly — the machine is stuck forever.          | Proven by the cycle detector.        |
| CYCLE_TRANSLATED (translated cycle)| The configuration repeats but "drifts" along the edge of the tape — the growth is infinite and predictable. | Proven by the cycle detector.   |
| OVER (non-halting)                 | In the enumeration: the machine survived the step budget, and the budget is above the record — hence infinite (Brady's theorem). | A theoretical proof. |
| ESTIMATE (compression limit)       | The L2/L3 estimate of the steps grew beyond representable numbers: the machine runs "inconceivably" long. | An honest estimate, not an exact number. |
| LIMIT (step limit)                 | The macro-step budget is exhausted and no verdict was produced.                                        | An open question — neither one nor the other. |
| candidate (step limit)             | In the hunt and the holdouts: the machine survived the fast filter or the budget and was set aside as interesting. | A candidate status, not a proof. |

## 12.2. Where the numbers come from: L1–L3 compression

The program's speed rests on three levels of compression. **L1** — the
accelerator: one macro-iteration performs a whole series of ordinary
steps, which is why even the 47 million steps of the BB(5) champion are
computed in seconds. **L2** notices "jumps" — the head carries a block
of ones across an empty desert of the tape, and such a jump (an RLE
repeat) counts as one action. **L3** — jumps over jumps: arithmetic
progressions of carries, the carry of a block of blocks. That is why
the step counter of the Kropitz machine grows into a power tower: the
L2/L3 extrapolation grows faster than any ordinary number, and the
program honestly switches to the ESTIMATE verdict.

Three more quantities appear in the results and on the SPEED chart.
**speed (machines/s)** — how many machines per second the enumeration
or the hunt processes (hundreds of thousands and more on numba).
**pattern complexity** — the geometry score from sections 10 and 11.1.
**L2/L3 and entropy** — components of that score: the number of jumps
and the "colorfulness" of the carpet.

## 12.3. Reference values for self-checking

**Table 16. References: what the fixed program must produce**

| **Check**                          | **Expected result**                                                                                                          |
|------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Enumeration BB(2), budget 200      | halt 15 machines; instant.                                                                                                   |
| Enumeration BB(3), budget 200      | halt 1,379 machines; the champion — 21 steps, 5 ones.                                                                        |
| Enumeration BB(4), budget 200      | halt 183,983 machines; champion 1RB1LB_1LA0LC_1RZ1LD_1RD0RA — 107 steps, 13 ones; the same machine automatically loads into the inspector. |
| BB(5) records                      | HALT — 47,176,870 steps, 4,098 ones.                                                                                         |
| BB(6) records (Kropitz)            | ESTIMATE (compression limit); an estimate of about 10↑↑15 steps.                                                             |
| Replay of the "Infinite runner" preset | The "recording limit" status — the machine never halts.                                                                  |
| Holdouts, the "Cryptids" preset    | A table of several machines with "candidate (step limit)" verdicts and notes; Antihydra — a partial table.                   |

The match of these numbers is the best answer to the question "but is
everything computed correctly?". The values are verified against the
wiki.bbchallenge.org database, and the program itself reminds them in
the startup log.

# 13. If something went wrong

Almost all launch problems boil down to one cause: the program started
with the wrong Python — the one without the packages or where numba
does not import. The diagnostic sign is always the same: the
Python: version — path line in the log. Below is the full list of
frequent messages and fixes.

**Table 17. Frequent problems and fixes**

| **Symptom (log/screen)**                                                                                | **Cause**                                                                                                                                                | **Fix**                                                                                                                                                                                                           |
|---------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "BB_LAB_FAST.py was found next to the GUI, but the import failed", "Pillow not installed", "numba does not work" | The program was started with the wrong Python (the packages are installed into another one).                                                             | Launch via run_gui_jit.bat — it picks the build itself. Check the "Python: …" line in the log.                                                                                                                    |
| pip says "Requirement already satisfied", but numba still does not import (usually under a \*t build)   | The regular and free-threaded builds sit in one directory: they share site-packages, and numba's binary modules are built for one ABI (cp315 or cp315t). | Install the packages under the build you run: py -3.15 -m pip install --force-reinstall numba "numpy\<2.6" pillow. If the builds share one directory — the second one needs a separate install directory or its own venv. |
| "NumPy is broken — carpet render unavailable" (numpy.\_core.\_multiarray_umath)                         | A broken numpy installation.                                                                                                                             | In the console: py -3.15 -m pip install --force-reinstall --no-cache-dir "numpy\<2.6"                                                                                                                             |
| Pillow present, but ImageTk unavailable / \_imaging import errors                                       | A damaged Pillow installation.                                                                                                                           | py -3.15 -m pip install --force-reinstall --no-cache-dir pillow                                                                                                                                                   |
| "It seems numba does not work on your Python build…"                                                    | Incompatible llvmlite/numba.                                                                                                                             | py -3.15 -m pip install --force-reinstall --no-cache-dir llvmlite numba. If that does not help — the enumeration and the hunt keep working, just slower (the python engine).                                      |
| "A run is already in progress — stop it first"                                                          | The previous computation is still going.                                                                                                                 | Press STOP in the status line and start again.                                                                                                                                                                    |
| "A holdout analysis is running — wait for it to finish or press STOP"                                   | A holdout list analysis is running; two progress bars would conflict.                                                                                    | Wait for the analysis to finish or press STOP, then start the enumeration/hunt.                                                                                                                                   |
| Render: "HEAD LEFT THE WINDOW"                                                                          | The machine drove out of the window width.                                                                                                               | Increase the "window width" (1601/13001) or keep "auto".                                                                                                                                                          |
| "Heatmap is unavailable in symbolic mode"                                                               | The symbolic carpet has no step-by-step visits.                                                                                                          | Switch the carpet mode to "Step-by-step" and repeat.                                                                                                                                                              |
| The first render/enumeration lags up to 10 seconds                                                      | JIT compilation of the kernel (the warm-up did not make it).                                                                                             | Wait — everything after that is instant. If the log says "JIT warm-up: warmup failed…", send the whole log to the author.                                                                                          |
| "Step sound unavailable: neither winsound nor simpleaudio/sounddevice"                                  | No sound backend (Linux/macOS).                                                                                                                          | pip install simpleaudio (or sounddevice). On Windows the sound is built in — if it does not work, send the log.                                                                                                   |
| No MP4 in the animation dialog                                                                          | imageio and imageio-ffmpeg are not installed.                                                                                                            | pip install imageio imageio-ffmpeg. GIF is always available (only Pillow is needed).                                                                                                                              |
| "Table rejected: …" when entering your own machine                                                      | An error in the table notation.                                                                                                                          | Check section 14: 6 characters per state, the \_ separator, Z — stop.                                                                                                                                             |
| "A partial table with '---' cannot be replayed directly"                                                | The table has unset transitions.                                                                                                                         | Fill in the transitions or import a full machine.                                                                                                                                                                 |

To report a problem, open the drawer and on the LOG tab press
**Save .txt**: the file will contain the Python version, the module
states and the error text — enough for a diagnosis. The **check_env.bat**
utility additionally shows, for every installed Python build, what is
with numba, numpy and Pillow.

# 14. Appendix: the machine notation cheat sheet (TNF)

## 14.1. What the notation consists of

The machine notation is the state strings separated by underscores.
Each string has exactly 6 characters: two triples — the rule for the
"read 0" case and the rule for the "read 1" case. A triple reads as:
which symbol to write, where to shift (L — left, R — right), which
state to go to. The first string describes state A, the second — B, and
so on.

**Table 18. Dissecting the BB(4) champion: 1RB1LB_1LA0LC_1RZ1LD_1RD0RA**

| **Fragment** | **Decoding**                                                              |
|--------------|---------------------------------------------------------------------------|
| 1RB          | A reads 0 → writes 1, goes Right, goes to state B                         |
| 1LB          | A reads 1 → writes 1, goes left, goes to B                                |
| 1LA          | B reads 0 → writes 1, goes left, goes to A                                |
| 0LC          | B reads 1 → writes 0, goes left, goes to C                                |
| 1RZ          | C reads 0 → writes 1, goes right… and Z is STOP: the machine halts        |
| 1LD          | C reads 1 → writes 1, goes left, goes to D                                |
| 1RD          | D reads 0 → writes 1, goes right, stays in D                              |
| 0RA          | D reads 1 → writes 0, goes right, goes to A                               |

## 14.2. Allowed symbols

**Table 19. What can be written in a triple**

| **Triple position** | **Allowed**               | **Meaning**                                                                                                                                 |
|---------------------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| what to write       | 0 or 1                    | The new symbol in the cell under the head.                                                                                                  |
| where to go         | L or R                    | The head shift by one cell left/right.                                                                                                      |
| where to transition | A…F or Z (H also accepted)| The new state; Z is the halting state (HALT). A letter may not "hang in the air": for a 3-state machine only A, B, C and Z are allowed.     |
| the whole triple    | ---                       | The transition is not set (only in the partial holdout tables; the bbchallenge database needs a full machine).                              |

## 14.3. Examples of correct and incorrect notations

**Table 20. Checking notations**

| **Notation**  | **The program's verdict**                                                |
|---------------|--------------------------------------------------------------------------|
| 1RZ0RZ        | Correct: a one-state machine, halts on the very first step.              |
| 1RB1RZ_0LA1RZ | Correct: two states, all transitions defined.                            |
| 1RB0RZ_0LA1CZ | Rejected: state C does not exist in a two-state machine.                 |
| 1RB_0LA1RZ    | Rejected: the first string has 3 characters instead of 6.                |
| 1XB0RZ_0LA1RZ | Rejected: X is not an allowed notation symbol.                           |

## 14.4. A mini-FAQ about the notation

**Why Z and not "halt"?** That is the convention on the
bbchallenge.org site: Z is an ordinary letter in the notation that means
halting. The program also accepts H and converts the notation to Z
itself.

**What is '---' for?** That is how the transitions the simulation never
reached are marked — in the bbchallenge holdout lists. The program
honestly warns that the machine reached the "hole" and its further
behavior is unknown; the symbolic carpet and the replay require a full
table.

**Machines are "different" but behave the same — why?** Renaming states
(A↔B and a permutation of the strings) and mirroring do not change a
machine's behavior. TNF canonization picks one standard notation from
the "twins" — therefore the enumeration never counts the same thing
twice and its halt counters match the official ones.

**Does letter case matter?** On import the notation is normalized: it is
uppercased, H is replaced with Z, extra spaces are removed. But it is
better to write canonically right away — as in the examples of this
cheat sheet.
