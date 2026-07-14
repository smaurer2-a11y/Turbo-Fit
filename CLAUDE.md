# Turbo Fit

A single-file workout tracker web app. Everything — HTML, CSS, and JS — lives in one file: `index.html`. There is no build step, no bundler, no package.json. Edit the file directly.

`turbofit-standalone-github.html` in the repo root is an empty leftover file and can be ignored/deleted.

## Architecture

- **Frontend**: plain HTML/CSS/JS, no framework.
- **Auth**: Firebase Authentication (email/password). Users create one account and sign in with the same credentials on every device.
- **Storage/sync**: Firestore, under `users/{uid}/turbofit_data/{key}`, where `key` looks like `turbofit:push:2026-07-12`, `turbofit:bodyweight:2026-07-12`, `turbofit:diet:2026-07-12`, etc. All reads/writes go through a small `window.storage` shim (`get`/`set`/`delete`/`list`) — keep using that abstraction rather than calling Firestore directly, so the rest of the app doesn't need to know how storage is implemented.
- **Firestore reads are cached in-memory** (`firestoreCache` in the script) to avoid N+1 read patterns — `list()` populates the cache for every doc it fetches, so a follow-up `get()` for the same key is instant. If you add a new feature that reads many keys, follow the existing `list()`-then-`get()` pattern so it benefits from this cache automatically.
- **The Firebase config object is intentionally public** in the file (API key, project ID, etc.) — this is normal for Firebase web apps. Security is enforced by Firestore security rules (`request.auth.uid == userId`), not by hiding the config.
- **Deployment**: GitHub Pages, serving directly from `index.html` at the repo root on `main`. No CI/build — uploading the file *is* the deploy.

## Testing changes before shipping

There's no real Firebase project available in a dev/test environment. To test changes:
1. Serve the file locally: `python3 -m http.server 8934` from the repo directory.
2. Use Playwright (headless Chromium) and intercept the three `https://www.gstatic.com/firebasejs/...` script requests with `page.route()`, replacing them with a small fake `window.firebase` stub that backs auth/Firestore with `localStorage` (see conversation history for a working example stub). This lets you sign in, log workouts, and verify sync logic end-to-end without real credentials.
3. For anything visual, take real screenshots via Playwright and actually look at them — don't just check for the absence of JS errors.

## Logo

The "TURBO" wordmark is inlined directly as an SVG `<path>` in `index.html` (in both the sign-in screen and the app header) — not a separate image file, to keep the app self-contained. The source vector lives in a separate repo:

`https://raw.githubusercontent.com/smaurer2-a11y/turbologo/refs/heads/main/turbo-logo-white.svg`

If the logo design changes, pull the updated SVG from there, extract the `<path>` data, and replace both inlined copies in `index.html` (search for `turbo-logo` to find them).

## Known gotchas

- **Font rendering varies by environment.** A Linux test sandbox may not have real Helvetica/Helvetica Neue installed and will silently substitute a different font (e.g. Liberation Sans) with different metrics. Never hardcode pixel values (font-size, position offsets) tuned by testing in such an environment and expect them to look right on a real Mac/iOS device. If something needs to visually align with text (like the logo + "fit" wordmark), measure it dynamically at runtime using the actual resolved font (`canvas.measureText(...).actualBoundingBoxAscent/Descent`), not a baked-in number.
- **Canvas tainting blocks rasterizing live DOM elements.** An SVG `foreignObject` containing HTML, drawn to a canvas, taints the canvas even from a same-origin `blob:` URL — `getImageData` will throw. Don't rely on that technique for measuring real rendered text; use `canvas.measureText()` instead.
- **`localStorage` is per-browser/per-device.** This only matters for anything not yet migrated to Firestore-backed storage — currently everything in this app already goes through `window.storage`, so this shouldn't come up, but keep it in mind if extending storage further.
- Playwright's Chromium is at `/opt/pw-browsers/chromium` — launch with `executablePath` set to that path.
