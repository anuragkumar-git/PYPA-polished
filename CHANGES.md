# Release 1.1 — answer keys, rich formatting, bilingual exams

## PDF extraction (response sheets **and** answer keys)

- **Underline, bold, italic, superscript and subscript are now extracted** and stored as sanitised HTML (`questionHtml`, `optionHtml`). 
  - *Underline*: thin filled or stroked bars under the baseline are mapped onto the characters they cover (a table border under a line is not mistaken for one; a continuous underline stays one `<u>` even across words and wrapped lines).
  - *Bold / italic*: read from the PDF's own font descriptors (`/FontWeight`, `/ItalicAngle`) — necessary because Chrome writes bold as a Type 3 font still named “Roboto-Regular” — and from the font name otherwise. Bold only counts as emphasis when it differs from the block's own weight (a response sheet prints the whole question bold; an answer key prints it regular), so only the odd word is marked.
  - *Superscript / subscript*: previously the superscript glyph was **dropped** from options (`112 cm²` became `112 cm`, `x² − 15x` became `x − 15x`) and subscripts were never handled. They are now detected at page level (smaller run, raised/lowered against a left neighbour) and snapped to the host baseline, so every later stage keeps them.
- **Response-sheet Gujarati text is now exact** (no snapshot fallback). The exact-text reader only looked at the page's own content stream; Chrome puts the text of response sheets inside *form XObjects* (and `/Contents` as an indirect array). The reader now follows `Do` into forms in the same order pdf.js flattens them.
- Response sheets are named after the exam (“GSSSB CBRT Adv 378 CCE 2026 · 18/09/2026 · 9:00 AM – 11:00 AM”) instead of just date and time.
- The review step of the PDF importer shows the formatting it extracted.

## Answer-key import (new, from your `answerKey-importv5`)

- **Add paper → PDF → Answer key**: English + Gujarati questions and options, answer key, sections, passages.
- The Gujarati printing is stored as `translations.gu` on the English question (same field names, so the one shared renderer shows it). Questions that are themselves Gujarati get `lang: "gu"`. Backups made by the prototype (`question_guj_text`, `options_guj_text`, …) are upgraded on import.
- Papers show an **EN + ગુજરાતી** chip; image references inside translations are tracked by backup/export and image clean-up.

## Bilingual exams

- **Exam setup**: a *Language* card (default question language) appears only when the paper has translations; the choice can be remembered per paper.
- **During the exam / review**: an **English | ગુજરાતી** switch in the header (only for bilingual papers). Answers, marks and timers are unaffected; a question without a translation simply stays in its own language.
- **Question bank viewer**: English / ગુજરાતી / Both. Search also covers Gujarati text.
- The editor keeps the Gujarati version untouched when you edit a question (and says so).

## Question bank & exam review

- **Filter chain**: *paper → subject → topic*. Subjects list only what the selected paper contains, topics only what the selected subject contains (both with counts); changing the paper resets subject/topic; a selection that disappears falls back to “all”.
- **★ Star while reviewing an exam**: a *Star question* button in review mode (same bookmark as the question bank); starred questions show up under *Starred*.

## Removed / replaced in this release

| Removed | Why | Replaced by |
|---|---|---|
| Flat prototype fields `question_guj_text`, `options_guj_text`, `question_guj_images`, `hasGujarati`, … | Ad-hoc, duplicated every field | `translations.gu` (read-compatible: old data is upgraded on import) |
| Superscript glyphs being filtered out of option text; the old per-line `sup` guess | Lost content | Page-level script detection (`markScripts`) |
| Snapshot fallback for Gujarati response sheets | Text was garbled because the exact-text reader never reached the form XObjects | Exact text (snapshots remain only when exact text really is unavailable) |
| Unused import `fixIndicVisualOrder` in `extractPaper.js`, commented-out dead block in `toPypa.js` | Dead code | — |

## Known limits

- Formatting is not kept for the *stem* of questions that have a shared passage (the passage is cut out by text), and the Gujarati version cannot be edited in the question editor yet.
- Bold is only recognised when the PDF declares it (descriptor or font name); a faux-bold simulated by stroking glyph outlines in a font that says “regular” cannot be told apart.

---

# What changed in this release

## UI / UX rebuilt

| Before | Now |
|---|---|
| One 5,000-line `App.jsx`, one scrolling page holding import, practice, coverage, manage, analytics | App shell with five destinations (Papers · Questions · Topics · Analytics · Backup): sidebar on desktop, bottom tab bar on phones. Hash routes, so Back/Forward and deep links work and static hosting needs no rewrites. |
| Import options scattered (URL box, HTML file, PDF, JSON/ZIP, manual form in different places) | One **Add paper** dialog with four methods: Response sheet (link or HTML), PDF, Backup file, Create manually. Every method ends in the same preview → import step. |
| Paper = a row of controls inside a long page | Paper library of cards (readiness, attempts, best score, Attempt / Open / More) and a paper page with Questions · Exam history · Details tabs. |
| Inline row expand / edit modes in the question list | List → full-screen-capable viewer (prev/next, ← → keys) → editor dialog. |
| Native `window.confirm` / `alert` | Accessible modals (focus trap, Esc, focus restore), toasts, confirm dialogs. |
| Google-Fonts `@import`, 2,862 lines of stacked CSS overrides | One design system (`index.css`): tokens, light + dark mode, responsive, reduced-motion, print. System font stack, so the PWA is fully offline. |
| Exam palette stacked under the question on phones | Bottom-sheet palette, sticky action bar, sections as tabs. |

