# Chef Tony 🍳 — Recipe Chatbot with Dish Images

A desktop recipe assistant chatbot built in Python + tkinter. Ask for any dish and **Chef Tony**
responds with a full recipe via the **Google Gemini API** (`gemini-2.0-flash`), then
automatically fetches a photo of the finished dish via **DuckDuckGo image search** and renders it
in the chat window — all in a dark-themed UI with a typing indicator and multi-turn history.

```text
you: "how do I make paneer butter masala?"
 └─▶ Gemini (recipe, constrained persona)
      └─▶ extracts a SEARCH_TERM
           └─▶ DuckDuckGo images (top 5) ──▶ first downloadable photo ──▶ shown in chat
```

## Features

- **Recipe persona** — a system prompt keeps Gemini strictly in "recipe assistant" mode
- **Automatic dish photos** — DDGS image search with fallback through the top 5 results
- **Multi-turn chat** — conversation history is replayed to the model each turn
- **Polished tkinter UI** — dark theme, animated typing indicator, inline images

## Iterations

The repo keeps the evolution of the project side by side:

| Version | Entry point | What it adds |
|---|---|---|
| V2 | `chef_tony/main.py` | Text-only chatbot (`gemini-1.5-flash`), basic tkinter UI |
| **V8 (latest)** | `chef_tony/main_V8.py` | Gemini 2.0 Flash, image search + inline photos, dark UI, typing indicator |

## Getting started

```bash
pip install google-generativeai python-dotenv ddgs requests Pillow

cd chef_tony
echo "GEMINI_API_KEY=your-key-here" > .env

python main_V8.py
```

Get an API key from [Google AI Studio](https://aistudio.google.com/apikey). The key is loaded
from `.env` via `python-dotenv` — never hardcode it (see `1.py` for a minimal API curl test).

## Project layout

| Path | Purpose |
|---|---|
| `chef_tony/main_V8.py` | Latest entry point |
| `chef_tony/chatbot_ui_V8.py` | Dark-themed chat window, typing indicator, image rendering |
| `chef_tony/gemini_handler_V8.py` | Gemini calls, persona prompt, `SEARCH_TERM:` extraction |
| `chef_tony/main.py` / `chatbot_ui.py` / `gemini_handler.py` | Earlier V2 text-only iteration |
| `chef_tony/test_gemini.py`, `chef_tony/1.py` | API connectivity checks |
