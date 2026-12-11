# Workflow checklist — the manual gates

> Muse adaptation note: this file replaces the upstream `workflow-checklist.md`. Upstream
> gates were Python scripts writing receipts to `journal.jsonl`. This version has no
> scripts, so every gate is a manual check done by the agent and confirmed against the
> mode's own self-check list. Never claim a gate ran when it did not.

## Every mode

- [ ] Saved state was read first with `getstate` (or its absence was stated), and only
      missing, changed, or ambiguous fields were asked about.
- [ ] Work authorization was asked for this role, never inferred.
- [ ] Results were written back to the Job Hunt space in the same turn, or the failure
      to save was stated plainly. Run folders hold evidence only.

- [ ] The mode file was read in full before the work started.
- [ ] The scope stayed within what the user asked for.
- [ ] Every new claim traces to the CV, a recorded user answer, or a fetched artifact.
- [ ] No invented fit score, percentage, or interview or offer probability appears
      anywhere, including in chat.
- [ ] The master profile was never mutated.
- [ ] The client report is written separately from the internal assessment.

## Discover

- [ ] The trigger reason is in `brief.yaml` and in `shortlist.md §0.1`.
- [ ] Queries ran in both languages and are recorded in the brief.
- [ ] Every row has all seventeen fields, a non-empty title, and a direct URL.
- [ ] Every `why_matched` is supported by the saved raw capture.
- [ ] No card-only row is a default recommendation; every verdict is provisional.

## Assess

- [ ] `posting-source.txt` is verbatim and unedited.
- [ ] `posting.yaml` carries all twelve fields.
- [ ] Disqualifiers were asked about and a hard-blockers section names each blocking
      row by id, before the verdict.
- [ ] Every requirement row prints its evidence reference.
- [ ] The coverage block was counted from the rows, and the disclaimer sits directly
      under it.
- [ ] Convention cards are verbatim, `applies_when` was honoured, and stale entries
      carry the "past its review date" banner.
- [ ] A `likely_screen_out` or `blocked` verdict has exactly one strategy token, a
      30/60/90 table with an acceptance-criterion column, and a roadmap with a
      deliverable column, all mirrored into `actions:`.

## Apply

- [ ] The market and CV language were confirmed with the user this run.
- [ ] The parsed profile was shown back and confirmed before tailoring.
- [ ] Every reframed or keyword-inserted claim has a `claims.yaml` row with a resolving
      source ref.
- [ ] All three judges ran as parallel independent subagents, each given only the
      draft and its own prompt, verdicts recorded with `setdraftreview`, and all
      three passed, or the rejected
      verdicts and real gaps are stated in the handover.
- [ ] Every page of the final CV and letter was inspected.

## Prepare and interview

- [ ] `references/interview-shapes.md` and `references/preparation.md` were read this
      session.
- [ ] Transcripts were flushed after every answer and hints were logged.
- [ ] Assessor blocks were copied verbatim; none was written by hand.
- [ ] No drill material became a CV line, a claim, or a story.

## Proactive and learning loop (v0.2)

- [ ] Weekly discovery is dormant until the stated search start, with the first run
      date stated to the user.
- [ ] Employer replies, deadlines, and interviews were surfaced once, with a next
      choice, and nothing was sent or submitted without explicit approval.
- [ ] Outcomes (interview, rejection, offer, withdrawal, no reply) were recorded with
      `updaterole`, with dates and any employer-given reason.
- [ ] Any verdict-versus-outcome review states its sample size and invents no score,
      percentage, or probability.
