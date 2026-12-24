# API

FastAPI server for the web page. Each user has a session, saved in `backend/sessions/`.

## Run without Docker

```bash
cd backend
pip install -r requirements.txt
python3 -m uvicorn api.server:app --reload --port 8000
```

`python3 api/test_api.py` runs the basic tests while the server is up. If CLIP is not installed, the server still starts but uploads and embeddings return 503.

## Endpoints

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/api/session/create` | Create a session |
| GET | `/api/session/{session_id}/state` | Read the session state |
| POST | `/api/session/{session_id}/reset` | Reset the session |
| DELETE | `/api/session/{session_id}` | Delete the session |
| POST | `/api/session/{session_id}/gender` | Set male or female |
| GET | `/api/kol/list` | List the styles (each one is based on a fashion influencer, KOL) |
| GET | `/api/kol/{kol_id}/image` | Picture of a style |
| POST | `/api/session/{session_id}/kol` | Choose a style |
| POST | `/api/session/{session_id}/upload` | Upload photos |
| POST | `/api/session/{session_id}/embed` | Turn the photos into a style vector |
| POST | `/api/session/{session_id}/generate` | Suggest outfits |
| POST | `/api/session/{session_id}/feedback` | Send the liked outfits |
| GET | `/api/item/{item_id}/image` | Picture of an item |
| GET | `/health` | Health check |

Call them in this order: create, gender, kol, upload, embed, generate, feedback, generate again.
