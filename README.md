# SahaayaMind

**AI-Powered Cognitive Wellness Platform for Elderly Users**  
Smart India Hackathon 2026 (`SIH26003`) | Team Arbalest (`AI006`)

**Live Demo:** https://sahaayamind.onrender.com

---

## Overview

SahaayaMind is an accessible cognitive wellness web platform designed for elderly individuals, featuring interactive cognitive exercises, progress tracking, multilingual support, and an AI-powered companion and advisory experience.

It runs on a zero-dependency Node.js HTTP server (`server.js`) that serves static assets and provides backend API routes for memory performance scoring and Gemini AI proxying.

---

## Features

- **Main Portal & Dashboard** (`index.html`, `pages/dashboard.html`) — Simple, elderly-friendly navigation across all wellness modules.
- **Memory Game** (`pages/memory.html`) — Card-matching cognitive exercise with audio feedback (`js/audioEffects.js`), level progression (`js/levels.js`), and performance scoring (`js/memoryLogistics.js`).
- **Attention Game** (`pages/attention.html`) — Visual focus and attention training module.
- **Progress & Results** (`pages/progress.html`, `pages/result.html`) — Session history, streaks, and performance tracking.
- **AI Companion & Doctor Advisory** (`pages/chat.html`, `pages/ai-insights.html`) — Gemini-powered conversational companion and insights via `/api/gemini/*`.
- **Multilingual & Accessibility Support** (`js/i18n.js`, `js/accessibility.js`) — Supports English (`en`), Hindi (`hi`), Marathi (`mr`), Assamese (`as`), and Bodo (`brx`).

---

## Tech Stack

- **Frontend:** HTML5, CSS3 (`css/`), Vanilla JavaScript (`js/`)
- **Backend:** Pure Node.js (`http`, `https`, `fs`, `path`, `zlib`) in `server.js` (no external npm dependencies)
- **AI Integration:** Google Gemini API (`generativelanguage.googleapis.com`)
- **Hosting:** Render Web Service

---

## Project Structure

```text
SahaayaMind/
├── index.html              # Main landing portal
├── server.js               # Zero-dependency Node.js HTTP & API server
├── package.json            # Project metadata and start script
├── start.bat               # Windows quick-start launcher
├── assets/                 # Media and static assets
├── css/                    # Stylesheets (style, components, levels, polish)
├── js/                     # Application logic, i18n, audio, AI & scoring engines
└── pages/                  # App pages (dashboard, memory, attention, progress, result, chat, ai-insights)
```

---

## Running Locally

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)

### Start the Server
```bash
git clone https://github.com/gracieM2007/SahaayaMind.git
cd SahaayaMind
npm start
```
*(On Windows, you can also double-click `start.bat` to launch the server and open `http://localhost:3000/`.)*

### Environment Variables
| Variable | Description | Default |
|---|---|---|
| `PORT` | Port the HTTP server listens on | `3000` |
| `GEMINI_API_KEY` | Google Gemini API key used by `/api/gemini/*` | Optional (can also be set in app settings) |

---

## API Endpoints

- `GET /api/gemini/status` — Returns Gemini proxy status, default model, and supported languages.
- `POST /api/gemini/*` — Proxies chat/insight requests to the Google Gemini API.
- `POST /api/memory/calculate-score` — Computes accuracy, attempt efficiency, time pacing, and overall memory score.
- `GET /api/memory/streak-info` — Returns memory scoring formula, streak rule, and reference norms.

---

## License

MIT — Team Arbalest (`AI006`)
