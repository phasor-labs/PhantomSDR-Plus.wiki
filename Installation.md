# Installation

Clean, repeatable steps to get NovaSDR built and running with its built‑in web server. No external reverse proxy is required.

> [!NOTE]
> NovaSDR was previously called "PhantomSDR‑Plus". You may still see legacy names in banners or logs; functionality is unchanged.

---

## Contents

- Requirements
- Platform packages
- Build steps (backend + frontend)
- Verify installation
- Next steps

---

## Requirements

Backend toolchain:
- C++23 compiler (GCC 12+/Clang 15+)
- Meson, Ninja, pkg-config
- Libraries:
  - FFTW3f
  - zstd
  - FLAC++
  - zlib
  - Boost (system, iostreams)
  - libcurl

Optional accelerators (only if you intend to use them):
- OpenCL runtime and headers (plus your GPU vendor’s runtime)
- CUDA toolkit (cuFFT) for NVIDIA GPUs
- Intel MKL (when specifically compiled with MKL)

Frontend toolchain:
- Node.js 18+ (for development and production build)

---

## Platform packages

### Debian/Ubuntu

```bash
sudo apt update && sudo apt install -y \
  build-essential meson ninja-build pkg-config git \
  libfftw3-dev libzstd-dev libflac++-dev zlib1g-dev \
  libboost-system-dev libboost-iostreams-dev libcurl4-openssl-dev \
  nodejs npm
```

Optional accelerators:

```bash
# OpenCL loader and headers (install your vendor's runtime too: AMD/Intel/NVIDIA)
sudo apt install -y ocl-icd-opencl-dev clinfo

# CUDA toolkit (for supported NVIDIA GPUs)
sudo apt install -y nvidia-cuda-toolkit
```

### Arch Linux

```bash
sudo pacman -S --needed \
  base-devel meson ninja pkgconf git \
  fftw zstd flac zlib boost curl \
  nodejs npm
```

Optional accelerators:
```bash
sudo pacman -S --needed opencl-icd-loader opencl-headers clinfo
# CUDA (optional): sudo pacman -S --needed cuda
```

> [!IMPORTANT]
> Accelerators must be both installed on the system and compiled into NovaSDR to be usable. If you request an accelerator that isn’t compiled in, the server exits with a clear error.

---

## Build steps

1) Clone (or open your checkout)
```bash
git clone https://github.com/Steven9101/NovaSDR.git --recursive
cd NovaSDR
```

2) Backend: configure and compile
```bash
meson setup build
meson compile -C build
```
- Backend config, dependencies, and compile targets are defined in [`meson.build`](../../meson.build).

3) Frontend: install and build
```bash
cd frontend
npm install
npm run build
cd ..
```
- This produces static assets in `frontend/dist/`.

4) Serve the built UI from NovaSDR
```toml
[server]
html_root = "frontend/dist/"
```

> [!TIP]
> The server’s default `html_root` may already be set to a suitable value. If you change where you build the UI, update `html_root` accordingly.

---

## Verify installation

Binary check:
```bash
./build/spectrumserver --help
```

You should see CLI usage printed from the program’s entry point:
- CLI parsing and help text live in [`src/spectrumserver.cpp`](../../src/spectrumserver.cpp:489)

Minimal run check (without a live SDR yet):
- Prepare a minimal `config.toml` (see [Configuration](./Configuration#minimal-valid-example))
- Start NovaSDR with that config:
  ```bash
  ./build/spectrumserver --config config.toml
  ```
- In a second terminal, pipe a short sample or test stream when ready (see [Devices](./Devices))

> [!NOTE]
> NovaSDR expects raw samples on stdin. Without an active capture tool piping samples to the process, the UI will load but no spectrum/waterfall will update.

---

## Next steps

- Configure NovaSDR: [Configuration](./Configuration)
- Choose a device profile and run with stdin piping: [Devices](./Devices)
- Operate and tune: [Operations](./Operations)
- Troubleshoot issues: [Troubleshooting](./Troubleshooting)
- Common questions: [FAQ](./FAQ)