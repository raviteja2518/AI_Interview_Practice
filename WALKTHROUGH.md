# AI Interview Practice Partner: Application Walkthrough

This guide explains how to use the application from opening it in a browser through downloading the final interview report.

## Prerequisites

Before starting, make sure:

- The FastAPI backend is running at `http://localhost:8000`.
- The React frontend is running at `http://localhost:5173`.
- Four valid Groq API keys are configured in `backend/.env`.
- You are using Chrome or Microsoft Edge for the best voice-recognition experience.
- Microphone permission is allowed if you want to speak answers.

Start the backend:

```powershell
cd backend
.\venv\Scripts\Activate.ps1
python main.py
```

Start the frontend in another terminal:

```powershell
cd Interview_prac\Interview_Practice
npm run dev
```

Open:

```text
http://localhost:5173
```

## Walkthrough Overview

```mermaid
flowchart LR
    A[Home] --> B[Login]
    B --> C[Role]
    C --> D[Experience]
    D --> E[Difficulty]
    E --> F[Resume]
    F --> G[Interview]
    G --> H[Summary]
    H --> I[PDF, Feedback, or Transcript]
```

## 1. Home Page

The application opens on the Home page.

The Home page introduces the AI Interview Practice Partner and provides a way to begin the onboarding process.

Typical action:

1. Read the project introduction.
2. Select **Get Started** or the available entry button.
3. Continue to the Login page.

## 2. Login Page

The Login page is currently a demonstration login flow.

You can enter:

- Email address.
- Password.

The backend accepts the demo credentials and creates a session ID for the login flow.

Typical action:

1. Enter an email address and password.
2. Select **Login**.
3. Continue to role selection.

## 3. Role Selection

On the Role Selection page, choose the position you want to practice for.

Examples include:

- Software Engineer.
- Data Scientist.
- Product Manager.
- Sales.
- Other available roles in the application.

The selected role is stored in the shared React `InterviewContext` and later sent to the backend.

It affects:

- The first interview question.
- Follow-up questions.
- Scoring context.
- Final report context.

Typical action:

1. Review the available roles.
2. Select the role matching your target interview.
3. Continue to experience selection.

## 4. Experience Selection

Choose the experience level closest to your background.

The experience level helps the Interviewer Agent decide the expected depth of knowledge and the difficulty of questions.

Typical selections include:

- Fresher or `0`.
- `0-1` years.
- `1-2` years.
- `2-3` years.
- `3-5` years.
- `5+` years.

Typical action:

1. Select your experience range.
2. Continue to difficulty selection or resume upload, depending on the page sequence.

## 5. Difficulty Selection

Choose the interview difficulty:

- Easy.
- Medium.
- Hard.
- Expert.

Difficulty controls how challenging the generated question should be. It does not prevent an easy question if an answer is incomplete or weak, because the Follow-Up Agent can decide to move to a different topic or ask for clarification.

Typical action:

1. Select a difficulty level.
2. Continue to resume preparation.

## 6. Resume Preparation

The application provides two options:

- Upload an existing PDF resume.
- Build a resume inside the application.

### 6.1 Upload a PDF Resume

On the Resume Upload page:

1. Drag a PDF into the upload area or select it with the file picker.
2. The frontend checks the file size and file type.
3. PDF.js extracts text from every readable page.
4. The extracted text is stored in React Context and local storage.
5. Continue to the interview.

The maximum upload size is 5 MB.

Text-based PDFs work best. A scanned image-only resume may require OCR or the resume builder.

### 6.2 Build a Resume

The Resume Builder lets you enter resume information directly.

You may add:

- Name and contact details.
- Career objective.
- Work experience.
- Education.
- Skills.
- Projects.
- Certifications.

The application converts the entered information into resume text and sends it to the Interviewer Agent at interview start.

### Resume Personalization

When resume text is available, the interviewer can prioritize questions about:

- Specific technologies.
- Listed projects.
- Work responsibilities.
- Achievements.
- Relevant skills.
- Technical decisions.

## 7. Interview Screen

Selecting **Start Interview** opens the Chat/Interview screen.

The frontend sends this information to the backend:

