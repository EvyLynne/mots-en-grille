# Contributing

Thanks for looking. This is a small, deliberately simple project — two self-contained HTML files with no build step, no package manager and no dependencies to install. If you can open a file in a text editor and a browser, you can contribute.

## Before you change anything

Please read the **maintenance header comment** at the top of either HTML file. It explains the accent rule, the placement rules, the performance limits and three design decisions that look like mistakes but are not. Most well-intentioned changes that break this project break one of those three.

## The rule that is not negotiable

**French spelling must survive intact.**

- Every accented letter occupies exactly one grid square.
- `é` and `e` are different letters and must never cross.
- The word bank and answer key print each entry exactly as it was entered — same characters, same case, same punctuation.

A change that improves the layout, the speed or the code but lets an accent go astray will not be accepted. A worksheet that teaches the wrong spelling is worse than no worksheet.

## Two files, kept in step

`Mots-en-grille.html` and `Word-Fill-In-EN.html` are the same application with different interface wording. The puzzle code in both is identical apart from user-facing strings.

**Any change to behaviour must be made in both files.** A pull request that fixes one and not the other will be asked to fix the other. Before submitting, diff the two script blocks and confirm the only differences are wording.

## Save as UTF-8

This is the single most likely way to damage the project. If your editor saves as ANSI or Windows-1252, every accented character is corrupted and the vocabulary is silently ruined — the file still opens, and the damage is easy to miss.

Notepad++ and VS Code both show the encoding in the status bar. Check it before you commit. If a diff shows changes to lines you did not touch, especially lines containing accents, stop and start again from a clean copy.

## Making a change

1. Copy both files somewhere safe first.
2. Edit the HTML directly. Everything you are likely to want is in the first 30 KB; the minified library at the bottom is third-party and should not be edited.
3. Test using `docs/Testing-Guide.docx` (see below).
4. Update the maintenance header comment if you changed behaviour, defaults or the algorithm.
5. Update `CHANGELOG.md`.

### Style

Match what is already there. Two-space indentation, no semicolon-free style, no framework, no build tooling. Comments explain *why*, not *what* — particularly where a decision looks wrong at first glance.

Do not add dependencies. The whole value of this project is that a teacher can put one file on a locked-down school laptop and it works offline.

## Testing

`docs/Testing-Guide.docx` is the full procedure: 13 sections of numbered cases with tick boxes, an exploratory section, a severity scale and a regression checklist. It assumes no prior QA experience.

The three test spreadsheets in the repository are deliberately hostile — a blank cell mid-column, a single letter, a sentence too long to place, a curly apostrophe alongside a straight one, and the ligatures `œ` and `æ`. Use them.

**Minimum before any pull request** — the ten-minute checklist in Part 6 of the guide:

- [ ] File opens, grid builds, accents render correctly
- [ ] Every word bank entry matches its source spelling exactly
- [ ] Build from `été, tes, est, mère, mere` — `é` never crosses a plain `e`
- [ ] Import `test-data/TEST-vocab.xlsx`, Select all — columns combine, accents unchanged
- [ ] Squares are all the same size and aligned
- [ ] Print worksheet — grid page 1 with solid black squares, words page 2, no answers
- [ ] Print answer key — solution only
- [ ] Show answer key on screen — worksheet grid stays empty
- [ ] Type, Check, Clear all behave
- [ ] Import `test-data/TEST-large-columns.xlsx` — page stays responsive, Cancel works
- [ ] Translate the French file to English in Chrome — instructions translate, French words do not
- [ ] Encoding is still UTF-8

Test in at least two browsers. Print behaviour in particular differs between them, and print bugs are invisible on screen — that is how the blank-squares bug survived initially.

## Reporting a problem

Please include:

1. **Steps** — exactly what you did, from opening the file.
2. **Expected** — what you thought would happen.
3. **Actual** — what happened instead, quoting any on-screen message word for word.
4. **Setup** — which file, which browser, and whether it happens every time.

If it involves specific vocabulary, attach the word list or spreadsheet. Accent problems are almost always tied to particular characters.

Treat any accent or spelling error as **critical**, however cosmetic it looks.

## Good first contributions

- Additional French sample lists by level or theme
- Translations of the interface into another language, following the two-file pattern
- Print stylesheet improvements, especially page-fitting for larger grids
- Accessibility: keyboard navigation, screen reader labels, contrast
- Test cases for edge cases the guide does not cover yet

## Things that are out of scope

- Frameworks, bundlers, package managers or a build step
- Anything requiring a server, an account or a network connection
- Automatic translation of the vocabulary itself — the words are the lesson
- Clue-based crosswords. This is a Fill-In; clues would be a different project
