# Jhack Lingua Bridge

Offline-first English ⇄ Persian lookup for [Obsidian](https://obsidian.md) —
in Markdown, PDF, and EPUB — with a built-in Leitner spaced-repetition
system, cross-platform pronunciation, and no companion plugin required.

**Current version:** 3.6.5 · **Requires:** Obsidian 1.7.0+ · Works on desktop
and mobile (`isDesktopOnly: false`)

## Features

- **Real offline dictionary** — 107,900+ English words (definitions, part of
  speech, examples, synonyms) plus Persian translations for 84,000+ words,
  with 243 hand-curated entries that always take priority. Lookups work with
  zero internet connection, immediately after install.
- **Built-in Leitner SRS** — a native 7-box spaced-repetition engine. Add a
  word to your deck straight from the lookup, then review with
  Again / Hard / Good / Easy (keys `1`–`4`, `Space` to reveal, `P` to hear
  the word). Legacy `#flashcards` decks from the Spaced Repetition plugin can
  be imported in one step.
- **Pronunciation that just works** — three layers, tried in order:
  1. Your OS's Web Speech voices (best quality, when present)
  2. A complete speech engine bundled inside the plugin (meSpeak) — zero
     system dependencies, works even on a bare Linux install
  3. System `espeak-ng` as a last resort

  Settings → Pronunciation shows exactly which layer is active, and you can
  pick voice, accent, rate, and pitch.
- **Dashboard sidebar** — due-today count, total cards, study streak, a
  Leitner box-distribution chart, and recent lookups as clickable chips.
- **Lookup from anywhere** — Markdown selection, PDF/EPUB clipboard, or the
  command palette; with similar-word suggestions and word highlighting.
- **Optional online fallback** (off by default) — dictionaryapi.dev for
  definitions and MyMemory for translation, plus Google Translate integration,
  for words missing from the offline indexes.
- **Deck export/import as JSON**, a reset button, and 5 accent color themes.

## Installation

1. Copy the entire `jhack-lingua-bridge` folder into `.obsidian/plugins/` in
   your vault.
2. Enable **Jhack Lingua Bridge** in Settings → Community plugins.
3. That's it — the dictionary, pronunciation, and Leitner system work
   immediately with zero setup.

### Optional: an even bigger dictionary

The bundled dictionary needs no setup. If you want the Open English WordNet
2025+ dataset layered on top for richer academic definitions, run:

```bash
chmod +x install-offline-databases.sh
./install-offline-databases.sh
```

This only touches dictionary data; everything else already works fully
offline without it.

## Commands

| Command | Description |
|---|---|
| Lookup selection or clipboard | Looks up the current selection, or the clipboard if nothing is selected |
| Lookup Markdown selection | Looks up the current editor selection |
| Lookup PDF/EPUB clipboard selection | Looks up what you just copied from a PDF/EPUB |
| Start Leitner review session | Opens the review flow for all due cards |
| Open Jhack Lingua dashboard | Opens the sidebar dashboard |
| Import legacy Spaced Repetition deck | One-time migration from `#flashcards` notes |

## Project structure

```text
main.js                       # The plugin
styles.css                    # Plugin styles
manifest.json                 # Obsidian plugin manifest
versions.json                 # Version compatibility map
data/offline-dictionary.json   # 107,900+ word offline English dictionary
data/persian-index.json        # Hand-curated English → Persian entries
engine/mespeak/               # Bundled offline speech engine
build_indexes.py              # Dictionary index builder
install-offline-databases.sh  # Optional Open English WordNet expansion
CREDITS.md                    # Data sources and third-party licenses
```

## Data & privacy

Everything — your deck, settings, and lookup history — is stored locally in
the plugin's own data file inside your vault. Pronunciation runs on your
device. Nothing is sent anywhere unless you explicitly enable **Online
fallback** in settings.

## Credits

Dictionary data, the bundled speech engine, and the optional online services
are credited in [CREDITS.md](CREDITS.md), including the Wordset Dictionary,
the English–Persian dictionary dataset, meSpeak/eSpeak (GPL), and Open English
WordNet (CC BY 4.0).

## Contributing

Issues and pull requests are welcome — especially corrections or additions to
the hand-curated Persian entries in `data/persian-index.json`.

## خلاصه فارسی

پلاگین اوبسیدین برای جست‌وجوی آفلاین انگلیسی ⇄ فارسی در متن‌های Markdown و
فایل‌های PDF و EPUB، با دیکشنری آفلاین بیش از ۱۰۷ هزار واژه، ترجمه فارسی
بیش از ۸۴ هزار واژه، سیستم تکرار فاصله‌دار لایتنر داخلی و تلفظ بدون نیاز به
نصب هیچ برنامه اضافه‌ای. کافی است پوشه پلاگین را در
`.obsidian/plugins/` ولت خود کپی و آن را از تنظیمات فعال کنید.

## License

[GNU General Public License v2.0](LICENSE) — bundled third-party components keep their own licenses; see
[CREDITS.md](CREDITS.md).
