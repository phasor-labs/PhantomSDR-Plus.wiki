# RX888 MK2 Setup Guide 🎯

Complete guide to setting up RX888 MK2 direct sampling SDR with PhantomSDR-Plus.

## 📋 Overview

**RX888 MK2** is a high-performance direct sampling SDR receiver designed for HF and VHF monitoring.

### **Specifications**
- **Frequency Range:** 0Hz - 200MHz (direct sampling)
- **Sample Rate:** Up to 64MHz
- **ADC Resolution:** 16-bit
- **Interface:** USB 3.0
- **Cost:** $200-250 USD

### **Key Features**
- Ultra-wide bandwidth (up to 64MHz)
- Direct sampling architecture
- Excellent HF performance
- High dynamic range
- Professional build quality

## 🔧 Hardware Setup

### **1. Install RX888 Software**

The RX888 requires custom software:

```bash
# Install dependencies
sudo apt update
sudo apt install libusb-1.0-0-dev cargo rustc

# Clone RX888 software
git clone https://github.com/rhgndf/rx888_stream.git
cd rx888_stream

# Build
RUSTFLAGS="-C target-cpu=native" cargo build --profile release

# Install (optional)
RUSTFLAGS="-C target-cpu=native" cargo install --path .
```

### **2. Test RX888**

```bash
# Check if device is detected
lsusb | grep Cypress

# Test basic reception
./target/release/rx888_stream --help
```

## ⚙️ Configuration

### **1. Copy RX888 Configuration**

```toml
# PhantomSDR-Plus v2.0.0 Configuration Example - RX888 MK2
# This configuration is optimized for RX888 MK2 direct sampling SDR
# Usage: rx888_stream -s 60000000 | ./spectrumserver --config config.toml

[server]
port=80 # Server port for web interface (80 for HTTP, 443 for HTTPS)
html_root="frontend/dist/" # Path to web interface files
otherusers=1 # Show other users' listening frequencies (1=enabled, 0=disabled)
threads=2 # Number of processing threads (RX888 MK2 benefits from multiple threads)

[websdr]
register_online=false # Register WebSDR on https://sdr-list.xyz (true=public, false=private)
name="My RX888 MK2 WebSDR" # Station name displayed on sdr-list.xyz and web interface
antenna="HF Long Wire" # Antenna description shown to users
grid_locator="JO20KV" # 4 or 6 character grid locator for distance calculations
hostname="" # Domain name for public access (leave empty for local use)
operator="Your Callsign" # Operator name/callsign displayed in station info
email="your.email@example.com" # Contact email for station information
callsign_lookup_url="https://www.qrz.com/db/" # URL for callsign lookups in server info panel
chat_enabled=true # Enable/disable chat functionality (new in v2.0.0)

[limits]
audio=1000
waterfall=1000
events=1000

[input]
# RX888 MK2 optimized settings - Ultra high sample rate direct sampling
sps=60000000 # Input sample rate (RX888 MK2: up to 64MHz, 60MHz = 30MHz bandwidth)
fft_size=8388608 # FFT bins for spectral analysis (very large for ultra-high sample rates)
fft_threads=2 # Number of FFT processing threads
brightness_offset=0 # Waterfall brightness adjustment (-50 to +50, negative = darker)
frequency=0 # Center frequency in Hz (0 = direct sampling from 0Hz)
signal="real" # Signal type: "real" for direct sampling (RX888 MK2 direct sampling)
accelerator="opencl" # GPU acceleration REQUIRED for ultra-high sample rates
audio_sps=44100 # Audio sample rate for demodulated output (CD quality)
audio_compression="flac" # Audio compression: "flac" (lossless only)
waterfall_size=2048 # Waterfall display width in pixels
waterfall_compression="zstd" # Waterfall compression: "zstd" only
smeter_offset=0 # S-meter calibration offset in dB

[input.driver]
name="stdin" # Input driver: "stdin" for piped data from rx888_stream
format="s16" # Sample format for RX888 MK2: s16 (16-bit signed integers)

[input.defaults]
# Default settings when users first connect
frequency=3645000 # Default frequency to display (3.645MHz - 80m amateur band)
modulation="LSB" # Default modulation mode: LSB for HF amateur bands

```

