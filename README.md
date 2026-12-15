# TinyLM

A small FastAPI service that runs a language model on the CPU, inside Docker.

It uses Qwen2.5 1.5B Instruct (GGUF, Q4_K_M quantization) through `llama-cpp-python`.
I built it to learn how to serve a small model in a container with a 2 GB memory limit.

## What it does

- `GET /health` returns `{"status": "ok", "model": "Qwen2.5-1.5B-Instruct-Q4_K_M"}`.
- `POST /api/chat` takes `{"message": "...", "stream": true}`. The message must have 1 to 2000 characters.
  - With `stream: true` (the default) it sends the answer as server-sent events:
    `data: {"text": "..."}` for each piece, then `data: [DONE]`.
  - With `stream: false` it returns `{"response": "..."}`.
- Answers use temperature 0.3 and at most 300 tokens. The context window is 2048 tokens and
  the model uses 2 threads.
- The model answers one request at a time. Other requests wait.
- CORS is open to all origins, so a static page (for example on GitHub Pages) can call it.

The model loads when the app starts. If the `.gguf` file is missing, the app stops with an error.

## How to run it

With Docker:

```bash
docker compose up -d --build
```

The image is built on `python:3.12-alpine` in two stages. The build compiles `llama-cpp-python`
and downloads the model (about 1 GB) from Hugging Face into the image. `docker-compose.yml`
limits the container to 2 GB of RAM. The API is on http://localhost:8000.

Without Docker (you need Python 3.12 and a C++ compiler for `llama-cpp-python`):

```bash
python -m venv .venv
.venv\Scripts\activate        # on Linux or macOS: source .venv/bin/activate
pip install -r requirements.txt
python download_model.py
uvicorn main:app --port 8000
```

Try it:

```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "What is quantization?", "stream": false}'
```

`MODEL_PATH` sets where the model file is. The default is
`./models/qwen2.5-1.5b-instruct-q4_k_m.gguf`, and `/app/models/...` inside Docker.

## Files

- `main.py`: the API and the model.
- `download_model.py`: downloads the model only if the file is not there yet.
- `knowledge.py`: the system prompt. It is empty for now.

## What is missing

- The system prompt in `knowledge.py` is empty.
- There are no tests.
- Temperature and max tokens are fixed in the code. The request cannot change them.
