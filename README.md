# Seenema

Static movie browsing UI (HTML/CSS/JS + React via CDN).

## Run locally (Docker)

```bash
cp .env.example .env
# set RAPIDAPI_IMDB_KEY in .env
docker compose up -d --build
```

Open: http://127.0.0.1:8080

## GitHub Pages

This repo can be hosted as a static site with GitHub Pages (workflow included in `.github/workflows/pages.yml`).

> Note: The movie catalog/search uses a RapidAPI key configured in `config.js` (or generated from `.env` in Docker). For a public site, do not expose a private API key.
