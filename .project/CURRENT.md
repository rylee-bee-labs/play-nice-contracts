# CURRENT — play-nice-contracts

> **Live state** (last commit, CI on main, open PRs, recent merges, missions): `lab enter` at session start, or `now-block --print .` from this repo. This file keeps only what a command cannot tell you.

Notes below are hand-written: decisions in flight, why something is paused, what to read first.
Last refreshed: 2026-12-22.

## Direction

The plan is [docs/decisions/2026-10-26-play-nice-neat.md](../docs/decisions/2026-10-26-play-nice-neat.md):
2.1.0 tidy and self-running, 2.2.0 pack cards + site + uv install, 3.0.0 one
command. Check its status line before starting milestone work. 2.1.0 and 2.2.0
have shipped: v2.2.0 (2026-10-30) is the latest release, with pack cards (#100),
the site (#102) and the uv/pipx launcher (#101). No 3.0.0 release exists yet
(`gh release list`).

Work merged since 2.2.0 waits for the next release: the floor is 1.1.0 (#111),
and #120 and #121 added the `speed-budget` and `affordability` contracts and new
or changed rules in four others. `CHANGELOG.md` lists it under the hand-written
`## [Unreleased]`.

## Start here (cold session)

- Read `AGENTS.md`, then `docs/MAINTAINING.md` → "Start here" (proof line,
  change flow, the recipe for changing a contract).
- Branch, then pull request. Files listed in `.github/CODEOWNERS` need Rylee's
  approval; everything else merges on green CI plus an independent review.
  Never push `main`.

## Verify

- `./tools/check.sh` must print `CHECK: PASS`; it runs CI's library checks.
- Cloud sessions get pytest, pytest-xdist and pyyaml from the SessionStart
  hook (`.claude/hooks/session-start.sh`); elsewhere, `pip install` them.

## Generated files

Never edit these by hand: `contracts.lock.json`, the version and status
columns of `CONTRACT_INDEX.md`, the pack cards (`contracts/<pack>/README.md`),
the `play-nice` block in `AGENTS.md`,
`playnice-badge.svg`, and anything between `docsgen` markers. The table in
`docs/MAINTAINING.md` → "Generated files" names the command for each.

## Open decisions

Rylee decides; delete a line when it is settled. Settled on 2026-10-26 and
merged: #87 to #91 (enforcement, bump, scanner hash, setup hook, contract
wording and triggers, one default set, status words, shared helpers). The
leftover branch `claude/release-v2.0.0-target` is gone (GitHub returned 404 for
it on 2026-12-14).

- **Plan questions** in docs/decisions/2026-10-26-play-nice-neat.md: when to
  cut 3.0.0, milestone issues. (How a uv/pipx install finds the contracts was
  settled when #101 merged on 2026-10-27: it fetches them.)
  GitHub Pages is on: its source is GitHub Actions, and the site answered 200
  on 2026-12-14.
- **Small follow-ups seen in review, not yet asked:** `human`/`service` role
  sets could include the four everyone basics; `playnice work` still prints
  its own status words; `playnice check` reads only `.contracts/adoption.yaml`
  (not `.project/contracts/`); `index --write` could also repair Title and
  Purpose cells.
