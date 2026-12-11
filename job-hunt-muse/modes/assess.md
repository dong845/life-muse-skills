# Mode: assess — decide whether to apply

> v0.2 Muse-native: Profile-first and space-as-state apply (v0.2, `references/muse-native.md`): read the saved profile and CV with `getstate` first, confirm market only when missing or ambiguous, and write the finished assessment back with `assessrole`. Run folders are evidence only.

> Muse adaptation note: this file replaces the upstream assess mode. `scripts/enter_mode.py`,
> `check_assessment.py`, `count_coverage.py`, `consistency.py`, and `journal.jsonl` do not
> exist in Muse. Counts are computed by hand from the requirement rows and checked against
> the self-check list at the end. The posting schema, verdicts, disclaimer, and strategy
> rules below are unchanged from upstream.

**Entry condition:** a posting exists — a URL, pasted text, or a row the user named from
a shortlist. Nothing else in this file runs until step 1 has produced usable text.

**This mode owns** `posting.yaml`, `posting-source.txt`, `cv-source.txt`,
`evidence-blocks.json`, `fit-assessment.yaml`, and `fit-assessment.md`, all under one
run folder: `~/workspace/job-hunt-runs/<company>-<role>-<YYYY-MM-DD>/`. It reads the
master profile and never writes it.

## 1. Fetch-integrity gate — a 200 OK is not evidence you have the posting

LinkedIn, Workday, Greenhouse, Lever, Taleo, iCIMS, and most portals return a success
status for a login wall, a cookie banner, a bot check, or a search page. Extracting
must-haves off a login wall produces a document that is internally consistent and
entirely wrong, and every later step inherits it.

| Reading | Verdict |
|---|---|
| The specific role and employer are identifiable, with substantive duties and requirements and no indication that the description is truncated | **usable** — proceed, even for a concise posting |
| A login, consent, or bot-check wall replaces the description, or the result is a search card, empty shell, or visibly truncated excerpt | **blocked** — recover the full text with the browser or ask the user to paste it |
| Completeness remains ambiguous | explain what appears missing and ask; never invent requirements |

Word count is a warning signal, not a minimum. A complete short posting can be usable;
a long login page cannot. An incidental sign-in link does not make an otherwise complete
description inaccessible. Already-pasted complete text needs no fetch merely to satisfy
a tool step.

Save whatever you got, verbatim and unedited, as `posting-source.txt`. That file is the
end of the source chain for every downstream claim; editing it makes provenance theatre.
If the posting genuinely cannot be obtained, follow the refusal floor in section 8
before stopping. Never proceed on guessed requirements.

## 2. Market — ask, do not infer

Use the saved profile market when it clearly applies to this role. Confirm the market
only when it is missing, changed, or ambiguous for this posting. Do not match place
names alone: a wrong market card reads exactly like a right one and the reader has no
source text to check it against. Re-ask whenever the posting's location does
not match the stored market.

Markets with tables: `cn`, `nl`, `de`, `uk`, `us`. Anything else means `market: other`
in `fit-assessment.yaml`; explain in the user's language that no convention data is
available for that market, and render no convention card at all. **Never substitute a
neighbouring market's conventions.**

## 3. Extract `posting.yaml` — the complete field list

Twelve names, in this order:

```yaml
role_title: "..."          # exactly as written in the posting
company: "..."             # the exact public employer name
seniority: mid             # intern | junior | mid | senior | lead
location: "..."            # the posting's own location text, verbatim, one string
must_haves: []             # required / essential / minimum / "you must"
nice_to_haves: []          # preferred / bonus / a plus / ideally / advantageous
responsibilities: []       # what the person will actually do, in the posting's words
keywords: []               # exact ATS terms, casing preserved: "PyTorch", "CI/CD"
company_values_tone: "..."
red_flags: []
salary_range: null         # the stated band, or null
application_type: cv       # cv | structured
```

Three fields carry weight far past their size:

- `company` — the **exact public employer name**. Every apply run downstream of an
  assess run that skipped it fails on that line.
- `salary_range` — when present, ask the user **once** whether the band fits. A band
  mismatch is a common silent screen-out and is cheaper to surface now than after a
  full application. If no range is stated, keep it unknown and never invent a band.
- `application_type` — `structured` when the employer requests a supporting statement,
  criterion-by-criterion evidence, a competency response, or a structured application
  form. Essential / Desirable headings alone are not enough. It is the **only** signal
  that routes to a supporting-statement deliverable in `apply`.

Non-English cue words map the same way: `Erforderlich` / `Voraussetzungen` /
`Sie bringen mit` map to must-have; `Wünschenswert` / `von Vorteil` map to
nice-to-have; `Exigé` / `Requis` map to must-have; `Souhaité` maps to nice-to-have;
`必须` / `必备` map to must-have; `歓迎` / `尚可` / `加分` map to nice-to-have.

