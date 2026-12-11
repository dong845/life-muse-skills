# Space UX — what the candidate sees, taps, and understands

> Added in v0.3.0. Requirements for any Job Hunt space (or other surface)
> built on this skill, and for how Muse talks about that space in chat.
> The method rules in `SKILL.md` (honest reframing, no match score, three
> independent judges, unverified postings never recommended, never apply
> or message an employer for the user) are unchanged; this file governs
> how they are presented. A correct assessment in a confusing interface
> still fails the candidate: if Edit opens somewhere unexpected, if a
> verdict word is unexplained, or if a dormant search looks one tap from
> starting by accident, the user cannot trust or use the file.

## 1. The journey, in the candidate's words

Every search moves through the same stages. The space and the chat must
always make three things obvious: **where am I, what does this stage
mean, and what is the one next action.** Show every pipeline stage even
when empty (with its explainer and a count of 0), so the whole journey
is visible before the first role exists; hiding empty stages hides the
map.

| Stage | What it means | Candidate does | Muse does | How it ends |
|---|---|---|---|---|
| **0. Readiness (before the start date)** | The search is deliberately dormant until the user's stated start. Nothing is searched, nobody is contacted. | When they choose: upload a CV, check the pre-filled profile, save it. Or do nothing — that is a valid state, not a failure. | Keeps scheduled discovery hard no-op before the start date and without a saved profile; explains what will happen at activation; never pushes a dry run the user declined. | Start date arrives, or the user explicitly says to start earlier. |
| **1. Discovered** | A posting was found. Until its full text is read it is *unverified* — a snippet is not a posting. | Glances at the shortlist, opens postings that interest them. | Searches boards and employer pages from the saved brief; saves finds unverified, deduplicated; never recommends an unverified role. | Candidate picks one to assess, or it is archived. |
| **2. Assessing** | The full posting is read against the saved CV: strengths, named gaps, hard requirements, preparation effort, one plain verdict. No score. | Reads the verdict and gaps; corrects anything wrong; decides. | Maps requirements to evidence with quotes; names hard barriers first; writes the assessment back. | Verdict: apply now / apply after addressing gaps / probably skip. |
| **3. Applying** | A tailored CV (and letter) built only from traced evidence, reviewed by three independent judges. | Reviews the draft; submits the application themselves, always. | Drafts, runs the three judges, revises only from traced evidence, records each verdict per round. | All three judges pass, or an honest stretch is handed over with gaps stated; candidate applies. |
| **4. Interview** | Preparation and rehearsal for a real process: loop shape, claims to defend, named gaps, mock interviews. | Practises; attends; reports what happened. | Company research, prep brief the day before, mocks assessed independently; notes saved on the role. | An outcome is recorded. |
| **5. Outcome** | What actually happened: interview, rejection, offer, withdrawal, or no reply. Feeds the verdict-vs-outcome review in plain counts. | Records the outcome and any reason the employer actually gave. | Counts verdicts against outcomes with sample sizes; sharpens future discovery; never converts counts into a probability. | The next shortlist is better judged than the last. |

Rules at every stage:

