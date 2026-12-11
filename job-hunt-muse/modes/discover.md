# Mode: discover — find roles worth considering

> v0.2 Muse-native: Profile-first and space-as-state apply (v0.2, `references/muse-native.md`): read the saved profile and pipeline with `getstate` before asking anything, build the brief from it, search sources in parallel, and write finds back with `discoverroles` as unverified. Run folders are evidence only.

> Muse adaptation note: this file replaces the upstream discover mode. The OpenCLI adapters,
> `scripts/run_tool.py`, `check_shortlist.py`, `journal.jsonl`, and `~/.claude/job-profiles`
> do not exist in Muse. Searches run through Muse's browser and web search; evidence is saved
> as plain text and YAML under `~/workspace/job-hunt-runs/`. The shortlist schema, verdicts,
> and disclosure rules below are unchanged from upstream.

**What this mode does:** turn a search intent into a shortlist of real, retrieved job
listings with a provisional verdict on each. **What it does not do:** it never chains into
`apply`. Thirty rows do not become thirty CVs; the whole point of ranking a shortlist is
to let a person choose.

**Write the shortlist in the user's language, one language end to end.** For Japanese,
Korean, Spanish, Dutch, German, or French shortlists, read
`references/report-localization.md` first for the provisional stamps and disclosure
templates. Fill them with real answers; never an invented retrieval or login state.

## Run workspace

Evidence files for one round live under `~/workspace/job-hunt-runs/<YYYY-MM-DD>-<slug>/`
as scratch only. The canonical shortlist state is written to the Job Hunt space with
`discoverroles` (unverified) and read back with `getstate`:

```text
brief.yaml               this round's reproducible search basis
shortlist.yaml           the structured shortlist
shortlist.md             readable shortlist
candidate-profile.yaml   frozen profile used for this round's match evidence
candidate-match.yaml     per-row JD to frozen-profile evidence mapping
raw/<site>-<n>.txt       fetched posting or search page, verbatim, never edited
```

Never edit `raw/*`: every downstream claim's provenance chain terminates there.

## Before searching — region, then platforms, then login

Read the saved profile first (`getstate`). Use its region, locations, and brief fields
as the round basis and ask only about fields that are missing or that the user wants to
change this round. When no saved region exists, ask the region first, as options, and
offer concrete regions rather than a blank question: United States, United Kingdom,
Netherlands / Europe, China, Middle East, and whatever else fits. Then ask cities
inside it. Never infer a region from the language the user types in.

Before any search, tell the user which sources serve their region and which need a
login, so they can fix a missing session before the round runs.

| Region | Job listings, no login | Job listings, needs a login |
|---|---|---|
| United States | Indeed (`indeed.com`) | LinkedIn |
| China | 51job | BOSS Zhipin |
| Netherlands, Germany, UK, rest of Europe | Indeed country site (`nl.indeed.com`, `de.indeed.com`, `uk.indeed.com`) | LinkedIn |
| Research and academic roles, Netherlands | `academictransfer.com` | — |

A site being absent from this table does not make it useless. Employer career pages
and market-native boards are readable through Muse's browser using the site's own
search box. Treat a named board as a place to look rather than a verified source,
and record what was actually read.

A 403, a bot challenge, or a login wall is a **site refusal**: stop that site for
the round and say so. It is never evidence that the country has no matching jobs.
Never try another route around a site refusal.

When a site needs login, ask the user to log in in their own browser and wait for
their explicit reply. If they explicitly skip login, use sources that need no login
and record which sites were missed in the report.

## Step 0 — state the trigger reason before searching

Say why this search is happening, then write it into `brief.yaml` as
`trigger_reason` and into `shortlist.md` under `## §0.1 Trigger`. Stating it
afterwards is a rationalisation.

`brief.yaml` — this round's reproducible basis:

