# Break-even Odds Calculator PWA

## Files
- `index.html` — calculator app
- `manifest.webmanifest` — installable app metadata
- `sw.js` — service worker for offline caching
- `icons/icon.svg` — app icon

## Run locally
A PWA must be served from `localhost` or a secure HTTPS origin. Opening `index.html` directly using `file://` will not enable installation or service-worker offline support.

For a quick local test, from this folder run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy
Upload the contents of this folder to a static hosting service that provides HTTPS (for example GitHub Pages, Netlify, or Vercel). Open the deployed HTTPS URL on your phone.

## Install
- Android / Chrome: open the site, then use the browser menu and choose **Install app** or **Add to Home screen**.
- iPhone / Safari: tap **Share**, then **Add to Home Screen**.

After the first successful load, the calculator's app shell is cached and the calculator can open offline.

## Updating the app
When you change the app files, change the cache version in `sw.js`, for example from `break-even-calculator-v1` to `break-even-calculator-v2`, then redeploy.
