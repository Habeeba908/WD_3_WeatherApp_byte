# AtmosIQ — AVIP Web Development Task 3 (Advanced)

AtmosIQ is a React weather dashboard powered by the OpenWeather Current Weather API and 5-Day / 3-Hour Forecast API. It lets users search for a city, view current weather conditions and forecast snapshots, switch temperature units, and save locations in the browser.

## Features

- Search for current weather by city name.
- Display current weather conditions and weather icons.
- Show temperature and feels-like temperature.
- Display humidity, wind speed, visibility and atmospheric pressure.
- Show five forecast snapshots derived from the 5-day / 3-hour forecast response.
- Switch between metric and imperial temperature units.
- Use browser geolocation, with the user's permission.
- Save frequently used locations in browser `localStorage`.
- Display loading and API error states.

## Technology Stack

- React
- Vite
- JavaScript
- CSS
- OpenWeather API
- Browser `localStorage`

## Prerequisites

- Node.js (LTS recommended)
- npm
- An OpenWeather API key

## Installation and Setup

### 1. Open the project

Extract the AtmosIQ ZIP and open the extracted `AtmosIQ` folder in Visual Studio Code. Make sure you can see `package.json` and `.env.example`.

### 2. Install dependencies

Open the VS Code terminal in the project folder and run:

```bash
npm install
```

### 3. Get an OpenWeather API key

Create an account or sign in at [OpenWeather](https://openweathermap.org/api), then generate or copy an API key from your account.

### 4. Create the environment file

Copy `.env.example` and name the copy `.env` in the project root. Add your key:

```env
VITE_OPENWEATHER_API_KEY=your_key_here
```

Replace `your_key_here` with your actual API key. Do not add quotation marks.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL printed in the terminal (usually `http://localhost:5173/`) in your browser.

### 6. Create a production build

```bash
npm run build
```

## OpenWeather API Sources

- [Current Weather API documentation](https://openweathermap.org/current)
- [5-Day / 3-Hour Forecast API documentation](https://openweathermap.org/forecast5)

The application uses the current-weather response for current conditions. The forecast endpoint returns a `list` array containing forecast entries at 3-hour intervals; AtmosIQ derives five forecast snapshots from that response.

## Sample Current Weather API Response

The following is a shortened example of the JSON structure returned by the OpenWeather Current Weather API. Values are illustrative and will differ from live API results.

```json
{
  "coord": {
    "lon": 77.59,
    "lat": 12.97
  },
  "weather": [
    {
      "id": 800,
      "main": "Clear",
      "description": "clear sky",
      "icon": "01d"
    }
  ],
  "main": {
    "temp": 29.4,
    "feels_like": 31.1,
    "temp_min": 28.8,
    "temp_max": 30.2,
    "pressure": 1012,
    "humidity": 48
  },
  "visibility": 6000,
  "wind": {
    "speed": 3.6,
    "deg": 120
  },
  "dt": 1795766400,
  "name": "Bengaluru",
  "cod": 200
}
```

The application uses response fields including `name`, `weather[0].description`, `weather[0].icon`, `main.temp`, `main.feels_like`, `main.humidity`, `main.pressure`, `wind.speed`, `visibility`, and `dt`.

## Troubleshooting

- **API key error:** Check that `.env` exists in the project root and that `VITE_OPENWEATHER_API_KEY` contains your key.
- **Changes to `.env` are not detected:** Stop the Vite server and run `npm run dev` again.
- **City not found:** Check the spelling of the city and try again.
- **Weather data does not load:** Check your internet connection and verify that the API key is active and permitted to access the requested API.

## GitHub Repository

Suggested repository name:

`WD_3_WeatherApp_byte`

Before pushing to GitHub, confirm that `.env` is excluded by `.gitignore`. Never commit your actual API key.

## AVIP Submission Checklist

- [ ] Add your OpenWeather API key to a local `.env` file.
- [ ] Test searches for valid cities.
- [ ] Test an invalid city name and confirm that an error state appears.
- [ ] Check current weather details and forecast snapshots.
- [ ] Test metric / imperial unit switching.
- [ ] Test saved locations.
- [ ] Test browser geolocation, if permission and device location are available.
- [ ] Capture screenshots of the dashboard and forecast.
- [ ] Push the source code to a public GitHub repository without the `.env` file.
- [ ] Deploy the project and add the actual live demo URL to the repository and AVIP submission.

## Limitations and Security

This is a frontend internship project. An API key used by browser code can be viewed by users. Restrict the key in the OpenWeather account where supported, and never commit `.env` to GitHub. For a production application, API requests should be made through a backend proxy.

This implementation does not include air-quality data or severe-weather alerts.
