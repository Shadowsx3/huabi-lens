# Huabi Lens 4.6.0 release notes

Date: 2026-12-28. Package `com.huabi.lens`, versionName `4.6.0-huabi.1`, versionCode 32.

Huabi Lens began as a fork of PlayTranslate by dominostars. Thank you to dominostars and the PlayTranslate community for the foundation.

## Highlights since 4.5.1

### FSRS-7 review scheduling in Rust
- The local Review deck now uses **FSRS-7** (34-parameter dual-stability model with fractional-day intervals) for scheduling.
- The scheduler and **weight optimizer** run in the native Rust `huabi-core` library, using the official optimized FSRS-7 weights as the starting set. There is no JVM fallback engine.
- Scheduling settings include FSRS-7 on/off, target recall (80%, 85%, 90%, 95%), optional interval fuzz, next-interval hints on the grade buttons, and "Optimize weights" fitted from your local review history. Insufficient history is reported explicitly.
- Existing SM-2-style cards are migrated on first review from their current interval, and review log history is included in local backups.

### Deck Studio, cloze cards and editing
- Multiple named decks per language: create, rename, duplicate, delete and undo, with due and total counts.
- Searchable and filterable card browser: select, bulk delete, suspend, resume, move deck and add tags, with an undo banner.
- Full card editor: word, reading, meaning, context sentence, deck, tags, suspend/remove, and Anki send.
- **Cloze cards** with Anki-compatible `{{c1::answer}}` / `{{c1::answer::hint}}` syntax, live front/back previews, target wrapping, cloze review sessions and cloze quiz questions.

### Anki deck export (`.apkg`)
- Export review cards and saved words as a real Anki package: schema-11 `collection.anki2`, deck and note type definitions, notes, cards, scheduling state, tags and media support.
- Review cards export as a true **Cloze** note type when needed, with one Anki card per cloze deletion.
- Named review decks are preserved in the package, with stable deterministic GUIDs so re-importing updates notes instead of duplicating them.
- Export options include source filters, language filter, due/all cards, suspended cards, schedule preservation, reverse cards and a live sample-card preview.
- Save through the Android file picker, share, or open directly into your flashcard app. File names are generated cleanly from the deck name and date.

### Save and share images and phone-generated audio
- Save images to `Pictures/Huabi Lens`, synthesized speech audio to `Music/Huabi Lens`, and documents to `Download/Huabi Lens`, without storage permissions on Android 10+.
- Save image, save audio and share actions are available in capture results, word detail, Reader (page images, sentence and word audio), Daily News (sentence/article audio, article image) and the emulator (screenshots and captured-sentence audio).

### Thai support
- Thai news feed (BBC News ไทย) with CEFR levels, Thai sentence splitting, vocabulary analysis, per-sentence Hear/Translate/Save controls and Thai typography.
- Thai OCR normalization, word segmentation (TCC, maximal matching, PyThaiNLP-aligned newmm behavior), dictionary lookup routing, Thai TTS locale (`th-TH`), Thai font slot, and full Thai UI localization.
- **70-point Thai grammar guide** (A1 to B2) with examples and romanization, matched in text by a native Rust analyzer.

### Rust parsing engine
- **Sentence boundaries** for Japanese, Chinese, Korean, Thai and English now run in native Rust for Reader, News, OCR and emulator surfaces, using UTF-16 offsets.
- **Thai grammar parsing** moved fully to Rust (tokenizer, lexicon, rules and validators), about 2.9× faster on host JVM benchmarks with zero output differences against the previous Kotlin matcher.
- **Chinese grammar parsing** moved fully to Rust with compile-once rules and context predicates, about 6.4× faster end to end with byte-identical results across more than 105,000 inputs.
- **Japanese grammar matching** stays on the native Rust matcher, with expanded polite/negative/conditional variants and a synchronized reference test oracle.
- **Korean lookup and romanization** in Rust were corrected for irregular verbs, formal endings, particles, 의 readings and ㄴ-addition.

### Grammar, conjugation and language audit fixes
- **Japanese:** fixed `〜らしい`, `〜ば`, `〜ている`, `〜てみたい`, `〜たことがない` and `ことにする/なる` matching; fixed conjugation chains for negatives, copula forms, 来る readings, いい + そう and auxiliaries; added missing deinflection for `ないで`, `なくって`, `てみる/てある/てくれる/てやる` and other te-auxiliaries plus `なさい → なさる`.
- **Korean:** stopped noun/interjection forms being rewritten as fake verbs and fixed 듣다/들다 and 드세다/드시다 disambiguation; improved grammar guide search and added three core entries (62 total).
- **Chinese:** fixed roughly 30 grammar entries and shared guards so every one of the 81 points matches its own examples; fixed Traditional Chinese segmentation and pinyin (銀行, 教書, 因為, 行當, 百發百中, 覺得, 們, 子).
- **Thai:** fixed polite/imperative finality guards, `ไม่ต้อง`, `เลย`, `หลัง`, classifier digits and grouped numbers, newline isolation, lexicon boundary matching and Thai repetition-mark news splitting.
- **Sentence detection:** fixed quote attribution, nested quotes, full-width decimals, URL/email queries, abbreviations, Thai section marks and Korean unspaced periods across Japanese, Korean, Chinese and Thai.

### News and study polish
- News home, reader and offline flows fixed: wrapping sentence chips, stale translation/cache state, offline download counts, custom feed removal filters, English custom feed CEFR levels, and Thai typography.
- Review sessions show streak/today stats, recalled percentage and grade pills, with optimistic save guards and a shared error message if grading fails.
- Reader tips card, Thai starter story, shared sentence translation cache, OCR box toggle and localized book insights.
- Emulator controller remapping, session recap, dialogue log export and Thai lookup support.

### Credits
- The app's Thanks & credits page and the landing page now credit **PlayTranslate** by dominostars as the project Huabi Lens began as a fork of.

## Validation
- Full JVM/Robolectric unit test suite passed, including new FSRS-7, Anki export, media saving, Thai grammar/native, Chinese grammar/native, Japanese deinflection and sentence detection tests.
- Rust `huabi-core` test suite passed (122 tests).
- Debug and release builds compiled for `arm64-v8a` and `armeabi-v7a`; the release was installed and smoke-tested on an ARM64 emulator covering Review/FSRS-7, cloze review and quiz, deck studio, Anki `.apkg` export, reading, Thai and Spanish layouts, Thai News and media saving.

## Notes
- No games, ROMs, BIOS, firmware or console keys are bundled.
- Releases are signed with the standard Android debug keystore and are intended for sideloading and self-distribution, not store publishing.
