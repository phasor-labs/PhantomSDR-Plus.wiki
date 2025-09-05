# Devices and Curated Profiles

NovaSDR is device‑agnostic: it reads raw samples from stdin. Use your SDR’s capture tool to pipe samples to NovaSDR and configure the correct `input.signal` and `input.driver.format`.

> [!NOTE]
> NovaSDR was previously named "PhantomSDR‑Plus". Some legacy identifiers may still appear in logs; functionality is unchanged.

---

## Contents

- Supported capture tools
- Quick mapping (tool → format → signal)
- Curated profiles
  - RTL‑SDR
  - HackRF One
  - Airspy HF+
  - SDRplay RSP1A
  - RX888 MK2 (real/direct sampling)
- Tuning guidance
- Validation checklist

---

## Supported capture tools

| Device              | Tool                       | Format | Signal |
|---------------------|----------------------------|--------|--------|
| RTL‑SDR             | `rtl_sdr`                  | u8     | iq     |
| HackRF One          | `hackrf_transfer`          | s8     | iq     |
| Airspy HF+          | `airspy_rx`                | s16    | iq     |
| SDRplay RSP1A       | `rx_sdr -d driver=sdrplay` | s16    | iq     |
| RX888 MK2 (direct)  | `rx888_stream`             | s16    | real   |

Driver and format handling is implemented in [`main()`](../../src/spectrumserver.cpp:594).

---

## Quick mapping

- IQ devices (RTL‑SDR, HackRF, Airspy, SDRplay):  
  - `input.signal = "iq"`  
  - `input.driver.format` matches tool output (`u8`, `s8`, or `s16`)

- Real/direct devices (RX888 MK2 in real mode):  
  - `input.signal = "real"`  
  - `input.driver.format = "s16"` (typical)

FFT and passband defaults are derived at startup in [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:140).

---

## Curated profiles

The examples below are conservative and known to start reliably on typical hardware. Adjust rates and sizes after you confirm stable operation.

### RTL‑SDR

- Recommended config: [`config.example.rtlsdr.toml`](../../config.example.rtlsdr.toml)
- Run (WBFM example, 2.048 Msps, `u8`):
```bash
rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./build/spectrumserver --config config.example.rtlsdr.toml
```

Key points:
- `input.signal = "iq"`
- `input.driver.format = "u8"`
- Start with `sps = 2048000` and `fft_size = 131072`

---

### HackRF One

- Recommended config: [`config.example.hackrf.toml`](../../config.example.hackrf.toml)
- Run (WBFM example, 10 Msps, `s8`):
```bash
hackrf_transfer -r - -f 100900000 -s 10000000 | ./build/spectrumserver --config config.example.hackrf.toml
```

Key points:
- `input.signal = "iq"`
- `input.driver.format = "s8"`
- 10 Msps is demanding; if CPU is high, reduce to 4–8 Msps or enable an accelerator compiled into NovaSDR (`accelerator="opencl"`/`"cuda"`)

---

### Airspy HF+

- Recommended config: [`config-airspyhf.toml`](../../config-airspyhf.toml)
- Run (AM example, 912 ksps, `s16`):
```bash
airspy_rx -r - -f 648000 -s 912000 | ./build/spectrumserver --config config-airspyhf.toml
```

Key points:
- `input.signal = "iq"`
- `input.driver.format = "s16"`
- Great dynamic range; 912 ksps is a solid starting point

---

### SDRplay RSP1A

- Recommended config: [`config-rsp1a.toml`](../../config-rsp1a.toml)
- Run (LSB example, 2 Msps, `s16`):
```bash
rx_sdr -d driver=sdrplay -f 7100000 -s 2000000 - | ./build/spectrumserver --config config-rsp1a.toml
```

Key points:
- `input.signal = "iq"`
- `input.driver.format = "s16"`
- Start at 2 Msps and scale as hardware allows

---

### RX888 MK2 (real/direct sampling)

- Recommended config: [`config-rx888mk2.toml`](../../config-rx888mk2.toml)
- Run (real example, 6 Msps, `s16`):
```bash
rx888_stream -s 6000000 | ./build/spectrumserver --config config-rx888mk2.toml
```

Key points:
- `input.signal = "real"`
- `input.driver.format = "s16"`
- Real sampling places the spectrum base at `input.frequency` (no IQ shift)

---

## Tuning guidance

> [!TIP]
> If the server exits with “Out of memory” or CPU usage is high at idle, start by lowering `input.fft_size`, then `input.sps`.

- Start values:
  - `fft_size = 131072`
  - `sps = 2_048_000` (IQ devices), `sps = 6_000_000` (real devices as a baseline)

- Compression:
  - Keep `waterfall_compression = "zstd"` and `audio_compression = "flac"`
  - Only use `"av1"` / `"opus"` if compiled; otherwise the server exits with a clear message (handled in [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:172))

- Accelerators:
  - Use `accelerator = "none"` until your OpenCL/CUDA/MKL environment is properly installed and NovaSDR is compiled with that backend (selection in [`broadcast_server::broadcast_server()`](../../src/spectrumserver.cpp:194))

- Waterfall visibility:
  - If the waterfall is too dark or too bright, adjust `brightness_offset` in small steps (for example, `-6` to `+6`)

---

## Validation checklist

Before raising rates or FFT sizes, validate the pipeline end‑to‑end:

- Binary and UI:
  - `./build/spectrumserver --help` prints usage (entry at [`main()`](../../src/spectrumserver.cpp:489))
  - UI loads from `http://localhost:<port>` and shows server info

- Streaming:
  - Spectrum/waterfall updates
  - Audio demod works in several modes (AM/FM/USB/LSB/WBFM)
  - Default frequency and mode from `[input.defaults]` make sense for your band

If issues persist, consult:
- [Troubleshooting](./Troubleshooting) for precise fixes
- [Configuration](./Configuration) for the complete key reference