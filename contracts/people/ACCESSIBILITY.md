---
contract_id: accessibility
title: Accessibility
version: 2.1.0
status: canonical
layer: people
applies: [ui, web, sites, product, games, film players]
triggers: [ui, frontend, web page, page, form, screen, button, menu, modal, dialog, navigation, keyboard, screen reader, contrast, zoom, layout, accessibility, a11y, website, orientation, notch, safe area, cutout, tv, television, touchscreen, tablet]
rationale: The default product already works for people with different vision, motor control and assistive technology; preferences may add comfort but never lower the floor.
---

<!-- contract-receipt: gable-fable-sail -->

# Accessibility

## In short

The default product already works for different vision, movement and assistive
technology. Preferences may add comfort; nothing may drop below this floor
(see the floor, rule 14).

## Applies when

- You build or change any human-facing surface: web page, app screen, form,
  control, badge or site.
- Rules 16 to 19 are about screen shapes and ways of input. They apply to
  web UIs, sites, browser games and film players. They do not apply to a
  CLI (the terminal sets its own size) or an API.
- Not this contract's job: how loud motion or sound is (see sensory-safety);
  when a surface may interrupt (see attention-and-quiet); theme mechanics
  (see themes-and-personalization).

## Rules

1. **Keyboard first-class.** Every function is reachable and operable with the
   keyboard alone; nothing traps focus; Escape closes overlays.
2. **Focus visible.** A clear focus indicator follows reading order and is
   never removed for looks.
3. **Targets at least 44×44 CSS px.** Icons may look smaller; hit areas may
   not. Preferences may grow targets, never shrink them below this.
4. **Meaning in words.** Never carry status or meaning by color, icon,
   position, glow or expression alone; every status has a text label.
5. **Real structure.** Heading levels in order, none skipped; landmarks
   (`header`, `nav`, `main`); a skip-to-content link as the first focusable
   element.
6. **Honest names.** Every meaningful control has a real accessible name and
   every input a real label; prefer native controls (`button`, `dialog`,
   `details`) over invented ones.
7. **Errors explain.** Error and validation messages name what failed, what
   still works, and what to do next.
8. **Zoom never blocked.** Browser zoom and text scaling are never disabled;
   at 200% zoom the layout reflows with no clipping, truncation or page-level
   horizontal scrolling. On web UIs this is a release gate checked in a real
   browser.
9. **Text wraps, not clips.** Keep line lengths readable; meaningful text wraps
   instead of being cut off, and anything truncated is reachable in full
   elsewhere.
10. **Scroll inside the table, not the page.** Dense tables may scroll
    sideways inside their own labeled region; the page itself never does.
11. **System modes welcomed.** Honor platform high-contrast and forced-colors
    modes: add borders and separation on top of system colors, never fight
    them; aim contrast at a comfortable band, not just the minimum.
12. **Destructive actions named.** Say the verb and the consequence ("Delete 3
    files"), never "OK" or "Yes"; confirmations start focus on the safe action.
13. **No fine-motor demands.** Nothing essential requires hover, drag,
    double-click or precise movement; every drag has a button or menu
    alternative.
14. **Dialogs behave.** Modal dialogs trap focus, make the background inert,
    close on Escape and return focus to the control that opened them.
15. **No "accessibility mode".** Preferences tune an already-accessible
    product; no combination of settings may lower this floor.
16. **Any way up.** Portrait and landscape both work. Nothing locks the
    screen to one orientation unless that orientation is essential (a
    piano keyboard, a cheque, slides made for a television), and the
    reason is written beside the lock.
17. **Safe areas respected.** On screens with a notch, rounded corners or
    a cut-out, text and controls stay inside the safe area. A page that
    draws to the screen's edges (`viewport-fit=cover`), or a full-screen
    game or film player, pads those edges with `env(safe-area-inset-*)`.
    Backgrounds may fill the screen; words and controls never sit under a
    cut-out.
18. **Phone to TV.** One layout works from a phone held upright to a wide
    TV seen from across a room. On a wide screen it uses the width,
    without over-long lines (rule 9) or a small column lost in a corner.
    Text and controls can grow big enough to read from across the room,
    by a room-view setting or by zoom (rule 8). Screens made for a TV,
    such as a game or a film player, start that way.
19. **Touch, pointer and keyboard.** Every flow works by touch alone, by
    mouse or trackpad alone, and by keyboard alone (rule 1), and a person
    can switch between them partway. What a device seems to have
    (`hover`, `pointer` or a touch check) may change sizes and hints,
    never remove a feature. Pinch, swipe and other gesture paths also
    have a single-tap way (see rule 13).

## Examples

- A screen reader says "Status: needs attention, certificate expires in 2
  days" — not "red dot".
- At 200% zoom on a narrow window, a settings form stacks into one column and
  everything still works.
- Not: focus outlines removed for a cleaner look; an `aria-label` that reads
  "button".

## Why

These are engineering requirements, stated without anyone's personal history,
and they cover real common conditions — limited vision, motor differences,
screen readers, fatigue — plus keyboard-heavy power users and automation. Built
into the default they serve everyone at once; bolted on later as a separate
"accessible mode", they quietly rot.

## You're done when

- A keyboard-only walkthrough of the main flows completes with no dead ends.
- Every status reads as text; nothing depends on color or position alone.
- Real browser at 200% zoom: no clipping, no page-level horizontal scroll.
- An automated scan (axe-class) reports zero serious/critical issues.
- No preference combination can lower the floor — structurally impossible,
  not promised.
- A phone turned both ways partway through the main flow still finishes
  it; any orientation lock has its reason written beside it.
- On a phone with a notch or cut-out, no text or control sits under it.
- The main screens fit a phone held upright, and on a TV, in room view or
  zoomed, they read from across a room.
- The main flow finishes by touch alone, mouse alone and keyboard alone.

## Machine notes

- Accessibility semantics (motion, contrast, text scale, target size) are
  core-owned state or schema; a theme consumes them and never owns them.
- Automated scans are proxies; the real-browser zoom/reflow check stays a
  release gate for web UIs. A machine runs it, so no person has to: a
  browser test on the release build opens the main screens at 640 CSS px
  wide (a 1280 px window at 200% zoom) and at 320 CSS px (SC 1.4.10), and
  fails on page-level sideways scroll, a control outside the viewport, or
  text cut off by its box. The result is recorded with the release. A
  person's own report on zoom is welcome as an invited check, recorded
  apart (working-together, rule 16).
- Rule 3's 44×44 CSS px is stricter than WCAG 2.2 SC 2.5.8 (24×24 CSS px,
  level AA). It uses the size of SC 2.5.5 (level AAA) without that
  criterion's exceptions. It stays 44; a lower outside minimum never
  lowers it.
