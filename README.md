# Sahynex — AI-Powered GitHub Issue Agent

> Automatically solves GitHub issues using Google Gemini AI, creates branches, writes code, opens pull requests, and waits for your approval before merging — all from a single dashboard.

---

## What It Does

1. **Connects to your GitHub repo** — link any repository with a Personal Access Token.
2. **Watches for issues** — via GitHub webhooks or manual triggers in the UI.
3. **Runs an AI agent pipeline** — powered by Google ADK + Gemini, which:
   - Reads the issue description
   - Creates a dedicated `agent/issue-N` branch
   - Inspects and edits relevant source files
   - Opens a Pull Request with a full description
   - Reviews its own changes for risk and correctness
4. **Shows you a diff review** — renders changed files, patch lines, and a risk summary.
5. **Waits for your approval** — one-click approve/merge or reject in the Review page.
6. **Streams live progress** — real-time log updates over WebSocket as the agent works.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS |
| Backend | FastAPI (Python 3.12+), Uvicorn |
| AI Agent | Google ADK 1.27+, Gemini 2.0 Flash |
| GitHub Tools | Model Context Protocol (`@modelcontextprotocol/server-github`) |
| Real-time | WebSockets (FastAPI native) |
| Storage | File-based JSON DB (dev) |
| Auth | JWT + Fernet-encrypted token storage |

---

## Project Structure

```
Sahynex/
├── src/                        # React frontend
│   ├── App.jsx                 # Root app, session auth, routing
│   ├── components/
│   │   ├── auth/               # Login, signup, repo setup
│   │   ├── layout/             # Sidebar navigation
│   │   ├── pages/              # Dashboard, Issues, Review, Resolver, Inbox...
│   │   └── ui/                 # Shared primitives
│   └── data/mockData.js
├── backend/
│   ├── main.py                 # FastAPI app entry point
│   ├── agent.py                # Agent pipeline, run lifecycle, telemetry
│   ├── agent_pipeline.py       # ADK SequentialAgent definitions
│   ├── auth.py / auth_utils.py # JWT auth endpoints
│   ├── repos.py                # GitHub repo connect/disconnect
│   ├── issues.py               # Proxy GitHub Issues API
│   ├── webhooks.py             # GitHub webhook receiver
│   ├── database.py             # File-based JSON persistence
│   ├── ws_manager.py           # WebSocket broadcast manager
│   ├── schemas.py              # Pydantic request/response models
│   ├── .env.example            # Environment variable template
│   └── requirements.txt
├── package.json                # npm scripts (concurrent dev start)
└── README.md
```

---

## Quick Start

### Prerequisites

- Python 3.12+
- Node.js 20+
- A [Google AI Studio](https://aistudio.google.com) API key
- A GitHub Personal Access Token with `repo`, `issues`, `pull_requests` scopes

### 1. Clone and install

```bash
git clone https://github.com/SambhramAlva/Sahynex.git
cd Sahynex
npm install
```

### 2. Configure the backend

```bash
cd backend
cp .env.example .env
```

Edit `backend/.env`:

```env
GOOGLE_API_KEY=your_google_ai_studio_key
JWT_SECRET_KEY=at_least_32_random_characters
FERNET_KEY=your_fernet_key
ADK_MODEL=gemini-2.0-flash
```

Generate a Fernet key if you don't have one:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

### 3. Install backend dependencies

```bash
pip install -r backend/requirements.txt
```

### 4. Run everything

```bash
# From project root — starts both backend (port 8011) and frontend (port 5173)
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GOOGLE_API_KEY` | ✅ | Google AI Studio key for Gemini |
| `JWT_SECRET_KEY` | ✅ | Random string for signing JWTs |
| `FERNET_KEY` | ✅ | Fernet key for encrypting stored GitHub tokens |
| `ADK_MODEL` | | Gemini model to use (default: `gemini-2.0-flash`) |
| `ALLOWED_ORIGINS` | | Comma-separated CORS origins |
| `GITHUB_WEBHOOK_SECRET` | | Optional secret for GitHub webhook signature verification |

---

## How The Agent Works

```
Issue opened (webhook / manual)
        │
        ▼
  Queue run in DB5
        │
        ▼
  CoderAgent  ──── Gemini + GitHub MCP ────►  reads issue
                                               creates branch
                                               edits source files
                                               opens PR
        │
        ▼
  ReviewerAgent ── Gemini + GitHub MCP ────►  reads PR diff
                                               assigns risk level
                                               writes review summary
        │
        ▼
  status: awaiting_approval
  (notification sent to Inbox)
        │
     User clicks Approve
        │
        ▼
  Squash merge PR → delete branch → status: merged
```

Each step streams live logs to the frontend over WebSocket.

---

## GitHub Webhook Setup (Optional)

To auto-trigger runs when issues are opened on GitHub:

1. Go to your repo → **Settings → Webhooks → Add webhook**
2. Payload URL: `https://your-server/api/webhooks/github`
3. Content type: `application/json`
4. Events: **Issues** only
5. Set `GITHUB_WEBHOOK_SECRET` in your `.env` to match

---

## API Overview

| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register an account |
| POST | `/api/auth/login` | Login, returns JWT |
| POST | `/api/repos/connect` | Connect a GitHub repository |
| GET | `/api/issues` | List open issues for connected repo |
| POST | `/api/agent/run` | Manually trigger an agent run |
| GET | `/api/agent/runs` | List all runs |
| GET | `/api/agent/runs/{id}/logs` | Get live run logs |
| GET | `/api/agent/runs/{id}/changes` | Get PR file diffs |
| POST | `/api/agent/runs/{id}/merge` | Approve or reject merge |
| GET | `/api/agent/inbox` | List inbox notifications |
| WS | `/api/agent/ws/{user_id}` | Real-time updates stream |
| POST | `/api/webhooks/github` | GitHub webhook receiver |

---

## Screenshots

> Dashboard, Review diff view, and Inbox are visible once you connect a repo and run the agent.

---

## License

MIT
