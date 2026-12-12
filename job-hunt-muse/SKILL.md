# Job Hunt — Discover, Assess, Apply, Prepare, Interview

Version 0.4, Muse-native. Read `references/muse-native.md` and
`references/space-ux.md` with this file. They hold the space actions, the
parallel-judge procedure, the proactive pipeline, the learning loop, and how
all of it must be presented to the candidate that this file summarizes.

## Start from the saved profile, not from zero

- Read the saved state first on every full task, before asking the user anything.

- Call `artifact.invoke_action` with slug `job-hunt` and action `getstate` to read the
  saved profile, CV evidence bank, and pipeline when that space exists.

- Read the linked job goal and search memory for stated targets, locations, sectors,
  timing, and constraints, and treat the space profile as canonical when they differ.

- Ask only for fields that are missing, changed, stale, or ambiguous, and say what you
  already have so the user can correct it in one line.

- Confirm the region, market, and CV language only when they are missing, changed, or
  ambiguous for this role, since a wrong market can put a photo or date of birth on a
  CV that must not have one.

- Never infer work authorization, eligibility, or a hard requirement from memory, a
  place name, or a past answer to a different role.

- Record the user's own work-authorization answer in their own words for each role
  where it matters.

- Save confirmed profile changes back with the `saveprofile` space action, and never
  overwrite a saved CV with an empty or shorter text by accident.

- Treat a request to polish one supplied bullet, sentence, or short passage as a narrow
  text edit, rewrite only that text from the stated facts, and stop after the edit.

## The space is the state

- Treat the Job Hunt space as the canonical pipeline state, not the run folders.

- Read state first and write every result back through the space actions in the same
  turn the work finishes, so chat, space, and goal never drift apart.

- Add found roles with `addrole` or `discoverroles`, assess with `assessrole`, store
  drafts with `savecvdraft`, record judge verdicts with `setdraftreview`, add prep and
  mock notes with `addprepnote`, and move stages with `updaterole`.

- Keep run folders under `~/workspace/job-hunt-runs/` as scratch and verbatim evidence
  only, such as raw posting captures, evidence blocks, and claims ledgers.

- Reconcile any conflict between a run folder and the space in favor of the space, and
  say what you reconciled.

- Keep the linked goal and any tracked items in sync when a stage, deadline, or outcome
  changes.

- Never claim a role, assessment, draft, or verdict is saved until the space action
  returned success.

## Readiness and a dormant start

- Treat a user-stated future start date as a hard boundary: before it, readiness
  help only — profile, CV upload, targets — and no searching, assessing real
  postings as a dry run, or employer contact, unless the user explicitly says
  in that conversation to start earlier. A declined dry run stays declined; do
  not re-offer it.
- Keep scheduled discovery hard no-op before the start date and without a saved
  profile, and say plainly when it will first run and what activation does and
  does not do (finds land unverified; nothing applies or messages anyone).
- Present readiness as an honest checklist — profile saved (pre-filled defaults
  are not saved until the user saves), CV uploaded with extracted text checked,
  targets and locations confirmed — with CV upload as the first step, since
  every assessment traces to it. An untouched checklist is a valid state, not
  a failure; never use pressure copy about starting early.
- State CV privacy where the CV is handled: the file and extracted text stay in
  the user's own space as the evidence bank, are never sent to employers or job
  boards by Muse, and tailored drafts are handed back for the user to submit.
- Follow `references/space-ux.md` for the space and for chat presentation:
  inline editing at the item, one obvious next action, plain-language
  explainers for every stage, verdict and field, deep links to exact items,
  mobile-first, and no dead ends.
- Keep every view bounded as the pipeline grows (space-ux §10): dashboard
  shows current work first with "showing X of Y" counts, each stage and the
  archive paginate or show-more, closed roles move to a grouped, searchable
  archive, and assessments, draft rounds, prep notes and deadlines never
  render as one endless list. An interview outcome is progress, not a final
  outcome; only rejection, offer, withdrawal or no-reply close a role.

## Choose the mode

- Decide which mode the user asked for and say which one you picked before doing the work.

- Read the matching mode file in full before doing its work.

- Use `discover` to find or compare roles, `assess` to judge one posting, `apply` to
  build a tailored package, `prepare` to plan and drill with no posting, and
  `interview` to rehearse for a specific posting.

- Offer the next mode at the end of a finished mode and never run it unasked.

- Offer `assess` after `discover`, `apply` after a worthwhile `assess` verdict,
  `interview` after `apply`, `apply` again after an `interview` exposed an undefendable
  claim, and `discover` or `interview` after `prepare`.

