#  Salt & Light: Missionary–Church Connection Platform

**Evangelium**—also known as *Salt & Light*—is a full‑stack web application designed to connect missionaries and churches, building supportive, meaningful relationships through modern, scalable tech.

---

##  Purpose & Scope

This application enables missionaries to share needs, updates, and personal profiles, while allowing churches and supporters to discover, filter, and connect meaningfully. It emphasizes mutual discovery, support, and streamlined communication.

---

##  Technical Stack

- **Backend**: Django (Python)
  - REST API for user management, listings, matchmaking, messaging
  - Guards business logic, authentication, data persistence
- **Frontend**: Vue.js
  - Responsive user interfaces, dynamic filtering, intuitive UX
- **Other Tools**:
  - Docker Compose (`compose.yaml`) orchestration
  - Git hooks for automated linting and protection against direct main pushes (`.githooks`)
  - Dependency management (`requirements.txt`, `package.json`, `package-lock.json`)
  
---

##  Getting Started — Local Setup

Use this guide to run the app locally for testing and development:

1. Clone the repo and open in VS Code.
2. Navigate into the `app/` folder via Integrated Terminal.
3. Ensure Python and pip are installed.
4. Install backend dependencies:
   `pip install -r requirements.txt`
   
Set up Git hooks to enforce quality controls:
   `git config core.hooksPath .githooks`

Launch the server:
   `python3 manage.py runserver`

In a separate terminal, install frontend dependencies and start the Vue.js dev server:
   `cd Frontend
   npm install
   npm run serve`

Architecture Overview
[Frontend (Vue.js)] ⇄ [Backend API (Django)] ⇄ [Database]
Frontend handles:
User sign-up/login
Search, filters, profile management
Matching and messaging features

Backend manages:
Authentication and secure endpoints
Business logic, data models (missionary profiles, tags, filters)
Matching algorithm

DevOps:
Docker/compose for containerized services
Git hooks to maintain clean development workflow
Development Workflow

Branches: Feature branches → Pull Requests → Code review → Merge into main

Code Quality: Linters and pre-push hooks enforce style and correctness.

Deployments: Planned for staging and production via Docker orchestration.
