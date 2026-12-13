# AI Weather Assistant

[Open the Streamlit app](https://saman-karimi-chatbot-ai-use-case-iu.streamlit.app/) · [Read the Python code](app.py)

Try **“What’s the weather in Berlin?”** or just **“Berlin”**. Choose **Current weather** or **5-day forecast** in the app. The text tells the app where to look; the selector determines whether it requests current conditions or a forecast.

I built this for the AI Use Case course at IU International University of Applied Sciences. I wanted people to be able to type a question without having to enter a city in a specific format.

## How it reads a question

The app uses spaCy’s pretrained `en_core_web_md` model. It takes the first place tagged as a geopolitical entity (`GPE`). If the model doesn’t find one, the app tries the entire input as a place name when it’s three words or fewer. That helps with short entries, but it can also send a phrase that isn’t a city to OpenWeatherMap.

Streamlit loads the language model once and caches weather responses for ten minutes. For the forecast, the app takes the first available reading at 12:00 or 15:00 for each of up to five dates. Each card shows a snapshot, not a daily average or a high and low.

## Run locally

Use Python 3.11 and an active OpenWeatherMap API key. The hosted app may take a moment to wake up after a period of inactivity.

```bash
git clone https://github.com/samankarimi97/weather-chatbot.git
cd weather-chatbot
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux.

```bash
python -m pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` in the project directory and add:

```toml
openweather_key = "your_api_key"
```

Keep this file out of Git. Start the app with:

```bash
streamlit run app.py
```

There’s no automated test suite yet. To check the setup, try the same city in both modes. If a full question fails, try the city name alone to narrow down whether the problem is in location detection or the weather request.
