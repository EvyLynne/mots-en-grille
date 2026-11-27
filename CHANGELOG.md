# Changelog

All notable changes to this project are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] — 2026-11-27

### Added
- **Given letters** option in both language versions (*Lettres données* / *Given letters*), for pre-filling a few single squares as in printed *mots fléchés*:
  - **None** — the default.
  - **The program chooses** N letters (default 3, up to 30), spread as far apart as possible, each in a different word where it can, preferring real letters over apostrophes and hyphens. *Draw new letters* picks a new set without changing the grid.
  - **I choose** — click a square to show its letter, click it again to remove it. *Remove all* clears them.
- Given letters print on the worksheet, are shaded and bold on screen, count as correct in **Check**, and combine with *Give a starting word*.
- Changing the given-letter choice updates the grid in place — no rebuild, and nothing typed on screen is lost. Building a new grid clears hand-picked letters.
- Maintenance header and README options table document the new option.
- `docs/features/given-letters.md` — feature record with behaviour rules, code locations and test cases GL-01 to GL-17.
- `docs/repo-structure.md` — recommended repository layout, versioning and release practice.

### Fixed
- The accent palette could overwrite a pre-filled square (given letter or starting word). Pre-filled squares are now locked against it.

## [1.0.0] — 2026-08-10

First complete release. Both language versions, test data and the testing guide.

### Added
- Fill-In puzzle generator with a French and an English interface, each a single self-contained HTML file that runs offline.
- Accent-safe engine: every accented letter occupies one square; `é` and `e` never cross; `œ` and `æ` each fill one square.
- Word bank and answer key reproduce every entry exactly as entered — characters, case and punctuation unchanged.
- Straight and curly apostrophes match each other, as do all hyphen and dash forms. Display keeps the character actually typed.
- Excel and CSV import with multi-column selection, Select all / Clear all, tab switching, heading detection and blank-cell skipping.
- Options: capitals display, case-sensitive crossings, apostrophes/hyphens/spaces as squares, starting word, unique-solution check, longest entry allowed.
- On-screen solving with a French accent palette, answer checking and word bank strike-through.
- Separate **Print worksheet** and **Print answer key**; worksheet puts the grid on page 1 and the word bank on page 2, and hides anything typed on screen.
- Uniqueness check using a backtracking constraint search with the minimum-remaining-values heuristic.
- Zoom bar: fit the grid to the window, manual square size, and a full-width mode that hides the control panel.
- `translate="no"` on all French vocabulary, so browser translation changes the instructions but not the words.
- Maintenance header comment in both files covering the accent rule, algorithm, provenance and editing guidance.
- `Testing-Guide.docx` — 22 pages, written for someone with no QA experience.
- Three deliberately hostile test spreadsheets, all in Times New Roman.

### Fixed during development
- **Blocked squares did not print.** They relied on a CSS background colour, which browsers drop when printing unless *Background graphics* is ticked. Replaced with an SVG rectangle, which is foreground content and always prints.
- **Browser froze on large imports.** A ~170-word list ran an unbounded search on the main thread. Placement now indexes the grid by letter (~20× faster), attempts scale down with list size, a six-second budget applies, the uniqueness search is skipped above 60 words, and building yields to the browser between layouts with a working Cancel.
- **Squares were not all the same size.** `border-collapse: collapse` shares a border between neighbours, so blocked squares (no border) rendered differently from open ones. Each cell now draws only its right and bottom edge, the table draws the top and left, and all sizing derives from a single `--cell` variable.
- **Print carried the answer key.** Printing forced the answer page on. Worksheet and answer key are now separate, mutually exclusive print modes.
- **Worksheet title would not translate.** It had been marked `translate="no"` along with the vocabulary. Only the vocabulary is shielded now.
- **"Autre disposition" mistranslated** as "other provision" — *disposition* carries a legal sense in English. Renamed to "Autre grille".
- **SheetJS replaced with the mini build**, cutting each file from 886 KB to ~290 KB and removing the legacy codepage tables.

### Known limitations
- A 21-column import (~170 words) produces a grid near 50×50: not printable on one sheet, and too large for the uniqueness check. Use one week's list of 20–30 words per puzzle.
- `TEST-vocab.csv` cannot carry font information; CSV is plain text and Excel applies its own default on opening.
- The two HTML files must be edited in step; there is no shared source.
