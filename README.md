# Job Agent

AI-powered assistant that finds matching jobs daily based on your CV,
explains why they fit, and suggests CV improvements for each role.

## Features (planned)
- CV upload → AI suggests matching fields
- Daily job search (part-time / full-time / internship)
- AI match scoring with explanations
- Per-job CV feedback
- Sync to Google Sheets & Docs

## Tech stack
Python · FastAPI · Supabase (PostgreSQL + pgvector) · Flutter Web · GitHub Actions · LLM APIs

## Project structure
```
backend/   FastAPI app (API, services, job fetchers, DB)
frontend/  Flutter web app
jobs/      Scheduled daily scripts
docs/      Architecture and decisions
```    

## Status
🚧 Early development