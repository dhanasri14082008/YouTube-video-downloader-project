# YouTube Metadata Explorer

A dashboard that pulls video metadata, stats, and comments from the official **YouTube Data API v3** and visualizes them. Built as an internship project to practice REST API integration, auth, rate limiting, data modeling, and frontend dashboarding — without touching video content itself (no downloading, no scraping).

## Why this project

Many "YouTube downloader" projects break YouTube's Terms of Service and copyright law, since they extract video/audio data YouTube doesn't license for that use. This project instead works entirely through YouTube's official, sanctioned API, so it's legally safe to build, ship, and put in a portfolio.

## Features

- Search videos/channels by keyword
- Pull metadata: title, description, tags, publish date, duration
- Pull stats: views, likes, comment count (time-series if run on a schedule)
- Fetch and analyze top comments (sentiment optional/stretch)
- Compare multiple videos or channels side by side
- Dashboard charts: views over time, engagement rate, upload frequency

## Tech Stack

| Layer | Suggested choice |
|---|---|
| Backend | Python (FastAPI) or Node (Express) |
| API client | `google-api-python-client` or `googleapis` (Node) |
| Database | SQLite (simple) or PostgreSQL |
| Frontend | React + Recharts/Chart.js, or a notebook (Streamlit) for MVP |
| Scheduling (stats over time) | cron job or APScheduler |

## Getting Started

### 1. Get an API key
- Go to [Google Cloud Console](https://console.cloud.google.com/)
- Create a project → enable **YouTube Data API v3**
- Create credentials → API key
- Store it in a `.env` file, never commit it

```
YOUTUBE_API_KEY=your_key_here
```

### 2. Install dependencies

**Python**
```bash
pip install google-api-python-client fastapi uvicorn python-dotenv
```

**Node**
```bash
npm install googleapis express dotenv
```

### 3. Basic call example (Python)

```python
from googleapiclient.discovery import build
import os
from dotenv import load_dotenv

load_dotenv()
youtube = build("youtube", "v3", developerKey=os.getenv("YOUTUBE_API_KEY"))

request = youtube.search().list(
    part="snippet",
    q="machine learning",
    maxResults=10,
    type="video"
)
response = request.execute()
```

## Project Structure

```
youtube-metadata-explorer/
├── backend/
│   ├── app.py              # API routes
│   ├── youtube_client.py   # wrapper around YouTube API calls
│   ├── models.py           # DB models (video, channel, stats snapshot)
│   └── scheduler.py        # periodic stats polling (stretch goal)
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── components/
│   │   │   ├── SearchBar.jsx
│   │   │   ├── VideoCard.jsx
│   │   │   └── StatsChart.jsx
├── .env.example
├── requirements.txt / package.json
└── README.md
```

## Milestones

- [ ] **Week 1** — API key setup, basic search endpoint, return raw JSON
- [ ] **Week 2** — Data model + database, store video metadata on search
- [ ] **Week 3** — Frontend: search UI, display results as cards
- [ ] **Week 4** — Stats dashboard: views/likes charts, comparison view
- [ ] **Week 5 (stretch)** — Scheduled polling to track stats over time, trend charts
- [ ] **Week 6 (stretch)** — Comment sentiment analysis, export to CSV

## API Quota Notes

YouTube Data API v3 has a default quota of 10,000 units/day. Search costs ~100 units per call — budget accordingly and cache results in your DB rather than re-querying.

## License

MIT — for educational/portfolio use.
