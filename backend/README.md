# Testers API

Run these commands from the repository root using Python 3.10 or newer.

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --reload
```

Open [Swagger UI](http://127.0.0.1:8000/docs) or request
[GET /api/v1/health](http://127.0.0.1:8000/api/v1/health).
A running server returns `{"status":"ok"}`.

After stopping the server with Ctrl+C, run `python -m pytest -q`.

Add routers under `app/api/` and register them in `app/main.py`.
The CORS settings allow GET requests from Vite on localhost or 127.0.0.1
at port 5173. Update the allowed methods when adding write endpoints.
