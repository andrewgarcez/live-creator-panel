# Live Creator Panel

A local **Python + Streamlit** program to prepare live streams quickly: it generates titles, descriptions, hashtags and tags, creates thumbnails and keeps the whole history in a SQLite database.

🇧🇷 *Programa local para preparar lives: gera título, descrição, hashtags e tags, cria thumbnails e guarda o histórico em SQLite, sem IA e sem API paga.*

> Showcase repository: documentation only, the source code is kept private. Personal project built to solve a real problem: preparing each live fast, without repeating titles and without paid tools.

## Features

- **Dashboard** with history summary and shortcuts.
- **Create Live** (free mode, no AI, no paid API): game, theme, platform, style and tone produce a title, description, hashtags, tags, pinned message, timers, speaking script and promotion texts. Titles avoid repeating recent ones; phrases live in editable JSON templates.
- **Videos and Shorts**, **channel announcements** (18 types × 4 versions) and **bios** within each platform's character limits.
- **Launch package:** everything above plus thumbnails (16:9 and 9:16) in a ZIP.
- **Thumbnail studio:** 1280×720 and 1080×1920, four styles, effects and PNG/JPG export, generated locally with Pillow (images are never sent to external services).
- **Art bank** with tags, plus **cover and webcam-frame generators**.
- **Live calendar:** editable weekly grid, next 14 days and a preparation checklist.
- **History** with search and **database backup**.

## Architecture

```
app.py        entry point and sidebar menu
paginas/      screens (dashboard, create live, calendar, thumbnails, history, settings)
modules/      database, schedule, content generator, theme, settings
services/     supporting services
data/         editable templates (backups and real history stay out of Git)
```

## Tech stack

Python · Streamlit · Pillow · SQLite

## Security and privacy

- No API key is used or stored.
- The database is backed up before any change; database files, backups, `.env` and OAuth files are git-ignored in the project.

## Roadmap

Chat-bot command library, official YouTube integration (OAuth + Data API) with final human review, OBS integration, and optional AI only with explicit authorization and cost preview.
