# Neighbourly pilot: one site and one game

> Status: DRAFT proposal, 2026-12-19. The site and game are DECIDED (owner, 2026-12-19); the rest is for the
> owner's review. It adds no rule and starts nothing on its own. It tries the three draft changes in
> [NEIGHBOURLY.md](../NEIGHBOURLY.md) (speed budget, screen shapes and input, affordability) on real releases
> before anyone proposes them for the floor.

## The question

Do the three draft rules catch real problems, at a cost worth paying? One release of one site and one game should
show it. Nothing here is a new report: the pilot adds three rows to the offer receipt each release already gets
(uat-harness `docs/offer-receipt.md`).

## The picks

**DECIDED (owner, 2026-12-19): the portfolio front door and Spool.** The owner's answer on the decision card
was "Portfolio front door + Spool", the recommended option. Alternatives not chosen:

- Project Home and Epoch, the other option on the same card.
- The story reader and a private game prototype, suggested by a reviewer.

**Site: the portfolio front door** (`portfolio`, branch `dev` at `5154d7bf`).
- Why: it is public, so strangers arrive on phones and data plans nobody here chose.
- Already measured: a page-weight budget in CI (`door/budgets.json`: the front page's first view 300,000 bytes and
  whole page 450,000 bytes, uncompressed, fonts counted; `scripts/page_weight.py --check` in site-smoke), and axe
  for WCAG 2.2 A and AA at desktop and phone size (`tests/a11y.mjs`), a proxy, not a conformance check.
- Not measured yet: speed on a named slow device; safe areas and orientation (only the comics player's CSS
  mentions them).
- Why not Project Home: it is used every day, but it is private, so the affordability
  rule would test less there.

**Game: Spool** (`felt-rpg`, `play/spool-first-block/`, main at `0946957`).
- Why: it already plays on a phone, a laptop and a 65-inch TV.
- Already measured: `scripts/bench.mjs --gate` fails a desktop p95 frame time over 16.7 ms at worlds 1, 4 and 8,
  an integrated-GPU p95 over 33.3 ms at worlds 1 and 4, or a precache over 4 MB (`GATES`, line 36). Safe areas and
  orientation are handled in `viewport.js` and covered by `test/viewport.test.mjs`.
- Not measured yet: the TV and tablet sizes are reported, never gated, and the city world is reported only ("its
  gate is the owner's to set", line 51).
- Why not Epoch: it is public, but it has fewer checks to build on.

## Where they stand today

`playnice check .` on 2026-12-19 (run with `tools/playnice/playnice` from this repo). These are the tool's flags,
not confirmed bugs: many are in `archive/` or in tests. Sorting them is part of the pilot. The commits, paths,
counts and budgets for portfolio, felt-rpg and uat-harness are copied from those repositories and cannot be
checked from this one: re-run each named command at the commit named before recording any receipt row.

| Repo at commit | State | Flags |
|---|---|---|
| felt-rpg `0946957` | fix needed | HTML basics healthy (47 pages); no Play-Nice block in AGENTS.md; 69 `innerHTML` spots; 4 private-address strings in Theater Night server tests; no adoption manifest |
| portfolio `5154d7bf` | fix needed | no Play-Nice block; 6 HTML problems; 258 `innerHTML` spots; 8 private-address or domain strings, mostly in `archive/`; no adoption manifest |

## What the pilot does, per release

1. Sort the `playnice check` flags into real and not real, and fix only what the release touches.
2. Run the checks that already exist (page weight and axe; `bench.mjs` on the igpu and desktop tiers). These are
   not the draft rules' budgets: `door/budgets.json` counts page weight uncompressed, and neither it nor
   `bench.mjs` is in `.project/budgets.json`. Record them as extra proxies, and leave the affordability rule 3 and
   speed rule 1 rows UNKNOWN or NOT RUN until measured as those rules define.
3. Add three rows to the release's offer receipt, one per draft rule. Each row says PASS, FAIL, UNKNOWN,
   NOT RUN or NOT APPLICABLE (the last two with a reason) and names the check that produced it. Machine results,
   person checks and reports from players or visitors go in separate fields; none counts as another. A
   slowed-down desktop is a proxy, never "an old phone".
4. The owner is not asked to test, and neither is any player or visitor. The human checks the draft rules name
   need a person with the device in hand, and any helper can do them; if nobody does, the row says NOT RUN. If a
   player or visitor tells us something, it goes in the receipt as their report, about their own experience, with the
   engineering lesson kept and the personal reason dropped (public and private 9).

## How we know it worked

- **Escaped defects:** problems a person found in the 14 days after the release that one of the three rules should
  have caught. Count them against the release before.
- **Cost:** minutes spent on the three new rows, inside the receipt's existing 45-minute budget.
- One release each is a small sample. It can show that a rule catches something, or costs too much. It cannot prove
  a rule prevents problems.

## After one release of each

Keep, change or drop each rule, with the receipts as evidence. A kept rule then goes through the contracts' usual
review. Contract files are code-owned, so a merge waits for the owner's tap.

## Needs the owner

- Any merge of the draft contracts.
- The portfolio's deploy stays her tap, as now. The pilot deploys nothing of its own.
