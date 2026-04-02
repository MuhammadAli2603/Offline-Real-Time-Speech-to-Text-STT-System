# 🎙️ Offline Real-Time Speech-to-Text Engine

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Whisper](https://img.shields.io/badge/Faster--Whisper-CTranslate2-FF6F00?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

A production-grade, fully **offline** real-time speech transcription system built with Faster-Whisper and Vosk. Designed for environments where internet connectivity is unavailable or restricted, the system delivers low-latency, high-accuracy transcription with support for both **English and Urdu** languages.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Requirements](#requirements)

---

## Overview

This system was developed as part of an AI Engineer internship at **CodeCelix Technologies**. It addresses the need for privacy-preserving, real-time transcription that operates entirely on local hardware without sending audio data to external servers.

The engine uses **Voice Activity Detection (VAD)** to intelligently segment speech from silence, feeding clean audio segments into the Faster-Whisper inference engine for transcription. Results are displayed in real-time through a lightweight GUI interface and persisted via a structured logging system.

---

## Key Features

- **Fully Offline** — No internet connection required at any stage
- **Real-Time Transcription** — Sub-second latency on standard hardware
- **Multilingual Support** — English and Urdu transcription pipelines
- **VAD-Based Segmentation** — Silero VAD filters silence, improving accuracy and performance
- **GUI Interface** — Live transcription display with Tkinter
- **Structured Logging** — Timestamped transcription history saved to disk
- **CPU-Optimized** — Runs on standard machines without a dedicated GPU
- **Modular Architecture** — Independent audio, recognition, and UI components

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Audio Pipeline                     │
│                                                      │
│  Microphone → PyAudio → VAD Filter → Audio Buffer   │
└──────────────────────┬──────────────────────────────┘
                       │ Clean speech segments
┌──────────────────────▼──────────────────────────────┐
│               Recognition Engine                     │
│                                                      │
│   English: Faster-Whisper (CTranslate2 backend)      │
│   Urdu:    Vosk (offline language model)             │
└──────────────────────┬──────────────────────────────┘
                       │ Transcribed text
┌──────────────────────▼──────────────────────────────┐
│              Output Layer                            │
│                                                      │
│   GUI (Tkinter) ←→ Logger (timestamped .txt/.log)    │
└─────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| STT Engine | Faster-Whisper (CTranslate2) | High-accuracy English transcription |
| Urdu STT | Vosk | Offline Urdu language model |
| VAD | Silero VAD | Voice activity detection |
| Audio I/O | PyAudio | Microphone capture and stream management |
| GUI | Tkinter | Real-time transcription display |
| Optimization | CTranslate2 | CPU-optimized model inference |
| Logging | Python logging | Structured transcription history |

---

## Project Structure

```
Offline_STT_Project/
│
├── main.py                 # Application entry point
├── audio.py                # Audio capture, streaming, and preprocessing
├── recognizer.py           # Core recognition engine (Whisper + Vosk)
├── record.py               # Audio recording utilities
├── gui.py                  # Tkinter GUI — live transcription display
├── logger.py               # Structured logging for transcription output
├── whisper_transcribe.py   # Whisper transcription module
├── urdu_realtime.py        # Urdu real-time transcription pipeline
├── test.py                 # Unit and integration tests
├── requirements.txt        # Python dependencies
├── .gitignore              # Git ignore rules
└── README.md               # Project documentation
```

---

## Installation

### Prerequisites

- Python 3.10 or higher
- A working microphone
- 4 GB RAM minimum (8 GB recommended)
- Windows 10/11 or Linux

### Step 1 — Clone the Repository

```bash
git clone https://github.com/MuhammadAli2603/Offline-Real-Time-Speech-to-Text-STT-System.git
cd Offline-Real-Time-Speech-to-Text-STT-System
```

### Step 2 — Create Virtual Environment

```bash
# Windows
python -m venv stt_env
stt_env\Scripts\activate

# Linux / Mac
python3 -m venv stt_env
source stt_env/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Download Models

On first run the Whisper model downloads automatically. To pre-download manually:

```bash
# Tiny model (~75 MB) — fastest, good for real-time
python -c "from faster_whisper import WhisperModel; WhisperModel('tiny')"

# Base model (~145 MB) — better accuracy
python -c "from faster_whisper import WhisperModel; WhisperModel('base')"
```

For Urdu transcription, download a Vosk Urdu model from [alphacephei.com/vosk/models](https://alphacephei.com/vosk/models) and place it in the `models/` directory.

---

## Usage

### Launch GUI Application

```bash
python main.py
```

### Real-Time Urdu Transcription

```bash
python urdu_realtime.py
```

### Transcribe an Audio File

```bash
python whisper_transcribe.py --file path/to/audio.wav
```

### Run Tests

```bash
python test.py
```

---

## Configuration

Key settings can be adjusted directly in `main.py` or `recognizer.py`:

| Parameter | Default | Description |
|---|---|---|
| `model_size` | `tiny` | Whisper model size (tiny/base/small) |
| `language` | `en` | Transcription language code |
| `vad_threshold` | `0.5` | Voice activity detection sensitivity |
| `sample_rate` | `16000` | Audio sample rate in Hz |
| `chunk_duration` | `1.0` | Audio chunk size in seconds |

---

## Requirements

Key dependencies from `requirements.txt`:

```
faster-whisper
vosk
pyaudio
silero-vad
torch
numpy
```


---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.