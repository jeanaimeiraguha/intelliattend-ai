# IntelliAttend AI

Enterprise AI-powered attendance and intelligent security surveillance platform.

## Stack

- **Frontend**: React 18 + TypeScript + Tailwind CSS + Framer Motion + Recharts
- **Backend**: Python 3.11 + FastAPI + SQLAlchemy + Celery + Redis
- **AI**: face_recognition + OpenCV + librosa (sound) + PyTorch
- **Database**: MySQL 8.0
- **Infrastructure**: Docker + Nginx + GitHub Actions CI/CD

---

## Quick Start

### 1. Clone & configure

```bash
git clone https://github.com/yourorg/intelliattend-ai.git
cd intelliattend-ai
cp .env.example .env
# Edit .env with your credentials
```

### 2. Run with Docker

```bash
docker compose up -d --build
```

### 3. Access

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API Docs | http://localhost:8000/api/docs |
| Backend | http://localhost:8000 |

Default credentials: `admin@intelliattend.ai` / set your password on first run.

---

## Development (Windows)

### Backend

```powershell
cd "C:\Users\USER\Pictures\AIME SEC\intelliattend-ai\backend"
py -3.14 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt --only-binary=:all: --retries 10 --timeout 120
.\venv\Scripts\uvicorn.exe app.main:app --reload
```

> After first setup, just run:
> ```powershell
> cd "C:\Users\USER\Pictures\AIME SEC\intelliattend-ai\backend"
> .\venv\Scripts\Activate.ps1
> .\venv\Scripts\uvicorn.exe app.main:app --reload
> ```

### Frontend

```powershell
cd "C:\Users\USER\Pictures\AIME SEC\intelliattend-ai\frontend"
npm install
npm run dev
```

### Access

| Service  | URL                          |
|----------|------------------------------|
| Frontend | http://localhost:5173        |
| Backend  | http://localhost:8000        |
| API Docs | http://localhost:8000/docs   |

---

## Architecture

```
intelliattend-ai/
├── backend/
│   ├── app/
│   │   ├── api/          # REST endpoints
│   │   ├── ai/           # Face engine, motion, sound detection
│   │   ├── models/       # SQLAlchemy models
│   │   ├── schemas/      # Pydantic schemas
│   │   ├── security/     # JWT, RBAC, dependencies
│   │   ├── websocket/    # Real-time WebSocket manager
│   │   ├── core/         # Celery, scheduler, tasks
│   │   └── configs/      # Settings
│   └── database/
│       └── schema.sql    # MySQL schema
├── frontend/
│   └── src/
│       ├── pages/        # All application pages
│       ├── layouts/      # Dashboard shell
│       ├── api/          # Axios client + endpoints
│       ├── store/        # Zustand auth store
│       └── hooks/        # WebSocket hook
├── ai_models/
│   ├── datasets/         # Employee face datasets
│   ├── face_recognition/
│   ├── motion_detection/
│   └── sound_detection/
├── nginx/
│   └── nginx.conf
└── docker-compose.yml
```

---

## Key Features

- **AI Face Recognition** — Real-time employee identification with confidence scoring
- **Auto Attendance** — Check-in/out logged automatically on face match
- **Unknown Person Alerts** — Instant WebSocket push + security event log
- **Night Surveillance Mode** — Auto-activates at 22:00, motion + sound detection
- **Enterprise Dashboard** — Live analytics, charts, department stats
- **Role-Based Access** — Super Admin / Admin / HR Manager / Security Guard
- **JWT Auth** — Access + refresh tokens, brute-force protection, account locking

---

## Deployment (Linux VPS)

```bash
# Install Docker
curl -fsSL https://get.docker.com | sh

# Clone and configure
git clone ... && cd intelliattend-ai
cp .env.example .env && nano .env

# SSL (Let's Encrypt)
certbot certonly --standalone -d yourdomain.com
cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem nginx/ssl/cert.pem
cp /etc/letsencrypt/live/yourdomain.com/privkey.pem nginx/ssl/key.pem

# Launch
docker compose up -d --build
```

---

## Environment Variables

See `.env.example` for all required variables. Critical ones:

| Variable | Description |
|---|---|
| `SECRET_KEY` | App secret (generate with `openssl rand -hex 32`) |
| `JWT_SECRET_KEY` | JWT signing key |
| `DB_PASSWORD` | MySQL password |
| `FACE_RECOGNITION_THRESHOLD` | Match threshold (0.0–1.0, default 0.6) |
| `NIGHT_MODE_START_HOUR` | Night mode activation hour (default 22) |

---

## License

MIT © IntelliAttend AI
"# intelliattend-ai" 
