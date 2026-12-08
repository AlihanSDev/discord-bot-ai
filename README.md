# Discord AI Bot

A Discord bot that generates images and text through the Hugging Face Inference API. It provides slash commands, a credit system, per-user rate limiting, and a Docker-based deployment stack with PostgreSQL, Redis and optional monitoring.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![discord.py](https://img.shields.io/badge/discord.py-2.3%2B-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Inference-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/inference-api)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.108%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)

---

## Demo

[![Discord bot demo](video/demo-preview.gif)](video/discord-bot-demo.mp4)

An animated preview of the bot inside a Discord server. The full recording with audio is available at [`video/discord-bot-demo.mp4`](video/discord-bot-demo.mp4).

---

## Features

- Image generation through three Hugging Face models: SDXL Emoji, SDXL Turbo and Flux Super-Realism.
- Text generation with Mistral-7B-Instruct over the Hugging Face OpenAI-compatible router.
- Slash commands plus a legacy `!` prefix command.
- Credit system with per-command costs and admin grants.
- Distributed rate limiting backed by Redis, with an in-memory fallback when Redis is unavailable.
- PostgreSQL persistence for users, credits, usage logs and admin audit records.
- Structured JSON logging, Sentry error tracking and Prometheus metrics.
- A FastAPI application that defines health, readiness and metrics routes.
- Multi-stage Dockerfile, development and production Compose files, a Makefile and a deploy script.

---

## Commands

### Slash commands

| Command | Description | Options |
| --- | --- | --- |
| `/generate` | Generate an image | `prompt`, `model` (`sdxl`, `pony`, `hidream`) |
| `/ask` | Ask the model a question | `question` |
| `/balance` | Show your credit balance | none |
| `/admin` | Admin actions: `addcredits`, `ban`, `unban` | `action`, `user_id`, `amount` |

`/admin` requires the caller to be listed in `ADMIN_DISCORD_IDS`.

### Prefix commands

| Command | Description |
| --- | --- |
| `!balance` | Show your credit balance |

---

## Models

| Key | Provider | Model | Cost (credits) |
| --- | --- | --- | --- |
| `sdxl` | fal-ai | `fofr/sdxl-emoji` | 3 |
| `pony` | replicate | `stabilityai/sdxl-turbo` | 2 |
| `hidream` | fal-ai | `strangerzonehf/Flux-Super-Realism-LoRA` | 5 |

Text generation uses `mistralai/Mistral-7B-Instruct-v0.2` through `https://router.huggingface.co/v1` and costs 1 credit.

---

## Tech stack

- Python 3.10 or newer
- discord.py 2.3+
- FastAPI and uvicorn
- SQLAlchemy 2 (async) with asyncpg and PostgreSQL
- redis-py (asyncio)
- Hugging Face Inference API and the OpenAI Python SDK
- Prometheus client, Sentry SDK and structlog
- Docker, Docker Compose and Nginx

---

## Getting started

### Prerequisites

- Python 3.10 or newer
- PostgreSQL 16 and Redis 7 (or run the Docker stack)
- A Discord bot token from the [Developer Portal](https://discord.com/developers/applications)
- A [Hugging Face token](https://huggingface.co/settings/tokens) with Inference API access

### Run locally

1. Clone the repository:

```bash
git clone https://github.com/AlihanSDev/discord-bot-ai.git
cd discord-bot-ai
```

2. Create a virtual environment and install the dependencies:

```bash
python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate

pip install -r requirements.txt
```

3. Create the environment file:

```bash
cp .env.example .env
```

Set at least the following values in `.env`:

```env
DISCORD_TOKEN=your_discord_bot_token
HF_TOKEN=your_huggingface_token
DATABASE_URL=postgresql+asyncpg://bot_user:password@localhost:5432/discord_bot
REDIS_URL=redis://localhost:6379/0
```

4. Configure the Discord application:

- Enable **Message Content Intent** (required for prefix commands).
- Invite the bot with the `bot` scope and the permissions `Send Messages`, `Embed Links`, `Attach Files` and `Read Message History`.

5. Start the bot:

```bash
python main.py
```

### Run with Docker

```bash
cp .env.example .env.docker
# edit .env.docker with your tokens and passwords

docker compose up -d
docker compose logs -f bot
```

The same workflow is available through the Makefile:

```bash
make up        # start all services
make logs      # follow bot logs
make ps        # container status
make health    # query the health endpoint
make down      # stop all services
```

---

## Configuration

Settings are read from environment variables (see `Settings` in `main.py`).

| Variable | Default | Description |
| --- | --- | --- |
| `DISCORD_TOKEN` | required | Discord bot token |
| `HF_TOKEN` | required | Hugging Face API token |
| `DATABASE_URL` | local PostgreSQL | SQLAlchemy async connection URL |
| `REDIS_URL` | local Redis | Redis connection URL |
| `LOG_LEVEL` | `INFO` | Log level (`DEBUG` for verbose output) |
| `ENVIRONMENT` | `production` | When `production`, Sentry is initialised |
| `APP_PORT` | `8080` | Port used by the FastAPI application |
| `RATE_LIMIT_GENERATE` | `3` | Image requests per user per minute |
| `RATE_LIMIT_ASK` | `5` | Question requests per user per minute |
| `DEFAULT_CREDITS` | `5` | Credits granted to new users |
| `COST_TEXT` | `1` | Credits per text request |
| `COST_IMAGE_SDXL` | `3` | Credits per SDXL image |
| `COST_IMAGE_PONY` | `2` | Credits per Pony image |
| `COST_IMAGE_HIDREAM` | `5` | Credits per HiDream image |
| `ADMIN_DISCORD_IDS` | empty | Comma-separated Discord IDs with admin access |
| `SENTRY_DSN` | empty | Sentry DSN |
| `STRIPE_SECRET_KEY` | empty | Optional Stripe integration |
| `STRIPE_WEBHOOK_SECRET` | empty | Optional Stripe webhook secret |

Docker Compose additionally reads `POSTGRES_PASSWORD` and `REDIS_PASSWORD`.

---

## HTTP routes

The FastAPI application (`main.py`) defines the following routes on `APP_PORT`:

| Route | Description |
| --- | --- |
| `GET /health` | Health status, including database, Redis and Discord checks (`200` healthy, `503` degraded) |
| `GET /ready` | Readiness probe |
| `GET /metrics` | Prometheus metrics |

---

## Project structure

```
discord-bot-ai/
├── main.py                  # Bot, commands, models, database, metrics
├── requirements.txt         # Python dependencies
├── Dockerfile               # Multi-stage image (builder, production, development)
├── docker-compose.yml       # bot + PostgreSQL + Redis
├── docker-compose.prod.yml  # monitoring and Nginx overrides
├── init.sql                 # Initial PostgreSQL schema
├── postgresql.conf          # PostgreSQL configuration
├── nginx/nginx.conf         # Reverse proxy and TLS
├── deploy/                  # systemd, supervisor and logrotate units
├── Makefile                 # Common Docker and development tasks
├── deploy.sh                # Production helper (setup, restart, backup, status)
├── test.py                  # Environment, database and Redis checks
└── video/                   # Demo video and preview
```

---

## Development

```bash
make test        # pytest inside the bot container
make lint        # black --check and ruff
make format      # black and ruff --fix
python test.py   # environment, database and Redis checks
```

To add an image model, extend the `IMAGE_MODELS` dictionary in `main.py`:

```python
IMAGE_MODELS = {
    "new_model": {
        "provider": "fal-ai",  # or "replicate", "together-ai", ...
        "model": "organization/model-id",
        "description": "Human-readable name",
    }
}
```

The model will appear in the `/generate` choices automatically.

---

## Notes and limitations

- Free Hugging Face tokens have inference quotas and rate limits. Monitor usage in your Hugging Face account.
- Image generation typically takes a few seconds and depends on provider load.
- The credit and rate-limit features require PostgreSQL and Redis. Without Redis, rate limiting falls back to allowing requests.
- No license file is included in this repository yet.

---

## Credits

- [discord.py](https://github.com/Rapptz/discord.py) - Discord API wrapper
- [huggingface_hub](https://github.com/huggingface/huggingface_hub) - Inference client
- [OpenAI Python SDK](https://github.com/openai/openai-python) - Hugging Face router compatibility
- [SQLAlchemy](https://www.sqlalchemy.org/) and [FastAPI](https://fastapi.tiangolo.com/) - persistence and HTTP layer
