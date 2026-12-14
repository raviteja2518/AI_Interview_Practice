# Technologies and Engineering Concepts

## 1. Technology Overview

The project uses several complementary technologies:

- React creates the interactive interface.
- Vite serves and builds the frontend.
- Tailwind CSS supplies the visual layout and responsive styling.
- FastAPI provides backend HTTP endpoints.
- CrewAI organizes specialist AI agents.
- Groq provides low-latency model inference.
- PDF.js extracts resume text in the browser.
- Web Speech APIs provide voice input and output.
- ReportLab creates backend PDF reports.
- jsPDF provides a browser report fallback.
- Chart.js visualizes final performance.

## 2. React

React is a component-based JavaScript library. Each screen is implemented as a component and React rerenders it when state changes.

The project uses React for:

- Onboarding pages.
- Interview chat messages.
- Listening and speaking states.
- Timer updates.
- Loading and error feedback.
- Radar-chart and summary views.

### Benefit

React keeps UI behavior organized and reusable. A component such as `ProgressBar`, `Timer`, `QuestionDisplay`, or `VoiceControls` can be reused instead of copying markup and logic.

## 3. Vite

Vite is the frontend development and build tool.

It provides:

- Fast local development startup.
- Hot module replacement.
- React plugin support.
- Production bundling.
- PDF worker configuration.

The project is configured to serve on port `5173`.

## 4. React Router DOM

React Router controls navigation without full server reloads.

The route progression is approximately:

```text
Home -> Login -> Role -> Experience -> Resume/Difficulty -> Interview -> Summary
```

### Benefit

This gives the application app-like navigation while remaining a single-page application.

## 5. React Context

`InterviewContext` acts as a shared state store for the user journey.

It holds:

- Candidate selections.
- Resume data.
- Chat history.
- Score breakdown.
- Strong and weak answers.
- Practice recommendations.

### Concept

This is client-side state lifting and global context. It prevents role, difficulty, and resume values from being lost as the user changes routes.

## 6. Tailwind CSS

Tailwind uses utility classes directly in JSX. It is used for layout, spacing, color, borders, responsiveness, overlays, and hover effects.

### Benefit

The project can build responsive interfaces quickly without maintaining a large custom CSS class hierarchy.

## 7. FastAPI

FastAPI is a Python framework for building REST APIs.

It provides:

- Automatic route registration.
- Pydantic request models.
- JSON request and response handling.
- Swagger/ReDoc documentation by default.
- CORS middleware support.
- Asynchronous endpoint handlers.

### Benefit

FastAPI is concise for AI-oriented APIs because LLM orchestration code and HTTP models can stay in Python.

## 8. Uvicorn

Uvicorn is the ASGI server that runs FastAPI.

In this project it starts on `0.0.0.0:8000` through `main.py`.

## 9. Pydantic

Pydantic validates and structures data models such as:

- Follow-up decisions.
- Score blocks.
- Interaction blocks.
- Session memory.
- Crew request and response objects.

### Benefit

Pydantic catches incompatible request shapes early and creates explicit contracts for LLM-adjacent data.

## 10. CrewAI

CrewAI is the core multi-agent framework.

It introduces:

- `Agent`: A role, goal, backstory, and model configuration.
- `Task`: Instructions and expected output for an agent.
- `Crew`: A collection of agents and tasks that can execute the work.

The project creates separate crews for first-question generation, answer evaluation, next-question generation, scoring, and final reporting.

### Benefit

Each AI responsibility remains isolated and can be modified independently.

## 11. Groq and Llama

Groq hosts the `llama-3.1-8b-instant` model used by the agents.

The environment variables are:

- `GROQ_API_KEY_1`
- `GROQ_API_KEY_2`
- `GROQ_API_KEY_3`
- `GROQ_API_KEY_4`

Each agent has a separate key variable in the current implementation.

### Benefit

Groq provides model inference for question generation and evaluation. Separating key variables can support separate quotas or accounts, but a production system should normally validate and manage secrets centrally.

## 12. Prompt Engineering

Prompt engineering is used to define:

- Agent role and backstory.
- Candidate role and experience.
- Difficulty.
- Resume context.
- Previously asked questions.
- Topics already covered.
- JSON output requirements.
- Scoring weights.
- Fallback behavior.

### Key Concept

A good prompt narrows the model's task and makes output easier to use in application code.

## 13. Adaptive Interview Flow

The Follow-Up Agent outputs one of:

- `different_question`.
- `followup`.
- `hard_followup`.

The choice changes what the interviewer does next.

This implements a small rule-based agentic workflow because model evaluation controls backend branching.

## 14. Weighted Scoring

The score formula is:

```text
Domain Knowledge x 0.30
+ Communication x 0.25
+ Confidence x 0.20
+ Depth x 0.25
```

This keeps scores explainable and consistent with a defined rubric.

### Benefit

