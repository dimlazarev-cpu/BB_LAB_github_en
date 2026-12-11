# How to publish the project on GitHub

> This file is an instruction for the project owner. You may delete it
> from the repository after (or before) the first push — it is not part
> of the program.

## 1. Create the repository

On github.com: **New repository** → name, e.g. `busy-beaver-lab`
→ Public / Private as you prefer → do **not** add README/LICENSE when
creating (they are already in the folder).

## 2. Initialize and push (Windows, from the project folder)

```bat
cd /d e:\BB_N        :: the folder with the program files (BB_LAB_GUI.py etc.)
git init
git add .
git commit -m "BB Lab v6: interface v6, core v4.2, documentation"
git branch -M main
git remote add origin https://github.com/YOUR_LOGIN/busy-beaver-lab.git
git push -u origin main
```

The package in this folder is push-ready as is: code, screenshots,
docs/ and the community files (.github, CONTRIBUTING, CODE_OF_CONDUCT,
SECURITY, CHANGELOG, CITATION.cff, .gitignore, README.md).

## 3. After publishing — three small touches

1. **CITATION.cff**: replace `USERNAME` with your login (one search
   across the files).
2. **Settings → General → Community standards**: GitHub will highlight
   that README/LICENSE/CONTRIBUTING/CODE_OF_CONDUCT/templates are all
   in place — they all come from this package.
3. **About sidebar**: set the description to "A desktop laboratory for
   the Busy Beaver problem: TNF enumeration, JIT machine hunting,
   carpet visualization, bbchallenge holdouts" and add topics:
   `busy-beaver`, `turing-machines`, `bbchallenge`, `numba`, `tkinter`,
   `computational-mathematics`.

## 4. What stays out of the repository (correctly!)

`.gitignore` already excludes:

- `favorites.tnf` — your favorite machines (personal data);
- `__pycache__/`, `*.nbi`, `*.nbc` — Python and numba caches;
- `build/`, `dist/` — PyInstaller artifacts;
- `*.csv`, `*.log` — computation exports.

## 5. If you want to cut a release

```bat
git tag -a v6.0 -m "Interface v6, core v4.2"
git push origin v6.0
```

Or Releases → Draft a new release → attach: the zip of the program
folder and the user guide PDF. In the release notes reuse the same key
numbers as in CHANGELOG (BB(4)=183,983 halt etc.).
