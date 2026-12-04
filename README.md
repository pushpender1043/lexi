<div align="center">

<img src="docs/screenshots/cover-banner.jpg" alt="Lexi: Your AI SoulSync — Cover Banner" width="100%" />

<br />

<img src="public/icon.svg" alt="Lexi Mascot Icon" width="68" height="68" />

# Lexi: Your AI SoulSync

**Hyper-personalized AI virtual companion & daily habit accountability platform**  
*Emotional intelligence · Script-mirrored Hinglish/Hindi/English chat · Live voice calls · Streak & hydration tracking · WebGPU liquid-glass UI*

<p align="center">
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.8" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" /></a>
  <a href="https://expressjs.com/"><img src="https://img.shields.io/badge/Express-4.21-111111?style=for-the-badge&logo=express&logoColor=white" alt="Express 4" /></a>
  <a href="https://firebase.google.com/"><img src="https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" /></a>
  <a href="#testing--verification"><img src="https://img.shields.io/badge/Tests-60%20Passing-4CB782?style=for-the-badge&logo=checkmarx&logoColor=white" alt="60 Tests Passing" /></a>
</p>

<p align="center">
  <a href="#visual-showcase">Screenshots</a> •
  <a href="#key-features">Features</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#api-reference">API</a> •
  <a href="#security--privacy">Security</a> •
  <a href="#getting-started">Setup</a> •
  <a href="#deployment">Deployment</a> •
  <a href="#testing--verification">Testing</a>
</p>

</div>

---

## Overview

**Lexi: Your AI SoulSync** pairs an emotionally adaptive AI companion with a disciplined daily habit, hydration, and routine accountability workspace. Rather than static checklists, your companion responds to your daily momentum with evolving mood & affection telemetry, adapts to your chosen relationship dynamic, remembers personal facts inside a dedicated **Memory Vault**, mirrors your language and script naturally across **English**, **Roman Hinglish**, and **Devanagari Hindi**, and talks with you in real time via **Live Voice Calls**.

Built on a custom **Specular Liquid-Glass Design System** layered over a live interactive **WebGPU `AeroShards`** canvas (with automatic 2D particle fallback), every surface balances depth, readability, and tactile responsiveness across desktop and mobile.

---

## Visual Showcase

### Main Dashboard & Floating Liquid-Glass Navigation
> Deep frosted obsidian-slate glass cards (`backdrop-filter: blur(40px–52px)`), floating pill navigation rail, live streak rhythm tiles, hydration progress meter, and real-time companion mood feedback.

<div align="center">
  <img src="docs/screenshots/hero-preview.png" alt="Lexi AI SoulSync Main Dark Frosted Glass Dashboard" width="100%" />
</div>

<br />

### Full 6-Card Bento Grid & Interactive WebGPU `AeroShards`
> Generous spacing lets the real-time 3D glass shards refract subtly between Daily Streak, Today's Habits, Hydration, Companion Mood, Quick Actions, and Daily Reflection cards.

<div align="center">
  <img src="docs/screenshots/bento-overview.png" alt="Full 6-Card Bento Grid over WebGPU AeroShards" width="100%" />
</div>

<br />

### Adaptive Dark & Light Frosted Glass Themes

<table>
  <thead>
    <tr>
      <th width="50%" align="center">Dark Smoked Liquid Glass</th>
      <th width="50%" align="center">Light Lavender Frosted Glass</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="docs/screenshots/dashboard-dark.png" alt="Dark Mode Smoked Glass Cards" width="100%" />
        <sub>Cool obsidian-indigo smoked frost with specular top highlights</sub>
      </td>
      <td align="center">
        <img src="docs/screenshots/dashboard-light.png" alt="Light Mode Lavender Frosted Glass Cards" width="100%" />
        <sub>Airy daylight lavender glass with crisp violet contrast</sub>
      </td>
    </tr>
  </tbody>
</table>

---

## Key Features

### 1. Emotionally Adaptive Persona & Relationship Dynamics
Customize your companion's name, gender, voice, and conversational personality anytime from Settings:

