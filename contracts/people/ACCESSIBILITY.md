---
contract_id: accessibility
title: Accessibility
version: 2.2.0
status: canonical
layer: people
applies: [ui, web, sites, product, games, film players]
triggers: [ui, frontend, web page, page, form, screen, button, menu, modal, dialog, navigation, keyboard, screen reader, contrast, zoom, layout, accessibility, a11y, website, orientation, notch, safe area, cutout, tv, television, touchscreen, tablet, image, images, picture, icon, alt text, chart, diagram, caption, captions, subtitles, transcript, video, audio]
rationale: The default product already works for people with different vision, motor control and assistive technology; preferences may add comfort but never lower the floor.
---

<!-- contract-receipt: aster-tundra-dovetail -->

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
- Rules 20 to 22 apply wherever a surface shows pictures, plays recorded
  sound or video, or sets its own colours.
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
20. **Pictures have words.** Every image, icon or other non-text content
    that carries meaning has a text alternative that serves the same
    purpose: what it shows or does, never a file name. A picture that is
    only decoration is marked so assistive technology skips it
    (`alt=""`). A chart or diagram also gives its data or its point in
    text nearby.
21. **Captions and descriptions.** Recorded video with sound has captions
    that are in time and complete: the words, who is speaking when that
    is not clear, and the sounds that matter. Recorded audio alone has a
    transcript. When the pictures carry meaning the sound does not, such
    as a scene told only by gesture, there is audio description or a
    full text alternative.
22. **Contrast at least the minimum.** Text has a contrast ratio of at
    least 4.5:1 against its background, and large text (at least 18
    point, or 14 point bold) at least 3:1. The parts of a control, a
    focus indicator or a graphic that a person needs to see have at least
    3:1 against what is next to them. This is the least, never the aim:
    rule 11's comfortable band stays the target, and every mode,
    preference and theme keeps to these numbers (rule 15).

## Examples

- A screen reader says "Status: needs attention, certificate expires in 2
  days" — not "red dot".
- At 200% zoom on a narrow window, a settings form stacks into one column and
  everything still works.
- Not: focus outlines removed for a cleaner look; an `aria-label` that reads
  "button".
- A film's captions say "[soft piano]" and name the puppet who speaks from
  off-screen; a button drawn as a felt bee is read as "Home", and the felt
  border around it is skipped.
- Not: grey hint text at 2.9:1 because it "looks calmer", or alt text that
  reads "IMG_4021.png".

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
- Every picture that carries meaning has words that say what it is for,
  and decoration is skipped.
- Every recorded video with sound has captions, and recorded audio alone
  has a transcript.
- Text meets 4.5:1 (3:1 for large text) and the parts of controls 3:1, in
  every mode and theme.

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
- Rule 20 aims at SC 1.1.1 Non-text Content (A), including its decoration
  exception. Rule 21 aims at SC 1.2.1, 1.2.2 and 1.2.3 (all A). Not
  drafted: SC 1.2.4 Captions (Live) and SC 1.2.5 Audio Description
  (Prerecorded) (both AA); rule 21 allows a full text alternative where
  1.2.5 asks for audio description.
- Rule 22 uses SC 1.4.3 Contrast (Minimum) (AA) for text and SC 1.4.11
  Non-text Contrast (AA) for controls and graphics, with their exceptions
  (inactive controls, pure decoration, logos). It sets only the floor of
  rule 11's band; SC 1.4.6 (AAA, 7:1) is not required. Large text in CSS:
  18 pt is 24 px and 14 pt is about 18.7 px, since CSS fixes 1in at 96px
  and 72pt; WCAG asks authors to check the fonts in use.
- Record a result as "checked against SC 1.3.4 on 2026-12-19", never as a
  conformance claim. Machine-checked and person-checked results are
  recorded apart.

Checks for rules 16 to 22, one cheap automated check and one human check
each. Human checks need a person with the device in hand; any helper can
do them, and this contract never requires the project owner to.

| Rule | Automated check | Human check |
|---|---|---|
| 16 | A browser test runs the main flow in a phone-sized viewport upright and turned sideways; a source search finds every `screen.orientation.lock(` call and every web app manifest `orientation` other than `any` (`natural` may not rotate), and fails each one with no reason written beside it; an essential lock with its reason passes. Checks SC 1.3.4. | Human check, "turn-it test": a person turns a real phone both ways partway through the main flow and finishes it. |
| 17 | A lint fails when a page sets `viewport-fit=cover` and its fixed or sticky edges do not use `env(safe-area-inset-*)`. | Human check, "notch check": a person opens each main screen on a phone with a notch or cut-out, both ways up, and confirms no text or control sits under it. |
| 18 | A browser test at 320 CSS px wide, and at a wide 16:9 viewport the project names (for example 1920×1080 CSS px) with room view or 200% zoom on, fails on page-level sideways scroll, a control outside the viewport, or body text below the project's recorded room-view size. | Human check, "sofa check": a person views the main screens on a TV from across a room, in room view or zoomed, reads every label and can see where focus is. |
| 19 | One browser test runs the main flow three times: taps only (touch emulation), mouse only, keyboard only. Checks SC 2.5.1, and SC 2.5.6 (level AAA). | Human check, "switch-hands check": a person on a touchscreen laptop or a tablet with a keyboard finishes the main flow, moving from touch to keyboard to mouse partway. |
| 20 | The axe-class scan fails on an image with no text alternative or a control with no name, and a source search fails on alt text that is a file name. Checks SC 1.1.1, and SC 4.1.2 for the control with no name (as rule 6 does). A scan finds missing words, not wrong ones. | Human check, "say-it check": a person hears the main screens with a screen reader, or reads the list of alt texts, and says whether each one tells what the picture is for. |
| 21 | A build check fails when a shipped video with sound has no caption track, or recorded audio has no transcript beside it. Checks SC 1.2.1 and 1.2.2; it cannot tell whether the captions are right. | Human check, "sound-off check": a person watches with the sound off and captions on, and says whether they could follow it. |
| 22 | The axe-class scan's text-contrast rule, plus a token check that every text and background pair, and every control-edge pair, meets its ratio in each mode and theme. Checks SC 1.4.3, and SC 1.4.11 through the token check. | Human check, "daylight check": a person reads the main screens on a phone in bright light or at low brightness, and says what was hard to read. |

Sources (read 2026-12-19):

- W3C, "Web Content Accessibility Guidelines (WCAG) 2.2", Recommendation
  12 December 2024, https://www.w3.org/TR/WCAG22/: SC 1.3.4 Orientation
  (AA; a piano application, a bank check and slides for a television are
  its examples of essential), SC 1.4.10 Reflow (AA, 320 CSS px), SC 2.5.1
  Pointer Gestures (A), SC 2.5.5 Target Size (Enhanced) (AAA, 44 CSS px),
  SC 2.5.6 Concurrent Input Mechanisms (AAA), SC 2.5.8 Target Size
  (Minimum) (AA, 24 CSS px). Read again the same day for rules 20 to 22:
  SC 1.1.1 Non-text Content (A; "pure decoration" can be ignored by
  assistive technology), SC 1.2.1 to 1.2.3 (A), SC 1.2.4 and 1.2.5 (AA),
  SC 1.4.3 Contrast (Minimum) (AA; 4.5:1, large-scale text 3:1), SC 1.4.6
  Contrast (Enhanced) (AAA; 7:1 and 4.5:1), SC 1.4.11 Non-text Contrast
  (AA; 3:1 against adjacent colours), and the glossary's "large scale
  (text)": at least 18 point or 14 point bold.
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
