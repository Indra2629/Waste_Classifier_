# Trash Classifier Backend (FastAPI)

This backend serves image classification predictions for 6 waste classes:

- `cardboard`
- `glass`
- `metal`
- `paper`
- `plastic`
- `trash`

## Prerequisites

- Windows + PowerShell
- Python `3.11` (recommended for TensorFlow on Windows)
- `pip` (comes with Python)

## Installation (PowerShell)

Run from project root:

```powershell
cd "C:\Users\Indra\Downloads\Waste_classifier-main\backend"
py -3.11 -m venv .venv_local
.\.venv_local\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run backend

```powershell
cd "C:\Users\Indra\Downloads\Waste_classifier-main\backend"
.\.venv_local\Scripts\Activate.ps1
uvicorn app:app --reload --port 8000
```

Backend starts at:

- `http://127.0.0.1:8000`
- `http://127.0.0.1:8000/docs` (Swagger UI)

## API Endpoints

- `GET /health` -> quick health check
- `GET /classes` -> returns supported class names
- `POST /predict` -> form-data field `file` (image)

Example test request:

```powershell
curl.exe -X POST -F "file=@C:\Users\Indra\Downloads\Waste_classifier-main\dataset\cardboard\cardboard1.jpg" http://127.0.0.1:8000/predict
```

## Frontend connection

Frontend calls backend via `VITE_API_BASE_URL` and defaults to:

- `http://localhost:8000`

CORS is configured for local Vite ports (`5173` and `5174`), so backend works even if Vite changes port automatically.

## Troubleshooting

- If PowerShell blocks activation:

```powershell
Set-ExecutionPolicy RemoteSigned
```

- If dependency install fails with file lock (`WinError 32`):
  - stop running Python processes
  - delete `.venv_local`
  - recreate venv and reinstall requirements

