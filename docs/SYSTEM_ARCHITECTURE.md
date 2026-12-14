# System Architecture

## 1. Architecture Goal

The system separates the candidate-facing experience from AI orchestration and report generation. The React application owns interaction and presentation. FastAPI owns session operations and AI orchestration. CrewAI agents own specialized AI tasks.

```mermaid
flowchart LR
    U[User] --> R[React and Vite UI]
    R -->|JSON HTTP| F[FastAPI API]
    F --> C[Interview Crew]
    C --> IA[Interviewer Agent]
    C --> FA[Follow-Up Agent]
    C --> SA[Scoring Agent]
    C --> RA[Feedback Agent]
    IA --> G[Groq Llama Model]
    FA --> G
    SA --> G
    RA --> G
    F --> SM[In-Memory Session Manager]
    F --> P[ReportLab PDF Generator]
    P --> R
```

## 2. Major Components

### 2.1 Presentation Layer

Files under `Interview_prac/Interview_Practice/src` include:

- Page components for onboarding and interview screens.
- React Context for cross-route state.
- API helper for HTTP requests.
- Resume PDF extraction logic.
- Speech recognition and speech synthesis utilities.
- Chart and PDF components.

### 2.2 API Layer

`backend/main.py` exposes FastAPI routes, configures CORS, loads environment variables, creates sessions, invokes the interview crew, and serves generated PDFs.

### 2.3 Orchestration Layer

`backend/agents/interview_crew.py` coordinates every stage:

1. Create the session.
2. Run the interviewer for the first question.
3. Run the follow-up evaluator after an answer.
4. Run the interviewer for the next question.
5. Run the scoring agent.
6. Store the interaction.
7. Generate the final report.
8. Generate the PDF.
9. Delete the session.

### 2.4 Memory Layer

`backend/memory/session_memory.py` stores session data in a process-local Python dictionary. The implementation is fast and simple but ephemeral.

### 2.5 Document Layer

`backend/utils/pdf_generator.py` uses ReportLab and session summary data to produce a PDF.

## 3. Interview Sequence

```mermaid
sequenceDiagram
    participant UI as React UI
    participant API as FastAPI
    participant Crew as InterviewCrew
    participant Mem as Session Memory
    participant I as Interviewer
    participant F as Follow-Up Agent
    participant S as Scoring Agent

    UI->>API: POST /crew-interview-start
    API->>Mem: create_session
    API->>Crew: start_interview
    Crew->>I: Generate question task
    I-->>Crew: Question
    Crew->>Mem: Store question
    Crew-->>API: Question
    API-->>UI: Success and question

    UI->>API: POST /crew-interview-answer
    API->>Crew: process_answer
    Crew->>Mem: Read session and history
    Crew->>F: Evaluate answer
    F-->>Crew: confidence and strategy
    Crew->>I: Generate next question
    I-->>Crew: Next question
    Crew->>S: Score interaction
    S-->>Crew: Dimension scores and feedback
    Crew->>Mem: Store interaction and average
    Crew-->>API: Next question and feedback
    API-->>UI: Response

    UI->>API: POST /crew-interview-end
    API->>Crew: end_interview
    Crew->>Mem: Get summary
    Crew-->>API: Report and PDF filename
    API-->>UI: Final data
```

## 4. Data Flow

### 4.1 Onboarding Data

The frontend stores:

```text
role -> experience -> difficulty -> resume text -> chat state
```

The backend receives these values during the start and answer operations.

### 4.2 Session Data

Each session records:

- Identity and configuration.
- Asked questions.
- Covered topics.
- Interaction blocks.
- Interaction count.
- Running average score.

### 4.3 Interaction Data

A stored interaction contains:

```json
{
  "question": "Current question",
  "answer": "Candidate answer",
  "feedback": "Specific answer feedback",
  "score": 82,
  "scores": {
    "domain_knowledge": 85,
    "communication": 80,
    "confidence": 75,
    "depth": 82,
    "final_score": 82,
    "feedback": "Specific answer feedback"
  }
}
```

## 5. State Boundaries

### Frontend State

Used for navigation and immediate UI updates:

- Route state.
- Messages.
- Listening and speaking status.
- Timer.
- Loading and errors.
- Local report storage.

### Backend State

Used for interview intelligence:

- Session configuration.
- Asked questions.
- Covered topics.
- Interaction blocks.
- Running averages.

### Storage State

Used for reports:

- PDF files on disk.
- Browser local storage for final report metadata.
- Text fallback content generated in the browser.

## 6. API Contract

The frontend API helper sends JSON to FastAPI and attempts to parse the response as JSON.

```javascript
fetch(`${BASE_URL}${endpoint}`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(data)
})
```

This contract is simple enough for local development, but production environments should add schemas, API versioning, tracing, and authentication.

## 7. Failure and Fallback Strategy

| Failure | Current Handling |
|---|---|
| No first question | Frontend displays an error |
| Invalid follow-up JSON | Default decision is `followup` |
| Invalid scoring JSON | Default 75-score fallback |
| Missing score fields | Default 70-score fields |
| Invalid final report JSON | Default report structure |
| PDF generation failure | Report returned without PDF filename |
| Backend unavailable | Frontend catches the request error |
| Browser speech unsupported | Text input remains available |
| Scanned PDF | Text extraction returns an error |

## 8. Deployment View

A local deployment consists of:

- Vite development server on port `5173`.
- FastAPI/Uvicorn server on port `8000`.
- Groq API access through the internet.
- Browser speech processing on the client.
- PDF files written to `backend/reports`.

For production, the frontend could be deployed to a static host or CDN, while FastAPI could run in a container behind a reverse proxy. Persistent session state would move to PostgreSQL or Redis.

```mermaid
flowchart TD
    A[Browser] -->|HTTPS| B[Frontend CDN]
    A -->|HTTPS JSON| C[API Gateway]
    C --> D[FastAPI Containers]
    D --> E[Redis Session State]
    D --> F[PostgreSQL]
    D --> G[Object Storage for PDFs]
    D --> H[Groq API]
```

## 9. Security Architecture Considerations

The current project is suitable for a local demo. A real deployment needs:

- Server-side authentication.
- User-specific session authorization.
- API key protection.
- Restricted CORS origins.
- PDF malware and size validation.
- Resume redaction or encryption.
- Retention policies.
- Rate limiting.
- Audit logs.
- Secure report URLs.

## 10. Scalability Considerations

The main current bottleneck is process-local session memory. Multiple backend replicas cannot share session state.

The next scaling path is:

1. Store sessions in Redis.
2. Store reports and transcripts in PostgreSQL or MongoDB.
3. Store PDF files in object storage.
4. Queue expensive AI or PDF jobs when volume grows.
5. Cache repeated non-personalized prompts where appropriate.
6. Use structured telemetry to monitor model latency and failure rates.
