# RivetWebsite

The public website for Rivet, ROMA's engineering intelligence GitHub App
(RivetGA). It tells people what Rivet does and how to install it. The app
itself lives in [ROMAGroup/Rivet](https://github.com/ROMAGroup/Rivet).

How ROMA works: read
https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/AGENTS.md first. It is
enough to start, and says when to open more. This file adds to it.
Only this file holds agent instructions here; `CLAUDE.md` and `GEMINI.md`
import it.

## Status
No site yet: a README, the licence and the Rivet logo in `assets/`.
CI runs the handbook's repo-standard and ci-budget checks and the review gate.

## Build and test
```sh
python3 <DevelopmentHandbook checkout>/tools/repo_standard.py .
```

## Layout
| Path | What goes there |
|------|-----------------|
| `assets/` | Images the site uses, such as `rivetlogo.png`. |
| `.github/workflows/` | CI (`ci.yml`) and the review gate (`review-gate.yml`). |

## Repo-specific rules
- Source-available, all rights reserved (see LICENSE), matching Rivet.
- Never put a RivetGA private key, webhook secret or server address in this
  repo. Reason: the repo is public and they control the App.
