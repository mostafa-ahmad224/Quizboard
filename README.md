<div align="center">

# 🖊️ QuizBoard Pro

**A browser-based MCQ practice tool with on-question pen annotation.**

Standalone HTML file; no installation, account, or server required.

`v7.6` · [Open the latest snapshot](./archive/QuizBoard_snapshot_023.html)

<img src="./screenshots/smart-select.gif" alt="Circling an option with the pen selects it as the answer" width="760">

*Circle an option and it becomes your answer.*

</div>

## Overview

QuizBoard Pro is a browser-based application for practising multiple-choice questions, distributed as a standalone HTML file.

- **Question sources:** `.txt` question banks and supported quiz PDFs.
- **Answering:** by click, pen tap, or circling an option, with immediate feedback.
- **Annotation:** freehand drawing on each question card. Ink is saved per question and remains aligned after zooming, shuffling, or reloading.
- **Review:** incorrectly answered questions are added to Favourites, which can be exported to PDF.
- **Storage:** data is kept locally in the browser and can be exported or imported as a JSON backup.

## The Pen Tool

Press **✒️ Pen** to open the toolbar. Write with a stylus or a mouse, and keep scrolling with your finger: touch input never leaves ink.

<div align="center">
<img src="./screenshots/pen-annotations.png" alt="Underlining a question, drawing an arrow and writing a note on a card" width="760">
</div>

### Smart pen features

| Feature | What it does |
|---|---|
| ⭕ **Smart Select** | Draw a circle around one option to answer. The shape is checked, so scribbles and underlines are ignored, and a loop around two options selects neither. |
| 👆 **Tap to answer** | A quick pen tap on an option (under 0.35 s) selects it. After you write on a question, wait **1.5 seconds** before tapping its options; an earlier tap stays as an ink dot. The green dot on the pencil icon shows this state (see below). |
| 🔴 **Red ink on wrong** | After a wrong answer, new ink on that question turns red, so your corrections stand out during review. |
| ↶ **Undo window** | You have 30 seconds to take back an answer (including the circle that made it) or to restore cleared drawings. |
| ⚡ **Smooth strokes** | Captures the intermediate points a high-rate stylus reports between screen frames, so fast handwriting keeps its shape. |

### The green dot

The dot on the **Draw** button indicates whether a pen tap on an option will be treated as an answer.

<div align="center">
<img src="./screenshots/pen-lamp.png" alt="Draw button with the green dot lit (left) and off (right)" width="200">
</div>

| Dot | Meaning |
|---|---|
| **Green** (left) | A quick tap on an unanswered question's option selects it. |
| **Off** (right) | Taps are treated as ink or erasing: you wrote within the last 1.5 seconds, or the eraser is active. |

### Full toolbar

| Button | Use |
|---|---|
| ✏️ **Draw** | Turn writing on or off |
| ⌫ **Erase** | Rub out part of a drawing |
| ⭕ **Select** | Turn Smart Select on or off |
| 🎨 **Color** | 10 colours; black and white ink adapt to the theme |
| ● **Size** | 9 sizes, from 1px to 24px |
| 🔴 **On wrong** | Force red ink on wrongly answered questions |
| 🧹 **Clear** | Remove all drawings in the current file or in Favourites, with confirmation |
| ⇄ **Side** | Move the toolbar left or right (left-hand friendly) |

<div align="center">
<img src="./screenshots/pen-colors.png" alt="Colour palette of the pen tool" width="760">
</div>

## Study Features

### Instant feedback and explanations

The correct option lights up immediately. A wrong answer opens the explanation and saves the question to Favourites.

<div align="center">
<img src="./screenshots/wrong-answer.png" alt="Wrong answer showing the correct option, the explanation and red ink" width="760">
</div>

### Everything else

- **Progress bar** with correct, wrong, and remaining counts.
- **Next unanswered button** that shows how many are left and can be dragged to a comfortable spot.
- **Quick solve mode** that moves on automatically after a correct answer.
- **Shuffle** questions and restore the original order at any time.
- **Selective reset** of answers, drawings, favourites, or order.
- **Multiple files** with a quick switcher.
- **PDF import** that extracts marked answers, figures, and Arabic side notes from supported layouts.
- **PDF export** of your favourite questions.

## Display and Layout

Dark and paper themes, adjustable zoom, and a toolbar that moves to the bottom on narrow screens.

| Paper theme | Portrait / tablet |
|:---:|:---:|
| <img src="./screenshots/light-theme.png" alt="Paper theme" width="440"> | <img src="./screenshots/tablet.png" alt="Portrait layout with the toolbar at the bottom" width="320"> |

## Getting Started

1. Open [`QuizBoard_snapshot_023.html`](./archive/QuizBoard_snapshot_023.html) in a modern browser. On GitHub, download the file first, then open it.
2. Drop in your `.txt` or quiz `.pdf` files, or press **Try with sample questions**.
3. Press **✒️ Pen** and start solving.

<div align="center">
<img src="./screenshots/home.png" alt="Home screen with the file drop zone" width="760">
</div>

PDF import needs internet access to load PDF.js from its CDN unless the library is already cached.

## Question Formats

### Text files

Put `*` right after the correct option, start the explanation with `Exp:`, and separate questions with `=====`:

```text
Which option is correct?
a. First option
b. Second option*
c. Third option
d. Fourth option
Exp: Explanation shown during review.
=====
```

### PDF files

The extraction rules were developed mainly for Microsoft Forms review PDFs. Other layouts may need different recognition rules; see the [development history](./DEVELOPMENT_HISTORY.md).

## Data and Portability

Files, answers, drawings, favourites, question order, and preferences are stored in the browser's IndexedDB. Clearing browser data removes them, so keep a backup with **Export / Import**, which can merge with or replace existing data.

The current snapshot has no remote sync. Peer-to-peer, hosted API, and GitHub Gist approaches were explored during development but are not part of v7.6.

## Technical Overview

Standalone HTML, CSS, and JavaScript. IndexedDB for persistence, PDF.js for PDF import, and no backend or build step.

- [Snapshot index](./SNAPSHOTS.md)
- [Development history](./DEVELOPMENT_HISTORY.md)