## Honest reframing only

- Never fabricate experience, skills, titles, dates, or credentials.

- Reorder, re-emphasize, re-word, and surface real transferable skills the user already has.

- Trace every new claim to the source CV or profile, a recorded answer from the user, or
  a candidate-authored artifact you actually read.

- Treat a JD keyword as a requirement, never as candidate evidence.

- Keep real gaps visible and state hard eligibility barriers before investing in an
  application.

- Ask the user a question when in doubt rather than guessing or embellishing.

- Give no invented fit score, match percentage, and no interview or offer probability.

- Count evidence only as counts of evidence and say so in plain language.

- Never submit an application or message an employer for the user, and draft follow-ups
  only for the user's approval.

## Discover roles

- Build the round brief from the saved profile first, including target titles, locations,
  seniority, work models, languages, salary floor, and what to avoid.

- Ask only about brief fields that are missing or that the user wants to change this round.

- Search sources in parallel where the tools allow it, across job boards and employer
  career pages, in English and in the market local language.

- Prefer sources that need no login and name any login-walled source you skipped.

- Read the full description of every retained posting before recommending it.

- Mark a posting you could not read as unverified, save it that way in the space, and
  never recommend it.

- Rank the shortlist by evidence-backed recommendation first, then verdict, then effort,
  sharpened by the learning loop in `references/muse-native.md`.

- Use the verdicts `strong_apply`, `worth_applying`, `stretch`, `likely_screen_out`,
  and `blocked`, and mark every discover verdict provisional beside the row.

- Promote a row to `worth_applying` or `strong_apply` only after its complete detail was
  fetched and its requirements were mapped to the saved CV.

- Present the shortlist as tappable options or cards in chat when a choice is needed, and
  keep the full evidence in the space.

## Assess a posting

- Fetch the posting text first and check it is the real description, not a login wall,
  cookie banner, bot check, or search page.

- Save whatever you got verbatim and unedited in the run folder as the source of every
  downstream claim.

- Use the saved market when it clearly applies to this role, and confirm it only when the
  role sits in a different or ambiguous market.

- Use the convention tables in `references/market-conventions/` for `cn`, `nl`, `de`,
  `uk`, and `us`, and set the market to `other` with no convention card when none applies.

- Extract the twelve posting fields in order: role title, company, seniority, location,
  must-haves, nice-to-haves, responsibilities, keywords, company values and tone, red
  flags, salary range, and application type.

- Surface disqualifiers first, before anything else, and ask the user directly whether
  they meet them.

- Cut the CV and the posting into addressable blocks and cite only blocks that exist.

- Map each must-have and each named responsibility to strong, partial, gap, or no
  evidence, with an exact quote for every row except no-evidence rows.

- Count the evidence by hand from those rows, paste the count block unchanged into the
  assessment, and print the required disclaimer directly under it in the reader's language.

- Set the verdict to `insufficient_evidence` and print no coverage block when the posting
  or the CV could not be read.

- Give exactly one strategy from the closed set when the verdict is `likely_screen_out`
  or `blocked`, with a 30/60/90 table and a roadmap that both carry acceptance criteria.

- Write the finished assessment back with `assessrole` or the matching space action, and
  move the role to the assessing stage.
- Map skill verdicts to the space's plain verdicts exactly as in
  `references/space-ux.md` §5 (`strong_apply`/`worth_applying` → apply now,
  `stretch` → apply after addressing the gaps, `likely_screen_out`/`blocked` →
  probably skip with any hard barrier still named, `insufficient_evidence` →
  no verdict). Never show both vocabularies unexplained or let them disagree.

## Apply and the three independent judges

- Start from the saved profile and CV evidence bank, and parse a newly supplied CV into
  the canonical schema in `assets/profile.example.yaml` only when it replaces the saved one.

- Show a newly parsed profile back for confirmation before tailoring from it, and never
  mutate the master profile.

- Build the strong, partial, and missing table first, then the tailoring plan as four
  lists: amplify, reframe, keyword-insert, and honest gaps.

- Append a row to `claims.yaml` at the moment you write each reframed or keyword-inserted
  claim, naming its source as a profile line, a session answer, or a fetched artifact.

- Leave any claim with no source in the honest-gaps list instead of putting it in the CV.

- Save the draft with `savecvdraft` before judging it, so the judges review the exact
  text the space holds.

- Spawn three parallel subagents with `subagent.spawn`, one each for the ATS screener,
  recruiter, and hiring manager in `agents/`, following `references/muse-native.md`.

