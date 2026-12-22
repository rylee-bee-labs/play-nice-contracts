# The Neighbourly Software Estate

<p align="center"><strong>A Declaration of Interdependence</strong></p>

> **Placeholder: the estate crest goes here.** The approved crest, the badge
> "Imperium Ridiculum Rylee Apis" (The Ridiculous Rylee-Bee Empire), from the
> 18 December file "Imperium Ridiculum Bee Badge.png", is not in this repository
> yet. Add the owner's original here, with its alt text. Do not redraw or generate
> a stand-in.

<p align="center"><img src="images/neighbourly/motto-badge.jpg" alt="Motto badge in embroidered felt on purple: a smiling bee in a gold crown sits on a stack of books under rainbows, a crescent moon and stars, among a film reel, a spool of thread, a clapperboard, a paintbrush, a mug and a game controller." width="200"></p>

> *Lepidum sine necessitate, mire rigorosum.*<br>
> Unnecessarily charming. Surprisingly rigorous.

> **Status: DRAFT for the owner's review, 2026-12-19. Working title. Not canon.**
> This page adds no rules. Each article says why, in plain words, and then points at
> the numbered rules that already do the work. Where a rule was missing when this page
> was drafted, it says so, and points at the rule that fills the gap now: every draft
> named here landed on `main` on 2026-12-19 (#120 and #121). If this page and a
> contract ever disagree,
> the contract wins: this page is the heart view of the same truth
> ([floor, rule 13](../contracts/everyone/FLOOR.md#rules)).

<div markdown="1" style="break-inside: avoid">

## Preamble

Software can hurt people quietly, by default, at scale. A page that can't be zoomed,
a game that needs two hands, a form that loses your work, a bill you didn't expect.
Nobody here works alone and nobody uses software alone. We depend on each other,
and we build like it.

</div>

The word in the title is borrowed with thanks. *Interdependence* and *collective
access* are the eighth and ninth of the
[10 Principles of Disability Justice](https://sinsinvalid.org/10-principles-of-disability-justice/),
written by Sins Invalid and first posted on 17 September 2015.¹

<div markdown="1" style="break-inside: avoid">

## How to read an article

- **The heading** is the promise, in our own silly words.
- **Means** is the promise in plain words.
- **Held by** lists the rules that already enforce it.
- **Gap** names a rule that was missing when this page was drafted, and the rule
  that fills it now.
- **Gap, not drafted** means no rule exists yet.
- **WCAG** points at the criterion-by-criterion table; we claim no conformance.
- *(new)* marks an article added in this draft.

</div>

<div markdown="1" style="break-inside: avoid">

## The Articles

### I. Democracy Demands Accessibility

**Means:** everyone can use it, by keyboard, screen reader, zoom or touch. Switch
access is not named in the rules; it rides on keyboard and touch (accessibility 1
and 19).

**Held by:** [floor 14](../contracts/everyone/FLOOR.md#rules) "Everyone can use it";
[accessibility](../contracts/people/ACCESSIBILITY.md#rules), including
44×44 CSS px targets, meaning in words, 200% zoom with reflow, and "No accessibility mode".

**Gap:** pictures without words, recorded media without captions, and no contrast
number. Filled by [accessibility](../contracts/people/ACCESSIBILITY.md#rules) 20
"Pictures have words", 21 "Captions and descriptions" and 22 "Contrast at least
the minimum".

**WCAG:** no conformance claim. [Accessibility targets, criterion by
criterion](#accessibility-targets-criterion-by-criterion) lists the WCAG 2.2
success criterion each rule aims at and how each is checked.

</div>

<div markdown="1" style="break-inside: avoid">

### II. The People Demand Performant Rendering

**Means:** it keeps up while you use it (taps answer, scrolling and motion stay
smooth) on the devices people actually own, not only on ours.

**Held by:** [speed budget](../contracts/surfaces/SPEED_BUDGET.md#rules).

**Gap:** *Speed*: a recorded, measured budget for first useful view, input
response and frame time, on a named device or a proxy labelled as a proxy.
Filled by a new contract, [speed budget](../contracts/surfaces/SPEED_BUDGET.md#rules).

</div>

<div markdown="1" style="break-inside: avoid">

### III. No Taxation Without Documentation

**Means:** nobody pays for missing knowledge. Interfaces, reasons and recovery steps
are written down where the next person will look.

**Held by:** [project context](../contracts/everyone/PROJECT_CONTEXT.md#rules);
[handoff and continuity](../contracts/work/HANDOFF_AND_CONTINUITY.md#rules) 1, 3 and 7;
[recovery and history](../contracts/everyone/RECOVERY_AND_HISTORY.md#rules) 6
"Recovery is for newcomers"; [floor 10](../contracts/everyone/FLOOR.md#rules).

</div>

<div markdown="1" style="break-inside: avoid">

### IV. Equal Rights for All Aspect Ratios

**Means:** it works on a phone held either way, a laptop, and a TV across the room.

**Held by:** [accessibility](../contracts/people/ACCESSIBILITY.md#rules) 8 to 10
(zoom, wrap, no page-level sideways scroll).

**Gap:** *Screen shapes and input*: orientation is not locked unless it must be, safe areas
are respected, and touch, pointer and keyboard all work. Filled by
[accessibility](../contracts/people/ACCESSIBILITY.md#rules) rules 16 "Any way up",
17 "Safe areas respected", 18 "Phone to TV" and 19 "Touch, pointer and keyboard".

</div>

<div markdown="1" style="break-inside: avoid">

### V. No Character Shall Be Deprived of Anatomically Reasonable Elbows

**Means:** every body is drawn with care, and "reasonable" means true to the body
the artist meant, not to a textbook. A character with a limb difference, a
prosthesis or a wheelchair is drawn as that body: the parts it has move the way
that body moves, an aid is part of how the character gets about, and nothing is
quietly "corrected" toward a typical body. Disabled bodies, limb differences and
mobility aids are ordinary and recurring, never the exception and never the joke.
A deliberate style, such as big heads or noodle arms, keeps its own rules from
picture to picture; that is a choice, not a mistake. What this article rules out
is accident: an elbow bent backwards by mistake, a hand that cannot hold what it
holds, feet that float where they should land. The bee on our motto badge has no
visible legs and needs none.

**Held by:** a project's own art rules, not this library. This article is about
pictures, not software, so it stays here as a value and is enforced where the art
is made.

</div>

<div markdown="1" style="break-inside: avoid">

### VI. Every Citizen Deserves a Reasonable Time to First Paint

**Means:** something useful appears quickly, even on slow data and an older phone.

**Held by:** [speed budget](../contracts/surfaces/SPEED_BUDGET.md#rules) and
[affordability](../contracts/people/AFFORDABILITY.md#rules) 3 "Light on data".

**Gap:** *Speed* (as II) and *Affordability* (a page-weight budget for slow or
metered data). Filled by those two contracts.

</div>

<div markdown="1" style="break-inside: avoid">

### VII. Liberty, Equality, Interoperability

**Means:** your things are yours. Open, versioned interfaces; you can leave and
take everything of yours with you (secrets go as references, never as values).

**Held by:** [ownership and portability](../contracts/everyone/OWNERSHIP_AND_PORTABILITY.md#rules)
1, 2, 5 and 9 "Leaving is a documented operation";
[capabilities, not vendors](../contracts/integration/CAPABILITIES_NOT_VENDORS.md#rules);
[versions and discovery](../contracts/integration/VERSIONS_AND_DISCOVERY.md#rules) 1 and 2.

</div>

<div markdown="1" style="break-inside: avoid">

### VIII. Whimsy Is a Public Utility

**Means:** delight is for everyone, and it never tricks, rushes or startles anyone.
Charm rests on real things.

**Held by:** [sensory safety](../contracts/people/SENSORY_SAFETY.md#rules) 1 "Never
flash or strobe", 4 and 11; [attention and quiet](../contracts/people/ATTENTION_AND_QUIET.md#rules)
6 "No manufactured urgency"; [themes](../contracts/people/THEMES_AND_PERSONALIZATION.md#rules)
2 and 4; [floor 1](../contracts/everyone/FLOOR.md#rules) "Say what's true".

</div>

<div markdown="1" style="break-inside: avoid">

### IX. Your Diary Stays Your Diary *(new)*

**Means:** private things stay private because of how the system is built, not
only because someone promised or a box was ticked. Every record gets a class when
it is written, and screens, logs, exports and model context follow that class on
their own. One person's private material is absent from everyone else's data,
administrators included. Secrets stay in secret storage, scans keep them out of
tracked text, and a leaked one is revoked and rotated first. Being inside the
network is not proof of who you are; risky actions need fresh proof, and every
grant is named, bounded and expiring. Health history stays personal: no diagnosis,
medication or symptom in shared material.

**Held by:** [secrets and data](../contracts/access/SECRETS_AND_DATA.md#rules) 1,
3 to 9, and 11 "Prove the classes by test";
[identity and roles](../contracts/access/IDENTITY_AND_ROLES.md#rules) 1, 5, 8, 9
"Running a system is not reading its contents", 11 and 13;
[public and private](../contracts/access/PUBLIC_AND_PRIVATE.md#rules) 2, 6 and 9
"Health history stays personal";
[calling other services](../contracts/integration/CALLING_OTHER_SERVICES.md#rules) 4
(never strip TLS verification); [floor](../contracts/everyone/FLOOR.md#rules) 11
and 16.

**Gap:** collecting only what the core use needs, and asking before collecting
anything more. Filled by [secrets and data](../contracts/access/SECRETS_AND_DATA.md#rules)
12 "Collect only what the core use needs".

</div>

<div markdown="1" style="break-inside: avoid">

### X. No Mind Shall Be Made to Juggle *(new)*

**Means:** nobody has to remember, decode or hurry to use it. Cognitive access is
access. Few of the criteria in the
[accessibility targets](#accessibility-targets-criterion-by-criterion) reach it,
so we name it here.

**Held by:** [human reliability](../contracts/people/HUMAN_RELIABILITY.md#rules) 2
"Unnecessary cognitive load is technical debt" and 4; [attention and
quiet](../contracts/people/ATTENTION_AND_QUIET.md#rules) 7 "Don't store state in
people" and 12; [what, why, next](../contracts/people/WHAT_WHY_NEXT.md#rules);
[depth on demand](../contracts/people/DEPTH_ON_DEMAND.md#rules) 2 and 6;
[plain language](../contracts/surfaces/PLAIN_LANGUAGE.md#rules).

</div>

<div markdown="1" style="break-inside: avoid">

### XI. Every Wrong Turn Has a Way Home *(new)*

**Means:** mistakes are safe. Work is saved as you go, errors say what to do next,
and there is an undo or a way back wherever one is practical. When a change truly
cannot be undone, it says so plainly, and why, before you make it.

**Held by:** [accessibility](../contracts/people/ACCESSIBILITY.md#rules) 7 "Errors
explain" and 12; [attention and quiet](../contracts/people/ATTENTION_AND_QUIET.md#rules)
10 "Progress persists as it happens" and 11 "Leaving is always safe";
[recovery and history](../contracts/everyone/RECOVERY_AND_HISTORY.md#rules) 1 to 4
(1 asks for a way back "where practical"; 3 covers a change that truly can't be
undone) and 6 "Recovery is for newcomers".

</div>

<div markdown="1" style="break-inside: avoid">

### XII. The Door Swings Both Ways *(new)*

**Means:** the person decides. No dark patterns, no guilt, and it costs what it
said it would.

- **The free core.** Each project names its core use in writing. It works with no
  payment, no card on file and no trial that runs out, on the project's named
  reference phone (about five years old) and on slow or metered data, and it meets
  the accessibility floor on its own.
- **Paid extras, on top.** Extras that help pay for the work are welcome. They sit
  on top of the core, never inside it, and their cost in money, devices or data is
  said before anyone commits.
- **No forced upgrade, no quiet exclusion.** An update never moves the core behind
  a payment. Dropping a device or browser the reference phone stands for is a
  recorded decision, told to the people using it first.
- **Scope.** Sites, web apps, browser games, film players and tools people
  install. The phone and data rules skip command-line tools, and an API counts
  through the screen that calls it. The project's own costs are not covered, and
  not everything has to be free.

**Held by:** [attention and quiet](../contracts/people/ATTENTION_AND_QUIET.md#rules) 6;
[human reliability](../contracts/people/HUMAN_RELIABILITY.md#rules) 6 "Never imply
obligation" and 7; [themes](../contracts/people/THEMES_AND_PERSONALIZATION.md#rules) 9;
[ownership](../contracts/everyone/OWNERSHIP_AND_PORTABILITY.md#rules) 9;
[friendly site](../contracts/sites/FRIENDLY_SITE.md#rules) 10 "No dark patterns"
(sites); [floor 14](../contracts/everyone/FLOOR.md#rules).

**Gap:** *Affordability*, filled by a new contract:
[affordability](../contracts/people/AFFORDABILITY.md#rules) 1 to 5. Its "Applies
when" sets the scope above.

</div>

<div markdown="1" style="break-inside: avoid">

## Nothing About Us Without Us

The people a feature is for are invited to take part in judging it. A disabled person's own
report is authoritative about their own experience: if it does not work for them,
it does not work for them. It is never assumed, inferred or written for them, and
it is not proof that the thing works for everyone else.

**Held by:** [floor 7](../contracts/everyone/FLOOR.md#rules);
[truth and evidence](../contracts/everyone/TRUTH_AND_EVIDENCE.md#rules) 1 and 3.
**Gap:** no rule invited the people a feature is for to take part in judging
it. Filled by [working together](../contracts/everyone/WORKING_TOGETHER.md#rules)
16 "Invite the people it is for": an invitation, never a requirement.

</div>

Nobody is required to test: asking is an invitation, and "no" is a full answer.
That includes the project owner. The human checks named in the contracts can be
done by any helper with the device in hand; the machine notes of
[accessibility](../contracts/people/ACCESSIBILITY.md#machine-notes),
[affordability](../contracts/people/AFFORDABILITY.md#machine-notes) and
[speed budget](../contracts/surfaces/SPEED_BUDGET.md#machine-notes) list them, and a
check nobody ran is recorded as not run. One gate is stricter:
[accessibility 8](../contracts/people/ACCESSIBILITY.md#rules) makes the
real-browser 200% zoom check a release gate for web UIs. A machine runs it, so
no person has to: a browser test on the release build, recorded with the
release, as the [accessibility machine notes](../contracts/people/ACCESSIBILITY.md#machine-notes)
describe. [Testing and evidence 12](../contracts/work/TESTING_AND_EVIDENCE.md#rules)
says that run is the gate. A release that has not run it has not
passed that gate.

<div markdown="1" style="break-inside: avoid">

## The Burden of Proof

Every claim says what it rests on, and "unknown" is a fine answer
([floor 1](../contracts/everyone/FLOOR.md#rules)). *Intended* (someone meant it)
and *implemented* (the code exists) say what exists; neither says it works.

</div>

Three kinds of evidence answer different questions. They sit side by side, not on
a ladder, and none stands in for another:

| Kind | It answers | It cannot show |
|---|---|---|
| **Machine check**: an automated test on a named build, often a proxy such as a scan or a throttled desktop | Did this build pass this test? Did it get worse? | That a person can use it. A scan is not accessibility, and a throttled desktop is not a cheap phone. |
| **Person check**: a human check a contract names, such as the "turn-it test", by anyone with the device in hand | Can a person finish this, on this device, this way? | How it is for someone who relies on it every day. |
| **A report from someone it is for** | Does it work for them, with their body, devices and settings? | That it works for everyone with similar needs. |

Record each kind in its own place, saying what ran, whether a person or a machine ran it, and when;
a pass in one is never written as a pass in another
([speed budget 7](../contracts/surfaces/SPEED_BUDGET.md#rules);
[testing and evidence](../contracts/work/TESTING_AND_EVIDENCE.md#rules) 6, 7
and 12; [floor 7](../contracts/everyone/FLOOR.md#rules)).

Checks come from the contracts each article links to; this page adds none. If a
named check genuinely does not apply, write "not applicable" and the reason: the
"busy-scene watch" on a page where nothing moves
([speed budget 5](../contracts/surfaces/SPEED_BUDGET.md#rules) is for moving
content), or a machine check for whether a drawing treats a body with care
(Article V). Do not invent a check to fill a column. A check that applies but did
not run says "not run", and the claim it would support waits. No new report: a
project records these in the receipt it already writes.

<div markdown="1" style="break-inside: avoid">

## Accessibility targets, criterion by criterion

We claim no WCAG conformance, and a passing check is not one. Each row names the
WCAG 2.2 success criterion a rule aims at, how our rule compares, and the checks
the contracts name for it. A result is written as "checked against SC 1.3.4 on
2026-12-19", with machine and person results apart
([accessibility, machine notes](../contracts/people/ACCESSIBILITY.md#machine-notes)).
Where ours is stricter, it stays stricter. Rule numbers are
[accessibility](../contracts/people/ACCESSIBILITY.md#rules) unless marked
[sensory safety](../contracts/people/SENSORY_SAFETY.md#rules). Rules 16 to 19 are
new in accessibility 2.1.0, and rules 20 to 22 in 2.2.0.

</div>

| Our target | WCAG 2.2 criterion (level) | Ours against it | How it is checked |
|---|---|---|---|
| Keyboard alone, no traps, Escape closes (1, 14) | 2.1.1 Keyboard (A); 2.1.2 No Keyboard Trap (A) | Same aim, plus Escape and focus return | Machine: the keyboard-only pass of rule 19's three-way run. Person: done when a keyboard-only walkthrough of the main flows has no dead ends; who walks it is not named. |
| Focus visible, in reading order (2) | 2.4.7 Focus Visible (AA); 2.4.3 Focus Order (A) | Same aim | Person: the "sofa check" looks for focus on a TV (rule 18). No machine check named. |
| Targets at least 44×44 CSS px (3) | 2.5.8 Target Size (Minimum) (AA): 24×24 CSS px | Stricter: the size of 2.5.5 (AAA), without its exceptions | None named yet. |
| Meaning in words, not colour, icon or position alone (4) | 1.4.1 Use of Color (A); 1.3.3 Sensory Characteristics (A) | Wider: also glow and expression | Done when every status reads as text; who checks is not named. |
| Headings in order, landmarks, skip link (5) | 1.3.1 Info and Relationships (A); 2.4.1 Bypass Blocks (A) | Stricter: no heading level skipped | Machine: the axe-class scan, for part of it. |
| Real names and labels (6) | 4.1.2 Name, Role, Value (A); 3.3.2 Labels or Instructions (A) | Same aim; native controls preferred | Machine: the axe-class scan, for part of it. |
| Errors explain (7) | 3.3.1 Error Identification (A); 3.3.3 Error Suggestion (AA) | Wider: also says what still works | None named yet. |
| 200% zoom with reflow, nothing clipped (8 to 10) | 1.4.4 Resize Text (AA); 1.4.10 Reflow (AA): 320 CSS px | Rule 8 gates 200% zoom on web UIs; 1.4.10's 320 CSS px width is in rule 18's test | Machine: rule 18's browser test at 320 CSS px wide, and at a wide 16:9 viewport with room view or 200% zoom on. Rule 8's gate: a machine runs the release build in a real browser at 640 and 320 CSS px ([accessibility, machine notes](../contracts/people/ACCESSIBILITY.md#machine-notes); [testing and evidence 12](../contracts/work/TESTING_AND_EVIDENCE.md#rules)). Person: none required; a report is welcome as an invited check. |
| Contrast and forced colours (11, 22) | 1.4.3 Contrast (Minimum) (AA); 1.4.11 Non-text Contrast (AA) | Same minimum: text 4.5:1, large text 3:1, controls and graphics 3:1 (rule 22). Rule 11 aims above it, at "a comfortable band"; forced colours is a system mode, with no criterion named here | Machine: the axe-class scan reads text contrast; rule 22's token check reads every pair in each mode and theme. Person: "daylight check". Nothing checks the top of the band. |
| No fine-motor demands; every gesture and drag has a tap (13, 19) | 2.5.1 Pointer Gestures (A); 2.5.7 Dragging Movements (AA) | Wider: also hover and double-click | Machine: rule 19's three-way run (partly covers rule 13; no check named for rule 13). Person: "switch-hands check" (rule 19). |
| Any way up (16) | 1.3.4 Orientation (AA) | Same aim, with the reason beside any lock | Machine: rule 16's browser test and source search. Person: "turn-it test". |
| Touch, pointer and keyboard, switching partway (19) | 2.5.6 Concurrent Input Mechanisms (AAA) | Aims at an AAA criterion | Machine: rule 19's three-way run. Person: "switch-hands check". |
| Pictures have words; decoration is skipped (20) | 1.1.1 Non-text Content (A) | Same aim, with its decoration exception | Machine: the axe-class scan, and a source search for alt text that is a file name. Person: "say-it check". |
| Captions, transcripts and descriptions for recorded media (21) | 1.2.1, 1.2.2 and 1.2.3 (A) | Same aim; 1.2.4 Captions (Live) and 1.2.5 Audio Description (AA) not drafted | Machine: rule 21's build check for a caption track or transcript. Person: "sound-off check". |
| No flashing (sensory 1) | 2.3.1 Three Flashes or Below Threshold (A) | Stricter: no flashing at all, not a threshold | None named yet. |
| Nothing moves on its own; motion off unless wanted (sensory 4, 6) | 2.2.2 Pause, Stop, Hide (A); 2.3.3 Animation from Interactions (AAA) | Stricter: motion is reduced or off by default | Done when, with reduced motion on, no non-essential animation runs; who checks is not named. Suggested, not required: a CI check that flags motion not gated by reduced-motion. |
| Sound only when asked (sensory 11) | 1.4.2 Audio Control (A) | Stricter: nothing plays unasked | Done when no sound or haptics fire unasked; who checks is not named. |

For the accessibility rows, an axe-class scan with no serious or critical issues
is also part of done. It reads some of these criteria, not all, and it is a
proxy ([testing and evidence 12](../contracts/work/TESTING_AND_EVIDENCE.md#rules)).

No rule aims yet at some WCAG 2.2 AA criteria, including 1.2.4 Captions (Live),
1.2.5 Audio Description (Prerecorded), 2.4.11 Focus Not Obscured (Minimum) and
3.3.8 Accessible Authentication (Minimum), or at the A criterion 3.3.7 Redundant
Entry. These are open, not passed.

<div markdown="1" style="break-inside: avoid">

## Exceptions

The contracts already say where an exception may exist and how it is kept: an
orientation lock with its reason beside it
([accessibility 16](../contracts/people/ACCESSIBILITY.md#rules)), a dropped device
by a recorded decision told to people first
([affordability 4](../contracts/people/AFFORDABILITY.md#rules)), a raised speed
budget with its reason ([speed budget 6](../contracts/surfaces/SPEED_BUDGET.md#rules)),
a required provider written down
([capabilities, not vendors 8](../contracts/integration/CAPABILITIES_NOT_VENDORS.md#rules)),
and a change that truly can't be undone, said and justified first
([recovery and history 3](../contracts/everyone/RECOVERY_AND_HISTORY.md#rules)).
Write each one down with the reason; where practical, also note an owner and a
date to look again (advice: no rule asks for those two yet). No
exception breaks a layer above it, and the floor is the top
([themes 1](../contracts/people/THEMES_AND_PERSONALIZATION.md#rules) "One authority
stack"); no preference can lower it
([themes 10](../contracts/people/THEMES_AND_PERSONALIZATION.md#rules);
[accessibility 15](../contracts/people/ACCESSIBILITY.md#rules)).

</div>

<div markdown="1" style="break-inside: avoid">

## The Right of Peaceful Refactoring

Anyone may offer to make working code simpler or faster without changing what it
does. They show it still does the same thing, and
the change goes through the usual review: knowing how is not permission
([floor 5](../contracts/everyone/FLOOR.md#rules)).

</div>

<div markdown="1" style="break-inside: avoid">

## Motto

*The revolution will be keyboard navigable.*

<p align="center"><img src="images/neighbourly/wax-seal.jpg" alt="Wax seal in deep red wax, pressed in gold: a crowned bee with spread wings between two laurel branches, under a star." width="160"></p>

<p align="center"><em>Per facetiam ad astra.</em><br>Through whimsy, to the stars.</p>

</div>

<div markdown="1" style="break-inside: avoid">

## Notes and sources

The motto badge and wax seal were made for the estate on 2026-12-18 with ChatGPT
and picked by the owner; the inscriptions are playful estate Latin, kept exactly.
Each picture has alt text that describes it, and its inscription is written out
beside it. *Lepidum* has good company: Catullus opens
his first poem by offering a *lepidum novum libellum*, a charming new little book.
*Per facetiam ad astra* plays on the old motto *per aspera ad astra*, through
hardships to the stars.

</div>

¹ Sins Invalid, [10 Principles of Disability Justice](https://sinsinvalid.org/10-principles-of-disability-justice/),
read 2026-12-19. The page does not number the principles; we count them in the
order it lists them. The live page shows no year; 17 September 2015 is the posting
date on the Internet Archive's copy of its old address, captured 21 September 2015
([archive listing](https://web.archive.org/web/2015*/sinsinvalid.org/blog/10-principles-of-disability-justice)).

W3C, [Web Content Accessibility Guidelines 2.2](https://www.w3.org/TR/WCAG22/),
Recommendation 12 December 2024. The accessibility contract's sources, read
2026-12-19, cover SC 1.3.4, 1.4.10, 2.5.1, 2.5.5, 2.5.6 and 2.5.8. The other
criterion numbers, names and levels in the targets table were written without a
fresh read; check them against the Recommendation before this page is published.

Rule numbers and quoted rule titles were checked on 2026-12-19 against the
contracts on the branch `draft/neighbourly-1219`: main at a96afbce plus the draft
changes (speed budget, affordability, accessibility 16 to 19 and its zoom-gate
note, secrets and data 12, working together 16, testing and evidence 12), and,
on the stacked branch `draft/a11y-gaps-1219`, accessibility 20 to 22. Both branches
merged to `main` the same day (#120 and #121).

The articles are kept whole when printed from a renderer that keeps inline
styles. GitHub strips them, so a print from GitHub may split an article across
pages.