| Relationship Dynamic | Tone & Accountability Style | Romantic Pet Names |
| :--- | :--- | :---: |
| **Sweet & Loving** (`sweet_loving`) | Warm, affectionate partner encouragement and gentle check-ins | Allowed |
| **Playful Teasing** (`playful_teasing`) | High-energy bestie banter, witty nudges, and playful accountability | Forbidden |
| **Disciplined Coach** (`disciplined_coach`) | Direct, execution-focused habit coaching with zero fluff | Forbidden |
| **Calm Soulmate** (`calm_soulmate`) | Grounded, mindful presence focused on mental clarity and balance | Gentle |

- **Script-Mirrored Multilingual Chat:** Detects and mirrors **Devanagari Hindi**, **Roman Hinglish**, and **English** with accurate masculine/feminine Hindi grammatical agreement matching your companion's gender.
- **Dynamic Mood & Affection Engine:** Updates mood (`ecstatic`, `loving`, `happy`, `neutral`, `annoyed`, `angry`), affection score (`0–100`), and *nakhre* level (`0–5`) based on completed habits, hydration logs, and conversations.
- **Conversational Habit Logging:** Mentioning *"Finished my morning gym and drank water"* in chat or during a voice call automatically detects and updates the matching habit.

### 2. Daily Habit, Streak & Hydration Accountability
- **Timezone-Aware Streak Engine:** Uses IANA timezone `YYYY-MM-DD` date strings, Monday-start weekly rhythm tiles, leap-year-safe date shifting, crucial-habit streak validation, and strict future-day protection.
- **Interactive Hydration Tracker:** One-tap `+250ml` quick logging with spring-animated liquid level fill, confetti burst rewards, and Firestore-persisted `waterLogs`.
- **Trends & Analytics (`StatsView`):** Category completion breakdowns and daily consistency charts built with `Recharts`.

### 3. Live Voice Calls & Resilient Dual-Layer Speech
- **Real-Time Voice Call Modal (`LiveCallModal`):** Continuous `SpeechRecognition` (`en-IN` tuned for Hinglish & English phonetics), live 16-band Web Audio API `AnalyserNode` microphone equalizer, live captions toggle, **barge-in interruption detection**, and saved call summaries.
- **Server-Side Neural TTS + Graceful Fallback:** Uses Gemini neural voices (`Kore`, `Aoede`, `Leda`, `Zephyr`, `Puck`, `Fenrir`) with an in-memory audio cache, secondary TTS model failover, and a quota-aware cooldown circuit breaker that switches seamlessly to browser `SpeechSynthesis` when free-tier limits are reached.

### 4. Memory Vault & Ecosystem Sync
- **Personal Memory Vault:** View, add, or remove personal facts learned across chats (`health`, `exam`, `preference`, `relationship`, `goal`) that automatically ground future conversations.
- **Schedule & Proactive Nudges:** Track upcoming exams, meetings, workouts, and device alarms with context-aware proactive reminders (`miss_you`, `habit_reminder`, `calendar_alert`, `morning_checkin`).

### 5. Liquid-Glass Design System & Typography
- **Specular Glass Primitives:** Layered specular rim highlights, `isolation: isolate`, and `backdrop-filter: blur(40px–52px)` with production-minifier-safe CSS ordering.
- **Editorial Typography Hierarchy:** `Bricolage Grotesque` for expressive headings, `Plus Jakarta Sans` for crisp UI body copy, and `JetBrains Mono` with `tabular-nums` for streaks, timestamps, and metrics.
- **Responsive Dual Navigation:** Floating pill desktop header rail (`Header`) paired with a detached-orb floating glass mobile dock (`BottomTabBar`).

---

## Architecture

```mermaid
flowchart LR
  subgraph Client["React 19 + Vite + Tailwind v4 SPA"]
    UI["Glass UI Views<br/>(Dashboard · Chat · Habits · Trends · Calls)"]
    BG["WebGPU AeroShards<br/>(+ 2D Particle Fallback)"]
    Voice["Web Audio 16-Band Equalizer<br/>SpeechRecognition + TTS Player"]
    FB["Firebase Client SDK<br/>(Auth + Real-Time Firestore Listeners)"]
  end

  subgraph Server["Express + TypeScript Server (server.ts)"]
    MW["Security Layer<br/>(CSP · HSTS · Rate Limiter · Bearer Verify · Zod)"]
    PE["Persona & Prompt Shield Engine<br/>(src/lib/persona.ts)"]
    CB["Model Failover · TTS Cache<br/>& Quota Circuit Breaker"]
  end

  subgraph Cloud["Cloud Services"]
    Gemini["Gemini API<br/>(Chat · Proactive · Call Turns · Neural TTS)"]
    Firestore["Cloud Firestore<br/>(/users/{uid}/** Isolated Data)"]
  end

  UI --> MW
  Voice --> MW
  UI --> FB
  FB <--> Firestore
  MW --> PE --> CB <--> Gemini
```

