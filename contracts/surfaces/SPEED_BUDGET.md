---
contract_id: speed-budget
title: Speed Budget
version: 1.0.0
status: canonical
layer: surfaces
applies: [ui, web, sites, games, film players]
triggers: [page load, load time, first paint, first view, lcp, inp, core web vitals, web vitals, frame rate, frame time, fps, jank, stutter, input lag, speed budget, performance budget, page weight, bundle size, lighthouse, game, browser game, video player, film player, reference device]
rationale: A screen that is slow on an older or cheaper device shuts out the people holding one, so every screen has a written speed budget, measured on a named device and checked on every change.
---

<!-- contract-receipt: bramble-river-jetty -->

# Speed Budget

## In short

Every screen a person waits on has a written speed budget: how soon the
main view is useful, how fast input answers, and how steady the frames
are. Each number says where it was measured: a named device, or a proxy
that says it is a proxy. A check fails when a change goes over budget.

## Applies when

- You build or change a web UI, a site, a browser game or a film player:
  anything a person watches load, taps or plays.
- It does not apply to a CLI, to an agent's work (see bounded-work), or to
  how long an offline render takes. An API has no budget of its own here,
  but a screen that waits on an API counts that wait in its own budget.
- Not this contract's job: what the data costs a person (affordability,
  which keeps its page-weight budget in the same file); how motion looks
  (sensory-safety); zoom, reflow and screen shapes (accessibility).

## Rules

1. Each project records its speed budget in one file, `.project/budgets.json`
   (Machine notes): time to first useful view, input response and, where
   anything moves, frame time. A screen with no budget makes no speed
   claim. (MUST)
2. Every number says where it was measured: a reference device, named by
   make, model and year, or a proxy profile labelled `proxy` with the
   device it stands in for. A throttled desktop is a proxy, never "a cheap
   phone". (MUST)
3. First useful view: the main thing the person came for is on screen and
   readable within budget, from a cold cache on a slow connection. The
   default budget is 2.5 s. (MUST)
4. Input response: every tap, click or key press shows its result, or a
   visible sign it was received, within budget. The default budget is
   200 ms. (MUST)
5. Frame time: where content moves (a game, an animation, scrolling, a
   playing film), frames arrive within budget for the chosen frame rate.
   The default is 16.7 ms a frame for 60 frames a second; a game that aims
   for 30 records 33.3 ms. (MUST)
6. A check catches regressions: on every change, CI measures each budget
   on the proxy profile and fails when a number goes over. A budget may be
   tighter than the default; raising one is a recorded decision with its
   reason, never a quiet edit to make CI green. (MUST)
7. Keep four things apart: the budget (intended), the check that enforces
   it (implemented), the check's last result (machine-checked), and a
   person's last run on the reference device (person-checked). A pass in
   one is never reported as a pass in another. (MUST)

## Examples

- Good: `.project/budgets.json` names a phone about five years old as the
  reference device, and "desktop browser with CPU and network throttling"
  as a `proxy` for it. CI fails a change that takes first useful view from
  1.9 s to 2.8 s on the proxy, and the report says "lab, proxy".
- Good: a browser game records 33.3 ms frames. Its report reads "lab on
  proxy: 95 in 100 frames within budget; person-checked on the reference
  phone on 2026-12-02: no stutter in level 3".
- Bad: "Lighthouse says 98 on my laptop, so it's fast on phones." The
  number has no device and is reported as if a phone had run it. Fails
  rules 2 and 7.

## Why

Speed decides who gets in. A page tuned on a new laptop is not the page an
older phone on a weak signal gets. A number with no device is a guess, and
a budget with no check drifts one small change at a time until someone
gives up waiting.

## You're done when

- `.project/budgets.json` names a reference device and has a budget for
  every measure that applies to the screen.
- CI measures every budget on every change, fails over budget, and passed
  on the latest change.
- The latest report labels every number as lab on proxy, lab on device,
  field or person-checked.
- A person ran the human checks below on the reference device, and the
  date is recorded.

## Machine notes

`.project/budgets.json` (affordability adds its own fields to the same
file):

