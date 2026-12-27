# Huabi Lens 4.5.1 release notes

Date: 2026-12-27. Package `com.huabi.lens`, versionName `4.5.1-huabi.1`, versionCode 31.

## Fixes and improvements since 4.5.0

### Sentence reading and translation across the app
- **Quote-aware sentence splitting everywhere**: emulator, Reader/manga OCR, capture/drag lookup, long-press sentence translation, text/EPUB reader, News and sentence-editor suggestions now share one boundary scanner. Embedded quoted clauses such as `「カーニバルのようせいがきた！」といって…` stay one long sentence instead of cutting at the quoted exclamation mark; adjacent quoted lines still split normally.
- **Better English/Korean/Japanese sentence boundaries**: ellipses, decimals, domains, titles, abbreviations, initials and sentence-ending quotes are handled consistently across CJK and spaced languages.
- **Degenerate translation guard extended to all translation surfaces**: looping/repeated-kana NMT output and blank failures are rejected across capture overlay, live translation, camera, image import, Process Text, drag/sentence tools, Reader and the emulator, falling back to the next translator or showing a clean retry state instead of garbage.
- **Checked short-line glosses app-wide**: short standalone words and menu lines use the installed dictionary gloss on offline sessions across capture, live modes, Reader and emulator, with verified prompt overrides.

### Shared OCR cleanup
- The emulator's conservative OCR repairs moved into the shared OCR normalizer so capture overlay, live translation, camera/import, Reader/manga OCR and accessibility get them too: cursor misreads (`D`, kana prefixes, arrows before known words), dakuten/common-word repairs (`おとこのこ`, `おんなのこ`, `おなまえをどうぞ`, `ホームページごっこ`) and solid-bullet edge trimming.

### Emulator, Reader and word pages
- **Sentence editor shared across modes**: emulator, Reader lookup cards and capture editing now use the same sentence editor with one-tap nearby-line suggestions, full context, reset, validation and dynamic retranslation. It is reachable from every emulator tab and from both Reader Vocabulary/Sentence tabs.
- **Selected sentence glow and scoped grammar**: selected sentence boxes glow in a distinct color on the game display; grammar notes are scoped to the selected sentence or word's sentence and loaded on demand.
- **Compact “Words” and “Other matches” cards** on word detail: word/readings/actions, conjugation line and a short gloss preview only; no embedded kanji breakdown or full conjugation card inside list cells.
- **Per-language custom fonts** remain optional on top of system fonts; no bundled Japanese/Chinese fonts are forced.

### Online translation defaults and offline fallback
- Lingva is enabled by default for fresh installs; other online providers and online voices remain opt-in.
- When the device has no internet, online tiers are skipped cleanly for that session and offline translators serve instead, with no failed requests or cooldown penalties. Lingva resumes automatically when connectivity returns.
- Updated tour, settings and README copy to match the new default behavior.

## Validation
- Targeted JVM/Robolectric suites passed for OCR normalization, quote-aware splitting, translation registry/group translator, short-line translation, sentence suggestions, Reader OCR layout, emulator analyzer/UI logic and OnlineServiceStore defaults.
- Debug and release builds compiled; debug build visually checked on `emulator-5560` for whole-sentence Reader OCR, compact Other matches cards, and Lingva enabled by default.

## Notes
- No games, ROMs, BIOS, firmware or console keys are bundled.
- Releases are signed with the standard Android debug keystore and are intended for sideloading and self-distribution, not store publishing.
