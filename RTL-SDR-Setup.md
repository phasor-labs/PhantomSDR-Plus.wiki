# RTL-SDR Setup Guide 📡

Complete guide to setting up RTL-SDR dongles with PhantomSDR-Plus.

## 📋 Overview

**RTL-SDR** dongles are the most popular and affordable SDR devices, perfect for getting started with PhantomSDR-Plus.

### **Specifications**
- **Frequency Range:** 24MHz - 1.7GHz (with some gaps, and under 24mhz with direct sampling)
- **Sample Rate:** Up to 3.2MHz
- **ADC Resolution:** 8-bit
- **Interface:** USB 2.0
- **Cost:** $20-40 USD

### **Common Models**
- RTL-SDR Blog v3/v4
- NooElec NESDR Smart/SMArt
- FlightAware Pro Stick
- Generic R820T/R820T2 dongles

## 🔧 Hardware Setup

### **1. Install RTL-SDR Tools**

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install rtl-sdr
```

Fedora:
```bash
sudo dnf install rtl-sdr
```

### **2. Blacklist DVB Driver**

Prevent TV tuner driver from claiming the device:
```bash
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee -a /etc/modprobe.d/blacklist-rtl.conf
sudo modprobe -r dvb_usb_rtl28xxu
```

### **3. Test RTL-SDR**

```bash
# Check if device is detected
rtl_test -t

# Test signal reception
rtl_test -s 2048000
```

## ⚙️ Configuration

### **1. Copy RTL-SDR Configuration**

```toml
# PhantomSDR-Plus v2.0.0 Configuration Example - RTL-SDR
# This configuration is optimized for RTL-SDR dongles
# Usage: rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml

[server]
port=9002 # Server port for web interface
html_root="frontend/dist/" # Path to web interface files
otherusers=1 # Show other users' listening frequencies (1=enabled, 0=disabled)
threads=1 # Number of processing threads (adjust based on CPU cores)

[websdr]
register_online=false # Register WebSDR on https://sdr-list.xyz (true=public, false=private)
name="My RTL-SDR WebSDR" # Station name displayed on sdr-list.xyz and web interface
antenna="Discone Antenna" # Antenna description shown to users
grid_locator="JO20KV" # 4 or 6 character grid locator for distance calculations
hostname="" # Domain name for public access (leave empty for local use)
operator="Your Callsign" # Operator name/callsign displayed in station info
email="your.email@example.com" # Contact email for station information
callsign_lookup_url="https://www.qrz.com/db/" # URL for callsign lookups in server info panel
chat_enabled=true # Enable/disable chat functionality (new in v2.0.0)

[limits]
# Connection limits to prevent server overload
audio=1000 # Maximum audio connections
waterfall=1000 # Maximum waterfall connections
events=1000 # Maximum event connections

[input]
# RTL-SDR optimized settings
sps=2880000 # Input sample rate (RTL-SDR typical: 2.88MHz)
fft_size=131072 # FFT bins for spectral analysis (power of 2: 32768, 65536, 131072, 262144)
brightness_offset=0 # Waterfall brightness adjustment (-50 to +50, negative = darker)
frequency=145000000 # Center frequency in Hz (145MHz for 2m amateur band)
signal="iq" # Signal type: "iq" for complex samples, "real" for real samples
accelerator="none" # GPU acceleration: "none", "cuda", "opencl" (requires OpenCL/CUDA)
audio_sps=12000 # Audio sample rate for demodulated output (12kHz typical)
audio_compression="flac" # Audio compression: "flac" (lossless only)
waterfall_size=2048 # Waterfall display width in pixels
waterfall_compression="zstd" # Waterfall compression: "zstd" only
smeter_offset=0 # S-meter calibration offset in dB

[input.driver]
name="stdin" # Input driver: "stdin" for piped data
format="u8" # Sample format for RTL-SDR: u8, s8, u16, s16, u32, s32, f32, f64

[input.defaults]
# Default settings when users first connect
frequency=145500000 # Default frequency to display (145.5MHz)
modulation="FM" # Default modulation mode: AM, FM, USB, LSB, CW, WBFM

```

### **2. Put it into the Configuration**

```bash
nano config.toml
```


## 🚀 Running PhantomSDR-Plus

### **Basic Usage**

```bash
# 2m Amateur Band (144-148MHz)
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml

# FM Broadcast (88-108MHz)
rtl_sdr -f 98000000 -s 2400000 - | ./spectrumserver --config config.toml

# Aircraft Band (118-137MHz)
rtl_sdr -f 125000000 -s 2400000 - | ./spectrumserver --config config.toml
```

### **Advanced Options**

```bash
# With gain control
rtl_sdr -f 145000000 -s 2880000 -g 42 - | ./spectrumserver --config config.toml

# With PPM correction
rtl_sdr -f 145000000 -s 2880000 -p 32 - | ./spectrumserver --config config.toml

