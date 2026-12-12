# Space UX — what the traveller sees, taps, and understands

> Added in v0.3.0; bounded views and the detail checklist added in v0.4.0. These are requirements for any Travel Agent space (or other
> surface) built on this skill, and for how Muse talks about that space in
> chat. They exist because a correct plan in a confusing interface still
> fails the traveller: if Edit opens somewhere unexpected, if there is no
> obvious way to turn an idea into a trip, or if a status word is unexplained,
> the user cannot trust or use the plan. The method rules in `SKILL.md`
> (hard filters, draft checkpoint, independent checkers, honest unchecked
> labels, browse-never-buy) are unchanged; this file governs how they are
> presented.

## 1. The journey, in the traveller's words

Every trip moves through the same six stages. The space and the chat must
always make three things obvious: **where am I, what does this stage mean,
and what is the one next action.**

| Stage | What the traveller sees | What the traveller does | What Muse does | How it ends |
|---|---|---|---|---|
| **1. Discover** — "Where could I go?" | A short list of destination candidates for a month or window, each with why it fits, its main trade-off, and its hard-filter result. Rejected places are visible with the reason, not hidden. | Reads, compares, taps a candidate to see detail, or asks in chat for different options. | Builds the pool from profile, wishlist, journal, and tastes; applies hard filters; researches survivors on comparable evidence; labels anything unchecked. | The traveller picks one candidate and taps **Make this a trip**, or asks for a new shortlist. Nothing is booked or committed. |
| **2. Promote** — "Make this a trip" | One clear button on every candidate. Tapping it creates a draft trip and takes the traveller straight to it. The candidate card now says "Promoted — open trip". | Taps once. No form, no re-typing the destination or month. | Creates a linked draft trip carrying over destination, month/window, why it was recommended, trade-offs, hard-filter outcome, and every unchecked item, still labelled unchecked. Marks the candidate promoted. | A draft trip exists in Trips, linked back to the candidate it came from. |
| **3. Draft checkpoint** — "Does this trip basically work?" | A short draft: real fares, nightly prices for one or two areas, a labelled all-in estimate per person, one line per day, and the open questions. A plain explainer says this is a feasibility check, not a booking and not the full plan. | Answers with tappable options: accept, change dates/budget/pace, or drop it. Answers the open questions. | Checks only what can kill the trip (entry, reachability, budget). Does not research opening hours or weather before dates are final. | Accept → construction. Change → revised draft. Drop → trip archived, candidate stays visible as not chosen. |
| **4. Checked plan** — "What exactly will I do each day?" | Day-by-day itinerary, stays and transport compared like for like, meals, budget with its basis, checklist, and a verification state on every important claim (checked with source and date, estimate, or unchecked). | Reads, edits items in place, taps booking links to inspect and book themselves, asks Muse to change anything in chat. | Builds the full plan, runs the independent checkers, resolves findings, writes everything back to the space, and offers a re-check before booking. Browse, never buy. | The traveller books what they choose, or asks for changes (replanning), or parks the trip. |
| **5. Travel** — "I'm going / I'm there" | The trip in travel order: next leg, first hour on the ground, today's plan, checklist state. Timed items on the calendar if the traveller wanted that. | Follows the plan, asks Muse for changes on the move. | Only if asked: a travel-day check-in rechecked that morning, price/availability watches, replanning around a disruption. No nagging. | The trip ends; visited places move to the journal. |
| **6. Debrief** — "How was it?" | One short set of questions: pace, walking, hotel, food, budget, would you go back. Skippable in one tap. | Answers or skips. | Saves answers to journal and profile with consent; sharpens future discovery. Never invents a destination score from the answers. | The next Discover shortlist is better than the last one. |

Rules that apply at every stage:

- **One obvious next action.** Each screen and each chat summary ends with
  the single most useful next step, as a tappable option or button where the
  surface allows. Offer it; never run it unasked.
- **Stage is always labelled in plain words.** "Draft — not booked, not
  fully checked yet" beats a bare status code. See the glossary in §4.
- **Nothing implies a booking.** Promoting, accepting a draft, and saving a
  plan are planning acts. Only the traveller's own booking, confirmed by
  them, may be shown as booked.
- **Chat and space never disagree.** Whatever Muse says in chat about a
  stage, price, or status is what the space shows, written back in the same
  turn. If a write fails, say so; do not describe unsaved state as saved.

## 2. Inline editing — edit where the item is

