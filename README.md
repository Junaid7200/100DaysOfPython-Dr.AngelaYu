# 100 Days of Python (Dr. Angela Yu)

My code from Dr. Angela Yu's 100 Days of Code: The Complete Python Pro Bootcamp, Days 1 to 39, written in 2024. It goes day by day from Python basics and console games to Turtle and Tkinter apps, file handling and Pandas, and then API automations. `INTERMEDIATE+` also holds some charts and a small React timeline I made for traffic sign recognition (TSR) research, outside the course.

## What is inside

| Folder | Days | What it covers |
| --- | --- | --- |
| `BEGINNER/` | 1 to 14 | Variables, conditions, loops, functions, lists and dictionaries, with console projects up to the Higher Lower game; Hangman helpers and Reeborg's World maze and hurdle exercises. |
| `INTERMEDIATE/` | 15 to 31 | OOP and Turtle graphics (Snake, Pong, Turtle Crossing), file handling and mail merge, CSV and Pandas work (weather data, squirrel census, US states game), NATO alphabet converter, and Tkinter apps: Pomodoro timer, password manager with JSON, and the flash card capstone. |
| `INTERMEDIATE+/` | 32 to 39 | Email automation with `smtplib` (birthday wishes, motivational quotes), ISS overhead notifier, a modular GUI quiz app (`Day34/`), rain alert with OpenWeatherMap and Twilio, stock news alert with Alpha Vantage and NewsAPI, habit tracking with Pixela, workout logging with Nutritionix and Sheety, and the flight deals capstone (`Day39/flight-deals-starter/`). |
| `INTERMEDIATE+/tsr-timeline/` | Extra | A Create React App project that renders a TSR development timeline with `lucide-react`, next to TSR charts and an interactive dataset distribution page. |

## Highlights

- `INTERMEDIATE/Day23.py`: Turtle Crossing game
- `INTERMEDIATE/Day28.py`: Pomodoro timer (Tkinter)
- `INTERMEDIATE/Day29.py`: password manager with JSON storage
- `INTERMEDIATE/Day31.py`: flash card app that remembers progress
- `INTERMEDIATE+/Day38.py`: workout logging with Nutritionix and Sheety
- `INTERMEDIATE+/Day39/flight-deals-starter/`: multi-file flight deals finder

## Tech

Python, Turtle, Tkinter, Pandas, Requests, smtplib, REST APIs (OpenWeatherMap, Twilio, Alpha Vantage, NewsAPI, Pixela, Nutritionix, Sheety), React.

## How to run

Most Python files are standalone scripts. Run them from the repository root, or from their own folder when they load local images or CSV files:

```bash
python INTERMEDIATE/Day31.py
```

The API and email projects need your own API keys and email credentials. `Day38.py` reads its keys from environment variables.

TSR timeline app:

```bash
cd "INTERMEDIATE+/tsr-timeline"
npm install
npm start
```
