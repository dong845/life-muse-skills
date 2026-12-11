# Mode: interview

> v0.2 Muse-native: Profile-first, space-as-state, company research, and voice option apply (v0.2, `references/muse-native.md`): read the role, assessment, draft, and prep notes with `getstate` first, research the company from public sources, offer voice or text mock, assess with independent subagents where practical, and save notes with `addprepnote`.

> Muse adaptation note: this file replaces the upstream interview mode. `scripts/enter_mode.py`,
> `check_mock.py`, `run_mock_tests.py`, `paths.py`, and `journal.jsonl` do not exist in Muse.
> Checks are manual, against the self-check list at the end. The loop shapes, question-log
> rules, scraped-material rules, and assessor rules below are unchanged from upstream.

**Entry:** the workspace holds an application package, **or** the user has a posting plus
a CV and says they have an interview.

**Reads:** `posting.yaml`, `cv.md`, `tailored-profile.yaml`, `fit-assessment.*`,
`interview-brief.md`, `claims.yaml`.
**Interview artifacts:** `mock/`. Also author the client `report.md`. Plus two
append-only write-backs: a `## Walk-back list` section on `interview-brief.md`, and
`source_kind: session-answer` rows on `claims.yaml`. Nothing else in the workspace is
modified, and the master profile is never touched.

## 0. Before the first question

**With an existing application package:** reuse its workspace under
`~/workspace/job-hunt-runs/` if supplied. Otherwise, look through the application
folders there and match the employer and role against their `posting.yaml` files.
Reuse the matched workspace with its original date. If the match is missing or
ambiguous, ask which workspace to use in the same message as the round choices below.

**Without an application package** (the user brought a posting and a CV but no apply
run): create a run folder `~/workspace/job-hunt-runs/<company>-<role>-<YYYY-MM-DD>/`,
extract the posting into `posting.yaml` per `modes/assess.md` section 3, and save the
CV the user gave you as `cv.md`.

Then read `references/interview-shapes.md` in full. It holds the market-by-family loop
shapes, the four band descriptors, and both closed tag sets. You cannot write
`mock/assessment-<n>.md` without them, and you cannot pick a realistic round order
without the shapes.

Then confirm three things with the user, in one message:

1. **Market** — from the saved profile when it applies; confirm only when missing or ambiguous, never from a place name alone. `cn | nl | de | uk | us | other`.
2. **Role family** — from `references/role-families.md`. If it is not one of the nine,
   ask the one question that resolves the shape: *"In your field, what does the
   employer make you do live — talk, demonstrate, be scored against written criteria,
   or be role-played at?"*
3. **Round type for this session** — `behavioural | technical | design | hr | knowledge |
   coding`. One per session. `technical` defends the candidate's own technical work.
   `knowledge` drills checkable knowledge for this posting's field, and `coding` runs a
   coding problem against hidden test cases.

**For `knowledge` or `coding`, or when writing a posting plan, read
`references/preparation.md` before the first question.** It defines the plan, the
per-question records, the hint log, and the study notes.

**Preparation without a posting is prepare mode** (`modes/prepare.md`), and its general
plan is the latest one under `~/workspace/job-hunt-runs/prep/`. Here, read that plan if
it exists and write only what this posting adds to it, as `mock/prep-plan.md`. With no
general plan, the posting plan is the whole plan. Offer it when the posting or the loop
shape implies a stage the candidate has not prepared for. Do not offer a knowledge or
coding round for a loop that has none, unless the user asks.

## 1. Fix the shape

From `references/interview-shapes.md`, state the loop the candidate is walking into:
the rounds, in the local vocabulary, with who is in the room. Say plainly which rounds
this mode **cannot** simulate (being watched while typing under time pressure, an
in-person MMI circuit, a whiteboard chalk talk) rather than running a thin imitation of
them. The code itself can be run: a `coding` round executes the candidate's solution
against hidden cases in a sandbox.

Give the interviewer a **named persona** drawn from that shape — a cross-department
interviewer who has not read the CV closely; a Bar Raiser from outside the team; a panel
member scoring one named behaviour at the grade in the advert; a Dutch hiring manager
who will ask about anything questionable on the CV without preamble. The persona costs
nothing and is most of what makes a text interview feel like anything.

