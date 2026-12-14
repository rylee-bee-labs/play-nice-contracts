# CURRENT — play-nice-contracts

> **Live state** (last commit, CI on main, open PRs, recent merges, missions): `lab enter` at session start, or `now-block --print .` from this repo. This file keeps only what a command cannot tell you.

Last refreshed: 2026-12-14. This is a repository snapshot, not live CI, release, or issue state.

## Direction (2026-12-14)

The approved plan remains [Play-Nice, neat](../docs/decisions/2026-10-26-play-nice-neat.md), but its 2.2.0 work is present in this checkout: pack cards (#100), the site generator (#102), and the uv/pipx launcher (#101); the library version is 2.2.0. The 3.0.0 one-command milestone is not verified as started or complete here. (Commits `590f3b3`, `8945798`, `e3a8501`, `2c5a6e4`; `VERSION`.)

## Start here (cold session)

- Read `AGENTS.md`, then `docs/MAINTAINING.md` → "Start here" (proof line,
  change flow, the recipe for changing a contract).
- Branch, pull request, Rylee approves. Never push `main`.

## Verify

- `./tools/check.sh` is the repository's full check; its current result is
  UNKNOWN in this snapshot.

## Generated files

Never edit these by hand: `contracts.lock.json`, the version and status
columns of `CONTRACT_INDEX.md`, the pack cards (`contracts/<pack>/README.md`),
the `play-nice` block in `AGENTS.md`, `playnice-badge.svg`, and anything
between `docsgen` markers. `docs/MAINTAINING.md` → "Generated files" names
the command for each.

## Open decisions (2026-12-14)

The remaining timing and scope questions listed in the decision record (including when to cut 3.0.0) are unverified here. Live open PRs, issues, CI, release publication, and Pages deployment are UNKNOWN; use `lab enter` or `now-block --print .` for live state.
