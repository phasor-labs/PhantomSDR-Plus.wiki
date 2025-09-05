<!-- Home page: clean design, no emojis, valid Mermaid, built-in web server only -->

<h1 align="center">NovaSDR</h1>
<p align="center"><i>formerly PhantomSDR-Plus</i></p>

<p align="center">
  <a href="https://en.cppreference.com/w/cpp/23"><img alt="C++23" src="https://img.shields.io/badge/C%2B%2B-23-00599C.svg"></a>
  <a href="https://mesonbuild.com/"><img alt="Meson" src="https://img.shields.io/badge/build-meson%2Fninja-007ACC.svg"></a>
  <a href="https://fftw.org/"><img alt="FFTW3f" src="https://img.shields.io/badge/FFT-FFTW3f-6A1B9A.svg"></a>
  <a href="https://svelte.dev/"><img alt="Svelte" src="https://img.shields.io/badge/frontend-svelte%20%2B%20vite-FF3E00.svg"></a>
</p>

<p align="center">
  A web-enabled SDR server with a fast Svelte UI. Stream spectrum, waterfall, and audio to any browser using efficient FFT and compression pipelines with optional GPU acceleration.
</p>

> [!NOTE]
> Rename notice: This project was previously called "PhantomSDR-Plus". It has been renamed to "NovaSDR" to avoid confusion with the separate "PhantomSDR" project. You may still see legacy identifiers (for example, "PhantomSDR+ v2.0.0") in logs; these will be harmonized over time.

<p align="center">
  <img src="../websdr.PNG" alt="NovaSDR UI" width="900" />
</p>

---

## Why NovaSDR

- High-performance C++ backend with FFTW3f and multi-level waterfall decimation
- Device-agnostic capture: pipe samples from rtl_sdr, hackrf_transfer, airspy_rx, rx_sdr, rx888_stream
- Efficient codecs by default (zstd waterfalls, FLAC audio); Opus/AV1 optional at build time
- Responsive Svelte + Vite + Tailwind UI (mobile friendly)
- Optional station listing on https://sdr-list.xyz
- Single TOML configuration, clear runtime model
- Built-in static file server (no Apache/Nginx required)

---

## Architecture

```mermaid
flowchart LR
  subgraph Radio_Capture
    A1[rtl_sdr]
    A2[hackrf_transfer]
    A3[airspy_rx]
    A4[rx_sdr driver=sdrplay]
    A5[rx888_stream]
  end

  A1 --> B[stdin]
  A2 --> B
  A3 --> B
  A4 --> B
  A5 --> B

  subgraph NovaSDR_Server
    B --> C[FFT, DSP, Compression]
    C --> D[WebSocket /waterfall]
    C --> E[WebSocket /audio]
    C --> F[WebSocket /events]
    C --> G[Serves frontend/dist/]
  end

  subgraph Browser_UI
    H[Waterfall and Spectrum]
    I[Audio and Controls]
    J[Markers, Chat, Info]
  end

  D --> H
  E --> I
  F --> J

  C -. optional .-> K[sdr-list.xyz]
```

Key backend entry points:
- Server configuration and runtime parameters: [`src/spectrumserver.cpp`](../../src/spectrumserver.cpp:51)
- CLI, config file loading, and driver/format selection: [`src/spectrumserver.cpp`](../../src/spectrumserver.cpp:489)
- Frontend WS endpoints constructed in the UI: [`frontend/src/lib/backend.js`](../../frontend/src/lib/backend.js:11)

---

## Quick links

- First run: [Quick Start](./Quick-Start.md)
- Build and dependencies: [Installation](./Installation.md)
- Complete configuration reference: [Configuration](./Configuration.md)
- Device guides and curated profiles: [Devices](./Devices.md)
- Operating and performance tuning: [Operations](./Operations.md)
- UI and development: [Frontend](./Frontend.md)
- Common issues: [Troubleshooting](./Troubleshooting.md)
- Contributing: [Contributing](./Contributing.md)
- FAQ: [FAQ](./FAQ.md)

---

## Get started quickly

1. Install prerequisites — see [Installation](./Installation.md)  
2. Build backend: `meson setup build && meson compile -C build`  
3. Build frontend: `cd frontend && npm install && npm run build && cd ..`  
4. Copy a curated profile to `config.toml` — see [Devices](./Devices.md)  
5. Pipe your SDR into NovaSDR and open `http://localhost:9002` — see [Quick Start](./Quick-Start.md)

> [!TIP]
> If you hit "Out of memory" or high CPU at startup, reduce `input.fft_size` and/or `input.sps`. These dominate memory and compute load. See recommendations in [Configuration](./Configuration.md).