Instead of a vague “good” or “bad” answer, the system gives a candidate multiple dimensions to improve.

## 15. Session Memory

The project uses a Python dictionary in `SessionMemoryManager`.

This is a local in-process memory pattern. It is useful for prototyping because it requires no database setup.

It contains:

- Asked questions.
- Covered topics.
- Interaction blocks.
- Running scores.
- Session timestamps.

### Limitation

It does not survive backend restarts and does not share state between server replicas.

## 16. PDF.js

PDF.js runs inside the browser to load a PDF and extract text from each page.

The process includes:

- Array buffer loading.
- Page iteration.
- Text-content extraction.
- Joining text items.
- Basic validation.

### Benefit

Resume text is available locally before the backend starts the interview, and the backend receives plain text rather than a binary PDF.

### Limitation

It does not perform OCR for scanned documents.

## 17. Speech Recognition

The browser's Web Speech API converts live spoken answers into text.

Key properties include:

- Continuous recognition.
- Interim results.
- Final result callbacks.
- English language selection.
- Browser-specific support variations.

### Benefit

Candidates can practice spoken responses instead of typing everything.

## 18. Speech Synthesis

The browser's Speech Synthesis API reads interviewer text aloud.

The project:

- Cancels any previous voice.
- Finds an English or preferred voice.
- Sets a slightly slower speaking rate.
- Uses a timer callback to indicate completion.

## 19. Speech Metrics

The project detects:

- Filler words.
- Filler ratio.
- Estimated words per minute.
- Estimated clarity.
- Estimated confidence.
- Optional audio silence or hesitation through utility code.

### Important Concept

These are heuristics. They are not equivalent to validated professional communication analysis.

## 20. Chart.js

Chart.js renders the final radar chart.

The chart compares:

- Communication.
- Confidence.
- Technical performance.
- Pace.
- Filler-word score.

### Benefit

A radial comparison makes multiple score dimensions easy to scan.

## 21. jsPDF

jsPDF creates a fallback PDF in the browser when the backend PDF is unavailable.

It can also export the transcript and fallback feedback.

## 22. ReportLab

ReportLab creates the main backend PDF report.

It uses:

- Document templates.
- Paragraph styles.
- Tables.
- Page breaks.
- Session data.
- Score interpretations.

### Benefit

The server can create a consistent downloadable document without relying on a browser PDF library.

## 23. REST and JSON

The frontend communicates with the backend using REST endpoints and JSON payloads.

A typical flow uses:

- `POST` to create or update interview state.
- `GET` to retrieve health and downloadable reports.

### Benefit

REST provides a straightforward contract that supports browser, mobile, and future API clients.

## 24. CORS

The backend allows cross-origin requests for development through FastAPI middleware.

For production, CORS should be restricted to the deployed frontend domain.

## 25. Environment Configuration

Python `dotenv` loads secrets from `backend/.env`.

Environment variables should contain API keys and deployment settings, not source-code constants.

## 26. Graceful Degradation

The application includes several fallback patterns:

- Text input if speech recognition fails.
- Default scores if model JSON parsing fails.
- Default report fields if report parsing fails.
- Browser PDF if backend PDF generation fails.
- Transcript download without backend services.

### Benefit

A secondary mode keeps the user experience usable when an external or parsing dependency fails.

## 27. JSON Parsing in LLM Workflows

CrewAI agents are asked to return JSON, but the model response is plain text.

The backend searches for the first `{` and last `}` and then calls `json.loads`.

### Benefit

It extracts structured data when model formatting is close to the requested format.

### Risk

Malformed or extra text can still break parsing, so structured-output models or response templates would improve reliability in production.

## 28. Conceptual Formula Summary

### Session Score

```text
Running Average =
(Current Average × Previous Interaction Count + New Final Score)
/ New Interaction Count
```

### Follow-Up Decision

```text
Confidence < 30  -> different_question
Confidence 30-70 -> followup
Confidence > 70  -> hard_followup
```

### Final Dimension Score

```text
0.30 × Domain Knowledge
+ 0.25 × Communication
+ 0.20 × Confidence
+ 0.25 × Depth
```

## 29. Software Engineering Concepts Demonstrated

- Separation of concerns.
- Component-based UI design.
- Context-based state management.
- REST API design.
- Model orchestration.
- Prompt engineering.
- Agent specialization.
- Session memory.
- Weighted scoring.
- Adaptive branching.
- Error handling and fallbacks.
- Document generation.
- Speech and multimedia integration.
- Asynchronous browser interaction.
- Local development configuration.
- Environment secret management.

## 30. Production Enhancements

The next mature architecture would add:

- A database.
- Authentication.
- API versioning.
- Structured model output.
- OCR for resumes.
- Redis sessions.
- Object storage for PDFs.
- Background workers.
- Docker containers.
- Observability.
- End-to-end tests.
- Rate limiting.
- Privacy controls.
