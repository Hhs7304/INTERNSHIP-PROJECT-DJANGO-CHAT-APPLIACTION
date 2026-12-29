# Django Chat(threadline)

A ChatGPT-like web application built with Django, SQLite, and server-rendered templates. It supports user signup, login, persistent chat thread history, and continuing past conversations with an OpenAI-compatible LLM provider (such as Gemini or NVIDIA).

## Features

- User authentication (signup, login, logout) using Django's built-in session auth
- Persistent chat threads and message history stored in SQLite (`db.sqlite3`)
- Automatic thread titling from the first prompt and recent-first sidebar sorting
- Follow-up context (up to 20 prior messages per thread)
- Concurrency/revision check to prevent saving stale replies on overlapping sends
- Safe fallback reply when the AI provider is unavailable or unconfigured

## Quick Start

1. Clone the repository and open a terminal in the project root (where `manage.py` is located).
2. Create and activate a virtual environment, then install dependencies:

   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe manage.py migrate
   .\.venv\Scripts\python.exe manage.py runserver
   ```

   **macOS / Linux:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   python manage.py migrate
   python manage.py runserver
   ```

3. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/), create an account, and start chatting.

## Configuration (`.env`)

Create a `.env` file in the project root (or set environment variables in your shell) to configure Django and your LLM provider.

### Using Gemini (OpenAI-compatible endpoint)

```env
DJANGO_DEBUG=1
DJANGO_SECRET_KEY=your-secret-key

LLM_PROVIDER=gemini
LLM_API_KEY=your-gemini-api-key
LLM_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
LLM_MODEL=gemini-3.5-flash
```

### Using NVIDIA (default)

```env
DJANGO_DEBUG=1
DJANGO_SECRET_KEY=your-secret-key

LLM_PROVIDER=nvidia
LLM_API_KEY=your-nvidia-api-key
LLM_BASE_URL=https://integrate.api.nvidia.com/v1
LLM_MODEL=meta/llama-3.3-70b-instruct
```
**Note:** Restart the Django server after changing `.env` or environment variables.

## Troubleshooting

If the assistant immediately replies `"I'm unable to answer right now. Please try again shortly."`, it is usually caused by a configuration or API key issue in `.env`:

- **Invalid or missing API key:** Verify `LLM_API_KEY` (or `NVIDIA_API_KEY`) is set and valid for your chosen provider.
- **Unsupported `LLM_PROVIDER`:** `chat/llm.py` supports `nvidia`, `openai`, or `openai-compatible`.
- **URL or model typo:** Check `LLM_API_BASE` (e.g., `https://integrate.api.nvidia.com/v1`) and `LLM_MODEL` for typos.
- **Server not restarted:** Django's auto-reloader does not reload `.env`—stop (`Ctrl+C`) and restart `runserver` after editing `.env`.
- **Check the terminal:** Look for `AI reply unavailable: <reason>` in the Django server logs for the exact error.
- **Provider or network issues:** Even when everything is configured correctly, an API may occasionally fail to fetch a response due to unavoidable reasons such as rate limits, temporary provider outages, or network/timeout issues.


> **Note:** Restart the Django server after changing `.env` or environment variables.

## Running Tests & Pylint

Install dev dependencies and run the checks:

```bash
pip install -r requirements-dev.txt
python manage.py check
python manage.py makemigrations --check --dry-run
python manage.py test
pylint chat config manage.py
```

`.pylintrc` is included in the repository (`pylint_django` plugin, `config.settings`, `max-line-length=100`, ignoring `migrations`).

## Project Structure

| File / Folder | Purpose |
| --- | --- |
| `manage.py`, `config/settings.py` | Django entry point and configuration (SQLite, auth, LLM settings) |
| `config/urls.py`, `chat/urls.py` | URL routing for auth and chat views |
| `chat/models.py`, `chat/migrations/` | `Thread` and `Message` models and database migrations |
| `chat/forms.py`, `chat/views.py` | Prompt validation, ownership checks, context building, and message saving |
| `chat/llm.py` | Server-side OpenAI-compatible API client with safe error handling |
| `templates/`, `chat/static/chat/` | HTML templates and styles |
| `chat/tests.py` | 16 unit/integration tests covering auth, threads, and provider contracts |
