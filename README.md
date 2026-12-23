# Telegram Bot

A Telegram bot built with **aiogram** that presents a pizza-shop menu through reply keyboards, loads featured products from a local SQLite database, and collects survey answers through a multi-step conversation. The project also includes APScheduler-based reminder jobs and a small set of helper handlers for user info and images.

## Features

- **Shop menu with reply keyboards.** `/start` shows category buttons. Choosing the pizza category opens a menu of pizza types. The hits button loads products from SQLite and sends each item as a photo with its name and price. The address handler replies with a short address message.
- **SQLite product catalog.** The `products` table stores product name, price, and image path. The committed `db.sqlite` file already contains two sample pizzas with photos from the `images/` folder.
- **Multi-step survey (FSM).** `/surv` starts a finite-state survey that asks for name, age, gender, Instagram, and who the user is interested in. Age is accepted only as digits in the range 6–200. Completed answers are written to the `survey` table.
- **Scheduled reminders.** `/rem` adds an APScheduler interval job that sends a reminder message to the user every 11 seconds. The scheduler is started when the bot launches.
- **SQLite schema setup.** On startup the bot creates the `survey` and `products` tables if they do not already exist.
- **Additional handler modules.** The repository also contains handlers that return the user's Telegram ID and username, send a random image from `images/`, list a short command help text, and inspect chat/member details.

The bot interface (buttons and replies) is in Russian.

## Commands and menu actions

| Trigger | Behavior |
| --- | --- |
| `/start` | Shows the category reply keyboard |
| Pizza category button | Shows the pizza menu keyboard |
| Hits button | Sends weekly hit products from SQLite with photos |
| Address reply | Sends a short address message |
| `/surv` | Starts the survey conversation |
| `/rem` | Starts a repeating reminder job for the current user |

## Tech stack

| Technology | Role |
| --- | --- |
| Python 3 | Application language |
| [aiogram](https://docs.aiogram.dev/) 2.25.1 | Telegram Bot API framework, including FSM and reply keyboards |
| SQLite (`sqlite3`) | Local storage for survey responses and products |
| APScheduler (`AsyncIOScheduler`) | Interval reminder jobs |
| python-dotenv | Loads `BOT_TOKEN` from a `.env` file |

Pinned packages are listed in `requrements.txt`. APScheduler is imported by the application (`config.py`, `scheduler/reminder.py`) and is required to run the bot.

## Project structure

```text
.
├── main.py                 # Entry point: tables, scheduler, handler registration, polling
├── config.py               # Bot, dispatcher, FSM memory storage, scheduler, token loading
├── requrements.txt         # Python dependencies
├── db.sqlite               # SQLite database
├── db/
│   └── base.py             # Table creation and product/survey queries
├── handlers/
│   ├── shop.py             # Category menu, pizza menu, hits, address
│   ├── survey_fsm.py       # Survey states and answer collection
│   ├── info.py             # User info and help text
│   ├── images.py           # Random image sender
│   └── admin.py            # Chat and member inspection helper
├── scheduler/
│   └── reminder.py         # Reminder job registration and message sending
└── images/                 # Product photos and extra image assets
```

## Local setup and run

1. Clone the repository and open the project directory.

2. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requrements.txt
pip install apscheduler
```

4. Create a `.env` file in the project root and add your Telegram bot token from [@BotFather](https://t.me/BotFather). Do not commit this file or share the token.

```env
BOT_TOKEN=your_telegram_bot_token_here
```

5. Start the bot from the project root so image paths resolve correctly:

```bash
python main.py
```

6. Open the bot in Telegram and send `/start`.

SQLite is included with Python. The database file `db.sqlite` is created or reused in the project root.
