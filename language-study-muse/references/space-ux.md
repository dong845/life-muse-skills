# Space UX — what the learner sees, taps, and understands

> Added in v0.2.0, applying the Travel Agent v0.3.0 UX lessons to language
> learning. These are requirements for any Language Study space (or other
> surface) built on this skill, and for how Muse talks about that space in
> chat. The teaching method in `SKILL.md` (diagnose per skill, production
> before recognition, passive → learning → active on evidence, correct /
> sourced / silent pronunciation) is unchanged; this file governs how it is
> presented. A correct curriculum in a confusing interface still fails: if
> the learner cannot tell what to do in today's 20 minutes, cannot find the
> word they just captured, or can "finish" a review without producing
> anything, the learning loop breaks at the surface.

## 1. The journey, in the learner's words

Every word and every day moves through the same stages. The space and the
chat must always make three things obvious: **where am I, what does this
stage mean, and what is the one next action.**

| Stage | What the learner sees | What the learner does | What Muse does | How it ends |
|---|---|---|---|---|
| **1. Capture** — "I met a word I can't use" | One obvious capture entry on Today and in Words: word/phrase, language, where they met it (optional). Plain explainer: "It enters as passive — you recognise it, you can't use it yet." | Types the word where they are; no form-hunting, no required fields beyond the word. Or sends it in chat. | Saves it as passive with meaning, L1 gloss, collocations, register, examples in the learner's contexts, IPA and protocol-compliant audio or an honest no-audio label. | The learner lands on (or is deep-linked to) that exact word card, with **Produce a sentence with it** as the next action — capture never dead-ends in a toast message. |
| **2. Review** — "Words are due" | Due count by language on Today and the Words tab, overdue/vanishing-risk words named, not just counted. "Due" is explained: scheduled for production review today so it does not vanish. | Starts one production review round (a small, finishable set, e.g. up to 6). | Orders due first, vanishing-risk first within due; each item: recall → complete (cloze/collocation) → produce your own sentence. Answers after the attempt, never before. | Each item is graded **only after a production attempt** (see §3). The round ends with what moved, what is still at risk, and the next action. |
| **3. Produce** — "Use it myself" | A personal prompt ("about your work / your street / your weekend"), a sentence box at the word, feedback in place. | Writes or says their own sentence; retries after correction. | Corrects, explains the pattern, names the L1 trap, logs the pattern tag. Evidence moves status; taps never do. | First correct production: passive → learning. Second correct production in a fresh context: learning → active. The card shows "produced 1/2" so progress is legible. |
| **4. Today's lesson** — "My 20 minutes" | One primary **Start today's ~20 min** flow on Today: due review first (~4 min), then each track's lesson, then "use it today". Bonus speaking/listening is labelled bonus, outside the agreed minutes — never silently inflating the budget. | Follows the steps in order, or taps any step to jump to that exact item. | Prepares material from profile, due words, error patterns and milestone; states in one line why today is this; saves lesson + new words in the same turn. | Production reply corrected; minutes actually done logged; tomorrow's due set is visible. A missed day resumes cleanly — no double lesson, no guilt, no streak-loss threats. |
| **5. Practise a skill** — speaking / listening / pronunciation | Each entry point says what it is, how long, and what feedback exists: speaking (prompt + timer, feedback in chat), listening dictation (hear → type → check, audio source labelled), Dutch sounds / pronunciation (native recordings, credits one tap away). | Speaks out loud, types what they heard, taps Listen and shadows. | Supplies level-fit prompts/material, corrects production, logs only what actually happened (see §6). | The session is logged with honest minutes and, where relevant, a pattern tag or captured word — linked, not orphaned. |
| **6. See progress** — "Is it working?" | Per-skill levels with evidence, next milestone in plain words, plain counts (passive / learning / active, due, at risk, productions, corrections by pattern, minutes). No fluency percentage, no invented exam score. | Reads, taps a pattern to get a focused lesson, taps a count to see those exact words. | Re-diagnoses periodically from produced work; says what moved, what did not, and the next stretch. | The learner knows the next milestone and the one action that serves it. |

Rules at every stage:

- **One obvious next action.** Each screen ends with the single most useful
  next step as a tappable button. Offer it; never run it unasked (an agreed
  scheduled lesson excepted).
- **Stage is always labelled in plain words**, never colour alone and never
  a bare code. See the glossary in §4.
- **Nothing implies mastery that evidence does not show.** Marking a lesson
  done, logging minutes, or recognising a word is not "active", not a level
  rise, and the copy keeps that distinction sharp.
- **Chat and space never disagree.** Whatever Muse says in chat about a
  status, count, or due set is what the space shows, written back in the
  same turn. If a write fails, say so; do not describe unsaved state as
  saved.

## 2. Inline editing — edit where the item is

