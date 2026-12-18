# AI Interview System

An AI-assisted recruitment and interview management platform that helps teams manage candidate intake, interview scheduling, interview sessions, verification, and candidate evaluation.

## 1. Problem Statement
Recruitment teams often manage applications, scheduling, candidate communication, interviews, and evaluations across separate tools. This creates manual work and makes the hiring process harder to coordinate.

## 2. Why We Built It
We built this platform to bring key recruitment activities into one workflow and make candidate screening and interview coordination more organized.

## 3. Our Solution
The system provides a recruitment workflow for candidate submissions, scheduling, AI-assisted interviews, verification, and evaluation, supported by a web application and backend services.

## 4. Key Features
- Candidate registration and recruitment form
- Resume submission and candidate verification
- AI-assisted interview sessions
- Interview scheduling and calendar integration
- Interview monitoring and proctoring capabilities
- Candidate evaluation and performance analytics
- Multi-language interview support
- Admin and candidate-facing application flows

## 5. Technology Stack
- **Frontend:** Next.js 14
- **Backend:** Node.js and Express
- **Database:** MongoDB
- **Interview worker:** Python
- **Browser automation:** Playwright
- **Speech components:** Deepgram STT and Kokoro TTS (as documented for the meeting worker)

## 6. Architecture
The platform is organized into a Next.js frontend, an Express backend, and a separate Python meeting worker. The frontend supports candidate and admin workflows, the backend provides APIs and application services, and the worker supports browser-based meeting and audio tasks.

## 7. Challenges & Learning
Key learning areas include designing recruitment workflows, coordinating frontend and backend services, integrating calendar and speech technologies, handling candidate data, and building reliable browser-based interview automation.

## Project Structure
- `frontend/` — Next.js application
- `backend/` — Node.js and Express API
- `meeting-bot/` — Python meeting automation worker
- `docs/` — Project documentation and screenshots

## Repository Note
This repository currently contains project documentation. Application source code and verified setup instructions should be added when the corresponding source files are published.
