# AI Education Coach — Maarif Model 2026-2027

A single-file, self-contained HTML app that acts as an AI-style study coach aligned with Turkey's "Türkiye Yüzyılı Maarif Modeli" curriculum. It teaches a topic, quizzes the student, and grades the results — either from a built-in curriculum map or from any source material the user supplies.

## Features

- **Curriculum browser**: Select Education Level → Grade → Subject → Topic (`İlkokul`, `Ortaokul`, `Lise`, grades 2–11), based on an embedded curriculum map (`MUFREDAT`).
- **Ready-made lessons**: Topics marked ✅ have a full built-in lesson (concepts, sections, tips, summary) and a question bank.
- **Automatic official-source fetching**: Topics marked 📖 ("MEB Kitabı") are not hard-coded. When selected, the app fetches the matching official MEB curriculum PDF (`KAYNAK_URLS`), locates the relevant section, and generates a lesson and quiz from it automatically — no redirecting the user elsewhere.
- **Bring-your-own-source mode**: Paste text, provide a URL, or upload files (PDF, DOCX, PPTX, XLSX/XLS, CSV, images) and click "Analyze Source Only" to generate a custom lesson and 10-question quiz from that material, independent of the curriculum picker.
- **Client-side file parsing**: Uses `pdf.js`, `mammoth.js`, `SheetJS`, and `JSZip` (all loaded from CDN) to extract text from PDF, Word, Excel, and PowerPoint files directly in the browser.
- **URL fetching with fallbacks**: Tries an optional local backend (`http://localhost:3000`) first, then falls back to a chain of public CORS proxies to fetch external pages or PDFs.
- **Source analysis engine**: A lightweight heuristic parser (`analyzeSource`) that splits source text into sections, sentences, keyword frequencies, and term/definition pairs without any external AI API.
- **Auto-generated quizzes**: Builds fill-in-the-blank, true/false, and term-matching multiple-choice questions directly from the analyzed source (`generateQuestionsFromSource`).
- **Lesson flow**: Setup → Teaching → Quiz → Results, with a visual stepper showing progress.
- **Scoring and error review**: Circular score gauge, pass/fail threshold (target score 90–100), and an expandable breakdown of every wrong answer with the correct answer and explanation.
- **Retry logic**: Failed attempts generate a retry quiz focused on previously missed questions.
- **Gamification**: XP, levels, daily streaks, and unlockable badges, with toast notifications and a confetti celebration on reaching the target score.
- **Resume in progress**: Saves state to `localStorage` so an unfinished lesson or quiz can be resumed after a page reload.
- **Turkish-aware text handling**: Custom normalization, word-boundary regex, and title-casing functions that correctly handle Turkish-specific characters (`ı`, `İ`, `ş`, `ğ`, `ç`, `ö`, `ü`).

## How it works

1. **Pick a topic** from the curriculum, or **add a source** (URL, pasted text, or uploaded file) in the "Add Source" panel.
2. **Start the lesson**: either click "Start Lesson" for a ready curriculum topic, or "Analyze Source Only" for custom material.
3. **Read the lesson**: generated or pre-written content covering objectives, key concepts, sections, tips, and a summary.
4. **Take the quiz**: 10 multiple-choice questions with a live running score.
5. **Review results**: a scored report card with a detailed, collapsible analysis of each incorrect answer, plus XP/streak/badge rewards.
6. **Retry or move on**: retry the same topic (weighted toward previous mistakes) or start a new one.

## Tech stack

Pure HTML/CSS/JavaScript, no build step. External libraries loaded via CDN:
- [pdf.js](https://mozilla.github.io/pdf.js/) — PDF text extraction
- [mammoth.js](https://github.com/mwilliamson/mammoth.js) — DOCX text extraction
- [SheetJS (xlsx)](https://sheetjs.com/) — Excel/CSV parsing
- [JSZip](https://stuk.github.io/jszip/) — PPTX slide text extraction

## Usage

Open the HTML file directly in a browser. No server is required for curriculum-based lessons or pasted/uploaded source analysis. URL fetching works best with the optional local backend running at `http://localhost:3000`, but falls back to public CORS proxies if it's unavailable.

## Notes / limitations

- Public CORS proxies used as a fallback can be unreliable or rate-limited.
- PDF parsing is capped at the first 50 pages per document.
- Question generation is heuristic (keyword/frequency based), not model-based, so quiz quality depends on the clarity and structure of the source text.
- All progress, stats, and badges are stored in the browser's `localStorage` and are local to that browser/device.

## Known issues

This project has some rough edges and will be improved in future versions.