## 4. Disqualifiers first, and ask

A disqualifier is a wall, not a wish: work authorization, a legally required licence or
clearance, a hard on-site requirement, language fluency, a regulated experience floor.
Surface these **before anything else** and ask the user directly whether they meet them.
No reframing closes a legal barrier, and a "mitigation" that treats one as a wording
problem reads to a recruiter as already handled.

Whenever any requirement row is `screening: knockout` with `match: gap` or
`match: no_evidence`, `fit-assessment.md` opens with a `## Hard blockers` section,
**above** the counts block, naming every such row **by its id**. For other languages,
use the matching heading in `references/report-localization.md`: Dutch
`## Harde blokkades`, German `## Harte Ausschlusskriterien`, French
`## Critères éliminatoires`.

Write the barrier in your own words, in the reader's language. The **id** is what the
self-check keys on.

Record the answer in two fields: what the posting demands goes in `stated_conditions`
(a `type`, a `stance`, and an evidence ref to the JD block it came from); what the
user told you goes in `declared_work_status` — their own words about their own status,
never inferred, and `unknown` when the answer was not clear. Compare the two and say
*these two appear to conflict, check it yourself*, never *you are not eligible*.

## 5. Cut evidence blocks

Run the online-presence step first (`references/online-presence.md`), so confirmed
public work is in the master before `cv-source.txt` is taken from it.

Cut the CV text into blocks `CV-001`, `CV-002`, and so on, roughly a paragraph each,
and the posting into `JD-001`, `JD-002`, and so on. Record them in
`evidence-blocks.json`. A reference that resolves guarantees the claim points at
something real. It does **not** guarantee the claim follows from it. It is a
plausibility bound, not a proof.

## 6. `fit-assessment.yaml` — the complete schema

```yaml
market: nl
verdict: worth_applying         # one of the five, or insufficient_evidence
provisional: false              # always false in an assessment; discover rows carry true
effort: evening                 # overall: quick | evening | multi_day | not_closable
level_direction: lateral        # step_up | lateral | step_down | unclear
declared_work_status: needs_sponsorship
                                # authorized | needs_sponsorship | student_or_graduate
                                # | temporary_route | unknown
stated_conditions:
  - type: sponsorship           # sponsorship | work_authorization | citizenship | clearance
                                # | licence | onsite_location | other
    stance: requires_existing   # requires_existing | offers_support | unclear
    evidence: [{ref: JD-004}]
actions:
  - action: "Publish the torchrun port"
    acceptance: "Repo README shows a two-GPU run log"
    when: before_apply          # now | before_apply | later
conventions_rendered: [nl-example-convention-id]
```

Top-level `effort` prices closing the gaps **as a whole**; a row's `effort` prices that
row. `level_direction` and `effort` are both required: a missing one renders as
"not assessed", which is never a value you may write.

**The requirement rows.** One row per must-have and per named responsibility.

```yaml
requirements:
  - id: R1
    kind: must_have          # must_have | responsibility
    text: "the requirement in the posting's own words"
    level: required          # required | preferred | unclear — what the posting CALLS it
    screening: knockout      # knockout | weighted | nice_to_have — what it DOES at screening
    match: partial           # strong | partial | gap | no_evidence
    recency: recent          # current | recent | dated | undated
    effort: evening          # quick | evening | multi_day | not_closable — to close THIS row
    how_to_close: "..."      # "" when nothing closes it
    evidence: [{ref: CV-012}]
```

Row rules:

- `match: no_evidence` means `evidence: []`. Every other row needs at least one ref
  that resolves. An absent citation never means the thing is absent; it means nobody
  cited it.
- Print every row in `fit-assessment.md` **with its evidence reference**. Block ids
  belong in that table and nowhere else in the prose.
- `level` and `screening` are separate axes on purpose: most "required" lists are
  wish-lists, and counting the label is exactly what turns a missing clearance from a
  **stop** into a score deduction.

## 7. Countable facts, no score

Count by hand from the section 6 rows and write the block in the user's language.
It is the **only** counting path; a second number written by hand will disagree with it.

```text
must-haves strongly evidenced:   8 of 11   (partial 2, gap 1, no evidence 0)
core responsibilities demonstrated: 4 of 6
level match:                     lateral
effort to close the gaps:        evening
apply verdict:                   likely_screen_out
```

The strongly evidenced count takes `strong` only. `partial` and `gap` are never merged
into a covered number. Evidence that is only `dated` counts as `partial`.

**Required disclaimer, immediately under the block, in the reader's language:**

> This is a count of evidence, not a forecast of the outcome. Every item is printed
> with its evidence reference so the denominator can be audited row by row. This skill
> states no interview or hiring outcome estimate and no 0–100 score. Whether to apply
> is your call.

The disclaimer is what stops a count being read as a prediction.

## 8. The refusal floor — insufficient evidence, no verdict

