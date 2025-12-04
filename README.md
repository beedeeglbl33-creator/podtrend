# POD Trends Fullstack Repository

This is a ready-to-use GitHub repo structure combining **backend (FastAPI)** and **frontend (Next.js)** for the POD Trends website. It also includes Docker setup for local development and instructions for deployment.

---

## Folder structure

```
podtrends-fullstack/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/v1/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py
│   │   │   └── trends.py
│   │   ├── core/config.py
│   │   ├── db/base.py
│   │   ├── db/models.py
│   │   ├── services/scraper_service.py
│   │   └── schemas/pydantic_schemas.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── frontend/
│   ├── package.json
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── src/pages/index.js
│   ├── src/pages/dashboard.js
│   ├── src/components/Layout.js
│   ├── src/components/TrendCard.js
│   └── src/lib/api.js
├── docker-compose.yml
└── README.md
```

---

## Backend

* **FastAPI** with mocked trends and auth endpoints.
* **SQLite** for local development (can switch to Postgres in production).
* **Dockerfile** ready for containerization.

**Run locally:**

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Access API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Frontend

* **Next.js + Tailwind CSS** dashboard
* Connects to backend via `/v1/trends/hot`
* Components for showing trending keywords

**Run locally:**

```bash
cd frontend
npm install
npm run dev
```

Visit: [http://localhost:3000/dashboard](http://localhost:3000/dashboard)

**API URL configuration** in `.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:8000
```

---

## Docker Compose (Local Fullstack)

```yaml
version: '3.8'
services:
  backend:
    build: ./backend
    ports:
      - '8000:8000'
    env_file: ./backend/.env.example
  frontend:
    build: ./frontend
    ports:
      - '3000:3000'
    environment:
      NEXT_PUBLIC_API_URL: http://backend:8000
```

Run full stack:

```bash
docker-compose up --build
```

---

## Deployment Guide

1. **Backend** → Render / Railway / Fly.io

   * Build: `pip install -r requirements.txt`
   * Start: `uvicorn app.main:app --host 0.0.0.0 --port 8000`
   * Add env variables from `.env.example`

2. **Frontend** → Vercel

   * Connect repo
   * Add `NEXT_PUBLIC_API_URL=https://your-backend-url`

3. **Database** (production):

   * Use Postgres
   * Configure connection in `.env`

4. Optional: use Docker Compose for local testing before deploying.

---

## Next Steps

* Replace mocked backend data with real **scraper + ETL** logic.
* Implement scrapers for **Etsy, Redbubble, TeePublic, Google Trends**.
* Schedule scrapers (Celery + Redis or cron jobs).
* Add authentication & user dashboard features.
* Optionally, add AI-based **prompt generation** for design suggestions.

---

This structure lets you deploy a working **POD trends website** quickly and incrementally add features.
