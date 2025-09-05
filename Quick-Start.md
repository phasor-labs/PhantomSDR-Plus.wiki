# Quick Start

Get NovaSDR running in minutes. This guide focuses on a clean, reliable path using the built‑in web server. For deeper details, see:
- Installation: [Installation](./Installation.md)
- Configuration reference: [Configuration](./Configuration.md)
- Devices and piping commands: [Devices](./Devices.md)

> [!NOTE]
> NovaSDR was previously named "PhantomSDR‑Plus". Some legacy names may still appear in logs; functionality is unchanged.

---

## Overview

```mermaid
graph TD
  A[Install toolchain and libraries] --> B[Build backend]
  B --> C[Build frontend]
  C --> D[Create config.toml]
  D --> E[Pipe SDR samples]
  E --> F[Open http://localhost:9002]
```

---

## 1) Prerequisites (Linux)

Install build tools and libraries (Debian/Ubuntu):

```bash
sudo apt update && sudo apt install -y \
  build-essential meson ninja-build pkg-config git \
  libfftw3-dev libzstd-dev libflac++-dev zlib1g-dev \
  libboost-system-dev libboost-iostreams-dev libcurl4-openssl-dev
```

Optional accelerators:
- OpenCL runtime + headers (for example: `ocl-icd-opencl-dev`) and your vendor GPU runtime
- CUDA toolkit for NVIDIA GPUs

---

## 2) Build NovaSDR

Backend (C++/Meson):

```bash
meson setup build
meson compile -C build
```

Frontend (Svelte/Vite):

```bash
cd frontend
npm install
npm run build
cd ..
```

This produces production assets at `frontend/dist/`. The server’s default `html_root` points there.

---

## 3) Create a config

Copy one of the curated device examples to `config.toml` and edit to suit your setup:
- [`config.example.rtlsdr.toml`](../../config.example.rtlsdr.toml)
- [`config.example.hackrf.toml`](../../config.example.hackrf.toml)
- [`config-airspyhf.toml`](../../config-airspyhf.toml)
- [`config-rsp1a.toml`](../../config-rsp1a.toml)
- [`config-rx888mk2.toml`](../../config-rx888mk2.toml)

Minimum required keys under `[input]`:
- `sps` — input sample rate (integer)
- `frequency` — center frequency in Hz (integer)
- `signal` — `"iq"` or `"real"`

Full key reference: [Configuration](./Configuration.md).

---

## 4) Run (stdin piping)

Pick the command that matches your SDR. Ensure `input.driver.format` in your config matches the capture tool’s format.

- RTL‑SDR (2.048 Msps, WBFM; format: `u8`)
```bash
rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./build/spectrumserver --config config.toml
```

- HackRF (10 Msps, WBFM; format: `s8`)
```bash
hackrf_transfer -r - -f 100900000 -s 10000000 | ./build/spectrumserver --config config.toml
```

- Airspy HF+ (912 ksps, AM; format: `s16`)
```bash
airspy_rx -r - -f 648000 -s 912000 | ./build/spectrumserver --config config.toml
```

- SDRplay RSP1A (2 Msps, LSB; format: `s16`)
```bash
rx_sdr -d driver=sdrplay -f 7100000 -s 2000000 - | ./build/spectrumserver --config config.toml
```

- RX888 MK2 (real sampling 6 Msps; format: `s16`, `signal=real`)
```bash
rx888_stream -s 6000000 | ./build/spectrumserver --config config.toml
```

Open the UI: http://localhost:9002

---

## 5) Tune and listen

- Drag on the spectrum/waterfall to tune
- Use the demodulation controls (AM, SAM, FM, WBFM, USB, LSB)
- Review server info and markers within the UI

![NovaSDR UI](https://github.com/Steven9101/NovaSDR/blob/main/docs/websdr.PNG)

---

## Troubleshooting

> [!TIP]
> If the waterfall appears too dark or too bright, adjust:
> ```toml
> [input]
> brightness_offset = -6  # try small steps like -6, -4, 0, +4
> ```

- “Out of memory” on startup: lower `input.fft_size` (for example, 131072 → 65536)
- High CPU: lower `input.sps`, reduce `input.fft_size`, or enable an accelerator you have installed
- No audio: verify `input.defaults.modulation` and that the tuned frequency is inside the captured bandwidth

More help: [Troubleshooting](./Troubleshooting.md)