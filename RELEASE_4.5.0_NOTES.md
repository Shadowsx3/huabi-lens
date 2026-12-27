# Huabi Lens 4.5.0 release notes

Date: 2026-12-27. Package `com.huabi.lens`, versionName `4.5.0-huabi.1`, versionCode 30.
APK asset: `Huabi-Lens-release.apk` (297320449 bytes, sha256 `1201a1dab8813517931cf94c876a02638311a11a66895c6b4e4c478897d6aa4a`).

## Highlights since 4.4.0

### Fonts and appearance
- **Normal system fonts by default**: the app no longer forces the bundled Japanese and Chinese faces over the interface. UI and content use the device system font unless a custom font is imported.
- **Import your own font per language**: Appearance now has a Fonts section with separate slots for English, Spanish, Japanese, Simplified Chinese, Traditional Chinese and Korean. Each slot accepts a `.ttf`, `.otf` or `.ttc` file, validates it, can be replaced or removed, and falls back to the system font when empty.

### Emulator lookup and reading
- **Smarter Japanese OCR cleanup**:
  - Decorative bubble borders and top/bottom frame fragments are filtered using confidence, text-pattern and geometry checks before rows are assembled.
  - Small edge fragments that are only kana/kanji are dropped, while real labels with digits, Latin text or punctuation survive.
  - Menu cursors misread as `》`, `▶`, `D`, `レ`, `ト` or stray kana are stripped cleanly.
  - Common pixel-font slips such as `おとこのこ`, `おんなのこ`, `おなまえをどうぞ`, `ホームページごっこ` are repaired.
- **Sentence-level translation tab**:
  - The Sentence tab translates only the active sentence and lets you step through sentences with Previous/Next controls.
  - Wrapped dialogue lines stay together; stacked menu choices stay separate.
  - Tapping any word focuses its sentence; word chips are scoped to that sentence.
  - Short standalone menu/dialogue words use the installed dictionary gloss, with verified fallbacks for common prompts.
  - Degenerate model output is rejected instead of shown as a mistranslation.
- **Verified with real game screens** on the test device: Sakura Momoko no UkiUki Carnival, Gyakuten Saiban and Bokujou Monogatari title, dialogue, date/time and name-entry screens.

### Game study loop
- **Compact context gloss**: lookup cards show a one-line meaning for the word in context plus JLPT, common, star and frequency chips where data exists.
- **Game sessions and recap**: lookups and captures create persistent sessions. Word log shows the last session; Open recap shows duration, captures, unique words, total lookups and one-tap Learning/Known/Ignore grading.
- **Recommended models**: Translation services and OCR models screens now suggest suitable offline models for the current pair and device RAM, with safe install/use actions and RAM/download cautions.

### Emulator controls and reader polish
- Single-column quick controls with larger D-pad and face buttons; Look up sits between START and SELECT on shoulderless systems.
- Manga/image reader compact top and bottom chrome; tabbed manga lookup with Adjust sentence editor and retranslation.
- Chinese news uses HSK levels with separate Chinese feeds; Japanese, Chinese and Korean reading defaults stay separated.

## Validation

- Targeted JVM/Robolectric suites passed for OCR cleanup and sentence splitting, font slot mapping, context gloss, model advisor, session book/store, recap model, Magnifier lens regressions, translation services and companion digest.
- Release build: `:app:assembleRelease` with R8 and catalog URL verification.
- Release APK smoke-tested locally after install; debug build visually checked on `emulator-5560` for Home, Appearance Fonts, Translation services recommendations, OCR model recommendations, Word log and Session recap.

## Notes

- No games, ROMs, BIOS, firmware or console keys are bundled.
- Releases are signed with the standard Android debug keystore and are intended for sideloading and self-distribution, not store publishing.
