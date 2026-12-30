# StudyBloom Website Documentation

**Current deployment:** https://study-bloom-x4cs.onrender.com/

**Repository role:** StudyBloom is a browser-based study workspace. The frontend is a large
single-page application in `index.html`. `serve.py` serves static files and provides the
server-side Gemini AI proxy used by the AI Notebook.

> This document describes the implementation currently present in the repository. Product
> claims should be validated again after future UI or infrastructure changes.

## 1. Product overview

StudyBloom combines planning, focus tracking, notes, file/photo analysis, AI tutoring,
profile customization, XP, levels, streaks, and rank badges in one interface.

| Area | Main purpose |
|---|---|
| Landing page | Explains the product and provides navigation to sign in/sign up |
| Authentication | Creates and signs in local browser profiles |
| Today | Daily plan, progress, tasks, focus timer, calendar, challenges, XP, rank |
| AI Notebook | Stores notes and attachments; summarizes, explains, quizzes, analyzes, OCRs, and answers questions |
| Profile | Customizes details and avatar, and displays level, streak, task count, XP, and rank |
| Data tools | Downloads notes, exports account data, creates calendar reminders |
| Gemini backend | Processes cloud AI requests and keeps the API key off browser code |

## 2. Architecture

```mermaid
flowchart LR
    Browser[Browser SPA: index.html] --> Local[localStorage]
    Browser --> IDB[IndexedDB media storage]
    Browser --> GeminiProxy[/api/tutor]
    GeminiProxy --> Server[Python serve.py]
    Server --> Gemini[Google Gemini API]
    Browser --> Supabase[Optional Supabase script/client]
    Render[Render web service] --> Server
```

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as serve.py
    participant G as Gemini

    U->>B: Enter/paste notes or attach files/photos
    B->>B: Extract text, prepare source material
    B->>S: POST /api/tutor with tool, text, question, images
    S->>S: Validate payload and same-origin request
    S->>S: Split large text into 500,000-character chunks
    loop Each document section
        S->>G: Generate section result
        G-->>S: Section result
    end
    S->>G: Combine section results
    G-->>S: Final answer
    S-->>B: answer, model, provider, processedSections
    B-->>U: Render answer
```

### Runtime files

| File | Responsibility |
|---|---|
| `index.html` | Website markup, styling, browser logic, local storage, UI, notebook, tutor, and profile system |
| `serve.py` | Static HTTP server, security headers, Gemini proxy, chunking, request validation |
| `render.yaml` | Render Blueprint deployment settings |
| `.env` | Local server environment values; ignored by Git |
| `.gitignore` | Excludes secrets and Python cache files |

## 3. Landing page

The landing page explains StudyBloom through:

- A hero with the main study-workspace message
- Interactive preview tabs
- Benefits and feature cards
- A three-step getting-started section
- Privacy/security statements
- Frequently asked questions
- Responsive mobile navigation
- Theme/lamp controls

The landing page is not the main application. It is the entry point to sign-in or sign-up.

## 4. Authentication and account storage

| Function | Behavior |
|---|---|
| Sign up | Creates a local profile with name, email, and password |
| Sign in | Finds the matching local profile and verifies the password |
| Password security | Uses a random salt and PBKDF2 SHA-256 password hashing |
| Session | Stores a local session identifier in browser storage |
| Sign out | Clears the active session and returns to the authentication/landing flow |
| Multiple profiles | Each profile has a separate browser data key |

Account records, tasks, notes, focus logs, XP, streak, and rank progression are intended to
remain local to the browser. The server API handles Gemini AI requests only.

### Authentication flow

```mermaid
flowchart TD
    A[Open website] --> B[Landing page]
    B --> C[Sign in or Sign up]
    C --> D[Create local account / verify credentials]
    D --> E[Create local session]
    E --> F[Open app shell]
    F --> G[Load profile-specific local state]
```

## 5. Today workspace

### 5.1 Daily plan

Users can:

- Add tasks
- Select Study, Work, or Personal task types
- Set a date and optional reminder time
- Create repeating daily tasks
- Edit or delete tasks
- View upcoming tasks
- Mark tasks complete
- Export future reminders to an `.ics` calendar file

### 5.2 Daily target

A target can include:

- A task-count goal
- A focus-minute goal
- Both goals

If both targets are enabled, both must be reached for the daily challenge to be complete.

### 5.3 Progress ring and study calendar

The current-day progress ring uses task and focus progress. The study calendar shows recent
study activity across a longer date range.

### 5.4 Focus timer

| Timer feature | Function |
|---|---|
| Modes | Study, Work, Break |
| Duration | 1–300 minutes |
| Start/pause/end | Controls timer state |
| Manual logging | Allows completed minutes to be logged manually |
| Persistence | Timer state is retained in browser storage |
| Reminders | Optional browser notifications for task/timer events |
| Focus sounds | Rain-like ambient sound generated in the browser |

### 5.5 Exam countdown

Users can provide:

- An exam date
- Comma-separated topics

The app creates a revision schedule and stores it locally.

## 6. XP, levels, challenges, streaks, and ranks

### 6.1 Current XP calculation

The current implementation calculates XP from profile data:

| Activity | XP |
|---|---:|
| Each focus minute | 1 XP |
| Each completed task | 10 XP |
| Completing the daily target | 50 XP |

The `progression()` function computes:

```text
total XP = focus minutes
         + completed tasks * 10
         + completed daily targets * 50

