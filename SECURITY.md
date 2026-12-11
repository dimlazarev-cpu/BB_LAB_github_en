# Security Policy

## Supported versions

| Version | Support |
| --- | --- |
| 6.x (interface v6, core v4.2) | yes |
| ≤ 5.x | on request only |

## Reporting a vulnerability

This is an offline desktop application with a modest attack surface,
but please report problems privately anyway:

1. GitHub → **Security → Report a vulnerability** (a private advisory,
   the preferred channel); or
2. an issue without details (marked "security") — details will be
   published after the fix.

## What counts as a vulnerability

- arbitrary code execution through imported **TNF files and holdout
  lists** (machines are parsed by the core parser);
- overflow/crash of the core on specially crafted transition tables
  (partial `---`, huge step budgets);
- writing files outside the program folder (`favorites.tnf`, PNG/GIF/MP4
  exports, CSV, logs);
- unsafe operations in the `.bat` launchers (interpreter discovery,
  package installation).

## What does not count

- "numba does not import under my Python build" — that is the regular
  diagnostics (`check_env.bat`, `numba_probe.py`, the "If something
  breaks" section of README.txt);
- slow computations / out-of-memory on huge step budgets — open an
  issue and we will discuss limits.

We reply to reports within 7 days; after confirmation we ship a fix
and credit you (unless you prefer otherwise).
