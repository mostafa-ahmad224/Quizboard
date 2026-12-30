# QuizBoard Pro

A lightweight, browser-based study app for practicing multiple-choice questions, reviewing answers, and annotating questions on screen.

## Current release

**Version:** v7.6

**Snapshot:** [`QuizBoard_snapshot_023.html`](./archive/QuizBoard_snapshot_023.html)

Open the snapshot in a modern browser. It requires no installation, build process, or application server. The independent HTML snapshots are in `archive/`; use snapshot 023 for the current version.

## Features

### Questions and importing

- Import multiple `.txt` files and supported quiz PDFs by browsing or drag-and-drop.
- Review questions in a scrollable card interface.
- Extract marked answers, figures, and Arabic side notes from supported PDF layouts.

### Answering and review

- See immediate correct/incorrect feedback and progress statistics.
- View explanations after incorrect answers or with the hint control.
- Automatically save incorrectly answered questions to Favourites.
- Jump to the next unanswered question.

### Drawing and navigation

- Draw on individual question cards; annotations stay associated with their questions.
- Use configurable pen colours and sizes, eraser, undo, and smart-circle answer selection.
- Optionally force red ink on incorrectly answered questions; move the drawing toolbar to the other side.
- Shuffle questions and restore their original order.
- Reset selected answers, drawings, favourites, or question order from the reset dialog.

### Appearance and export

- Switch between dark and paper/light themes and adjust card zoom.
- Export favourite questions to PDF.
- Export a JSON backup, or import one by merging it with existing data or replacing that data.

## Getting started

1. Open [`QuizBoard_snapshot_023.html`](./archive/QuizBoard_snapshot_023.html) in a modern browser.
2. Import `.txt` question files or a supported quiz PDF.
3. Answer questions, add favourites, and annotate cards as needed.

No Node.js, Python, build tools, or server are required. PDF import needs internet access to load PDF.js from its CDN unless the library is already cached.

## Supported question formats

### Text files

Each question uses `*` immediately after the correct option, `Exp:` for an explanation, and `=====` as a question separator:

```text
Which option is correct?
a. First option
b. Second option*
c. Third option
d. Fourth option
Exp: Explanation shown during review.
=====
```

Multiple text files can be imported together.

### PDF files

PDF import uses PDF.js to read questions and answer marks. The extraction rules were developed primarily for Microsoft Forms review PDFs. Other PDF layouts may require different recognition rules; see [development history](./DEVELOPMENT_HISTORY.md).

## Data and portability

QuizBoard stores imported files, answers, drawings, favourites, question order, and preferences in the browser's IndexedDB. Data is associated with the browser profile and origin, and may be lost if browser data is cleared or storage is unavailable. Reloading the app should preserve state, but browser storage is not a backup.

Use **Export / Import** to back up data or move it between devices and browser profiles.

The current v7.6 snapshot does not include active remote synchronization. Peer-to-peer, hosted API, and GitHub Gist approaches were explored during development but are not features of the current snapshot.

## Project documentation

- [Snapshot index](./SNAPSHOTS.md): normalized snapshot IDs and their original filenames in `archive/`.
- [Development history](./DEVELOPMENT_HISTORY.md): design decisions, major changes, testing notes, and known gaps in the historical record.

## Technical overview

- **Format:** standalone HTML snapshots.
- **Technologies:** HTML, CSS, and JavaScript.
- **Persistence:** browser IndexedDB.
- **PDF processing:** PDF.js loaded from a CDN when needed.
- **Backend/build system:** none required for the current app's normal features.
