# 🌦️ Telegram Weather Bot

A simple **Telegram bot** that provides real-time weather updates for **Kanpur**.
Built using **Python** (or n8n, if that’s your setup) and integrated with Telegram’s Bot API, this bot allows users to quickly check the latest weather conditions.

## 📌 Features

* 🌤️ Get **real-time weather updates**
* 📍 Currently supports **Kanpur region**
* ▶️ **/start** and **/stop** commands to control updates
* ⚡ Lightweight and easy to deploy

## 🚀 How It Works

1. User sends `/start` to begin receiving updates.
2. The bot fetches **current weather data**.
3. Sends updates directly to the user’s Telegram chat.
4. `/stop` command unsubscribes the user.

## 🛠️ Tech Stack

* [Telegram Bot API](https://core.telegram.org/bots/api)
* Weather API (e.g., [OpenWeatherMap](https://openweathermap.org/api))
* Python / n8n automation

## ⚙️ Setup Instructions

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/telegram-weather-bot.git
   cd telegram-weather-bot
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file with your API keys:

   ```env
   TELEGRAM_TOKEN=your_telegram_bot_token
   WEATHER_API_KEY=your_weather_api_key
   ```

4. Run the bot:

   ```bash
   python bot.py
   ```

## ✅ Future Improvements

* Expand to support multiple cities 🌍
* Add daily/weekly forecast 📅
* Provide severe weather alerts ⚠️

## 👨‍💻 Author

Developed by **[Naman Gupta](https://github.com/your-username)**

👉 Try it here: [@Mausamchild1\_bot](https://t.me/Mausamchild1_bot)
