# ZamSib Weather Forecast

A responsive weather and air-quality dashboard for the municipalities of **Zamboanga Sibugay, Philippines**. The app retrieves forecast and air-quality data from two public Open-Meteo APIs and presents the information through summary cards, a 7-day forecast, and three interactive charts.

## Features

- Municipality selector for 16 municipalities in Zamboanga Sibugay
- Current weather summary:
  - Temperature
  - Feels-like temperature
  - Relative humidity
  - Wind speed
  - Weather condition and icon
- Current air-quality summary:
  - US Air Quality Index (AQI)
  - PM2.5
  - PM10
  - AQI category and explanatory message
- Seven-day weather forecast
- Three Chart.js visualizations:
  1. Daily minimum and maximum temperature
  2. Daily expected rainfall
  3. Hourly US AQI trend for the next 24 hours
- Refresh button, loading message, and API error message
- Responsive layout for desktop and mobile screens

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) for charts
- Open-Meteo Forecast API
- Open-Meteo Air Quality API

No build step or package installation is required. Chart.js is loaded from jsDelivr CDN.

## Run locally

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.

For local development, you may also serve the folder using a local web server, such as the Live Server extension in Visual Studio Code.

An internet connection is required because the dashboard requests data from Open-Meteo and loads Chart.js from a CDN.

## Public APIs

### 1. Open-Meteo Forecast API

**Purpose:** Provides current weather conditions and the seven-day daily forecast.

Endpoint:

```text
https://api.open-meteo.com/v1/forecast
```

Example request (Ipil, Zamboanga Sibugay):

```text
https://api.open-meteo.com/v1/forecast?latitude=7.785&longitude=122.586&timezone=Asia%2FManila&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max&forecast_days=7
```

Fields used by the application:

- `current.temperature_2m`
- `current.relative_humidity_2m`
- `current.apparent_temperature`
- `current.wind_speed_10m`
- `current.weather_code`
- `daily.time`
- `daily.temperature_2m_max`
- `daily.temperature_2m_min`
- `daily.precipitation_sum`
- `daily.precipitation_probability_max`

API documentation: https://open-meteo.com/en/docs

### 2. Open-Meteo Air Quality API

**Purpose:** Provides current air-quality measurements and hourly air-quality forecast values.

Endpoint:

```text
https://air-quality-api.open-meteo.com/v1/air-quality
```

Example request (Ipil, Zamboanga Sibugay):

```text
https://air-quality-api.open-meteo.com/v1/air-quality?latitude=7.785&longitude=122.586&timezone=Asia%2FManila&current=us_aqi,pm2_5,pm10&hourly=us_aqi,pm2_5,pm10&forecast_days=2
```

Fields used by the application:

- `current.us_aqi`
- `current.pm2_5`
- `current.pm10`
- `hourly.time`
- `hourly.us_aqi`

API documentation: https://open-meteo.com/en/docs/air-quality-api

## Charts and data transformations

| Visualization | API data | Transformation | Why it is used |
|---|---|---|---|
| Temperature Forecast (line) | Forecast API: `daily.temperature_2m_max`, `daily.temperature_2m_min` | Uses daily dates as labels and plots maximum and minimum Celsius values as two datasets. | Makes it easy to compare daily temperature ranges. |
| Rainfall Forecast (bar) | Forecast API: `daily.precipitation_sum` | Uses daily dates as labels and plots each daily rainfall total in millimeters. | Makes changes in expected rainfall easy to compare by day. |
| Air Quality Trend (line) | Air Quality API: `hourly.us_aqi` and `hourly.time` | Finds the first hourly timestamp at or after the current weather timestamp, then selects up to 24 hourly AQI values. | Shows how the forecast AQI changes over the next 24 hours. |

Other transformations in the interface:

- Temperature values are rounded to whole degrees for the summary and forecast cards.
- Open-Meteo weather codes are mapped to readable condition labels and emoji icons.
- AQI values are mapped to descriptive categories and matching visual styles.
- API timestamps are formatted as local display labels using the `en-PH` locale.
- The selected municipality's latitude and longitude are used to build both API requests.

## Interactivity

- **Select municipality:** reloads both API datasets for the selected municipality.
- **Refresh:** requests the latest available data again.
- **Chart tooltips:** Chart.js displays data values when users hover over or tap chart points/bars.
- **Responsive layout:** the dashboard rearranges its cards and charts for smaller screens.
- **Loading and error feedback:** users see a loading message while requests run and an error message if an API request fails.

## Project structure

```text
ZamSib/
├── index.html
└── README.md
```

## Deployment

This is a static HTML project and can be deployed to Vercel.

1. Push the project folder to a **public GitHub repository**.
2. Sign in to Vercel and choose **Add New → Project**.
3. Import the GitHub repository.
4. Keep the framework preset as **Other**.
5. No build command is required. Set the output directory to `.` if Vercel asks for one.
6. Deploy and open the generated URL to test the dashboard.

After deployment, test the municipality selector, refresh button, charts, and mobile layout.

## Notes and limitations

- The municipality coordinates in `index.html` are approximate reference coordinates. The displayed forecast represents the API location associated with those coordinates, not a measurement station at every exact address.
- The dashboard requires an internet connection to retrieve API data and load Chart.js.
- API availability and returned values depend on the Open-Meteo services.
- This dashboard is for general information and is not a substitute for official weather warnings or health guidance. Follow official PAGASA advisories during severe weather.
- 
## Credits

- Weather data: [Open-Meteo Forecast API](https://open-meteo.com/en/docs)
- Air-quality data: [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api)
- Charts: [Chart.js](https://www.chartjs.org/)

  ## live app link
  https://zamsib.vercel.app/