```json
{
  "reference_device": {"make": "<make>", "model": "<model>", "year": 2021, "browser": "<browser and version>"},
  "proxy": {"label": "proxy", "stands_in_for": "reference_device", "profile": "<browser, CPU and network throttling>"},
  "budget": {"first_useful_view_ms": 2500, "input_response_ms": 200, "frame_time_ms": 16.7},
  "check": "<the command CI runs>",
  "machine_checked": {"date": "YYYY-MM-DD", "on": "proxy", "first_useful_view_ms": 1900, "input_response_ms": 140, "frame_time_ms": 15.2},
  "person_checked": {"date": "YYYY-MM-DD", "on": "reference_device", "checks": ["first-view look"], "result": "<what the person saw>"}
}
```

- `budget` is intended, `check` is implemented, `machine_checked` and
  `person_checked` are results. Keep them in separate fields.
- First useful view: Largest Contentful Paint is the usual measure. If the
  largest element is not what the person came for, say what you time
  instead.
- Input response: Interaction to Next Paint from real visits where the
  project collects them; in CI, a scripted run of the main interactions,
  timed from input to the next frame. Total Blocking Time may stand in only
  when labelled; web.dev calls it a proxy for INP, "not a substitute".
- Frame time: `requestAnimationFrame` timestamps over the busiest minute;
  the budget is met when 95 in 100 frames are within it. For a film
  player, `getVideoPlaybackQuality()` counts dropped frames.
- The defaults are web.dev's "good" thresholds, which it sets for real
  visits at the 75th percentile, split by mobile and desktop. One lab run
  on a proxy is a single sample, not that percentile: report it as lab.

Checks, one cheap automated check and one human check per rule. Human
checks need a person, and some need the reference device in hand; any helper can do
them, and this contract never requires the project owner to.

| Rule | Automated check | Human check |
|---|---|---|
| 1 | CI fails when `.project/budgets.json` is missing, or lacks a number for a measure that applies. | Human check, "budget read-back": someone who did not write the budget says in their own words how fast the main screen should be, and on what. |
| 2 | A schema check fails when `on` is not `reference_device` or `proxy`, or a proxy has no `stands_in_for`. | Human check, "label read": someone reads the latest speed report and confirms every number says device or proxy. |
| 3 | A lab run on the proxy, cold cache, fails when first useful view is over budget. | Human check, "first-view look": a person opens the screen cold on the reference device on a slow connection and notes when the main content was usable. |
| 4 | A scripted run of the main interactions on the proxy fails when any response is over budget. | Human check, "tap test": a person goes through the main flow on the reference device and notes any tap or key that seemed to do nothing at first. |
| 5 | A scripted run of the busiest scene on the proxy fails when fewer than 95 in 100 frames are within budget. | Human check, "busy-scene watch": a person plays the busiest scene on the reference device for two minutes and notes any stutter. |
| 6 | The CI job itself; and CI fails when a budget number rises without a matching entry in `.project/DECISIONS.md`. | Human check, "budget-change review": the reviewer of a change that raises a budget reads the recorded reason and agrees or says why not. |
| 7 | A check fails when a speed report has a number without its kind (budget, lab on proxy, lab on device, field, person-checked). | Human check, "four-way read": someone reads the report and says, for each number, which of the four it is; none borrows another's pass. |

Sources (read 2026-12-19):

- web.dev, "Web Vitals" (updated 2024-10-31), https://web.dev/articles/vitals:
  good is LCP within 2.5 s, INP of 200 ms or less, CLS of 0.1 or less, at
  the 75th percentile, split by mobile and desktop.
- web.dev, "Interaction to Next Paint (INP)" (updated 2025-09-02),
  https://web.dev/articles/inp: thresholds measured in the field; TBT is a
  proxy for INP, "not a substitute".
- web.dev, "Why lab and field data can be different" (updated 2022-07-18),
  https://web.dev/articles/lab-and-field-data-differences: a lab test is
  one device, one network, one location, and may not match the 75th
  percentile of real visits.
- web.dev, "Rendering performance" (updated 2023-12-13),
  https://web.dev/articles/rendering-performance: at 60 refreshes a second
  a frame has 16.66 ms, and page work should fit inside about 10 ms.
- MDN, "HTMLVideoElement: getVideoPlaybackQuality() method",
  https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/getVideoPlaybackQuality:
  returns how many frames have been lost.
