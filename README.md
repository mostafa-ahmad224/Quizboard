# QuizBoard Pro

QuizBoard is a browser-based study tool for multiple-choice questions. The project is kept as a set of standalone HTML snapshots so the original versions remain available for comparison.

## Current version

The current app is [`QuizBoard_v7.6.html`](./QuizBoard_v7.6.html), as confirmed by the project owner. The file is self-contained apart from PDF.js, which it loads from a CDN when PDF import is used. Open the HTML file in a modern browser; no build step or application server is needed for normal local use.

The HTML title still says **QuizBoard Pro v7**. The filename and the shared v7.6 conversation identify this snapshot as v7.6.

## What v7.6 does

- Imports multiple `.txt` question files and quiz PDFs by browsing or drag-and-drop. The text format uses `*` after the correct option, `Exp:` for an explanation, and `=====` between questions.
- Reads marked answers and question content from the supported PDF layout, and can include figures and Arabic side notes as question images and explanations. The PDF extraction work was developed against Microsoft Forms review PDFs; other PDF layouts may need different recognition rules.
- Presents questions as cards in an all-questions view, with answer feedback, progress statistics, and explanations. Explanations are available from the hint control and appear automatically after a wrong answer.
- Supports favourites. Questions answered incorrectly are added automatically, and a favourite retains the question's answer and drawing state.
- Provides per-question drawing over the card, including pen colours and sizes, erasing, undo, smart-circle answer selection, and an option to force red ink on questions answered incorrectly. The toolbar can be moved to the other side.
- Supports shuffle and return to original order.
- Offers a reset dialog with separate choices for answers, drawings, favourites, and shuffled order.
- Includes dark and paper/light themes, adjustable card zoom, a next-unanswered control, and progressive question rendering intended to reduce the work of displaying long quizzes.
- Exports favourites to PDF and exports/imports a JSON backup. Import supports merging with existing data or replacing it.
- Saves app state in the browser's IndexedDB, including imported files, answers, drawings, favourites, ordering, and preferences.

### Storage and portability

IndexedDB is local to the browser profile and origin. A browser reload should retain saved state, but this is not a substitute for a backup. Use **Export / Import** to move or restore data on another device. The v7.6 file does not include an active remote synchronization interface; the conversations explored peer-to-peer, a hosted API, and GitHub Gist approaches, but those should not be treated as features of this snapshot. The current file only removes remnants of old sync settings during startup.

PDF import loads PDF.js from a CDN, so the library must be reachable when it is first needed (or already cached). Text-file import and the rest of the app are contained in the HTML file.

## How the project evolved

This summary records user requests, implementation decisions, and outcomes found in the shared conversations. It is not a claim that every intermediate source file was preserved.

1. **Quiz and pen foundation — `QuizBoard.html`**
   The first version was a single-file quiz app for `.txt` MCQs. The initial priorities were one scrollable page of questions, correct/wrong feedback, explanations after wrong answers, favourites, and Samsung S Pen writing saved per question. The pen was changed from a separate note area to a transparent overlay directly on the question card.

2. **Persistence, drawing, and favourites — v5-era snapshots**
   Follow-up work addressed drawings moving when explanations changed card dimensions, saving state across reloads, horizontal scrolling in the pen colour palette, and smart-circle selection. Favourites were changed to retain their question state, and wrong answers could be favourited automatically. A light theme was added. Export work introduced a print-only question view for PDF output.

3. **Print/export reliability**
   The print flow evolved after blank pages, lost star/lightbulb controls, and shifted or missing annotations were reported. The later approach builds a temporary print area from question cards, preserves the card's layout when drawing annotations, and waits for the browser's print lifecycle instead of removing print content immediately. The conversations also identify a roughly 650-pixel logical card width as important to keeping drawing coordinates stable.

4. **PDF question import — v6.6/v6.7-era work**
   PDF.js was added to extract questions and answer marks from quiz PDFs rather than infer answers from subject knowledge. The extraction was tested against one supplied PDF, including marked answers, Arabic notes as explanations, and embedded figures. The shared conversation reports 43 questions and 43 detected answers for that test; that is a historical report, not a guarantee for other PDF layouts.

