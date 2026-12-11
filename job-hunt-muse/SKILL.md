# Job Hunt — Discover, Assess, Apply, Prepare, Interview

## Choose the mode first

- Decide which mode the user asked for and say which one you picked before doing anything else.

- Read the matching mode file in full before doing its work.

- Use `discover` when the user wants to find or compare roles.

- Use `assess` when the user wants to know whether one posting is worth applying to.

- Use `apply` when the user wants a tailored CV and application package for a role.

- Use `prepare` when the user wants to prepare for interviews in a field and market with no specific posting.

- Use `interview` when the user wants to rehearse answers for a specific posting and review what went wrong.

- Treat a request to polish one supplied bullet, sentence, or short passage as a narrow text edit and nothing more.

- Rewrite only that text using the stated facts and ownership and stop after the edit.

- Offer the next mode at the end of a finished mode and never run it unasked.

- Offer `assess` after `discover`, `apply` after a worthwhile `assess` verdict, `interview` after `apply`, `apply` again after an `interview` exposed an undefendable claim, and `discover` or `interview` after `prepare`.

## Honest reframing only

- Never fabricate experience, skills, titles, dates, or credentials.

- Reorder, re-emphasize, re-word, and surface real transferable skills the user already has.

- Trace every new claim to the source CV or profile, a recorded answer from the user, or a candidate-authored artifact you actually read.

- Treat a JD keyword as a requirement, never as candidate evidence.

- Keep real gaps visible and state hard eligibility barriers before investing in an application.

- Ask the user a question when in doubt rather than guessing or embellishing.

- Give no invented fit score and no interview or offer probability.

- Count evidence only as counts of evidence and say so in plain language.

- Never submit an application or message anyone for the user.

## Discover roles

- Ask the region first, as options, and never infer it from the language the user types in or from a stored preference.

- Ask the target titles, locations, seniority, work models, languages, salary floor, and what to avoid, and record them in the round brief.

- Search in English and in the market local language, since English-only keywords miss local-language postings.

- Prefer sources that need no login and name any login-walled source you skipped in the report.

- Read the full description of every retained posting before recommending it.

- Mark a posting you could not read as unverified and never recommend it.

- Rank the shortlist by evidence-backed recommendation first, then verdict, then effort.

- Use the verdicts `strong_apply`, `worth_applying`, `stretch`, `likely_screen_out`, and `blocked`.

- Promote a row to `worth_applying` or `strong_apply` only after its complete detail was fetched and its requirements were mapped to the frozen CV.

- Mark every discover verdict provisional and say so beside the row.

- Save the shortlist, the CV mapping, and the source captures in the run workspace under `~/workspace/job-hunt-runs/`.

## Assess a posting

- Fetch the posting text first and check it is the real description, not a login wall, cookie banner, bot check, or search page.

- Save whatever you got verbatim and unedited as the source of every downstream claim.

- Ask the user which market the role is in and never infer it from a place name.

- Use the convention tables in `references/market-conventions/` for `cn`, `nl`, `de`, `uk`, and `us`.

- Set the market to `other` when no table applies and render no convention card at all.

- Extract the twelve posting fields in order: role title, company, seniority, location, must-haves, nice-to-haves, responsibilities, keywords, company values and tone, red flags, salary range, and application type.

- Surface disqualifiers first, before anything else, and ask the user directly whether they meet them.

- Record the user's own work-authorization answer in their own words and never infer it.

- Cut the CV and the posting into addressable blocks and cite only blocks that exist.

- Map each must-have and each named responsibility to strong, partial, gap, or no evidence, with an exact quote for every row except no-evidence rows.

- Count the evidence by hand from those rows and paste the count block unchanged into the assessment.

- Print the required disclaimer directly under the count block, in the reader's language.

- Set the verdict to `insufficient_evidence` and print no coverage block when the posting or the CV could not be read.

- Give exactly one strategy from the closed set when the verdict is `likely_screen_out` or `blocked`, with a 30/60/90 table and a roadmap that both carry acceptance criteria.

## Apply and the three-judge review

- Confirm the target market and CV language with the user at the start of every run, since a wrong market can put a photo or date of birth on a CV that must not have one.

- Parse a supplied CV into the canonical profile schema in `assets/profile.example.yaml` and show the parsed profile back for confirmation before proceeding.

- Never mutate the master profile and tailor only a copy of it.

- Build the strong, partial, and missing table first, then the tailoring plan as four lists: amplify, reframe, keyword-insert, and honest gaps.

- Append a row to `claims.yaml` at the moment you write each reframed or keyword-inserted claim, naming its source as a profile line, a session answer, or a fetched artifact.

- Leave any claim with no source in the honest-gaps list instead of putting it in the CV.

- Run the three independent reviews before calling a package passed: an ATS screener, a recruiter, and a hiring manager, each reading only the document and its own instructions in `agents/`.

- Pass the package only when all three judges pass, within three rounds at most.

- Hand over an honest stretch with its rejected verdicts and real gaps stated rather than hiding them.

- Render the CV and letter with the document tools and inspect every page before delivery.

- Deliver the report and the application files through the workspace and link only the delivered files.

## Prepare and interview

- Read `references/interview-shapes.md` and `references/preparation.md` in full before writing a preparation plan.

- Open the plan with the loop for the market, family, and level, in order, then list the topics most important first.

- Run drills inline as the interviewer and flush the transcript after every answer, logging every hint.

- Assess a drill with the mock assessor prompts in `agents/` and copy the assessment block verbatim into the round record.

- Never turn drill material into a CV line, a claim, or a story.

- Fix the interview loop shape from `references/interview-shapes.md` before the first mock question and name the interviewer persona.

- Build generated questions to cover every must-have in the posting, since a generated question is what catches an over-tailoring the three CV judges passed.

- Keep scraped interview material for shape only and never paste a scraped answer to the candidate.

- Record any experience the candidate states in passing that is not in the CV as something to add through `apply` if it is true.

## Client deliverables

- Write the client report separately from the internal assessment, leading with the decision, the useful evidence, the real gaps, and the practical next steps.

- Keep internal evidence rows, block ids, coverage blocks, and gate narration out of the client report.

- Check the final client text for any prediction, percentage, or score before delivery.

- Deliver into one run folder under `~/workspace/job-hunt-runs/` and quote the folder path from the delivery step.

- Track each role in the Job Hunt space and in the user's job goal, from found to applied to interview, and update the status when it changes.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading replies from employers and for the weekly digest email.

- [Google Calendar](/opt/hatch/connectors/google_calendar/CONNECTOR.md) for putting interviews on the calendar.

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for checking the candidate's public repositories and papers when enriching a profile.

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

- Run a weekly digest with `cron.add` so new roles surface without a fresh search each time.

- Confirm the salary band fits before building a full application, since a band mismatch is a common silent screen-out.