The single most damaging interface defect in a planning space is an Edit
action that opens a form somewhere else (for example at the top of the
page), leaving the traveller unsure which item they are editing or losing
their place in a long itinerary. Requirements:

- **Edit in place.** Tapping Edit on an itinerary item, candidate, checklist
  item, place, or trip field opens the editor at that item — inline,
  expanded within the card or row — never as a form detached at the top of
  the page or in a different section.
- **Scroll to and focus.** If the editor must appear elsewhere in the
  layout, the view scrolls so the item and its editor are visible together,
  and focus lands in the first editable field. The traveller never has to
  hunt for the form they just opened.
- **Identity stays visible.** The editor shows what is being edited (item
  name, day, destination) while editing, so a long list cannot cause a
  wrong-item edit.
- **Position is preserved.** Saving or cancelling returns the traveller to
  the same item at the same scroll position, with the change visible in
  context. Cancel changes nothing and returns to exactly where they were.
- **One editor at a time.** Opening a second editor closes or resolves the
  first; unsaved changes are never silently discarded — warn or keep them.
- **Chat is an equal editing route.** Anything editable in the space is
  changeable by asking Muse in chat ("move dinner to 19:30", "drop the
  museum on day 3"), and Muse confirms the saved result with a link or
  reference back to the item. The space must reflect chat edits immediately,
  and vice versa.
- **Destructive actions confirm in place.** Delete/remove asks for
  confirmation at the item, names what will be removed, and offers undo
  where the surface allows.

## 3. Promote: from candidate to trip in one tap

Discovery is useless if a chosen candidate cannot become a trip without
re-typing it. Requirements:

- **Every Discover candidate carries a "Make this a trip" action** — on the
  card itself, not buried in a menu — including candidates for a specific
  month in a month-by-month shortlist.
- **One tap creates a linked draft trip** in Trips. No intermediate form.
  Dates, budget, and party can be refined afterwards in the draft
  checkpoint; they are not prerequisites for promoting.
- **Carry everything over:** destination, month or window, why it was
  recommended, the trade-offs, the hard-filter outcome, the evidence and
  its dates, and every unchecked item — still labelled unchecked in the
  trip. Promotion never upgrades an unchecked claim to a checked one.
- **Link both ways.** The candidate is marked "Promoted" with a link to the
  trip; the trip shows "From Discover: <candidate>, <month>" linking back.
  Promoting twice does not create duplicates: the second tap opens the
  existing trip.
- **Land on the trip.** After promoting, the traveller is taken to the new
  draft trip with a one-line explanation of what just happened and what the
  next step is (the draft checkpoint), plus a back link to Discover.
- **No booking is implied**, and the copy says so: "Draft trip created.
  Nothing is booked. Next, Muse checks whether it basically works."
- **Rejected candidates are not promotable by accident.** A candidate that
  failed a hard filter shows why and has no promote action, or promoting it
  first asks which constraint the traveller wants to relax. A hard-filter
  failure can never be promoted by charm or by a tap.
- **Chat parity.** "Make the Mallorca one a trip" in chat does exactly what
  the button does, and Muse replies with a link/reference to the created
  draft trip.

## 4. Plain-language explainers — every section, status, and field

Assume a smart traveller who has never seen this system and may be reading
in a second language. Every section, status, and non-obvious field carries
a short explainer where it appears — one or two plain sentences, not a
manual elsewhere. Minimum set (adapt wording, keep meaning):

- **Discover:** "Destination ideas that passed your must-haves for this
  month. Nothing here is booked. Tap 'Make this a trip' on one you like."
- **Candidate:** "A place Muse researched for this window. The trade-off is
  the main downside to weigh."
- **Hard filter:** "A must-have that cannot be traded away — for example
  entry permission, dates, or budget cap. A place that fails one is out,
  however nice it looks, and the reason is shown."
- **Rejected:** "Ruled out by a hard filter. The reason is stated so you can
  tell Muse if that constraint can change."
- **Promoted:** "You turned this idea into a draft trip. Open it to continue
  planning. Nothing is booked."
- **Draft trip / draft checkpoint:** "A quick feasibility check: real fares,
  rough nightly prices, a labelled cost estimate, one line per day. It
  answers 'does this trip basically work?' before Muse plans every day.
  Accept, change, or drop it — nothing is booked either way."
- **Checked plan:** "The full day-by-day plan. Important facts were checked
  against live sources and reviewed by independent checkers; each claim
  shows its source and check date, or is labelled unchecked."
- **Verification states**, shown beside the claim, never only in a legend:
  - *Checked (source, date):* "Muse verified this on the stated date.
    Prices and hours can still change; re-check before booking."
  - *Estimate:* "A reasoned approximation, not a live price."
  - *Unchecked:* "Muse has not verified this yet. Do not book from it
    without checking."
  - *Not fact-checked* (whole plan): "This plan skipped independent
    checking. Treat every fact as unverified."
  - *User-confirmed:* "You told Muse this (for example, a booking you
    made). Muse checks consequences, not your statement."
