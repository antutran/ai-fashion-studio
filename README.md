# AI Fashion Studio

Final project for a computer vision and machine learning course. The user picks a style, uploads photos, and the app suggests outfits. Feedback on each outfit changes the next suggestions.

## How it works

- `frontend/`: web page (React, Vite)
- `backend/api/`: FastAPI server for sessions, uploads, recommendations and feedback
- `backend/src1/` to `src3/`: CLIP image embeddings, style clusters, outfit scoring and ranking

## Run

```bash
docker-compose up --build
```

Then open http://localhost:3000. The API runs on http://localhost:8000. More detail: [DOCKER_README.md](DOCKER_README.md) and [backend/README_API.md](backend/README_API.md).

## Credits

`backend/ml_model_4-master` is the ml_model_4 project by [OliveTreeSap](https://github.com/OliveTreeSap). The original repo is no longer public. UI components are from shadcn/ui and photos are from Unsplash.