The most damaging interface defect in a study space is an Edit action that
opens a form somewhere else (for example at the top of the page), or no edit
at all for a mistyped word. Requirements:

- **Edit in place.** Tapping Edit on a word, lesson, correction, practice
  log, or profile field opens the editor at that item — inline, expanded
  within the card or row — never detached at the top of the page or in a
  different section. A whole-profile form is acceptable only for the
  profile itself, and even there, section links (basics / per-skill levels
  / goals / device voices) land on the exact field group.
- **Scroll to and focus.** If the editor must appear elsewhere, the view
  scrolls so item and editor are visible together and focus lands in the
  first field. The learner never hunts for the form they just opened, and
  the editor stays visible above the on-screen keyboard on a phone.
- **Identity stays visible.** The editor shows what is being edited (the
  word, the lesson title, the sentence) while editing.
- **Position is preserved.** Save and cancel return to the same item at the
  same scroll position, change visible in context. Cancel changes nothing.
- **One editor at a time;** unsaved changes are never silently discarded.
- **Chat is an equal editing route.** "Fix that word to *de aansluiting*",
  "that correction was wrong", "change my Dutch goal" in chat does what
  the button does, and Muse confirms with a reference to the exact item.
- **Destructive actions confirm in place.** Delete on a word, lesson,
  correction, or log asks for confirmation at the item, names what will be
  removed ("Delete *take for granted* and its review history?"), and offers
  undo where the surface allows. One-tap silent deletion of learning
  history is a defect: that history is the evidence base.

## 3. The production gate — review cannot be gamed by recognition

The learner's core pain point is passive vocabulary vanishing. The surface
must not let recognition masquerade as activation:

- **Grading is gated on production.** In a review round, Again / Good /
  Easy unlock only after the learner has attempted their own sentence for
  that item (or explicitly chosen "I can't produce it yet", which grades
  Again honestly). Revealing the meaning is not production.
- **Status moves on evidence only.** Passive → learning on first correct
  production; learning → active on a second correct production in a fresh
  context. No button sets active; "back to passive" is the learner's honest
  reset and is labelled as such.
- **Capture flows into production.** After capture, the next action is
  producing a sentence with the new word now or seeing it in tomorrow's due
  set — named explicitly. A captured word that is never scheduled is the
  vanishing problem recreated inside the system.
- **Load is visible.** New words per day are matched to review capacity and
  agreed minutes; when due/at-risk counts grow, the surface says so plainly
  and offers a rescue round instead of more new material.
- **Vanishing risk is named, not just counted.** Overdue, never-produced,
  or last-failed items appear by name on Today with a deep link to rescue
  them, before they are gone.

## 4. Plain-language explainers — every section, status, and field

Assume a smart learner reading in a second language. Every section, status,
and non-obvious field carries a one-or-two-sentence explainer where it
appears. Minimum set (adapt wording, keep meaning):

- **Today:** "Your agreed ~20 minutes: due word review first, then today's
  lessons, then use 2–3 words in real life. Speaking/listening extras are
  bonus, outside the 20."
- **Passive:** "You recognise this word when you see or hear it, but you
  can't use it yet. That is where vanishing starts."
- **Learning:** "You have produced it correctly once (1/2). One more correct
  use in a fresh sentence makes it active."
- **Active:** "You have used it correctly yourself, more than once. It is
  yours; it still returns occasionally so it stays yours."
- **Due:** "Scheduled for production review today. Reviewing on time is
  what stops a word vanishing."
- **At risk of vanishing:** "Overdue and not yet active. A two-minute
  production round rescues these."
- **Production review:** "Recall the meaning, complete the missing word,
  then write your own sentence. Recognition alone never activates a word,
  so grading unlocks after your sentence."
- **Diagnostic / level per skill:** "An honest estimate per skill —
  listening, speaking, reading, writing, vocabulary, grammar,
  pronunciation — from what you have produced, not an exam score. 'Not yet
  diagnosed' is a valid entry until evidence says more."
- **Milestone:** "The next concrete thing you will be able to do (for
  example, handle a gemeente appointment), and the evidence that will show
  it. Not a percentage."
- **Error pattern:** "A mistake that keeps recurring, grouped from your
  saved corrections — including mother-tongue transfer traps. Three times
  makes it lesson material; tap to generate a focused lesson."
- **Pronunciation manifest:** "Every Listen item with its provenance:
  native-speaker recording (speaker, licence, source) or device-voice-only
  or no verified audio. If it is not in here with a source, it is not
  presented as correct."
- **Native recording / device voice only / no verified audio:** shown
  beside each Listen control, never only in a legend. Device-voice items
  name the required voice (e.g. Dutch nl-NL) and the refusal behaviour when
  it is missing.
