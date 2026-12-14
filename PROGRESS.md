# Progress

last_updated: 2026-12-14
current_phase: 8
next_phase: hardware-assembly

## Done

- [x] **Stage 1 & 2 (Audio spine + local STT/TTS)**: Built standalone voice loops in `stage-1/` and `stage-2/`, extracted shared `jarvis/audio_in.py` and `jarvis/stt.py`, added RMS silence gating, hallucination filtering, `JarvisConfig` env overrides, safe audio playback, and split dependencies into `requirements.txt` + `requirements-optional.txt`.
- [x] **Stage 3 & 4 (Brain + Permissioned Tools)**: Added `jarvis/brain.py`, `jarvis/daemon.py`, `jarvis/approvals.py` (`safe` / `confirm` / `blocked`), and `~/.jarvis/actions.log` auditing. Added tools under `jarvis/tools/` (`system_stats`, `panels`, `notes`, `network`, `power`, `filesystem`, `pc_control`, `whatsapp`, `globalfone`).
- [x] **Stage 5 & 6 (HUD + Three.js / Spline + WebXR)**: Built `shell/index.html` with local `three.min.js`, Spline 3D stage, Control Deck drawer, WebXR passthrough AR mode (`immersive-ar` -> `immersive-vr`), anchor persistence, and `connect-quest.bat` (`adb reverse tcp:8765 tcp:8765`).
- [x] **Voice & Brain Backends**: Added `jarvis/gemini.py`, `jarvis/llm.py` (Groq), `jarvis/ollama_local.py`, `jarvis/vision.py`, `jarvis/voice_models.py`, and `jarvis/free_models.py` with per-model quota cooldowns and full offline fallback (`LOCAL` mode via Ollama + `faster-whisper` + `pyttsx3`).
- [x] **Desktop Bubble & Host Automation**: Added `jarvis/bubble.py` standalone floating pill, `jarvis/pc_intents.py` local intent parser, `jarvis/nlplan.py`, and `jarvis/desktop_input.py`.
- [x] **Tests & Documentation**: Verified headless test suite in `tests/` (`329 passed, 1 skipped` with `.venv\Scripts\python.exe -m pytest -q`) and rewrote `README.md` to reflect real working components and current test results.