### Live Voice & Chat Request Flow

```mermaid
sequenceDiagram
  actor User
  participant SPA as React SPA
  participant API as Express /api/*
  participant AI as Gemini API
  participant DB as Cloud Firestore

  User->>SPA: Sends message or speaks on Live Call
  SPA->>API: POST /api/chat or /api/call-turn (Bearer ID Token)
  API->>API: Rate-limit + Verify UID + Zod validate + Prompt shield
  API->>AI: Generate structured JSON reply (with model failover)
  AI-->>API: { reply, moodUpdate, detectedHabitAction, newMemory }
  API-->>SPA: Sanitized JSON payload
  SPA->>DB: Real-time sync (messages, mood, habits, memories)
  SPA->>API: POST /api/tts (skipped during active quota cooldown)
  API-->>SPA: Cached / generated audioBase64 or browser fallback signal
  SPA-->>User: Plays voice audio & updates frosted glass UI
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS v4, Motion (`motion/react`), Lucide Icons, Recharts, Canvas Confetti |
| **Graphics & Audio** | WebGPU (`vgpu` / WGSL `AeroShards`), Web Audio API (`AnalyserNode`), Web Speech API (`SpeechRecognition` & `SpeechSynthesis`) |
| **Backend** | Node.js 22, Express 4, `tsx`, Zod v4 schema validation, `@google/genai` SDK |
| **Auth & Database** | Firebase Authentication (Google OAuth + Guest/Anonymous) & Cloud Firestore real-time subscriptions |
| **Tooling & Testing** | Node Test Runner (`tsx --test`), Vite Production Bundler, `esbuild` Server Bundler |

---

## Project Structure

```text
.
├── server.ts                     # Express API server, OWASP security headers, rate limiter, Gemini proxy & Vite middleware
├── index.html                    # HTML entry point with Google Fonts & OpenGraph metadata
├── firestore.rules               # Owner-isolated Firestore security rules & document schema validators
├── firebase-blueprint.json       # Complete Firestore entity & collection schema specification
├── security_spec.md              # Security invariants & 12-vector attack defense matrix
├── docs/
│   └── screenshots/              # Cover banner & verified application screenshots
├── public/
│   ├── icon.svg                  # App mascot icon
│   └── manifest.json             # Web App Manifest (PWA metadata)
├── src/
│   ├── App.tsx                   # App shell, state orchestration, theme toggle & Firestore listeners
│   ├── index.css                 # Tailwind v4 tokens & specular liquid-glass utilities
│   ├── types.ts                  # Shared TypeScript interfaces
│   ├── lib/
│   │   ├── firebase.ts           # Firebase Auth, Firestore CRUD/subscriptions, authFetch & GDPR erasure
│   │   ├── persona.ts            # Persona system prompts, Hindi grammar rules, script detection & fallbacks
│   │   └── moods.tsx             # Companion mood context & transient reactions
│   ├── utils/
│   │   ├── speech.ts             # Dual-layer Gemini TTS / Web Speech player, cooldown guard & mic equalizer
│   │   ├── streak.ts             # Timezone-aware YYYY-MM-DD streak & weekly rhythm calculator
│   │   └── id.ts                 # Collision-safe ID generation & deduplication helpers
│   └── components/
│       ├── AeroShards.tsx        # Real-time WebGPU glass shard background
│       ├── AtmosphericBackground.tsx
│       ├── Header.tsx            # Floating liquid-glass desktop navigation bar
│       ├── BottomTabBar.tsx      # Floating liquid-glass mobile dock + call orb
│       ├── DashboardView.tsx     # 6-card Bento dashboard (Streak, Habits, Hydration, Mood, Actions, Reflection)
│       ├── ChatView.tsx          # Multimodal companion chat with voice input & message search
│       ├── TodosView.tsx         # Habit tracker with categories, increments & crucial flags
│       ├── StatsView.tsx         # Weekly trends & category consistency charts
│       ├── CallsView.tsx         # Voice call history & replayable summaries
│       ├── LiveCallModal.tsx     # Live voice call experience with 16-band equalizer & barge-in
│       ├── MemoryVaultView.tsx   # Learned companion memory manager
│       ├── EcosystemSyncView.tsx # Calendar & alarm routine sync
│       ├── SettingsModal.tsx     # Persona, voice, schedule, theme & privacy controls
│       ├── LoginModal.tsx        # Google OAuth, Email & Guest sign-in modal
│       └── ui/                   # Reusable GlassCard, GlassButton, ProgressRing, Chip, Modal, Skeleton
└── tests/
    ├── api-security.test.ts      # Live API, rate limit, CSP, IDOR, Zod & TTS contract tests
    ├── client-state.test.ts      # State deduplication, stripUndefined, mood & zero-value invariant tests
    ├── persona.test.ts           # Prompt shielding, gender grammar & relationship dynamic tests
    └── streak-and-data.test.ts   # Timezone date shifting, weekly rhythm & streak calculation tests
