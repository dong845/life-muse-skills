# Pronunciation correctness protocol — for any language

The key point of this skill. Pronunciation audio is teaching material: a
learner will imitate it, internalise it, and reproduce it in real
conversations. Wrong audio does not merely fail to help; it actively teaches
a wrong sound that later has to be unlearned. The standard is therefore:
**correct, sourced, or silent.**

## Why this protocol exists — a case study

In December 2026 a Dutch learner (Mandarin L1, Dutch A2) reported that
*goed* and *toch* sounded wrong, that the Dutch **g** was pronounced like an
English **h**, and then that *rood* and *hond* were wrong too — after a
claimed "comprehensive check". The check had generated recordings with
non-Dutch-accented synthetic voices (the speech catalog had no Dutch voice at
all) and "verified" them with acoustic measurements. Every layer of that was
wrong:

- Netherlands Dutch **g/ch** is a velar fricative /ɣ/ ~ /x/ — back-of-tongue
  friction in the throat. English **h** /h/ has no tongue friction; English
  hard **g** /ɡ/ is a stop. Neither is Dutch g. *goed* is /ɣut/, *toch*
  /tɔx/, *dag* /dɑx/ (note final devoicing: written d, spoken t).
- A synthetic voice with the wrong accent cannot be fixed by measuring it.
  Frication energy and vowel formants describe a sound; they do not certify
  that a native speaker would recognise it as the word.
- The fix that worked: genuine native-speaker recordings from Wikimedia
  Commons / Dutch Wiktionary, each file checked against its source page and
  Wiktionary's use of it, with speaker and licence credits visible to the
  learner. The learner then confirmed *rood* and *hond* sounded right.

Generalise that lesson to every language, every time.

## The rules

### 1. Native recordings first, with provenance

- For fixed content (word lists, sounds guides, minimal pairs, lesson
  answers), prefer native-speaker recordings of the target variety from
  authoritative open sources: Wikimedia Commons / Wiktionary pronunciation
  files, Lingua Libre, language-specific open corpora, or the learner's own
  recordings of a teacher/partner where consent is clear.
- Verify each file item by item: the source page names the exact word/text,
  the language and variety, and ideally the speaker; a dictionary (Wiktionary
  or equivalent) actually uses the file for that entry. A filename alone is
  not verification.
- Respect licences: record the licence per item, show attribution where the
  licence requires it, and never bundle audio whose licence forbids it.
- Match variety to the learner's target: Netherlands Dutch vs Flemish,
  Castilian vs Latin American Spanish, General American vs Received
  Pronunciation, simplified vs traditional contexts for Mandarin audio, and
  so on. Label the variety beside the audio.

### 2. The pronunciation manifest

Every Listen item in a space or lesson set is listed in a manifest the
learner can inspect. Per item:

| Field | Content |
|---|---|
| text | exact word/sentence as displayed, including articles/particles |
| ipa | transcription with stress, checked against a dictionary source |
| audio_source | native recording (source + file) / device TTS / none |
| speaker | named speaker where the source names one; "not named" otherwise |
| licence | licence of the recording, with attribution text if required |
| variety | target variety the recording represents |
| verified | date and method (source-page check, dictionary cross-check) |
| status | verified native / device-voice only / no verified audio |

See `assets/pronunciation-manifest.example.yaml`. A runtime self-check should
confirm every Listen control resolves to its own manifest entry and file —
no shared, swapped, or missing files — and surface failures visibly.

### 3. Device TTS: matched voice or refusal

- Dynamic text (captured words, generated sentences, dictation) may be read
  by device text-to-speech only with an explicitly selected voice whose
  language matches the target language and, where possible, variety
  (e.g. `nl-NL`, not merely "a voice that exists").
- Wait for the voice list to load (`voiceschanged` or equivalent) before
  concluding no voice exists; reading the list too early was a real bug that
  made an English voice read Dutch.
- Never let another language's voice read target text, and never strip
  articles, particles, or tone marks to make TTS "work".
- If no matching voice is installed, refuse to speak, explain why, and tell
  the learner how to add the voice on their device. Offer IPA and a native
  recording of a similar item instead.

### 4. Synthetic voices are not correctness

- Never present synthetic, non-native-accented, or "close enough" voices as
  correct pronunciation. If a speech catalog has no voice for the language,
  that is a limitation to state, not a gap to disguise.
- Acoustic heuristics (frication, formants, duration, ASR round-trips) may
  catch gross errors but are never verification of correctness. Do not write
  "verified" on the basis of measurements alone.
- Muse cannot hear audio in its build environment. Provenance is the
  verification; the learner's ear — and, where available, a native speaker
  they know — is the final check. Ask for that check explicitly after any
  pronunciation fix, naming the exact words to retest.

### 5. IPA discipline

- Check IPA against dictionary sources for every item, including stress,
  vowel length, tone (Mandarin, Vietnamese, Thai…), nasalisation, liaison
  and neutralisation rules (Dutch/German final devoicing, French liaison,
  English weak forms).
- Teach the sound, not just the symbol: articulation in plain language,
  contrast with the learner's L1 nearest sound, and a bridge where one
  honestly exists. Example: Mandarin **h** (喝 *hē*, /x/-like throat
  friction) is a far better starting point for Dutch g than English h —
  with the caveat that Dutch g is often voiced /ɣ/ and stronger.
- Minimal pairs and mouth-position cues beat respellings in the learner's
  L1 orthography, which smuggle in wrong sounds. Use respelling only as a
  labelled approximation, never as the record.

### 6. Comprehensive audit procedure

When pronunciation is questioned — or before first shipping any audio set:

1. List every Listen item (words, examples, dictation, lesson answers,
   sounds guides). No sampling; the learner will find the one you skipped.
2. For each item, confirm manifest entry, source page, speaker, licence,
   variety, and IPA against a dictionary.
3. Replace anything synthetic, mis-mapped, wrong-variety, or unverifiable
   with a native recording; if none exists, downgrade to device-voice-only
   labelling or remove audio with an honest "no verified audio" note.
4. Verify playback in the real surface (not only a test harness): bundled
   audio must load through the host shell, play within the tap gesture, and
   fail visibly rather than silently.
5. Report per item what was wrong, what changed, and what could not be
   verified. Ask the learner to retest named words. Their confirmation —
   not the audit — closes the issue.

### 7. Teaching pronunciation, once audio is trustworthy

- Perception before production: can the learner hear the contrast
  (minimal-pair listening) before being asked to say it?
- One contrast at a time, in words the learner already knows, then in
  phrases, then in free speech. Shadowing native recordings at natural
  speed, then slowed where the source allows.
- Record-and-compare where the device allows; the learner's own ear against
  the native model is the feedback loop Muse cannot provide directly.
- Prioritise intelligibility and the contrasts that change meaning in the
  target language over accent elimination, unless the learner's goal says
  otherwise.
