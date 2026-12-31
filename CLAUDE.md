# BiPolarMonitor — CLAUDE.md

## Overview

Mood/health monitoring app. Flutter mobile frontend + Python FastAPI backend + NAS deployment. Uses OpenFace for facial emotion analysis (ML layer). API, Postgres, MinIO and Caddy run on the NAS via Docker Compose behind Cloudflare Tunnel; GPU services (ml, openface) run on SPARK.

## Structure

```
flutter/
  bipolar_monitor/         # Flutter app (iOS + Android), Riverpod + go_router + drift
    lib/
      app.dart
      core/                # constants, network (dio, cert pinning), storage, notifications
      features/            # auth, dashboard, history, onboarding, record, settings
      shared/              # router, widgets

backend/
  api/                     # Python FastAPI (routers/, models/, middleware/, services/, tasks/)
    main.py, config.py, database.py   # SQLAlchemy + Alembic (alembic/versions/)
    requirements.txt, Dockerfile
  ml/                      # ML pipeline (audio, face embedding, scoring) — GPU
  openface/                # OpenFace sidecar (AU/pose/gaze) — GPU
  docker-compose.yml       # SPARK GPU stack (ml + openface + Caddy)
  cloudflared/             # Cloudflare Tunnel config

nas/
  docker-compose.yml       # NAS stack: postgres, minio, backup, api, caddy
  Caddyfile
  init.sql

docs/                      # GitHub Pages landing (CNAME) with static pages
static/                    # source of the static pages
Prompts/                   # phase plans 01–04
```

## Flutter App

```bash
cd flutter/bipolar_monitor
flutter pub get
flutter run
flutter analyze --no-fatal-infos && flutter test   # CI gate
flutter build apk
flutter build ios
```

Bundle id `com.ol1n.bipolarmonitor`; release pipelines `release-android.yml` / `release-ios.yml` (from Distribution).
Firebase config files (`google-services.json`, `GoogleService-Info.plist`) are not committed: see `flutter/bipolar_monitor/firebase/SETUP.md`.

## Backend

```bash
cd backend/api
pip install -r requirements.txt

# Local dev
uvicorn main:app --reload --port 8000

# NAS deploy
docker compose -f nas/docker-compose.yml up -d
```

## NAS Stack

Runs on NAS via Docker Compose. Caddy handles HTTPS + reverse proxy. Cloudflare Tunnel exposes the service. The NAS reaches the GPU services over the LAN (address from env, see `backend/.env.example`, `nas/.env.example`).

```bash
# From nas/
docker compose up -d
docker compose logs -f
```

## Conventions

- Backend: FastAPI + SQLAlchemy (Alembic migrations in `backend/api/alembic/`)
- Auth: JWT, see `backend/api/middleware/auth_middleware.py`
- Flutter: Riverpod (`flutter_riverpod`), routing `go_router`, local DB `drift` (`local_database.g.dart` is committed)
