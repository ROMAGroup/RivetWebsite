# RivetWebsite

The public website for Rivet, ROMA's engineering intelligence GitHub App
(RivetGA). It tells people what Rivet does and how to install it. The app
itself lives in [ROMAGroup/Rivet](https://github.com/ROMAGroup/Rivet).

Org context: read https://github.com/ROMAGroup/About/blob/main/AGENTS.md first.
How to work: follow https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/AGENTS.md
in this repo, including its web pages (areas/web.md, areas/ui.md). Rules below
only add to or override it.
Cross-repo rules: https://github.com/ROMAGroup/About/blob/main/working-across-repos.md
Every PR: run Rivet's change passport first ([rivet.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/rivet.md)), then
review it with a fresh subagent, record the verdict and merge with the handbook's
`tools/merge_pr.py` ([review-before-merge.md](https://github.com/ROMAGroup/DevelopmentHandbook/blob/main/standards/review-before-merge.md)).

This file is the single source of truth for agent instructions in this repo.
`CLAUDE.md` and `GEMINI.md` only import it. Edit this file, never those two.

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
