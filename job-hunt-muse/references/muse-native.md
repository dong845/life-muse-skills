# Muse-native operation — space, judges, proactive pipeline, learning loop

> Added in v0.2. This reference is the Muse-specific layer over the upstream method.
> The mode files keep the method detail. This file says where state lives in Muse, how
> independent review is actually run, what happens between conversations, and how the
> skill learns from outcomes. No executable code is involved.

## 1. Profile-first intake

Muse is not stateless. Before asking the user anything on a full task:

1. Read the Job Hunt space with `artifact.invoke_action`, slug `job-hunt`, action
   `getstate`. It returns the saved profile (target roles, locations, sectors, CV text
   as the evidence bank, links, notes) and every tracked role.
2. Read the linked job goal and search memory for stated targets and timing. When the
   space profile and memory differ, the space profile wins and the difference is worth
   one correcting question.
3. Ask only for what is missing, changed, stale, or ambiguous. State what you already
   have in one short line so the user can correct it, instead of re-running a full intake.
4. Region, market, and CV language are confirmed only when missing, changed, or
   ambiguous for this role. A saved Netherlands profile does not need re-confirming for
   another Netherlands role. A role in a different market does.
5. Work authorization and hard eligibility are never inferred, from memory or anywhere
   else. Ask for the role in front of you and record the answer in the user's words.
6. Save confirmed changes with `saveprofile`. Never send an empty or truncated CV text
   in a profile save. When only fields change, preserve the saved CV exactly.

If no Job Hunt space exists for this user, say so, work from memory and the goal, and
offer to create the space. Do not invent space state.

## 2. Space-as-state

The space is the canonical pipeline. Chat is where work happens, run folders are scratch
and verbatim evidence, and the space is where the record lives.

| Work | Space action | When |
|---|---|---|
| Read profile and pipeline | `getstate` | Start of every full task |
| Save or update profile | `saveprofile` | After user confirms a change |
| Add a role the user found | `addrole` | When a role enters the pipeline |
| Add discovered roles | `discoverroles` | End of a discover round, as unverified |
| Assess a role | `assessrole` | When the full posting has been assessed |
| Correct an assessment | `updateassessment` | When the user corrects a field |
| Store a tailored CV draft | `savecvdraft` | Before judging, and after each revision |
| Record a judge verdict | `setdraftreview` | As each judge returns, with round |
| Add prep or mock notes | `addprepnote` | After prepare or interview work |
| Move stage, deadline, outcome | `updaterole` | Whenever status changes |
| Weekly scheduled discovery | `refreshdiscovery` | Cron only, dormant until search start |

Rules:

- Write back in the same turn the work finishes. A result that lives only in chat or a
  run folder will drift from the space and mislead the next session.
- Never claim something is saved until the action returned success. On failure, say what
  failed and keep the work in the run folder until it can be saved.
- Run folders under `~/workspace/job-hunt-runs/` hold raw captures, evidence blocks,
  claims ledgers, and drafts in progress. They are evidence, never the source of truth
  for stage, verdict, or outcome.
- Keep the linked goal and tracked items in sync on stage, deadline, and outcome changes.
- Unverified postings are saved as unverified and are never recommended. Verification
  happens only through a full-posting assessment.

## 3. Truly independent judges

Upstream, the three reviewers were fresh-context agents. In Muse, make that literal:

1. Save the exact draft with `savecvdraft` first.
2. Spawn three subagents in parallel with `subagent.spawn`, in one turn: ATS screener
   (`agents/ats-screener.md`), recruiter (`agents/recruiter-screener.md`), and hiring
   manager (`agents/hiring-manager.md`).
3. Each spawn brief contains only: the judge prompt file content, the CV draft text, and
   the posting requirements that judge needs. It must not contain the conversation that
   wrote the draft, the tailoring plan rationale, the claims ledger reasoning, or any
   other judge's verdict. Subagents do not inherit the parent transcript, which is what
   makes the review independent. Keep it that way.
4. Each judge returns a verdict and its reasons. Record each with `setdraftreview`,
   including the round number, as it returns.
5. The package passes only when all three pass in the same round, within three rounds.
   Between rounds, revise only from traced evidence and re-save the draft before
   re-judging. A claim with no source is removed or moved to honest gaps, never argued
   into passing.
6. If a judge cannot be spawned, say so plainly and label any same-context review as
   exactly that. Never present a same-context read as an independent review.

The two mock assessors (`agents/mock-assessor-transcript.md` and
`agents/mock-assessor-provenance.md`) follow the same pattern after interview mode where
practical: independent subagents, transcript and CV only, assessment copied verbatim into
the role's prep notes with `addprepnote`.

## 4. Proactive pipeline