### **2. Put it into the Configuration**

```bash
nano config.toml
```

## 🚀 Running PhantomSDR-Plus

### **Basic Usage**

```bash
# HF mode (default) - requires firmware file
./target/release/rx888_stream -f SDDC_FX3.img -r --sample-rate 100000000 -o - | ./spectrumserver --config config.toml

# VHF mode
./target/release/rx888_stream vhf -f SDDC_FX3.img -r --frequency 145000000 --sample-rate 100000000 -o - | ./spectrumserver --config config.toml

# View all options
./target/release/rx888_stream --help
```

## 🎯 Recommended Settings

### **HF Mode Settings**
```toml
sps=100000000      # 100MHz sample rate (50MHz bandwidth)
fft_size=8388608   # Large FFT for resolution
frequency=0        # Direct sampling from 0Hz
signal="real"      # Direct sampling mode
accelerator="opencl" # GPU acceleration recommended
```

### **VHF Mode Settings**
```toml
sps=100000000      # 100MHz sample rate
fft_size=8388608   # Large FFT for resolution
frequency=145000000 # VHF frequency
signal="real"      # Direct sampling mode
accelerator="opencl" # GPU acceleration recommended
```

## 🔧 Performance Optimization

### **System Requirements**

The RX888 MK2 works well on modest hardware:

| Sample Rate | Min CPU | RAM | GPU | Notes |
|-------------|---------|-----|-----|-------|
| 50MHz (0-25MHz) | Intel i5-6500T | 8GB | Intel HD 530 | Proven working setup |
| 100MHz (0-50MHz) | Intel i5-6500T | 8GB | Intel HD 530 | Full bandwidth |

### **GPU Acceleration**
GPU acceleration is **recommended** for RX888 at high sample rates:

```bash
# Check OpenCL availability
clinfo

# Install OpenCL (if missing)
sudo apt install ocl-icd-libopencl1 libclfft2

# For CPU-only systems (not recommended)
sudo apt install pocl-opencl-icd
```

### **Optimization Settings**
```toml
# For 60MHz sample rate
fft_size=8388608
waterfall_size=4096
fft_threads=4
threads=4
accelerator="opencl"

# For 30MHz sample rate
fft_size=4194304
waterfall_size=2048
fft_threads=4
threads=2
accelerator="opencl"
```

## 📊 Sample Rate Selection

### **Sample Rate vs Bandwidth**
- **60MHz:** 30MHz bandwidth (0-30MHz coverage)
- **32MHz:** 16MHz bandwidth (0-16MHz coverage)
- **30MHz:** 15MHz bandwidth (0-15MHz coverage)
- **15MHz:** 7.5MHz bandwidth (0-7.5MHz coverage)

### **Recommended by Use Case**
- **Full HF Coverage:** 60MHz (covers 0-30MHz)
- **Amateur Bands:** 30MHz (covers 0-15MHz)
- **Broadcast Bands:** 15MHz (covers 0-7.5MHz)
- **MW/LW:** 8MHz (covers 0-4MHz)

## 🎛️ Gain Control

### **Gain Settings**
```bash
# Automatic gain (recommended)
rx888_stream -g 0 ...

# Manual gain levels
rx888_stream -g 1 ...  # Low gain
rx888_stream -g 2 ...  # Medium gain
rx888_stream -g 3 ...  # High gain
```

### **Gain Recommendations**
- **Strong signals (urban):** `-g 1` (low gain)
- **Medium signals (suburban):** `-g 2` (medium gain)
- **Weak signals (rural):** `-g 3` (high gain)
- **Automatic (recommended):** `-g 0` (auto gain)

## 🌐 Frequency Coverage

