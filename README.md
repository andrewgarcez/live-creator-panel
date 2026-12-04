# Live Creator Panel

A local **Python + Streamlit** program to prepare live streams quickly: it generates titles, descriptions, hashtags and tags, creates thumbnails and keeps the whole history in a SQLite database.

🇧🇷 *Programa local para preparar lives: gera título, descrição, hashtags e tags, cria thumbnails e guarda o histórico em SQLite, sem IA e sem API paga.*

> Personal project built to solve a real problem: preparing each live fast, without repeating titles and without paid tools.

## Features

- **Dashboard** with history summary and shortcuts.
- **Create Live** (free mode, no AI, no paid API): game, theme, platform, style and tone → title, description, hashtags, tags, pinned message, timers, speaking script and promotion texts. Titles avoid repeating recent ones.
- **Videos and Shorts**, **channel announcements** (18 types × 4 versions) and **bios** within each platform's character limits.
- **Launch package:** everything above plus thumbnails (16:9 and 9:16) in a ZIP.
- **Thumbnail studio:** 1280×720 and 1080×1920, four styles, effects and PNG/JPG export, generated locally with Pillow (images are never sent to external services).
- **Art bank** with tags, **cover and webcam-frame generators**.
- **Live calendar:** editable weekly grid, next 14 days and a preparation checklist.
- **History** with search and **database backup**.

## Screenshots

Interface in Portuguese. Brand elements and personal data were removed from the images.

| | |
|---|---|
| ![Dashboard](docs/screenshots/01-dashboard.png) | ![Create live](docs/screenshots/02-criar-live.png) |
| **Dashboard:** history summary and shortcuts | **Create live:** game, theme, platform, style and tone |
| ![Videos and Shorts](docs/screenshots/03-videos-shorts.png) | |
| **Videos and Shorts:** titles, tags and pinned comment | |

## Tech stack

Python · Streamlit · Pillow · SQLite

## Security and privacy

- No API key is used or stored.
- The database is backed up before any change, and personal data never leaves the computer.

## Roadmap

Chat-bot command library, official YouTube integration (OAuth + Data API) with final human review, OBS integration, and optional AI only with explicit authorization and cost preview.
