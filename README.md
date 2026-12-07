# Sagatoy: AI voice platform for plush toys

Sagatoy is a voice backend and device prototype for talking plush toys. A child presses a button and speaks; the toy transcribes the speech, generates a child-safe answer or story with an LLM, and replies with synthesised Swedish or English speech.

Website: https://sagatoy.com

## Features

- **Voice pipeline**: speech-to-text (Whisper), LLM response, text-to-speech (Edge TTS with Swedish and English voices tuned for children)
- **LLM fallback chain**: Groq, then Gemini, then a local Ollama model
- **Child safety**: content filter and conversation context per session
- **Story library**: Swedish children's story series (T-Rex, Kanin, Delfin), generated with `backend/scripts/generate_stories.py`
- **Device auth**: JWT tokens per device; optional MQTT messaging to devices
- **Weather** endpoint for simple Q&A
- **Raspberry Pi 4 prototype client** (`pi/`): push-to-talk button, vibration feedback, whisper.cpp, offline fallback to Ollama, Piper/edge-tts output
- **Landing page** (`frontend/`): Next.js site with a waitlist, deployed on Cloudflare Pages with an R2 bucket for sign-ups

## Architecture

```
Toy device (Raspberry Pi 4 prototype; ESP32-S3 planned)
   mic + speaker + button
        |
        v  HTTPS
Nginx --> FastAPI backend (/api/v1)
             |-- STT: Whisper
             |-- LLM: Groq -> Gemini -> Ollama (fallback)
             |-- TTS: Edge TTS (sv / en)
             |-- Redis (sessions), MQTT (optional)
```

## Tech stack

- **Backend**: Python 3, FastAPI, Pydantic, Redis, python-jose (JWT), openai-whisper, Groq, Google Gemini, Ollama, edge-tts, aiomqtt, pytest + Hypothesis
- **Device**: Raspberry Pi 4, whisper.cpp, Piper, PyAudio, GPIO
- **Frontend**: Next.js 14, React, Tailwind CSS, Cloudflare Pages Functions, R2
- **Ops**: systemd, Nginx, Let's Encrypt, Docker Compose (API, Redis, Mosquitto) in `backend/`

## Project structure

```
backend/     FastAPI app (src/sagatoyai: api, models, services), scripts, tests, Dockerfile
pi/          Raspberry Pi voice loop, stress test and setup script
frontend/    Next.js landing page and Cloudflare Pages Functions
deploy/      systemd units, Nginx configs and VPS setup/hardening scripts
docs/        Roadmap, voice settings, deployment, hardware and security guides
.kiro/specs/ Requirements, design and task specs
```

## Running locally

```bash
git clone https://github.com/bluehawana/Sagatoy-AI-LLM-TTS-VPS.git
cd Sagatoy-AI-LLM-TTS-VPS/backend

python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"

cp .env.example .env        # fill in your own keys
uvicorn sagatoyai.main:app --reload

pytest -v
```

### Environment variables

Required: `SECRET_KEY`, `GOOGLE_API_KEY` (Gemini).
Optional: `GROQ_API_KEY`, `OLLAMA_URL`, `REDIS_URL`, `LLM_MODEL`, `TTS_VOICE_SV`, `TTS_VOICE_EN`, `TTS_RATE`, `MQTT_ENABLED`, `MQTT_BROKER`, `MQTT_PORT`, `LOG_LEVEL`.

## API

| Endpoint | Method | Description |
|---|---|---|
| `/api/v1/health` | GET | Health check |
| `/api/v1/auth/device` | POST | Device authentication, returns JWT tokens |
| `/api/v1/conversation` | POST | Voice conversation turn (audio in, text and audio out) |
| `/api/v1/weather` | GET | Weather information |

## Deployment

The backend runs on a Linux VPS behind Nginx with Let's Encrypt TLS, managed by systemd (`deploy/systemd/sagatoy.service`). The server is hardened with SSH key-only login, two-factor authentication, a non-standard SSH port, UFW and Fail2Ban; scripts and guides are in `deploy/` and `docs/security/`.

## Roadmap

- [x] Backend API with JWT auth
- [x] STT (Whisper), LLM (Groq/Gemini/Ollama), TTS (Edge)
- [x] VPS deployment with TLS and SSH 2FA
- [x] Swedish story generation
- [x] Raspberry Pi prototype voice loop
- [ ] Wire up the full conversation pipeline in the backend
- [ ] ESP32 firmware
- [ ] Mobile app for parents
- [ ] Wake word detection

## License

Copyright © 2024 Sagatoyai Project. All rights reserved.
