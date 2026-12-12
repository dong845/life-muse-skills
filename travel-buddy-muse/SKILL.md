# Travel Buddy — Where, Draft, Checked Plan

Version 0.4.0, Muse-native. Read `references/muse-native.md` and
`references/space-ux.md` with this file. The first holds the Travel Agent space
actions, the independent-checker procedure, the proactive pipeline, and the
learning loop; the second holds the traveller-facing journey, the space UX
requirements (inline editing, promote-to-trip, explainers, cross-links), and
the plain-language glossary that this file summarizes.

## Start from the saved traveller, not from zero

- Read saved state first on every full task, before asking the user anything.

- Call `artifact.invoke_action` with slug `travel-agent`: `listtrips` for trips,
  `listplaces` for the visited journal and wishlist, and `gettrip` for the trip in
  question when one exists.

- Read the linked travel goal and search memory for stated tastes, base, timing,
  and constraints, and treat the space as canonical when they differ.

- Ask only for fields that are missing, changed, stale, or ambiguous, and say what
  you already have so the user can correct it in one line.

- Replace any local intake form with chat intake. Use tappable options for bounded
  choices, and ask at most three high-impact questions in a turn.

- Ask the disqualifiers first: entry permission already held, dates truly
  immovable, anything already booked. Each answer can delete a whole branch of
  research, so never research it before asking.

- Never store passport or document numbers, payment details, passwords, exact home
  address, or account context. Record a residence-status category only, with the
  user's consent, because that category decides entry burden.

- Treat a named city, country, or continent as a constraint with a confidence
  level, not automatically as a final choice, unless the user says it is decided.

## The space is the state

- Treat the Travel Agent space as the canonical record for trips, itinerary
  items, places, wishlist, journal, checklist, and budget.

- Read state first and write every result back through the space actions in the
  same turn the work finishes, so chat, space, and goal never drift apart.

- Create trips with `createtrip`, update them with `updatetrip`, add itinerary
  items with `additem`, update them with `updateitem`, manage the checklist with
  `addchecklistitem` and `setchecklistdone`, and manage places with `addplace`
  and `updateplace`.

- Use `quickresearch` or `startresearch` for destination briefs when they fit, and
  never present a research brief as a checked plan.

- Keep run folders under `~/workspace/travel-runs/` as scratch and verbatim
  evidence only, such as source captures, candidate tables, and checker reports.

- Promoting a Discover candidate is a space write like any other: create the
  draft trip, carry over destination, month, rationale, trade-offs, and
  unchecked items, mark the candidate promoted, and link the two both ways,
  in the same turn. If the space offers a dedicated promote action, use it;
  otherwise compose it from the trip and place actions above. Never report
  a promotion that did not save.

- Never claim a trip, item, place, or checklist change is saved until the space
  action returned success.

## Choose the mode

- Decide which mode the user asked for and say which one you picked before doing
  the work.

- Use discovery when there is no destination or only a broad region. The result
  is ranked candidates, hard-filter outcomes, and rejected options with reasons.

- Use constrained discovery when a country or region is named but the city or
  base is not chosen. Compare subregions or cities before planning days.

- Use construction when the destination is deliberately selected. The result is a
  draft checkpoint first, then a full checked day-by-day plan.

- Use replanning when an existing trip meets a new constraint. Change only the
  affected dependencies and show what stayed valid.

- Never collapse discovery into construction. A user with seven days and a budget
  needs destination options and trade-offs, not an invented itinerary.

- Offer the next step at the end of a finished mode and never run it unasked:
  draft after discovery, full plan after an accepted draft, re-check before
  booking, debrief after the trip.

## The journey the traveller sees

Every trip moves through six stages, in the traveller's words. At each stage
the space and the chat make three things obvious: where am I, what does this
stage mean, and what is the one next action. Full detail, explainers, and
acceptance checks are in `references/space-ux.md`.

1. **Discover — "Where could I go?"** The traveller sees three to five
   hard-filtered candidates with fit, trade-off, and hard-filter outcome,
   plus rejected places with reasons. They compare, or ask in chat for
   different options. Nothing is booked or committed.

