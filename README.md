# Weather App

A simple Flutter app that shows the current weather for any city you search for. Built using the OpenWeatherMap API.

## Features

- Search weather by city name
- Shows temperature and weather condition
- Background gradient and icon change depending on the weather (clear, clouds, rain, etc.)
- Loading state and basic error handling (empty input, failed request)

## Built with

- Flutter
- [OpenWeatherMap API](https://openweathermap.org/api) for weather data
- `http` package for network requests
- `google_fonts` for typography
- `flutter_dotenv` for managing the API key

## Project structure

```
lib/
├── main.dart                  # App entry point, loads the .env file
├── model/
│   └── weather.dart           # Weather data model, parses the API response
└── screen/
    └── weather_screen.dart    # Main UI - search bar, weather card, gradient background
```

## Getting started

1. Make sure you have Flutter installed ([flutter.dev](https://flutter.dev)).
2. Clone the repo and run:
   ```
   flutter pub get
   ```
3. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
4. Create a `.env` file in the project root (same level as the `lib` folder) with:
   ```
   OPENWEATHER_API_KEY=your_api_key_here
   ```
5. Run the app:
   ```
   flutter run
   ```

## Note on the API key

The API key is loaded from a `.env` file using `flutter_dotenv`, which is excluded from version control via `.gitignore`. This keeps the key out of the public repo - anyone running the project just needs to add their own key locally as described above.
