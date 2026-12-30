# Development history

This document summarizes the design decisions and reported outcomes in the provided conversations. It is a narrative overview, not a complete source-control history; neutral snapshot IDs do not imply an exact chronology.

## Product goals and early versions

Snapshot 001 began as a single-file MCQ study app. The initial requirements were to import text questions, display them in one scrollable page, give correct/incorrect feedback, show explanations after wrong answers, keep favourites, and support Samsung S Pen writing per question. The first drawing panel was moved onto the question card as a transparent overlay so notes could be written directly over the question.

The next group of snapshots (002-005) developed persistence, favourites, drawing tools, themes, and print/export. Important user-facing decisions included:

- Keep a question's answer and drawing when viewing it in Favourites, and automatically favourite incorrectly answered questions.
- Preserve saved state across reloads and provide explicit data export/import.
- Make the pen colour palette usable on narrow screens and add a toggle for drawing a circle to select an answer.
- Preserve the position and scale of annotations when an explanation changes a card's layout.

## Drawing and print reliability

Several iterations addressed drawing lag, sparse strokes, and alignment changes caused by card resizing. The conversations identify a stable logical card layout as important: changing the card's dimensions or stretching an old canvas can move annotations relative to the text. Later tablet work uses a zoomed wrapper so the card's logical layout can remain stable while its displayed size changes.

Print/export also needed repeated fixes. Reported issues included blank print pages, missing controls, and annotations that shifted or disappeared. The print implementation evolved toward rendering a temporary print area with question-card copies and their annotations, while preserving the layout needed to place each drawing. The discussions also emphasized waiting for the browser's print lifecycle before cleaning up print content.

## PDF question import

PDF import work described as v6.6/v6.7 added PDF.js so marked answers could be read from the PDF rather than guessed from subject knowledge. The extraction work addressed question text, marked options, Arabic side notes as explanations, and figures embedded in the document. It was designed primarily around Microsoft Forms review PDFs; other layouts can require different recognition rules.

The conversations report one historical test with 43 questions and 43 detected answer marks, plus 8 figures and 2 explanations. Those results came from a supplied PDF and are not a compatibility guarantee for other PDFs.

## Tablet reading experience

Snapshots 010-014 correspond to files that previously used the `v6-9` filename family. The shared conversation describes a v6.3-in-app update focused on extended study on a 13-inch tablet:

- Card zoom controls while keeping the underlying card dimensions stable.
- Softer dark and paper/light themes, followed by a blue accent colour.
- Dockable pen tools, larger touch targets, and a top bar that gets out of the way while scrolling.
- Right-to-left explanations and a next-unanswered control.

The conversation explicitly notes that the file name and its in-app version label did not agree. The current document titles identify archive snapshots instead of claiming an inferred release version.

## Shuffle, reset, and mobile drawing — snapshots 019-023

Shuffle and an original-order action were added in the v7 series. Later changes altered reset behavior, and a comparison of v7.2 and v7.5 reported that shuffle/original-order controls had disappeared. The v7.6 work restored those controls and added a reset dialog with separate choices for answers, drawings, favourites, and question order.

Mobile testing also exposed drawing drift when text wrapping, card padding, or border rounding changed the card geometry. The v7.6 approach kept a stable logical card width and used outlines with compensating padding. The conversation reports testing 755 annotated questions in phone-width browser emulation: 2 shifted cards at 390 px and 4 at 360 px, compared with 755 shifted cards at 390 px in v7.5. This was emulation, not testing on the owner's actual phone or tablet.

## Sync exploration

The conversations explored peer-to-peer synchronization, a hosted API, and GitHub Gist storage. The current v7.6 snapshot does not expose active remote synchronization; its startup code only removes remnants of old sync settings. Current data portability is through JSON export/import.

## Missing history and verification limits

The conversations refer to v6.2, v6.3, v6.4, and v6.6 files that are not present as snapshots. The owner could not provide those files because they had been edited afterward. Their reported changes are summarized here, but the source files cannot be reconstructed byte-for-byte from the conversations.

The conversations do not explain every change between v7.1 and v7.5 or every difference among snapshots with similar original filenames. Those changes are intentionally not guessed at. Historical test results above are attributed to the conversations and were not rerun as part of this documentation update.