- Record a result as "checked against SC 1.3.4 on 2026-12-19", never as a
  conformance claim. Machine-checked and person-checked results are
  recorded apart.

Checks for rules 16 to 19, one cheap automated check and one human check
each. Human checks need a person with the device in hand; any helper can
do them, and this contract never requires the project owner to.

| Rule | Automated check | Human check |
|---|---|---|
| 16 | A browser test runs the main flow in a phone-sized viewport upright and turned sideways; a source search finds every `screen.orientation.lock(` call and every web app manifest `orientation` other than `any` (`natural` may not rotate), and fails each one with no reason written beside it; an essential lock with its reason passes. Checks SC 1.3.4. | Human check, "turn-it test": a person turns a real phone both ways partway through the main flow and finishes it. |
| 17 | A lint fails when a page sets `viewport-fit=cover` and its fixed or sticky edges do not use `env(safe-area-inset-*)`. | Human check, "notch check": a person opens each main screen on a phone with a notch or cut-out, both ways up, and confirms no text or control sits under it. |
| 18 | A browser test at 320 CSS px wide, and at a wide 16:9 viewport the project names (for example 1920×1080 CSS px) with room view or 200% zoom on, fails on page-level sideways scroll, a control outside the viewport, or body text below the project's recorded room-view size. | Human check, "sofa check": a person views the main screens on a TV from across a room, in room view or zoomed, reads every label and can see where focus is. |
| 19 | One browser test runs the main flow three times: taps only (touch emulation), mouse only, keyboard only. Checks SC 2.5.1, and SC 2.5.6 (level AAA). | Human check, "switch-hands check": a person on a touchscreen laptop or a tablet with a keyboard finishes the main flow, moving from touch to keyboard to mouse partway. |

Sources (read 2026-12-19):

- W3C, "Web Content Accessibility Guidelines (WCAG) 2.2", Recommendation
  12 December 2024, https://www.w3.org/TR/WCAG22/: SC 1.3.4 Orientation
  (AA; a piano application, a bank check and slides for a television are
  its examples of essential), SC 1.4.10 Reflow (AA, 320 CSS px), SC 2.5.1
  Pointer Gestures (A), SC 2.5.5 Target Size (Enhanced) (AAA, 44 CSS px),
  SC 2.5.6 Concurrent Input Mechanisms (AAA), SC 2.5.8 Target Size
  (Minimum) (AA, 24 CSS px).
- CSS Environment Variables Module Level 1, Editor's Draft 3 November
  2026, https://drafts.csswg.org/css-env-1/: `safe-area-inset-top`,
  `-right`, `-bottom` and `-left` mark the rectangle where all content is
  visible on a non-rectangular display.
- MDN, "env()", https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/env,
  and "viewport meta", https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta/name/viewport:
  with `viewport-fit=cover`, use the safe area inset variables so content
  does not end up outside the display.
- MDN, "orientation" (web app manifest),
  https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest/Reference/orientation:
  `any` rotates freely; with `natural` the app "may or may not rotate".
