# Mode: apply

> v0.2 Muse-native: Profile-first, space-as-state, and parallel judges apply (v0.2, `references/muse-native.md`): start from the saved profile/CV, save the draft with `savecvdraft`, spawn the three judges as parallel independent subagents, and record verdicts with `setdraftreview`.

> Muse adaptation note: this file replaces the upstream apply mode. `scripts/enter_mode.py`,
> `check_claims.py`, `check_apply.py`, `render_cv.py`, `save_profile.py`, and
> `~/.claude/job-profiles` do not exist in Muse. Profiles live under
> `~/workspace/job-hunt-runs/` as plain YAML, CVs are rendered with Muse's document tools,
> and every script gate below is replaced by the manual checks in
> `references/workflow-checklist.md`. The entry verdicts, claims ledger, and three-judge
> review below are unchanged from upstream.

## Entry conditions

An assessment should exist. Its verdict decides how this mode opens, and only one
of the five stops it:

- `strong_apply` / `worth_applying` — enter.
- `stretch` and `likely_screen_out` — **enter.** These do not block: building a solid
  application for a role the candidate is reaching for is not a defect, and refusing
  here would systematically underserve exactly the people this skill is for — stretch
  candidates and career switchers. Say the verdict out loud, then do the work well.
- `blocked` — **ask once**: "this is a legal-level barrier, not a phrasing problem —
  still want to apply?" If the user says yes, proceed and do the work properly. Ask
  once, not every step; a second ask is nagging, and a silent refusal is deciding
  for them.
- `insufficient_evidence` — this is a refusal, not a level. Say what could not be read
  (the posting, the CV, an illegible region of an image source) and get that first.

No assessment at all is not a blocker either: run apply, and say plainly that no fit
assessment was made.

## Fast path

When the user already hands you a parseable CV **and** a clear posting (URL or pasted
text) and is not building from scratch, do not gate every step with its own round-trip.
Do the work, then present the parsed profile, the extracted requirements, and the
tailoring plan **together in one message**, and proceed unless the user objects or
corrects something. Still run every step and the non-negotiable three-judge review
loop — this only collapses the *confirmation* round-trips, never the analysis or the
judges. Reserve the full step-by-step interview for when information is genuinely
missing: building a CV from scratch, an unreachable posting, or ambiguous requirements.

## Step 0 — Interview the user

Ask up to four questions in **one message**, each with options. Drop any question the
user already answered in their opening request.

1. **CV source** — Do you have a CV to use, or should I build one for you? If they
   choose *build*, follow up: can you share an example whose style I should mimic, or
   should I design a clean template?
2. **Target region** — offer the three clusters (see `references/cv-craft.md`): **(1)
   Anglophone developed** (US, Canada, UK, Ireland, Australia, NZ), **(2) EU / EEA**
   (NL, DE, FR, BE, ES, IT, Nordics, and others), **(3) East and SE Asia** (China,
   Japan, Korea, Singapore, Malaysia, Thailand), plus **Other**. The region options
   ARE these clusters — do **not** promote an individual country to its own top-level
   choice even when it is a returning user's saved default. The Netherlands is offered
   *inside* EU / EEA, never as a separate region. Once they pick a cluster, confirm
   the **specific country** (it refines length, photo, and personal-data conventions)
   and the **CV language**: English for cluster 1; **English or the official local
   language** for clusters 2 and 3 (match the posting when unsure). Set
   `meta.target_market` and `meta.language`. This drives formatting, content
   conventions, and the rendered language.
3. **Output formats** — Markdown, PDF, .docx (multi-select).
4. **Motivation letter** — Do you want a cover or motivation letter as well?

**A saved profile is never an answer to question 2.** `meta.target_market` records a
previous application, and this field arms the personal-data interlock: a wrong market
can put a photo or date of birth on a US CV, or strip the photo a German employer
expects. Confirm it only when missing, changed, or ambiguous for this target, using the saved profile first
earlier in the current conversation. "Already answered" means answered *by the user, in
this request*, never found in a file.

## Step 1 — CV acquisition into `profile.yaml`

**Resume an in-progress application first.** Before anything else, check
`~/workspace/job-hunt-runs/` for a folder matching this target (by company and role)
that already contains a `posting.yaml` or `tailored-profile.yaml`. If one exists, a
prior run was interrupted: show the user what is already there and offer to **resume
from where it stopped** rather than rebuilding from Step 0.