## Behaviour fixes found while refactoring

- **Editing an imported question changed nothing visible**: the exam renders `questionHtml` and ignored the edited `question` text. The editor now edits one rich field and writes both.
- **PDF-imported passages were never shown** in the exam (`comprehension` wasn't rendered). Passages now render everywhere.
- **Digialm passages/option images**: passage images shared placeholder numbers with the stem (images lost/mismatched) and option images could show a literal `[[QUESTION_IMAGE_0]]`. The parser now stores the passage separately with its own image namespace, and the renderer never shows raw tokens (older stored records are handled too).
- Typing after an inline image in the editor was impossible (browser caret quirk) — fixed.
- `saveQuestionWithImages` never updated the paper's question count — fixed.
- PDF importer **Cancel** called an undefined `navigate()` (crash) — fixed.
- `skipWaiting` + `registerType: "prompt"` made the update prompt meaningless and could swap code mid-exam. Now an **Update now** toast; the worker waits.
- Papers had no title (the typed ID was the name). Papers now have a `title`; IDs are generated and immutable.
- Exam order depended on string-sorted IDs; it now sorts by `questionNumber`.
- Question/paper counts and best scores were stale after an exam; the library reloads when an exam closes.
- Per-section / overall / no timer is now an explicit choice with validation (previously blank fields silently meant "untimed").
- All images were turned into object URLs for the whole bank at start-up. Images now load lazily per question (the exam pre-loads its paper's images).
- ExamExperience, PDF reader are code-split.

## Removed, and why

| Removed | Why | Replaced by |
|---|---|---|
| **Practice mode / "Start session"** (setup, instant-feedback session, session summary, practice stats) | Redundant with exam simulation (your request). | Exam simulation. Per-question history is derived from submitted exams (Last: correct/wrong, "Last attempt wrong" and "Never attempted" filters). |
| `localStorage` progress store `rrb-je-pyq-progress-v1` (attempts, marks, notes) | Only practice used it. | **Notes → question `notes`** (shown in viewer and exam review) and **"marked" → ★ Starred**, migrated automatically once and then deleted. Practice attempt counters were discarded. |
| "Coverage" panel (Covered / Has errors / Marked) | Derived from the practice store. | Question-bank filters + per-paper readiness bar + Topics page counts. |
| Subject/topic *practice* filters on the home page | Belonged to practice. | Same filters in the Question bank. |
| Typing a **Paper ID** when importing | Confusing; double-served as the name. | Auto-generated ID + editable **Title** (preview step). |
| "Question HTML (advanced)" textarea, separate "Question text" and single-image path fields | Two fields for one thing, raw HTML editing. | Rich editor (bold/italic/underline, x² x₂, lists), figures with "place in text", per-option image. |
| Old JSON/ZIP export (questions + images only) | Lost paper metadata, subjects, marks, history; not tied to the DB version. | Versioned **backup bundle** (v5). Legacy files still import. |
| Dead code: duplicate `saveQuestion`, `getExamAttempts`, `getExamAttemptAnswers`, `ensureQuestionCategories` call sites, `sanitizeQuestionHtml` living in the parser, legacy "session before sectional timing" migration (now: such a saved exam is discarded), unused assets (`hero.png`, `react.svg`, `vite.svg`, `App.css`) | Unused or superseded. | — |
| Files replaced | `src/ExamExperience.jsx` → `features/exam/ExamExperience.jsx`; `src/AnalyticsDashboard.jsx` → `pages/AnalyticsPage.jsx`; `src/App.jsx` split into shell + pages + `state/` + `features/`. | |

## Added

- Full CRUD for papers, questions, subjects and topics (rename merges duplicates and updates questions; delete asks where the questions go), plus delete single exam attempts.
- Star questions; question bank filters; paper readiness at a glance; excluded-question notice in exam setup with a link to fix them.
- Resume banner for an exam in progress; confirmation before replacing it.
- Storage usage / "protect my data" on the Backup page.
- Score-trend chart (inline SVG, no chart dependency).
- Dark mode.

## Database

v4 → **v5**, additive and automatic (index `[paperId+questionNumber]`, `papers.createdAt`, backfill of missing question fields). Subject/topic names are still stored on questions; renames/deletes cascade in one transaction.
No new runtime dependencies were added.

## Things to know

- The icon set is imported from one file (`src/ui/icons.js`); if a lucide-react release renames an icon, that is the only file to edit.
- The `/api/fetch-response` link import needs the Vercel function (use **HTML file** locally).
- Exam setup always works on one paper. Cross-paper "topic practice" is no longer a separate mode; use the Question bank to review by topic.
