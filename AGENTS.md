# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Digital Twin Generator — a hackathon project combining voice cloning (Tortoise-TTS) and lip-synced video generation (SadTalker) via a Streamlit frontend. See `readme.md` for full architecture.

### Services

| Service | How to run | Notes |
|---|---|---|
| Streamlit frontend (`app.py`) | `streamlit run app.py --server.port 8501 --server.headless true` | Only local service; the two backend APIs (Tortoise-TTS, SadTalker) are designed for Google Colab with GPU and cannot run locally in this VM. |

### Running the app

The Streamlit app requires `~/.local/bin` on `PATH` (pip user-install location). Run:

```
export PATH="$HOME/.local/bin:$PATH"
streamlit run app.py --server.port 8501 --server.headless true
```

The app will be available at `http://localhost:8501`.

### Dependencies

Only two pip packages are needed for the local frontend: `streamlit` and `requests`.

### Lint / Test / Build

This is a minimal hackathon prototype with no linter config, test framework, or build step. Python syntax can be validated with `python3 -m py_compile app.py`.

### Backend APIs (Colab-only)

The two Jupyter notebooks (`TorTTS_API.ipynb`, `Vid_API.ipynb`) are intended for GPU-enabled Google Colab instances. They expose Flask APIs via ngrok. Their public ngrok URLs must be entered in `app.py` (lines 25-26) before full end-to-end testing is possible.
