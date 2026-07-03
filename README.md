# AI Voice MVP

AI Voice MVP is a sanitized prototype copy of the core voice-conversation software. It keeps the reusable engine, UI, provider adapters, planner, blackboard, conversation intelligence layer, and test scaffolding, while removing real client, campaign, patient, and domain data.

## What Is Included

- `backend/app/conversation_engine/` - state, policy, blackboard, cognitive review, and conversation intelligence modules.
- `backend/app/services/` - runtime orchestration, provider adapters, prompt handling, local training flow, and validators.
- `backend/app/routes/` - FastAPI routes for conversation, training, campaign-style flows, and webhook integration.
- `frontend/` - React/Vite UI for running and inspecting the voice training demo.
- `backend/tests/` - regression tests for core conversation behavior.
- `backend/app/knowledge_base/` - generic placeholder knowledge base files.

## What Was Removed Or Sanitized

- Real client names and locations.
- Real patient names and phone numbers.
- Real campaign names and campaign facts.
- Real Google Sheet IDs.
- Generated logs, reports, build caches, and git metadata.
- Domain-specific knowledge base content.

## Requirements

Backend:

```bash
cd backend
python -m venv .venv
.venv\Scriptsctivate
pip install -r requirements.txt
```

Frontend:

```bash
cd frontend
pnpm install
```

If you do not use `pnpm`, install it first with `npm install -g pnpm`.

## Environment

Create `backend/.env` from `backend/.env.example` and add provider keys only for the providers you want to test.

```bash
GROQ_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
```

Do not commit real keys.

## Run Backend

```bash
cd backend
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open API docs at:

```text
http://127.0.0.1:8000/docs
```

## Run UI

```bash
cd frontend
pnpm dev
```

Open:

```text
http://127.0.0.1:5173
```

## Quick Demo Flow

1. Start the backend.
2. Start the frontend.
3. Click start training/session in the UI.
4. Try messages like:
   - `What is this about?`
   - `Where is it? What time? Who will be there?`
   - `What did I ask?`
   - `Summarize our conversation.`
   - `I will attend.`
   - `Did I say I will attend?`

## Configure A New Domain Safely

1. Edit `backend/clients_config.json` with a new demo/client ID.
2. Add non-sensitive facts to `backend/app/knowledge_base/`.
3. Add a prompt key in `backend/prompts_config.json`.
4. Keep private data in environment variables or private config files that are not committed.
5. Run tests before sharing.

## Run Tests

```bash
cd backend
python -m unittest tests.test_training_scenarios tests.test_conversation_lifecycle
```

## Notes

This is an MVP demo shell. It is intentionally generic. Add real domain details only in a private deployment copy, not in this sanitized prototype.
