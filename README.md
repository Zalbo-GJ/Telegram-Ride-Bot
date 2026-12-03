<div align="center">

# Telegram Ride Bot

**A ride-hailing service that runs inside Telegram.**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram">

</div>

<br>

<p align="center"><img src="docs/banner.png" alt="Banner listing the bot commands" width="900"></p>

## About

Passengers and drivers register with the bot, passengers request rides with a pickup point and destination, and drivers accept them. After the trip, users rate and review each other. Conversations are built as finite-state flows with aiogram 3, and the bot receives updates through an aiohttp webhook server.

## Features

- `/start` registers a user step by step: name, phone and role (passenger or driver)
- `/edit_profile` updates your details
- `/request_ride` asks for a pickup location and destination
- `/accept_ride` lets drivers pick up an open request with inline buttons
- Ratings and reviews after each trip
- `/view_ride_history` lists past trips

## Run it locally

```bash
git clone https://github.com/Zalbo-GJ/Telegram-Ride-Bot.git
cd Telegram-Ride-Bot
pip install aiogram aiohttp
```

Get a bot token from [@BotFather](https://t.me/BotFather), then set `TOKEN`, `BASE_WEBHOOK_URL` and `WEBHOOK_PATH` in `config.py`. The webhook URL must be public HTTPS; for local testing you can use a tunnel such as ngrok.

```bash
python main.py
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Language | Python (asyncio) |
| Bot framework | aiogram 3 with FSM states |
| Server | aiohttp webhook |
| Storage | JSON files |

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>
