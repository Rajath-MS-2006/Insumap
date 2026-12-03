# InsuMap:Explainable Health Insurance Claim Adjudication System

[![CD Pipeline - Docker Push](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/docker-push.yml/badge.svg)](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/docker-push.yml)
[![Setup for Render deployment](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/render-deploy.yml/badge.svg)](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/render-deploy.yml)
[![Fix tests](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/fix-tests.yml/badge.svg)](https://github.com/Rajath-MS-2006/InsuranceClaims/actions/workflows/fix-tests.yml)

**Live demo: [insuranceclaims.vercel.app](https://insuranceclaims.vercel.app/)**

> The backend runs on Render's free tier and sleeps when idle. The first request after a quiet period can take up to a minute while it wakes up; after that, responses come back in a few seconds.

A claim-processing system with separate dashboards for the **patient**, the **hospital** and the **insurer**. It reads a hospital bill and an insurance policy, maps each bill item to a billing category, applies the policy rules, and explains every approved or rejected amount step by step.

## What makes it different 🧠

1. **Explanations you can audit, not LLM guesses.** A rejected claim isn't explained by a language model, which can hallucinate. Every decision comes with a step-by-step trace built directly from the policy rules that were applied: caps, co-pays and exclusions.
2. **No patient data sent to outside AI APIs.** Bills and policies are parsed inside the backend, so sensitive hospital documents never go to OpenAI or any other external service.
3. **Messy bill items mapped to clean categories.** A billing ontology (`data/ontology_base.json`) plus fuzzy matching maps raw line items such as "Crocin 500mg" to buckets such as "Medicine", so a deterministic rule engine can process them.

## How it is deployed 🌐

```
Browser ──► Vercel (React frontend, insuranceclaims.vercel.app)
               │  /api/*  is rewritten to
               ▼
            Render (FastAPI backend, insuranceclaimssim.onrender.com)
```

- **Frontend (Vercel):** `vercel.json` builds the React app from `frontend/` and serves `frontend/dist`. Any request to `/api/*` is rewritten to the Render backend, and every other path falls back to `index.html` for client-side routing.
- **Backend (Render):** `render.yaml` installs `requirements.txt` and starts the FastAPI app with `uvicorn`.
- **Relative API paths:** the frontend only calls relative paths such as `/api/claims`, so the same build works on Vercel and in development with no hard-coded server address.

## Project Structure 📁
- `frontend/`: React (Vite) dashboards for Patient, Hospital and Insurance, plus login and registration.
- `backend/`: FastAPI application with bill extraction, policy parsing, the semantic matcher, the rule engine and the explainer.
- `backend/app/db/`: SQLite (via SQLAlchemy) for policy rules and users; TinyDB for extracted claims.
- `data/`: The billing ontology (`ontology_base.json`).
- `eval/`: Scripts that score extraction and adjudication with precision, recall and F1.
- `api/`: Entry point that exposes the FastAPI app for serverless hosting.
- `vercel.json`: Vercel build and `/api` rewrite configuration.
- `render.yaml`: Render backend service configuration.

## API Endpoints 🔌

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/register` | Create a patient, hospital or insurance account |
| `POST` | `/api/auth/login` | Log in and get a token |
| `POST` | `/api/extract_bill` | Extract line items and totals from a hospital bill PDF |
| `POST` | `/api/parse_policy` | Turn policy text into structured rules |
| `POST` | `/api/extract_policy_pdf` | Turn a policy PDF into structured rules |
| `POST` | `/api/adjudicate` | Decide a claim and return the step-by-step trace |
| `GET` | `/api/claims` | List processed claims |

## Prerequisites 🛠️
1. [Python 3.10+](https://www.python.org/downloads/)
2. [Node.js & npm](https://nodejs.org/)

## Running it yourself ⚙️

### Frontend only (uses the live backend)
The Vite dev server already forwards `/api` to the Render backend (see `frontend/vite.config.js`), so the frontend works without running the backend yourself:
```bash
cd frontend
npm install
npm run dev
```

### Backend
```bash
cd backend
python -m venv venv
.\venv\Scripts\activate  # (Windows)
pip install -r requirements.txt
uvicorn app.main:app --reload
```
To point the frontend at your own backend instead of Render, change the `/api` target in `frontend/vite.config.js`.

## Deploying your own copy 🚀

### Frontend on Vercel
1. Import this repository into Vercel. `vercel.json` sets the build command (`cd frontend && npm install && npm run build`) and the output directory (`frontend/dist`).
2. If you host the backend somewhere other than `insuranceclaimssim.onrender.com`, update the `/api/(.*)` rewrite destination in `vercel.json`, and the proxy in `frontend/vite.config.js`.

### Backend on Render
1. Create a new Blueprint on Render from this repository; it reads `render.yaml`.
2. Copy the service URL into the `vercel.json` rewrite and redeploy the frontend.

## Running Evaluation
Score bill extraction, policy parsing and rule matching with precision, recall and F1:
```bash
python eval/metric_runner.py
```

## CI/CD Workflow 🔁

GitHub Actions runs on every push to `main`:

1.  **CD Pipeline - Docker Push**: Builds a production Docker image and pushes it to Docker Hub.
2.  **Render Deployment**: Builds the frontend and triggers a backend redeploy on Render.
3.  **Tests**: Runs the FastAPI (pytest) and React (Vitest) unit tests, with coverage, on every push and pull request.

When the Vercel project is connected to this repository, Vercel also redeploys the frontend on every push.

### Configuration

To enable these workflows, add these secrets to the GitHub repository:
- `DOCKER_USERNAME`: Docker Hub username.
- `DOCKER_PASSWORD`: Docker Hub password or access token.
- `RENDER_API_KEY`: Render API key.
- `RENDER_SERVICE_ID`: Render Service ID.
