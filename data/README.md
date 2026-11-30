# Project data

The notebook uses these files in `data/`:

- `Sign-In Data Cleaned.xlsx`: sign-ins with timestamps and visit reasons. A visit counts once when either reason field contains the word "snacks".
- `open-meteo-38.07N78.49W174m.csv`: local Open-Meteo weather for 38.066784 N, -78.492615 W, from January 16, 2018 through September 1, 2026.

Weather is aggregated to daily mean temperature (F), total precipitation (inches), and maximum snow depth (feet). Previous-day weather is used to avoid using the prediction day's actual weather. Historical reanalysis may have publication delays, so this is an approximation of information available at prediction time.

Dates without sign-ins remain unknown rather than zero. Modeling uses recorded dates with weather coverage and excludes the first and last sign-in dates as potentially partial. An operating calendar would improve these assumptions.

Source: https://open-meteo.com/en/docs/historical-weather-api

Do not commit private or restricted sign-in data without permission.