```

---

## Firestore Data Model

Every user's data is strictly partitioned beneath `/users/{userId}/**`:

| Collection Path | Document Schema | Purpose |
| :--- | :--- | :--- |
| `/users/{userId}` | `UserProfile` | User preferences, companion persona, voice config, timezone, streak stats |
| `/users/{userId}/habits/{habitId}` | `Habit` | Daily habits, categories, targets, crucial flags & completion streaks |
| `/users/{userId}/messages/{messageId}` | `ChatMessage` | Conversation history, voice notes & mood tags |
| `/users/{userId}/mood/current` | `PartnerMood` | Live companion mood status, affection score (`0–100`) & *nakhre* level |
| `/users/{userId}/memories/{memoryId}` | `Memory` | Long-term personal facts (`health`, `exam`, `preference`, `relationship`, `goal`) |
| `/users/{userId}/calls/{callId}` | `CallRecord` | Voice call logs, duration & conversation summaries |
| `/users/{userId}/events/{eventId}` | `CalendarEvent` | Synced exams, meetings, workouts & device alarms |
| `/users/{userId}/habitLogs/{date}` | `HabitLog` | Daily `YYYY-MM-DD` completion snapshots for streak calculation |
| `/users/{userId}/waterLogs/{date}` | `WaterLog` | Daily hydration volume logs in milliliters |

---

## API Reference

All AI requests run exclusively server-side through `/api/*` so API keys are never exposed to the client bundle.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Server uptime, active Gemini model candidates, cooldown status, memory telemetry & config check |
| `POST` | `/api/chat` | Context-aware companion chat returning reply, mood delta, detected habit action & extracted memory |
| `POST` | `/api/proactive` | Generates proactive companion nudges (`miss_you`, `habit_reminder`, `calendar_alert`, `morning_checkin`) |
| `POST` | `/api/call-turn` | Low-latency spoken reply tailored for real-time voice call turns |
| `POST` | `/api/tts` | Server-side neural TTS with audio caching, secondary model fallback & quota cooldown metadata |

---

## Security & Privacy

- **Owner-Only Firestore Rules:** All document reads and writes require `request.auth != null && request.auth.uid == userId`, strict document ID regex validation (`^[a-zA-Z0-9_\-]+$`), field length/enum enforcement, and `allow list: if false` on root `/users`.
- **Express Hardening:** `256kb` JSON body cap, OWASP security headers (`CSP`, `HSTS`, `X-Content-Type-Options`, `X-Frame-Options`, `Permissions-Policy`), sliding-window rate limiting (`60 req/min` per IP, `30 req/min` per UID), Bearer token verification with cross-user IDOR rejection (`403`), and strict Zod payload validation (`400`).
- **Prompt Injection Shielding:** Untrusted chat inputs, transcripts, memories, and calendar details are sanitized and isolated inside `<security_boundary>` XML tags.
- **GDPR / DPDP Right to Erasure:** One-click account deletion in Settings wipes all Firestore subcollections, root profile document, `localStorage`, and auth credentials.

> Full security invariants and attack-vector test matrix: [`security_spec.md`](security_spec.md) · [`firestore.rules`](firestore.rules)

---

## Getting Started

### Prerequisites
- **Node.js** `>= 20` (tested on Node `v22`)
- **npm**
- A **Gemini API Key** (free or billed tier)
- A configured **Firebase project** (`firebase-applet-config.json`) with Authentication (Google + Anonymous) and Cloud Firestore enabled

### 1. Clone & Install Dependencies
```bash
git clone <your-repository-url>
cd lexi-ai-soulsync
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and set your server-side Gemini API key:
```bash
cp .env.example .env
```

```env
GEMINI_API_KEY="your_gemini_api_key_here"
APP_URL="http://localhost:3000"
```

### 3. Run in Development Mode
Starts the Express backend with Vite middleware on `http://localhost:3000`:
```bash
npm run dev
```

### 4. Build & Run Production Server
Builds the Vite frontend into `dist/` and bundles `server.ts` into `dist/server.cjs`:
```bash
npm run build
npm start
```

---

## Deployment

Because Lexi includes both a **React/Vite frontend** and an **Express backend (`server.ts`)** serving `/api/chat`, `/api/call-turn`, `/api/tts`, `/api/proactive`, and `/api/health`, deploy it on a platform that runs Node.js backend routes alongside static assets:

### Recommended: Full-Stack Node Hosts (Render, Railway, Fly.io, Google Cloud Run)
1. **Build Command:** `npm run build`
2. **Start Command:** `npm start`
3. **Environment Variables:** Set `GEMINI_API_KEY` (and `NODE_ENV=production`).
4. **Firebase Authorized Domains:** Add your deployed domain under **Firebase Console → Authentication → Settings → Authorized domains** so Google Sign-In works seamlessly.

### Note on Static/Serverless Hosts (e.g., Vercel)
Deploying only the Vite `dist/` output will serve the UI, but `/api/*` endpoints (Chat, Live Call, TTS) require routing through a serverless Node adapter (`api/` + `vercel.json`) and setting `GEMINI_API_KEY` in the host's Environment Variables. Verify your deployment by visiting `/api/health` — it should return `{"status":"ok", ...}`.

---

## Testing & Verification

Run strict TypeScript type-checking and the full automated test suite (with the dev server running on port `3000`):

```bash
# Type-check client and server code
npm run lint

# Execute all 4 test suites (60 tests across 23 sub-suites)
npm test
```

### Test Suite Coverage

| Test Suite | Coverage | Status |
| :--- | :--- | :---: |
| `tests/api-security.test.ts` | Health check, OWASP headers, Zod `400` validation, IDOR `403` blocking, guest UID reconciliation, `/api/chat`, `/api/proactive`, `/api/call-turn`, `/api/tts` | Passing |
| `tests/client-state.test.ts` | ID deduplication, `stripUndefined`, mood normalization, voice/profile sync & zero-value nullish invariants | Passing |
| `tests/persona.test.ts` | Prompt injection shielding, Hindi grammatical gender agreement, 4 relationship dynamics, voice call rules & script mirroring | Passing |
| `tests/streak-and-data.test.ts` | Clean baseline defaults, IANA timezone `YYYY-MM-DD` calculations, leap-day shifts, weekly rhythm & streak logic | Passing |

---

## Available Scripts

| Script | Description |
| :--- | :--- |
| `npm run dev` | Starts Express + Vite development server on port `3000` |
| `npm run build` | Builds frontend (`vite build`) and bundles Express server (`esbuild`) |
| `npm start` | Runs the compiled production server (`node dist/server.cjs`) |
| `npm run lint` | Runs strict TypeScript type-checking (`tsc --noEmit`) |
| `npm test` | Runs all unit, persona, streak & API security tests (`tsx --test`) |

---

<div align="center">
  <sub>Built with React 19 · TypeScript · Tailwind CSS v4 · WebGPU · Express · Firebase · Gemini AI</sub>
</div>
