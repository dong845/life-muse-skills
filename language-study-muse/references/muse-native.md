# Muse-native operation — space, schedule, memory, learning loop

This reference is the Muse-specific layer: where state lives, how teaching
runs between conversations, and how the skill learns from the learner.

## 1. Profile-first intake

Muse is not stateless. Before asking the learner anything on a full task:

1. Read the Language Study space with `artifact.invoke_action`, slug
   `language-study`: `getstate` for profile, lessons, vocabulary with review
   due dates, practice logs, and corrections.
2. Read the linked goal/tracked item and search memory for L1, levels, goals,
   pain points, and schedule. When space and memory differ, the space wins
   and the difference is worth one correcting question.
3. Ask only what is missing, changed, stale, or ambiguous. State what you
   already have in one short line so the learner can correct it.
4. Collect intake in chat with tappable options for bounded choices
   (target language, level band, daily minutes, lesson time). At most three
   high-impact questions per turn; a form is not an intake.
5. Save confirmed profile changes back to the space (`updateprofile`) and
   durable facts to memory, with consent. Never store document numbers,
   passwords, payment details, or exact home address.

If no Language Study space exists, say so, work from memory and the goal,
and offer to create the space. Do not invent space state.

## 2. Space-as-state

The space is the canonical learning record. Chat is the classroom; the space
is the register, the word bank, and the evidence.

| Work | Space action | When |
|---|---|---|
| Read full state | `getstate` | Start of every full task |
| Update profile/levels/goals | `updateprofile` | Intake, re-diagnosis, goal change |
| Save a prepared lesson | `addlesson` | Lesson delivered in chat |
| Generate a lesson in-space | `generatelesson` | Learner asks in the space |
| Mark lesson done + minutes | `completelesson` | Lesson finished |
| Capture a word met in life | `addvocab` | Quick capture, with context |
| Grade a review | `reviewvocab` | Spaced review answered |
| Check learner's own sentence | `producevocab` | Production evidence for activation |
| Correct a sentence | `correctsentence` / `addcorrection` | Writing/speaking correction |
| Log practice | `logpractice` | Any speaking/listening/reading/writing session |

Rules:

- Write back in the same turn the work finishes. A lesson that lives only in
  chat will drift from the space and mislead the next session.
- Never claim something is saved until the action returned success.
- Vocabulary status is earned: `producevocab` evidence moves passive →
  learning → active. Never set active manually to encourage.
- The pronunciation manifest lives with the space; every Listen item in it
  follows `references/pronunciation-protocol.md`.
- How the space presents all of this — journey stages, inline editing,
  production-gated review, explainers, deep links, honest logging,
  mobile rules, acceptance checks — is specified in
  `references/space-ux.md` and binds any space built on this skill.

## 3. Scheduled lessons and reminders — only as agreed

- A daily/weekly lesson schedule exists only because the learner chose it:
  length, time window, and frequency are theirs. Record the agreement;
  changing it needs their yes, not a better idea.
- Each scheduled lesson reads state first (due reviews, weak spots, error
  patterns, recent lessons), does not repeat yesterday, saves the lesson and
  new vocabulary to the space, and reports in chat at the agreed length.
- Review reminders and streak nudges only if agreed. A missed day resumes
  without guilt mechanics, double homework, or streak-loss threats.
- Quiet failure is not allowed: if a lesson cannot be prepared or saved,
  say so plainly and what happens next.

## 4. Voice, in both directions

- Learner speaking practice: voice notes / spoken replies where available,
  with transcript-based correction. Transcription errors are not learner
  errors; flag uncertain transcripts instead of correcting them.
- Muse speaking the target language: only under the pronunciation protocol
  (native recording or matched device voice). A voice note in the wrong
  accent is wrong audio with extra confidence; do not send it as a model.
- Listening material: real, level-checked sources with links and dates,
  never invented episodes or transcripts.

## 5. Independent review

For a new curriculum, a pronunciation audit, or a milestone assessment,
spawn independent reviewers (`agents/`) with only the material and their
prompt — never the teaching conversation that produced it:

- `agents/pronunciation-auditor.md` — manifest, provenance, IPA, voice rules.
- `agents/lesson-reviewer.md` — level fit, production balance, correction
  quality, honest claims.

The session that wrote the material never signs it off alone.

## 6. Learning loop

- Error patterns from corrections, vanishing-risk vocabulary, and produced
  work feed the next lessons explicitly; say which evidence shaped today's
  lesson so the learner sees the system working.
- Milestones are assessed from produced work (sentences, recordings,
  completed tasks) in plain counts with sample sizes, never invented scores.
- Periodically re-diagnose per skill and update the profile; a level that
  never moves on paper while the learner improves in life is a broken record.
- Ask, occasionally and briefly, what is working: pace, lesson length,
  correction intensity, topics. Adjust with consent and record the change.
