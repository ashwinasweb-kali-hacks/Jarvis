# JARVIS-OS

A local voice-first assistant daemon and WebXR workshop HUD written in Python and vanilla JS, paired with an ongoing smart-glasses hardware build (`docs/HARDWARE-BOM.md`).

Started as a minimal Python mic-to-Whisper loop (`stage-1/` and `stage-2/`), then grew into a browser HUD (`shell/index.html`) backed by a local HTTP daemon (`jarvis/daemon.py`) that routes voice or typed commands across local Ollama models, Groq/Gemini fallbacks, and Windows automation tools.

## What is actually working

- **Voice pipeline**: Browser PCM capture + silence detection (`jarvis/stt.py`) using `faster-whisper` offline or Groq Whisper when a key is configured, plus `edge-tts` / `piper` / `pyttsx3` replies (`jarvis/tts.py`).
- **HUD & 3D scene**: Minimal HTML/CSS shell (`shell/index.html`) with a Spline stage, Three.js wireframes (`shell/three.min.js`), and a WebXR mode tested over USB `adb reverse` on Quest 3.
- **Brain chain**: `jarvis/brain.py` routes intents through local Ollama (`qwen3.5:4b` / `gemma3:4b`), Gemini (`jarvis/gemini.py`), Groq (`jarvis/llm.py`), local CLI, or an offline keyword stub when no API key is present.
- **Permission gate**: Destructive host actions (delete, shutdown, process kill) are parked behind `jarvis/approvals.py` and require explicit `"confirm"` before execution. Actions log to `~/.jarvis/actions.log`.
- **Stage 1 & Stage 2 loops**: Standalone CLI entrypoints remain runnable directly via `python -m core.main` inside `stage-1/` and `stage-2/`.
- **Experimental / planned**: Bootable Linux ISO scripts (`build-iso.py`, `build_bootable_iso.py`), wake-word detector tuning, and the 42-part RK3576 glasses hardware assembly (`docs/HARDWARE-BOM.md`).

## Quick start (Windows)

```powershell
git clone https://github.com/ashwinasweb-kali-hacks/Jarvis.git
cd Jarvis
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jarvis.daemon
```

Open `http://127.0.0.1:8765/` in Chrome or Edge.

### Linux / macOS

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m jarvis.daemon
```

Optional offline TTS (`pyttsx3`), audio helpers, and test packages live in `requirements-optional.txt`.

### Running Stage 1 or Stage 2 standalone

```powershell
cd stage-2
..\.venv\Scripts\python.exe -m core.main
```

## Configuration

API keys never go into the repository. Set them as environment variables (`GEMINI_API_KEY`, `GROQ_API_KEY`) or save them in `~/.jarvis/keys.json`. Core runtime flags in `jarvis/config.py` can be overridden with env vars:

- `JARVIS_STT_MODEL` (`groq-whisper-large-v3-turbo` or local `faster-whisper-small.en`)
- `JARVIS_TTS_MODEL` (`edge-tts`, `piper`, `kokoro`, `pyttsx3`)
- `JARVIS_OLLAMA_URL` (`http://127.0.0.1:11434`), `JARVIS_OLLAMA_MODEL` (`qwen3.5:4b`)
- `JARVIS_TLS=1` to launch the HTTPS daemon for Quest WebXR over Wi-Fi (`connect-quest.bat` sets `adb reverse tcp:8765 tcp:8765` over USB so `http://localhost:8765` works without a cert prompt).

## Tests

```powershell
.venv\Scripts\python.exe -m pytest -q
```

Headless test coverage uses mocks for microphone capture, audio playback, and HTTP backends (`329 passed, 1 skipped`). Mic quality, speaker playback, and headset frame rate must be tested manually on physical hardware.

## Repo layout

- `jarvis/` — daemon, brain routing, STT/TTS wrappers, approval gate, and host tools
- `shell/` — HUD HTML/JS, bundled `three.min.js`, `spline-viewer.js`, and audio clips
- `stage-1/`, `stage-2/` — early minimal Python voice loops
- `docs/` — stage roadmap (`JARVIS-OS-STAGES.md`) and hardware BOM (`HARDWARE-BOM.md`)
- `tests/` — headless pytest suite

## Credits and licenses

Non-commercial personal/fan project. No copyrighted Marvel audio or video assets are included.

- Voice ack clips in `assets/openpeon-jarvis/` and `stage-2/voice/lines/`: **CC BY-NC 4.0** (attribution kept in `assets/openpeon-jarvis/LICENSE`; non-commercial only)
- `shell/three.min.js`: **MIT**
