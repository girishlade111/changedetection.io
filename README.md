# changedetection.io — Website Change Detection & Monitoring

**Detect website changes automatically and get notified instantly.** This repository is girish's working copy of the open-source [changedetection.io](https://changedetection.io) project — a self-hosted web page change monitoring tool that watches URLs and alerts you (via Discord, Email, Slack, Telegram, webhooks and more) when content changes.

> Built by Girish Lade · https://ladestack.in

## Features

- **Page change monitoring** — watch any URL for content, price, or data changes; view diffs word-by-word, line-by-line, or character-by-character.
- **Visual selector** — target specific parts of a page with the point-and-click Visual Selector tool (works with the Playwright content fetcher).
- **Browser steps** — script interactive pre-checks: fill text boxes, click buttons, accept cookie banners, log in, add items to cart — before the check runs.
- **Multi-fetcher support** — plain HTTP requests, Chrome/Chromium headless fetches, Playwright scripts, RSS/JSON extraction.
- **90+ notification channels** — Discord, Slack, Telegram, email, Pushover, webhooks and many more (powered by Apprise).
- **Proxy support** — rotate requests through proxies to avoid blocks.
- **REST API & UI dashboard** — full web UI plus an API for automation.
- **Self-hosted** — runs locally via Docker, docker-compose, or plain Python; Chrome/Chromium bundled.

## Tech stack

- **Language:** Python (Flask backend, Jinja templates, vanilla JS front-end)
- **Packaging:** Docker / docker-compose, `setup.py` + `requirements.txt`
- **Storage:** local SQLite/file-based datastore (no external DB needed)

## Quick start

### Docker (recommended)

```bash
docker run -d --restart unless-stopped -p "5000:5000" -v datastore-volume:/datastore dgtlmoon/changedetection.io
```

Then open http://localhost:5000 and add your first URL to watch.

### docker-compose

```bash
docker-compose up -d
```

### From source

```bash
pip install -r requirements.txt
python changedetection.py
# open http://localhost:5000
```

## Project structure

- `changedetection.py` — application entry point
- `changedetectionio/` — main Flask application (models, forms, views, templates, static assets)
- `docs/` — screenshots and documentation
- `docker-compose.yml` / `Dockerfile` — container builds
- `requirements.txt` — Python dependencies
- `setup.py` — packaging metadata

## Deploy notes

This is a dynamic, server-side application (persistent Flask process + datastore volume). It cannot be statically exported, so it is **not deployed to GitHub Pages** from this pipeline. Standard deployment options:

- **Docker / VPS** (e.g. DigitalOcean droplet): `docker run` with a mounted `/datastore` volume.
- **docker-compose** for bundled stacks.

The hosted SaaS version is available at https://changedetection.io ($8.99/month plans) if you don't want to self-host.

## License

See `LICENSE` (and `COMMERCIAL_LICENCE.md` for commercial terms) — original project by the changedetection.io authors; this copy follows the upstream license.

---

Built by Girish Lade · https://ladestack.in
