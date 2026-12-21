# JARVIS-OS

JARVIS-OS is a voice-first assistant daemon and a WebXR workshop HUD. It is written in Python and plain JavaScript. It is paired with a smart-glasses hardware build documented in [docs/HARDWARE-BOM.md](docs/HARDWARE-BOM.md).

Started as a Python mic-to-Whisper loop in stage-1/ and stage-2/, JARVIS-OS later grew into a browser HUD at shell/index.html. A local HTTP daemon at jarvis/daemon.py now routes voice and typed commands through local Ollama models, Groq or Gemini fallbacks and Windows automation tools.

## What is actually working

### Voice pipeline

The voice pipeline captures PCM from the browser and detects silence with jarvis/stt.py. It uses faster-whisper offline or Groq Whisper if a key is set. Replies are produced with edge-tts, piper or pyttsx3 via jarvis/tts.py.

### HUD & 3D scene

The HUD and 3D scene use an HTML/CSS shell at shell/index.html. A Spline stage and Three.js wireframes are loaded from shell/three.min.js. WebXR mode has been tested over USB adb reverse on Quest 3.

### Brain chain

The brain chain in jarvis/brain.py sends intents to Ollama models qwen3.5:4b or gemma3:4b, or to Gemini via jarvis/gemini.py, or to Groq via jarvis/llm.py. If no API key exists, a local CLI or an offline keyword stub is used.

### Permission gate

Destructive host actions such as delete, shutdown or process kill are guarded by jarvis/approvals.py. They need a `confirm` before they run. All actions are logged to ~/.jarvis/actions.log.

### Stage 1 & Stage 2 loops

Standalone CLI entrypoints can still be run directly with `python -m core.main` inside the stage-1/ and stage-2/ directories.

### Experimental / planned

Experimental work includes Linux ISO scripts build-iso.py and build_bootable_iso.py, tuning of the wake-word detector and a 42-part RK3576 glasses hardware build listed in docs/HARDWARE-BOM.md.

## Quick start (Windows)

```
git clone https://github.com/ashwinasweb-kali-hacks/Jarvis.git
cd Jarvis
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jarvis.daemon
```

Open http://127.0.0.1:8765/ in Chrome or Edge.

## Linux / macOS

```
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m jarvis.daemon
```

Optional offline TTS (pyttsx3), audio helpers and test packages live in requirements-optional.txt.

## Running Stage 1 or Stage 2 standalone

```
cd stage-2
..\.venv\Scripts\python.exe -m core.main
```

## Configuration

Never store API keys in the repository. Set them as environment variables such as GEMINI_API_KEY or GROQ_API_KEY. Store them in ~/.jarvis/keys.json. Runtime flags in jarvis/config.py can be overridden by environment variables:

```
JARVIS_STT_MODEL (groq-whisper-v3-turbo or local faster-whisper-small.en)
JARVIS_TTS_MODEL (edge-tts, piper, kokoro, pyttsx3)
JARVIS_OLLAMA_URL (http://127.0.0.1:11434), JARVIS_OLLAMA_MODEL (qwen3.5:4b)
JARVIS_TLS=1 to launch the HTTPS daemon for Quest WebXR over Wi-Fi (connect-quest.bat sets adb reverse tcp:8765 over USB so http://localhost:8765 works without a cert prompt).
```

## Tests

```
.venv\Scripts\python.exe -m pytest -q
```

Tests use mocks for microphone capture, audio playback and HTTP backends (329 passed, 1 skipped). Mic quality, speaker playback and headset frame rate must be tested manually on hardware.

## Repo layout

- jarvis/ - Daemon, brain routing, STT/TTS wrappers, approval gate and host tools
- shell/ - HUD HTML/JS, bundled three.min.js, spline-viewer.js and audio clips
- stage-1/, stage-2/ - Early minimal Python voice loops
- docs/ - Stage roadmap (JARVIS-OS-STAGES.md) and hardware BOM (HARDWARE-BOM.md)
- tests/ - Headless pytest suite

## Credits and licenses

Non-commercial personal/fan project. No copyrighted Marvel audio or video assets are included.

Voice ack clips are located in assets/openpeon-jarvis/ and stage-2/voice/lines/. They are licensed CC BY-NC 4.0. The attribution is kept in assets/openpeon-jarvis/LICENSE. The content is non-commercial only.

Shell/three.min.js: MIT
