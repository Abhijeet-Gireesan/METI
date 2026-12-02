# METI

Evidence-led consulting assessment and development MVP. The candidate interface is in `frontend/`; the Express API and SQLite data layer are in `backend/`. Root scripts run both sides together. Requires Node.js 22.12 or newer.

## Run locally

```sh
npm install
cp backend/.env.example .env
```

Add your Google AI Studio API key to `GEMINI_API_KEY` in the project-root `.env` file. The default model is `gemini-3.5-flash-lite`. Never commit `.env`. This model currently has a free tier with rate limits; Google notes that free-tier content may be used to improve its products. Review Google's current [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) and [terms](https://ai.google.dev/gemini-api/terms) before using real candidate data. METI can also run without a key: it uses labelled local demo follow-ups while AI scoring explains that Gemini is not configured.

```sh
npm run dev
```

Open the Vite URL printed in the VS Code terminal (usually `http://127.0.0.1:5173`; if that port is busy, Vite selects the next available one). The API listens on `http://127.0.0.1:4173`, and Vite proxies `/api` requests to it. Frontend files are in `frontend/`; backend API and server files are in `backend/`. SQLite stays in the project root and is created as `meti.sqlite` on first start. For a production build and Express serving, run `npm run build`, then `NODE_ENV=production npm start`.

## Demo accounts

All seeded demo accounts use `meti-demo-2026`:

| Role | Email |
| --- | --- |
| Candidate | `candidate@meti.demo` |
| Assessor | `assessor@meti.demo` |
| Mentor | `mentor@meti.demo` |
| Administrator | `admin@meti.demo` |

Register a candidate account for a fresh submission. The candidate completes the retail case, with one adaptive follow-up generated from each written answer when Gemini is configured. The candidate reviews and submits all answers; each attempt is stored separately. From results, the candidate can request an evidence-linked Gemini evaluation. An assessor reviews the suggestion and may approve or request revision. Mentor and administrator views are available from their demo accounts.

## Gemini follow-ups and evaluation

Set `GEMINI_API_KEY` in the project-root `.env`; optionally override `GEMINI_MODEL`. METI calls Google's Gemini `generateContent` API from the server with JSON output. The key is never sent to the browser. After explicit consent in the assessment UI, each main answer and case context are sent to Gemini to generate one focused follow-up. Submitted answers and the rubric are sent when the candidate requests scoring. A missing key yields local demo follow-ups and a clear scoring configuration error.

Gemini's competency scores are advisory and evidence-linked. METI validates the response structure and score bounds, saves the evaluation and normalized competency/recommendation records in SQLite, and presents it for human review. The assessor's judgement remains final; no automated hiring decision is made.

## API overview

- Auth: `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`
- Assessments: `GET /api/assessments`, `GET /api/assessments/:id`, `POST /api/assessments/:id/follow-up` (candidate, consent required), `POST /api/assessments` (admin)
- Submissions: `POST /api/submissions`, `GET /api/submissions/:id` (owner or assessor/admin)
- Evaluation: `POST /api/evaluations/generate`, `GET /api/evaluations/:submissionId`
- Assessor: `GET /api/assessor/candidates`, `PUT /api/assessor/reviews/:id`
- Mentor: `GET /api/mentor/candidates`, `PUT /api/mentor/progress/:id`
- Admin: `GET /api/admin/users`, `POST /api/admin/assessments`, `GET /api/admin/reports`

Tokens are signed with `JWT_SECRET`; passwords are bcrypt hashed. API routes enforce role checks and candidate ownership. Database tables include users, candidate profiles, assessments, questions, submissions, evaluations, competency scores, development recommendations, mentor assignments and assessment reviews.

## Notes

Do not use the fallback JWT secret or demo credentials for a public deployment. Assessment data is stored locally in SQLite. Candidate work remains on the assessment page until submission; submissions and AI evaluations persist in the database.
