# IntelliTRQ — Developer Documentation

## Overview

IntelliTRQ is a **real-time student engagement analytics platform** for university lectures. It combines AI-powered video/webcam analysis with curriculum-level engagement tracking to help professors identify disengagement patterns and improve teaching effectiveness.

### Key Features
- **Video Upload & Analysis** — Upload recorded lectures, analyze with Gemini AI for engagement events
- **Real-Time Live Sessions** — Students join via webcam; AI detects engagement signals in real-time
- **Engagement Fingerprint** — Visual signature of engagement patterns across each lecture
- **Curriculum Analytics** — Course → Lecture → Segment → Topic mapping with cross-session diagnostics
- **AI Intervention Suggestions** — Automated recommendations to improve lecture engagement
- **Voice Recognition** — Students can take voice notes during live sessions; questions are auto-detected
- **Audio Analysis** — Separate audio channel analysis for voice quality, pacing, and clarity

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      Frontend (React)                   │
│  React 18 + TypeScript + Vite + Tailwind CSS            │
│  TanStack React Query · Framer Motion · Recharts        │
│  shadcn/ui components · Sonner toasts                   │
├─────────────────────────────────────────────────────────┤
│                    Supabase (Backend)                    │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  PostgreSQL  │  │   Storage    │  │ Edge Functions│  │
│  │  (12 tables) │  │ (videos,     │  │ (3 functions) │  │
│  │  + RLS       │  │  course-files)│  │              │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
│  ┌─────────────┐  ┌──────────────┐                      │
│  │  Realtime   │  │   Auth       │                      │
│  │  (live      │  │  (anonymous  │                      │
│  │   events)   │  │   access)    │                      │
│  └─────────────┘  └──────────────┘                      │
├─────────────────────────────────────────────────────────┤
│                 AI Layer (Lovable AI)                    │
│  Gemini 2.5 Flash — Face analysis, video processing     │
│  No API key required — uses Lovable AI gateway          │
└─────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 + TypeScript |
| Build | Vite 5 |
| Styling | Tailwind CSS 3 + shadcn/ui |
| State | TanStack React Query v5 |
| Routing | React Router v6 |
| Animation | Framer Motion |
| Charts | Recharts |
| Backend | Supabase (PostgreSQL + Edge Functions + Storage + Realtime) |
| AI | Lovable AI Gateway → Gemini 2.5 Flash |
| File Upload | tus-js-client (resumable uploads) |

---

## Database Schema

### Tables

#### `videos`
Uploaded lecture recordings.
| Column | Type | Description |
|--------|------|-------------|
| id | uuid | Primary key |
| name | text | Video name (auto-generated from filename) |
| file_path | text | Path in `videos` storage bucket |
| file_size | bigint | Size in bytes |
| duration_seconds | numeric | Video duration |
| recorded_date | date | Date of recording |
| processing_status | enum | `pending` → `processing` → `completed` / `failed` |
| metadata | jsonb | `{ engagement_label, avg_engagement, audio_analyzed }` |

#### `events`
Individual behavioral events detected in recorded videos.
| Column | Type | Description |
|--------|------|-------------|
| video_id | uuid | FK → videos |
| event_type | enum | `phone_usage`, `talking`, `sleeping`, `yawning`, `note_taking`, `following_activity`, etc. |
| timestamp_seconds | numeric | When in the video this occurred |
| confidence | numeric | AI detection confidence (0-1) |
| duration_seconds | numeric | Duration of sustained events |
| student_id | text | Anonymous student identifier |

#### `segments`
5-minute engagement classification segments.
| Column | Type | Description |
|--------|------|-------------|
| video_id | uuid | FK → videos |
| start_time / end_time | numeric | Segment time range |
| engagement_score | numeric | 0-1 score |
| event_counts | jsonb | `{ engagement_label, phone_usage: 3, ... }` |
| total_students | integer | Students visible in that segment |

#### `chapters`
Topic-level breakdown of lectures.
| Column | Type | Description |
|--------|------|-------------|
| video_id | uuid | FK → videos |
| title | text | Chapter/topic name |
| summary | text | AI-generated summary |
| start_time / end_time | numeric | Time range |
| topic_keywords | text[] | Extracted keywords |
| topic_tag | text | Category tag |

#### `transcripts`
Speech-to-text output.
| Column | Type | Description |
|--------|------|-------------|
| video_id | uuid | FK → videos |
| start_time / end_time | numeric | Timestamp range |
| text | text | Transcribed text |
| speaker | text | Speaker label |
| confidence | numeric | Transcription confidence |

