# NovaSDR (formerly PhantomSDR‑Plus)

NovaSDR is a modern, web‑enabled Software Defined Radio (SDR) server with a fast Svelte frontend. It streams spectrum/waterfall and audio to any browser using efficient FFT and compression pipelines, with optional GPU acceleration.

> Rename notice  
> This project was previously called “PhantomSDR‑Plus”. It has been renamed to “NovaSDR” to avoid confusion with the separate “PhantomSDR” project. You may still see legacy identifiers (like “PhantomSDR+ v2.0.0” and phantomsdr* modules) referenced in code; these will be harmonized over time.

![NovaSDR UI](https://github.com/Steven9101/NovaSDR/blob/main/docs/websdr.PNG)

## What you get

- High‑performance C++ server (Meson/Ninja, FFTW3f)
- Multi‑level waterfall decimation and efficient compression (zstd, FLAC)
- Optional accelerators: CUDA (cuFFT), OpenCL (clFFT), MKL
- Responsive Svelte + Vite + Tailwind UI (mobile friendly)
- Station listing integration (opt‑in) for https://sdr-list.xyz
- Device‑agnostic: read raw samples from stdin (rtl_sdr, hackrf_transfer, airspy_rx, rx_sdr, rx888_stream, …)

## Quick links

- Quick Start — one‑page setup: [Quick Start](./Quick-Start.md)
- Installation — dependencies and builds: [Installation](./Installation.md)
- Configuration — every key explained: [Configuration](./Configuration.md)
- Devices — curated configs and piping commands: [Devices](./Devices.md)
- Operations — run, logs, tuning: [Operations](./Operations.md)
- Frontend — develop and build: [Frontend](./Frontend.md)
- Deployment — serve and reverse proxy: [Deployment](./Deployment.md)
- Troubleshooting — common issues: [Troubleshooting](./Troubleshooting.md)
- FAQ — frequent answers: [FAQ](./FAQ.md)
- Contributing — style and PRs: [Contributing](./Contributing.md)