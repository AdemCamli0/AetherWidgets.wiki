# 🌤️ Weather

Current conditions and forecasts from [Open-Meteo](https://open-meteo.com), with city search and automatic location.

![Weather](images/weather.png)

## Features

- **Current conditions** — temperature and weather description right now.
- **7-day forecast** — daily highs/lows and conditions for the week.
- **24-hour hourly outlook** — the next 24 hours of temperature and conditions, one point every 2 hours (12 points) in a compact two-row grid.
- **City search** — fuzzy matching to find and switch cities.
- **System location** — uses your location when available.

## Location fallback

The widget always has a location to show, using a guaranteed fallback chain:

1. Browser geolocation
2. IP-based geolocation (no permission needed)
3. Default city (Istanbul)

The main forecast fetch uses a 15-second timeout, so a hung network call can't leave the widget stuck loading.

---

_Back to [[Home]]_
