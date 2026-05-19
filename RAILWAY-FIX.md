# Railway Fix — What Changed

## The Problem
Gunicorn error: `No module named 'main'`

## Root Cause
`Procfile.txt` was ignored by Railway because of the `.txt` extension.
Railway fell back to its default: `gunicorn main:app`
But the Flask app lives in `server.py`, not `main.py` → crash.

## Changes Made

### 1. Renamed: Procfile.txt → Procfile
Railway ONLY reads a file named exactly `Procfile` with no extension.

### 2. Removed --preload from Gunicorn command
Before: `gunicorn server:app --bind 0.0.0.0:$PORT --workers 1 --threads 4 --preload`
After:  `gunicorn server:app --bind 0.0.0.0:$PORT --workers 1 --threads 4`

Why: --preload causes the background scheduler thread to start in the master
process and die after fork. Without it, the worker boots correctly and
ensure_scheduler() runs in the worker process as intended.

## Files for Railway GitHub Repo
Push ONLY these 4 files (no vercel.json, no index.html — those go to Vercel):
  - Procfile          ← renamed, fixed
  - server.py         ← unchanged
  - requirements.txt  ← unchanged
  - runtime.txt       ← unchanged

## Verify After Deploy
1. Visit: https://your-app.railway.app/health
   Expected: {"status": "ok", "phase": "...", ...}

2. Visit: https://your-app.railway.app/api/state
   Expected: Full JSON portfolio state

3. Check Railway logs for:
   "Background scheduler started" ← confirms threading works
