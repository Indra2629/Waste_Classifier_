# Waste Classifier

End-to-end waste image classification project using:

- Frontend: React + Vite
- Backend: FastAPI + TensorFlow

Supported classes:

- `cardboard`
- `glass`
- `metal`
- `paper`
- `plastic`
- `trash`

## Prerequisites

- Windows + PowerShell
- Python `3.11`
- Node.js + npm

## 1) Backend setup and run

```powershell
cd "C:\Users\Indra\Downloads\Waste_classifier-main\backend"
py -3.11 -m venv .venv_local
.\.venv_local\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

Backend URLs:

- `http://127.0.0.1:8000`
- `http://127.0.0.1:8000/docs`

## 2) Frontend setup and run

Open a new PowerShell terminal:

```powershell
cd "C:\Users\Indra\Downloads\Waste_classifier-main\frontend"
npm install
npm run dev
```

Frontend URL:

- Usually `http://localhost:5173`
- If busy, Vite may start on `http://localhost:5174`

## API Endpoints

- `GET /health`
- `GET /classes`
- `POST /predict` (form-data key: `file`)

## Test prediction from terminal

```powershell
curl.exe -X POST -F "file=@C:\Users\Indra\Downloads\Waste_classifier-main\dataset\cardboard\cardboard1.jpg" http://127.0.0.1:8000/predict
```

## Troubleshooting

- PowerShell blocks venv activation:

```powershell
Set-ExecutionPolicy RemoteSigned
```

- `Failed to fetch` in frontend:
  - ensure backend is running on port `8000`
  - use the frontend URL shown by Vite (`5173` or `5174`)