- Give each judge only the CV draft, the posting requirements it needs, and its own agent
  prompt, and never the conversation that wrote the draft or the other judges' verdicts.

- Record each verdict with `setdraftreview` as it returns, with its round number.
  Judge passes in the space are a record of those independent reviews, never
  self-certification toggles; a new round starts with passes reset.

- Pass the package only when all three judges pass, within three rounds at most, and
  revise between rounds only from traced evidence.

- Hand over an honest stretch with its rejected verdicts and real gaps stated rather than
  hiding them.

- Render the CV and letter with the document tools and inspect every page before delivery.

- Move the role stage with `updaterole` only when the user confirms they applied.

## Prepare and interview

- Read `references/interview-shapes.md` and `references/preparation.md` in full before
  writing a preparation plan.

- Research the company before an interview from public sources, and keep that research
  separate from posting evidence.

- Open the plan with the loop for the market, family, and level, in order, then list the
  topics most important first.

- Offer a voice mock interview through spoken audio as well as a text one, and let the
  user choose.

- Run drills inline as the interviewer, flush the transcript after every answer, and log
  every hint.

- Assess drills and mocks with the two assessor prompts in `agents/`, spawned as
  independent subagents where practical, and copy each assessment block verbatim into
  the record.

- Save prep plans, mock transcripts, and debriefs with `addprepnote` on the role.

- Never turn drill material into a CV line, a claim, or a story.

- Fix the interview loop shape from `references/interview-shapes.md` before the first mock
  question and name the interviewer persona.

- Build generated questions to cover every must-have in the posting, since a generated
  question is what catches an over-tailoring the three CV judges passed.

- Keep scraped interview material for shape only and never paste a scraped answer to the
  candidate.

- Record any experience the candidate states in passing that is not in the CV as something
  to add through `apply` if it is true.

## Proactive pipeline

- Keep weekly discovery as a scheduled job with `cron.add`, dormant until the user's
  stated search start, and say plainly when it will first run.

- Watch Gmail for employer replies about tracked roles when the user has agreed to it,
  and surface a reply in chat with the role it belongs to.

- Remind the user before application deadlines recorded in the space, early enough to act.
  Show each deadline exactly as posted plus plain urgency when it parses (in N
  days, tomorrow, passed); flag an unparseable deadline instead of silently
  sorting it last, and link every reminder to the exact role.

- Put confirmed interviews on Google Calendar and prepare a brief the day before, covering
  the company, the loop, the claims to defend, and the named gaps.

- Surface proactive findings as one substantive message with a clear next choice, and never
  nag about an unanswered offer.

- Draft follow-up emails only, show the exact text, and send nothing without the user's
  explicit approval.

## Learning loop

- Record every outcome in the space with `updaterole`, including interview, rejection,
  offer, withdrawal, and no reply after a stated wait.

- Review verdict against outcome periodically from the recorded roles, in plain counts of
  evidence, and say when the sample is too small to learn from.

- Sharpen discover ranking, source choice, and brief fields from the user's own outcomes,
  such as which sectors, titles, or sources produced interviews.

- Never convert outcomes into a match score, a percentage, or an interview probability.

- Propose profile or brief changes from the review and save them only after the user agrees.

## Client deliverables

- Write the client report separately from the internal assessment, leading with the
  decision, the useful evidence, the real gaps, and the practical next steps.

- Keep internal evidence rows, block ids, coverage blocks, and gate narration out of the
  client report.

- Check the final client text for any prediction, percentage, or score before delivery.

- Deliver files through the workspace and link only the delivered files, with the space
  holding the canonical role record behind them.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for employer replies and follow-up drafts.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for interviews and deadlines.

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking public repositories and papers when enriching a profile, with the user's confirmation before anything is added.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LinkedIn Jobs](https://www.linkedin.com/jobs/) for postings that need a login, with the user logging in themselves in their own browser.

- [Indeed Netherlands](https://nl.indeed.com/) for Dutch postings without a login.

- [Academic Transfer](https://www.academictransfer.com/) for research and academic roles in the Netherlands.

- [Glassdoor](https://www.glassdoor.nl/) for employer context that supplements a posting and never replaces it.

## Alternatives for better results

- Ask the user to paste a posting when a job board blocks reading it, rather than assessing a login wall.

- Search employer career pages directly when a board lists a role with no readable detail.

- Confirm the salary band fits before building a full application, since a band mismatch is a common silent screen-out.

- Enrich the profile from GitHub, Google Scholar, or a personal site only with the user's confirmation, and trace every added claim to the artifact read.
