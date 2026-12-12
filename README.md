# Kasayie TTS: Twi and English Text-to-Speech API

**A small FastAPI service that turns text into speech in Twi (Akan), Ghana's most widely spoken local language, as well as in English.** It is the speech backend for Kasayie. Clients send text and get back a link to an MP3.

Most commercial TTS engines don't support Twi. This service wraps a VITS model fine-tuned for Twi ([`d3vnerd/TTS_twi_test`](https://huggingface.co/d3vnerd/TTS_twi_test) on Hugging Face) behind a simple HTTP API, and uses Google TTS for English.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Transformers](https://img.shields.io/badge/🤗_Transformers-VITS-FFD21E)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## API

| Method | Path | Body | Returns |
|---|---|---|---|
| GET | `/` | – | Welcome message |
| POST | `/generate_tts/` | `{"text": "Maakye, wo ho te sɛn?"}` | `{"audio_url": "static/audio/<id>.mp3"}` (Twi) |
| POST | `/generate_eng_tts/` | `{"text": "Good morning"}` | `{"audio_url": "static/audio/<id>.mp3"}` (English) |
| GET | `/static/audio/<id>.mp3` | – | The generated audio file |

Interactive docs: `/docs`

```bash
curl -X POST http://localhost:8000/generate_tts/ \
     -H "Content-Type: application/json" \
     -d '{"text": "Maakye"}'
```

## How it works

1. The Hugging Face `text-to-audio` pipeline runs the VITS model on the input text and returns a float waveform.
2. The waveform is clipped to [-1, 1], converted to 16-bit PCM, and encoded to MP3 with `pydub` (which uses ffmpeg).
3. The file is saved under `static/audio/`, and its path is returned.

The model is loaded once at startup, so requests after the first are fast.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt     # also install ffmpeg (e.g. sudo apt install ffmpeg)
uvicorn app.main:app --reload
```

### With Docker

```bash
docker build -t kasayie-tts .
docker run -p 8000:8000 kasayie-tts
```

The first start downloads the model from Hugging Face.

## Notes

- `requirements.txt` pins the CUDA build of PyTorch, which is a very large download. For a CPU-only server, install `torch` from the CPU index instead.
- Generated files are never deleted. A production deployment should clean them up periodically or stream the audio directly.

## Author

**Ackah Divine Elikem**: AI/ML and embedded systems engineer, KNUST · [GitHub](https://github.com/DivineElikem)