level = floor(total XP / 200) + 1
XP inside current level = total XP % 200
```

### 6.2 Example

For a day with:

- 25 focus minutes
- 2 completed tasks
- 1 completed daily target

The XP is:

```text
25 + (2 * 10) + 50 = 95 XP
```

This is 95/200 XP toward Level 2.

### 6.3 Level table

| Level | Total XP required |
|---:|---:|
| 1 | 0 |
| 2 | 200 |
| 3 | 400 |
| 4 | 600 |
| 5 | 800 |
| 10 | 1,800 |
| 20 | 3,800 |

The current system increases the level requirement by 200 XP for every level.

### 6.4 Rank badges

The profile rank is the highest badge for which both streak and completed-daily-target
requirements are satisfied.

| Rank | Minimum streak | Minimum completed daily targets |
|---|---:|---:|
| Bronze | 1 day | 1 |
| Silver | 3 days | 3 |
| Gold | 7 days | 7 |
| Platinum | 14 days | 14 |
| Diamond | 30 days | 30 |
| Heroic | 60 days | 60 |
| Master | 100 days | 100 |
| Grand Master | 180 days | 180 |

The rank badge is displayed on the profile picture in the Today/profile UI.

### 6.5 Daily growth example

If a profile averages:

- 25 focus minutes
- 2 tasks completed
- 1 completed daily target

The expected daily XP is:

```text
25 focus XP + 20 task XP + 50 challenge XP = 95 XP/day
```

At that pace:

| Goal | Approximate time |
|---|---:|
| Level 2 | 3 days |
| Level 5 | 9 days |
| Level 10 | 19 days |

These estimates assume all listed activities are completed every day and the streak/rank
requirements are maintained.

```mermaid
flowchart LR
    Focus[Focus minutes] --> XP[Total XP]
    Tasks[Completed tasks] --> XP
    Challenge[Completed daily target] --> XP
    XP --> Level[Level]
    Streak[Streak] --> Rank[Rank]
    ChallengeCount[Completed daily targets] --> Rank
    Level --> Profile[Profile display]
    Rank --> Profile
