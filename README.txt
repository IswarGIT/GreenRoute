# GreenRoute mobile app (PWA)

## Run locally
A Progressive Web App must be served from `https://` or `localhost`; opening `index.html` directly as a file will not enable installation/offline caching.

For a quick local test:
1. Install Python 3.
2. Open a terminal in this folder.
3. Run: `python -m http.server 8000`
4. Open `http://localhost:8000` in Chrome.

## Install on Android
1. Host the contents of this folder on an HTTPS website (for example, a static web host).
2. Open that HTTPS address in Chrome on Android.
3. Tap **Install app** if it appears, or Chrome menu -> **Install app** / **Add to Home screen**.

## Important limitations
This is a PWA wrapper around the existing GreenRoute prototype. Farmer accounts, admin login, orders, and delivery tokens still use browser localStorage. Data is not synchronized between phones or users, and the demo admin credentials remain in the client-side code. Before using it for real orders, connect a secure backend/database and server-side role-based authentication. Offline mode caches the app interface; it does not synchronize offline orders.