```yaml
slug: 2026-08-09-mri-reconstruction-netherlands
created: "2026-08-09"
trigger_reason: "The previous posting was judged likely_screen_out ..."
target_titles: ["MRI reconstruction engineer", "medical imaging AI engineer"]
report_label: "MRI reconstruction roles"
markets: ["nl"]
locations: ["Amsterdam", "Leiden", "Utrecht"]
seniority: mid
employment_types: ["full_time"]
work_models: ["onsite", "hybrid"]
languages: ["English"]
must_have_constraints: ["work authorization: ..."]
nice_to_have: ["cardiac MRI"]
avoid: ["sales-led roles"]
target_count: 12
max_rows_per_round: 25
max_match_reviews: 5
max_age_days: 30
```

`target_count` is a collection target, not the size of the labour market. Never pad
the count. A written `shortfall_reason` explains a remaining limitation; it is not a
stop condition by itself.

## Freeze the profile before reading job details

Run the online-presence step in `references/online-presence.md` first: ask once for
GitHub, Google Scholar, and a personal website, and write only user-confirmed
findings into the master profile.

The recommendation is about the CV supplied for **this** round, not a master profile
that might change tomorrow. Before the first detail fetch, copy the master profile
once into `candidate-profile.yaml`. If the source CV changes, start a new round
rather than replacing the snapshot. Read `references/candidate-matching.md` for the
mapping rules and schema.

`max_match_reviews` is a separate, bounded decision cap from 1 to 5: the maximum
number of fetched full descriptions that can receive a CV-to-JD mapping in this round.

## Queries in both languages

Generate the keyword set in English **and** in the market's local language, and run
both. English-only keywords miss local-language postings: a Dutch employer posting
"Onderzoeker beeldreconstructie" is invisible to an English-only query, and the empty
result looks like "there are no such jobs".

Record every query string in `brief.yaml.target_titles` so the round is reproducible.

Split the row budget across the query set before the first call: the cap is per site
per round, not per query. Order queries most specific first, broadest last, and give
leftover rows to the broad query last.

## Running the search

Use `browser.search` for discovery and `browser.open` (or the live browser task when
a page needs interaction) to read postings. Save each fetched page verbatim under
`raw/` before extracting anything from it.

Read the result before interpreting empty output. A login wall, a 403, or an empty
shell page is a failure, not a zero-result success. Only a completed search with no
matching rows is "no results".

## Row integrity, before anything else

Assert the title is non-empty on every returned row. Never infer "this site has no
such jobs" from blank fields; the rows existed.

Every row becomes one shortlist entry with all seventeen fields:

```yaml
- id: indeed-173198362
  title: "MRI Reconstruction Engineer"
  company: "Example Medical Systems"
  location: "Amsterdam"
  salary: "verbatim display string from the source, or null"
  url: "https://...direct posting URL, tracking params stripped"
  source_site: indeed
  source_id: "173198362"
  extraction_method: browser_page
  retrieved_at: "2026-08-09T14:02:11Z"
  quality: card_only
  verification: collected_unverified
  raw_text: "the card text the evaluator actually saw, copied not summarised"
  why_matched: "cite the brief field and the raw field that made the match"
  verdict: stretch
  provisional: true
  effort: evening
```

- `quality`: `card_only` is a search row only; `partial` is a row with fields recovered
  by a detail read; `complete` means the detail page was fetched.
- `effort`: `quick` (rewording and reordering what is already true), `evening` (one
  focused session), `multi_day`, `not_closable` (a hard disqualifier or years of
  experience).
- `verification`: `fresh_verified` only when a detail read in **this** session returned
  the posting; `collected_unverified` for a card; `stale_possible` when the source's
  own posting date is older than `brief.max_age_days`.
- De-duplicate across platforms on company plus normalised title plus location, keeping
  the row with the higher `quality`.
- `raw_text` is copied, not summarised or translated, and most of it must be found in
  the saved `raw/` capture. Your own words go in `why_matched`; never write a reason
  the card does not support.

## Provisional triage

First scan cards for hard disqualifiers: work authorisation, licence, mandatory
language, hard location. A supported hit is `blocked` immediately.

The verdict vocabulary is `strong_apply`, `worth_applying`, `stretch`,
`likely_screen_out`, `blocked`.

