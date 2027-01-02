# Conlang IME

[简体中文](README.md) | [正體中文](README.zh-TW.md) | **English** | [日本語](README.ja.md) | [한국어](README.ko.md) | [廣東話](README.yue.md)

> Standalone Android IME for conlangs · three built-in keyboards + unlimited custom languages · fully local dictionaries · works offline

Current version: **4.3.1 (versionCode 64)**

## Contents

0. [Quick start](#sec-0)
1. [What it is](#sec-1)
2. [Basic information](#sec-2)
3. [Feature highlights](#sec-3)
4. [Using the keyboards](#sec-4)
5. [Word mode and dictionaries](#sec-5)
6. [Candidate bar, Shift and gestures](#sec-6)
7. [Settings and customization](#sec-7)
8. [Data, permissions and privacy](#sec-8)
9. [Download and links](#sec-9)
10. [Version and build](#sec-10)
11. [Full documentation](#sec-11)
12. [Changelog](#sec-12)

<a id="sec-0"></a>

## 0. Quick start

1. **Install**: download the release package `zaoyu-v4.3.1.tar.gz`, unzip it and install `造语输入法-4.3.1.apk` (Android 7.0 or later is required; allow "install unknown apps" the first time).
2. **Enable**: Settings → Languages & input → Conlang IME → turn on **Enable**.
3. **Set as default**: Settings → Languages & input → Default keyboard → **Conlang IME**. You can also tap the **Language** key on the keyboard in any text field; long-press it to open the system input method picker.
4. **Open settings**: Settings → Languages & input → Conlang IME → Settings, or tap the app icon on the home screen. Since 4.0 you can also tap the round **settings button** at the far right of the candidate bar when there is no composing text. The bottom of the settings screen is a floating navigation island with five tabs: **Language / Dead keys / Numbers / Other / Reset**.
5. **First launch**: a fresh install first asks you to choose a keyboard template (Latin / Cyrillic / Greek / Arabic), then an input scheme (① character input ② code input). After these two steps the configuration is written locally and the keyboard is ready. Users upgrading from an older version do not see this screen; existing layouts and dictionaries are kept.

> Conlang IME is offline by default. It only connects to GitHub Releases and its mirror endpoints when you run a speed test or download a line in **Other → Update version**. Dictionaries, fonts, configuration and word frequency never leave your device.

<a id="sec-1"></a>

## 1. What it is

Conlang IME is an Android input method built for conlangs / constructed languages. It is not a re-skinned pinyin IME: the core idea is to let you turn your own letters, punctuation and symbols into keyboard keys, and switch between a conlang keyboard, a Chinese keyboard and an English keyboard inside one IME.

- **Conlang**: a fully customizable character keyboard — every key can output any Unicode character. Ideal for invented scripts, transcription schemes and special punctuation.
- **Chinese**: full pinyin or Xiaohe double pinyin, with a built-in local Chinese dictionary, for writing glosses for conlang words or everyday Chinese input.
- **English**: standard QWERTY for ASCII drafts, code, URLs and English text.

**Who it is for**: people designing their own language (script / phonetics / romanization), people who want a dedicated keyboard for a constructed language, people who need to write Chinese glosses offline, and anyone who wants one keyboard for conlang, Chinese and English at the same time.

<a id="sec-2"></a>

## 2. Basic information

| Item | Value |
|---|---|
| App name | 造语输入法 (Conlang IME) |
| Package | `com.conlang.ime` |
| Version | 4.3.1 (versionCode 64) |
| System requirements | Android 7.0+ (minSdk 24, targetSdk 34) |
| Architecture | Pure Java, no native libraries, works on arm / x86 alike |
| APK size | about 5.23 MiB (5,482,551 bytes) |
| Built-in dictionary | `assets/dict.txt`, about 11 MiB, 525,103 lines |
| Permissions | external storage read/write, `MANAGE_EXTERNAL_STORAGE` (external directory mode only), `INTERNET` (update check / download only), `REQUEST_INSTALL_PACKAGES` (installing downloaded updates) |
| Data directory | app-private directory, or the external `ConlangKey` directory |
| Diagnostic logs | crash stacks and startup traces in `/sdcard/zaoyu_trace.log` and `/sdcard/zaoyu_crash_log.txt` |
| Entry points | home screen icon, or Settings → Languages & input → Conlang IME → Settings |
| Signature | AOSP testkey (public test key) |

<a id="sec-3"></a>

## 3. Feature highlights

- **Three built-in languages, unlimited custom ones**: Conlang, Chinese and English are built in; add any number of your own language keyboards, reorder them or delete them.
- **Four starter templates**: Latin (QWERTY), Cyrillic (ЙЦУКЕН), Greek and Arabic — all with Shift case and common function keys. You can edit every key afterwards.
- **Full key editing**: normal character, shifted character, key type, function, width, letter variants (normal / shifted pairs), key face (display-only glyph or emoji) and a per-key Shift+char.
- **Dead keys (4.2, free right side since 4.3.0)**: a character that begins a rule is held until the rest of the rule arrives, then everything on the right of `=` is output — any number of characters, e.g. `s-=sh` and `ng=ŋg` (e.g. `´` + `a` → `á`, `´` + `ˇ` + `a` → `ǎ`). Rules are per-language schemes written as one `left=right` line each, with a default-off master switch, multiple schemes, JSON import / export and five interface languages.
- **Word mode**: typed letters are shown as underlined composing text in the text field, candidates come from your dictionary as prefix matches, and tapping a candidate replaces the composing text with the word. Shift maps to Capitalized / ALL CAPS, including single letters and words that are not in the dictionary (fixed in 4.1.7).
- **Code input mode**: for languages with an encoding system (e.g. hanzi-style codes or syllable codes). You type code letters and commit the mapped symbols, with the encoding table managed in settings.
- **Chinese input**: full pinyin and Xiaohe double pinyin with a local dictionary; pinyin, code and character languages share the same composing / candidate pipeline.
- **Candidate bar (4.0+)**: extra left/right padding, a chevron to expand all candidates into a 4-column panel, a round settings button when idle, and per-category symbol ordering.
- **Symbols & numbers page**: numbers, a customizable quick-symbol column, and a symbol library with 18 categories; long-press to remove or drag to reorder quick symbols.
- **Look and feel**: light / dark mode, a keyboard height slider, candidate Chinese text size, gloss spacing (including negative values), custom accent colour and custom fonts.
- **Six interface languages**: Simplified Chinese, Traditional Chinese, English, Japanese, Korean and Cantonese — fully offline translations built into the APK.
- **Import & export**: TXT dictionaries, encoding tables, CSV keyboard configurations and a Trime (同文) configuration package.
- **Built-in updater**: checks GitHub Releases, lists 6 download lines with latency tests, verifies the package name and version before handing the APK to the system installer.
- **Confirmation before deleting (4.2.5)**: every delete action now asks first, so a stray tap cannot wreck your layout. "Delete this key", "Delete this row" (in the key editor) and "Delete bottom row" (on the language screen) open a confirmation dialog that spells out what will go: which row and column, what glyph that key used to show, or that the whole bottom row disappears. Tap "Cancel" to back out, "Delete" to go ahead. The existing safety rules still apply — at least one key per row and at least one row per keyboard.
- **Offline illustrated guide (4.2.5)**: the "Other" tab now has a "Guide" section directly above "Word frequency statistics". Tap "View guide (HTML)" to open a full-screen page with a floating back arrow at the top-left and a floating refresh arrow at the top-right. It recreates the light-mode keyboard, candidate bar and settings buttons exactly as they look in the app, then explains what every single key and button does — including the key editor that pops up when you tap a key — across 11 sections and 72 entries.
- **Keyboard guard and diagnostics (4.2.6–4.2.9)**: keyboard creation, showing, drawing and touch are guarded — if anything fails the IME switches to a compact emergency keyboard instead of quitting. "Keyboard diagnostics" reports IME status, recent startup and crash records with copy / clear / switch buttons, and now lives in **Reset → Developer debug** behind an off-by-default switch.
- **History versions can be downloaded (4.3.1)**: in **Version history**, every version's detail dialog has **Download this version** next to **Back to list**. If GitHub has a package for that version it opens the same line picker, speed test, download and install flow as the updater; if not, a bottom toast says so. Release notes now follow your interface language.
- **Local-first and transparent**: everything is stored on device; the only network use is the updater.

<a id="sec-4"></a>

## 4. Using the keyboards

### Conlang keyboard

Every character key can output any Unicode character, so the keyboard is not limited to Latin letters: invented letters, IPA, mathematical symbols, punctuation and combining sequences all work.

- Tap a key → outputs its `normal` character.
- Shift active → outputs its `shifted` character.
- Long-press a key with letter variants → a variant strip appears above the key (the Shift preview bubble is kept above it); slide to pick a variant, or slide up into the bubble to output the shifted character.
- Long-press a key without variants → a preview of the shifted character appears; slide up and release to type it.
- If no shifted character is defined, it falls back to the normal character.

Shift has three states: tap once for one-shot Shift, double-tap to lock Shift, tap again to turn it off.

### Dead keys (4.2)

Set them up in **Settings → Dead keys** (the second tab, between Language and Numbers). Rules apply to the keyboard's current language only, and the switch is off by default — turn on **Enable dead keys** yourself.

- One rule per line, `left=right`: the left side is two or more characters, the right side is the full text to output — any number of characters since 4.3.0 (e.g. `´a=á`, `ˇc=č`, `´ˇa=ǎ`, `s-=sh`). Leading and trailing spaces on the right are trimmed, inner spaces are kept. `+`, spaces and tabs are ignored; lines starting with `#` or `//` are comments.
- A language can hold several schemes: set one as current, edit its name and rules, delete it, or import / export schemes as JSON (clipboard paste included). Every rule in a scheme card is shown as a chip — tap it to edit or delete just that rule.
- While typing, a character that begins some rule is held and highlighted. If the next characters complete a rule, the character on the right is output; if nothing matches, the held characters are committed as typed. Backspace and function keys cancel a pending sequence.
- The first time you open the tab in a language that has no scheme yet, a built-in sample scheme "示范" (one rule `a- → ā`) is added quietly once. Existing schemes are never overwritten, and the switch stays off by default.

### Chinese keyboard

Full pinyin (default) and Xiaohe double pinyin. Type pinyin letters, candidates appear in the bar with Chinese words; tap a candidate or press space / enter to commit the first one. Backspace deletes the composing letter by letter.

### English keyboard and symbols

Standard QWERTY with Shift, space, enter and a `123` numbers-and-symbols page. The page contains number keys, a customizable quick-symbol column and action keys (backspace, enter). Long-press a quick symbol to remove it, drag to reorder; the quick-symbol list is persisted.

The symbol library is grouped into 18 categories (Common, Chinese, English, superscript/subscript, URLs, math, vertical forms, enclosed numbers, arrows, Russian, Greek, IPA, kana, Latin, box drawing, Tibetan, phonetic extensions, special). You can reorder categories and symbols in **Settings → Numbers**; turn on **Sort symbols by frequency** to sort by usage count.

<a id="sec-5"></a>

## 5. Word mode and dictionaries

Word mode is the phrase input scheme of the Conlang keyboard:

- Turn it on with a function key (set a key's function to **Word mode switch**) or from Settings → **Word mode and Chinese gloss**.
- Typed letters are shown as underlined composing text; the candidate bar lists matching words from the dictionary. Tap a word or press space / enter to commit the first candidate. Backspace removes one letter; switching language or turning word mode off discards unfinished composing.
- Prefix matching is case-insensitive; candidate cells are capped at 128 dp wide and scroll horizontally when there are many candidates.
- **Shift case**: Shift before the first letter → capitalized word (`abc` → `Abc`); double-tap Shift → ALL CAPS (`abc` → `ABC`); no Shift → dictionary form. Word frequency is still recorded against the dictionary form. Since 4.1.7 the same rules apply to the composing preview and to commits without a matching candidate (single letters or words outside the dictionary).
- Word frequency makes frequently used words appear first; it is stored in `word_freq.txt` in the app-private directory.
- Word mode works for every character-input language, for pinyin (Chinese dictionary) and for code input (code table + conlang dictionary), all controlled by the same switch.

### Dictionary file format

The user dictionary is `conlang_dict.txt`, one entry per line:

```text
abc 吃饭
ghi   洗碗
asd
```

- `conlang word` + 1–5 spaces or tabs + Chinese gloss (the gloss is optional);
- lines starting with `#` are comments;
- an empty gloss shows `○` as a placeholder in candidates;
- tapping a candidate always commits the conlang word itself.

Since 3.2 you can import a TXT dictionary (up to 32 MiB), add entries in bulk in Settings and view or delete existing entries. The dictionary lives in the current data directory and moves with it when you switch storage mode.

### Code input mode

Code input is for languages that already have an encoding system: you type code letters on the keyboard and the corresponding symbols are committed. Each code-input language has its own table `codes_<language id>.txt` in the data directory:

```text
<code><1~5 spaces or tabs><output symbol>[<1~5 spaces or tabs><Chinese gloss>]
```

Example:

```text
wq    我    第一人称
ni    你
hm    们
```

Candidates show the output symbols with the gloss in small grey text above; word mode adds dictionary entries whose codes match what you typed, ranked exact word → exact character → word prefix → character prefix. One code may map to several symbols (duplicate codes): entries are keyed by code + output symbol, so importing `㇄㇃ や` and `㇄㇃ ゃ` together keeps both and shows both as candidates (4.1.8).

<a id="sec-6"></a>

## 6. Candidate bar, Shift and gestures

- **Composing display**: while you type, the composing text is shown at the left of the candidate bar; when idle, the bar shows the current language name (e.g. `造语·词` when word mode is on).
- **Candidate bar (4.0)**: candidates are drawn with 16 dp side padding, cells 46–128 dp wide, a gloss line in small grey text and a press highlight. When candidates overflow, a chevron on the right expands them into a 4-column panel with a vertical scroll, where you can also backspace, re-type or commit.
- **Settings button**: when there is no composing text (the bar shows the language name), a round gear button sits at the far right; tapping it opens Settings. If launching fails (for example because the ROM blocks background pop-ups), 4.1.7 falls back to the launcher intent and finally shows a toast with the reason instead of failing silently.
- **Gestures**: long-press for variants / Shift preview, slide up to type the shifted character, long-press Shift or double-tap Shift to lock, swipe left on the candidate strip to scroll candidates.
- **Space cursor pad (4.2)**: hold space for 400 ms and slide — left/right moves the cursor by character, up/down by line (12 dp threshold; one step per ~1/12 keyboard width or ~1/6 height).

<a id="sec-7"></a>

## 7. Settings and customization

The settings screen is organized into five pages on a floating navigation island:

- **Language**: languages and keyboards, current language name, keyboard templates, key editing with a live preview, input scheme (character / code), code table, conlang dictionary, word mode.
- **Dead keys**: master switch, scheme cards, rule chips, JSON import / export (off by default, applies to the current language).
- **Numbers**: number and symbol page, symbol library ordering, quick symbols.
- **Other**: font, display and gloss options, accent colour, CSV export/import, Trime export, update version, version information, GitHub button, data storage.
- **Reset**: reset keyboards or clear all configuration (with double confirmation); a "Developer debug" switch and an "Open debug panel" button sit at the very end since 4.2.9.

Also available:

- **Dark mode** for the whole UI (keyboards, candidate bar, dialogs, settings), default accent `#1B5E20` in dark mode and `#FF699F` in light mode, both customizable.
- **Keyboard height** slider, **candidate Chinese size** slider, **gloss spacing** slider from −40 dp to +40 dp.
- **Interface language**: switch between 简体中文, 正體中文, English, 日本語, 한국어 and 廣東話 from the 文/A button; the UI rebuilds immediately. No network is used for translations.

<a id="sec-8"></a>

## 8. Data, permissions and privacy

| Mode | Path | Notes |
|---|---|---|
| App-private | app `filesDir` | no storage permission needed, default |
| External | `/sdcard/ConlangKey` | accessible with any file manager |
| Diagnostic logs | `/sdcard/zaoyu_trace.log`, `/sdcard/zaoyu_crash_log.txt` | crash stacks and startup traces |

- Switching to the external directory requests storage permission and migrates existing files; on Android 11+ it uses `MANAGE_EXTERNAL_STORAGE`; if the external directory is not writable it falls back to the app-private directory.
- Settings include a built-in file browser for text files in the private directory.
- Configuration is stored as JSON in SharedPreferences, not in CSV.
- The diagnostic logs do not contain typed text, but they do contain device paths; delete them if you do not need them.
- **Network**: only the update checker and downloader use `INTERNET`. No analytics, no telemetry, no input data is collected or uploaded.

<a id="sec-9"></a>

## 9. Download and links

- GitHub repository: <https://github.com/Mhiro-try/ConlangIME>
- Releases: <https://github.com/Mhiro-try/ConlangIME/releases>
- Latest version (for the in-app updater): <https://github.com/Mhiro-try/ConlangIME/releases/latest/download/zaoyu-ime-latest.apk>
- Current release page: <https://github.com/Mhiro-try/ConlangIME/releases/tag/v4.3.1>
- Release package: `zaoyu-v4.3.1.tar.gz` at the repository root (contains this README and `造语输入法-4.3.1.apk`)
- Versioned APK: `zaoyu-ime-4.3.1.apk` in the v4.3.1 release; `zaoyu-ime-latest.apk` is the same file under the stable download name

Updating from any earlier version: the APK is signed with the same AOSP testkey, so it installs over the existing app and keeps your configuration and dictionaries.

<a id="sec-10"></a>

## 10. Version and build

- Package: `com.conlang.ime`
- Current release: 4.3.1 (versionCode 64)
- minSdk 24 / targetSdk 34
- Signature: AOSP testkey (public test key), APK Signature Scheme v2 + v3
- Built with apktool from the published APK (smali patches), zipaligned and re-signed with the original testkey

> The AOSP testkey is public. Anyone can re-sign an APK with the same package name; it is convenient for self-testing and distribution but offers no tamper protection. Replace it with your own key before publishing on an app store.

<a id="sec-11"></a>

## 11. Full documentation

This page is the localized overview. The complete documentation — architecture, lifecycle, keyboard model, code-input rules, Trime export, storage, compatibility, the full changelog from 1.0 to 4.3.1 (§16) and implementation notes for developers (§17) — is maintained in the Simplified Chinese README:

Recent versions are also summarized in [12. Changelog](#sec-12) below.

- [完整中文 README（含更新记录与实现细节）](README.md)
- [Changelog / 更新记录](README.md#sec-16)
- [Implementation notes / 实现细节](README.md#sec-17)

If a detail here differs from the Chinese README, the Chinese README and the in-app behaviour take precedence.

<a id="sec-12"></a>

## 12. Changelog

> Concise English notes for recent versions. The full history from 1.0 is in the [Simplified Chinese README](README.md#sec-16).

### 4.3.1 (versionCode 64)

- Version history: every version's detail dialog now has a "Download this version" button to the left of "Back to list". It first checks GitHub — if that version has a package, the same screen as "Update version" opens (pick a line, test speed, download, verify, install); if not, a black toast at the bottom of the screen says this version has no package yet. The button and the toast are translated into all six interface languages.
- Release notes follow your interface language: the points shown by "Update version", the notes in "Version information" and the changelog in "Version history" are read from the document for the current language. The English, Japanese, Korean, Traditional Chinese and Cantonese documents now cover every change since 4.2.6.
- The built-in version list now reaches 4.3.1: offline (or when GitHub cannot be reached) "Version history" still shows everything since 4.2.6, and "Version information" shows this version's notes instead of an old version's.
- Version 4.3.1 (versionCode 64).

### 4.3.0 (versionCode 63)

- Dead key rules no longer limit the right side to one character: as soon as the left side is complete, everything on the right is output (for example `s-=sh`, `ng=ŋg`). Leading and trailing spaces on the right are trimmed while inner spaces are kept; `+`, spaces and tabs on the left are still ignored.
- The dead key page text, editor subtitle, format hint and sample scheme (new `s-=sh`) were updated, together with all five language packs and the built-in guide.
- Version 4.3.0 (versionCode 63).

### 4.2.9 (versionCode 62)

- Keyboard diagnostics became a proper feature: a "Developer debug" section at the very end of the "Reset" tab with an "Enable developer debug" pill switch (off by default). Once it is on, an "Open debug panel" button appears below it and opens the diagnostics panel — IME status, recent startup and crash records, copy diagnostics, switch IME, clear records, system IME settings and a test field.
- The diagnostics panel left the "Other" tab and stays hidden while the switch is off.
- Version 4.2.9 (versionCode 62).

### 4.2.8 (versionCode 61)

- Fixed some nasty bugs, then beat up some whales.
- Fixed the most likely cause of the keyboard not appearing: some tablets and devices paired with a physical keyboard are treated by the system as having a hardware keyboard and block third-party IME views. The keyboard is now allowed to show whenever the system has selected this IME.
- Fixed the wrong status lines in "Keyboard diagnostics" (the system setting names were misread) and added three more startup clues: which app asked for input, whether the system really requested the keyboard, and whether the system ever blocked it.
- Version 4.2.8 (versionCode 61).

### 4.2.7 (versionCode 60)

- "Keyboard diagnostics" is more accurate: fixed a display bug that reported "not enabled" for an enabled IME; added the raw system values, the app's user profile (main / dual / work), every IME the system sees, and how many times the system asked the keyboard to show.
- Easier to use: a "Switch IME" button and a text field you can tap right there to test whether the keyboard appears.
- Version 4.2.7 (versionCode 60).

### 4.2.6 (versionCode 59)

- Fixed some nasty bugs, then beat up some whales.
- Fixed the keyboard not appearing after switching to this IME: keyboard creation, showing, drawing and touch are now guarded; if anything fails the IME no longer exits silently but switches to an emergency keyboard (Shift, backspace, space, enter, switch IME) and tells you why.
- New "Keyboard diagnostics" in the "Other" tab: whether this IME is enabled, which keyboard is default, the last startup record and crash record, with one-tap copy, clear or jump to system IME settings.
- Version 4.2.6 (versionCode 59).
