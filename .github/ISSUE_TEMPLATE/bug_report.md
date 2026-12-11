---
name: Bug report
about: Something computes wrongly or crashes — please fill the template
title: "[bug] short description"
labels: bug
assignees: ''
---

**Version / environment**
- Interface v…, core v… (what does the LOG print at startup?)
- Windows 10/11, Python build (the "Python: …" line from the LOG)
- numba JIT / numpy / python — which engine is active (see the toolbar)

**What happened**
Be precise: expected → actual.
Example: "the BB(3) enumeration must give 1379 halt, gave 1378".

**How to reproduce**
1. Mode "2 · Search & Records" → …
2. Parameters: number of states …, threshold …, seed …
3. …

**Machine (if the bug is tied to a specific table)**
```text
1RB…_1RC…_…   (TNF notation: Z = halt, --- = undefined transition)
```

**Full log**
LOG tab → "Save .txt" → paste the file contents or attach it. The file
already contains the Python version and the error text.

**Screenshot / carpet**
If it is visual — attach a snapshot or an exported carpet PNG.
