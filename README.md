# JARVIS-OS

JARVIS-OS is a voice assistant I am building for my own PC. You talk to it, it
answers out loud, and it shows panels and 3D models in your browser. It also
works inside a Meta Quest 3 headset.

The project also has a hardware side. I am designing my own smart glasses with
a 4K camera and a small NPU board. The parts list is in
[`docs/HARDWARE-BOM.md`](docs/HARDWARE-BOM.md). The glasses are not built yet.
The software runs on Windows today, and the code is in this repo.

## How it started

I began with two small Python loops in `stage-1/` and `stage-2/`. They record
from the mic, wait for silence, send the clip to Whisper, and play a short
acknowledgement sound. Both still run on their own.

After that I added a local HTTP daemon (`jarvis/daemon.py`) and a browser HUD
(`shell/index.html`). The daemon takes voice or typed commands, asks a model for
an answer, and tells the HUD what to show.

## What works right now

Voice input comes from the browser. It records raw audio, cuts the clip when you
stop talking, and transcribes it with `faster-whisper` offline. If you set a
Groq key, it can use Groq Whisper instead. Replies use `edge-tts` by default, or
`piper` / `pyttsx3` when you want speech without the internet.

The HUD has a Spline stage, Three.js wireframes, and a WebXR mode that I tested
on Quest 3 over USB. The brain (`jarvis/brain.py`) tries a local Ollama model
first, then Gemini, then Groq, then a local CLI, and finally an offline keyword
stub. The stub means the assistant still answers when no API key is set.

Tools that can hurt the PC, like delete, shutdown or kill process, go through
`jarvis/approvals.py`. You must type `confirm` before they run. Each action is
written to `~/.jarvis/actions.log`.

Still not done: wake word tuning, the bootable Linux ISO scripts (these are
experiments), and building the glasses.

## Run it on Windows

Double-click `run-jarvis.bat`. It starts the daemon and opens the HUD in your
browser. Or do it by hand:

```powershell
git clone https://github.com/ashwinasweb-kali-hacks/Jarvis.git
cd Jarvis
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jarvis.daemon
```

Then open <http://127.0.0.1:8765/> in Chrome or Edge.

On Linux or macOS:

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m jarvis.daemon
```

Extra packages for offline speech, audio helpers and tests are listed in
`requirements-optional.txt`.

To run an early loop on its own:

```powershell
cd stage-2
..\.venv\Scripts\python.exe -m core.main
```

## Quest 3

The simplest path is USB. Start the daemon, plug the headset into the PC, then
run `connect-quest.bat`. It checks for `adb`, waits for you to accept the USB
debugging prompt in the headset, sets up `adb reverse tcp:8765`, and opens
`http://localhost:8765/` in the Quest browser.

For Wi-Fi, run `run-jarvis-vr.bat` with `JARVIS_TLS=1`. The browser will warn
about the self-signed certificate the first time. Accept it once, then open
`https://<your-pc-ip>:8765/` in the headset.

## Settings

Please do not put API keys in the repo. Use environment variables
(`GEMINI_API_KEY`, `GROQ_API_KEY`) or save them in `~/.jarvis/keys.json`.

A few runtime values in `jarvis/config.py` can be changed with env vars:

| Variable | What it does |
|---|---|
| `JARVIS_STT_MODEL` | `groq-whisper-large-v3-turbo` or local `faster-whisper-small.en` |
| `JARVIS_TTS_MODEL` | `edge-tts`, `piper`, `kokoro` or `pyttsx3` |
| `JARVIS_OLLAMA_URL` | Local Ollama address, default `http://127.0.0.1:11434` |
| `JARVIS_OLLAMA_MODEL` | Local model name, default `qwen3.5:4b` |
| `JARVIS_TLS` | Set to `1` to serve the daemon over HTTPS |

## Tests

```powershell
.venv\Scripts\python.exe -m pytest -q
```

The tests are headless. They mock the mic, the speakers and the HTTP backends.
On my PC the last run gave `329 passed, 1 skipped`. Mic quality, speaker output
and headset frame rate still need a check on real hardware.

## Folder map

- `jarvis/` - daemon, brain routing, speech wrappers, approval gate and PC tools
- `shell/` - HUD HTML and JS, bundled `three.min.js`, `spline-viewer.js`, audio clips
- `stage-1/`, `stage-2/` - my first Python voice loops
- `docs/` - roadmap, hardware parts list and gateway notes
- `tests/` - pytest suite

The old build notes are in `PROGRESS.md`, `DECISIONS.md` and
`JARVIS-OS-STAGES.md`.

## AI help

I use AI coding tools while building this. I test features on my PC and on the
Quest 3, and I only write down features here that I have run myself. If you
find something wrong in this README, open an issue and I will fix it.

## Credits and licences

This is a personal fan project and is not for sale. No Marvel audio or video is
included.

- Voice acknowledgement clips in `assets/openpeon-jarvis/` and
  `stage-2/voice/lines/` are under CC BY-NC 4.0 (non-commercial only, credit
  kept in `assets/openpeon-jarvis/LICENSE`).
- `shell/three.min.js` is MIT.
