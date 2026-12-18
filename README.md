# Gen Agent

Voice-enabled conversational AI sales agent powered by **Google Gemini** (`google-genai`) and **ElevenLabs** (`elevenlabs`).

## Architecture

```mermaid
flowchart LR
    U[Lead Input] --> M[main.py]
    M --> B[SalesBrain / Gemini]
    B --> M
    M --> V[VoiceEngine / ElevenLabs]
    V --> A[Audio Playback]
```

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Add your API keys to `.env`, then run:

```bash
python main.py
```

## Stack

- `google-genai` — conversational reasoning (`SalesBrain`)
- `elevenlabs` — speech synthesis (`VoiceEngine`)
- `python-dotenv` — environment configuration
