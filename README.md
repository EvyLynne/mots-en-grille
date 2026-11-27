# Mots en grille / Word Fill-In

A Fill-In puzzle generator for French immersion vocabulary. Accent-safe by design.

Two self-contained HTML files, one with a French interface and one with an English interface. No installation, no build step, no internet connection. Open the file in a browser and it works.

---

## What a Fill-In is

A [Fill-In](https://en.wikipedia.org/wiki/Fill-In_(puzzle)) — also called a kriss-kross or criss-cross — is a crossword variant where the solver is given the **words** rather than clues, plus an empty grid showing only which squares are open and which are blocked. The task is to work out where each word belongs, using length and crossings alone.

For language learners this is useful precisely because it removes translation from the exercise. The student has to attend to spelling, length and letter position.

## Why this exists

An immersion teacher needed an app to quickly generate these games for her students to save her time. This app needed to be sensitive to French syntax.

That is not a cosmetic problem. In French an accent changes the word:

| | |
|---|---|
| `ou` — or | `où` — where |
| `a` — has | `à` — to |
| `sur` — on | `sûr` — sure |

If `é` may cross `e`, a student can place a word in the wrong square and the completed grid still looks correct. A worksheet that silently teaches the wrong spelling is worse than no worksheet at all.

## The rule this project is built around

**Every accented letter occupies exactly one grid square, and letters only cross letters they genuinely match.**

- `E`, `É` and `È` are three different letters. They never cross one another.
- `œ` and `æ` each fill one square. They are not split into `oe` or `ae`.
- The word bank and answer key print each entry **exactly** as it was entered — same characters, same case, same punctuation. Nothing is stripped, folded or transliterated.
- Crossings are always accent-sensitive. They are case-insensitive by default, which is configurable.
- Straight and curly apostrophes (`'` `’`) are treated as the same character for matching, as are the various hyphens and dashes. Display always keeps the character you actually typed.

The only text transformation anywhere is Unicode NFC normalisation when splitting a word into squares. It is invisible, and it guarantees `é` counts as one square whether the source stored it as one code point or as `e` plus a combining accent.

If you modify the engine, preserve this property. It is the entire point of the project.

---

## Files

| File | What it is |
|---|---|
| `Mots-en-grille.html` | The generator, French interface |
| `Word-Fill-In-EN.html` | The generator, English interface. Puzzle words are still French |
| `docs/features/given-letters.md` | Feature record for *Given letters*: behaviour, code locations, test cases |
| `docs/repo-structure.md` | Recommended repository layout and versioning practice |
| `docs/Testing-Guide.docx` | 22-page QA guide, written for someone with no testing experience |
| `test-data/TEST-vocab.xlsx` | Import test data. Deliberately awkward |
| `test-data/TEST-vocab.csv` | Same content as CSV, to exercise the CSV path |
| `test-data/TEST-large-columns.xlsx` | 21 columns, 168 entries. The performance case |

Each HTML file is around 290 KB and completely standalone.

## Quick start

1. Download `Mots-en-grille.html` (or the English version).
2. Open it in any modern browser — double-click is enough.
3. Paste your word list into the box, one entry per line, **or** click *Choose File* and import a spreadsheet.
4. Click **Build grid**.
5. **Print worksheet** for the students. **Print answer key** for yourself.

There is no server, no account and no data leaving the machine.

## Using it

### Getting words in

- **Paste** directly from Excel or type into the box, one entry per line.
- **Import** an `.xlsx`, `.xls` or `.csv` file. Pick the tab, then tick one or more columns — they are combined in order. A heading in row 1 is detected and skipped; blank cells are ignored; duplicates are placed once.

### Options

| Option | Default | Effect |
|---|---|---|
| Grid in CAPITALS | off | Display only. Accents preserved: É, È, Ç, Î, Œ |
| Case-sensitive crossings | off | When on, É will not cross é either |
| Apostrophes take a square | **on** | `aujourd’hui` — the apostrophe occupies a cell |
| Hyphens take a square | **on** | `là-bas` — the hyphen occupies a cell |
| Spaces take a square | off | Off means `il fait beau` is placed as `ILFAITBEAU` |
| Give a starting word | off | Pre-fills the longest word, as in classic Fill-Ins |
| Given letters | none | Pre-fills a few single squares, as in printed *mots fléchés*. **The program chooses** N letters (default 3), spread apart and each in a different word; *Draw new letters* picks a new set. **I choose** — click a square to show its letter, click again to remove it |
| Require a unique solution | **on** | Warns if the grid can be completed more than one way |
| Longest entry allowed | 24 | Longer entries are set aside and reported, not placed |

Given letters print on the worksheet and can be changed at any time without rebuilding the grid or erasing what was typed on screen. Building a new grid clears hand-picked letters.

Punctuation never placed in the grid: `. , ; : ! ? " ( ) [ ]` and French guillemets. It still appears in the word bank.

### On screen

Solve directly in the grid. A French accent palette sits under the puzzle for machines without a French keyboard. **Check** marks correct squares green and wrong ones red, and strikes completed words out of the bank. **Show answer key** displays the solution below the worksheet without filling in the student grid.

A zoom bar lets you fit the grid to the window, set the square size by hand, or hide the control panel for more room. None of it affects printing.

### Printing

- **Print worksheet** — page 1 is the title, name/date line and blank grid; page 2 is the word bank and any sentences. No answers, and anything you typed on screen is hidden.
- **Print answer key** — the solution on its own.

Everything prints in Times New Roman.

> **Practical note.** A 21-column import is roughly 170 words and produces a grid near 50×50, which will not fit a sheet of paper and is too large to verify as having a unique solution. The multi-column selection is meant for combining two or three columns, not all of them but will work for selections that large.

---

## How it works

### Construction — greedy best-fit with randomised restarts

1. Split each entry into squares; drop duplicates and one-square entries.
2. Sort longest first, with slight order jitter so repeated runs give different grids.
3. Place the longest word horizontally at the origin.
4. For each remaining word, test every position where one of its letters could sit on a matching letter already placed, in both directions. Reject anything that breaks a placement rule. Score survivors by crossings (heavily favoured), bounding-box growth (penalised) and departure from square (penalised), plus a little noise. Take the best.
5. Sweep repeatedly until a full pass places nothing.
6. Crop to the bounding box.

### Placement rules

Every word after the first must cross at least one placed word, and may not be entirely covered by them. The squares immediately before and after a word must be empty. A word may not run alongside a parallel neighbour. The result is that **every maximal run of two or more squares in the finished grid is exactly one of the words in the bank** — nothing else can be read out of it.

### Uniqueness check — constraint satisfaction

Slots are read back off the finished grid geometry, deliberately ignoring what was placed where; this is what the student sees. The solver then fills those slots from the word bank by backtracking, always taking the slot with the fewest remaining candidates first (minimum-remaining-values), counting distinct letter-fillings and stopping at two. Exactly one means the puzzle is fair.

### Performance limits

Building runs one layout at a time on a timer, handing control back to the browser between layouts, so the page stays responsive and the button becomes a working **Cancel**. Three limits keep the work bounded:

- Layouts attempted scale down as the list grows (≈ `1200 / word count`, clamped to 4–70).
- A six-second wall-clock budget; the best result at that point wins.
- The uniqueness search is skipped above 60 words and capped at 120,000 steps below that. The status line says so when it is skipped.

Placement indexes the grid by letter, so a word is only tested against squares that could actually take it. Scanning every square instead is roughly twenty times slower and made large lists unusable in an early version.

---

## Development

### Editing

Each file is ordinary HTML, CSS and JavaScript, in this order:

```
maintenance header comment
<style>            all styling, including print rules
<body>             control panel, then worksheet
ENGINE section     construction and the uniqueness solver
INTERFACE section  rendering, buttons, printing, Excel import
SheetJS library    last block, minified — do not edit
```

The library sits at the very end deliberately, so everything you might change is in the first 30 KB and reads normally. If your editor struggles with the long minified line, set the file's language to plain text or fold it.

> **Save as UTF-8.** This is the one way to destroy the file. Saved as ANSI or Windows-1252, every accented letter is corrupted and the vocabulary is silently ruined. Notepad++ and VS Code both show the encoding in the status bar.

Grid square size is the `--cell` variable in the `:root` block. Change that one value; the squares, the blocked-square graphics and the typing boxes are all sized from it.

### Three things that look odd but are deliberate

- **The grid does not use `border-collapse`.** Each cell draws only its right and bottom edge; the table draws the top and left. With collapsed borders the blocked and open squares came out different sizes, because a shared border belongs to two cells at once.
- **Blocked squares contain an SVG rectangle**, not a CSS background colour. Browsers drop background colours when printing unless the user ticks *Background graphics*; an SVG is foreground content and always prints. Remove it and every printed grid comes out blank.
- **French vocabulary carries `translate="no"`.** A browser's *Translate to English* then changes the instructions but leaves the words, grid and word bank in French. Instructions and headings are deliberately left translatable.

### Testing

`docs/Testing-Guide.docx` is the full procedure — 13 sections of numbered test cases with tick boxes, an exploratory section, a severity scale and a ten-minute regression checklist. It assumes no prior QA experience.

At minimum, after any change:

- A list containing accents, hyphens and apostrophes places with no unplaced words
- Every word bank entry matches the source text character for character
- *Print worksheet* shows solid black squares and no answers
- *Print answer key* shows the solution only
- A 150-word import stays responsive and Cancel works

---

## Third-party code

- **[SheetJS](https://sheetjs.com/) `xlsx` 0.18.5 (mini build)** — the Excel reader, embedded verbatim so import works offline. Apache-2.0.
- **mulberry32** — a five-line public-domain PRNG by Tommy Ettinger, used only to decide which of the equally valid layouts you get.

The generator, solver, accent handling, layout and print logic were written for this project. The techniques are standard and not claimed as novel: greedy crossing-based placement with randomised restarts is the usual approach to crossword construction, and the uniqueness check is a textbook backtracking constraint search using the minimum-remaining-values heuristic (Russell & Norvig, *Artificial Intelligence: A Modern Approach*, ch. 6). No crossword or fill-in generator source was copied or adapted.

## Browser support

As of this publication date any current version of Chrome, Edge, Firefox or Safari. Requires CSS custom properties and `print-color-adjust`. No polyfills, no framework, no dependencies beyond the embedded library.

## Licence

MIT — see [LICENSE](LICENSE). The embedded SheetJS library remains under Apache-2.0.
