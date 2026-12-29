# NewsGenie AI – Intelligent News Aggregation and Summarization

NewsGenie AI is a Django-based news application that brings news articles together, generates concise text summaries, and supports audio versions of summaries. The project also includes user accounts and reading-related features.

## Features

- News aggregation from configured RSS feeds (BBC, CNN and Reuters in the project code).
- Article extraction and text summarization using TextRank (Sumy).
- Text-to-speech audio summaries using gTTS.
- User registration and login.
- Article categories and user category preferences.
- Reading history, bookmarks, likes and comments.
- Estimated article reading time.
- Django admin interface for content management.

> Feed availability and article extraction depend on the third-party publishers and their current RSS/site access. This repository is a development project, not a hosted production service.

## Tech stack

- Python
- Django
- SQLite (development database)
- Django REST Framework
- feedparser, BeautifulSoup and newspaper3k
- Sumy (TextRank summarization)
- gTTS (text-to-speech)
- HTML, CSS and Django templates

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/NewsGenie-AI.git
cd NewsGenie-AI
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables (recommended)

Set a unique Django secret key before deploying. For local development, the fallback key in settings is only a placeholder.

Windows PowerShell example:

```powershell
$env:DJANGO_SECRET_KEY="replace-with-a-long-random-secret"
$env:DJANGO_DEBUG="True"
```

### 5. Apply migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser.

Create an admin account if needed:

```bash
python manage.py createsuperuser
```

## Project structure

```text
bytenews/       Django project configuration
news/           News articles, summarization, RSS scraper and templates
users/          User registration and authentication
templates/      Shared templates and custom admin templates
manage.py       Django management entry point
requirements.txt
```

## Notes

- The local SQLite database and generated audio files are intentionally excluded from Git.
- The project uses SQLite by default for local development.
- Review publisher terms and RSS policies before deploying or redistributing aggregated content.
- Before public deployment, set `DEBUG=False`, configure `DJANGO_SECRET_KEY` and `DJANGO_ALLOWED_HOSTS`, use a production database/server, and review security settings.
