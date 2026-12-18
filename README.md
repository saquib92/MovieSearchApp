# Flutflix – Movie Discovery App

A Flutter movie-discovery application that consumes The Movie Database (TMDB) API and presents upcoming, popular and top-rated movies.

## Features in the current source

- Browse upcoming movies.
- Browse popular and top-rated movies.
- Search the movie catalogue.
- Open a movie details screen with poster, release date and rating.
- Display movie posters with cached network images.
- GetX for reactive state management and navigation.

## Tech stack

- Flutter and Dart
- GetX
- TMDB REST API
- `http`
- `flutter_dotenv`
- `cached_network_image`
- `carousel_slider`

## Configure the TMDB API key

The app reads `API_KEY` from a local `.env` file.

1. Create an API key in your TMDB account.
2. Copy `.env.example` to a file named `.env` in the project root.
3. Replace the placeholder with your own key:

```dotenv
API_KEY=your_tmdb_api_key
```

4. Run `flutter pub get`, then `flutter run`.

Do not commit your real `.env` file. It is excluded by `.gitignore`. The repository includes only a placeholder template.

**Important:** The current Flutter client reads the TMDB key and sends it in API requests from the app. A key embedded in a client application can be extracted from a distributed build; `.env` is configuration convenience, not secure secret storage. For a production app, use a backend proxy or another supported server-side approach and restrict/rotate keys as appropriate.

## Run locally

```bash
flutter pub get
flutter run
```

The project was previously documented as using Flutter 3.24.3; confirm compatibility with your installed Flutter/Dart SDK before running.

## Project structure

```text
lib/
  api/        TMDB API constants and HTTP services
  controller/ GetX movie controller
  models/     Movie response model
  routes/     App navigation
  screens/    Home and movie details screens
  widgets/    Search UI
assets/       App image assets
```

## Current status and improvement opportunities

This README describes the source structure; it does not claim a fresh build or automated test run. Useful next steps include adding API error/retry handling, URL-encoding search queries, handling empty API-key configuration explicitly, and adding tests for response parsing and controller state.