- **One obvious next action** per screen and per role card, derived from
  stage + verdict + deadline (e.g. "Assess this posting", "Deadline in
  3 days — draft not yet passed"). Offer it; never run it unasked.
- **Stage and status are always labelled in plain words**, never
  colour-only, never a bare code. See the glossary in §4.
- **Nothing implies an application was sent.** Assessing, tailoring and
  passing the judges are preparation. Only the candidate's own
  submission, confirmed by them, moves a role to "applied".
- **Chat and space never disagree.** Whatever Muse says in chat about a
  stage, verdict or deadline is what the space shows, written back in
  the same turn. If a write fails, say so.

## 2. Readiness and the dormant period

When the user has set a future start date, the space is a readiness
file, not a countdown pressuring them to begin.

- **Readiness checklist, honest state.** Show, with done/not-done in
  words: profile saved (pre-filled defaults are *not* saved until the
  user saves — label them "pre-filled, not saved yet"), CV uploaded and
  extracted text checked, target roles/locations/sectors confirmed,
  links added. The first step is uploading the CV, because every
  assessment traces to it. Each item links to the exact field.
- **No pressure copy.** Empty states say what will happen and when
  ("Weekly discovery starts in January 2027, once your profile is
  saved. Until then nothing is searched."), never "you're behind" or
  repeated prompts to start early. A declined dry run stays declined.
- **Manual search is guarded.** A "Search for roles now" button before
  the start date must not look like the primary next action. Demote it,
  label it "Only when you decide to start — planned January/February
  2027", and confirm before running ("This starts searching now,
  earlier than planned. Continue?"). The scheduled job hard no-ops
  before the start date and without a saved profile regardless.
- **Activation is explained before it happens.** One short panel:
  weekly discovery on the stated day, finds land unverified and
  deduplicated, employer-reply watching and deadline reminders if
  agreed, day-before interview briefs — and what never happens
  automatically: applying, messaging employers, sending email.
- **CV privacy, stated where the CV is uploaded.** The file and its
  extracted text stay in the user's own space as the evidence bank;
  they are not sent to employers or job boards by Muse, and tailored
  drafts are handed to the user to submit themselves. Removing the CV
  is one confirmed action at the CV panel, and saving profile fields
  never overwrites the CV.

## 3. Inline editing — edit where the item is

- **Edit in place.** Tapping Edit on a profile field, role, assessment,
  draft, deadline, outcome or note opens the editor at that item —
  inline, expanded within its card — never as a form detached at the
  top of the page or in another section.
- **Scroll to and focus.** If the editor must appear elsewhere, the
  view scrolls so item and editor are visible together and focus lands
  in the first field. Opening a role card scrolls its heading into
  view; adding a role focuses the title field.
- **Identity stays visible.** The editor shows what is being edited
  (role title and company, or "Profile") while editing.
- **Position is preserved.** Save and cancel return to the same item at
  the same scroll position, change visible in context. Cancel changes
  nothing.
- **One editor at a time;** unsaved changes are never silently
  discarded — warn or keep them.
- **Chat is an equal editing route.** Anything editable in the space is
  changeable by asking Muse in chat, and Muse confirms the saved
  result referencing the exact item.
- **Destructive actions confirm in place** and name what will be
  removed: delete role, remove CV, clear outcome, delete a prep note.
  Archive is preferred over delete and is reversible.

## 4. Plain-language explainers — every section, status, and field

Assume a smart candidate reading in a second language. Every section,
status and non-obvious field carries one or two plain sentences where
it appears. Minimum set (adapt wording, keep meaning):

- **Profile & evidence bank:** "What Muse judges postings against:
  your targets and the text read from your CV. Edit any time; saving
  these fields never changes your uploaded CV."
- **Unverified:** "Found in search, full posting not read yet. A
  snippet is not a posting — do not apply from this alone."
- **Full posting read:** "The complete description was assessed
  against your CV. The verdict below is based on that full text."
- **Verdicts** (space wording; skill mapping in §5):
  - *Apply now:* "Your CV already evidences the must-haves. Remaining
    gaps are minor or preparable before applying."
  - *Apply after addressing the gaps:* "Worth it, but close or
    evidence the named gaps first — applying today would undersell
    you or screen out."
  - *Probably skip:* "A hard requirement you don't meet, or gaps too
    large for this round. The reason is stated so you can disagree."
  - No verdict ever carries a score, percentage or probability, and
    the copy says why: nobody can check such a number.
- **Hard requirement:** "A must-have that cannot be reframed away — a
  licence, registration, stated language level, work authorisation.
  Named plainly, never softened into a gap."
- **Gap:** "Something the posting asks for that your CV does not yet
  evidence. It may be true of you — if so, tell Muse and it goes in
  through the CV, not around it."
- **Three-reviewer gate:** "Three independent reviews of the tailored
  CV — an ATS screener (keywords and parseability), a recruiter (first
  human skim), a hiring manager (can every claim be defended?). Each
  reviews without seeing the others or the drafting conversation. The
  draft passes only when all three pass in the same round, up to three
  rounds. Verdicts are recorded by Muse from those reviews; the
  buttons here show the record, they are not self-certification."
- **Deadline:** shown exactly as the posting states it, plus plain
  urgency when the date parses ("in 3 days", "tomorrow", "passed —
  check whether the posting is still open"). An unparseable deadline
  says so instead of silently sorting last.
- **Outcome:** "What actually happened. Record the employer's stated
  reason only if they gave one — never guess one."
- **Verdicts vs outcomes:** "Plain counts with the sample size, never
  a score. Small numbers are a record, not yet a pattern."
- **Discover:** "Search from your saved targets. Finds land
  unverified; weekly search runs on its own only from your start
  date. Nothing here applies on your behalf."
- **Salary:** "As posted, never estimated. Absent means the posting
  didn't state one."

Explainer rules: explain at the point of confusion; one idea per
sentence; no internal vocabulary ("gate narration", block ids,
coverage blocks) in candidate-facing copy; numbers always carry their
basis (counts of roles, sample size, date basis); if a label needs a
paragraph, rename the label.

## 5. One verdict vocabulary, mapped honestly

The skill's internal verdicts and the space's plain verdicts are the
same judgement at two resolutions. Never show both unexplained, and
never let them disagree:

| Skill verdict | Space shows | Meaning |
|---|---|---|
| `strong_apply`, `worth_applying` | Apply now | Must-haves evidenced; apply. |
| `stretch` | Apply after addressing the gaps | Plausible with named gaps closed or evidenced first. |
| `likely_screen_out`, `blocked` | Probably skip | Screen-out likely, or a hard barrier (`blocked` keeps its barrier named in the assessment). |
| `insufficient_evidence` | No verdict — could not read | A refusal, not a level: say what could not be read and what would fix it. |

Discover-round verdicts are provisional until the full posting is
assessed, and are labelled provisional wherever shown.

## 6. Cross-links — sections that know about each other

- **Dashboard next-actions deep-link to items:** "CV not uploaded
  yet", "2 deadlines this week", "Draft awaiting judge round 2" each
  link to the exact section, card and field, landing scrolled to it
  and highlighted — never merely to a page top.
- **Deadline list ↔ role card:** every deadline entry links to its
  role; the role links back to its assessment, draft and prep notes.
- **Verdict review ↔ roles:** each count can be opened to the roles
  behind it; a role's outcome links to the review it feeds.
- **Role ↔ profile:** an assessment shows which profile facts and CV
  evidence it used, with a link to edit them; changing the CV prompts
  Muse to ask whether existing assessments should be re-run.
- **Section nav:** Profile · Discover · Pipeline · Verdicts vs
  outcomes · Method, reachable in one tap on mobile, with counts.
- **Chat ↔ space:** when Muse creates or changes something, the reply
  names it and references the exact item; space edits are reflected in
  Muse's next summary without being told.

## 7. Mobile and readability

- Single column, thumb-reachable primary actions (comfortable tap
  targets, roughly 44px), never hover- or menu-hidden.
- Role cards collapse to title, company, stage, verdict, deadline
  urgency and next action; evidence is one tap deeper.
- Inline editors keep the item visible above the on-screen keyboard.
- Status is never colour-only; the word is always present.
- Long CV drafts and assessments scroll within their card or collapse,
  so one role cannot bury the pipeline.

## 8. What Muse does with this in chat

- **Chat is where work happens; the space is the shared file.** The
  candidate can run everything by talking; Muse writes results back
  in the same turn and references the exact item.
- **Respect the dormant period in chat too.** Before the start date,
  readiness help only, unless the user explicitly says to start now.
  Do not re-offer a declined dry run.
- **Choices as tappable options** where the surface allows (assess /
  skip / archive; accept verdict / correct a gap), at most three
  high-impact questions in a turn.
- **Proactive only as agreed:** weekly discovery from the start date,
  reply watching, deadline reminders, day-before briefs — one
  substantive message per finding, clear next choice, no nagging,
  drafts only, nothing sent or submitted without explicit approval
  for that exact action.

## 9. Acceptance checks for a space built on this skill

1. Before the start date, the space reads as a readiness file:
   checklist with honest saved/not-saved state, CV upload as first
   step, manual search demoted and confirmed, activation explained,
   no pressure copy. Scheduled discovery no-ops.
2. Editing any item in a long pipeline opens the editor at that item,
   focused, identified; save/cancel return to the same position.
3. Every section, stage, verdict and field in §4 shows its explainer
   where it appears; all five stages visible even when empty; no
   status is colour-only; counts carry sample sizes.
4. Dashboard actions, deadline entries, nav and chat references land
   on the exact item, highlighted, with a way back.
5. Judge verdicts read as a record of independent reviews, not
   self-certification; a new round resets passes visibly.
6. The whole journey works at phone width with thumb-reachable
   primary actions, and nothing anywhere implies an application was
   submitted or an employer contacted.