**Check for existing profiles next.** Before building or parsing, check
`~/workspace/job-hunt-runs/` for any saved master profiles. If one or more exist, offer
to reuse one instead of rebuilding from scratch. **Reusing a master carries their
experience forward, never their target.** `meta.target_market`, `meta.language`, and
any `contact.personal` in that file describe the application it was last built for.
Re-confirm region and language (Step 0, question 2) before tailoring only when they differ from the saved profile or are ambiguous, and re-confirm
any personal field the new market's cluster would treat differently.

The canonical profile schema is `assets/profile.example.yaml`. Everything downstream
renders from a profile in this schema.

**If the user provides a CV** (file or pasted text): parse it into the canonical
schema. Show the parsed `profile.yaml` back to them and ask them to confirm or correct
it before proceeding. Do not invent fields they did not supply.

**If building from scratch:** if they gave a style example, mimic its structure and
tone. Otherwise design a clean template guided by `references/cv-craft.md`. Either way,
**interview the user section by section** — contact, summary, experience, education,
skills, projects, and so on — until the profile is complete enough to render. Record
only what they tell you; never fabricate.

**Enrich from linked artifacts, don't make the user retype.** When the profile names
papers (titles, DOIs, arXiv) or links repositories (GitHub, GitLab), fetch and read
them to extract concrete, truthful detail — what was built, the stack, scale, results,
and the candidate's specific contribution — rather than asking the user to supply it.
Only ask the user when the source is access-restricted (paywalled paper, private repo)
or the fetch is blocked. Honest-only: extract the candidate's real contribution, never
sole credit for a multi-author work. Full guidance: `references/gap-analysis.md`.

**Offer to save the master** under `~/workspace/job-hunt-runs/profiles/<name>/` so it
is reusable across applications. This master profile is the source of truth and is
**NEVER mutated by tailoring** — tailoring always works on a copy (Step 4).

**One candidate has one CV per language, and saving a new one never overwrites
another language's.** A Chinese CV is a different document from an English one —
different conventions, length rules, and personal-data expectations — not a translation
of it, so a user who supplies both has two masters: `profile.yaml` and
`profile.<lang>.yaml` beside it. Tailor from the master whose language matches the CV
language chosen in Step 0, and say which file you took as the base.

**Before tailoring, run the online-presence step** (`references/online-presence.md`):
ask once for anything it lists, check and confirm findings, then write confirmed
public work (a repository the CV omits) into the master as an ordinary source line.

## Step 2 — Job posting into structured requirements

Read `references/job-posting-extraction.md` and follow it.

- Try reading the posting URL with Muse's browser.
- **Sanity-check the fetched content before extracting.** Many portals (LinkedIn,
  Workday, Greenhouse, Indeed) return a success status that is actually a login wall,
  cookie banner, or error page — not the posting. If the fetched text lacks
  recognizable posting structure (no responsibilities, no requirements, looks like a
  sign-in or search page), treat the fetch as **failed**. Do not extract requirements
  from a login wall; you would fabricate must-haves. Ask the user to paste the full
  posting text instead.
- If the fetch is blocked or thin, ask the user to paste the full posting text. If no
  posting can be obtained at all (URL dead, user cannot paste), stop gracefully and say
  so. Never invent a posting or proceed on guessed requirements.
- Extract the structured object: **all twelve names, in this order**, the same list as
  `modes/assess.md` section 3: `role_title`, `company`, `seniority`, `location`,
  `must_haves`, `nice_to_haves`, `responsibilities`, `keywords`,
  `company_values_tone`, `red_flags`, `salary_range`, `application_type`.
- **Detect a structured or competency-based application.** Use `structured` when the
  employer requests a supporting statement, criterion-by-criterion evidence, a
  competency response, or a structured application form. Essential / Desirable headings
  or a framework name alone do not change a CV application into a statement. Read
  `references/structured-applications.md`, confirm any genuinely ambiguous requested
  document, and preserve an explicitly requested CV alongside the statement.
- **Confirm the must-haves and keywords with the user** before moving on.
- After confirmation, write the extracted and confirmed posting to `posting.yaml` in
  the application workspace (Step 4).

## Step 3 — Gap analysis

Read `references/gap-analysis.md` and follow it.

- Build the **strong / partial / missing** table comparing the profile to the
  requirements, each row backed by evidence from the CV.
- **Run the responsibility-evidence pass** (`gap-analysis.md`): for each of the
  posting's `responsibilities`, classify the candidate's strongest real evidence as
  `demonstrated`, `adjacent`, or `none`. A `demonstrated` responsibility buried in the
  CV becomes a lead-with instruction; a `none` on a core responsibility is a real fit
  gap to surface.