```

## 7. Profile system

Profiles support:

- Full name
- Email
- Study role/major
- School/institution
- Location
- Pronouns
- Bio/study motto
- Profile picture or monogram
- Frame shape
- Border ring
- Image tone/filter
- Avatar color theme
- Image zoom, horizontal/vertical position, and rotation
- Picture caption and alt text

Profile pictures and avatar framing are stored locally. The profile summary displays:

- Level
- Current streak
- Completed task count
- XP
- Rank badge

## 8. AI Notebook

### 8.1 Notes

Users can:

- Create notes
- Rename notes
- Edit note text
- Switch between notes
- Delete notes
- Download notes
- Insert attachment text into a note

The browser UI permits very large note text sizes, subject to the limits described in the
storage and API sections.

### 8.2 Attachments

Supported file types include:

| Category | Examples |
|---|---|
| Text | TXT, MD, CSV, TSV, JSON, HTML, XML, RTF, LOG |
| Documents | PDF, DOCX, PPTX, XLSX, ODT |
| Code | PY, JS, TS, CSS, Java, C/C++, SQL, YAML, INI |
| Images | PNG, JPEG, WebP, GIF, BMP, and browser-supported image types |

Attachments can be:

- Included or excluded from tutor context
- Read into extracted text
- Inserted into the note
- Stored locally
- OCR'd or analyzed

### 8.3 Image and handwritten-note reading

The notebook supports:

- Camera capture
- Uploaded note photos
- Drag/paste workflows
- Local image analysis/OCR where browser support exists
- Gemini multimodal cloud processing
- Handwritten or printed text instructions
- Preserving uncertainty as `[unclear]`

No text is silently invented by the Gemini OCR instructions.

### 8.4 Tutor tools

| Tool | Purpose |
|---|---|
| Summary | Summarizes all key ideas and preserves important facts/numbers |
| Explain | Breaks material into simple sections with definitions and examples |
| Quiz | Creates 5–8 questions with an answer key |
| Analyze | Examines structure, data patterns, notable facts, and revision focus |
| Ask | Answers a student question using supplied sources only |
| OCR | Transcribes handwritten/printed notes and describes diagrams |

## 9. Cloud AI and large-document handling

### 9.1 Current limits

| Setting | Current value |
|---|---:|
| Maximum API request body | 64 MB |
| Maximum source text sent to server | 8,000,000 characters |
| Large-document chunk size | 500,000 characters |
| Images per request | 4 |
| Maximum image size after browser encoding | 3.5 MB per image |
| Gemini text output capacity requested | 8,192 tokens |

Eight million characters is not a promise of eight million words. It is a character limit,
and the actual word count depends on spacing, punctuation, languages, and document format.

### 9.2 Chunking flow

For a large document:

1. The server splits text at a safe boundary, preferably a newline or sentence.
2. Each 500,000-character section is sent to Gemini for structured section processing.
3. Section results are collected.
4. Gemini combines section results into one response.
5. The server returns the final answer plus the number of processed sections.

This map/reduce-style approach allows documents beyond a one-million-word target to be
processed as multiple requests instead of one oversized request.

### 9.3 API endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Serves `index.html` |
| `/api/tutor/status` | GET | Reports whether Gemini is configured and selected models |
| `/api/tutor` | POST | Processes text, questions, and images using Gemini |

### 9.4 API status response

The status endpoint reports:

- `configured`
- `provider`
- `textModel`
- `visionModel`

The deployed service currently reports Gemini as configured.

## 10. Local/offline tools

StudyBloom includes browser-side/offline fallback behavior for:

- Note summaries
- Sentence simplification
- Keyword extraction
- Offline quiz creation
- Basic data/table analysis
- Local text extraction support
- Browser speech synthesis/read aloud
- Calendar export

Whether an on-device model is available depends on browser support. Gemini is the cloud
backend used when configured.

## 11. Storage and persistence

| Storage | Data |
|---|---|
| `localStorage` | User profiles, session, tasks, daily logs, study state, note metadata |
| IndexedDB | Larger note bodies and media/attachment data |
| Browser memory | Temporary UI state and active AI job state |

The app uses a media database for larger attachment and note content that should not be kept
only in localStorage.

## 12. Security and privacy

Current security measures include:

- Server-side Gemini API key
- `.env` excluded from Git
- Dotfiles and Python files blocked from static web access
- Same-origin checks on `/api/tutor`
- Request-size limits
- Browser CSP headers
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- Referrer policy
- Restricted permissions policy
- Password hashing with random salt and PBKDF2

The browser client contains a Supabase script/client initialization. The primary account,
task, and study data flow in the current app is browser-local. Supabase configuration should
not be treated as the source of local account data unless additional synchronization code is
implemented.

> Never publish `.env`, Gemini API keys, or private credentials in GitHub or browser code.
> Rotate a key immediately if it was shared publicly.

## 13. Deployment

The current deployment target is Render.

| Setting | Value |
|---|---|
| Platform | Render Web Service |
| Runtime | Python |
| Build command | `pip install --upgrade pip` |
| Start command | `python serve.py` |
| Health check | `/api/tutor/status` |
| Environment variable | `GEMINI_API_KEY` |
| Public URL | https://study-bloom-x4cs.onrender.com/ |

`render.yaml` contains the Blueprint configuration.

The server binds to `0.0.0.0` and uses Render's `PORT` environment variable.

## 14. Known operational considerations

| Area | Consideration |
|---|---|
| Gemini quota | Large chunked requests consume substantially more API quota |
| Processing time | Large documents can take much longer than short notes |
| Final synthesis | A very large number of sections increases synthesis complexity |
| Browser storage | Large notes/media may require IndexedDB; browser storage can still be cleared |
| Account portability | Accounts are browser-local unless backup/import/sync is added |
| Supabase | Script/client exists, but the app's primary local data flow is not automatically cloud-synchronized |
| Model availability | Gemini model names may change; status should be checked after provider updates |
| True AGI | StudyBloom is an advanced domain-specific AI tutor, not artificial general intelligence |

## 15. Suggested future improvements

1. Add user-visible document processing progress per section.
2. Add retry/backoff for Gemini rate limits.
3. Cache section results for repeated requests.
4. Add a server-side queue for extremely large jobs.
5. Add cloud account synchronization with explicit consent.
6. Add accessibility audits and keyboard tests.
7. Add automated unit, integration, and browser tests.
8. Add account backup/import UI for local-profile portability.
9. Add configurable XP presets so users/admins can tune progression.
10. Add level milestones and reward-free profile celebrations.

## 16. High-level feature matrix

| Feature | Local | Gemini cloud | Status |
|---|---|---|---|
| Task planning | Yes | No | Implemented |
| Focus timer | Yes | No | Implemented |
| Exam countdown | Yes | No | Implemented |
| Profile editor | Yes | No | Implemented |
| XP/levels/ranks | Yes | No | Implemented |
| Notes/files | Yes | No | Implemented |
| Local summary/quiz fallback | Yes | No | Implemented |
| Gemini explanation/summary | No | Yes | Implemented |
| Handwritten-note OCR | Partial browser; cloud Gemini | Yes | Implemented |
| Large-document chunking | Browser prepares text | Yes | Implemented |
| Supabase client initialization | Script present | Optional | Present; local data not automatically synchronized |
| Reward shop | No | No | Removed |
| Flashcards/mistakes | No | No | Removed |
| Note overview playback | No | No | Removed |
