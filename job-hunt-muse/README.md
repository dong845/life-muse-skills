# job-hunt-muse — the job-hunt skill, adapted for Muse

A Markdown-only adaptation of [addsumtech/job-hunt](https://github.com/addsumtech/job-hunt)
(v1.6.3, commit `a76e65b`, MIT) for Muse. It helps a user find, judge, apply for, and
prepare for jobs: five modes — discover roles worth a look, assess whether one posting
is worth applying to, apply with a tailored CV and letter, prepare for interviews in
a field and market, and rehearse the interview.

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

- This adaptation has not yet been run end to end on a live job search in Muse. The
  method is upstream's, but the Muse replacements (browser reading instead of OpenCLI
  adapters, manual checks instead of script gates, document tools instead of
  `render_cv.py`) have not been exercised against a real posting, CV, and three-judge
  review.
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
references/               method detail, market conventions, checklists
agents/                   ATS, recruiter, hiring-manager, and mock assessors
assets/                   example profile and claims ledger schemas
```

## Licence

MIT — see [LICENSE](LICENSE). Upstream copyright 2026 Leo-Lyu (Addsum).