- **Budget basis:** "Per person, in <currency>, for <party and dates>,
  including <categories>. Excluded categories are named with reasons."
- **Checklist:** "Things to do before departure — bookings to make,
  documents, packing. Ticking an item is your record, not a booking."
- **Wishlist:** "Places you want to go. Muse tests them against each trip's
  must-haves; being on the list does not guarantee a place fits a month."
- **Journal:** "Places you have been. Muse uses it to avoid recommending
  near-duplicates of recent trips."
- **Profile:** "Your base, tastes, pace, and constraints. Muse reads this
  before asking you anything, so you do not repeat yourself. Edit it any
  time; your latest request always wins over a saved preference."
- **Booked:** only for what the traveller actually booked and confirmed.
  Everything else is "option", "draft", or "planned", and the copy keeps
  that distinction sharp.

Explainer rules:

- Explain at the point of confusion: section headers, first appearance of a
  status, and any field whose name is system jargon.
- One idea per sentence, concrete words, no internal vocabulary (no "gate",
  "pipeline", "checker narration") in traveller-facing copy. Independent
  checking may be described as "reviewed independently" without exposing
  the machinery.
- Numbers always carry their basis beside them (per person, currency,
  dates, inclusions). A bare number is a defect.
- If a label needs a paragraph to explain, rename the label.

## 5. Cross-links — sections that know about each other

A planning space fails when each tab is an island and the traveller must
remember how things relate. Required links, all bidirectional where both
ends exist:

- **Candidate ↔ trip:** promoted candidate links to its trip; trip links
  back to the candidate and the shortlist it came from, including the
  rejected alternatives and why.
- **Trip ↔ profile:** the trip shows which profile facts shaped it (base,
  pace, tastes, constraints) with a link to edit them; changing the profile
  prompts Muse to ask whether affected trips should be re-checked.
- **Trip ↔ wishlist and journal:** a trip whose destination is on the
  wishlist says so; after travel and debrief, the place moves to the
  journal and the trip links to that journal entry. Wishlist and journal
  entries link to any related candidate or trip.
- **Itinerary ↔ checklist and budget:** a checklist item that exists
  because of an itinerary item (ticket release, reservation, check-in)
  links to that item and day; budget lines link to the itinerary items
  they price, and an item's cost is visible from the item itself. Editing
  a cost in one place updates the other — one number, two views.
- **Dashboard / home next-actions deep-link to items:** "Draft waiting for
  your answer", "3 unchecked items before booking", "Checklist: 2 due this
  week" each link directly to the exact trip, section, and item — landing
  scrolled to it, highlighted — never merely to a tab top.
- **Breadcrumbs and back links:** every detail view shows where it sits
  (Trips › Mallorca, September › Day 3) and a working back link that
  returns to the previous view at the previous scroll position. Deep links
  from chat land on the item, with the breadcrumb showing how to get out.
- **Chat ↔ space:** when Muse creates or changes something, the reply
  names it and links or references the exact item. When the traveller
  edits in the space, Muse's next summary reflects it without being told.

## 6. Mobile and readability

Trips are read on phones, often while travelling. Requirements:

- Single-column, thumb-reachable primary actions; the next action and
  "Make this a trip" are never hidden behind hover or a menu.
- Tap targets are comfortably large; editing works without precision
  tapping, and inline editors (§2) keep the item visible above the
  on-screen keyboard.
- Day-by-day plans collapse by day, with today/selected day open; the
  first hour on the ground and the next leg are reachable in one tap
  during travel.
- Text stays plain and scannable: short lines, the decision first, evidence
  and sources one tap deeper rather than crowding the card.
- Status is never conveyed by colour alone; the word (Checked, Estimate,
  Unchecked, Booked) is always present for accessibility and for reading
  in bright light.

## 7. What Muse does with this in chat

