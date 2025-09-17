# AI-Powered Ticket Management System

An AI-assisted support ticketing system that categorizes, prioritizes, and assigns tickets to the right moderators. This repo is a monorepo with a Node/Express backend and a React (Vite + Tailwind) frontend.

## 🚀 Features

- **AI triage**: categorization, priority, related skills, and helpful notes via Gemini
- **Smart assignment**: matches moderators by skills; admin fallback
- **Roles & auth**: User, Moderator, Admin with JWT auth
- **Background jobs**: Inngest-powered asynchronous ticket processing
- **Email notifications**: Mailtrap (via Nodemailer)

## 🗂️ Monorepo Structure

```
ai-ticket-assistant/   # Backend (Express, MongoDB, Inngest, Gemini)
ai-ticket-frontend/    # Frontend (React, Vite, Tailwind, React Router)
```

## 🛠️ Tech Stack

- **Backend**: Node.js (Express), MongoDB, JWT, Inngest, Nodemailer
- **AI**: Google Gemini via `@inngest/agent-kit`
- **Frontend**: React 19, Vite 6, Tailwind CSS 4, React Router 7

## 📋 Prerequisites

- Node.js 18+
- MongoDB connection string
- Google Gemini API key
- Mailtrap SMTP credentials

## ⚙️ Setup

1) Clone and install

   ```bash
   git clone <repository-url>
cd AI-ticket-system

# Backend
cd ai-ticket-assistant && npm install

# Frontend
cd ../ai-ticket-frontend && npm install
   ```

2) Backend environment (.env in `ai-ticket-assistant/`)

   ```env
# Server
PORT=3000
APP_URL=http://localhost:3000

# Database
   MONGO_URI=your_mongodb_uri

# Auth
   JWT_SECRET=your_jwt_secret

   # Email (Mailtrap)
   MAILTRAP_SMTP_HOST=your_mailtrap_host
   MAILTRAP_SMTP_PORT=your_mailtrap_port
   MAILTRAP_SMTP_USER=your_mailtrap_user
   MAILTRAP_SMTP_PASS=your_mailtrap_password

   # AI (Gemini)
   GEMINI_API_KEY=your_gemini_api_key
```

Frontend does not require env for local development by default.

## ▶️ Run Locally

In two terminals:

1) Backend (Express + MongoDB)

   ```bash
cd ai-ticket-assistant
   npm run dev
# Server: http://localhost:3000
   ```

Optional: start Inngest local dev UI (recommended during development)

   ```bash
cd ai-ticket-assistant
   npm run inngest-dev
# Inngest UI: http://localhost:8288
```

2) Frontend (Vite)

```bash
cd ai-ticket-frontend
npm run dev
# App: http://localhost:5173
```

## 📝 API Endpoints (backend)

Base URL: `http://localhost:3000`

- **Auth** (`/api/auth`)
  - `POST /signup` – register
  - `POST /login` – login (returns JWT)
  - `POST /logout` – logout
  - `GET /users` – list users (Admin only)
  - `POST /update-user` – update role & skills (Admin only)

- **Tickets** (`/api/tickets`)
  - `POST /` – create ticket (auth required)
  - `GET /` – list current user's tickets (auth required)
  - `GET /:id` – ticket details (auth required)

- **Inngest** (`/api/inngest`) – Inngest dev middleware endpoint

Include header `Authorization: Bearer <JWT>` for protected routes.

## 🔄 Ticket Flow

1. User creates a ticket → saved in DB
2. `on-ticket-create` Inngest function analyzes with Gemini → summary, priority, helpful notes, related skills
3. System assigns moderator by skill match; falls back to admin if none
4. Notification email sent to the assigned moderator

## 🧪 Quick Test (cURL)

   ```bash
   curl -X POST http://localhost:3000/api/tickets \
   -H "Content-Type: application/json" \
   -H "Authorization: Bearer YOUR_JWT_TOKEN" \
   -d '{
     "title": "Database Connection Issue",
     "description": "Experiencing intermittent database connection timeouts"
   }'
   ```

## 🔍 Troubleshooting (Windows-friendly)

- **Ports in use**: free a port
  - PowerShell (list): `Get-Process -Id (Get-NetTCPConnection -LocalPort 3000).OwningProcess`
  - Kill: `Stop-Process -Id <PID> -Force`
- **Gemini errors**: verify `GEMINI_API_KEY`, quota, and request JSON shape
- **Email issues**: verify Mailtrap host/port/user/pass and that port matches `secure: false`

## 📦 Key Dependencies (pinned by package.json)

- Backend
  - `@inngest/agent-kit` ^0.8.0, `inngest` ^3.38.0
  - `express` ^5.1.0, `mongoose` ^8.15.1, `jsonwebtoken` ^9.0.2
  - `bcrypt` ^6.0.0, `dotenv` ^16.5.0, `cors` ^2.8.5, `nodemailer` ^7.0.3

- Frontend
  - `react` ^19.1.0, `react-router-dom` ^7.6.1
  - `vite` ^6.3.5, `tailwindcss` ^4.1.8, `@tailwindcss/vite` ^4.1.8

## 🤝 Contributing

This code accompanies a tutorial/video series; external contributions are not accepted.

## 🙏 Acknowledgments

- Inngest for background job processing
- Google Gemini for AI capabilities
- Mailtrap for email testing
- MongoDB for the database
