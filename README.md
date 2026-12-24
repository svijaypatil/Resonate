# RESONATE

![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=google%20gemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logo=groq&logoColor=white)
![TanStack Query](https://img.shields.io/badge/-TanStack%20Query-FF4154?style=for-the-badge&logo=react-query&logoColor=white)

A private, AI-powered voice diary. Record your thoughts, let the backend transcribe and analyze them in the background, and track your mood and goals over time.

## 📖 Overview

Resonate is a full-stack voice journaling app. You record an audio entry in the browser, and the backend transcribes it and pulls out a summary, tags, mood scores, a reflection, a suggestion, and any goal you mentioned.

The project is split into three services:

* **Frontend (Next.js):** UI, audio recording, Clerk auth, TanStack Query caching, and a STOMP WebSocket client for live analysis updates.
* **Core API (Spring Boot):** REST endpoints protected by Clerk JWTs, S3-compatible audio uploads with presigned URLs, field-level decryption, Postgres analytics, and WebSocket broadcasts.
* **ML Service (FastAPI):** A standalone Python worker that handles transcription and LLM calls in the background and posts the encrypted results back via webhook.

You can run it fully **locally** (Ollama + local Whisper) or with **cloud APIs** (Google Gemini + Groq Whisper). Switching modes is a single env var (`USE_LOCAL_LLM`).

## 🧠 Why It's Built This Way

* **Spring Boot + FastAPI split:** Audio transcription and LLM calls are slow and Python-native. Keeping them in a separate FastAPI service keeps the Spring Boot API responsive and easy to scale or swap models independently.
* **Fire-and-forget + WebSockets over polling:** Uploading an entry returns an `entryId` right away. Spring dispatches the job to FastAPI without blocking, and pushes the finished result to `/topic/entry/{entryId}` over STOMP/SockJS as soon as the webhook lands.
* **Analytics in Postgres, not Java:** Instead of pulling dozens of diary rows into memory to compute trends, Spring calls a single Postgres RPC (`get_insights`) that returns the 7-day mood chart, 30-day emotion heatmap, and top tags in one JSON payload.
* **Selective encryption at rest:** Sensitive journal text (transcript, summary, reflections, suggestions, goals) is encrypted with AES-256-CBC before it reaches the database. Tags and mood scores stay unencrypted so Postgres can aggregate them directly.

## ✨ Core Features

* **🎙️ Voice Recording:** Record, preview, and upload audio entries from the browser.
* **⚡ Real-Time, Non-Blocking Architecture:**
    * **Fire-and-Forget Processing:** Uploads return immediately. Spring Boot dispatches the job to FastAPI, which runs transcription and analysis in the background using `BackgroundTasks` and `asyncio`.
    * **Live Notifications:** Spring's STOMP-over-WebSocket broker (SockJS fallback) pushes a status update to the client the moment analysis finishes, so the UI updates without a reload.
* **🧠 Hybrid AI Analysis & Transcription:**
    * **Flexible Backend:** Switch between Local LLMs (Ollama) and Cloud AI (Google Gemini) with `USE_LOCAL_LLM`. Both are called through an OpenAI-compatible chat completions endpoint.
    * **Transcription:** Local OpenAI Whisper (`base` model) or Groq's hosted `whisper-large-v3`.
    * **Adaptive Prompting:** Cloud mode uses a single combined prompt with up to 3 retries that only re-request missing keys. Local mode runs four focused calls concurrently (summary + tags, mood scores, reflection + suggestion, goal), each with retries.
    * **Incremental Re-analysis:** Each entry tracks which parts already exist (transcript, summary, tags, mood scores, reflections, suggestions, goals). Re-running analysis only regenerates what is missing, and reuses the stored transcript instead of transcribing again.
* **🎯 Smart Goal Detection:** The AI identifies goals mentioned in your recording and suggests adding them to your goal tracker.
* **✅ Goal Tracker:** Create, edit, complete, and delete goals with target dates, optionally linked to the entry they came from.
* **📊 Analytics Dashboard:** Aggregated server-side in Postgres via a single SQL function:
    * **Mood Trend Chart:** Mood scores over the last 7 days.
    * **Emotion Heatmap:** Calendar view of daily average emotions over the last 30 days.
    * **Topic Frequency:** Top 5 tags from the last 7 days.
* **💬 Daily Thought:** A rotating daily quote served from a bundled JSON file, selected deterministically by date.
* **🔐 Security & Privacy:**
    * **Authentication:** Clerk issues JWTs; Spring Security validates them as an OAuth2 resource server. The user ID is taken from the token's `sub` claim, never from the request.
    * **Encryption at Rest:** Transcripts, summaries, reflections, suggestions, and goals are encrypted at the application layer (AES-256-CBC, key derived with scrypt) before they reach the database.
    * **Private Audio:** Recordings live in a Supabase Storage bucket and are only accessible through short-lived (1 hour) presigned URLs.
* **🚀 Performance:** TanStack Query handles caching, mutations, and background re-fetching on the client. Heavy analytics run inside Postgres rather than in application code.

## 🏗️ Technical Architecture

Heavy AI work never blocks the user's request. Here is the end-to-end flow for a new recording:

```mermaid
sequenceDiagram
    participant User as Frontend (Next.js)
    participant Spring as Core API (Spring Boot)
    participant Store as Supabase (Postgres + Storage)
    participant Python as ML Service (FastAPI)

    User->>Spring: 1. POST /api/entries/createEntry (audio + Clerk JWT)
    Spring->>Store: 2. Upload audio, create entry (status: processing)
    Spring->>Python: 3. POST /analyze with presigned audio URL (fire & forget)
    Spring-->>User: 4. Return entryId immediately
    User->>Spring: 5. Subscribe to /topic/entry/{entryId} (STOMP)

    Note over Python: Background task (async)
    Python->>Python: 6. Transcribe (Groq or local Whisper)
    Python->>Python: 7. Analyze (Gemini or Ollama)
    Python->>Python: 8. Encrypt sensitive fields

    Python->>Spring: 9. Webhook POST /api/webhooks/handleAiResult
    Spring->>Store: 10. Persist results, derive mood labels, set status
    Spring-->>User: 11. Push result over WebSocket
```

### API Overview

All routes require a valid Clerk JWT, except `/api/quotes/**`, `/api/webhooks/**`, and the WebSocket endpoint.

| Area | Endpoints |
| --- | --- |
| **Entries** (`/api/entries`) | `POST /createEntry`, `GET /getEntriesList?page&pagesize`, `GET /getEntryById`, `PATCH /updateTitle`, `DELETE /deleteEntry`, `GET /reanalyzeEntry` |
| **Goals** (`/api/goals`) | `POST /addGoal`, `GET /getGoals`, `PUT /updateGoal`, `DELETE /deleteGoal` |
| **Insights** (`/api/insights`) | `GET /getInsights` |
| **Quotes** (`/api/quotes`) | `GET /getDailyQuote` (public) |
| **Webhook** (`/api/webhooks`) | `POST /handleAiResult` (called by the ML service) |
| **WebSocket** | STOMP endpoint `/entryUpdate` (SockJS), subscribe to `/topic/entry/{entryId}` |
| **Actuator** | `health`, `info`, `metrics` |

## Folder Structure

```text
Resonate
├── .github/workflows
│   └── supabase_job.yml          # Scheduled Supabase keep-alive ping
├── .env.example                  # Environment variable reference
├── LICENSE
├── README.md
├── schema_logic.sql              # Tables, enum, indexes, and get_insights() function
├── resonate-backend
│   ├── backend-ml                # Python FastAPI service
│   │   ├── main.py               # /analyze endpoint & background task + webhook callback
│   │   ├── requirements.txt
│   │   └── utils
│   │       ├── ai_service.py     # Transcription + LLM analysis (Gemini/Ollama)
│   │       └── helperFunction.py # AES encryption + JSON extraction helpers
│   └── backend-spring            # Spring Boot core API (Java 21, Maven)
│       ├── application.yml.example
│       └── src/main
│           ├── java/com/resonate/service
│           │   ├── config        # Security (Clerk JWT), CORS/WebClients, S3, WebSocket
│           │   ├── controller    # Diary, Goal, Insights, Quote, FastApi (webhook)
│           │   ├── service       # Diary, FastApi, Goal, Insights, Notification, Storage, Thought
│           │   ├── repository    # Spring Data JPA repositories
│           │   ├── model         # JPA entities + DTOs
│           │   ├── enums         # AudioStatus (processing | completed | failed)
│           │   ├── interfaces    # Projections (DiarySummary)
│           │   └── util          # EncryptionUtil (AES-256-CBC + scrypt)
│           └── resources
│               └── daily_thoughts.json
└── resonate-frontend             # Next.js application
    └── src
        ├── app                   # App Router: landing, dashboard (diary, goals, insights, settings)
        ├── components            # diary, goals, insights, layout, shared, shadcn/ui
        ├── context               # Entry & loading context
        ├── hooks                 # TanStack Query hooks (diary, entry, goal, insights)
        ├── lib                   # API URLs, helpers, validation
        └── middleware.ts         # Clerk route protection
```

## 🛠️ Database Logic

* **Schema (`schema_logic.sql`):** Creates the `audio_status` enum, the `DiaryEntry` and `GoalEntry` tables, indexes (including a `(user_id, created_at DESC)` index for the entry list), and the analytics function. Goals reference entries with `ON DELETE SET NULL`.
* **Server-Side Analytics (`get_insights`):**
    * Instead of pulling rows into the application to compute averages, Spring calls a single Postgres RPC function through Supabase's REST endpoint (`/rest/v1/rpc/get_insights`).
    * It returns one pre-calculated JSON object containing the mood chart data, the heatmap data, and the top topics.
* **Entry Deletion:** Deleting an entry removes the database row and its audio file from storage in the same transaction, and rolls back if the storage delete fails.
* **Supabase Keep-Alive:** A GitHub Actions workflow (`supabase_job.yml`) inserts a row into a `supabase_heartbeat` table twice a day so free-tier projects are not paused. It needs the `SUPABASE_URL` and `SUPABASE_ANON_KEY` repository secrets, and you must create the `supabase_heartbeat` table yourself if you want to use it.

## 🔐 Encryption Details

Sensitive text is encrypted with **AES-256-CBC**. The key is derived from your `ENCRYPTION_KEY` with scrypt, and values are stored as `iv_hex:ciphertext_hex`.

* The **ML service encrypts** the transcript, summary, reflections, suggestions, and goals before sending them to Spring.
* The **Spring service decrypts** them when an entry is read or when a live update is pushed to the client.
* Tags, mood scores, mood labels, and titles are stored unencrypted so they can be aggregated by the analytics function.

> The encryption key must be **identical** in the Spring config and the ML service `.env`, otherwise decryption will fail.

## 🚀 Getting Started

### Prerequisites

* Java 21+ (the Maven wrapper is included)
* Bun (v1.0+) for the frontend
* Python 3.10+ (and `ffmpeg` if you use local Whisper)
* A Supabase project (Postgres + Storage with S3 access keys)
* A Clerk account
* Ollama (optional, for local AI)

### 1. Clone the Repository

```bash
git clone https://github.com/CodeDevvv/Resonate.git
cd Resonate
```

### 2. Database Setup

1. Open your Supabase SQL Editor.
2. Run the contents of `schema_logic.sql`. This creates the enum, tables, indexes, and the `get_insights` analytics function.
3. Create a private Storage bucket for audio and generate S3 access keys (Supabase → Storage → S3 connection).

### 3. Configure the Services

Refer to `.env.example` for the full list.

**Frontend: `resonate-frontend/.env`**

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_FORCE_REDIRECT_URL="/dashboard"
NEXT_PUBLIC_CLERK_SIGN_UP_FORCE_REDIRECT_URL="/dashboard"

NEXT_PUBLIC_API_URL=http://localhost:8080/api
NEXT_PUBLIC_SOCKET_URL=http://localhost:8080
```

**Core API: `resonate-backend/backend-spring/src/main/resources/application.yml`**

Copy `application.yml.example` to that location and fill it in:

```bash
cp resonate-backend/backend-spring/application.yml.example \
   resonate-backend/backend-spring/src/main/resources/application.yml
```

| Setting | Purpose |
| --- | --- |
| `spring.security.oauth2.resourceserver.jwt.issuer-uri` | Your Clerk issuer URL, used to validate JWTs |
| `spring.datasource.*` | Supabase Postgres JDBC connection (use the session pooler string) |
| `encryption.key` / `encryption.algorithm` | Must match the ML service key. Use `AES/CBC/NoPadding` as the algorithm |
| `supabase.s3.*` | Storage endpoint, region, access/secret keys, bucket name |
| `supabase.base-url` / `supabase.api-key` | Used to call the `get_insights` RPC |
| `fastapi.base-url` | ML service URL (default `http://localhost:8000`) |

**ML Service: `resonate-backend/backend-ml/.env`**

```env
ENCRYPTION_KEY=your_encryption_key         # same key as Spring
BACKEND_URL=http://localhost:8080          # Spring Boot base URL, used for the webhook callback
```

### 4. AI Model Setup & Transcription

Toggle between Cloud and Local processing with the `USE_LOCAL_LLM` flag in `backend-ml/.env`.

**Option A: Cloud AI (Google Gemini + Groq transcription)**

Recommended for the fastest processing and lowest memory use.

1. Get an API key from [Google AI Studio](https://aistudio.google.com/) and the [Groq Console](https://console.groq.com/).
2. Add to `backend-ml/.env`:

```env
USE_LOCAL_LLM=false
LLM_API_URL=https://generativelanguage.googleapis.com/v1beta/openai/chat/completions
LLM_MODEL_ID=gemini-2.0-flash
RESONATE_GEMINI_KEY=your_gemini_api_key
GROQ_WHISPER_KEY=your_groq_api_key
```

**Option B: Local AI (Ollama + local Whisper)**

Fully offline and privacy-focused. Requires [Ollama](https://ollama.com/) with a pulled model and `ffmpeg` for Whisper.

```env
USE_LOCAL_LLM=true
LLM_API_URL=http://localhost:11434/v1/chat/completions
LLM_MODEL_ID=llama3.2:3b          # or gemma:2b
```

### 5. Run the Application

**Step 1: ML Service (Python)**
Handles transcription and analysis.

```bash
cd resonate-backend/backend-ml
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

**Step 2: Core API (Spring Boot)**
Handles auth, database, storage, webhooks, and WebSockets on port 8080.

```bash
cd resonate-backend/backend-spring
./mvnw spring-boot:run
```

**Step 3: Frontend (Next.js)**
The user interface.

```bash
cd resonate-frontend
bun install
bun run dev
```

Visit `http://localhost:3000` to start recording.

> **Production note:** CORS (`WebConfig`) and the WebSocket allowed origin (`WebSocketConfig`) are currently set to `http://localhost:3000`. Update both to your deployed frontend origin. The S3 client region is also set in `S3Config`, so adjust it to match your Supabase project region.

## 🧩 Feature to Tech Mapping

| Feature | Tech Stack |
| --- | --- |
| **Authentication** | Clerk (frontend) + Spring Security OAuth2 Resource Server (JWT) |
| **Core API** | Spring Boot 4, Spring MVC, Spring Data JPA (Hibernate) |
| **Database** | Supabase PostgreSQL |
| **Audio Storage** | Supabase Storage via S3 API (AWS SDK v2, presigned URLs) |
| **Analytics** | Postgres function (`get_insights`) called over Supabase RPC |
| **Service-to-Service Calls** | Spring WebClient |
| **Real-time Status** | STOMP over WebSocket / SockJS (`@stomp/stompjs`, `sockjs-client`) |
| **Frontend Caching** | TanStack Query (stale-while-revalidate) |
| **Charts** | Recharts (mood trend, topics) + Nivo Calendar (emotion heatmap) |
| **UI** | Next.js 15, React 19, Tailwind CSS 4, shadcn/ui (Radix), Framer Motion |
| **Transcription** | Groq API (`whisper-large-v3`) or local OpenAI Whisper |
| **LLM Orchestration** | FastAPI (Background Tasks, asyncio, httpx) |
| **LLM Providers** | Google Gemini (cloud) or Ollama (local), via OpenAI-compatible API |
| **Encryption** | AES-256-CBC, scrypt key derivation (Bouncy Castle on Java, PyCryptodome on Python) |
| **CI / Automation** | GitHub Actions (Supabase keep-alive) |

## 📜 License

This project is licensed under the MIT License. See the LICENSE file for the full text.
