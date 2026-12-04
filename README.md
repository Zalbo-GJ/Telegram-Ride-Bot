<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="Telegram Ride Bot: A ride-hailing service that runs inside Telegram." width="100%">
</picture>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram">
</p>

<table>
  <tr>
    <td width="50%" valign="top">🔐&nbsp; <code>/start</code> registers a user step by step: name, phone and role (passenger or driver)</td>
    <td width="50%" valign="top">👤&nbsp; <code>/edit_profile</code> updates your details</td>
  </tr>
  <tr>
    <td width="50%" valign="top">📍&nbsp; <code>/request_ride</code> asks for a pickup location and destination</td>
    <td width="50%" valign="top">🚗&nbsp; <code>/accept_ride</code> lets drivers pick up an open request with inline buttons</td>
  </tr>
  <tr>
    <td width="50%" valign="top">⭐&nbsp; Ratings and reviews after each trip</td>
    <td width="50%" valign="top">🕘&nbsp; <code>/view_ride_history</code> lists past trips</td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  P([Passenger]) --> T[Telegram]
  D([Driver]) --> T
  T -->|webhook| W[aiohttp server]
  W --> B[aiogram 3 router<br/>FSM states]
  B --> J[(JSON files)]
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

```bash
git clone https://github.com/Zalbo-GJ/Telegram-Ride-Bot.git
cd Telegram-Ride-Bot
pip install aiogram aiohttp
```

Get a bot token from [@BotFather](https://t.me/BotFather), then copy `.env.example` to `.env` and set `TOKEN` and `BASE_WEBHOOK_URL` (export them before running). The webhook URL must be public HTTPS; for local testing you can use a tunnel such as ngrok.

```bash
python main.py
```

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| Language | Python (asyncio) |
| Bot framework | aiogram 3 with FSM states |
| Server | aiohttp webhook |
| Storage | JSON files |

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