- **Record the before-tailoring FIT SNAPSHOT** in internal `fit-snapshot.md`: must-have
  coverage ("X of N strongly evidenced" plus the per-must-have table), responsibility
  match ("M of K core responsibilities demonstrated"), and the seniority and domain
  read in one line each, ending with an honest **apply verdict** (strong apply, worth
  applying, stretch, likely screen-out, blocked). Include the required disclaimer (a
  count of evidence, not a forecast of the outcome).
- Present the **tailoring plan** as the four lists: **AMPLIFY / REFRAME / KEYWORD-INSERT
  / HONEST-GAPS**.
- **Non-standard candidate?** If the profile shows an employment gap over 6 months, a
  domain or function switch versus the posting, a seniority mismatch, an extended
  absence or re-entry, very thin experience (student or new graduate), a
  senior-leadership or executive profile, a military-to-civilian transition, or an
  internationally-trained or relocating candidate, read
  `references/candidate-situations.md` and apply the matching honest-positioning
  playbook **before** building the tailoring plan.
- **Non-technical or regulated role?** If the target is not a software, research, or
  engineering job (clinical, sales, trades, legal, finance, public-sector, creative,
  teaching, hospitality), read `references/role-families.md` and apply that family's
  conventions when shaping the tailoring plan and section order.
- Where a gap might be closed with information the CV merely omitted (not invented),
  ask the user **targeted supplementary questions**. Honest only — never phrase a
  question as an invitation to fabricate.
- **Claim-provenance checkpoint (mandatory before writing any tailored content):**
  Every new skill, tool, scope, or technology claim introduced via REFRAME or
  KEYWORD-INSERT must trace to either (a) a specific line or field in the candidate's
  source profile, or (b) an answer the user gave during this session when asked a
  supplementary question. If neither source exists, the claim does NOT enter the CV —
  place it in HONEST-GAPS instead.

## Step 4 — Tailor the CV

**Application workspace.** All per-application files live under:

```text
~/workspace/job-hunt-runs/<company>-<role>-<YYYY-MM-DD>/
```

This workspace contains: `tailored-profile.yaml`, `letter.yaml` (if any),
`posting.yaml`, and the rendered outputs (`cv.md`, `cv.docx`, `cv.pdf`, `letter.*`).
The master profile is **NEVER** mutated.

### `claims.yaml` — write it as you tailor, not afterwards

Append a row at the moment you write each REFRAME or KEYWORD-INSERT. A term in the
tailored CV that is neither in the master profile nor sourced by a row here is
unsourced, and the package must not be delivered over it. A title that lost a
subordinate-rank word (`Assistant Manager` to `Manager`), a status marker
(`(in progress)`) or a publication status (`(under review)`, `(submitted)`,
`preprint`), an employer or institution shortened into a different name, or a title,
degree, or project role copied from a different entry of the master, all block
delivery the same way. Restore the real wording; a claims row is only for a genuine,
sourced equivalence.

```yaml
- term: PACS export
  where: cv.md:experience[0].bullets[1]
  source_kind: session-answer     # profile-line | session-answer | fetched-artifact
  source_ref: mock/transcript-2.md#Q1
  session_date: "2026-08-09"
  retracted: null                 # null while live; true once withdrawn
```

- **All six keys on every row.** `retracted` is required even when null.
- **Three source kinds, and there is no fourth.** `profile-line` (already in the
  master profile), `session-answer` (the candidate said it, in a recorded session),
  `fetched-artifact` (a paper, repo, or page this run fetched).
- **Append-only.** A claim that turns out to be wrong is marked `retracted: true`,
  never deleted. A retracted row stops being a source.
- `source_ref` must resolve. For a `session-answer` row, it names a file that exists
  under the workspace **and** contains the term.

A worked file, including a retracted row, is in `assets/claims.example.yaml`.

- Write the tailored copy to `<workspace>/tailored-profile.yaml`. **Never edit the master.**
- Apply the tailoring plan: reorder, re-emphasize, weave in exact keywords **where
  truthful**, and trim to the market's length conventions (see `references/cv-craft.md`).
- **User template takes precedence:** when the user supplies a reference CV or template,
  inspect its actual section, entry, and bullet order before tailoring. Preserve that
  order in all rendered formats. Set `meta.section_order` and `meta.headings` from it,
  remove an unrequested generated summary if the template has none, and mark internship
  entries with `experience[].section: internships` when they have their own section.
  Preserve entry and bullet order in the profile arrays; do not reorder them using
  career heuristics. Compare the generated headings and entry sequence to the reference
  before delivery.
