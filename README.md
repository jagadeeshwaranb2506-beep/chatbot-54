# Nova Chatbot (Python + Flask Web & CLI)

A modular, offline-ready Python chatbot built with **Flask** for the web UI and REST API, plus a shared **CLI** runner powered by a pure-Python TF-IDF + character n-gram NLP engine, safe deterministic skills, teachable Q&A persistence, and optional Gemini LLM fallback.

## Features

- **Web Chat UI & REST API (`app.py`)**: Responsive dark/light theme interface with typing indicator, quick prompts, suggestion chips, copyable replies, and a **Teach Bot & Knowledge Base** modal.
- **Interactive & Single-Shot CLI (`cli.py`)**: Terminal chat client sharing the exact same `ChatbotEngine` and session state.
- **Pure-Python NLP Matcher (`chatbot/nlp.py`)**: Contraction expansion, lightweight stemming, word TF-IDF + character trigram cosine similarity for typo-resilient FAQ/intent retrieval without heavy external ML dependencies.
- **Deterministic Built-in Skills (`chatbot/skills.py`)**:
  - AST-whitelisted calculator (`Calculate (25 * 4) + sqrt(144)`)
  - Local date & time queries (`What time is it?`)
  - Session user-name memory (`My name is Alex` / `What is my name?`)
  - Utilities: coin flip, dice roller (`roll 2d6`), secure password & UUID v4 generator, word counter (`word count: ...`)
- **Teachable Knowledge Persistence (`chatbot/knowledge.py`)**: Teach new Q&As on the fly with `/teach question => answer` or via the Web UI (`data/custom_knowledge.json`).
- **Optional Hybrid LLM Mode (`chatbot/llm.py`)**: Works 100% locally out of the box. Set `GEMINI_API_KEY` (and optionally `GEMINI_MODEL`, default `gemini-2.5-flash`) to enable Gemini fallback for open-ended queries.

## Project Structure

```text
chatbot-app/
├── app.py                  # Flask server & REST API endpoints
├── cli.py                  # Interactive & single-shot terminal CLI
├── requirements.txt
├── chatbot/
│   ├── __init__.py
│   ├── engine.py           # ChatbotEngine, commands, and SessionStore
│   ├── knowledge.py        # Built-in & custom Q&A persistence
│   ├── llm.py              # Optional Gemini REST client (stdlib urllib)
│   ├── nlp.py              # Text normalization & TF-IDF matcher
│   └── skills.py           # Safe AST math, date/time, utilities, memory
├── data/
│   └── knowledge_base.json # Built-in intents and FAQs
├── static/
│   ├── css/style.css
│   └── js/app.js
├── templates/
│   └── index.html
└── tests/
    ├── test_api.py
    ├── test_cli.py
    ├── test_engine.py
    └── test_nlp.py
```

## Quick Start

### 1. Activate the Virtual Environment & Install Dependencies

```powershell
cd C:\Users\DELL\.gemini\antigravity\scratch\chatbot-app
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### 2. Run the Flask Web App

```powershell
.\.venv\Scripts\python.exe app.py
```

Open `http://127.0.0.1:5000` in your browser.

### 3. Run the CLI

Interactive mode:

```powershell
.\.venv\Scripts\python.exe cli.py
```

Single-shot mode:

```powershell
.\.venv\Scripts\python.exe cli.py -m "Calculate (25 * 4) + sqrt(144)"
```

### 4. Optional: Enable Gemini Hybrid Mode

```powershell
$env:GEMINI_API_KEY = "your-api-key"
.\.venv\Scripts\python.exe app.py
```

## REST API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Web chat interface |
| `GET` | `/api/health` | Engine health, mode, and knowledge counts |
| `POST` | `/api/chat` | Send `{"message": "...", "session_id": "..."}` |
| `GET` | `/api/history?session_id=...` | Fetch session message history |
| `POST` | `/api/reset` | Clear session conversation memory |
| `GET` | `/api/knowledge` | List built-in and custom Q&A entries |
| `POST` | `/api/knowledge` | Add a custom `{"question": "...", "answer": "..."}` entry |
| `DELETE` | `/api/knowledge/<id>` | Delete a custom Q&A entry |

## Run Tests

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```
