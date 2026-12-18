# AI Interview System — AI-Assisted Recruitment & Interview Platform

AI Interview System is a web-based recruitment and interview management platform designed to help organizations organize candidate applications, interview scheduling, interview sessions, verification, and candidate evaluation.

The platform combines a candidate-facing recruitment experience, administrative workflows, backend application services, and a separate meeting automation worker.

---

## 1. Problem Statement

Recruitment involves multiple connected activities: collecting applications, reviewing candidate information, scheduling interviews, communicating with candidates, conducting interviews, and evaluating results.

When these activities are handled manually or across disconnected tools, recruitment teams may experience:

- Repeated manual work while collecting and organizing candidate information.
- Difficulty coordinating interview schedules.
- Inconsistent interview processes across candidates.
- Time-consuming candidate verification and evaluation.
- Limited visibility into candidate progress and interview status.
- Extra effort coordinating online interview meetings and related tools.

Recruitment teams need a more organized process that connects candidate intake, interviews, and evaluation.

## 2. Why We Built It

We built this platform to bring important recruitment and interview activities into one application.

The goal is to simplify candidate intake, make interview coordination more structured, support AI-assisted interview experiences, and give administrators a clearer view of candidate progress.

The project also explores how AI services and browser automation can support parts of the recruitment and interview process.

## 3. Our Solution

The system provides a connected workflow for candidates and recruitment administrators.

Candidates can submit their information through a recruitment form and participate in scheduled interview workflows. Administrators can manage candidate information, coordinate interview schedules, and review evaluation-related information.

The application is divided into three main technical parts:

- **Frontend Application:** Candidate and admin-facing web experiences.
- **Backend API:** Authentication, candidate, interview, project, and related application services.
- **Meeting Automation Worker:** A separate Python service for browser-based meeting and audio tasks.

This separation keeps the user interface, core business logic, and meeting automation responsibilities organized.

## 4. Key Features

### Candidate Recruitment
- Web-based recruitment form.
- Candidate information submission.
- Resume and document submission.
- Candidate-facing application workflow.
- Candidate verification flow.

### Interview Management
- AI-assisted interview sessions.
- Interview scheduling and slot management.
- Calendar integration.
- Candidate interview workflow management.
- Support for multiple interview languages.

### Candidate Evaluation
- Candidate performance evaluation.
- Interview-related scoring and analytics.
- Organized candidate information for administrative review.

### Interview Monitoring & Automation
- Interview monitoring and proctoring capabilities.
- Browser-based meeting automation.
- Speech-to-text and text-to-speech components in the meeting worker.
- Supporting services for meeting and audio workflows.

### Administration
- Admin-facing candidate and interview management.
- Candidate status and workflow coordination.
- Separate application routes and services for administrative and candidate experiences.

## 5. Technology Stack

### Frontend
- **Next.js 14** — Web application framework.
- **React** — User interface components.
- **JavaScript / TypeScript** — Frontend application development, as used in the project.

### Backend
- **Node.js** — Backend runtime.
- **Express.js** — API and server framework.
- **MongoDB** — Application database.

### Meeting Automation Worker
- **Python** — Worker implementation.
- **Playwright** — Browser automation.
- **Deepgram** — Speech-to-text integration.
- **Kokoro TTS** — Text-to-speech component.

### Testing
- **Jest** — Backend test suites.
- **Pytest** — Meeting worker tests.
- **ESLint** — Frontend linting.

## 6. Architecture

The platform uses a separated frontend, backend, and meeting-worker structure.

### Frontend Layer

The Next.js application provides the user-facing pages and workflows. It includes separate areas for administrators, students/candidates, interview sessions, and verification.

### Backend Layer

The Node.js and Express backend provides APIs and application services. The documented backend structure includes modules for authentication, interviews, candidates, projects, AI, and bot control. It also includes shared middleware, configuration, and service utilities.

### Database Layer

MongoDB stores application data used by the backend, including candidate and interview-related information.

### Meeting Automation Layer

The Python meeting worker uses Playwright for browser automation and includes speech-related components for audio input and output. It operates as a separate service from the main web application.

### High-Level Request Flow

1. A candidate or administrator interacts with the Next.js frontend.
2. The frontend communicates with the Express backend through application APIs.
3. The backend handles authentication, business logic, and database operations.
4. When meeting automation is required, the backend/application workflow uses the separate Python worker.
5. Interview and candidate information is made available to the relevant application workflows.

## 7. Challenges & Learning

Building an AI-assisted interview platform involves coordinating several different technical areas.

Important engineering and learning areas include:

- Designing candidate and administrator workflows.
- Structuring REST APIs and backend modules.
- Managing authentication and candidate-related data.
- Coordinating interview scheduling and calendar integration.
- Integrating AI and speech-related services.
- Automating browser-based meeting workflows.
- Separating the main application backend from the Python worker.
- Testing backend services, frontend builds, and automation workflows.

The project provides practical learning in full-stack development, API design, database integration, AI service integration, browser automation, and multi-service application architecture.

---

## Repository Structure

```text
AI_Interview_System_/
├── frontend/       # Next.js web application
├── backend/        # Node.js and Express API
├── meeting-bot/    # Python meeting automation worker
└── docs/           # Project documentation and screenshots
```

## Local Development

### Prerequisites
- Node.js 18+
- npm 9+
- MongoDB (local instance or MongoDB Atlas)
- Python environment for the meeting worker

### Frontend & Backend

Install dependencies in the respective `frontend/` and `backend/` directories, configure the required environment variables, and start each service using its project scripts.

### Meeting Worker

Install the Python dependencies listed in `meeting-bot/requirements.txt` and configure the required speech and meeting service credentials before running the worker.

> **Note:** Environment variables and external service credentials must be configured locally. Do not commit API keys, passwords, or other secrets to the repository.
