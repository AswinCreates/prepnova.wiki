## About the Project

PrepNova is an AI-powered mock interview platform designed to help students and job seekers prepare for interviews with confidence.

Users can create personalized interview sessions based on their preferred mode, domain, difficulty level, target role, and job description. They can answer questions by typing or speaking and receive structured feedback about their performance.

PrepNova helps users follow a simple improvement cycle:

1. Choose what to practice.
2. Answer realistic, timed questions.
3. Review the score and feedback.
4. Understand strengths and weaknesses.
5. Retry questions that need improvement.

The project was developed as an academic BCA fifth-semester minor project.

## Key Features

### Personalized Mock Interviews

Users can configure interviews according to their goals:

- Technical or HR interview mode
- Specific interview domain
- Easy, medium, or hard difficulty
- Custom number of questions
- Optional target job role
- Optional job description

Each interview also includes compulsory behavioral questions to provide a balanced evaluation.

### Timed Interview Sessions

Every question has a time limit based on the selected difficulty level. This helps users practice answering clearly and confidently under realistic interview pressure.

### Typed and Voice Answers

Users can answer questions by typing or speaking.

The voice interview feature can:

- Read questions aloud
- Capture spoken answers
- Convert speech into editable text
- Allow users to review the transcript before submitting it

Typed and voice answers use the same evaluation workflow.

### AI-Assisted Evaluation

After completing an interview, users receive:

- Overall score
- Performance summary
- Strengths
- Areas for improvement
- Question-by-question scores
- Detailed feedback
- Improvement suggestions

PrepNova supports multiple AI providers, including OpenAI-compatible services, Gemini, and Anthropic.

If the AI service is unavailable, the platform uses a deterministic fallback evaluator so users can still receive useful feedback.

### Progress Dashboard

The dashboard provides an overview of the user's progress, including:

- Total interviews completed
- Average score
- Best score
- Domain-wise performance
- Score timeline
- Recent interview results

### Interview History

Users can review previous interview attempts and track their improvement over time.

Each history entry includes:

- Interview mode
- Domain
- Difficulty
- Completion date
- Final score
- Interview status

### Focused Retry Sessions

After an interview is evaluated, users can retry their lowest-scoring questions in a new focused session.

This helps users work directly on weak areas without repeating the entire interview.

### Answer Story Vault

The Story Vault helps users prepare reusable behavioral interview answers using the STAR method:

- Situation
- Task
- Action
- Result

Users can save stories, add skill tags, and reuse them during HR and behavioral interviews.

### Leaderboard

The leaderboard allows users to compare their performance with other candidates.

It provides a motivating way to track progress while keeping interview preparation engaging.

### Support and Notifications

Users can:

- Create support tickets
- Send messages to support staff
- Track ticket status
- Receive notifications
- Mark notifications as read

### Admin Console

Administrators can manage platform activity through the admin dashboard.

Admin features include:

- Account management
- Login and activity analytics
- Question management
- Adding new interview questions
- Creating additional administrators
- Support ticket management
- Leaderboard management

## Technology Stack

### Frontend

- React
- Vite
- Tailwind CSS
- React Router
- Axios
- Recharts
- React Hook Form
- Zod
- Lucide React
- React Hot Toast

### Backend

- Node.js
- Express.js
- JSON Web Tokens
- bcryptjs
- Zod validation

### Database

- PostgreSQL

### AI and Speech

- Provider-agnostic AI evaluation service
- OpenAI-compatible providers
- Gemini
- Anthropic
- Browser Speech API
- Speech-to-text transcription

## System Architecture

```text
User
 │
 ▼
React Frontend
 │
 │ Axios API Requests
 ▼
Express REST API
 │
 ├── Authentication Middleware
 ├── Validation Middleware
 ├── Interview Controllers
 ├── Evaluation Services
 ├── Admin Controllers
 └── Support Controllers
 │
 ▼
PostgreSQL Database