```json
{
  "session_id": "session_unique_id",
  "role": "Selected role",
  "experience": "Selected experience",
  "difficulty": "Selected difficulty",
  "resume_text": "Extracted or entered resume text"
}
```

The backend creates an interview session and asks the Interviewer Agent to generate the first question.

### 7.1 Interview Elements

The interview screen includes:

- The interviewer question.
- Chat-style candidate and interviewer messages.
- Voice input controls.
- A text input field.
- An interview timer.
- A progress indicator.
- Feedback and score messages.
- An option to end the interview.

## 8. Answering with Text

To answer by typing:

1. Enter the answer in the text field.
2. Select **Send**.
3. Wait while the answer is evaluated.
4. Read any acknowledgment and generated feedback.
5. Answer the next question.

Typed answers follow the same backend evaluation pipeline as spoken answers.

## 9. Answering with Voice

To answer by microphone:

1. Select the microphone or **Start Listening** button.
2. Allow browser microphone access if prompted.
3. Speak clearly in English.
4. Wait for the browser to detect the final spoken phrase.
5. The answer is submitted automatically.

Voice recognition uses the browser Web Speech API.

For stable behavior:

- Use Chrome or Microsoft Edge.
- Reduce background noise.
- Wait until your sentence is complete before pausing.
- Keep the browser window and microphone active.

The browser text-to-speech feature may read:

- The interviewer question.
- Acknowledgment text.
- Final interview completion text.

## 10. Acknowledgment and Processing

After a response is submitted:

1. The answer appears in the chat.
2. The frontend performs basic filler-word and pace analysis.
3. Acknowledgment text appears to make the conversation feel natural.
4. The backend Follow-Up Agent evaluates answer quality.
5. The Interviewer Agent generates the next question.
6. The Scoring Agent scores the completed interaction.
7. The frontend displays feedback and the interaction score.

There is a short waiting period while the CrewAI agents run.

## 11. Adaptive Follow-Up Behavior

The Follow-Up Agent chooses among three strategies.

### Weak or Vague Answer

If the answer is incomplete or likely incorrect, the agent may move to a completely different topic.

```text
Decision: different_question
```

This prevents spending the whole interview stuck on one weak area.

### Partial Answer

If the answer contains useful information but lacks detail, the agent may clarify or expand the same topic.

```text
Decision: followup
```

### Strong Answer

If the answer appears complete and confident, the agent may request harder or deeper reasoning.

```text
Decision: hard_followup
```

The returned decision controls interview direction. Even when the backend says `hard_followup`, the Interviewer Agent still creates the actual next question.

## 12. Question Repetition Prevention

The backend tracks:

- All previously asked questions.
- All topics covered.
- The current conversation session.

The Interviewer Agent receives this history and is instructed not to repeat previous questions or stay on topics already covered when a new topic is required.

## 13. Interview Timer

The interview uses a 10-minute timer.

The timer:

- Starts when the interview begins.
- Updates the progress indicator.
- Ends the interview automatically at zero.
- Requests the final report from the backend.
- Navigates to the Summary page after a short message.

If you finish earlier, use the **End Interview** button.

## 14. Scoring Dimensions

The Scoring Agent evaluates each answer across four dimensions.

| Dimension | Meaning |
|---|---|
| Domain Knowledge | Technical accuracy and role knowledge |
| Communication | Clarity and answer structure |
| Confidence | Conviction and hesitation |
| Depth | Detail, examples, reasoning, and completeness |

The final interaction score uses this weighted formula:

```text
Final Score =
(Domain Knowledge x 0.30)
+ (Communication x 0.25)
+ (Confidence x 0.20)
+ (Depth x 0.25)
```

Every dimension is intended to be interpreted from 0 to 100.

## 15. Live Speech Metrics

The frontend also estimates communication metrics from submitted text:

- Filler-word count.
- Filler-word ratio.
- Estimated words per minute.
- Estimated clarity score.
- Estimated confidence score.

These values are demonstration-oriented estimates. They are not clinical measurements or validated human-resource assessments.

## 16. Ending the Interview

There are two ways to end:

### Time Expiration

The timer reaches zero and the system concludes the interview automatically.

### Manual Finish

The user selects the End Interview action.

At this stage:

