<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/buswatch-logo-dark.svg">
  <img src="logo/buswatch-logo.svg" alt="BusWatch logo" width="360">
</picture>

# BusWatch

**A Telegram bot that watches bus seat availability between Phnom Penh and Siem Reap and messages you when seats drop to 7 or fewer.**

[![CI](https://github.com/MiraLabKH/buswatch/actions/workflows/ci.yml/badge.svg)](https://github.com/MiraLabKH/buswatch/actions/workflows/ci.yml)

[Install](#install) · [Quick start](#quick-start) · [Bot commands](#bot-commands) · [Development](#development)

</div>

## What it is

BusWatch is a Telegram bot for travellers on the Phnom Penh to Siem Reap route. You choose a date, direction and bus company; BusWatch checks seat counts every 15 minutes and sends one Telegram message when a departure has 7 or fewer seats left, including sold out. You no longer need to refresh the booking pages.

- **Watches the trips you choose:** both directions, any date, one company or all of them. Run `/watch` again to add another watch to the same chat.
- **Alerts when seats get low:** first alert at 7 or fewer seats, then a repeat every 6 hours while seats stay low. Each poll sends one message per chat, grouped by company.
- **Looks up seats on demand:** `/check` shows route, date, departure and arrival times, bus type, seats and price for a chosen departure.
- **Speaks English and Khmer:** each chat chooses its language with `/language`.
- **Keeps a seat history:** every poll is stored in SQLite alongside users and watches.
- **Local users page:** a read-only table of users and their watches at `http://127.0.0.1:8080`.

## Install

BusWatch requires Python 3.12+ and [uv](https://docs.astral.sh/uv/). The project uses `uv.lock` and `pyproject.toml`.

Install uv on macOS or Linux:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

On Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Other platforms: see the [uv installation docs](https://docs.astral.sh/uv/getting-started/installation/).

Then clone the repo and install the dependencies:

```sh
git clone https://github.com/MiraLabKH/buswatch
cd buswatch
uv sync
```

## Quick start

1. Create a bot with [@BotFather](https://t.me/BotFather) and copy its token.
2. Create your `.env` file and set the token:

   ```sh
   cp .env.example .env
   # edit .env and set BOT_TOKEN
   ```

3. Start BusWatch:

   ```sh
   uv run python -m buswatch
   ```

This starts the Telegram bot (long polling), the watcher loop, and the local users page at `http://127.0.0.1:8080`. Send `/start` to your bot on Telegram to begin.

## Bot commands

| Command | What it does |
|---|---|
| `/start` | Greeting from the bot |
| `/info` | List the available commands |
| `/watch [dd-mm-yy]` | Watch a date, direction and company (or all companies) for low seats. Run it again to add another watch. |
| `/check [dd-mm-yy]` | Live seat lookup: date, direction, company, vehicle type, then departure time |
| `/unwatch` | Stop a watch. If the chat has more than one watch, the bot lists them to pick from. |
| `/language` | Switch between English and Khmer |

Dates use the format `dd-mm-yy`, for example `20-10-26`.

## Configuration

`.env` variables:

| Variable | Default | Description |
|---|---|---|
| `BOT_TOKEN` | required | Telegram bot token from [@BotFather](https://t.me/BotFather) |
| `DB_PATH` | `data/buswatch.db` | SQLite database file for users, watches and seat history |
| `WEB_PORT` | `8080` | Port for the local users page, bound to `127.0.0.1` only |

To open the users page from another machine, use an SSH tunnel: `ssh -L 8080:127.0.0.1:8080 <server>`.

## Data sources

| Company | Method |
|---|---|
| Larryta | JSON API with a CSRF handshake |
| Saly VIP | JSON API |
| CamboLink21 | HTML page from BookMeBus |

## Development

```sh
uv run pytest          # tests
uv run ruff check      # lint
uv run ty check        # type check
```

Parser tests that read HAR captures in `captures/` are skipped when those files are absent (captures are gitignored). CI runs `ruff check`, `ty check` and `pytest` on pushes to `main`.
