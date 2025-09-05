# Frontend

NovaSDR’s UI is a Svelte + Vite + Tailwind application. It is built once and served directly by the NovaSDR server from your configured `server.html_root`. No external web servers are required.

> [!NOTE]
> The UI automatically discovers the backend using the current browser origin and opens WebSocket connections for waterfall, audio, and events.

Backend endpoint wiring in the UI:
- [`export const waterfall = new SpectrumWaterfall(baseUri + "/waterfall");`](../../frontend/blob/main/src/lib/backend.js:11)
- [`export const audio = new SpectrumAudio(baseUri + "/audio");`](../../frontend/blob/main/src/lib/backend.js:12)
- [`export const events = new SpectrumEvents(baseUri + "/events");`](../../frontend/blob/main/src/lib/backend.js:13)

---

## Requirements

- Node.js 18+ (to develop/build the UI)
- npm/pnpm/yarn (examples below use npm)

---

## Development workflow

Hot‑reload dev server:

```bash
cd frontend
npm install
npm run dev
```

Open the printed Vite URL (for example, http://localhost:5173).

During development:
- Run the NovaSDR backend separately, so the dev UI can connect to `/audio`, `/waterfall`, and `/events` on the backend host/port you point the browser at.
- Because the UI derives its base URI from `window.location`, the simplest setup is to access the UI through the same host/port where NovaSDR will eventually serve it (or reverse‑proxy during dev if needed). For production, use the built assets as described below.

---

## Production build

Produce optimized static assets:

```bash
cd frontend
npm install
npm run build
```

This writes to `frontend/dist/`.

Point the server to serve these assets:

```toml
[server]
html_root = "frontend/dist/"
```

Then start NovaSDR with your config and open the printed address (by default `http://localhost:9002`). The built UI will be served directly by NovaSDR.

---

## UI features (overview)

- Waterfall and spectrum with drag‑to‑tune and zoom
- Demod modes: AM, SAM, FM, WBFM, USB, LSB
- Bookmarks and frequency markers
- Server info panel (grid locator, operator, links)
- Optional chat overlay
- Mobile‑responsive layout with a touch‑friendly bottom bar

The UI consumes backend‑provided runtime settings such as base frequency, total bandwidth, and result sizes:
- [`settings = audio.settings`](../../frontend/src/lib/backend.js:18)

---

## Customization pointers

- Tailwind configuration: [`frontend/tailwind.config.cjs`](../../frontend/tailwind.config.cjs)
- PostCSS configuration: [`frontend/postcss.config.cjs`](../../frontend/postcss.config.cjs)
- Key assets and frequency lists:
  - [`frontend/src/assets/shortwavestations.json`](../../frontend/src/assets/shortwavestations.json)
  - [`frontend/src/assets/amateurfrequencies.json`](../../frontend/src/assets/amateurfrequencies.json)
- Components: [`frontend/src/components/`](../../frontend/src/components/)
- Glue modules:
  - [`frontend/src/lib/`](../../frontend/src/lib/)
  - [`frontend/src/audio.js`](../../frontend/src/audio.js)
  - [`frontend/src/waterfall.js`](../../frontend/src/waterfall.js)
  - [`frontend/src/events.js`](../../frontend/src/events.js)

---

## Linting & style

```bash
cd frontend
npm run lint
```

Follow Svelte and ESLint conventions. Keep UI labels and links consistent with configuration keys and backend terminology.

---

## Troubleshooting

> [!TIP]
> If the waterfall looks too dark or too bright, adjust `input.brightness_offset` (for example, from `-6` to `+6`) in your server config, then reload the page.

- Cannot connect to `/audio`, `/waterfall`, or `/events`:
  - Confirm NovaSDR is running and reachable at the same host/port as your page origin.
  - Ensure any local firewalls allow the configured server port.
- Audio issues:
  - Verify `input.defaults.modulation` suits your tuned signal and that the tuned frequency is within the captured bandwidth.
  - Keep `audio_compression = "flac"` unless the server was compiled with Opus.