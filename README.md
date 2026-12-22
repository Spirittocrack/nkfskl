> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# <img src="media/logo.png" width="42" align="center">  macro-calendar

A Flutter-based Android app paired with a Python backend that scrapes forex macroeconomic events (ECB, FOMC) and delivers push notifications and calendar reminders.

[![Flutter](https://img.shields.io/badge/Flutter-UI-0553B1?logo=Flutter&logoColor=cyan)](https://flutter.dev)
[![Flask](https://img.shields.io/badge/Flask-Backend-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![BeautifulSoup4](https://img.shields.io/badge/BeautifulSoup4-Web%20Scraping-4CAF50?logoColor=white)](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)](https://sqlite.org/)
[![Markets](https://img.shields.io/badge/Markets-Forex-DAA520)](https://www.ecb.europa.eu/press/calendars/weekly/html/index.en.html)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange)](LICENSE)

## Why I built this

While trading, I kept missing high-impact macro events — ECB/FOMC press conferences, speeches, key data releases — because checking a calendar site by hand every day just isn't dependable: you forget, or you look too late. I wanted something that would track these events for me and remind me automatically on my phone, without paying for a calendar/alert service.

There was no free API for this kind of forex/macro calendar data (Forex Factory doesn't offer one, and their ToS discourage scraping), so I built the pipeline around the ECB's own public weekly calendar page instead — official data with no scraping restrictions.

## 📦 What's inside

| Part | What it does |
|---|---|
| 🐍 `backend/` | Flask API + scraper that pulls events from the ECB weekly calendar, filters by keyword, and stores them in SQLite |
| 📱 `frontend/` | Dart source code you can personalize |

## ⚙️ How it works

1. `scraper.py` fetches the ECB weekly calendar page and parses the events (name, date, time) — since no official API exists, this is plain HTML parsing with BeautifulSoup
2. Events that match a keyword list (`press conference`, `inflation`, `unemployment`, etc.) are kept, everything else is discarded
3. Relevant events are saved to a SQLite database, deduplicated by name + date so re-running the scraper never creates duplicates
4. An external cron service ([cron-job.org](https://cron-job.org)) calls `/run-scraper` once a day to keep the database fresh — PythonAnywhere's free tier no longer offers scheduled tasks, so this was the free workaround
5. The Flutter app fetches `/events/upcoming` and displays what's coming next

## 🖥️ Backend setup

```
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
python scraper.py            # first manual run, populates the DB
python main.py                # runs locally on http://127.0.0.1:5000
```

Deployed on [PythonAnywhere](https://www.pythonanywhere.com) (free tier) — see `wsgi_pythonanywhere.py` for the WSGI entry point (edit the username path before deploying your own copy). The backend started out as FastAPI, but PythonAnywhere's free tier only supports WSGI reliably, so it was rewritten in Flask.

## 🔑 Scraper trigger endpoint

`/run-scraper?key=YOUR_SECRET` re-runs the scraper on demand. Set your own secret via the `SCRAPER_SECRET` environment variable — don't leave the default in production.

## 📱 Frontend setup

```
Download the apk in the latest release on your phone and launch the app
```
On first launch, the app will ask for your backend URL (saved locally on the device). You can change it anytime from the ⚙️ icon in the app bar.

## 🧪 Tests

```
cd tests
pytest test_main.py -v
```

## 🖥️ Requirements

- Python 3.11+
- Flutter SDK
- Android device/emulator (API 24+)

## 📁 Project structure

```
macro-calendar/
├── backend/
│   ├── main.py
│   ├── models.py
│   ├── scraper.py
│   ├── test_main.py
│   ├── requirements.txt
│   └── wsgi_pythonanywhere.py
├── frontend/
│   └── main.dart
├── media/
│   └── logo.png
├── .gitignore
└── LICENSE
```

## 👨‍💻 Author

Francesco Falone — solo developer building and deploying full-stack projects (Flask, Flutter, SQLite) on self-managed servers.

## 📄 License

Licensed under AGPL-3.0 — modifications must remain open source, even when run as a network service.


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