1. Speech recognition is stopped.
2. The frontend sends `/crew-interview-end`.
3. Session memory creates a summary.
4. The Feedback Agent generates a report.
5. ReportLab creates a backend PDF.
6. The session is deleted from memory.
7. The frontend stores final report metadata in local storage.
8. The browser navigates to the Summary page.

## 17. Summary Page

The Summary page displays the final results.

Depending on the generated data, it may show:

- Overall assessment.
- Strengths.
- Areas for improvement.
- Communication analysis.
- Technical-depth analysis.
- Recommendations.
- Average final score.
- Total questions or interactions.
- Covered topics.
- Hire verdict.
- Confidence level.

The Summary page also displays a radar chart using:

- Communication.
- Confidence.
- Technical score.
- Pace.
- Filler-word score.

## 18. Downloading the Report

The frontend downloads a backend-generated PDF when `pdf_filename` is available.

The browser requests:

```text
http://localhost:8000/download-report?filepath=<filename>
```

The PDF includes:

- Role.
- Experience.
- Difficulty.
- Date.
- Total questions.
- Total interactions.
- Overall score.
- Performance level.
- Question-by-question feedback.
- Dimension scores.
- Analysis and recommendations.

## 19. Downloading the Transcript

The transcript download creates a text file containing:

- The selected role.
- Date.
- Interviewer messages.
- Candidate answers.
- Conversation order.

This makes it possible to review the exact interview outside the browser.

## 20. Downloading Text Feedback

The feedback download creates a text report containing:

- Overall assessment.
- Strengths.
- Weak areas.
- Communication analysis.
- Technical-depth analysis.
- Recommendations.
- Hire verdict or confidence data when generated.

## 21. Starting Again

The Practice Again action resets:

- Selected role.
- Experience.
- Difficulty.
- Resume file and text.
- Chat history.
- Score breakdown.
- Best answers.
- Weak answers.
- Practice recommendations.

The user can then begin with a different role or difficulty.

## 22. Troubleshooting

### Backend Does Not Start

Verify:

```powershell
python --version
```

Use Python 3.11 and activate the backend virtual environment.

### Frontend Cannot Connect

Confirm:

- Backend is running on port `8000`.
- Frontend is running on port `5173`.
- `src/api.js` contains `http://localhost:8000`.
- Browser CORS is not blocking requests.

### AI Response Is Missing

Check:

- All Groq environment variables exist.
- The variables are in `backend/.env`.
- The backend terminal shows no key or network errors.

### Speech Recognition Is Not Working

- Use Chrome or Edge.
- Allow microphone permission.
- Check the operating-system microphone settings.
- Continue using text input if browser speech APIs are unavailable.

### Resume Text Is Not Extracted

- Confirm the PDF is text-based.
- Try a smaller PDF.
- Re-save or export the PDF.
- Use the Build Resume page instead.

### PDF Download Is Missing

The backend may have fallen back to report data without generating a PDF. The Summary page should offer a local PDF or text-feedback fallback when implemented by the current build.

## 23. Presentation Demonstration Checklist

For a live demo:

1. Start the backend and verify `/health`.
2. Start the frontend.
3. Select a familiar role such as Software Engineer.
4. Select a medium or hard difficulty.
5. Upload a real text-based resume or build one.
4. Start the interview.
6. Demonstrate typed input first.
7. Demonstrate voice input if Chrome/Edge microphone access works.
8. Answer one question briefly and one answer strongly.
9. End the interview manually.
10. Open the Summary page.
11. Download the backend PDF.
12. Download the transcript or feedback fallback.
13. Explain that the following can change per answer:
    - Follow-up type.
    - Next question.
    - Feedback.
    - Dimension scores.

## 24. Recommended Screens to Capture

For a README or presentation deck, capture:

- Home page.
- Role-selection page.
- Experience and difficulty pages.
- Resume-upload page.
- Active interview screen.
- Feedback and score display.
- Summary radar chart.
- Downloaded PDF report.

## 25. Safety and Interpretation

The generated feedback is intended for interview practice. It should not be treated as:

- A hiring decision.
- A clinical confidence diagnosis.
- A legally reliable employment assessment.
- A guaranteed prediction of interview performance.

The model and browser heuristics provide educational feedback that should be reviewed by the candidate or a human mentor.
