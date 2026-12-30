<div align="center">

# 🎵 GapMusic

### A Telegram music bot + Mini App player with a growing archive of 14,000+ tracks

Search, stream, favorite and download songs — right inside Telegram, or from the web player.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-gapmusic.mohammadcore.ir-7c3aed?style=for-the-badge)](https://gapmusic.mohammadcore.ir)
[![Telegram Bot](https://img.shields.io/badge/🤖_Telegram_Bot-@spotigap__bot-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/spotigap_bot)
[![Android App](https://img.shields.io/badge/📱_Android_App-NYC_Player-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/NYCDevM/NYC-Player)

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?style=flat-square&logo=express&logoColor=white)
![Telegraf](https://img.shields.io/badge/Telegraf-4-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white)

**[فارسی](README.fa.md)** · [Live Player](https://gapmusic.mohammadcore.ir) · [Telegram Bot](https://t.me/spotigap_bot) · [NYC Player (Android)](https://github.com/NYCDevM/NYC-Player)

</div>

---

## ✨ What is GapMusic?

GapMusic is a full music platform built around Telegram:

- 🤖 **Telegram bot** — search the archive, browse newest & top songs, get a random track, manage favorites and request songs, all from chat.
- 📱 **Telegram Mini App / web player** — a glassy, mobile-first player with search, favorites, cover art and in-browser streaming.
- 🗄️ **Self-hosted archive** — 14,000+ tracks stored and served from a private server, growing every day with new releases.
- 🎧 **Companion Android app** — [NYC Player](https://github.com/NYCDevM/NYC-Player), a native player powered by the same archive.

## 🚀 Features

### Bot
- 🔎 Instant search across the whole archive (English & Persian titles)
- 🆕 Newest songs & 🏆 top songs lists with pagination
- 🎲 Random song picker
- ❤️ Personal favorites
- 📩 Song requests — ask for a track that isn't in the archive yet
- ⬇️ One-tap download of any song as an audio file
- 🛠️ Admin panel: stats, database export, song management

### Mini App / Web Player
- 🎨 Modern glass UI, designed mobile-first
- 🔍 Live search with instant results
- ▶️ In-browser streaming with range-request support (seek anywhere)
- ❤️ Favorites synced with your Telegram account
- 🖼️ Cover art for every track
- 🔐 Optional Google sign-in for the web version

### Backend
- ⚡ Single Node.js service: Express API + Telegraf bot in one process
- 🗄️ SQLite song database with a JSON mirror for portability
- 🔁 Streaming proxy with HTTP range support
- 🐳 Docker-ready, deployable anywhere Node 18+ runs

## 🏗️ Architecture

```
┌─────────────────┐      ┌──────────────────────────────┐
│  Telegram Bot   │◄────►│                              │
│  (@spotigap_bot)│      │   Node.js service (index.js) │
└─────────────────┘      │   • Express REST API         │
┌─────────────────┐      │   • Telegraf bot             │
│  Mini App / Web │◄────►│   • Streaming proxy          │
│  Player         │      │                              │
└─────────────────┘      └──────────────┬───────────────┘
┌─────────────────┐                     │
│  NYC Player     │◄────────────────────┤
│  (Android)      │                     ▼
└─────────────────┘            ┌─────────────────┐
                               │  SQLite archive │
                               │  14,000+ tracks │
                               └─────────────────┘
```

## 📡 API Overview

| Endpoint | Description |
|---|---|
| `GET /api/songs` | List / search songs |
| `GET /api/random` | Random track |
| `GET /api/stream/:uid` | Stream audio (range supported) |
| `POST /api/send/:uid` | Send a song to the user's Telegram |
| `GET /api/cover` | Track cover art |
| `GET /api/favorites` | User favorites |
| `POST /api/favorite/:id` | Toggle favorite |
| `POST /api/request` | Request a missing song |
| `GET /api/config` | Public client config |

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 18+ |
| Server | Express 4 |
| Bot framework | Telegraf 4 |
| Database | SQLite (`gapmusic.db`) + JSON mirror (`songs_db.json`) |
| Frontend | Vanilla HTML/CSS/JS (no build step) |
| Deployment | Docker / any Node host |

## ⚙️ Running Locally

```bash
git clone https://github.com/NYCDevM/Site-GapMusic.git
cd Site-GapMusic
npm install
```

Create a `.env` file:

```env
BOT_TOKEN=your_telegram_bot_token
MINI_APP_URL=https://your-domain.example
PORT=8080
# Optional (web Google sign-in)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
SESSION_SECRET=
```

Then start:

```bash
npm start
```

Or with Docker:

```bash
docker build -t gapmusic .
docker run -p 8080:8080 --env-file .env gapmusic
```

> ⚠️ **Security note:** never commit real tokens or secrets. Keep them in `.env` (git-ignored) or your host's secret manager, and rotate any token that has ever been exposed.

## 📁 Project Structure

```
Site-GapMusic/
├── index.js          # Bot + API server (single entry point)
├── index.html        # Web player
├── templates/
│   └── index.html    # Mini App player served by Express
├── gapmusic.db       # SQLite song archive
├── songs_db.json     # JSON mirror of the archive
├── package.json
├── Dockerfile
└── requirements.txt  # Legacy Python prototype deps
```

## 🗺️ Roadmap

- [ ] Playlists & queue management in the Mini App
- [ ] Synced lyrics in the web player
- [ ] Artist pages with full discographies
- [ ] Public API keys for third-party clients

## 👤 Author

Built by **[Mohammad](https://github.com/NYCDevM)** — Computer Engineering student & Telegram bot developer.

- 🌐 Live player: [gapmusic.mohammadcore.ir](https://gapmusic.mohammadcore.ir)
- 🤖 Bot: [@spotigap_bot](https://t.me/spotigap_bot)
- 📱 Android app: [NYC Player](https://github.com/NYCDevM/NYC-Player)

---

<div align="center">

**GapMusic** — your music archive, inside Telegram 🎧

</div>
