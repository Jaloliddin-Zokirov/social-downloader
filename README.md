# Social Downloader Bot

A Telegram bot that downloads media from social networks and sends it back to the user. Built with aiogram 3 and Django, with FFmpeg for media processing.

## Features

- Send a link, get the media back right in Telegram
- YouTube links (including Shorts) are recognised and processed
- Django admin and database for bot data
- Ready to run in Docker

## Tech stack

Python · aiogram 3 · Django · Django REST Framework · FFmpeg · Docker · nginx

## Configuration

Create a `.env` file in the project root:

```env
BOT_TOKEN=your-telegram-bot-token
SECRET_KEY=your-django-secret-key
```

## Running

**With Docker**

```bash
docker build -t social-downloader .
docker run --env-file .env social-downloader
```

**Locally** (Python 3.12, FFmpeg installed)

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py bot
```

---

Made by [Jaloliddin Zokirov](https://jzzdev.uz)