2. **Promote — "Make this a trip."** Every candidate carries that action on
   the card itself. One tap (or one chat sentence) creates a linked draft
   trip in Trips, carrying over destination, month or window, rationale,
   trade-offs, hard-filter outcome, evidence, and every unchecked item,
   still labelled unchecked. The candidate is marked promoted and links to
   the trip; the trip links back. No form, no re-typing, no duplicate on a
   second tap, and no booking implied — the copy says so.

3. **Draft checkpoint — "Does this trip basically work?"** The traveller
   sees real fares, nightly prices for one or two areas, a labelled all-in
   estimate, one line per day, and the open questions, with a plain
   explainer that this is a feasibility check, not a booking and not the
   full plan. They answer with tappable options: accept, change dates,
   budget, or pace, or drop it.

4. **Checked plan — "What exactly will I do each day?"** Day-by-day
   itinerary, compared stays and transport, meals, budget with its basis,
   checklist, and a verification state beside every important claim. The
   traveller edits items in place, taps booking links to inspect and book
   themselves, or asks Muse to change anything in chat.

5. **Travel — "I'm going / I'm there."** The trip in travel order: next
   leg, first hour on the ground, today's plan, checklist state. Check-ins,
   watches, and reminders happen only if the traveller asked for them.

6. **Debrief — "How was it?"** One short, skippable set of questions. With
   consent, answers update the journal and profile and sharpen the next
   Discover shortlist. No invented destination score.

Stage rules:

- End every screen and chat summary with the single most useful next step,
  tappable where the surface allows. Offer it; never run it unasked.