Set `verdict: insufficient_evidence` and print **no** coverage block and **no** verdict
from the five-level list when any of these holds: the posting could not be read, the
CV could not be read, an image source has regions you cannot make out, or the CV is a
skills list with no supporting entries behind it.

Even an early fetch failure must leave `fit-assessment.yaml` with
`verdict: insufficient_evidence`, empty `requirements`, `stated_conditions`,
`actions`, and `conventions_rendered` lists, plus `fit-assessment.md` explaining the
unreadable input and the concrete next input needed. Preserve any captured source. Do
not invent employer, market, evidence blocks, or missing requirements to complete the
normal assessment schema. **When the input cannot support a conclusion, a confident
positive conclusion is forbidden.**

## 9. Market convention cards — verbatim, id-allowlisted

For every entry in `references/market-conventions/<market>.yaml`, render only entries
whose `applies_when` is satisfied, and render the reader text **character for
character**. You may not author, strengthen, or extend an entry, attach a number to
one, or invent one. Do not read the YAML's `source`, `why`, or `unverified` fields
into the card; they are the maintainer's review trail.

**If an entry's `review_by` has passed, still render it, with a "past its review date"
banner in the card's own language.** Rendering a stale card without telling the reader
it is stale is worse than not rendering it.

The one sentence you write in this section is where **this CV** stands against the
convention. It rests on the CV like any other claim, but in prose: name what the CV
shows, never a block id. List the convention ids you rendered in
`conventions_rendered:`.

Conventions feed **neither the verdict nor any consistency check**. They are the one
class of claim with no source text behind them; keeping them out of the arithmetic is
what stops an unciteable assertion moving a citeable conclusion.

## 10. When the verdict is likely_screen_out or blocked: the other half

A verdict without this half is a door closed with nothing behind it. Produce all
three, under a `## What to do instead` heading.

**(a) Exactly one strategy**, from this closed set — not two, not a menu:

| Strategy | Use it when |
|---|---|
| `apply_anyway` | The gap is soft and the cost of applying is an evening |
| `reposition` | The same evidence reads much better against a different role family |
| `skill_sprint` | One named, closable requirement is doing all the blocking |
| `side_door` | A contract, internal transfer, adjacent team, or smaller employer reaches the same work |
| `change_track` | The blocking requirement is structural and not worth closing for this goal |

Naming a rejected strategy in the same section counts as a second one, so contrast it
in prose above the heading, or name it without its token.

**(b) A 30/60/90 table** with exactly these columns: Goal, Action, Acceptance criterion.

**(c) A roadmap carrying a Deliverable column.**

Acceptance criterion and Deliverable are where the entire value of this section sits.
Every row of both tables must also appear in `actions:` in `fit-assessment.yaml`;
that list is the single authoritative to-do list.

## 11. Write the client report from the checked findings

Keep `fit-assessment.*` internal: its complete evidence rows, exact counts, and
required disclaimer stay there. Write `report.md` separately for the job seeker using
`references/report-writing.md`. Lead with the decision, explain relevant experience
and real gaps, and order the next actions. Do not copy the internal record, raw
coverage block, repeated IDs, or engineering disclaimer. A zero count of fully
demonstrated responsibilities must not erase useful partial experience from the
explanation. Preserve the assessment's facts and uncertainty.

Then deliver the report through the run folder and link only the delivered files. Do
not start another mode automatically.

## 12. Self-check before you hand this over

- [ ] `posting-source.txt` is verbatim and unedited; `posting.yaml` carries all twelve
      fields, including `company`, `salary_range`, and `application_type`.
- [ ] Disqualifiers were asked about, and a `## Hard blockers` section names each
      blocking row **by id**, **before** the verdict.
- [ ] Every requirement row prints its evidence reference; no block id appears in prose.
- [ ] `fit-assessment.yaml` carries `level_direction` and `effort`, both set and both
      in enum.
- [ ] The work-authorization answer is recorded: `declared_work_status` (`unknown`
      is a legal answer) and a `stated_conditions` entry for what the posting demands.
- [ ] The coverage block was counted from the rows, not written by hand.
- [ ] The disclaimer is present, unchanged, directly under the block.
- [ ] No percentage, no `n/m` score, no prediction word, except a quoted employer
      rubric with its source named on the next line.
- [ ] Convention cards are verbatim from `references/market-conventions/<market>.yaml`,
      `applies_when` was honoured, and `conventions_rendered` lists their ids.
- [ ] Any rendered entry whose `review_by` has passed carries the "past its review
      date" banner, in the card's own language.
- [ ] If the verdict is `likely_screen_out` or `blocked`: **exactly one** strategy
      token from the closed set, a 30/60/90 table with an acceptance-criterion column,
      and a roadmap with a deliverable column, all mirrored into `actions:`.
- [ ] A discover-stage provisional verdict was **not** copied in. Assess always recomputes.