- **Section order:** confirm the order fits the candidate and target (`cv-craft.md`,
  including its "Deciding between the templates" block — read it whenever the candidate
  matches more than one template, which a PhD applying to industry always does). The
  renderer auto-leads with Education for a current PhD or researcher (or a
  no-experience student) and with Experience for everyone else; when that is wrong for
  this application, set `meta.section_order` explicitly in the tailored profile. **What
  decides it is how RELEVANT the degree is to the target role, not whether the employer
  is academic or industrial.** A doctorate in the role's own field is a credential the
  reader is looking for and belongs near the top whoever the employer is; an industry
  engineering target leads with Experience even for a PhD *only when the doctorate is
  not in that role's domain*, or once the candidate has 3+ years of formal experience.
  Academic and research targets lead with Education and surface Publications early. Say
  which template you applied and offer the alternative — this is the candidate's call.
- **Projects vs. Experience (de-duplicate):** work done inside a job belongs as bullets
  under that role, not restated in a separate Projects section; Projects holds only
  genuinely standalone work (thesis, coursework, open-source, competitions). Cut a
  Projects section that merely echoes the day job or lists stale coursework.
- **Links:** keep links in `contact.links` keyed by service (`scholar`, `github`,
  `linkedin`, and so on) so the rendered CV shows a clean label ("Google Scholar",
  "GitHub") hyperlinked to the URL — never the raw URL as visible text.
- **Bullet-quality pass:** After tailoring, run a quick pass over every bullet — each
  should open with a strong action verb, carry a real metric, scope, or outcome where
  truthful, and be **concise (one line ideally, two at most; front-load the point; cut
  filler words)** so a skimming recruiter reads it. Strip clichés ("results-driven",
  "proven track record", "synergy", "leveraged"). For bullets lacking a number, apply
  the quantification fallback ladder from `references/gap-analysis.md`. Honest-only
  still applies — do not invent metrics.
- **AI-uniformity pass:** Run the full-CV coherence check from `references/gap-analysis.md`
  (post-tailoring AI-uniformity check): verb variety, sentence-structure variety, voice
  and specificity, prose quality. Make targeted repairs before delivering. The goal is a
  CV that reads as one human's real work history, not a keyword-filled template.
- **Update the internal after-tailoring FIT SNAPSHOT** (same format as Step 3 —
  coverage, responsibility match, apply verdict) to record the delta. Keep the same
  disclaimer in the internal record.
- **File-format note:** For ATS or portal submission, `.docx` is the safer default.
  PDF is for the human-facing copy or when explicitly requested by the posting.
- Render Markdown and DOCX from the tailored profile with Muse's document tools and
  inspect both final formats page by page. Word prose must not contain Markdown or
  LaTeX source. Follow `references/word-resume-layout.md` to repair notation in the
  tailored copy.
- **For an explicitly requested standalone LaTeX PDF**, deliver its `.tex` source too.

## Step 5 — The three-judge review (non-negotiable)

A standard CV has three independent judges: ATS, Recruiter or HR, and Hiring Manager.
Each judge reads **only** the document and its own instructions in `agents/`, in a
fresh context, never the conversation that wrote it, so a pass is a real second
opinion. In Muse, run each judge as a separate subagent with only the CV file and its
agent prompt, and copy each judge's verdict block verbatim into the workspace.

All three must pass before calling the package passed, within three rounds at most.
An honest stretch can still be handed over with the rejected verdicts and real gaps
stated. Never invent a review.

For structured applications, read `references/structured-applications.md` and apply
its review procedure instead of the standard three-judge loop where it differs.

## Step 6 — Deliver

Write the client report from the checked findings using
`references/report-writing.md`, render and review it, and check the final client text
for any prediction, percentage, or score. Deliver into the application workspace under
`~/workspace/job-hunt-runs/` and link only the delivered files. A source CV is not
redelivered unless the user asks. Do not start another mode automatically.

## Self-check before delivery

- [ ] The market and CV language were confirmed with the user this run.
- [ ] The parsed profile was shown back and confirmed before tailoring.
- [ ] The master profile was never mutated; tailoring worked on a copy.
- [ ] Every REFRAME or KEYWORD-INSERT claim has a `claims.yaml` row with a resolving
      source ref; no unsourced term, stripped qualifier, truncated org, or
      title-from-another-entry remains.
- [ ] The tailoring plan's four lists were produced and the honest gaps are visible.
- [ ] All three judges ran in fresh contexts and all three passed, or the rejected
      verdicts and real gaps are stated in the handover.
- [ ] Every page of the final CV and letter was inspected; no Markdown or LaTeX source
      in the Word prose.
- [ ] The client report leads with the decision and carries no prediction, percentage,
      or score.