- Label the stage in plain words ("Draft — not booked, not fully checked
  yet"), never as a bare status code. See the glossary in
  `references/space-ux.md`.

- Promoting, accepting a draft, and saving a plan are planning acts. Only
  what the traveller actually booked and confirmed may be shown as booked.

- A candidate that failed a hard filter is not promotable by a tap: it
  shows why it was rejected, and promoting it first asks which constraint
  may relax.

## Space UX requirements

Any Travel Agent space built on this skill must meet these; they are
requirements, not decoration. Detail in `references/space-ux.md`.

- **Inline editing at the item.** Edit opens the editor at the item itself,
  scrolled into view and focused, with the item identified — never a form
  detached at the top of the page. Save and cancel return to the same item
  at the same scroll position; cancel changes nothing. One editor at a
  time, unsaved changes never silently discarded, destructive actions
  confirmed in place. Anything editable in the space is equally changeable
  by asking Muse in chat, with the saved result confirmed and linked.

- **Promote on every candidate**, as specified in the journey above.

- **Plain-language explainers** for every section, status, and
  non-obvious field, where it appears: Discover, candidate, hard filter,
  rejected, promoted, draft checkpoint, checked plan, each verification
  state (checked with source and date, estimate, unchecked, not
  fact-checked, user-confirmed), budget basis, checklist, wishlist,
  journal, profile, booked. One idea per sentence, no internal jargon,
  status never conveyed by colour alone, every number carrying its basis
  beside it.

- **Cross-links between sections**, bidirectional where both ends exist:
  candidate and its trip; trip and the profile facts that shaped it; trip
  and wishlist/journal; itinerary items and their checklist entries and
  budget lines (one number, two views); dashboard next-actions deep-linking
  to the exact item, landed scrolled-to and highlighted, never merely to a
  tab top. Breadcrumbs and back links on every detail view, returning to
  the previous view at the previous scroll position. Chat replies link or
  reference the exact item they created or changed.

- **Mobile-friendly:** single column, thumb-reachable primary actions,
  large tap targets, day-by-day collapsed by day with the relevant day
  open, decision first and evidence one tap deeper.

- **Bounded views, current first, old archived.** The main view of every
  tab shows only what is current: the next or ongoing trip first on the
  dashboard, today's day open in an itinerary, open checklist items before
  done ones, the live shortlist in Discover. Anything that can grow —
  past/finished trips, rejected or promoted candidates, journal entries,
  wishlist places, itinerary items, checklist items, budget lines, brief
  suggestions and sources — is bounded: grouped (by year, month, day,
  category, or status), collapsed or paginated with an honest
  "Showing X of Y" count, and searchable/filterable once it passes one
  screen. Finished, rejected, promoted, and done items move to a clearly
  labelled archive/history group; they are never deleted to tidy up and
  never left mixed into the current list. No endless lists anywhere.
  Counts in headings and next-actions must match the data exactly, and a
  deferred decision (a shortlist the traveller said they will pick from
  later) is shown as parked, never pushed as a next action. Full rules
  and the detail acceptance checklist are in `references/space-ux.md`
  §9–§10.

## Destination recommendation is the starting point

- Treat recommending suitable destinations as the starting point of this skill,
  not an optional preamble. When the user has no destination, only a region,
  a budget or dates, or asks where to go, discovery is the default first mode.

- Never jump from a vague brief to an itinerary. A plan for a place the user
  never chose is a failure even when every day in it is well researched.

- Build the candidate pool from saved signals explicitly, and say which
  signals you used: wishlist places, including an island wishlist, as
  preferences; the visited journal as diversity context, avoiding
  near-duplicates of recent trips unless the user asks for more of the same;
  never-recommend places as hard filters; stated tastes, such as island
  travel and good food; and season and month fit for the actual travel window.

- Use a monthly place suggestion the user already receives, such as a Feed
  suggestion for the current month in Europe, as one candidate source when it
  fits the brief. It enters the same hard filters as every other candidate
  and never wins by being already suggested.

- Present three to five ranked destinations with trade-offs, hard-filter
  outcomes, and rejected options with reasons, as tappable options or cards
  with photos and maps where Muse tools allow. Keep the evidence behind the
  presentation in the space.

## Where before what

- Generate a diverse candidate pool from the brief. Do not prematurely optimize
  around famous destinations or one transport hub.

- Apply hard filters first: entry feasibility, calendar feasibility, reachable
  travel time, budget baseline, mobility and accessibility needs, dietary needs,
  season and climate deal-breakers, and explicit exclusions.

- Never let a destination that fails a hard constraint win on charm, score, or
  preference fit. Keep preferences and hard constraints in separate lists.

- Research surviving candidates on comparable evidence: transport, lodging,
  food, local transport, season, entry, safety notices where relevant, and fit
  with the requested experiences.

- Normalize every price to the same basis before comparing: per person, same
  currency, same dates or window, same party size, same inclusions. State the
  basis beside the figure, never only at the top.

- Present three to five options unless the user asks for the broader pool, with
  one credible alternative carrying a different trade-off when useful.

- Say why this and not that, and what was filtered out and why. Never hide an
  entry, weather, transport, or budget compromise behind a single score.

- Give no invented destination score. Counts and comparisons describe evidence,
  and uncertainty stays visible beside them.

- Stop before ranking when no candidate survives. Name the smallest set of
  conflicting constraints and ask which one may relax. Label conditional options
  as possible only if that constraint changes.

## Draft before detail

- End feasibility in a draft the user can accept or reject, not in a long chat
  message and not in a full itinerary.

- Put real fares and nightly prices for one or two areas, a labelled all-in
  estimate per person, one line per day, and every open question the full plan
  needs answered into the draft.

- Research no anchors, opening hours, or weather until the dates are final,
  because those facts are keyed to a weekday and move when the dates move.

- Start construction only on the user's answer to the draft. A user who only
  wanted to know whether the trip works stops at the draft.

## Sourced, dated, or labelled unchecked

- Never invent a price, fare, timetable, opening hour, entry rule, rating, or
  availability. Use live sources for bookable or time-sensitive claims.

- Mark every important claim as an estimate, researched current information with
  source and check date, or user-confirmed. Never present remembered information
  as current fact.

- Label anything not checked as unchecked, beside the claim itself. A plan that
  skipped fact-checking is labelled not fact-checked at the top, where the user
  will see it before booking from it.

- Open a detail page for one real item before writing that a class of evidence
  could not be obtained. A listing page is not a probe, and a blocked platform
  is a fact about that platform, not about the destination.

- Compare the direct provider with a suitable public comparison platform when
  live access permits, chosen for coverage, locale, language, currency, and
  cancellation transparency. Never hard-code one marketplace as the default.

- Route maps, transit, flights, hotels, and tickets by the destination service
  market and the traveller's normal service access. Never recommend a VPN,
  proxy, account workaround, or credential sharing to make a service work.

- Never challenge a user-confirmed fact. Verify its checkable consequences
  instead of re-litigating the traveller's own statement.

## Construct the checked plan

- Build transport, lodging areas, local mobility, activities, pacing, meals,
  reservations, and a line-item budget only after the destination and dates are
  decision-ready.

- Check every daily route for geographic and physical feasibility: order,
  distances, walking burden against the stated limit, transfers, and the last
  train or return leg home before calling anything bookable.

- Answer the first hour on the ground: payment, connectivity, emergency number,
  and health or insurance position, each researched with source and date, or
  labelled unverified, or not applicable with a reason.

- Give every full sightseeing day researched lunch and dinner options, and
  arrival or departure days the realistic meal. Name a specific venue, its
  registered name, rating with scale and count or an honest no-rating reason,
  price per person, reservation need, and opening hours for that weekday.

- Never schedule a meal at a venue whose hours for that weekday were not
  checked. A named seating time is a claim that the venue is open then.

- Compare normally two flight or ground-transport candidates and two to three
  stays per base, like for like on dates, party, baggage, cancellation, taxes,
  and total price. Explain a single option with a researched reason.

- Check availability and the total for the stay on the property or operator page
  before a card claims either. A search result is a shopping lead, not evidence
  the traveller can complete the booking.

- Make budget lines sourced, dated, and adding up, with every included category
  itemised and every excluded or unverified category named with a reason.

- Carry what the traveller asked for, not only what they cannot have. Point
  anchors at ranked must-haves in the traveller's own words, and name any
  must-have the season or place cannot deliver, with the reason.

- Use coordinates, not captions, for map endpoints, in the provider's own order,
  and venue links keyed on the venue's real registered name.

- Cover the complete trip, and name anything not covered with a reason:
  transport to and from the destination and locally, lodging areas and
  specific stays, day-by-day sights and activities, meals, reservations and
  tickets, budget per person with its basis, entry and visa position,
  payment and currency, connectivity and roaming, emergency and health,
  weather and season, packing-relevant constraints, the last return leg, and
  booking order: what to book first, and by when.

- Write plan prose with varied shape and specific reasons. Never duplicate the
  same sentence under two headings to fill a field.

## Independent checking

- Spawn parallel subagents with `subagent.spawn` for the five checkers in
  `agents/`: entry, transport, sights and opening hours, bookings and lodging,
  and seasonality, plus two auditors for internal consistency and completeness.

- Give each checker only the plan or its relevant slice and its own prompt. Never
  give it the conversation that wrote the plan or another checker's findings.

- Check places, pins, venues, and walks against map data such as OpenStreetMap
  where practical, because the plan's own numbers cannot catch a wrong pin.

- Resolve every wrong or misleading finding before calling a plan checked. An
  edit after checking is rechecked by section; unchanged sections keep their
  verification.

- Use the light tier only for a genuinely simple trip: inside the country of
  residence or entry already settled, no ticketed intercity legs, no severe
  allergy or stated walking cap, three nights or fewer in one city. When in
  doubt, run the full seven.

- Label any same-context review as exactly that. Never present it as independent
  checking, and never call a skipped check a pass.

## Browse, never buy

- Provide links for the user to inspect and choose. Never add to a cart, log in
  as the user, enter payment, accept a price change, or represent a linked
  option as reserved.

- Book, pay, or change an account only with the user's explicit approval for
  that exact action, and confirm the final price and terms first.

- Read booking confirmations from Gmail only with approval, and save only the
  trip facts needed for the plan, never payment or document details.

## Replan, re-check, debrief

- Restate the delta first on any change, trace its dependencies, keep unaffected
  choices, and return a change log: retained, replaced, new total or risk, and
  any decision needing approval.

- Treat date changes as the dangerous delta. Weekday-keyed facts such as opening
  hours, closure days, and market days must be rechecked, never shifted by hand.

- Re-check a saved plan before the user books from it: fact age, flights or
  trains still on sale, prices still current, entry rules still as stated.

- Watch prices or availability only when the user asks, and surface a change as
  one substantive message with a clear next choice. Never nag.

- Offer a pre-trip check-in at a useful time on the travel day when the user
  wants one: the route, the train or flight, and the first hour on the
  ground, rechecked that morning. One message, timed to be acted on.

- Put confirmed timed items on Google Calendar or deliver a calendar file, with
  correct local time zones, only for what the user decided or booked.

- Ask once after a trip how it went: pace, walking, hotel, food, budget, and
  whether they would go back. Accept a skip, save answers to the journal and
  profile with consent, and sharpen future ranking from that evidence.

- Record visited places as diversity context, wishlist places as preferences, and
  never-recommend places as hard filters. The user's latest request overrides
  every saved preference.

## Client deliverables

- Lead with the recommendation or decision, then the comparison or day-by-day
  plan, the budget basis, the compromises, and the next choice.

- Keep internal checker narration, evidence pointers, and gate language out of
  the traveller-facing plan, while keeping source and check dates visible.

- Save the canonical trip record in the Travel Agent space and link only files
  actually delivered through the workspace.

## Muse tool routing and presentation

- **Chat is the planner; the space is the record.** The traveller can run
  the whole journey by talking — "where in September?", "make Mallorca a
  trip", "accept the draft but slower pace", "what is still unchecked?" —
  and Muse performs the same actions the space's buttons perform, writes
  them back in the same turn, and replies with the result and a link or
  reference to the exact item. The traveller never has to learn the space
  to use the skill, and never has to repeat what memory, profile, wishlist,
  or journal already hold.

- Present the draft checkpoint as tappable options — accept, change dates,
  change budget or pace, drop — with open questions as bounded choices
  where possible, at most three high-impact questions in a turn.

- Route each research need to the Muse capability built for it, and search
  for the relevant Muse skill or connector first with `muse.skill_search`
  and `muse.connector_search`: flight search and booking help for fares,
  hotel search for stays, place discovery and the places connector for
  venues, hours, and ratings, the weather vertical for season and forecast,
  map tools for locations, distances, and directions, and document tools
  for a plan page or calendar file the user wants to keep.

- Verify live on the provider, operator, venue, or official page before
  recommending. Google Flights, official pages, and OpenStreetMap are
  sources, not the only routes, and a search result is a lead, not evidence.

- Present destination shortlists, flight and hotel options, maps, and
  day-by-day plans as rich cards or widgets in chat when Muse tools allow,
  with photos where they help the choice. Keep evidence, sources, and check
  dates behind the presentation in the space. A card is presentation, not
  evidence, and never upgrades an unchecked claim.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for booking confirmations, only with approval.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for confirmed timed items and reminders.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google Flights](https://www.google.com/travel/flights) for comparing flight options and fares, verified on the provider page before recommending.

- Official operator, venue, and government pages for entry, transport, and opening-hour facts, preferred over aggregator summaries.

- [OpenStreetMap](https://www.openstreetmap.org/) for checking place locations, pins, and walking routes against map data.

## Alternatives for better results

- Ask the user to paste a fare, timetable, or confirmation when a site blocks reading it, rather than inventing the missing fact.

- Search employer-style direct sources first for travel too: the operator, venue, or official tourism page before an aggregator summary.

- Offer a nearer or slower alternative when the preferred destination fails a hard filter, and name the constraint it relaxes.
