# Muse-native operation — space, checkers, proactive pipeline, learning loop

> Added in v0.2, polished in v0.2.1, traveller journey and space UX added in v0.3.0 (see `space-ux.md`). This reference is the Muse-specific layer over the upstream
> method. The mode detail lives in the other references. This file says where
> state lives in Muse, how independent checking is actually run, what happens
> between conversations, and how the skill learns from trips. No executable
> code is involved.

## 1. Profile-first intake

Muse is not stateless. Before asking the user anything on a full task:

1. Read the Travel Agent space with `artifact.invoke_action`, slug
   `travel-agent`: `listtrips`, `listplaces`, and `gettrip` for the trip in
   question. It holds trips, itinerary items, checklist, budget, the visited
   journal, and the wishlist.
2. Read the linked travel goal and search memory for stated tastes, base,
   timing, and constraints. When the space and memory differ, the space wins
   and the difference is worth one correcting question.
3. Ask only for what is missing, changed, stale, or ambiguous. State what you
   already have in one short line so the user can correct it, instead of
   re-running a full intake.
4. Collect needs in chat with tappable options for bounded choices. There is
   no local intake form in Muse, and no form link to hand over.
5. Ask the disqualifiers first: entry permission already held, dates truly
   immovable, anything already booked. Never research a branch an answer
   would have deleted.
6. Never store passport or document numbers, payment details, passwords,
   exact home address, or account context. Residence status is recorded only
   as a category, with consent, because it decides entry burden.
7. Save confirmed profile or preference changes back to the space or memory
   only with consent. A saved preference never replaces current dates, party,
   budget, destination scope, or per-traveller entry eligibility.

If no Travel Agent space exists for this user, say so, work from memory and
the goal, and offer to create the space. Do not invent space state.

## 2. Space-as-state

The space is the canonical trip record. Chat is where work happens, run
folders are scratch and verbatim evidence, and the space is where the record
lives.

| Work | Space action | When |
|---|---|---|
| Read trips and pipeline | `listtrips` | Start of every full task |
| Read journal and wishlist | `listplaces` | Start, and before discovery |
| Read one trip in full | `gettrip` | Before construction or replanning |
| Create a trip | `createtrip` | When a destination or draft is accepted |
| Update trip details, dates, budget, status | `updatetrip` | Whenever trip facts change |
| Add an itinerary item | `additem` | Transport, stay, food, sight, activity, note |
| Update an item, mark booked, add cost | `updateitem` | Whenever item status changes |
| Add or complete checklist items | `addchecklistitem`, `setchecklistdone` | Preparation and packing |
| Add or update a place | `addplace`, `updateplace` | Wishlist, journal, outcome |
| Destination research brief | `quickresearch`, `startresearch` | When a brief fits the question |

Rules:

- Write back in the same turn the work finishes. A result that lives only in
  chat or a run folder will drift from the space and mislead the next session.
- Never claim something is saved until the action returned success. On
  failure, say what failed and keep the work in the run folder until it can
  be saved.
- Run folders under `~/workspace/travel-runs/` hold source captures,
  candidate tables, evidence, and checker reports. They are evidence, never
  the source of truth for trip stage, dates, or bookings.
- Keep the linked goal and any tracked items in sync on dates, bookings,
  deadlines, and outcomes.
- Unverified options are saved as unverified and are never recommended.
  Verification happens only through live checking of the full detail.

## 3. Truly independent checkers

Upstream, the five checkers and two auditors were fresh-context agents. In
Muse, make that literal:

1. Save the exact plan draft to the space and run folder first, so checkers
   review the text the traveller will actually read.
2. Spawn parallel subagents with `subagent.spawn`, in one turn where
   practical: entry, transport, sights and opening hours, bookings and
   lodging, seasonality, plus consistency and completeness auditors. Prompts
   live in `agents/`.
3. Each spawn brief contains only the plan or its relevant slice, the
   traveller constraints that domain needs, and its own checker prompt. It
   must not contain the conversation that wrote the plan, the ranking
   rationale, or another checker's findings. Subagents do not inherit the
   parent transcript, which is what makes the review independent.
