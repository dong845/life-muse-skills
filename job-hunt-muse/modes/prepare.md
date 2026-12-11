# Mode: prepare

> v0.2 Muse-native: Profile-first and space-as-state apply (v0.2, `references/muse-native.md`): read the saved profile, target roles, and any prior prep notes with `getstate` first, ask only what is missing, and save the plan and drill notes with `addprepnote` where a role exists.

> Muse adaptation note: this file replaces the upstream prepare mode. `scripts/enter_mode.py`,
> `check_prep_plan.py`, `check_drill.py`, `run_mock_tests.py`, and `journal.jsonl` do not
> exist in Muse. Checks are manual, against the self-check list at the end. The plan format,
> drill procedures, and assessor rules below are unchanged from upstream.

**Entry:** the user wants to prepare for interviews in their field and market, with no
specific posting needed: what to study and how, or to practise knowledge questions,
ability-test items, or coding. Examples: "help me prepare for nursing interviews in
the UK", "I have Assessment-Center interviews for trainee programmes coming up", "drill
me on accounting fundamentals". When they have a specific posting and an interview for
it, that is interview mode: offer it instead.

**Writes:** one workspace, `~/workspace/job-hunt-runs/prep/<YYYY-MM-DD>-<direction>/`,
holding `direction.yaml`, `cv.md`, `prep-plan.md`, drills under `mock/`, and
`report.md`. It never modifies the master profile, `answer-bank.md`, or any application
workspace. What a drill teaches is knowledge, not experience, so nothing from it becomes
a CV line, a claim, or a story.

This mode serves **every profession**. The software rows are one family among many. Read
`references/preparation.md` before assuming a loop has a coding round.

## 0. Enter

Read `references/interview-shapes.md` and `references/preparation.md` **in full**.
The first holds what each market's loop consists of, with provenance labels. The second
holds the plan format, both drill procedures, and the family catalogue. The plan cannot
be written without either.

If a previous prep plan exists under `~/workspace/job-hunt-runs/prep/`, read it. This
session revises that plan rather than starting over: copy it into the new workspace and
change what the new direction or the last drills call for.

## 1. Intake — one message, selectable options

Confirm, in one message:

1. **Target roles**: the titles, and the family from `references/preparation.md`. Ask.
   Never infer the target from the CV's latest job, which is the job they may be leaving.
2. **Market**: `cn | nl | de | uk | us | other`. Use the saved profile market when it applies; confirm only when missing or ambiguous, never from a place name alone.
   Note that `other` means the shapes file has no rows for that market, and the plan
   will say so.
3. **Level**: campus or new graduate, early career, experienced, senior or lead. For the
   public sector, which route (for example a Civil Service grade).
4. **This session**: a plan only, a plan and a first drill, or a drill on the existing plan.
5. **Known weak spots or worries**, optional.

The CV: the master profile if one exists, else the CV or background the user gives.
Save the text this session uses as `cv.md`. With neither, the plan uses `direction:`,
`shape:`, and `family:` reasons only.

Write `direction.yaml` in the user's own words:

```yaml
target_titles: ["Staff Nurse (Band 5)"]
family: clinical
market: uk
level: newly qualified
timeline: interviews expected within two months
weak_spots: ["clinical scenario questions"]
```

## 2. The plan — `prep-plan.md`

Follow `references/preparation.md`. Open with **the loop being prepared for**: the
stages for this market, family, and level in order, each from its shapes row (a row
marked as commonly seen is phrased as commonly seen, never quoted as fact). The order
matters. A civil-service candidate prepares the written exam first. A UK graduate
prepares ability tests and an assessment centre before the final interview. A German
trainee prepares the Assessment-Center exercises and a 2–3 minute self-presentation. A
Dutch candidate prepares STARR answers with reflection. Then list the topics, most
important first.

Check the plan by hand against the shapes file: every stage in the loop is covered,
every topic is tied to a stage or a stated weak spot, and nothing in the plan invents
a stage the shapes file does not list.

## 3. Drills — optional, `knowledge` or `coding` only

A drill is a knowledge round (facts, procedures, rules, calculations, ability-test
practice items, from any field) or a coding round, run exactly as
`references/preparation.md` describes. A story, values, case, or role-play round needs
the story rules and both assessors, so it belongs in interview mode with a posting. Say
so and offer it, rather than running a thin version here.

Run it **inline**, the interviewer being you. Flush `mock/transcript-<n>.md` after every
answer, with a header (`Round type:`, `Market:`, `Family:`) and one `## Q<n> — <question>`
heading per question. Log every hint as `**Hint (<level>):**`. Run candidate code only
in a sandboxed exec call and record the executed case counts; never run code taken from
an untrusted source without reading it first.

**Assess with one pass.** Dispatch `agents/mock-assessor-transcript.md` as a fresh
subagent with only the transcript, `direction.yaml`, `cv.md`, and, for coding, each
round's code results. Copy its `MOCK-ASSESSMENT-V1` block verbatim into
`mock/assessment-<n>.md`. There is no posting, so no `COVERAGE` rows, and no provenance
pass, because a drill writes nothing about the candidate's experience. An invalid block
gets at most one corrective re-dispatch, the failed output kept under `mock/raw/`.

Write `mock/study-notes-<n>.md` (`references/preparation.md`), then revise
`prep-plan.md` with what the drill exposed.

If the candidate states an experience in passing that is not in `cv.md`, it is not
evidence for the plan. Mention it in the report as something to add to the CV, through
apply mode, if it is true.

## 4. Report and delivery

Follow SKILL.md "Client deliverables". Read `references/report-writing.md` first.
`report.md` carries the plan in full, in reader form; each drill's results (per
question, what was right and what was missed, the hints used, and for code the executed
case counts); and what to practise next. Render and review it, check the final client
text for any prediction, percentage, or score, then deliver it through the run folder.
Do not start another mode automatically.

## Self-check before reporting the session complete

- [ ] `references/interview-shapes.md` and `references/preparation.md` were read this session.
- [ ] `direction.yaml` and `cv.md` hold what the user said and gave; nothing was written
      to the master profile or the answer bank.
- [ ] The plan opens with the loop for this market, family, and level, and every stage
      in the loop is covered.
- [ ] Every drill: transcript flushed after each answer, hints logged, code run only in
      a sandbox with case counts recorded, one assessor block copied verbatim, study
      notes per question.
- [ ] `report.md` carries the plan and the drill results.

**Hand-off:** offer `discover` (roles to apply to), or `interview` once a posting and
an interview exist.