# With bias tee (RTL-SDR Blog v3)
rtl_sdr -f 145000000 -s 2880000 -T - | ./spectrumserver --config config.toml
```

## 🎯 Recommended Settings

### **VHF/UHF Amateur Bands**
```toml
sps=2880000
fft_size=131072
frequency=145000000  # 2m band center
audio_sps=12000     # Narrow for amateur use
```

### **FM Broadcast**
```toml
sps=2400000
fft_size=131072
frequency=98000000   # FM band center
audio_sps=48000     # Wide for stereo FM
```

### **Aircraft Band**
```toml
sps=2400000
fft_size=131072
frequency=125000000  # Aircraft band center
audio_sps=12000     # Narrow for AM voice
```

### **PMR/GMRS**
```toml
sps=2880000
fft_size=131072
frequency=446000000  # PMR446/GMRS
audio_sps=12000     # Narrow for PMR
```

## 🔧 Optimization Tips

### **1. Gain Settings**
```bash
# List available gains
rtl_sdr -g list

# Use manual gain (recommended)
rtl_sdr -g 42 ...  # 42 is often good for most signals

# Automatic gain (not recommended)
rtl_sdr -g 0 ...
```

### **2. PPM Correction**
```bash
# Most modern RTL-SDR dongles have good frequency accuracy
# If needed, apply small corrections:
rtl_sdr -p 32 ...  # Use measured PPM offset (typically 0-50)

# Test frequency accuracy with known signals
rtl_sdr -f 100000000 -s 2048000 ...  # Tune to strong FM station
```

### **3. Sample Rate Selection**
- **2.88MHz:** Good for 2m/70cm amateur bands
- **2.4MHz:** Good for aircraft, FM broadcast
- **1.8MHz:** Good for narrow band monitoring
- **1.024MHz:** Good for trunked radio systems

## 📊 Performance Tuning

### **Low-End Systems**
```toml
fft_size=65536
waterfall_size=1024
audio_sps=12000
fft_threads=1
```

### **High-End Systems**
```toml
fft_size=262144
waterfall_size=4096
audio_sps=48000
fft_threads=2
accelerator="opencl"
```

## 🐛 Troubleshooting

### **Device Not Found**
```bash
# Check USB connection
lsusb | grep RTL

# Check permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Try different USB port
```

### **Poor Performance**
```bash
# Check for USB 3.0 issues
rtl_test -s 2048000

# Reduce sample rate
rtl_sdr -s 1800000 ...

# Use lower gain
rtl_sdr -g 20 ...
```

### **High CPU Usage**
```bash
# Reduce FFT size
fft_size=65536

# Reduce waterfall size
waterfall_size=1024

# Disable GPU acceleration
accelerator="none"
```

### **Frequency Drift**
```bash
# Apply PPM correction if needed
rtl_sdr -p 32 ...  # Typical values: 0-50 PPM

# Check frequency accuracy against known signals
rtl_sdr -f 100000000 -s 2048000 ...  # FM broadcast
```

## 🎛️ Advanced Features

### **Multiple RTL-SDR Dongles**
```bash
# List devices
rtl_sdr -d list

# Use specific device
rtl_sdr -d 0 ...  # First device
rtl_sdr -d 1 ...  # Second device
```

### **Bias Tee Support**
```bash
# Enable bias tee (RTL-SDR Blog v3/v4)
rtl_sdr -T ...

# For LNA powered antennas
rtl_sdr -T -g 20 ...
```

### **Direct Sampling Mode**
```bash
# For HF reception (RTL-SDR Blog v4 or modified dongles)
rtl_sdr -D 2 -f 7000000 -s 2048000 ...  # Q-branch direct sampling for HF

# Direct sampling enables HF reception (0-30MHz)
rtl_sdr -D 1 ...  # I-branch direct sampling
rtl_sdr -D 2 ...  # Q-branch direct sampling (recommended)

# Example: 40m amateur band
rtl_sdr -D 2 -f 7100000 -s 2048000 - | ./spectrumserver --config config.toml
```

## 🌐 Popular Frequency Ranges

### **VHF/UHF**
- **144-148MHz:** 2m Amateur Band
- **430-440MHz:** 70cm Amateur Band
- **88-108MHz:** FM Broadcast
- **108-118MHz:** Aircraft Navigation
- **118-137MHz:** Aircraft Communications
- **137-138MHz:** Weather Satellites
- **400-470MHz:** PMR/GMRS/Business

### **HF Reception with Direct Sampling**
- **0-30MHz:** Available with direct sampling mode (`-D 2`)
- **Amateur bands:** 80m, 40m, 20m, 15m, 10m
- **Shortwave broadcast:** 3-30MHz
- **MW broadcast:** 530-1600kHz

### **Standard RTL-SDR Limitations**
- **24MHz-1.7GHz:** Normal operation range
- **1.7GHz+:** Limited sensitivity
- **Some gaps:** Check your specific dongle specs

## 📝 Next Steps

1. **[Configure Antennas](Antenna-Setup)** - Optimize your antenna setup
2. **[Performance Tuning](Performance)** - Fine-tune for your system
3. **[Public Access](Public-Access)** - Share your WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more capabilities

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)