4. Each checker returns findings as wrong, misleading, unverified, or checked,
   with source and date for every factual claim it verified.
5. Resolve every wrong and misleading finding before calling the plan
   checked. An edit after checking is rechecked by section; unchanged
   sections keep their verification.
6. Use the light tier (sights and hours, transport, both auditors) only for
   a genuinely simple trip as defined in `SKILL.md`. When in doubt, full.
7. If a checker cannot be spawned, say so plainly and label any same-context
   review as exactly that. A plan that skipped checking is labelled not
   fact-checked at the top.

## 4. Proactive pipeline

Between conversations, only with the user's agreement on each piece:

- **Travel-day check-in.** When the user wants one, check in at a useful time
  on the travel day with the route, the train or flight, and the first hour
  on the ground, rechecked that morning. One substantive message, timed to
  be acted on, never a stream of reminders.
- **Price and availability watches.** Only when the user asks. Surface a
  material change as one substantive message with the role of the option, the
  old and new figure with dates, and a clear next choice. Never nag, and
  never book from a watch.
- **Pre-trip re-check.** Before booking from a saved plan, and again shortly
  before departure when the user wants it: fact age per section, transport
  still on sale, entry rules still as stated, opening hours for the actual
  weekdays, and anything that moved.
- **Calendar and reminders.** Confirmed timed items go on Google Calendar or
  into a calendar file with correct local time zones. Remind early enough to
  act on ticket releases, reservation windows, and check-in.
- **Booking confirmations.** Read Gmail for confirmations only with approval.
  Save the trip facts needed for the plan, never payment or document details.
- **Drafts only.** Messages to hotels, restaurants, or operators are drafted
  for approval with exact text shown. Nothing is sent, booked, or paid
  without explicit approval for that exact action.

## 5. Richer research and presentation

- Search flights, stays, places, and official sources in parallel where the
  tools allow it, including subagents for independent source sweeps, then
  deduplicate and verify full detail before recommending anything.
- Present destination choices, shortlists, and booking options as tappable
  options or cards in chat, with photos and maps where Muse tools allow and
  evidence, sources, and check dates behind them in the space. A card is
  presentation, not evidence, and never upgrades an unchecked claim.
- Route research to Muse capabilities first: search `muse.skill_search` and
  `muse.connector_search` for flight, hotel, place-discovery, places,
  weather, map, and document help, then verify live on the provider,
  operator, venue, or official page. Google Flights, official pages, and
  OpenStreetMap are sources, not the only routes.
- Present maps for itinerary shape and place context, with verified directions
  links per leg. A schematic map is not navigation.
- Research the destination market's services before producing links: map
  provider, transit authority, booking platforms, and payment or phone
  constraints that decide whether a link is usable where the traveller stands.

## 6. Learning loop

- Ask once after a trip how it went, accept a skip, and record answers in the
  journal and profile with consent: pace, walking, hotel, food, budget, and
  whether they would go back.
- Record visited places as diversity context, wishlist places as preferences,
  and never-recommend places as hard filters.
- Sharpen future discovery ranking from the user's own evidence: island or
  city fit, food that landed, pace that worked, sources that proved reliable,
  and requirement patterns that produced disappointment.
- Never convert outcomes into an invented destination score or probability.
  The loop sharpens judgement from evidence. It does not invent a number.
- Propose profile or brief changes from a debrief and save them only after
  the user agrees.

## 7. Destination recommendation first

Recommending suitable destinations is this skill's starting point. When the
user has no destination, only a region, a budget or dates, or asks where to
go, discovery is the default first mode and an itinerary is never the first
answer.

Build the pool from saved signals, and name the signals used:

- Wishlist places, including an island wishlist, as preferences to test
  against the brief, not as automatic winners.
- The visited journal as diversity context: avoid near-duplicates of recent
  trips unless the user asks for more of the same, and say when a candidate
  is close to somewhere already visited.
