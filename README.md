# PI-TELEGRAM-BOT

Guide for Telegram bots on a Raspberry Pi. English PDF, two example bots, systemd autostart, recovery and backups. CC0.

Version 1.2.0 · Raspberry Pi OS · CC0-1.0 · active

## Download

https://github.com/eVersor-HN/PI-TELEGRAM-BOT/releases/latest/download/PI-TELEGRAM-BOT-1.2.0.pdf

1. Download the PDF.
2. Clone the repository or copy the files from `examples/` to the Raspberry Pi.

## Verify

```
PI-TELEGRAM-BOT-1.2.0.pdf
189b651a9160387347513e4b4c78e46df1b2f544eba6c999d7efb2976d6e89fa
```

```
Windows: Get-FileHash .\PI-TELEGRAM-BOT-1.2.0.pdf -Algorithm SHA256
Linux:   sha256sum PI-TELEGRAM-BOT-1.2.0.pdf
macOS:   shasum -a 256 PI-TELEGRAM-BOT-1.2.0.pdf
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

## Features

### Guide
- Bot creation with BotFather.
- SSH access from Windows with PuTTY.
- Raspberry Pi OS preparation and Python virtual environment.
- systemd autostart after reboot and power loss, restart after crash.
- Logs, recovery, backup and restore.
- Code changes by copy and paste with backup and syntax check.
- Optional local AI models with Ollama, with sizing for Raspberry Pi 3, 4 and 5.
- FAQ with 36 entries.

### Examples
- `basic_echo_bot.py`: replies with the received text.
- `instant_notes_bot.py`: stores every text message in SQLite; commands /start, /status, /last, /files, /help.
- `install_minimal_pi_bot.sh`: installs packages, virtual environment and python-telegram-bot 22.8 into `~/telegram-bot`.
- `telegram-bot.service`: systemd unit with restart after 10 s.
- `safe_patch_example.sh`: stops the service, backs up `bot.py`, writes the new version, checks syntax, restarts.
- `ollama_optional_smoke_test.sh`: installs Ollama and runs small models.

## Requirements

- Raspberry Pi 3, 4 or 5 with Raspberry Pi OS.
- Network connection and a Telegram account for BotFather.
- Python 3 with venv.
- For local AI models: Raspberry Pi 4 with 4 GB RAM or more; Raspberry Pi 5 with 8 GB recommended. See the hardware table in the guide.

## Privacy

- Network: the bots connect to the Telegram Bot API (api.telegram.org). Messages pass through Telegram's servers.
- Storage: `instant_notes_bot.py` stores messages in `bot.db` next to the script. The bot token is stored in `.env`.
- Never publish bot tokens, `.env` files, databases, chat IDs, SSH keys, logs or backups.

## Limitations

- Guide in English only.
- The example bots answer every user who writes to them; no access control.
- Tested paths assume user `pi` and `/home/pi/telegram-bot`; other users need edited paths in `telegram-bot.service`.
- Model names in the Ollama example change over time; check current tags on ollama.com.

## Build

The PDF is printed from `docs/raspberry_pi_telegram_bot_guide_en_v1_2.html` in a browser (A4, margins from the file's `@page` rule).

## License

CC0-1.0 (public domain dedication). See LICENSE. Third-party components: THIRD_PARTY_NOTICES.md.

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