Between conversations, with the user's agreement on each piece:

- **Weekly discovery.** A `cron.add` job runs discover from the saved brief once a week,
  dormant until the user's stated search start. New roles land in the space as unverified
  through `discoverroles` or `refreshdiscovery`, deduplicated by posting URL, and are
  surfaced in chat as one shortlist with a clear next choice. Never chain into assess or
  apply unasked.
- **Gmail reply watching.** Search Gmail for replies from employers attached to tracked
  roles. Surface a reply with the role, the stage it implies, and a proposed next step.
  Update the stage with `updaterole` only on evidence in the message, and say what changed.
- **Deadline reminders.** Deadlines recorded in the space get a reminder early enough to
  act, with the role, the deadline, and what is still missing.
- **Calendar and prep brief.** Confirmed interviews go on Google Calendar. The day before,
  prepare a brief: company research from public sources, the loop shape, the claims the
  CV makes that must be defended, and the named gaps with honest answers.
- **Drafts only.** Follow-up and thank-you emails are drafted for approval with exact
  text shown. Nothing is sent, submitted, or messaged to an employer without the user's
  explicit go-ahead on that exact action.
- **No nagging.** One substantive proactive message per finding. An unanswered offer is
  left alone, not repeated on the next run.

## 5. Richer research and presentation

- Search job boards and employer career pages in parallel where the tools allow it,
  including subagents for independent source sweeps, then deduplicate and verify full
  postings before recommending any of them.
- Research the company before assess conclusions harden and before interviews: what it
  does, recent news, team and product context, from public sources with dates. Company
  research supplements the posting and never replaces it.
- Present shortlists and choices as tappable options or cards in chat, with the evidence
  and verdicts behind them in the space. A card is presentation, not evidence.
- Offer voice mock interviews through spoken audio alongside text mocks. The transcript
  and assessment rules are identical either way.

## 6. Learning loop

- Record every outcome with `updaterole`: interview reached, rejection, offer,
  withdrawal, or no reply after a wait the user agrees is meaningful. Record the date
  and any reason the employer actually gave, verbatim where possible.
- Periodically, or when the user asks, review verdict against outcome across recorded
  roles: plain counts, such as how many `worth_applying` roles reached interview, with
  the sample size stated. Say when the sample is too small to learn from.
- Sharpen discover from the user's own evidence: titles, sectors, sources, locations, or
  requirement patterns that produced interviews get searched more; patterns that produced
  only screen-outs get named in the brief as avoid or stretch, with the user's agreement.
- Feed repeated named gaps back into prepare mode as study topics, and repeated
  undefendable claims back into apply as CV fixes.
- Never convert outcomes into a match score, a percentage chance, or an interview
  probability. The loop sharpens judgement from evidence. It does not invent a number.
- Propose profile or brief changes from a review and save them only after the user agrees.

## 7. Readiness, dormant start, and presentation (v0.3)

`references/space-ux.md` is normative for any Job Hunt space and for how Muse
presents this skill in chat. The operational points:

- **Dormant means dormant.** Before the user's stated start date, scheduled
  discovery hard no-ops (also without a saved profile), manual search in the
  space is demoted and confirmed ("earlier than planned — continue?"), and in
  chat Muse offers readiness help only. Starting earlier requires the user to
  say so explicitly in that conversation. A declined dry run is not re-offered.
- **Readiness checklist** in the space, honest state in words: profile saved
  (pre-filled defaults labelled not saved yet), CV uploaded and extracted text
  checked, targets/locations/sectors confirmed, links added. CV upload is the
  first step; each item deep-links to its field. No pressure copy.
- **Activation explained before it happens:** weekly discovery day, unverified
  deduplicated finds, agreed reply watching / deadline reminders / day-before
  briefs, and what never happens automatically (applying, messaging, sending).
- **CV privacy** stated at upload: file and extracted text stay in the user's
  space, never sent to employers or boards by Muse; saving profile fields
  never overwrites the CV; removal is one confirmed in-place action.
- **Verdict mapping** (space-ux §5) is applied on every write-back, so chat,
  assessment and space never show two vocabularies disagreeing. Discover
  verdicts stay labelled provisional until full-posting assessment.
- **Deadline urgency** beside the as-posted date when it parses; unparseable
  deadlines flagged, not silently sorted last; reminders link to the role.
- **Judge record integrity:** passes shown in the space record the independent
  subagent verdicts; they are not candidate self-certification toggles, and a
  new round resets them. If the surface allows manual correction, it is
  labelled as a correction with the original verdict still visible.
- **Outcome learning stays plain counts** with sample sizes, each count
  openable to the roles behind it; small samples are labelled a record, not a
  pattern.