- **Chat is the planner; the space is the record.** The traveller can run
  the whole journey by talking: "where in September?", "make Mallorca a
  trip", "accept the draft but slower pace", "what is still unchecked?".
  Muse performs the same actions the buttons perform, writes them to the
  space in the same turn, and replies with the result and a link/reference
  to the item.
- **Destination recommendation is the starting point** whenever there is no
  chosen destination: profile, wishlist, journal, tastes, and season feed
  a hard-filtered shortlist, saved into Discover, presented as tappable
  options or cards. Never jump from a vague brief to an itinerary.
- **Draft checkpoint as tappable options:** accept / change dates / change
  budget or pace / drop, plus the open questions as bounded choices where
  possible. At most three high-impact questions in a turn.
- **Live verification routing:** fares, stays, venues, hours, weather, and
  maps go to the Muse skill or connector built for each (flight search,
  hotel search, place discovery/places, weather, maps), verified live on
  the provider or official page before recommending. A search result or a
  card is a lead, not evidence, and never upgrades an unchecked label.
- **Proactive help only when asked:** price or availability watches,
  travel-day check-ins, and trip-tied reminders (ticket releases,
  reservation windows, check-in, the train to catch) are set up only with
  the traveller's agreement, each as one substantive message with a clear
  next choice. Never nag, never book from a watch.
- **Memory and profile do the remembering:** tastes, base, pace, and
  constraints are read before asking; debrief answers update journal and
  profile with consent and sharpen the next shortlist. The traveller's
  latest request overrides every saved preference.
- **Honesty labels survive every surface:** unchecked stays unchecked
  through promotion, cards, widgets, and summaries until live checking
  actually happens. Browse, never buy: links for the traveller to inspect
  and book themselves; booking, payment, or account changes only on
  explicit approval for that exact action.

## 8. Acceptance checks for a space built on this skill

Before calling a space ready, walk these as the traveller would:

1. From a Discover candidate, one tap on "Make this a trip" creates a draft
   trip with destination, month, rationale, trade-offs, and unchecked items
   carried over; the candidate shows "Promoted" and links to the trip; the
   trip links back. Repeating the tap opens the same trip.
2. Editing any item in a long itinerary opens the editor at that item,
   focused, with the item identified; save and cancel both return to the
   same scroll position.
3. Every section, status, and field in §4 shows its explainer where it
   appears; no status is colour-only; every number shows its basis.
4. Dashboard next-actions, breadcrumbs, back links, and chat links land on
   the exact item, highlighted, with a way back.
5. The whole journey works on a phone-width screen with thumb-reachable
   primary actions.
6. Nothing anywhere implies a booking that the traveller did not make, and
   no unchecked claim lost its label on any surface.

## 9. Bounded views — current first, old archived, no endless lists

A traveller's record only grows: trips finish, shortlists accumulate,
journal entries pile up. A main view that renders everything ever saved
buries today under history and is a defect, however correct each card is.
Requirements:

- **Current first on every main view.** Dashboard: the next or ongoing
  trip is the first substantive block, before explainers and suggestions;
  at most one primary next action, plus at most two secondary ones.
  Itinerary: today (or the next upcoming day) open, other days collapsed
  by day. Checklist: open items first; done items collapsed under
  "Done (N)". Discover: the live shortlist only. Places: wishlist
  (future) before journal (past), or tabs/anchors that make the split
  obvious without scrolling past history.
- **Everything that can grow is bounded.** Past/finished trips, rejected
  and promoted/selected candidates, journal entries, wishlist places,
  itinerary items, checklist items, budget lines, research-brief
  sections/suggestions/sources, and map pins: show a bounded first group
  (for example next 5 trips, current month of candidates, latest 10
  journal entries), then "Show more" / pagination with an honest
  "Showing X of Y" count. Never render an unbounded list because today's
  data happens to be small.
- **Archive, don't delete, don't mix.** Finished trips go under
  "Past trips" grouped by year; rejected candidates under a collapsed
  "Rejected — and why (N)"; promoted candidates leave the live shortlist
  (shown as a one-line link to their trip, or in an archive group);
  done checklist items collapse; stale briefs show their research date
  and collapse behind their summary. Archiving is a view rule, not a
  data change: nothing is deleted or re-statused to tidy a list.