- **Chat teaches, space remembers:** "Practise and get corrected with Muse
  in chat; this space is the record — profile, lessons, word bank,
  corrections, progress, pronunciation manifest. Anything you can tap here
  you can also ask for in chat, and vice versa."
- **Streak / minutes:** "Minutes you actually studied, logged honestly.
  A missed day is data, not debt; the plan resumes without doubling."

Explainer rules: explain at the point of confusion; one idea per sentence;
no internal jargon in learner-facing copy (no "pipeline", "gate",
"canonical state" without the plain-words version beside it); every number
carries its basis (of how many, over what period, by which language); if a
label needs a paragraph, rename the label.

## 5. Cross-links — sections that know about each other

- **Today next-actions deep-link to exact items.** "Review 6 due words"
  opens the review round; "Use it today: *ongeveer*" opens that word card
  expanded at its produce box; "At risk: rescue them" opens the overdue
  set; "Pronunciation manifest" lands on the manifest, not the top of
  Practice; a lesson step opens that lesson expanded. Landing scrolled to
  the item, highlighted, with a way back — never merely a tab top.
- **Word ↔ lesson ↔ correction.** A word captured in a lesson links back to
  it; a correction that used a target word links to the word card; a
  lesson generated for an error pattern links to that pattern and its
  example corrections.
- **Pattern ↔ lesson.** Each error pattern offers "Lesson for this
  pattern" and, once generated, links to that lesson; completing it shows
  in Progress beside the pattern, with later correction counts so the
  learner can see whether it actually improved.
- **Counts are links.** Passive / learning / active / due / at-risk counts
  open Words filtered to exactly those items.
- **Profile ↔ everything.** Today and Progress show which profile facts
  shaped the plan (levels, goal, pain point, minutes) with a link to edit
  them at the field; changing levels or minutes prompts Muse to ask
  whether today's plan should change. Schedule timing changes only with
  the learner's explicit yes.
- **Pronunciation credits are one tap from any Listen control** (speaker,
  licence, source), and the manifest is searchable by word/IPA/speaker.
  Credits buried where only the builder can find them do not count.
- **Breadcrumbs and back links** on detail views (Words › *ongeveer*,
  Practice › Pronunciation manifest); chat links land on the item with the
  breadcrumb showing how to get out.

## 6. Honest logging — the record must not flatter

- Log minutes actually spent (a 2-minute speaking timer logs ~2 minutes,
  not a rounded-up default), and only after the activity happened: speaking
  logs after the timer/prompt attempt, listening after a check attempt.
  A log button that works before any practice teaches the learner the
  numbers are fiction.
- Self-ratings are labelled self-ratings. Dictation scores state their
  basis (words caught, order ignored or not) beside the number.
- Lesson "done" means worked through, and the production reply is the
  evidence; if the learner marks done without producing, the surface still
  offers the production task rather than pretending the loop closed.
- Progress shows sample sizes ("3 corrections, all articles") so small
  numbers are not dressed as trends.

## 7. Mobile and readability

- Single-column, thumb-reachable primary actions; capture, review, produce,
  and Listen are never hidden behind hover or a menu. Six tabs must fit a
  phone width without truncation of the active label; badges show due
  counts without crowding.
- The produce box and its feedback stay together above the keyboard;
  feedback appears in place, not as a toast that scrolls away.
- Status is never colour alone; the word (Passive, Learning 1/2, Active,
  At risk) is always present.
- Long sections (manifest, corrections, word list) are searchable/filterable
  and collapse detail behind one tap; the decision and next action come
  first, evidence one tap deeper.

## 8. What Muse does with this in chat

- **Chat is the classroom; the space is the record.** The whole journey
  runs by talking: "capture *aansluiting*, heard it at the station",
  "review my due words", "correct this", "why is *hond* pronounced with a
  t?". Muse performs the same actions the buttons perform, writes them
  back in the same turn, and replies naming the exact item.
- **Due-review-first in every lesson**, production-shaped, with the reason
  for today's theme stated in one line.
- **Pronunciation honesty survives every surface:** native recording with
  provenance, matched device voice only, or refusal with instructions —
  in chat voice notes exactly as in the space. The learner's ear closes
  any pronunciation issue; name exact words to retest after a fix.
- **No guilt mechanics.** Missed days, vanishing words, and failed
  productions are met with a smaller next step, never streak threats or
  inflated praise.

## 9. Acceptance checks for a space built on this skill

Walk these as the learner would, on a phone-width screen, with sandbox/test
data that does not pollute production records:

1. Capture a word from Today: it saves as passive and you land on its card
   with Produce as the next action; it appears in the due schedule.
2. Start review from Today: you land in the round, grading is locked until
   you attempt a sentence (or choose "can't produce yet" → Again), and
   status/counts move only on correct production evidence.
