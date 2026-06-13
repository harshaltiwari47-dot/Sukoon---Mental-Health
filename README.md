# 🌿 Sukoon — Mental Wellness Companion

> *سکون* — "peace, calm"

An empathetic AI-powered mental wellness companion for Indian students preparing for NEET, JEE, CUET, CAT, GATE, and UPSC. Built for the **PromptWars** challenge (Google for Developers × Build with AI).

---

## What it does

| Challenge requirement | Sukoon feature |
|---|---|
| GenAI analyses **open-ended daily journaling** | `/api/analyze` with Gemini structured extraction |
| Analyses **mood logs** | Self-reported mood + AI-inferred mood divergence |
| Uncovers **hidden stress triggers** | `triggers[]` with text evidence per entry |
| Surfaces **emotional patterns standard trackers miss** | Weekly `gemini-2.5-pro` digest + Patterns dashboard |
| **Conversational AI** support | Streaming Companion chat |
| **Real-time, tailored coping strategies** | Per-entry coping action card |
| **Adaptive mindfulness exercises** | Safe-coping allowlist, sized to available minutes |
| **Motivational encouragement** | Empathetic replies + non-shaming streaks |
| **Safely** as companion | Full Safety Charter: crisis routing, no diagnosis |
| Audience: **NEET/JEE/CUET/CAT/GATE/UPSC** | Exam type in profile drives prompt context |

---

## Tech stack

- **Next.js 14** (App Router, TypeScript strict mode)
- **Tailwind CSS** for styling
- **Firebase Auth** (Google sign-in) + **Cloud Firestore** (per-user data isolation)
- **Gemini API** — `gemini-2.5-flash` for per-entry analysis + chat; `gemini-2.5-pro` for weekly digest
- **Recharts** for mood trend + trigger frequency charts
- **Zod** for all API input validation

---

## Quick start

### 1. Prerequisites
- Node.js 18+
- A [Firebase project](https://console.firebase.google.com) with Auth + Firestore enabled
- A [Gemini API key](https://aistudio.google.com/app/apikey)

### 2. Clone and install
```bash
git clone <your-repo>
cd sukoon
npm install
```

### 3. Set up environment variables
```bash
cp .env.local.example .env.local
```
Edit `.env.local` with your Firebase and Gemini credentials (see comments in the file).

### 4. Deploy Firestore security rules
```bash
npm install -g firebase-tools
firebase login
firebase use <your-project-id>
firebase deploy --only firestore:rules
```

### 5. Run locally
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

### 6. Run tests
```bash
npm test
```

### 7. Deploy to Firebase App Hosting
```bash
firebase deploy
```

---

## Project structure

```
sukoon/
├── types/              # Shared TypeScript types (Profile, JournalEntry, EntryAnalysis…)
├── lib/
│   ├── crisis.ts       # Two-layer crisis detection + India helplines
│   ├── gemini.ts       # Gemini client, model constants, safety guards
│   ├── schemas.ts      # Zod validation schemas for all API routes
│   ├── firebase-client.ts   # Client-side Firebase (auth + db)
│   ├── firebase-admin.ts    # Server-only Admin SDK
│   ├── firestore-converters.ts  # Typed Firestore converters
│   ├── auth-server.ts       # Token verification for route handlers
│   ├── rate-limit.ts        # Per-uid rate limiting
│   └── utils.ts             # Helpers: dates, mood labels, week ID
├── components/
│   ├── AuthProvider.tsx      # Auth context
│   ├── NavBar.tsx            # Bottom navigation
│   ├── CrisisCard.tsx        # Crisis resource card (role="alert")
│   ├── CopingCard.tsx        # Coping action card
│   ├── MoodSelector.tsx      # Accessible radio-group mood picker
│   └── ui/                  # Button, Card, Textarea primitives
├── app/
│   ├── page.tsx              # Landing + Google sign-in
│   ├── onboarding/           # Exam type, exam date, safety consent
│   ├── api/
│   │   ├── analyze/          # Per-entry Gemini analysis (flash)
│   │   ├── chat/             # Streaming companion chat
│   │   ├── weekly-digest/    # Weekly pattern digest (pro) with caching
│   │   ├── export/           # Export user data as JSON
│   │   └── delete-account/   # Full account deletion
│   └── (app)/
│       ├── today/            # Journal entry + AI response
│       ├── companion/        # Streaming chat
│       ├── patterns/         # Charts + weekly digest
│       └── settings/         # Helplines, export, delete
├── __tests__/
│   ├── crisis.test.ts        # Crisis detector unit tests (positive + negative + edge)
│   ├── schemas.test.ts       # Zod schema validation tests
│   ├── analyze-route.test.ts # Route integration tests (Gemini mocked)
│   └── gemini-guards.test.ts # Diagnosis/medication guard tests
├── firestore.rules           # Per-user isolation rules
├── firebase.json             # Firebase hosting config
└── .env.local.example        # Environment variable template
```

---

## Safety charter

Sukoon implements the full Safety Charter:

1. **Companion, not clinician** — disclaimer on every surface + consent gate at onboarding
2. **Two-layer crisis detection** — keyword regex pre-screen + model `riskLevel` field
3. **Crisis response** — India helplines (Tele-MANAS, KIRAN, iCall, AASRA, Vandrevala) rendered by the app, not the model
4. **No diagnosis / no meds** — model instructed + post-response guard strips forbidden content
5. **No harmful coping** — safe allowlist (breathing, grounding, movement, hydration, micro-breaks)
6. **Privacy** — Firestore per-user rules, export + delete actions, no analytics on entry text
7. **Gentle, not shame-based** — missed days say "welcome back", not "you broke your streak"

---

## Security

- `GEMINI_API_KEY` and Firebase Admin credentials are **server-only** — never in client bundles
- Every API route verifies the Firebase ID token
- Journal text is passed as **untrusted data content**, never interpolated into system instructions
- Per-uid rate limiting (30 req/min) on `/api/analyze` and `/api/chat`
- Input length caps + Zod validation on all routes
- CSP headers configured in `next.config.ts`

---

## Demo script (2-minute pitch)

1. Open Today, type: *"3 mocks this week, my friend scored 40 marks higher, slept only 4 hours"*
2. Show Sukoon naming the specific trigger (peer comparison + sleep deprivation) + a 3-min coping action
3. Flip to Patterns → "Sukoon noticed your dips cluster on mock-test days" — the pattern reveal
4. Show the crisis card on a test entry to prove responsible design
5. Close: *"A tracker stores a number. Sukoon reads the story behind it — and stays with the student."*
