# Feature: Given letters

| | |
|---|---|
| **Version** | 1.1.0 |
| **Date** | 27 November 2026 |
| **Files changed** | `Mots-en-grille.html`, `Word-Fill-In-EN.html`, `README.md`, `CHANGELOG.md` |
| **French label** | *Lettres données* |
| **English label** | *Given letters* |
| **Status** | Built and tested in both language versions |

---

## Contents

1. [Summary](#1-summary)
2. [Why it was added](#2-why-it-was-added)
3. [How to use it](#3-how-to-use-it)
4. [Behaviour rules](#4-behaviour-rules)
5. [How the program chooses letters](#5-how-the-program-chooses-letters)
6. [Implementation](#6-implementation)
7. [How it works with existing features](#7-how-it-works-with-existing-features)
8. [Test cases](#8-test-cases)
9. [Known limitations](#9-known-limitations)
10. [AI-assistance disclosure](#10-ai-assistance-disclosure)

---

## 1. Summary

The teacher can now pre-fill a few **single squares** in the grid before printing, so students have somewhere to start. This is how printed French *mots fléchés* worksheets usually look: a handful of letters already written in, scattered across the grid.

There are three choices:

| Choice | French | English | What happens |
|---|---|---|---|
| None | Aucune | None | No squares are pre-filled. This is the default. |
| Program chooses | Le programme choisit | The program chooses | The program fills in N letters (default 3), spread across the grid. |
| I choose | Je choisis | I choose | The teacher clicks squares to fill them in, and clicks again to remove them. |

This is separate from the existing **starting word** option (*Offrir une lettre de départ* / *Give a starting word*), which fills in every square of the longest word. The two can be used together.

## 2. Why it was added

The teacher's existing paper worksheets (*Mots fléchés*, letter paper format) show three single letters — **O**, **I** and **Z** — already placed in the grid. With only the starting-word option, the program could give either nothing or an entire word, which is far more help than those worksheets give.

Given letters close that gap:

- A few letters give a starting point without giving any word away.
- The teacher can match the paper worksheets exactly by choosing the squares herself.
- Or the program can choose, for a quick worksheet with no extra clicks.

## 3. How to use it

The controls are in the left-hand panel, section **3 · Options**, directly below the starting-word option.

### 3.1 Let the program choose

1. Build the grid as usual (**Créer la grille** / **Build grid**).
2. Under *Lettres données* / *Given letters*, select **Le programme choisit** / **The program chooses**.
3. Set the number of letters in the box. Default 3, maximum 30.
4. Not happy with the letters it picked? Click **Tirer d'autres lettres** / **Draw new letters**. The grid stays the same; only the letters change.
5. Print the worksheet.

### 3.2 Choose the squares yourself

1. Build the grid as usual.
2. Select **Je choisis** / **I choose**.
3. Click any open square. Its correct letter appears in bold on a grey background.
4. Click the same square again to remove it.
5. **Tout retirer** / **Remove all** clears every square you chose.
6. Print the worksheet.

> **Note.** While *I choose* is selected, clicking a square fills it in rather than letting you type in it. Switch back to *None* or *The program chooses* to type in the grid again.

### 3.3 Turn it off

Select **Aucune** / **None**. Every given letter is removed straight away.

## 4. Behaviour rules

| Rule | Detail |
|---|---|
| **One square at a time** | A given letter fills one square only. It never fills a whole word. |
| **Letter is always the answer** | The letter shown is the solution letter for that square, displayed with the same capitals setting as the rest of the grid. Accents are kept: a given `é` shows as `é` (or `É` in capitals). |
| **Prints on the worksheet** | Given letters print in bold on the student worksheet. All other squares print blank. |
| **No rebuild** | Changing the choice, the number, or drawing new letters updates the existing grid. It does not build a new grid. |
| **Typing is kept** | Anything already typed in other squares on screen stays where it is. |
| **New grid clears hand-picked squares** | **Build grid** and **Different layout** clear squares chosen with *I choose*, because the new grid has different squares. *The program chooses* picks a fresh set for the new grid automatically. |
| **Check counts them as correct** | **Vérifier** / **Check** marks given squares as correct, the same as the starting word. |
| **Clear leaves them** | **Effacer** / **Clear** empties what the student typed but leaves given letters in place. |
| **Same set until you ask** | For a given grid, *The program chooses* always picks the same letters until **Draw new letters** is clicked, so switching between choices and back does not reshuffle them. |

## 5. How the program chooses letters

The program picks squares one at a time. For each pick it scores every open square that has not been picked yet, then takes the highest score:

| Factor | Weight | Effect |
|---|---|---|
| In a word that does not already have a given letter | +1000 | Each letter goes in a different word wherever possible. |
| Is a real letter | +500 | Prefers letters over apostrophes, hyphens and spaces, which give almost no help. |
| Distance from the nearest letter already picked | +10 per square | Spreads letters across the grid instead of clustering them. Distance is counted in rows plus columns. |
| Random noise | 0 to 25 | Breaks ties, so different seeds give different sets. |

The weights are deliberately far apart, so the rules apply in order: different word first, then real letter, then spread.

If there are more letters requested than words, later letters are allowed to share a word. The number of letters is never more than the number of open squares minus one, so at least one square is always left for the student.

The randomness comes from the same `mulberry32` generator the engine already uses, seeded from the grid's seed. That is why the same grid gives the same letters until **Draw new letters** chooses a new seed.

## 6. Implementation

Both HTML files received identical code changes. Only the on-screen wording differs between them.

### 6.1 Where each change is

| Area | Change |
|---|---|
| Maintenance header comment | New *Given letters* entry in section 4, OPTIONS. *Last revised* date updated. |
| `<style>` | Rules for the *I choose* click mode (`#gridbox.picking`) and for the small controls under each choice (`.givopts`). Given squares reuse the existing `.seed` style. |
| Control panel | A *Given letters* heading, three radio buttons named `givMode` (`none`, `auto`, `manual`), the `givCount` number box, and the `givShuffle` and `givClear` buttons. |
| `render()` | The grid is now built with every square empty, then `refreshGivens()` fills in the given squares. The starting-word code moved out of `render()` into `givenSet()`. |
| New functions | `givMode()`, `givCount()`, `pickGivens()`, `givenSet()`, `refreshGivens()`. Placed directly after `esc()`. |
| `wireGrid()` | A `mousedown` handler on each square. In *I choose* mode it toggles that square instead of focusing it. |
| `doGenerate()` | On a new grid, clears hand-picked squares (`MANUAL`) and resets the program's seed (`GSEED`) to the grid's seed. |
| Event wiring | Each control calls `refreshGivens()`. The starting-word and capitals checkboxes now do the same, so they also update without a rebuild. |

### 6.2 New functions

| Function | Purpose |
|---|---|
| `givMode()` | Returns the selected choice: `'none'`, `'auto'` or `'manual'`. |
| `givCount()` | Reads the number box, kept between 1 and 30. |
| `pickGivens(puz, n, seed)` | Returns the set of squares the program chooses, using the scoring in section 5. |
| `givenSet()` | Combines all sources of pre-filled squares: the starting word if ticked, plus the program's or the teacher's chosen squares. |
| `refreshGivens()` | Applies `givenSet()` to the grid on screen. Fills and locks squares that should be given; empties and unlocks squares that no longer are. Squares the student typed in are never touched. |

### 6.3 New state

| Variable | Holds |
|---|---|
| `MANUAL` | The squares chosen by clicking, as `"row,col"` keys. |
| `GSEED` | The seed for *The program chooses*. Set to the grid's seed on each new grid; changed by **Draw new letters**. |

### 6.4 Design decisions

- **Applied in place, not rebuilt.** An earlier option would have been to rebuild the grid on every change. That would erase what a student had typed and, for *The program chooses*, would reshuffle letters every time. Updating squares in place avoids both.
- **Reuses the starting-word style.** Given squares and starting-word squares look identical on screen and on paper, so the student sees one consistent kind of help.
- **The engine is untouched.** Puzzle construction and the uniqueness check are exactly as before. Given letters are applied after the grid is built, so they cannot affect layout or performance.

## 7. How it works with existing features

| Feature | Interaction |
|---|---|
| Give a starting word | Works alongside. Given squares are added to the starting word's squares. |
| Grid in capitals | Given letters follow the setting and switch case immediately when it is ticked or unticked. |
| Case-sensitive crossings | No effect. The letter shown is the solution letter. |
| Unique solution check | Not affected. See section 9. |
| Accent palette | Clicking an accent while a given square is selected does nothing; given squares are locked. |
| Check / Clear / Show answer key | Given squares count as correct, stay filled after Clear, and appear in the answer key like every other square. |
| Print worksheet | Given letters print; all other squares print blank. |
| Print answer key | Unchanged. The answer key shows every letter. |
| Zoom bar | Works alongside. Given letters scale with the squares. |

## 8. Test cases

These cases are intended for the next revision of `docs/Testing-Guide.docx`. Run each one in **both** files.

| # | Steps | Expected result |
|---|---|---|
| GL-01 | Open the file. Build a grid. | *None* is selected. No squares are pre-filled. |
| GL-02 | Select *The program chooses*. | Exactly 3 squares fill in, bold on grey, in 3 different words, spread across the grid. |
| GL-03 | Change the number to 5. | 5 squares are filled. The grid layout does not change. |
| GL-04 | Click **Draw new letters**. | A different set of squares is filled. The grid layout does not change. |
| GL-05 | Type a letter in an empty square. Switch between all three choices. | The typed letter stays in place throughout. |
| GL-06 | Select *I choose*. Click three open squares. | Each shows its correct letter. The status line counts the squares chosen. |
| GL-07 | Click one of those squares again. | Its letter disappears and the square is open again. |
| GL-08 | Click **Remove all**. | Every chosen square is cleared. |
| GL-09 | Choose squares with *I choose*, then click **Different layout**. | New grid. No squares are pre-filled. |
| GL-10 | Use a list with accented words. Fill in squares holding `é`, `ç` and `œ`. | Each shows exactly the accented letter, not a plain letter. |
| GL-11 | Tick *Grid in capitals* with given letters showing. | Given letters switch to capitals immediately, accents kept (`É`, `Ç`, `Œ`). |
| GL-12 | Tick *Give a starting word* while *The program chooses* is on. | Both the longest word and the chosen squares are filled. |
| GL-13 | With given letters showing, click **Print worksheet**. | Given letters print in bold. All other squares print blank. Black squares are solid. |
| GL-14 | Click **Check** with only the given letters filled. | Given squares are counted as correct. |
| GL-15 | Click **Clear**. | Typed letters are removed. Given letters remain. |
| GL-16 | Set the number to 30 on a small list (5 words). | No error. At least one square is left open. |
| GL-17 | Use the zoom bar's − and + with given letters showing. | Given letters stay in place and scale with the squares. |

## 9. Known limitations

- **The uniqueness check ignores given letters.** The check runs when the grid is built, before any letters are given. Given letters can only reduce the number of possible solutions, so a grid reported as unique stays unique. But a grid reported as having *more than one solution* might become unique with the right given letters, and the program will not re-check or say so.
- **Choosing squares needs a mouse or touch.** There is no keyboard way to choose squares in *I choose* mode. This should be added with the wider keyboard-accessibility work listed in `CONTRIBUTING.md`.
- **Hand-picked squares are not saved.** Closing or reloading the page loses them, as it loses the grid itself.
- **The answer key does not mark which squares were given.** It shows the full solution only.
- **Maximum of 30 given letters.** More than that defeats the purpose of the puzzle.

## 10. AI-assistance disclosure

This feature was designed and written with **Claude (Anthropic)** in November 2026, at the direction of the project owner, Evelyn Livant, who specified the three choices and supplied the paper worksheet the feature is modelled on. Claude wrote the code changes in both HTML files, tested them in a headless Chromium browser (all three choices, the zoom bar, and print output), and wrote this document. The project owner reviewed the result before publication.
