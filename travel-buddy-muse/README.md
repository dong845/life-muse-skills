# travel-buddy-muse — the travel-buddy skill, adapted for Muse

Version 0.2.1, Muse-native. A Markdown-only adaptation of
[dong845/travel-buddy](https://github.com/dong845/travel-buddy) (v3.0.0, commit
`3b7e8ed`, MIT) for Muse. It decides where to go before planning what to do:
candidates with hard filters and rejected options with reasons, then a quick
draft the traveller can accept or reject, then a full sourced day-by-day plan
checked by independent checkers. Browse, never buy.

## Changelog

### v0.2.1 — destination-first polish

- **Destination recommendation as the starting point.** No destination, only
  a region, or a budget and dates now defaults to discovery, never an
  itinerary. The candidate pool is built explicitly from saved signals:
  wishlist and island-wishlist preferences, visited journal as diversity
  context, never-recommend hard filters, stated tastes, season and month
  fit, and monthly place suggestions as one candidate source.
- **Complete-plan coverage checklist.** Transport, lodging, days, meals,
  reservations, budget basis, entry, payment, connectivity, emergency and
  health, weather, packing constraints, last return leg, and booking order
  are walked before a plan is called complete; anything missing is named.
- **Muse tool routing and presentation.** Flight, hotel, place, weather,
  map, and document capabilities are searched for and used first, with live
  provider verification; shortlists, options, maps, and day plans are
  presented as rich cards or widgets with evidence behind them in the space.
- **Travel-day check-in.** An optional check-in at a useful time on the
  travel day, with route and first hour rechecked that morning.


### v0.2 — Muse-native, from the start

This adaptation was built Muse-native immediately, mirroring job-hunt-muse v0.2,
rather than ported first and optimized later.

- **Profile-first intake.** Every mode reads the Travel Agent space (`listtrips`,
  `listplaces`, `gettrip`), the linked goal, and memory before asking anything.
  The upstream local browser intake form is replaced by chat intake with
  tappable options, asking only missing, changed, or ambiguous fields.
- **Space-as-state.** The Travel Agent space is the canonical record for trips,
  itinerary items, places, wishlist, journal, checklist, and budget. Modes write
  results back through its actions in the same turn. Run folders under
  `~/workspace/travel-runs/` are scratch and verbatim evidence only.
- **Truly independent checkers.** The five checkers (entry, transport, sights
  and opening hours, bookings and lodging, seasonality) and two auditors
  (internal consistency, completeness) run as parallel subagents, each given
  only the plan and its own prompt, never the writing conversation.
- **Proactive pipeline and learning loop.** Price or availability watches only
  when the user asks, pre-trip re-checks of saved plans, one post-trip debrief,
  and future ranking sharpened from visited, wishlist, and outcome evidence.
- **Richer research and presentation.** Parallel searches across flights,
  hotels, places, and official sources with Muse's browser and connectors,
  destination choices as tappable options or cards, map presentation, and
  calendar delivery for decided items.

See `references/muse-native.md` for the full v0.2 procedure, including the
v0.2.1 destination-first and complete-plan sections.

## What changed for Muse

- **No executable code.** This folder contains Markdown and YAML only. Upstream's
  Python scripts, HTML intake-form server, tests, and JSON templates are
  deliberately left out. Every script gate upstream ran is replaced here by a
  manual check in `references/workflow-checklist.md`, the checker prompts in
  `agents/`, and each mode's own self-check. That is weaker enforcement than
  code: a defect should be caught, it is not mechanically blocked.
- **Chat intake, not a local form.** Needs are collected in conversation with
  tappable options. The privacy rule is unchanged: no passport or document
  numbers, payment details, passwords, or exact home address is ever stored,
  and residence status is recorded only as a category, with consent.
- **Muse's browser and connectors.** Fares, stays, hours, and entry rules are
  researched with Muse's browser, web search, and connectors, verified live
  before recommending. Gmail is read for booking confirmations only with
  approval, and confirmed items can go on Google Calendar.
- **The Travel Agent space, not a local folder.** Trips, itinerary, checklist,
  budget, visited journal, and wishlist live in the space, instead of
  `~/Travel Buddy/` HTML and JSON files. A plan page or calendar file can still
  be delivered through the workspace when the user wants one.

## What did not change

- Where before what: a destination that fails a hard constraint cannot win on
  charm. Rejected options keep their reasons.
- Draft before detail: feasibility ends in a draft checkpoint, and construction
  starts only on the traveller's answer.
- Every price, hour, timetable, and entry rule is sourced and dated, or
  labelled unchecked beside the claim. A plan that skipped checking is labelled
  not fact-checked.
- Independent checking by five domains plus two auditors, with a light tier
  only for a genuinely simple trip. The session that wrote the plan never
  signs it off.
- Budget lines sourced, dated, on one stated basis, and adding up. Walks and
  meals checked against limits and opening hours. Last train home and return
  legs checked before a trip is called bookable.
- Browse, never buy: no booking, payment, login, or account change without the
  user's explicit approval for that exact action.

## Install in Muse

Copy this folder to `~/workspace/custom-skills/travel-buddy-muse/`, keeping
`SKILL.md` and `skill.yaml` together. It works best with a Travel Agent space
for state; without one, say so and work from memory and the goal instead of
inventing space state.

## Still untested

- This adaptation has not run end to end on a live trip in Muse. Space-as-state
  writes, parallel checker subagents, browser research against real fares and
  hours, and calendar delivery are unexercised against a real plan.
- Manual checklists replace upstream's script gates, so map-pin, budget-sum,
  walking-limit, and opening-hour defects rely on checker attention rather
  than mechanical refusal.
- Regional service routing, especially mainland-China map and booking
  providers, is carried over as method and needs a live check per destination.
