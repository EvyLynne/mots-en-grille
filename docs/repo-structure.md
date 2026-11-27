# Recommended repository structure

| | |
|---|---|
| **Repository** | [EvyLynne/mots-en-grille](https://github.com/EvyLynne/mots-en-grille) |
| **Date** | 27 November 2026 |
| **Status** | Recommendation only. Nothing has been moved. |

---

## Contents

1. [Summary](#1-summary)
2. [Current structure](#2-current-structure)
3. [Recommended structure](#3-recommended-structure)
4. [What each part is for](#4-what-each-part-is-for)
5. [Decisions and reasons](#5-decisions-and-reasons)
6. [Versions and releases](#6-versions-and-releases)
7. [What stays out of the repository](#7-what-stays-out-of-the-repository)
8. [Moving to the new structure](#8-moving-to-the-new-structure)
9. [Adding a feature in future](#9-adding-a-feature-in-future)
10. [AI-assistance disclosure](#10-ai-assistance-disclosure)

---

## 1. Summary

The current layout is already sound: the two HTML files are at the top where a teacher can find them, and supporting material is in `docs/` and `test-data/`. The recommendations below **add** to it rather than rearrange it:

- Keep both HTML files exactly where they are.
- Give `docs/` a small index and a `features/` folder, one document per feature.
- Explain the test spreadsheets in a `test-data/README.md`.
- Add an `examples/` folder for ready-made word lists and sample printouts.
- Add `.github/` templates that turn the existing bug-report and pull-request guidance in `CONTRIBUTING.md` into forms.
- Track versions with **Git tags and GitHub Releases**, never with file names like `-v2`.

## 2. Current structure

```
mots-en-grille/
├── Mots-en-grille.html          generator, French interface
├── Word-Fill-In-EN.html         generator, English interface
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE                      MIT
├── .gitignore
├── docs/
│   ├── Testing-Guide.docx
│   ├── repo-structure.md        this document           (added in 1.1.0)
│   └── features/
│       └── given-letters.md     feature record          (added in 1.1.0)
└── test-data/
    ├── TEST-vocab.xlsx
    ├── TEST-vocab.csv
    └── TEST-large-columns.xlsx
```

## 3. Recommended structure

Items marked **new** do not exist yet.

```
mots-en-grille/
├── Mots-en-grille.html                  unchanged location
├── Word-Fill-In-EN.html                 unchanged location
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore                           add the entries in section 7
│
├── docs/
│   ├── README.md                        new: index of everything in docs/
│   ├── Testing-Guide.docx               add the GL-01 to GL-17 cases
│   ├── repo-structure.md
│   ├── features/                        one file per feature
│   │   ├── given-letters.md
│   │   └── zoom-bar.md                  new: record of the 1.0.0 zoom bar
│   └── images/                          new: screenshots used by README.md
│       ├── worksheet-printed.png
│       └── given-letters-panel.png
│
├── test-data/
│   ├── README.md                        new: what each file tests
│   ├── TEST-vocab.xlsx
│   ├── TEST-vocab.csv
│   └── TEST-large-columns.xlsx
│
├── examples/                            new: ready-to-use material for teachers
│   ├── README.md
│   ├── word-lists/
│   │   └── sons-ai-ei-ez-er-gn.txt      e.g. the sounds list from the mots fléchés worksheet
│   └── worksheets/
│       ├── sample-worksheet.pdf
│       └── sample-answer-key.pdf
│
└── .github/                             new: GitHub forms
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    └── pull_request_template.md
```

## 4. What each part is for

| Path | Audience | Purpose |
|---|---|---|
| `Mots-en-grille.html`, `Word-Fill-In-EN.html` | Teachers | The application. Download one file, double-click, done. |
| `README.md` | Everyone | What the project is, how to use it, how it works. The GitHub front page. |
| `CHANGELOG.md` | Everyone | What changed in each version, newest first. |
| `CONTRIBUTING.md` | Developers | Rules for changing the code: the accent rule, two files in step, UTF-8, testing. |
| `docs/README.md` | Developers, testers | One-page index linking every document in `docs/`. |
| `docs/Testing-Guide.docx` | Testers | The full test procedure. |
| `docs/repo-structure.md` | Maintainers | This document. |
| `docs/features/` | Developers | One record per feature: why it exists, how it behaves, where the code is, how to test it. |
| `docs/images/` | README readers | Screenshots, so the README can show the tool instead of only describing it. |
| `test-data/` | Testers | Deliberately awkward spreadsheets for the import path. |
| `test-data/README.md` | Testers | Which hostile case each file contains, so nobody has to open them to find out. |
| `examples/` | Teachers | Ready-made word lists and a sample printout showing what the output looks like. |
| `.github/` | Contributors | Bug-report and pull-request forms built from `CONTRIBUTING.md`. |

## 5. Decisions and reasons

### 5.1 Keep the HTML files at the top level

Do **not** move them into a `src/` or `app/` folder.

- The intended user is a teacher, not a developer. The first thing they see on the GitHub page should be the file they need.
- The README's *Quick start* points people at these files, as may any link already shared, such as one in a LinkedIn article. Moving them breaks those directions.
- There is no build step, so there is no separate "source" and "output" to keep apart. The file you edit is the file you use.

### 5.2 One document per feature

`docs/features/` gives every significant feature a permanent record: the reason it was added, the exact behaviour, the code locations and its test cases. `CHANGELOG.md` says *what* changed; a feature record says *why* and *how*, which is what the next person to change that feature needs.

Write one whenever a change adds an option, a button or a behaviour a teacher would notice. Bug fixes only need a changelog line.

### 5.3 Keep the Testing Guide as Word

The guide is printed and ticked by hand, which suits Word. Feature records and this document are Markdown because GitHub displays Markdown directly in the browser and shows line-by-line changes to it in every commit, which it cannot do for a `.docx`.

### 5.4 An index for `docs/`

As `docs/features/` grows, a short `docs/README.md` stops it becoming a pile of files. GitHub shows a folder's `README.md` automatically under its file list, so the index appears whenever someone opens `docs/`.

### 5.5 Examples separate from test data

`test-data/` is built to break things: blank cells, a one-letter entry, an over-long sentence. Teachers looking for a sample list would be misled by it. `examples/` holds material meant to be used as-is.

> **Before adding examples:** the mots fléchés worksheet the given-letters feature was modelled on belongs to the classroom teacher. Only add it, or word lists taken from it, with her permission. A neutral sample built from the default word list is a safe alternative.

### 5.6 GitHub templates from existing guidance

`CONTRIBUTING.md` already defines what a bug report needs (steps, expected, actual, setup) and what a pull request must pass (the ten-minute checklist). Templates in `.github/` put those straight into the form a contributor fills in, so the guidance is followed without anyone having to look it up.

## 6. Versions and releases

### 6.1 Never version by file name

Files named `Mots-en-grille-v2.html`, `-final`, `-new` and so on should not be committed. Git already keeps every earlier version, and two copies of the application in one folder is exactly how an older copy gets edited or downloaded by mistake.

This happened once already: the local copies of both HTML files were a day older than the ones on GitHub and lacked the zoom bar. A `-v2` file built from them would have silently removed that feature.

**Rule:** the copy on GitHub's `main` branch is the current version. Start every change from a fresh download or `git pull` of `main`.

### 6.2 Tag each version

The changelog already uses version numbers. Match each one with a Git tag:

| Version | Tag | Contents |
|---|---|---|
| 1.0.0 | `v1.0.0` | First release, 10 August 2026 |
| 1.1.0 | `v1.1.0` | Given letters, 27 November 2026 |

Numbering follows [Semantic Versioning](https://semver.org/): the middle number goes up for a new feature (1.1.0), the last for a fix only (1.1.1), and the first only for a change that alters existing behaviour in a way a teacher would have to relearn.

### 6.3 Publish a GitHub Release

For each tag, create a Release on GitHub (**Releases → Draft a new release**), paste that version's changelog section as the description, and attach both HTML files. Teachers can then download one file from a stable link without browsing the code, and earlier versions stay one click away.

## 7. What stays out of the repository

The current `.gitignore` already excludes Office lock files, OS clutter and `LinkedIn-article.docx`. Recommended additions:

```gitignore
# Working copies - versions live in Git tags, not file names
*-v[0-9]*.html
*-copy*.html
*-old*.html
*-backup*.html
```

Also keep out of the repository:

- Students' names, completed worksheets or photos of classwork.
- The classroom teacher's own worksheets, unless she has agreed to share them (see 5.5).
- Personal notes and drafts.

## 8. Moving to the new structure

None of these steps moves or renames an existing file, so no existing link breaks. Each can be done separately, in any order.

1. **Create `docs/README.md`** listing `Testing-Guide.docx`, `repo-structure.md` and each file in `features/`, with one line on each.
2. **Create `test-data/README.md`** with a table: file name, what it contains, which test cases in the Testing Guide use it.
3. **Add the `.gitignore` lines** from section 7.
4. **Tag both versions.** On GitHub: **Releases → Draft a new release → Choose a tag**, type `v1.0.0`, pick the commit from 10 August 2026, publish. Repeat with `v1.1.0` on the given-letters commit.
5. **Add screenshots** to `docs/images/` and reference them from the README.
6. **Add `.github/` templates**, copying the reporting section and the ten-minute checklist from `CONTRIBUTING.md`.
7. **Add `examples/`** once there is material cleared for sharing.
8. **Update the README's *Files* table** whenever a folder or document is added.
9. **Add test cases GL-01 to GL-17** from `docs/features/given-letters.md` to the Testing Guide, and mention given letters in its regression checklist.

## 9. Adding a feature in future

The checklist below follows the order used for given letters.

- [ ] Start from the current `main` branch, not a local copy.
- [ ] Make the code change in **both** HTML files. Diff the script blocks afterwards; only wording should differ.
- [ ] Update the maintenance header comment in both files, including *Last revised*.
- [ ] Save both files as UTF-8.
- [ ] Run the ten-minute checklist from `CONTRIBUTING.md` in two browsers, plus the new feature's own tests.
- [ ] Add a feature record in `docs/features/`.
- [ ] Add a section to `CHANGELOG.md` with the new version number.
- [ ] Update the README options table or usage section.
- [ ] Commit on a branch, open a pull request, merge, then tag and release.

## 10. AI-assistance disclosure

This document was written by **Claude (Anthropic)** in November 2026 at the request of the project owner, Evelyn Livant, after reviewing the repository's existing files and history. It is a recommendation: the project owner decides which parts to adopt.
