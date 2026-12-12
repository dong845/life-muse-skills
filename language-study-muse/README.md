# language-study-muse — an expert language tutor skill for Muse

Version 0.3.0, Muse-native, Markdown/YAML only (no executable scripts).
A general language-study skill for any learner and any target language,
built from a language-teaching expert's perspective and designed around the
learner's basic info: mother tongue, target language and variety, level per
skill, goals and contexts, pain points, schedule, preferences, and device
voices.

## What it does

- **Profile-first intake & honest diagnostic** — per-skill level estimates
  with evidence (CEFR or the language's own framework), never invented exam
  scores. The learner's pain point becomes a named mechanism, not decoration.
- **Curriculum by level and goal** — survival to routine, independence,
  precision and register; tracks per target language sharing one agreed
  daily budget.
- **Short daily lessons** — due production review first, one theme per track,
  skill rotation across listening/speaking/reading/writing/pronunciation,
  ending in a "use it today" production task corrected in chat.
- **Passive-to-active vocabulary** — capture words where they were met,
  collocations and examples in the learner's contexts, spaced review that
  requires production, activation only on evidence, vanishing-risk warnings.
- **Correction that teaches** — natural version, pattern, L1-transfer trap,
  fresh production chance, pattern tracking that feeds future lessons.
- **Assessment with evidence** — milestones as concrete abilities, plain
  counts with sample sizes, periodic re-diagnosis.
- **Space UX requirements** (`references/space-ux.md`, new in v0.2.0, bounded views in v0.3.0,
  applying the Travel Agent v0.3.0 lessons) — today's agreed minutes as one
  clear flow (due review first, bonus labelled bonus), capture → produce →
  active without dead ends, review grading gated on a production attempt,
  inline editing at the item, confirm-in-place deletes, dashboard
  next-actions deep-linking to exact items, plain-language explainers for
  every status, honest logging (minutes actually spent, log only after
  practice), mobile-first, pronunciation credits one tap from Listen.

## The key point: correct pronunciation, for any language

Audio presented as correct must be a native-speaker recording of the target
variety from an authoritative open source (Wikimedia Commons / Wiktionary
and equivalents), with a learner-inspectable provenance manifest per item:
text, IPA, source, speaker, licence, variety, verified date and method.
Device TTS reads target text only with an explicitly matched
target-language voice after voices load — never another language's voice.
Synthetic or non-native voices are never presented as correct, acoustic
measurements are not verification, and where no verified audio exists the
honest label or silence wins. The protocol, including the Dutch g/ch case
study that produced it, is in `references/pronunciation-protocol.md`.

## Muse-native

The Language Study space is canonical state (profile, lessons, vocabulary,
corrections, error patterns, milestones, pronunciation manifest); chat is
the classroom. Scheduled lessons and reminders only as the learner agreed.
Voice notes for speaking practice where available, tappable options for
bounded choices, memory for durable learner facts, independent reviewer
agents for curricula and pronunciation audits.

## Install in Muse

Copy this folder to `~/workspace/custom-skills/language-study-muse/`,
keeping `SKILL.md` and `skill.yaml` together. It works best with a Language
Study space for state; without one, say so and work from memory and the goal
instead of inventing space state.

## Honest limits

- Muse cannot hear audio in its build environment; pronunciation verification
  rests on native-source provenance, and the learner's ear is the final check.
- Diagnosis from chat is an estimate, labelled with evidence and revisited.
- Markdown gates are checklists and independent review, not mechanical
  enforcement: a defect should be caught, it is not mechanically blocked.
- v0.3.0 adds bounded main views (today/due/at-risk/new only, collapsed searchable archive) and a detail acceptance checklist after the learner found all words shown together. It generalises a system proven with one learner (Mandarin L1,
  English C1–C2, Dutch A2) and has not yet run end-to-end for other
  language pairs; the space-UX requirements are written from that learner's
  space audit and should be re-checked against the next learner's surface.