#### `insights`
AI-generated recommendations and observations.
| Column | Type | Description |
|--------|------|-------------|
| video_id | uuid | FK → videos |
| insight_type | text | `drop_off_zone`, `recommendation` |
| title | text | Short title |
| description | text | Detailed description |
| severity | text | `critical`, `warning`, `positive`, `info` |
| start_time / end_time | numeric | Relevant time range |
| metadata | jsonb | `{ category: "visual" | "audio" | "pedagogy" }` |

#### `courses`
Course containers.
| Column | Type | Description |
|--------|------|-------------|
| name | text | Course name |
| description | text | Description |
| instructor | text | Instructor name |

#### `lectures`
Links videos to courses with ordering.
| Column | Type | Description |
|--------|------|-------------|
| course_id | uuid | FK → courses |
| video_id | uuid | FK → videos |
| lecture_number | integer | Order within course |
| title | text | Lecture title |

#### `course_files`
Supplementary materials (slides, PDFs).
| Column | Type | Description |
|--------|------|-------------|
| course_id | uuid | FK → courses |
| file_name | text | Original filename |
| file_path | text | Path in `course-files` bucket |
| file_type | text | `notes`, `slides`, etc. |

#### `live_sessions`
Real-time lecture tracking sessions.
| Column | Type | Description |
|--------|------|-------------|
| title | text | Session name |
| course_id | uuid | Optional FK → courses |
| status | text | `active` / `ended` |
| join_code | text | Auto-generated 6-char code |
| started_at / ended_at | timestamptz | Session duration |

#### `session_participants`
Students in live sessions.
| Column | Type | Description |
|--------|------|-------------|
| session_id | uuid | FK → live_sessions |
| nickname | text | Student's display name |
| joined_at / left_at | timestamptz | Participation window |
| summary | jsonb | `{ avg_engagement, total_events, event_breakdown, questions_asked }` |

#### `live_events`
Real-time engagement events from webcam analysis.
| Column | Type | Description |
|--------|------|-------------|
| session_id | uuid | FK → live_sessions |
| participant_id | uuid | FK → session_participants |
| event_type | text | `yawning`, `phone_usage`, `hand_raised`, `following_activity`, etc. |
| timestamp_seconds | numeric | Seconds since session start |
| confidence | numeric | Detection confidence |

#### `student_notes`
Voice-transcribed notes from students during live sessions.
| Column | Type | Description |
|--------|------|-------------|
| session_id | uuid | FK → live_sessions |
| participant_id | uuid | FK → session_participants |
| text | text | Transcribed note |
| is_question | boolean | Auto-detected question |
| timestamp_seconds | numeric | When note was taken |
| engagement_score | numeric | Student engagement at time |

---

## Edge Functions (APIs)

### `POST /functions/v1/process-video`
Analyzes a recorded lecture video using Gemini 2.5 Flash.

**Request:**
```json
{ "video_id": "uuid" }
```

**Process:**
1. Downloads video from storage
2. Extracts frames at intervals
3. Sends frames to Gemini AI for analysis
4. Detects: `phone_usage`, `talking`, `sleeping`, `yawning`, `note_taking`, `following_activity`, `question_asked`, etc.
5. Generates 5-minute engagement segments with classification
6. Extracts chapters and topic keywords
7. Creates transcript via speech analysis
8. Generates insights and recommendations
9. Updates `processing_status` to `completed`

**Response:**
```json
{ "status": "processing", "video_id": "uuid" }
```
(Processing happens async — poll video status via client)

---

### `POST /functions/v1/analyze-face`
Real-time webcam frame analysis for live sessions.

**Request:**
```json
{
  "frame_base64": "data:image/jpeg;base64,...",
  "session_elapsed_seconds": 300
}
```

**Response:**
```json
{
  "expression": "neutral" | "happy" | "bored" | "confused" | "tired" | "distracted",
  "gaze": "screen" | "away" | "down" | "phone",
  "posture": "upright" | "slouching" | "leaning",
  "engagement_score": 0.75,
  "events": [
    { "type": "note_taking", "confidence": 0.85 }
  ]
}
```

Called every 15 seconds per student in live sessions.

---

### `POST /functions/v1/analyze-audio`
Audio-specific analysis of lecture recordings.

**Request:**
```json
{ "video_id": "uuid" }
```

**Process:**
1. Extracts audio from video
2. Analyzes speaking pace, clarity, pauses
3. Detects voice quality issues
4. Generates audio-specific insights

---

## Realtime Subscriptions

The live session system uses Supabase Realtime for instant updates:

