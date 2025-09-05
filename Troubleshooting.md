# Troubleshooting

This guide lists common problems and exact fixes. All steps assume you are using the built‑in NovaSDR web server (no external reverse proxy required).

> [!NOTE]
> NovaSDR was previously named "PhantomSDR‑Plus". Some legacy names may appear in logs. Functionality is unchanged.

---

## Startup fails

### 1) TOML parse error
Symptoms:
- Log shows “Failed to parse config file”

Fix:
- Validate your config TOML (commas not allowed at end of lines, quotes balanced).
- Ensure all required keys under `[input]` exist: `sps`, `frequency`, `signal`.
- Minimal valid example is in [Configuration](./Configuration.md#minimal-valid-example).

Where parsing happens:
- [`main()`](../../src/spectrumserver.cpp:489) loads the file and logs parse errors.

---

### 2) Missing required input keys
Symptoms:
- “Missing sample rate” or “Missing frequency”
- “Invalid signal type, specify either real or IQ input”

Fix:
- Provide keys in `[input]`:
  - `sps = <integer>`
  - `frequency = <integer Hz>`
  - `signal = "iq"` or `"real"`

Strict validation occurs in:
- [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:51)

---

### 3) “Unknown driver” or wrong format
Symptoms:
- “Unknown driver: …” or format errors during startup.

Fix:
- Currently only `stdin` driver is supported:
  ```toml
  [input.driver]
  name = "stdin"
  format = "u8"   # or s8, s16, cs16, f32, cf32, f64 (must match your capture tool)
  ```
- Match `format` to your capture tool:
  - rtl_sdr → `u8`
  - hackrf_transfer → `s8`
  - airspy_rx → `s16`
  - rx_sdr (driver=sdrplay) → `s16`
  - rx888_stream → `s16` (often `signal="real"`)

Driver/format logic:
- [`main()`](../../src/spectrumserver.cpp:489)

---

### 4) “Opus support not compiled in” or “AV1 support not compiled in”
Symptoms:
- Crash on startup with these messages.

Fix:
- Use defaults that are always available:  
  `audio_compression = "flac"` and `waterfall_compression = "zstd"`
- Only switch to `"opus"` / `"av1"` if you have compiled those in.

Handled in:
- [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:103)

---

### 5) Out of memory on startup
Symptoms:
- “Out of memory” or immediate crash when starting.

Fix:
- Reduce `input.fft_size` (e.g., 131072 → 65536).
- Reduce `input.sps` (sample rate).
- Keep `fft_threads = 1` unless you have headroom.

FFT sizing and memory are prepared in:
- [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:170)

---

### 6) Port already in use
Symptoms:
- Failed to bind or immediate exit without UI.

Fix:
- Change `[server].port` (default 9002) or stop the process using that port.
- Confirm listen address in the banner:
  - UI address printed by [`main()`](../../src/spectrumserver.cpp:658)

---

## No waterfall or audio in browser

### 1) WebSocket endpoints unreachable
Symptoms:
- UI loads but no waterfall or audio.

Fix:
- Ensure the page origin matches your NovaSDR host/port (built‑in server is simplest).
- Confirm the UI is connecting to:
  - `/waterfall`, `/audio`, `/events` (WebSocket paths)
- The UI constructs endpoints here:
  - [`export const waterfall = new SpectrumWaterfall(baseUri + "/waterfall");`](../../frontend/src/lib/backend.js:11)
  - [`export const audio = new SpectrumAudio(baseUri + "/audio");`](../../frontend/src/lib/backend.js:12)
  - [`export const events = new SpectrumEvents(baseUri + "/events");`](../../frontend/src/lib/backend.js:13)

---

### 2) Waterfall too dark or too bright
Fix:
```toml
[input]
brightness_offset = -6     # try small steps like -6, -4, 0, +4
```

---

### 3) No audible audio
Fix:
- Verify the tuned frequency is inside captured bandwidth (`sps` window).
- Set a suitable default mode:
  ```toml
  [input.defaults]
  frequency = 100900000
  modulation = "WBFM"   # AM | SAM | FM | WBFM | USB | LSB
  ```

Passband defaults are derived in:
- [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:140)

---

## High CPU or latency

Fixes:
- Reduce `input.sps` and/or `input.fft_size`.
- Keep compression defaults: `waterfall_compression="zstd"`, `audio_compression="flac"`.
- Enable an accelerator only if compiled and properly installed:
  - `accelerator="opencl"` or `"cuda"` or `"mkl"`  
    (falls back to FFTW if none set)
- Keep `fft_threads = 1` unless you know you benefit from more.

Accelerator selection:
- [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:194)

---

## Station listing not updating (sdr-list.xyz)

Symptoms:
- No updates appear on the site.

Fix:
- Ensure:
  ```toml
  [websdr]
  register_online = true
  name = "Your Station"
  grid_locator = "JO62"
  ```
- Confirm outbound HTTPS is allowed by your firewall.
- Watch logs for update attempts (every ~60s).

Registration thread:
- [`broadcast_server::update_websdr_list()`](../../src/spectrumserver.cpp:309)

---

## Markers not working

Symptoms:
- Marker overlay does not change as expected.

Details:
- NovaSDR reads an optional `markers.json` from the working directory and reloads it every minute if it changes.

Where it is handled:
- [`broadcast_server::check_and_update_markers()`](../../src/spectrumserver.cpp:25)

---

## Minimal known‑good configuration

Use this as a baseline if you need to “reset” your config:

```toml
[server]
port = 9002
html_root = "frontend/dist/"
otherusers = 1
threads = 1

[websdr]
register_online = false
name = "NovaSDR"
antenna = "Discone"
grid_locator = "JO62"
hostname = ""
operator = "ChangeThis"
email = "example@test.com"
callsign_lookup_url = "https://www.qrz.com/db/"
chat_enabled = true

[limits]
audio = 100
waterfall = 200
events = 200

[input]
sps = 2048000
frequency = 100900000
signal = "iq"
fft_size = 131072
fft_threads = 1
brightness_offset = 0
audio_sps = 12000
waterfall_size = 1024
waterfall_compression = "zstd"
audio_compression = "flac"
accelerator = "none"
smeter_offset = 0

[input.driver]
name = "stdin"
format = "u8"

[input.defaults]
frequency = 100900000
modulation = "WBFM"
```

---

## Still stuck?

- Verify your capture tool command and `input.driver.format` match exactly.
- Test a smaller `sps` and `fft_size`.
- Check logs for critical messages during startup. Key flow is inside:
  - [`main()`](../../src/spectrumserver.cpp:489)
  - [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:51)