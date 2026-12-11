[Home](../README.md) | [Docs](../README.md#documentation) | [Quickstart](../QUICKSTART.md) | [FAQ](FAQ.md)

---

# Floo Deployment Guide

Deploy Redd-Archiver on [Floo](https://getfloo.com), a platform that runs web
apps in production with managed PostgreSQL, secrets and environment variables,
logs, and scheduled jobs, all managed through an API and an MCP server your
agent can drive. This guide runs the search server in dynamic mode against a
Floo managed PostgreSQL database, so there is no VPS, Docker host, or nginx
to operate.

> **Note**: This is ONE deployment option. Redd-Archiver supports multiple
> deployment modes:
> - **Floo** (this guide): Hosted app plus managed PostgreSQL, full search
> - **Docker Deployment**: Full search functionality on your own host
> - **Static Hosting**: Browse-only, no search
> - **Offline Browsing**: No server needed
>
> See [QUICKSTART.md - Choose Your Deployment](../QUICKSTART.md#choose-your-deployment)
> for a comparison of the self-hosted modes.

---

## Overview

**What you get**:
- Managed PostgreSQL instead of a database container you patch and back up
- Automatic HTTPS and a public URL for the archive
- Full-text search and the REST API, same as the Docker deployment
- Dynamic serving: pages render from PostgreSQL, so new imports are live
  without a static export step
- Secrets held as Floo environment variables, not in a committed `.env`

**What to plan for**:
- The import step still runs where your `.zst` data files live (your machine
  or a builder host); it writes to the Floo database over `DATABASE_URL`
- Database disk is roughly 1.5-2x your input `.zst` size, same as a local
  PostgreSQL install (see [INSTALLATION.md](INSTALLATION.md))
- Tor hidden service mode is not part of this deployment; use the
  [Tor guide](TOR_DEPLOYMENT.md) if you need a `.onion` address

---

## Prerequisites

- A Floo account and API key
- An agent connected to the Floo MCP server at `https://api.getfloo.com/mcp`
  (Streamable HTTP; OAuth, or `Authorization: Bearer` with your Floo API key
  in the `FLOO_KEY` environment variable), or direct use of the Floo API.
  See the [Floo MCP guide](https://getfloo.com/docs/guides/mcp).
- Your archive data (`.zst` dumps) and a local checkout of this repository
  for the import step
- Python 3.10 or higher locally for the import (Docker images use 3.12+)

---

## Step 1: Provision Managed PostgreSQL

Create a PostgreSQL database for the archive in your Floo project (through
your agent over MCP, or the Floo API) and note its connection string. You
will use it as `DATABASE_URL` in both the import step and the deployed app:

```bash
DATABASE_URL=postgresql://<user>:<password>@<host>:5432/<database>
```

Use the TCP form above. Do not copy the Docker setup's Unix-socket form
(`...?host=/var/run/postgresql`): that socket only exists inside the Docker
Compose network.

## Step 2: Import Your Archive

Run the generator against the Floo database from wherever your data files
are. This is the same command as the Docker and local flows in
[INSTALLATION.md](INSTALLATION.md), with `DATABASE_URL` pointing at Floo:

```bash
git clone https://github.com/19-84/redd-archiver.git
cd redd-archiver
pip install -r requirements.txt   # or: uv sync

export DATABASE_URL="postgresql://<user>:<password>@<host>:5432/<database>"
python reddarc.py /path/to/data/ --output my-archive/
```

Filtering flags (`--subreddit`, `--min-score`, `--min-comments`) work the
same as in every other deployment mode and keep the hosted database small;
see [STATIC_DEPLOYMENT.md](STATIC_DEPLOYMENT.md#archive-size-optimization)
for sizing guidance.

## Step 3: Deploy the Search Server on Floo

Deploy this repository as a Floo web app with:

**Build / install command** (the root requirements cover the importer; the
search server's Flask and Gunicorn pins live in its own file):

```bash
pip install -r requirements.txt -r docker/search-server/requirements.txt
```

**Start command** (the same Gunicorn invocation as
`docker/search-server/Dockerfile`):

```bash
gunicorn --bind 0.0.0.0:5000 --worker-class sync \
  --config docker/search-server/gunicorn.conf.py \
  --access-logfile - --error-logfile - --log-level info \
  search_server:app
```

Expose port **5000**: `search_server.py` and the Gunicorn config bind it
directly, and `GET /health` is the health check.

**Environment variables** (set as Floo secrets/env, not committed):

| Variable | Value | Purpose |
|----------|-------|---------|
| `DATABASE_URL` | from Step 1 | Managed PostgreSQL connection string |
| `FLASK_ENV` | `production` | Production mode |
| `FLASK_SECRET_KEY` | a long random string | Required in production; the server refuses to start without it |
| `REDDARCHIVER_SERVE_MODE` | `dynamic` | Render all archive pages from PostgreSQL; without this the server is search/API-only and expects nginx to serve static files |
| `REDDARCHIVER_SITE_NAME` | your archive name | Optional instance metadata |
| `REDDARCHIVER_THEME` | e.g. `default` | Optional dynamic-mode theme |
| `GUNICORN_WORKERS` | e.g. `2` | Optional worker count override (default scales with CPUs, capped at 8; each worker holds a connection pool) |

Generate the secret key with:

```bash
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'
```

## Step 4: Verify

```bash
curl https://<your-floo-app-url>/health
# Expected: {"status":"healthy", ...}
```

Then open the app URL and check that subreddit listings, a post page, and
search all load. If `/health` returns 503 with `"database": "disconnected"`,
the app cannot reach PostgreSQL: re-check `DATABASE_URL` (TCP form, correct
password) in the Floo environment.

---

## Keeping the Archive Current

Dynamic mode serves straight from PostgreSQL, so updates need no redeploy:

```bash
export DATABASE_URL="postgresql://<user>:<password>@<host>:5432/<database>"
python reddarc.py --update-all /data/monthly/reddit/
```

See [INCREMENTAL_UPDATES.md](INCREMENTAL_UPDATES.md) for the monthly dump
workflow. Redeploy the Floo app only when you pull new Redd-Archiver code.

## Troubleshooting

**`FLASK_SECRET_KEY must be set in production!`**
Set `FLASK_SECRET_KEY` in the Floo environment (Step 3) and redeploy.

**Search works but archive pages 404**
`REDDARCHIVER_SERVE_MODE` is not set to `dynamic`, so the server is in the
default hybrid (search/API-only) mode. Set it and redeploy.

**Database connection refused**
You likely copied the Docker Unix-socket `DATABASE_URL`
(`?host=/var/run/postgresql`). Use the TCP connection string from Step 1.

**Slow first page loads after deploy**
Each Gunicorn worker pre-initializes its search engine and connection pool
on start; give the health check a few seconds, and consider a fixed
`GUNICORN_WORKERS` value sized to your database connection limit.

---

## See Also

- [QUICKSTART.md](../QUICKSTART.md) - Self-hosted deployment modes compared
- [INSTALLATION.md](INSTALLATION.md) - Docker and local PostgreSQL setup
- [STATIC_DEPLOYMENT.md](STATIC_DEPLOYMENT.md) - Browse-only static hosting
- [INCREMENTAL_UPDATES.md](INCREMENTAL_UPDATES.md) - Monthly dump updates
- [Floo MCP guide](https://getfloo.com/docs/guides/mcp) - Connecting your
  agent to Floo

---

**Last Updated**: 2026-12-11
