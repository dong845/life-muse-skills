# travel-buddy-muse — the travel-buddy skill, adapted for Muse

Version 0.4.0, Muse-native. A Markdown-only adaptation of
[dong845/travel-buddy](https://github.com/dong845/travel-buddy) (v3.0.0, commit
`3b7e8ed`, MIT) for Muse. It decides where to go before planning what to do:
candidates with hard filters and rejected options with reasons, then a quick
draft the traveller can accept or reject, then a full sourced day-by-day plan
checked by independent checkers. Browse, never buy.

## Changelog

### v0.4.0 — bounded views and detail discipline

- **Current first, old archived, no endless lists.** Every main view is
  bounded: next/ongoing trip first, today's itinerary day open, open
  checklist items before done ones, live shortlist in Discover. Past
  trips, rejected/promoted candidates, journal, wishlist, itinerary,
  checklist, budget lines, and brief suggestions/sources are grouped,
  collapsed or paginated with honest "Showing X of Y" counts, and
  searchable once they pass one screen (`references/space-ux.md` §9).
- **Detail acceptance checklist.** Counts, dates/weekdays, sorting,
  duplicates, named delete confirmations, distinct empty states, form
  validation, focus/scroll restore, deep-link highlighting, stale copy,
  and no-pushing deferred decisions are checked before a space is called
  ready (§10). Sandbox promote/edit tests must be fully undone and counts
  verified before/after, so test data never pollutes the traveller's
  record.

### v0.3.0 — traveller-experience refactor

- **The journey, in the traveller's words.** Discover → Promote ("Make this
  a trip") → Draft checkpoint → Checked plan → Travel → Debrief, with what
  the traveller sees and does at each stage, one obvious next action, and
  plain stage labels. New reference: `references/space-ux.md`.
- **Promote-to-trip.** Every Discover candidate carries a "Make this a
  trip" action (and a chat equivalent) that creates a linked draft trip in
  one tap, carrying over destination, month, rationale, trade-offs,
  hard-filter outcome, and unchecked items still labelled unchecked. The
  candidate is marked promoted, links run both ways, a second tap opens
  the existing trip, rejected candidates are not promotable without
  relaxing a named constraint, and nothing implies a booking.
- **Space UX requirements.** Inline editing at the item (scroll-to and
  focus, save/cancel restore position, never an edit form at the page
  top), plain-language explainers for every section, status, and field
  (draft checkpoint, verification states, unchecked, hard filters, budget
  basis, booked), cross-links between candidate, trip, profile, wishlist,
  journal, itinerary, checklist, and budget, dashboard next-actions
  deep-linking to exact items, breadcrumbs and back links, and
  mobile-friendly layout — with acceptance checks to walk before a space
  is called ready.
- **Chat as planner.** The whole journey is runnable by talking, with
  tappable draft-checkpoint options, live verification routed to Muse's
  flight, hotel, place, weather, and map capabilities, opt-in watches and
  trip-tied reminders, and the debrief learning loop. Core rules unchanged:
  hard-filter discovery, draft checkpoint, independent checkers, honest
  unchecked labels, browse-never-buy.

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
v0.2.1 destination-first and complete-plan sections, and
`references/space-ux.md` for the v0.3.0 traveller journey and space UX
requirements.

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
