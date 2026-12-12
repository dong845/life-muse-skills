# job-hunt-muse — the job-hunt skill, adapted for Muse

Version 0.4, Muse-native. A Markdown-only adaptation of [addsumtech/job-hunt](https://github.com/addsumtech/job-hunt)
(v1.6.3, commit `a76e65b`, MIT) for Muse. It helps a user find, judge, apply for, and
prepare for jobs: five modes — discover roles worth a look, assess whether one posting
is worth applying to, apply with a tailored CV and letter, prepare for interviews in
a field and market, and rehearse the interview.

## Changelog

### v0.4 — bounded views, archive, detail checklist

- **Bounded/archive design** (`references/space-ux.md` §10): dashboard current
  first with "showing X of Y", each pipeline stage bounded with show-more and
  search, stated sorting, final outcomes (rejection/offer/withdrawal/no-reply)
  offered archive in the same step while an interview stays progress, archive
  grouped by outcome/month, collapsed, counted, searchable and deep-linkable,
  and assessments/draft rounds/prep notes/deadlines/verdict-review role lists
  all bounded so the file cannot become one endless list as the pipeline grows.
- **Detail acceptance checklist** (§11): primary action and dormant-search
  guard, honest readiness sub-states, every field editable or explained,
  deletes naming their target, errors never swallowed, no stale on-screen
  state or stolen focus, one verdict vocabulary including no-verdict, distinct
  calm empty states, reconciling counts in nav, phone-width/accessibility
  checks, and no stale copy or facts. Verified with sandbox data that is
  deleted afterwards; counts before/after must match.
- Discovery bounds stated: a capped number of new roles per run, deduplication
  by normalised URL and title+company (manual adds too), and a discovered
  role's company/location only as the source stated them.


### v0.3 — space UX, readiness, one verdict vocabulary

- **Space UX reference** (`references/space-ux.md`), applying the travel-buddy-muse
  v0.3.0 lessons to job hunting: the journey in the candidate's words with all
  pipeline stages visible even when empty, inline editing at the item (never a
  form detached at the top of the page), one obvious next action per screen and
  role, plain-language explainers for every section, stage, verdict and field,
  cross-links and dashboard next-actions deep-linking to exact items,
  mobile-first, chat-vs-space explainer, and acceptance checks.
- **Readiness and dormant start.** A user-stated future start date is a hard
  boundary: readiness checklist with honest saved/not-saved state (pre-filled
  defaults are not saved), CV upload as the first step, manual search demoted
  and confirmed before the start date, scheduled discovery hard no-op before
  the start and without a profile, activation explained in advance, no
  pressure copy and no re-offering a declined dry run.
- **CV privacy stated where the CV is handled:** file and extracted text stay
  in the user's space as the evidence bank, never sent to employers or boards
  by Muse; drafts are handed back for the user to submit.
- **One verdict vocabulary, mapped:** skill verdicts
  (`strong_apply`/`worth_applying`/`stretch`/`likely_screen_out`/`blocked`/
  `insufficient_evidence`) map explicitly to the space's plain verdicts
  (apply now / apply after addressing the gaps / probably skip / no verdict),
  with hard barriers still named and discover verdicts labelled provisional.
- **Deadline urgency** in plain words beside the as-posted date, unparseable
  deadlines flagged, reminders deep-linking to the exact role; judge passes
  are a record of independent reviews, not self-certification, and reset each
  round.


### v0.2 — Muse-native optimization

- **Profile-first intake.** Every mode reads the saved profile, CV evidence bank, and
  pipeline from the Job Hunt space (`getstate`), plus the linked goal and memory, before
  asking anything. Region, market, and CV language are confirmed only when missing,
  changed, or ambiguous. Work authorization is still never inferred.
- **Space-as-state.** The Job Hunt space is the canonical pipeline. Modes write results
  back through its actions (`addrole`, `discoverroles`, `assessrole`, `savecvdraft`,
  `setdraftreview`, `addprepnote`, `updaterole`, `saveprofile`) in the same turn.
  Run folders are scratch and verbatim evidence only.
- **Truly independent judges.** The ATS, recruiter, and hiring-manager reviews run as
  three parallel subagents, each given only the draft and its own prompt, never the
  conversation that wrote it. Verdicts are recorded per round; all three must pass.
  The two mock assessors follow the same pattern where practical.
- **Proactive pipeline.** Weekly discovery dormant until the stated search start,
  Gmail employer-reply watching, deadline reminders, calendar interviews with a prep
  brief the day before, and one substantive proactive message per finding. Drafts only;
  nothing is submitted or sent without explicit approval.
- **Richer research and presentation.** Parallel searches across boards and employer
  career pages, company research before interviews, shortlists as tappable cards or
  options in chat, and a voice mock-interview option.
- **Learning loop.** Outcomes are recorded per role and reviewed against verdicts in
  plain counts with sample sizes, sharpening discover ranking from the user's own
  evidence. Still no match score or interview probability.

See `references/muse-native.md` for the full procedure and `references/space-ux.md` for presentation.

### v0.1 — initial Muse adaptation

The faithful Markdown-only port described below.

## What changed for Muse

- **No executable code.** This repo contains Markdown and YAML only. Upstream's Python
  and JavaScript scripts, the Makefile, the OpenCLI adapters, and the CDP browser
  automation are deliberately left out. Every script gate upstream ran (`check_*.py`,
  `enter_mode.py`, `deliver.py`, `journal.jsonl` receipts) is replaced here by a manual
  check in `references/workflow-checklist.md` and by each mode's own self-check list.
- **Muse's browser, not a daily-Chrome CDP session.** Job sites are read with Muse's
  browser and web search (`references/daily-browser.md`). Muse never logs in to a job
  site; the user logs in in their own browser when a site needs it.
- **Muse's connectors, not provider CLIs.** Employer replies come through Gmail,
  interviews go on Google Calendar, and public work is checked through GitHub.
- **Muse's scheduler for the weekly digest.** The digest is a `cron.add` job running
  `discover` from a standing brief, delivered in chat (`references/weekly-digest.md`).
- **Muse's workspace for runs.** Per-round and per-application files live under
  `~/workspace/job-hunt-runs/`, and the application pipeline lives in a Job Hunt space
  linked to the user's job goal, instead of `~/.claude/job-profiles/` and
  `~/Downloads/`.
- **Muse skill format.** `SKILL.md` carries instructions only (no frontmatter) with
  `skill.yaml` beside it, following the Muse skill template.

## What did not change

- The five modes and their hand-off rules: offering the next mode is not chaining it.
- The load-bearing rule: **honest reframing only.** Never fabricate experience, skills,
  titles, dates, or credentials. Every new claim traces to the CV, a recorded user
  answer, or a fetched artifact.
- No invented fit score and no interview or offer probability. Counts are counts of
  evidence, printed with their evidence references and the required disclaimer.
- The three independent reviewers (ATS screener, recruiter, hiring manager) for a full
  CV package, all three of whom must pass, within three rounds.
- Full-posting verification: a posting you could not read is marked unverified and
  never recommended, and a login wall is never assessed as if it were the posting.
- The market-convention tables, including `nl.yaml` for the Netherlands, rendered
  verbatim with a "past its review date" banner when an entry's `review_by` has passed.
- The `claims.yaml` provenance ledger for tailored CVs, the twelve-field posting
  extraction, and the five-level verdict vocabulary.

## Install in Muse

Copy this folder to `~/workspace/custom-skills/job-hunt-muse/` (with `SKILL.md` and
`skill.yaml` at its root). No build step, no dependencies, no keys to paste: Muse
itself is the model, and Gmail, Calendar, and GitHub are connected through Muse's own
connector flow.

## What is still untested

- No version through v0.4 has yet been run end to end on a live job search in Muse. The
  method is upstream's, but the Muse replacements (browser reading instead of OpenCLI
  adapters, manual checks instead of script gates, document tools instead of
  `render_cv.py`, space-as-state writes, and parallel subagent judges) have not been
  exercised against a real posting, CV, and three-judge review.
- The proactive pieces (Gmail reply watching, deadline reminders, day-before prep
  briefs) and the learning loop need a live search with real outcomes before their
  value, or their noise level, can be judged.
- The Netherlands convention entries are carried over verbatim from upstream; their
  `review_by` dates should be checked before relying on them for a real application.
- Job boards change their pages and bot checks often. A source that reads today may
  refuse tomorrow; the skill records that as a site refusal and says so, rather than
  inventing postings.

## Layout

```text
SKILL.md                  Muse-format skill instructions
skill.yaml                skill metadata
modes/                    discover, assess, apply, prepare, interview
references/               method detail, market conventions, checklists, muse-native.md
agents/                   ATS, recruiter, hiring-manager, and mock assessors
assets/                   example profile and claims ledger schemas
```

## Licence

MIT — see [LICENSE](LICENSE). Upstream copyright 2026 Leo-Lyu (Addsum).