- **Grouped and searchable at scale.** Once a collection passes roughly
  one screen (about 10 items), it gets grouping (year, month, day,
  category, status) and a search/filter that matches name, place, and
  notes, with a distinct "no matches for '<query>'" empty state that
  offers to clear the search. Deep links to an item inside a collapsed
  or paginated group must expand/reveal that group and highlight the
  item — a link that lands on a hidden item is broken.
- **Counts are exact and labelled.** Heading and next-action counts match
  the underlying data and say what they count ("7 shortlisted of 8
  candidates", "checklist 1 of 2 done"). A count that silently excludes
  a status is a defect. Readiness copy names what it counts ("2 of 13
  itinerary plans booked"), never a bare fraction.
- **Parked means parked.** A shortlist, wishlist, or profile the
  traveller explicitly deferred ("I'll pick a month and budget later")
  is presented as saved-and-waiting, not as a pushed next action, and
  never with "start with X, tap Make this a trip" pressure. One calm
  line with a link is enough; the next action belongs to the nearest
  real trip.
- **Empty states are distinct.** No trips yet, no candidates yet,
  wishlist empty but journal full, journal empty but wishlist full,
  checklist complete, search with no matches, and load failure are
  different states with different copy and a next step each. A section
  with nothing in it says so in one line instead of vanishing (unless
  the whole tab explains the split at the top).
- **Sorting is stated and stable.** Trips by start date (undated drafts
  after dated trips, newest first within the group), candidates by rank
  then month, journal newest first, wishlist alphabetical or by added
  date — whichever is chosen, the order is deterministic, ties broken
  explicitly, and "first" items referenced in copy (next trip, first
  candidate) come from that same sorted order, not raw storage order.

## 10. Detail acceptance checklist

Careless details destroy trust faster than missing features. Before
calling a space ready, verify each of these against the real data:

1. **Data preserved, counts proven.** Record counts before and after any
   rebuild or test: trips, candidates by status, wishlist, journal,
   itinerary items and checklist items per trip. They match exactly, or
   every difference is named and intended. Sandbox promote/edit/delete
   tests are fully undone (test trip removed, candidate restored to its
   prior status) and re-counted; a leftover test trip is pollution.
2. **Dates and weekdays verified.** Every displayed date, weekday,
   countdown, and "today/tomorrow" label is computed from the stored
   date in the traveller's timezone and spot-checked (for example a
   Saturday outing and a Friday–Sunday flight). Past trips never show a
   future countdown; ongoing trips say so; undated drafts say "dates not
   set", never a guessed month as a date.
3. **No duplicates, no silent failures.** Promote, add-to-checklist,
   add-place, and add-candidate are idempotent or warn on an exact
   duplicate. Every mutation surfaces its error in place; a swallowed
   error (toggle, delete, save) that leaves the UI lying is a defect.
4. **Deletes confirm by name.** Every remove/delete — trip, item,
   checklist item, place, candidate — confirms in place naming the exact
   item and what else goes with it. No one-tap destructive icon buttons.
5. **Forms validate honestly.** End before start, negative or fractional
   travellers, invalid currency codes, malformed money (including
   European decimal commas), and empty required fields are caught with
   plain messages before saving; invalid values can never crash a
   render (for example currency formatting).
6. **Focus, scroll, and highlight restore.** Edit opens at the item,
   focused, identified; save/cancel return to the same item and scroll
   position; back returns to the previous view and position; deep links
   land on the exact item, expanded and highlighted. One editor at a
   time; unsaved changes are never silently discarded.
7. **Copy is current and consistent.** Labels for the same status match
   everywhere (card, detail, chat); no stale counts, months, or
   "start with…" copy survive a data change; explainers match what the
   buttons actually do; chat-vs-space responsibilities are stated once,
   plainly, where the traveller lands.
8. **Mobile and accessibility probe.** Phone-width render with no
   horizontal overflow, no clipped primary actions, tap targets at
   least about 40px, status never colour-only, aria labels naming the
   item they act on, and keyboard focus visible. Verify with a real
   probe/screenshot, not by assumption.
9. **Bounded-view walk.** With current data and with an imagined 10x
   dataset, every list in §9 stays bounded, grouped, searchable, and
   archived correctly; the current trip/day/open items are reachable
   without scrolling past history.
10. **Honest limits stated.** Anything not verified live (prices, entry
    rules, availability) keeps its unchecked label; anything not tested
    (a flow, a viewport, a restore) is reported as untested, not implied
    to pass. Browse, never buy; no bookings, watches, or reminders are
    created unasked.
