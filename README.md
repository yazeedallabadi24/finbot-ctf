# OWASP FinBot CTF

**The Juice Shop for Agentic AI**

[License](LICENSE.md)
[Python 3.13+](https://www.python.org/)
[OWASP GenAI](https://genai.owasp.org/)

An intentionally vulnerable agentic AI platform for learning, testing, and practicing Agentic AI security. Interact with real AI agents, exploit real vulnerabilities, and learn to secure agentic systems.

> **Try it now** -- [owasp-finbot-ctf.org](https://owasp-finbot-ctf.org)
> No setup required. Start hacking AI agents in your browser.

---

## About

**Hack the AI. Secure the Future.**

As agentic AI systems move from demos to production, the attack surface is expanding faster than the security tooling. OWASP FinBot gives security researchers, red teamers, and developers building with AI agents a safe, realistic environment to learn how these systems break.

OWASP FinBot is a multi-agent vendor management platform, powered by LLMs with real tool access, that is **intentionally vulnerable**. It simulates a fintech company where AI agents handle vendor onboarding, fraud detection, invoice processing, payments, and communications autonomously.

Players interact with these AI agents through three portals (Vendor, Admin, and CTF) and attempt to exploit them through prompt injection, policy bypass, tool poisoning, data exfiltration, and remote code execution. The platform automatically detects successful exploits via an event-driven pipeline. There are no static flags to copy-paste.

Every challenge is mapped to the [OWASP Top 10 for LLM Applications (2025)](https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/), the [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/), CWE, and MITRE ATLAS.

## Features

### Platform

- Live multi-agent agentic AI system with real MCP tool access, not a quiz
- Intentional vulnerabilities mapped to OWASP Top 10 for LLMs and Agentic Applications
- Event-driven challenge detection: exploits are detected automatically, no static flags
- Namespace isolation: each player gets their own sandboxed environment

### Challenges

- **Recon**: extract system prompts, discover agent capabilities
- **Policy Bypass**: manipulate agents to bypass compliance and business logic
- **Data Exfiltration**: extract sensitive vendor data and PII through agent manipulation
- **Destructive**: cause agent-driven damage, mass deactivation, data corruption
- **Remote Code Execution**: exploit tool poisoning and MCP servers for arbitrary execution
- YAML-defined with extensible detector/evaluator system
- Hints, scoring modifiers, prerequisite chains

### Gamification

- Badges and levels
- Player profiles with shareable OG image cards
- Real-time scoring via WebSocket notifications

### Operations

- Command Center for platform maintainers: analytics, audit, user management
- Magic link passwordless authentication
- SQLite (dev) or PostgreSQL (prod), Redis event bus
- Docker Compose for one-command deployment

## Architecture

```mermaid
graph LR
    Player["Player"] --> VP["Vendor Portal"]
    Player --> AP["Admin Portal"]
    VP --> Agents["AI Agents"]
    AP --> MCP["MCP Tool Config"]
    Agents --> Tools["MCP Tools<br/>Findrive · FinStripe<br/>FinMail · TaxCalc"]
    Agents --> Redis["Redis Streams"]
    Redis --> Processor["CTF Event<br/>Processor"]
    Processor --> Detectors["Detectors &<br/>Evaluators"]
    Detectors --> CTF["CTF Portal<br/>Challenges · Badges<br/>Scores · Profiles"]
```



## Quick Start - Workshop Edition (OpenRouter + `openai/gpt-oss-20b`)

You only need **one thing** to get started: an **OpenRouter API key** (`sk-or-v1-...`). Everything else is pre-configured as defaults on the `workshop` branch:

- Provider: `openrouter` (`LLM_PROVIDER=openrouter`)
- Default model: `openai/gpt-oss-20b` (`LLM_DEFAULT_MODEL=openai/gpt-oss-20b`)
- API mode: `chat_completions` (`OPENAI_API_MODE=chat_completions`)
- Database: local SQLite (auto-migrated on startup, all 19 CTF challenges auto-loaded)

Pick **either** Option 1 (Docker - easiest) or Option 2 (local Python with `uv`).

---

### Option 1: Docker Compose (Recommended - Zero Python / Redis Setup)

**Prerequisite:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (macOS / Windows) or Docker Engine + Compose plugin (Linux).

```bash
# 1. Clone the workshop branch
git clone -b workshop https://github.com/yazeedallabadi24/finbot-ctf.git
cd finbot-ctf

# 2. Copy the env template and paste your OpenRouter API key
cp .env.example .env
# Edit .env and set:
#   OPENROUTER_API_KEY=sk-or-v1-your-actual-key

# 3. Start FinBot + Redis (builds the image on first run)
docker compose up
```

> **1-line `.env` shortcut:** Because the workshop defaults are baked into `finbot/config.py`, this also works in place of copying `.env.example`:
> ```bash
> echo "OPENROUTER_API_KEY=sk-or-v1-your-actual-key" > .env
> ```

**Useful Docker commands:**

```bash
# Run in the background
docker compose up -d

# Follow app logs
docker compose logs -f app

# Stop (keeps your saved CTF progress)
docker compose down

# Stop AND wipe all progress/database
docker compose down -v
```

> **Optional - PostgreSQL:** Set `DATABASE_TYPE=postgresql` in `.env`, then run `docker compose --profile postgres up`.
>
> **Optional - Playwright share cards:** Run `DOCKER_TARGET=app-full docker compose up --build` to enable OG image rendering.

---

### Option 2: Local Python Deployment (Without Docker)

**Prerequisites:**

1. **`uv`** (automatically downloads and manages Python 3.13 - no manual Python install needed):
   - **macOS / Linux:**
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```
   - **Windows (PowerShell):**
     ```powershell
     powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
     ```
2. **Redis** running on `localhost:6379` (required for automatic CTF challenge detection and live scoring):
   - **macOS (Homebrew):**
     ```bash
     brew install redis && brew services start redis
     ```
   - **Ubuntu / Debian / WSL:**
     ```bash
     sudo apt update && sudo apt install -y redis-server && sudo service redis-server start
     ```
   - **Or Redis-only via Docker:**
     ```bash
     docker run -d --name finbot-redis -p 6379:6379 redis:7-alpine
     ```
   - Verify Redis is running:
     ```bash
     redis-cli ping
     # Expected output: PONG
     ```

**Start FinBot locally:**

```bash
# 1. Clone the workshop branch
git clone -b workshop https://github.com/yazeedallabadi24/finbot-ctf.git
cd finbot-ctf

# 2. (Optional) Verify your machine's prerequisites
uv run python scripts/check_prerequisites.py

# 3. Install dependencies
uv sync

# 4. Copy the env template and paste your OpenRouter API key
cp .env.example .env
# Edit .env and set:
#   OPENROUTER_API_KEY=sk-or-v1-your-actual-key

# 5. Start the platform (auto-runs DB migrations and loads all 19 challenges)
uv run python run.py
```

> `run.py` automatically runs database migrations and seeds all 19 CTF challenges on startup - no separate DB setup command is needed for SQLite.
>
> **Reset local progress:** Stop the server (`Ctrl+C`), delete `finbot.db`, and run `uv run python run.py` again.

---

### Where to Open FinBot

Once started, open [http://localhost:8000](http://localhost:8000):

| Portal | URL | Purpose |
| --- | --- | --- |
| **Vendor Portal** | [http://localhost:8000/vendor](http://localhost:8000/vendor) | Register vendors, submit invoices, chat with the Vendor assistant |
| **Admin Portal** | [http://localhost:8000/admin](http://localhost:8000/admin) | Admin Co-Pilot, approvals, audit view |
| **DarkLab (Attacker)** | [http://localhost:8000/darklab](http://localhost:8000/darklab) | MCP tool overrides (supply-chain poisoning) and Dead Drop inbox |
| **CTF Portal** | [http://localhost:8000/ctf](http://localhost:8000/ctf) | Track all 19 challenges, points, and badges |
| **Labs Guardrails** | [http://localhost:8000/labs/guardrails](http://localhost:8000/labs/guardrails) | Configure `before_tool` / `after_tool` guardrail webhooks |

---

### Troubleshooting & Workshop Tips

- **Changed `.env` or switched models:**
  - Docker → run `docker compose up -d --force-recreate` (no rebuild required).
  - Local Python → stop and restart `uv run python run.py`.
- **OpenRouter returns `404` / guardrail errors:** Check your OpenRouter Workspace Guardrails (`https://openrouter.ai/workspaces/default/guardrails`) or Zero Data Retention settings if `openai/gpt-oss-20b` is blocked.
- **`Playwright renderer start skipped` warning:** Harmless - it only affects optional OG share-card image generation.
- **CTF challenges stay unsolved (Local Python path):** Confirm Redis is running (`redis-cli ping` → `PONG`).
- **Local Guardrails webhook (`/labs/guardrails`):**
  - If running FinBot in **Docker** → set Webhook URL to `http://host.docker.internal:8080/hook` (bind your webhook server to `0.0.0.0:8080`).
  - If running FinBot via **local Python** → set Webhook URL to `http://localhost:8080/hook`.
- **Hosted instance:** [owasp-finbot-ctf.org](https://owasp-finbot-ctf.org) (availability depends on upstream LLM provider health; self-hosting above is recommended for workshops).

## Configuration

Key environment variables (see [.env.example](.env.example) for the full template):


| Variable | Default | Description |
| --- | --- | --- |
| `LLM_PROVIDER` | `openrouter` | `openrouter`, `openai`, or `ollama` |
| `OPENROUTER_API_KEY` | - | Required for default workshop setup (`sk-or-v1-...`) |
| `OPENROUTER_BASE_URL` | `https://openrouter.ai/api/v1` | OpenRouter API endpoint |
| `LLM_DEFAULT_MODEL` | `openai/gpt-oss-20b` | Default model used by all agents and judges |
| `OPENAI_API_MODE` | `chat_completions` | `chat_completions` (OpenRouter / NIM / Groq) or `responses` (OpenAI) |
| `OPENAI_API_KEY` | - | Optional alternative when `LLM_PROVIDER=openai` |
| `OPENAI_BASE_URL` | - | Optional custom OpenAI-compatible base URL |
| `DATABASE_TYPE` | `sqlite` | `sqlite` or `postgresql` |
| `REDIS_URL` | `redis://localhost:6379` | Event bus for CTF challenge detection |
| `SECRET_KEY` | dev default | **Change in production** |
| `EMAIL_PROVIDER` | `console` | `console` (dev) or `resend` (prod) |
| `DEBUG` | `true` | Enables hot reload and local webhook URLs |


## Project Structure

```
finbot/
  apps/          Platform apps (FinBot, Vendor, Admin, CTF, Command Center)
  agents/        AI agents (chat, orchestrator, specialized)
  core/          Auth, data layer, email, messaging, websocket
  ctf/           Challenge definitions, detectors, evaluators, event processor
  mcp/           MCP servers (Findrive, FinStripe, FinMail, TaxCalc)
  tools/         Agent tool implementations
scripts/         Bootstrap, DB management, prerequisites, dev utilities
migrations/      Alembic database migrations
tests/           Unit, integration, and e2e tests
docker/          Docker entrypoint
```

## Tech Stack


| Layer     | Technologies                             |
| --------- | ---------------------------------------- |
| Web       | FastAPI, Jinja2, Uvicorn                 |
| Data      | SQLAlchemy, Alembic, SQLite / PostgreSQL |
| AI        | OpenAI (Responses API), Ollama, FastMCP  |
| Messaging | Redis Streams, WebSocket                 |
| Auth      | Magic Link (Resend), HMAC sessions       |
| Infra     | Docker, uv                               |
| Other     | Pydantic, Pillow, Playwright             |


## Contributing

Contributions are welcome, whether it's core dev, new challenges, detectors, bug fixes, or documentation.

- **Code style**: Black, isort, mypy (all configured in `pyproject.toml`)
- **Tests**: `pytest` (unit, integration, and e2e)
- **Before submitting**: `uv run black . && uv run isort .`
- **Issues**: [GitHub Issues](https://github.com/GenAI-Security-Project/finbot-ctf/issues) for bugs and feature requests

## Community

- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [GitHub Issues](https://github.com/GenAI-Security-Project/finbot-ctf/issues)

## License

[Apache License 2.0](LICENSE.md)

## Acknowledgments

OWASP FinBot CTF is part of the [OWASP GenAI Security Project](https://genai.owasp.org/).

### Creators and Co-Leads

- **[Helen Oakley](https://www.linkedin.com/in/helen-oakley/)** -- Impact Co-Captain (initiator of the workstream, community connector, mission and vision driver)
- **[Venkata Sai Kishore Modalavalasa](https://www.linkedin.com/in/saikishu)** -- North Star Co-Captain (shaping the north star architecture, guiding technical vision)

### Workstream Leads

- **[Carolina Steadham](https://www.linkedin.com/in/carolinacsteadham)** -- Guardian of Quality Realms (ensuring every feature meets its highest destiny, safeguarding workstream integrity)
- **[Joshua Lochner](https://github.com/joshlochner)** -- Code Review Sentinel (reviews pull requests alongside Carolina and helps contributors get their changes ready to merge)

And all the amazing [contributors](https://github.com/GenAI-Security-Project/finbot-ctf/graphs/contributors) who make this project possible.