# Asura Soul

A modern PHP 8.2 streaming website for movies, TV shows, anime, and live TV.

Asura Soul is a lightweight, framework-free platform with live TMDB metadata, configurable video providers, search and discovery, user accounts, watch history, lists, downloads, and an original admin panel.

## Highlights

- Movies, TV shows, anime, and live TV
- Daily-refreshing discovery rails and hero content
- 25 configurable streaming providers
- Fast provider health checks and automatic fallback
- Search, filters, watch history, and personal lists
- In-site download flow
- Responsive interface for desktop and mobile
- Original admin dashboard for settings and content management
- No framework and no build step

## Technology

- PHP 8.2
- MySQL/MariaDB
- JavaScript
- HTML and CSS
- TMDB metadata
- iptv-org live TV data

## Project Structure

- `index.php` — home page
- `anime.php` — anime discovery
- `watch.php` — media player and details
- `discover.php` — browse and filters
- `search.php` — search
- `download.php` — download flow
- `api/` — application API endpoints
- `admin/` — administration panel
- `assets/` — CSS and JavaScript

## Notes

This project is an independent implementation inspired by streaming website concepts. It does not include copied Atlantic assets, code, or branding. Video playback depends on third-party embed providers.

## Configuration

Copy the project configuration template, add your database and TMDB credentials, set a long random refresh key, and serve the project with a PHP 8.2-compatible web server.

```bash
php -S 0.0.0.0:8000
```
