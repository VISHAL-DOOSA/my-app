# Marginalia — AI Study Assistant for Engineering Students

A React + Firebase + Gemini app: upload lecture notes or a textbook PDF, then ask
questions with page references, generate a 10-question quiz, build flashcards,
review study history by subject, and browse a shared library of classmates' notes.

## Stack
- **React 18 + Vite + Tailwind** — frontend
- **Firebase Auth** — email/password + Google sign-in
- **Firestore** — user roles, document metadata, Q&A history, shared library, upvotes
- **Firebase Storage** — PDF file storage
- **Gemini API** (`gemini-1.5-flash`) — reads the PDF directly and returns
  structured JSON (answers + page refs, quizzes, flashcards)

## Feature → file map
| Feature | File(s) |
|---|---|
| 1. Upload PDF → Firebase Storage | `src/components/PDFUploader.jsx` |
| 2. Ask questions with page refs | `src/pages/DocumentView.jsx`, `src/lib/gemini.js` (`askQuestion`) |
| 3. Generate 10-MCQ quiz | `src/pages/Quiz.jsx`, `src/lib/gemini.js` (`generateQuiz`) |
| 4. Flashcard mode | `src/pages/Flashcards.jsx`, `src/lib/gemini.js` (`generateFlashcards`) |
| 5. Study history per subject | `src/pages/History.jsx` (reads `sessions` collection) |
| 6. Difficulty (easy/medium/hard) | difficulty selector in `DocumentView.jsx`, piped into every Gemini prompt |
| 7. Shared library + upvotes | `src/pages/SharedLibrary.jsx`, publish button in `Dashboard.jsx` |
| Roles: student / moderator | `src/context/AuthContext.jsx`, `src/pages/Moderator.jsx`, `firestore.rules` |

## Setup

### 1. Firebase project
1. Create a project at console.firebase.google.com.
2. Enable **Authentication** → Email/Password and Google sign-in.
3. Enable **Firestore** (production mode) and **Storage**.
4. Deploy the included rules:
   ```
   firebase deploy --only firestore:rules,storage:rules
   ```
5. Copy your web app's config into `.env` (see `.env.example`).

### 2. Gemini API key
Get a key at aistudio.google.com/app/apikey and add it as `VITE_GEMINI_API_KEY`
in `.env`.

> **Before shipping this beyond a class project:** the Gemini key is currently
> called from the browser, which exposes it in devtools. Move the body of
> `callGemini()` in `src/lib/gemini.js` into a Firebase Cloud Function and call
> that function from the client instead, so the key never reaches the browser.

### 3. Install and run
```bash
npm install
cp .env.example .env   # then fill in your keys
npm run dev
```

### 4. Assign a moderator
New accounts default to the `student` role. To promote someone: open Firestore
console → `users/{uid}` → set `role` to `"moderator"`. They'll see a
"Moderate" tab in the nav on next load.

## Data model
- `users/{uid}` — `{ email, displayName, role, createdAt }`
- `documents/{id}` — `{ ownerId, name, subject, storagePath, downloadURL, uploadedAt }`
- `sessions/{id}` — `{ ownerId, documentId, subject, question, answer, pageReferences, difficulty, createdAt }`
- `sharedLibrary/{id}` — `{ documentId, ownerId, ownerName, name, subject, downloadURL, upvotes, upvotedBy[], status, publishedAt }`

## Known limitations / next steps
- Gemini is called client-side (see security note above) — fine for a course
  project, move server-side before any real deployment.
- Large PDFs (>~20MB) are sent inline to Gemini on every question; for bigger
  textbooks, switch to the Gemini File API (upload once, reference by file ID)
  instead of re-encoding to base64 per request.
- No offline support / caching of quiz or flashcard results — regenerating a
  quiz calls Gemini again. Could cache generated quizzes/flashcards in
  Firestore under the document.
- No pagination on the shared library list.