### **HF Amateur Bands**
- **160m:** 1.8-2.0MHz
- **80m:** 3.5-4.0MHz
- **40m:** 7.0-7.3MHz
- **30m:** 10.1-10.15MHz
- **20m:** 14.0-14.35MHz
- **17m:** 18.068-18.168MHz
- **15m:** 21.0-21.45MHz
- **12m:** 24.89-24.99MHz
- **10m:** 28.0-29.7MHz

### **Broadcast Bands**
- **LW:** 148.5-283.5kHz
- **MW:** 526.5-1606.5kHz
- **SW:** 2.3-26.1MHz
- **FM:** 87.5-108MHz (with 60MHz rate)

### **Other Services**
- **Time Signals:** 60kHz, 77.5kHz, 2.5MHz, 5MHz, 10MHz, 15MHz
- **Utility Stations:** 2-30MHz
- **Marine/Aeronautical:** 2-30MHz

## 🐛 Troubleshooting

### **Device Not Detected**
```bash
# Check USB connection
lsusb | grep Cypress

# Check for USB 3.0 connection
lsusb -t

# Install firmware (if needed)
rx888_stream -f firmware.bin

# Check permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx
```

### **High CPU Usage**
```bash
# Enable GPU acceleration
accelerator="opencl"

# Reduce sample rate
rx888_stream -s 30000000 ...

# Increase threads
threads=4
fft_threads=4
```

### **Poor Performance**
```bash
# Check USB 3.0 connection
lsusb -t

# Reduce FFT size
fft_size=4194304

# Check system resources
htop
nvidia-smi  # If using NVIDIA GPU
```

### **No Signal**
```bash
# Check antenna connection
# Verify gain settings
rx888_stream -g 0 ...

# Test with strong signal
rx888_stream -s 30000000 -g 0 ...
```

## 🔌 Hardware Considerations

### **USB Requirements**
- **USB 3.0 required** for high sample rates
- **USB 2.0** limits sample rate to ~15MHz
- Use short, high-quality USB cables
- Avoid USB hubs for best performance

### **Power Consumption**
- RX888 MK2 draws significant power
- Use powered USB hub if needed
- Monitor for thermal throttling

### **Cooling**
- Ensure adequate ventilation
- Monitor device temperature
- Consider additional cooling for extended use

## 📊 Performance Expectations

### **User Capacity by Sample Rate**
- **15MHz:** 50-100 users
- **30MHz:** 20-50 users
- **60MHz:** 10-20 users

### **Memory Usage**
- **15MHz:** ~500MB RAM
- **30MHz:** ~1GB RAM
- **60MHz:** ~2GB RAM

## 🎯 Antenna Recommendations

### **HF Antennas**
- **Long wire:** 20-100 meters
- **Magnetic loop:** Compact, quiet
- **Dipole array:** Multiple bands
- **Beverage antenna:** Low noise

### **Grounding**
- Good RF ground essential
- Multiple ground rods
- Radial system for verticals

## 📝 Advanced Features

### **Multiple RX888 Devices**
```bash
# Use multiple devices (if available)
rx888_stream -d 0 -s 30000000 | ./spectrumserver --config config1.toml &
rx888_stream -d 1 -s 30000000 | ./spectrumserver --config config2.toml &
```

### **Recording Capability**
```bash
# Record raw samples
rx888_stream -s 30000000 -f recording.bin -n 1000000000

# Play back recording
cat recording.bin | ./spectrumserver --config config.toml
```

## 📚 Resources

### **Software**
- **rx888_stream:** Main receiver software (https://github.com/rhgndf/rx888_stream)

### **Documentation**
- **RX888 Wiki:** Device documentation
- **GitHub:** rx888_stream source code
- **Forums:** RX888 user community

## 📝 Next Steps

1. **[Antenna Setup](Antenna-Setup)** - Optimize HF antennas
2. **[Performance Tuning](Performance)** - GPU acceleration setup
3. **[Public Access](Public-Access)** - Share your HF WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more capabilities

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)