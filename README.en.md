[中文](README.md) · [Download fonts](https://github.com/PBlossom-Labs/PBJournal/releases/latest/download/PBJournal.zip) · [Web use](#web-use) · [License](#license)

![PBJournal Han and Latin specimen. One moon over a thousand miles of river.](images/river.png)

# PBJournal

Two handwritten typefaces for reading and writing in Chinese and English.

The first line of [Before the Answer Comes](https://about.pblossom.art/journal/PBJ-RIVER/en.html) follows a boat across a river. On the bank, everyone is waiting for someone or something different. We wanted the words to feel as personal as a letter, even after a page or two of reading.

| Family | Coverage | Files |
| --- | --- | --- |
| **PBJournal Han** | All 8,105 characters in China’s Table of General Standard Chinese Characters, plus Chinese punctuation | [Desktop TTF](fonts/PBJournalHan-Regular.ttf) · [Web WOFF2](fonts/PBJournalHan-Regular.woff2) |
| **PBJournal Latin** | 551 characters, including accented letters, Pinyin with tone marks, numerals and symbols | [Desktop TTF](fonts/PBJournalLatin-Regular.ttf) · [Web WOFF2](fonts/PBJournalLatin-Regular.woff2) |

## Try your own words

[Download the complete package](https://github.com/PBlossom-Labs/PBJournal/releases/latest/download/PBJournal.zip), unzip it and open `specimen.html` in a browser. Type a sentence and adjust the size. The page works offline, keeps your text on your device and requires no installation.

To use the fonts in an editor, double-click both `.ttf` files in `fonts/` and install them. Reopen the editor and search for **PBJournal**. Both families come in Regular. Pair Han with Latin for letters and numerals in Chinese text.

## Web use

Keep `fonts.css` and the `fonts/` directory together next to your HTML file.

```html
<link rel="stylesheet" href="./fonts.css">
<p class="pbjournal">春江花月夜 · Chūn jiāng huā yuè yè</p>
```

The stylesheet selects Latin first and falls back to Han for Chinese characters. Use `font-variant-numeric: tabular-nums` for aligned columns of figures. For accented text, use precomposed characters in NFC where available.

## Drawing the letters

Each stroke starts as a curve. Pressure changes give Han its rhythm. In Latin, the second letter of a double l, o, s or t takes a slightly different shape in apps that support contextual alternates.

PBlossom Labs designed and reviewed the fonts with AI assistance in drawing and testing. Review of individual glyphs is ongoing. If a stroke looks wrong, a character is missing or two letters touch, please [open an issue](https://github.com/PBlossom-Labs/PBJournal/issues/new) with the text, app and type size. A cropped screenshot helps.

## License

Both fonts are available under the [SIL Open Font License 1.1](OFL.txt) for personal and commercial use. Your writing, artwork and videos do not inherit the font license.

Keep the copyright and license notices with redistributed fonts. Do not sell the fonts on their own. Modified versions must stay under the OFL and use different names unless you have permission to use the reserved names **PBJournal Han** and **PBJournal Latin**.

This repository distributes desktop and web fonts, a specimen page and a stylesheet. The font license does not cover brand marks, essays or illustrations.
