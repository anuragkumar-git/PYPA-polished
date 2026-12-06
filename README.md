# PYPA — Previous-Year Paper Attempts

Practise previous-year papers in a real CBT-style exam interface, **offline**, with **your own papers**, and
analyse every attempt. Everything is stored privately in your browser (IndexedDB) — there is no account and no
server holding your data.

## What you can do

| Area | |
|---|---|
| **Papers** | One place for your library. **Add paper** brings papers in from a Digialm/TCS iON response-sheet link, a saved response-sheet HTML file, a response-sheet PDF, a **bilingual answer-key PDF**, a PYPA backup / legacy questions file, or by creating one manually. |
| **Paper page** | Questions, exam history and details for one paper. Full CRUD on the paper and on each question. |
| **Question bank** | All questions across papers. Filters are a chain — **paper → subject → topic** (each list only offers what exists above it, with counts) — plus status (ready / needs review / starred / never attempted / last attempt wrong). Questions are drawn with the same renderer the exam uses; bilingual questions have an English / ગુજરાતી / Both switch. |
| **Exam simulation** | Overall or per-section timers, section navigation rules, marking scheme, palette, mark-for-review, auto-submit, resume after closing the tab, and a full review mode (where questions can be ★ starred). Bilingual papers get a default-language choice in setup and an English ⇄ ગુજરાતી switch during the exam. |
| **Subjects & topics** | Create, rename (merges duplicates) and delete; every question is updated. |
| **Analytics** | Score trend, subject/topic accuracy, time per question, attempt history, review any past attempt. |
| **Backup & data** | Versioned backup bundle (papers, questions, images, subjects, exam history), restore, storage info, reset. |

## Run it

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build (PWA, offline-ready)
npm run lint
```

The *response-sheet link* import calls `/api/fetch-response` (a Vercel serverless function in `api/`) because
Digialm does not allow browser cross-origin requests. It works on a Vercel deployment; locally use **HTML file**
instead (or run `vercel dev`).

## Project layout

```
api/fetch-response.js        serverless proxy for Digialm links
src/
  db.js                      the only module that talks to IndexedDB (Dexie, schema v5)
  lib/
    schema.js                canonical question/paper shape, normalisation, readiness rules
    richText.js              HTML sanitising / plain-text helpers
    importers.js             response-sheet + PDF  ->  "draft" (one shape for every importer)
    bundle.js                backup export, backup + legacy import
    imageStore.js            lazy, ref-counted object-URL cache for stored images
  state/                     LibraryContext (data + actions) and a tiny hash router
  components/
    QuestionView.jsx         THE question renderer (exam, review and question bank)
    RichTextField.jsx        contenteditable editor producing that renderer's html
  features/
    papers/                  AddPaperDialog (single import entry point), paper form
    questions/               QuestionBrowser, QuestionViewer, QuestionEditor
    exam/                    ExamExperience, examStorage
  pages/                     Papers, PaperDetail, Questions, Topics, Analytics, Backup
  pdfImport/                 PDF -> paper pipeline (see its README)
  ui/                        Modal, toasts, confirm dialogs, menus, form primitives, icons
```

## Data model (database v5)

Tables: `papers`, `questions`, `images`, `categories`, `testAttempts`, `testAttemptAnswers`.
v5 is additive over v4 (a `[paperId+questionNumber]` index, `papers.createdAt`, and a one-time backfill of
`title`, `questionImages`, `optionHtml`, `optionImageSources`, `comprehensionImages`, `starred`).

A question record (written identically by every importer and by the editor):

```
id, paperId, questionNumber, subject, topic,
question            plain text            questionHtml   sanitised rich html (optional)
questionImages[]    image paths           [[QUESTION_IMAGE_n]] tokens in questionHtml place them inline
comprehension / comprehensionHtml / comprehensionImages[]     shared passage ([[PASSAGE_IMAGE_n]])
options[4]          text (or an image path for image-only options)
optionHtml[4]       rich html (optional)  optionImageSources[4]   one image per option
correctAnswerIndex  0..3                  notes   explanation     starred   bookmark
practiceReady / visualReviewNeeded / reviewReasons[]     exam eligibility (kept for backward compatibility)
lang                "en" | "gu"  language of the fields above
translations.gu     { question, questionHtml, questionImages[], options[4], optionHtml[4], optionImageSources[4] }
                    the Gujarati printing of an English question (answer-key imports); same field names, so the renderer is reused
```

Rich text: `questionHtml` / `optionHtml` / `comprehensionHtml` hold only `b i u sup sub br` (and lists/tables), sanitised on every import.

Backup bundle: `manifest.json` (`format: "pypa-bundle"`, `version: 5`) + `data/*.json` + `blobs/<paper>/<image path>`.
Older `questions.json` arrays / ZIPs are still accepted on import.

See `CHANGES.md` for what changed in this release and why.