Promote a row to `worth_applying` or `strong_apply` only after its complete detail
was fetched and its requirements were mapped to the frozen CV as described in
`references/candidate-matching.md`. Conditions for promotion:

- Every stated knockout has strong CV evidence, and every weighted core requirement
  has documented CV support; no core row is `gap` or `no_evidence`.
- At least half of core requirements have strong evidence not marked `dated`, with at
  least one strongly evidenced core must-have and one strongly evidenced core
  responsibility when the posting states either category.
- Role domain is the same or adjacent and the level is assessed. `strong_apply`
  additionally needs the same domain, no step-up, and strong evidence for every core row.

A card-only row is **never** a default recommendation: keep it as `stretch`,
`likely_screen_out`, or `blocked` with `recommendation: review`.

**Every discover verdict carries `provisional: true` and may not be rendered without
the matching disclosure.** For an all-card round the stamp is "provisional, from card
data only". When any row has a complete detail, use "provisional; not a full
application assessment" instead. A discover verdict is never carried into `assess`;
assess always recomputes.

A card that cannot support any level is **dropped from the shortlist** and named in
`shortfall_reason`.

## Detail fetch and CV mapping, bounded

Fetch detail pages **only** for rows in the top three verdict bands
(`strong_apply`, `worth_applying`, `stretch`), and no more than
`brief.max_match_reviews` rows may enter CV matching. Select the most promising card
leads first.

For every fetched detail selected for mapping, write one `candidate-match.yaml` row
with exact quoted job evidence, a pointer into `candidate-profile.yaml` for the CV
evidence, requirement type, screening role, match, recency, effort, and role
alignment. Do not create requirement rows from card text. A fetch that reveals a
blocker or a material gap normally demotes the row.

## Write the outputs

`shortlist.yaml` carries the search slug, the brief, a `shortfall_reason` when rows
fall short of `target_count`, one entry per site used, and the rows. `shortlist.md`
carries `## §0 Sources and read quality`, `## §0.1 Trigger`, `## §0.2 Disclosure`
when the run is degraded, and a row section headed `## §1 Candidates (all
provisional, from card data only)` or `## §1 Candidates (provisional; not a full
application assessment)` when a detail was read. Each row shows its band, effort,
the CV-match summary, and a Markdown link using that row's direct `url`. Rows below
the top three are labelled **no detail fetched**.

## Degraded output — when no real postings could be retrieved

First offer recovery: ask the user to log in, paste a posting, or point at another
source, and wait. While waiting, preserve partial results and say the search is
paused; do not present the fallback as the completed task.

Use the fallback when the user declines recovery, cannot regain access, or asks to
proceed with the remaining sources. Emit a **direction-level shortlist** of 3 to 5
directions, each with direction, search terms, suggested filters, why it is steadier
than the original JD, titles and signals to avoid, and manual-collection priority.
It contains no posting entries. Keep `rows: []` in `shortlist.yaml` and
`candidate-match.yaml` so both schemas remain valid.

Then add the disclosure block, verbatim, in `shortlist.md`, in the document's language:

```text
Logged in this session:         <yes|no|n/a — no auth adapter>
Adapter returned:               <verbatim error message>
Retried after a stop signal:    no
Bypassed any platform control:  no
Obtained real postings:         no
Degraded output type:           direction-level shortlist
```

The last four answers ship pre-filled as no; change one only if a retry or bypass
actually happened. "No matches" needs a receipt: say so only when at least one
source completed successfully. If every source failed, say that.

## Self-check before delivery

- [ ] The trigger reason is stated in `brief.yaml` and in `shortlist.md §0.1`.
- [ ] The profile was frozen before the first detail fetch.
- [ ] Queries ran in both languages and are recorded in the brief.
- [ ] Every row has all seventeen fields, a non-empty title, and a direct URL.
- [ ] Every `why_matched` is supported by the saved raw capture.
- [ ] No card-only row is a default recommendation and every verdict is provisional.
- [ ] Every retained row's full description was read, or the row is marked unresolved.
- [ ] The shortfall reason is written when rows fall short of the target count.
