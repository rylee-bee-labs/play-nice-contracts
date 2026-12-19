---
contract_id: affordability
title: Affordability
version: 1.0.0
status: canonical
layer: people
applies: [ui, web, sites, product, games, film players, clis]
triggers: [price, pricing, paid, payment, subscription, paywall, free tier, sign up, premium, checkout, older device, old phone, low-end, data usage, metered, page weight, download size]
rationale: Money, a newer device or a big data plan should not decide who can use the core of a thing, and any cost to the person is said before they commit.
---

<!-- contract-receipt: prairie-fern-quay -->

# Affordability

## In short

The core use works without paying, on a phone about five years old, and
on slow or metered data. An update never takes the core away. Anything it
costs the person, in money, devices or data, is said before they commit.

## Applies when

- You build or change something people use: a web UI, a site, a browser
  game, a film player, or a CLI or other tool they install.
- Rules 2 and 3 (older phone, data) apply to what runs in a browser or on
  the person's device: web UIs, sites, browser games and film players.
  They do not apply to a CLI. Rules 1, 4 and 5 apply to all of these.
- It does not apply to an API on its own: its callers are programs, and
  what it costs a person shows up in the screen or tool that calls it,
  which this contract covers.
- Not this contract's job: what the project itself pays for (the floor,
  rule 6); hidden-cost tricks on a site (friendly-site, rule 10); leaving
  with your data (ownership-and-portability); speed (speed-budget, which
  shares this contract's reference device).

## Rules

1. **The core is free to use.** The main thing the product is for works
   without a paid account, a subscription, or a trial that runs out. The
   project names its core use in writing; paid extras sit on top of it,
   never inside it.
2. **Works on an older phone.** The core use works on a phone about five
   years old, with its browser, not only on this year's devices. The
   project names that phone (make, model, year) as the reference device in
   `.project/budgets.json`, the same device speed-budget measures on.
3. **Light on data.** The first visit to the core view stays within a
   page-weight budget recorded in `.project/budgets.json`, and the core
   works on a slow connection. Big media (video, large images, game
   levels past the first) loads when the person asks for it or reaches
   it, not up front.
4. **No forced upgrade.** An update never moves the core behind a payment
   and never requires a newer device to keep it. Dropping a device or
   browser that the reference device stands for is a recorded decision,
   told to the people using it before it happens.
5. **Costs said up front.** Anything the person will pay, in money, a
   paid account, a device or accessory, or a large download, is stated in
   plain words with the amount before they commit. "Free" means the core
   use needs no card on file.

## Examples

- Good: a browser game's first level loads in under the recorded page
  weight on the reference phone; the menu says "Level pack 2: 40 MB" before
  the download starts.
- Good: a film player offers a smaller version of the film and says each
  version's size before playing.
- Bad: "Start your free trial" asks for a card, and the core feature
  locks when the trial ends. Fails rules 1 and 5.
- Bad: an update drops support for phones older than two years and the
  first anyone hears of it is a blank screen. Fails rules 2 and 4.

## Why

The core use belongs to everyone who needs it, not only to people with
money to spare, a new phone and unlimited data. In a 2021 U.S. survey,
fewer adults with a disability owned a computer or a smartphone than
adults without one (Machine notes), so a product that needs the newest
device, or a paid plan, shuts out more of the people the accessibility
floor is written for. Saying the cost first lets a person decide before
they are invested.

## You're done when

- The core use is named in writing and completes with no payment and no
  card on file.
- The core use completes on the named reference phone, on a slow
  connection, within the recorded page-weight budget.
- The latest update kept the core free and kept every supported device
  working, or a recorded decision says otherwise and people were told.
- Every cost action shows its amount, in money or size, before the person
  commits.

## Machine notes

Fields this contract adds to `.project/budgets.json` (speed-budget
defines the file, `reference_device`, `check`, `machine_checked` and
`person_checked`):

```json
{
  "core_use": "<the main thing the product is for, in one sentence>",
  "budget": {"first_visit_kb": 500},
  "costs": [{"what": "<level pack 2>", "amount": "<40 MB>", "said_at": "<where the person sees it first>"}]
}
```

- `first_visit_kb` goes in the same `budget` object as the speed numbers.
  It is the kilobytes transferred for the first visit to the core view
  from a cold cache, compressed as sent. The project picks the number (500
  above is only an example). web.dev's "Performance budgets 101"
  (last updated 2018-11-05) offered 170 KB of compressed critical-path
  resources as a starting point; it is old, so treat it as a place to
  start, not a standard.
- "About five years old" is counted from the day the budget is set or
  reviewed.

Checks, one cheap automated check and one human check per rule. Human
checks need a person, and some need the reference device in hand; any helper can do
them, and this contract never requires the project owner to.

| Rule | Automated check | Human check |
|---|---|---|
| 1 | CI runs the core use as a new account with no payment method (or no account) and fails if any step asks for payment or hits a paywall. | Human check, "free walk": a person who has never paid goes through the core use start to finish and notes any point that asked for money. |
| 2 | CI runs the core use on the proxy profile for the reference phone (speed-budget) and in the oldest browser version the project supports, and fails if it does not finish. | Human check, "old-phone walk": a person finishes the core use on the named reference phone. |
| 3 | CI measures the first-visit transfer size of the core view from a cold cache and fails over `first_visit_kb`; it also fails if a listed big file downloads before the person asks. | Human check, "slow-signal walk": a person uses the core view on the reference phone on a slow mobile connection and notes whether it stays usable and whether anything big downloaded unasked. |
| 4 | CI keeps the rule 1 and rule 2 runs on every change, and fails when the supported devices or browsers shrink without a matching entry in `.project/DECISIONS.md`. | Human check, "release read": before a release, a reviewer reads the release notes and confirms nothing free became paid and no supported device was dropped without a recorded, announced decision. |
| 5 | A browser test visits each action in `costs` and fails if its amount is not in the text the person sees before the action, or in its accessible name. | Human check, "price-first read": a person new to the product says, before signing up, what it will cost them in money, devices and data, and the answer matches `costs`. |

Sources (read 2026-12-19):

- Pew Research Center, Andrew Perrin and Sara Atske, "Americans with
  disabilities less likely than those without to own some digital
  devices", 10 September 2021,
  https://www.pewresearch.org/short-reads/2021/09/10/americans-with-disabilities-less-likely-than-those-without-to-own-some-digital-devices/:
  a phone survey of 1,502 U.S. adults, 25 January to 8 February 2021.
  Desktop or laptop: 62% with a disability, 81% without. Smartphone: 72%
  against 88%. Home broadband (72% against 78%) and tablets (47% against
  54%) did not differ significantly. Pew notes the phone survey likely
  under-covered adults who are deaf or have difficulty speaking.
- web.dev, "Performance budgets 101" (last updated 2018-11-05),
  https://web.dev/articles/performance-budgets-101: the 170 KB starting
  point above, "calculated based on real-world baseline devices and 3G
  network speed".