```typescript
// Professor dashboard listens for new participants
supabase.channel('dash-participants-{sessionId}')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'session_participants',
    filter: `session_id=eq.${sessionId}`,
  }, callback)
  .subscribe();

// Professor dashboard listens for new engagement events
supabase.channel('dash-events-{sessionId}')
  .on('postgres_changes', {
    event: 'INSERT',
    schema: 'public',
    table: 'live_events',
    filter: `session_id=eq.${sessionId}`,
  }, callback)
  .subscribe();
```

---

## Frontend Architecture

### Pages

| Route | Component | Description |
|-------|-----------|-------------|
| `/` | `Dashboard` | Main analytics dashboard with fingerprints, charts, insights |
| `/library` | `Library` | Video list with date filtering and search |
| `/upload` | `Upload` | Resumable video upload (tus protocol) |
| `/video/:id` | `VideoDetail` | Video player with engagement HUD, chapters, transcript |
| `/courses` | `Courses` | Course management, lecture assignment, curriculum heatmap |
| `/live` | `LivePage` | Professor: create/manage live sessions, view dashboard |
| `/live/join/:sessionId` | `LiveSession` | Student: webcam analysis, voice notes, live engagement |
| `/live/review/:sessionId/:participantId` | `StudentReview` | Post-session review of engagement and questions |

### Key Components

| Component | Location | Description |
|-----------|----------|-------------|
| `EngagementFingerprint` | `src/components/dashboard/` | Heatmap-style bars showing per-video engagement patterns |
| `InterventionSuggestions` | `src/components/dashboard/` | AI-generated teaching improvement suggestions |
| `StudentDistribution` | `src/components/dashboard/` | High/Medium/Low engagement distribution chart |
| `AppSidebar` | `src/components/` | Icon-only sidebar navigation |
| `LiveChatTab` | `src/components/live/` | Real-time chat in live sessions |
| `CampusNetBanner` | `src/components/course/` | CampusNet LMS integration banner |
| `CourseFilesSection` | `src/components/course/` | Course file management (slides, PDFs) |

### Hooks

| Hook | Description |
|------|-------------|
| `useFaceAnalysis` | Webcam capture → frame extraction → Gemini AI analysis loop |
| `useSpeechRecognition` | Web Speech API → voice transcription → question detection |

---

## Storage Buckets

| Bucket | Public | Contents |
|--------|--------|----------|
| `videos` | No | Uploaded lecture videos (accessed via signed URLs) |
| `course-files` | Yes | Course materials (slides, PDFs, notes) |

---

## Design System

- **Primary**: `hsl(210, 100%, 20%)` — Constructor Tech navy
- **Font Stack**: Inter (body) + JetBrains Mono (data/code)
- **Chart Colors**: Green (engagement), Amber (warning), Red (disengagement), Blue (primary), Purple, Cyan, Pink
- **Sidebar**: Dark navy sidebar with icon-only navigation + tooltips
- **CSS Variables**: All colors use HSL CSS custom properties in `index.css`
- **Component Library**: shadcn/ui with Tailwind semantic tokens

---

## How to Run Locally

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

The app connects to a Lovable Cloud backend (Supabase) automatically. Edge functions deploy automatically on push.

---

## Engagement Event Types

| Event | Emoji | Category | Description |
|-------|-------|----------|-------------|
| `phone_usage` | 📱 | Disengagement | Student using phone |
| `talking` | 💬 | Disengagement | Talking to neighbors |
| `sleeping` | 😴 | Disengagement | Student asleep |
| `yawning` | 🥱 | Disengagement | Yawning detected |
| `stopped_notes` | 📝✗ | Disengagement | Stopped taking notes |
| `stopped_following` | 👀✗ | Disengagement | Not following lecture |
| `bathroom` | 🚶 | Neutral | Left room |
| `question_asked` | ❓ | Engagement | Asked a question |
| `note_taking` | 📝 | Engagement | Actively taking notes |
| `following_activity` | ✅ | Engagement | Engaged with lecture |
| `hand_raised` | ✋ | Engagement | Hand raised (live) |
| `confused` | 🤨 | Mixed | Confused expression |
| `distracted` | 👀 | Disengagement | Looking away |
| `tab_away` | 🚪 | Disengagement | Switched browser tab |

---

## Security Notes

- All tables use Row-Level Security (RLS)
- Currently configured for public access (no auth required) — suitable for hackathon demo
- Edge functions use service role key server-side; client uses anon key
- No video frames are stored — only extracted engagement events
- Student webcam data is processed in-memory and not persisted

---

## API Rate Limits

- Face analysis: 1 call per 15 seconds per student
- Video processing: Async, ~2-5 minutes per video
- Audio analysis: Async, ~1-2 minutes per video
- Supabase default: 1000 rows per query (use pagination for larger datasets)