## 2. Seed `mock/question-log.yaml`

Each question records its source: `generated`, `scraped`, `judge-supplementary`
(carried over from the CV judges' supplementary questions for the candidate), or
`user-provided` (questions or an existing transcript supplied by the user).

For `user-provided` questions, preserve the original input in the workspace and keep
the questions and answers verbatim. They are user-supplied material, not independently
verified evidence of the employer's process. When asked to debrief an existing round,
analyse those answers; do not invent a new conversation or relabel them as generated
questions. All assessment and provenance checks still apply.

**Generated questions are the high-value ones.** *"You wrote that you cut deploy time
40% — how did you measure that?"* exists in no archive, and it is the question that
catches an over-tailoring the three CV judges passed. Build the generated set to cover
every must-have in `posting.yaml`.

**Scraped material sets SHAPE; generated material sets CONTENT.** They are not competing
sources of the same thing. Reach for a scraped item when you need a fact about the
employer's process you cannot derive from the posting: a named ritual, the round count
and order, who is in the room, the pacing.

### Scraped material — the rules

- Every scraped item is (a) opened in full for untruncated text — a search row is
  elided and must never be quoted, (b) stamped with its date in `question-log.yaml`,
  and (c) shown to the candidate with that date.
- Anything older than about 12 months may be used for SHAPE (round count, order, ritual
  names) but is never quoted as a specific technical question.
- **Country rule, first:** never use a scraped item whose company entity sits in a
  different country from the posting, unless the post itself names that country. Log it
  under `rejected:` with `reason: wrong_country` so the filter is visible.
- Never paste a scraped post's ANSWER to the candidate — questions only. A forum post
  that includes the poster's own answer is a script, and handing over a script is the
  exact thing the anti-coaching rules forbid.
- Filter advertising. Posts that open with a course pitch, a tutoring offer, or a
  contact email are commercial material wearing an interview-experience costume. Log them
  with `reason: advertising`.
- If a source returns 403 or "need login", report the source as unavailable and generate
  instead. Do not log in to work around it.

## 3. Run the round

Ask one question at a time and wait for the answer. Flush the transcript to
`mock/transcript-<n>.md` after every answer, with a header (`Round type:`, `Market:`,
`Family:`) and one `## Q<n> — <question>` heading per question. Log every hint as
`**Hint (<level>):**`.

For a `coding` round, run the candidate's solution against hidden test cases in a
sandbox and record the executed case counts. For a `knowledge` round, keep a
per-question `RECALL` record as `references/preparation.md` describes.

## 4. Assess with two assessors

Dispatch `agents/mock-assessor-transcript.md` and
`agents/mock-assessor-provenance.md` as fresh subagents, each with only the transcript,
`direction.yaml` or `posting.yaml`, and `cv.md`. Copy each `MOCK-ASSESSMENT-V1` block
verbatim into `mock/assessment-<n>.md`. An invalid block gets at most one corrective
re-dispatch, the failed output kept under `mock/raw/`.

The provenance assessor checks every factual claim in the candidate's answers against
the CV and the claims ledger. A claim with no source goes on the walk-back list, and a
`source_kind: session-answer` row is added to `claims.yaml` only for claims the
candidate confirms as true in the session.

Write `mock/study-notes-<n>.md` per question, then write the client `report.md` from
`references/report-writing.md`: the loop shape, per-question results, what went well,
what to fix, and what to practise next. Check the final client text for any prediction,
percentage, or score, then deliver it through the run folder.

## Self-check before delivery

- [ ] `references/interview-shapes.md` was read this session and the loop shape was
      stated, including rounds this mode cannot simulate.
- [ ] Market, role family, and round type were confirmed with the user in one message.
- [ ] The question log records a source for every question, and scraped items follow
      the country rule, the 12-month rule, and the no-answers rule.
- [ ] The transcript was flushed after every answer and hints were logged.
- [ ] Both assessor blocks were copied verbatim; no assessor output was written by hand.
- [ ] Claims with no source are on the walk-back list, and no walk-back claim entered
      the CV.
- [ ] `report.md` carries the results and next practice steps, with no prediction,
      percentage, or score.
