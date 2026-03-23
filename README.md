# Hello World PWA

A simple Progressive Web App that displays "Hello World!" and works on web, iPhone, and Android.

## Features

- Responsive design
- Installable as PWA
- Offline support via service worker

## Setup

1. Open `index.html` in a modern web browser.
2. To install on mobile:
   - On Android: Tap the menu button and select "Add to Home screen"
   - On iPhone: Tap the share button and select "Add to Home Screen"

## Files

- `index.html`: Main HTML page
- `manifest.json`: PWA manifest
- `service-worker.js`: Service worker for caching
- `style.css`: Basic styling
- `app.js`: JavaScript to register service worker

## Icons

Add `icon-192.png` and `icon-512.png` to the root directory for the app icons.

## Development

Serve the files using a local server (e.g., `python -m http.server` or any static server) to test PWA features properly.