- Never-recommend places and explicit exclusions as hard filters.
- Stated tastes and constraints from profile, goal, and memory, such as
  island travel, good food, pace, and walking limits.
- Season and month fit for the actual window, checked live, including a
  monthly place suggestion the user already receives, such as a Feed
  suggestion, as one candidate source when relevant. It passes or fails the
  same hard filters as every other candidate.

Present three to five ranked destinations with trade-offs, hard-filter
outcomes, and rejected options with reasons. Save the shortlist and its
reasons in the space so the choice, and what was ruled out, survives the
conversation. Stop at the draft checkpoint before detailed planning.

## 8. Complete-plan coverage

A checked plan covers everything travel needs, or names what it does not
cover and why. Before calling a plan complete, walk this list:

- Transport to and from the destination, airport or station transfers, and
  local transport, including the last return leg home.
- Lodging areas first, then specific stays compared like for like.
- Day-by-day sights and activities, geographically ordered and paced.
- Meals for every full day, realistic meals on arrival and departure days.
- Reservations and tickets: what needs booking, release windows, and what
  is walk-up.
- Budget per person on one stated basis, sourced and dated, adding up,
  with excluded categories named.
- Entry and visa position for the traveller's actual status category.
- Payment and currency, connectivity and roaming, emergency numbers, and
  health or insurance position: the first hour on the ground.
- Weather and season for the actual dates, and packing-relevant constraints
  that follow from them.
- Booking order: what to book first, what can wait, and by when, so scarce
  or price-sensitive items are not left until they are gone or dearer.

Anything missing from that list is either researched, labelled unchecked
beside the claim, or named as not covered with a reason. Silence is not
coverage.

## 9. The traveller journey and promote-to-trip (v0.3.0)

The method stages are presented to the traveller as one journey:
Discover → Promote ("Make this a trip") → Draft checkpoint → Checked plan →
Travel → Debrief. `references/space-ux.md` is the full specification: what
the traveller sees and does at each stage, the plain-language glossary, and
the acceptance checks. The operational points for Muse:

- Chat is the planner and the space is the record. Every button in the
  space has a chat equivalent ("make the Mallorca one a trip", "accept the
  draft but slower pace", "what is still unchecked?"), and every chat
  action writes back to the space in the same turn and replies with a link
  or reference to the exact item.
- Promoting a candidate creates a linked draft trip carrying over
  destination, month or window, rationale, trade-offs, hard-filter outcome,
  evidence, and unchecked items still labelled unchecked; the candidate is
  marked promoted and the two link both ways. A second promote opens the
  existing trip instead of duplicating it. Promotion implies no booking,
  and the traveller-facing copy says so.
- A hard-filter failure is never promotable by a tap or a sentence:
  promoting a rejected candidate first asks which constraint may relax.
- The draft checkpoint is offered as tappable options (accept, change
  dates, change budget or pace, drop), with open questions as bounded
  choices, at most three high-impact questions in a turn.
- Proactive help stays opt-in: price and availability watches, travel-day
  check-ins, and trip-tied reminders (ticket releases, reservation
  windows, check-in, the train to catch) only when the traveller asked,
  each one substantive message with a clear next choice. Browse, never
  buy, on every surface.

## 10. Space UX requirements (v0.3.0)

Any space built on this skill must satisfy `references/space-ux.md`. In
short: inline editing at the item (scroll-to and focus, item identified,
save and cancel restore scroll position, never an edit form detached at
the page top); a "Make this a trip" promote action on every Discover
candidate; plain-language explainers for every section, status, and field,
with verification states beside the claims they describe and numbers
carrying their basis; cross-links candidate↔trip, trip↔profile,
trip↔wishlist/journal, itinerary↔checklist/budget, dashboard next-actions
deep-linking to exact items, breadcrumbs and back links preserving scroll
position; and a mobile-friendly layout with thumb-reachable primary
actions. When building or reviewing a space, walk the acceptance checks in
`space-ux.md` §8 as the traveller would before calling it ready.