5. **Tablet and reading experience — v6.3-in-app / v6.9-filename work**
   The app was adjusted for prolonged use on a 13-inch tablet: card zoom controls were added while preserving the underlying card dimensions, themes were softened, pen controls became dockable, touch targets were enlarged, the top bar could get out of the way while scrolling, Arabic explanations received right-to-left handling, and a next-unanswered control was added. The conversation names the file `QuizBoard_v6-9.html` while saying the app identifies itself as v6.3; filenames and in-app version labels were not always kept in sync.

6. **Shuffle and reset behavior — v7.2 through v7.5**
   Shuffle and an original-order action were requested and added. Reset behavior changed over iterations, with a concern that a reset could erase drawings or favourites unexpectedly. The v7.5 comparison in the conversation reports that shuffle/original-order controls had disappeared and that reset no longer cleared drawings or favourites.

7. **Mobile drawing alignment and recovery — v7.6**
   The reported v7.6 work restored shuffle/original-order behavior, retained the v7.5 changes, and addressed annotation drift on narrow screens. The proposed fix kept a stable logical card layout and replaced geometry-sensitive borders with outlines plus compensating padding. The shared conversation reports testing 755 annotated questions in phone-width browser emulation: 2 shifted cards at 390 px and 4 at 360 px, down from 755 at 390 px in v7.5. This was emulation, not testing on the owner's actual phone or tablet. The owner then requested a checkbox-based reset so each category could be selected separately; v7.6 contains options for answers, drawings, favourites, and order.

## Version archive

All supplied HTML snapshots are retained at the repository root with their original filenames. Parentheses such as `(1)` and `(2)` are part of the supplied filenames and have not been normalized.

The available files are:

- `QuizBoard.html`
- `QuizBoard_v5.html`, `QuizBoard_v5_complete.html`, `QuizBoard_v5_complete-1.html`, `QuizBoard_v5_complete-2.html`
- `QuizBoard_v6-1.html`, `QuizBoard_v6-5.html`, `QuizBoard_v6-7 (1).html`, `QuizBoard_v6-8.html`, `QuizBoard_v6-8 (1).html`, `QuizBoard_v6-9.html`, `QuizBoard_v6-9 (1).html`, `QuizBoard_v6-9 (2).html`, `QuizBoard_v6-9 (3).html`, `QuizBoard_v6-9 (4).html`
- `QuizBoard_v7 (1).html`, `QuizBoard_v7 (2).html`, `QuizBoard_v7 (3).html`, `QuizBoard_v7-1.html`, `QuizBoard_v7.1.html`, `QuizBoard_v7.2.html`, `QuizBoard_v7.3.html`, `QuizBoard_v7.4.html`, `QuizBoard_v7.5.html`, `QuizBoard_v7.5 (1).html`, `QuizBoard_v7.6.html`, `QuizBoard_v7.6 (2).html`

Exact duplicate pairs/groups were identified by SHA-256 and intentionally kept:

- `QuizBoard_v6-8.html` and `QuizBoard_v6-8 (1).html`
- `QuizBoard_v7 (2).html` and `QuizBoard_v7 (3).html`
- `QuizBoard_v7.5.html` and `QuizBoard_v7.5 (1).html`
- `QuizBoard_v7.6.html` and `QuizBoard_v7.6 (2).html`

Other similarly named files have different hashes and are retained as distinct snapshots. The names alone do not establish their exact parent/child relationships, so the archive does not invent a commit-by-commit development history.

## Missing history and confidence

The conversations refer to intermediate versions including v6.2, v6.3, v6.4, and v6.6, but those exact HTML snapshots were not supplied. The owner says they cannot provide them because the files were edited afterward. Their reported changes are summarized above where the conversations support them; the missing files cannot be reconstructed byte-for-byte from those summaries.

The shared chats do not explain every change between v7.1 and v7.5 or every distinct snapshot in the archive. Those differences remain available in the source files for direct comparison and are intentionally not guessed at here.

## Repository notes

- This is a local Git repository prepared for later upload. No remote has been configured and nothing has been pushed.
- The HTML snapshots are kept unchanged; this README is the only added project documentation.
- The shared conversation transcripts and share URLs are not copied into the repository. The history above summarizes their relevant design decisions without embedding the conversations.
