# Muse-native operation — space, checkers, proactive pipeline, learning loop

> Added in v0.2. This reference is the Muse-specific layer over the upstream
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
  options or cards in chat, with evidence and trade-offs behind them in the
  space. A card is presentation, not evidence.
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