3. Every Today next-action, count, chip, and manifest link lands on the
   exact item/section, highlighted, with a way back — no tab-top dumps.
4. Editing a word/lesson/correction/profile field opens at that item,
   focused, identified; save/cancel preserve scroll position; delete
   confirms in place naming the item.
5. Every section/status/field in §4 shows its explainer where it appears;
   no status is colour-only; every number shows its basis.
6. Listen on fixed target-language words (for Dutch: *goed, toch, rood,
   hond*) plays the native recording with credits one tap away and no
   error; sentence Listen uses only a matched target-language device voice
   or refuses with instructions.
7. Speaking/listening cannot be logged before practice; logged minutes
   match the activity; dictation score basis is stated.
8. Data preservation across an edit: lessons, vocabulary, progress, and
   native recordings counts are identical before and after a UX-only
   change, and the lesson schedule timing is untouched.

## 10. Bounded main views — today in front, everything else archived

Added in v0.3.0 after the learner's complaint that all words showed
together. Paging an endless list is **not** a fix: "show 12 more / show
all" still makes the main view the whole bank. Every growing collection
follows the same shape:

- **Words default = today's work only**, bounded (state the cap, e.g.
  at most 8 cards): at-risk/overdue first, then due today, then words
  captured today/new, sorted explicitly (most overdue first, then
  language, then term). A plain line says "Showing X of Y due/at-risk/new
  today — the other Z words are in the archive below." Review rounds stay
  small (up to 6) and use the same order everywhere.
- **Archive = everything else** (not due today, already done/active, older
  days), collapsed by default, grouped by date and filterable by
  language + status, searchable across term/meaning/gloss/collocations/
  source/level band. Groups expand one at a time; search results are
  themselves bounded with a count, never "show all". No archive item is
  deleted, hidden from counts, or stripped of history.
- **Same rule everywhere**: lessons (today + a bounded unfinished set,
  older done in archive), corrections and practice logs (today bounded,
  previous days archived), pronunciation manifest and recording credits
  (collapsed/searchable, not a wall of entries; collapsing credits never
  changes recordings or protocol), error patterns (top few + searchable
  archive), level-audit item lists and topics covered (collapsed,
  grouped, searchable). If a list can grow daily, its default view has a
  stated cap.
- **Deep links open the archive when needed**: a count chip (passive/
  learning/active), a pattern, or a specific old word/lesson lands on that
  exact item — archive opened, its group expanded, card highlighted,
  produce/edit box reachable, with a way back. A link that dumps the
  learner at a tab top or into an unfiltered endless list is a defect.
- **Counts never lie by omission**: no silent server caps (e.g. newest
  200/300) behind "total", streak, minutes, or archive counts; if data is
  capped, the surface says so. Filtered counts say what they are filtered
  by; empty states distinguish "none yet", "none today", "none match this
  search/filter", and "archive empty".
- **Dates in the learner's timezone**, with year when not the current
  month; "today" boundaries, greeting, streak and done-today all use that
  timezone, not UTC or device defaults. Sorting is stated where it matters
  and identical between Today, review, and Words.

### Detail acceptance checklist (run every audit, phone width)

1. Bounded defaults: open each tab fresh — Words shows only today/due/
   at-risk/new within its cap; lessons, corrections, logs, manifest,
   credits, patterns, audit lists, topics are bounded or collapsed.
   No "show all" anywhere.
2. Archive: expand, search (including no-match), filter by language and
   status, expand one date group, collapse again; counts match the
   unfiltered totals; deep link to an archived item opens its group.
3. Every button/label/status explained in plain words at point of use;
   no jargon ("canonical state", "pipeline") without plain version; one
   obvious primary action per screen; chat-vs-space stated once, clearly.
4. Inline edit at the item (word/lesson/correction/log/profile field),
   focus lands in editor, cancel truly discards (reopening shows saved
   values), save returns focus/scroll to the item; delete confirms naming
   the item and its history; duplicate capture is detected or explained.
5. Forms validate visibly (empty, non-numeric/zero/negative minutes,
   dictation checked with no attempt, stale results cleared when input or
   language changes); logging only after real practice, minutes honest.
6. Mobile 320–390px: six tabs + due badge fit without overflow or
   truncation of the active label; long terms/titles wrap; touch targets
   and focus outlines visible; status never colour-only; icon-only
   buttons have text labels for screen readers.
7. Honest labels: level bands fit the track (no B2 chunks sold as C2, no
   A1 words sold as B1 steps), stale dates/copy/version numbers fixed,
   links checked, pronunciation protocol and native recordings untouched
   by UX-only changes.
8. Preservation: record counts before/after (lessons, vocab by status,
   logs, corrections, profile fields, pronunciation items) — identical
   for a UX-only change; schedule unchanged; verify with sandbox data,
   never by polluting the learner's records.
