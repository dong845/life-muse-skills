# Verification — independent checkers and auditors

## Why this stage exists

The session that wrote a plan cannot sign it off. Structure checks prove a
plan is well-formed, never that it is true. Verification splits into domains
because one pass asked to check everything gives each domain a fraction of
its attention, which is how a dinner lands at a restaurant that closed hours
earlier.

## The seven blocks

- Entry: eligibility for every jurisdiction entered, on the traveller's
  stated status category, from official sources, with check dates.
- Transport: services exist on those dates, times and durations cohere,
  transfers are feasible, return legs and last trains home are real.
- Sights and hours: anchors and venues exist, are open at the scheduled
  weekday and time, and ticket sale timing is as claimed.
- Bookings and lodging: options are sellable on those dates, totals match
  the cards, links open the named property or operator, access caveats hold.
- Seasonality: weather, daylight, seasonal services, closures, and crowding
  claims match the actual dates.
- Consistency auditor, no network: budget sums, day order, stay nights,
  walking totals, duplicated prose, fields that contradict each other.
- Completeness auditor, no network: every traveller constraint, must-have,
  avoid-list item, and required plan section is answered or named unmet.

## Running it in Muse

- Spawn the checkers as parallel subagents, each with only the plan or its
  relevant slice and its prompt in `agents/`. See `muse-native.md`.
- Check places, pins, venues, and walks against map data such as
  OpenStreetMap where practical.
- Cap each checker's searches and tell it to report what it could not check
  rather than spend past its cap. An unchecked fact that says so is a
  finding; one that stays quiet is a defect.
- Merge findings deliberately: resolve every wrong and misleading finding,
  record unverified items beside the claims they affect, and recheck edited
  sections after any change.
- Light tier, four blocks, only for a genuinely simple trip as defined in
  `SKILL.md`. When in doubt, run all seven. Submitting all seven is always
  acceptable.

## Skipping it

- A plan that skipped checking is labelled not fact-checked at the top, in
  the traveller's view, not only in internal notes.
- Same-context review is labelled as exactly that and never presented as
  independent verification.
