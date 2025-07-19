# Airspy HF+ Setup Guide 🎯

Complete guide to setting up Airspy HF+ Discovery with PhantomSDR-Plus.

## 📋 Overview

**Airspy HF+** is a specialized HF receiver with excellent performance for shortwave listening and amateur radio.

### **Specifications**
- **Frequency Range:** 9kHz - 31MHz + 60-260MHz
- **Sample Rate:** 192kHz, 256kHz, 384kHz, 768kHz, 912kHz
- **ADC Resolution:** 16-bit
- **Interface:** USB 2.0
- **Cost:** $200-250 USD

### **Key Features**
- Excellent HF sensitivity
- High dynamic range
- Low noise figure
- Dual-band coverage
- Professional build quality

## 🔧 Hardware Setup

### **1. Install Airspy Software**

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install airspy
```

From source:
```bash
git clone https://github.com/airspy/airspyone_host.git
cd airspyone_host
mkdir build && cd build
cmake ..
make
sudo make install
sudo ldconfig
```

### **2. Test Airspy HF+**

```bash
# Check if device is detected
airspy_info

# Test signal reception
airspy_rx -r /dev/null -f 7100000 -s 912000 -n 1000000
```

## ⚙️ Configuration

### **1. Copy Airspy HF Configuration**

```toml
# PhantomSDR-Plus v2.0.0 Configuration Example - SDRPlay RSP1A
# This configuration is optimized for SDRPlay RSP1A but works with other models aswell just adjust it
# Usage: rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 - | ./spectrumserver --config config.toml

[server]
port=80 # Server port for web interface (80 for HTTP, 443 for HTTPS)
html_root="frontend/dist/" # Path to web interface files
otherusers=1 # Show other users' listening frequencies (1=enabled, 0=disabled)
threads=2 # Number of processing threads (RSP1A benefits from multiple threads)

[websdr]
register_online=false # Register WebSDR on https://sdr-list.xyz (true=public, false=private)
name="My RSP1A WebSDR" # Station name displayed on sdr-list.xyz and web interface
antenna="HF Dipole Array" # Antenna description shown to users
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
# SDRPlay RSP1A optimized settings - HF/VHF coverage
sps=8000000 # Input sample rate (RSP1A: up to 10MHz, 8MHz = 8MHz bandwidth)
fft_size=1048576 # FFT bins for spectral analysis (large for good resolution)
fft_threads=2 # Number of FFT processing threads
brightness_offset=-6 # Waterfall brightness adjustment (RSP1A typically darker)
frequency=4000000 # Center frequency in Hz (4MHz for HF coverage)
signal="iq" # Signal type: "iq" for complex samples (RSP1A provides IQ)
accelerator="opencl" # GPU acceleration recommended for high sample rates
audio_sps=44100 # Audio sample rate for demodulated output (CD quality)
audio_compression="flac" # Audio compression: "flac" (lossless only)
waterfall_size=2048 # Waterfall display width in pixels
waterfall_compression="zstd" # Waterfall compression: "zstd" only
smeter_offset=-10 # S-meter calibration offset in dB (RSP1A specific)

[input.driver]
name="stdin" # Input driver: "stdin" for piped data from rx_sdr
format="s16" # Sample format for RSP1A: s16 (16-bit signed integers)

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
# MW/LW Band (centered at 456kHz)
airspy_rx -r - -f 456000 -s 912000 | ./spectrumserver --config config.toml

# HF Amateur Band (centered at 7.1MHz)
airspy_rx -r - -f 7100000 -s 912000 | ./spectrumserver --config config.toml

# Shortwave Broadcast (centered at 15MHz)
airspy_rx -r - -f 15000000 -s 912000 | ./spectrumserver --config config.toml
```

### **Advanced Options**

```bash
# With gain control
airspy_rx -r - -f 7100000 -s 912000 -g 10 | ./spectrumserver --config config.toml

# With different sample rates
airspy_rx -r - -f 7100000 -s 768000 | ./spectrumserver --config config.toml
airspy_rx -r - -f 7100000 -s 384000 | ./spectrumserver --config config.toml

# With LNA gain
airspy_rx -r - -f 7100000 -s 912000 -l 5 | ./spectrumserver --config config.toml
```

## 🎯 Recommended Settings

### **MW/LW Monitoring**
```toml
sps=912000         # Full sample rate
fft_size=131072    # Good resolution
frequency=456000   # MW center (covers 0-912kHz)
audio_sps=12000    # Narrow for AM
smeter_offset=-12  # Airspy HF+ calibration
```

### **HF Amateur Bands**
```toml
sps=912000         # Full sample rate
fft_size=131072    # Good resolution
frequency=7100000  # 40m band center
audio_sps=12000    # Narrow for SSB/CW
smeter_offset=-12
```

### **Shortwave Broadcast**
```toml
sps=912000         # Full sample rate
fft_size=131072    # Good resolution
frequency=15000000 # 15MHz center
audio_sps=12000    # Narrow for AM
smeter_offset=-12
```

### **VHF Band (60-260MHz)**
```toml
sps=912000         # Full sample rate
fft_size=131072    # Good resolution
frequency=145000000 # 2m band center
audio_sps=48000    # Wide for FM
smeter_offset=-12
```

## 🎛️ Sample Rate Selection

### **Available Sample Rates**
- **912kHz:** Maximum bandwidth (456kHz each side)
- **768kHz:** 384kHz bandwidth
- **384kHz:** 192kHz bandwidth
- **256kHz:** 128kHz bandwidth
- **192kHz:** 96kHz bandwidth

### **Recommended by Use Case**
- **MW/LW:** 912kHz (covers 0-912kHz)
- **HF Amateur:** 912kHz (covers ±456kHz)
- **Narrow monitoring:** 384kHz or 192kHz
- **Low CPU systems:** 192kHz

## 🔧 Gain Control

### **Gain Settings**
```bash
# Overall gain (0-21)
airspy_rx -g 10 ...

# LNA gain (0-14)
airspy_rx -l 5 ...

# Mixer gain (0-15)
airspy_rx -m 10 ...

# VGA gain (0-15)
airspy_rx -v 10 ...

# Combined example
airspy_rx -g 10 -l 5 -m 10 -v 10 ...
```

### **Gain Recommendations**

| Signal Strength | Overall Gain | LNA Gain | Notes |
|----------------|--------------|----------|-------|
| Very Strong | 5-8 | 3-5 | Urban areas |
| Strong | 8-12 | 5-8 | Suburban areas |
| Medium | 12-16 | 8-12 | Rural areas |
| Weak | 16-21 | 12-14 | Remote areas |

## 📊 Frequency Planning

### **HF Coverage (9kHz - 31MHz)**
- **LW:** 148.5-283.5kHz
- **MW:** 526.5-1606.5kHz
- **160m:** 1.8-2.0MHz
- **80m:** 3.5-4.0MHz
- **40m:** 7.0-7.3MHz
- **30m:** 10.1-10.15MHz
- **20m:** 14.0-14.35MHz
- **17m:** 18.068-18.168MHz
- **15m:** 21.0-21.45MHz
- **12m:** 24.89-24.99MHz
- **10m:** 28.0-29.7MHz

### **VHF Coverage (60-260MHz)**
- **4m:** 70-70.5MHz
- **FM Broadcast:** 87.5-108MHz
- **Aircraft:** 108-137MHz
- **2m Amateur:** 144-148MHz
- **PMR:** 446MHz (some models)

## 🐛 Troubleshooting

### **Device Not Detected**
```bash
# Check USB connection
lsusb | grep Airspy

# Check permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Install/reinstall drivers
sudo apt install airspy

# Check device info
airspy_info
```

### **Poor Performance**
```bash
# Check sample rate
airspy_rx -r /dev/null -f 7100000 -s 912000 -n 1000000

# Reduce sample rate
airspy_rx -s 384000 ...

# Check system resources
htop
```

### **No Signal**
```bash
# Check antenna connection
# Verify frequency range
# Adjust gain settings
airspy_rx -g 15 ...

# Test with known strong signal
airspy_rx -f 648000 -s 912000 ...  # MW station
```

### **Overload Issues**
```bash
# Reduce gain
airspy_rx -g 5 ...

# Use attenuator
# Check for nearby transmitters
# Verify antenna system
```

## 🔧 Performance Optimization

### **System Requirements**
- **CPU:** Dual-core minimum, quad-core recommended
- **RAM:** 2GB minimum, 4GB recommended
- **USB:** USB 2.0 (low bandwidth requirements)

### **Optimization Settings**
```toml
# Standard performance
fft_size=131072
waterfall_size=2048
fft_threads=2
accelerator="none"

# High performance
fft_size=262144
waterfall_size=4096
fft_threads=4
accelerator="opencl"
```

## 🎯 Antenna Recommendations

### **HF Antennas**
- **Magnetic loop:** Compact, quiet, good for apartments
- **Wire antennas:** Long wire, end-fed, dipoles
- **Vertical antennas:** Good for DX, requires radials
- **Active antennas:** Good for limited space

### **VHF Antennas**
- **Discone:** Wideband coverage
- **Vertical:** Good for local monitoring
- **Yagi:** Directional, high gain

### **Grounding**
- Good RF ground important for HF
- Reduces noise and improves performance
- Multiple ground rods recommended

## 📊 Applications

### **Shortwave Listening**
- **International broadcasting:** 3-30MHz
- **Ham radio:** Amateur bands
- **Utility stations:** Maritime, aeronautical
- **Time signals:** WWV, CHU, etc.

### **MW/LW DXing**
- **AM broadcasting:** 526.5-1606.5kHz
- **Long wave:** 148.5-283.5kHz
- **Beacon stations:** Navigation beacons
- **Experimental stations:** Various frequencies

### **VHF Monitoring**
- **FM broadcast:** 87.5-108MHz
- **Aircraft communications:** 108-137MHz
- **Amateur radio:** 144-148MHz
- **Public safety:** Various frequencies

## 🎛️ Advanced Features

### **Frequency Memories**
```bash
# Save frequently used frequencies
airspy_rx -f 7100000 -s 912000 ...  # 40m
airspy_rx -f 14200000 -s 912000 ... # 20m
airspy_rx -f 21200000 -s 912000 ... # 15m
```

### **Recording Capability**
```bash
# Record raw samples
airspy_rx -r recording.bin -f 7100000 -s 912000 -n 10000000

# Play back recording
cat recording.bin | ./spectrumserver --config config.toml
```

### **Multiple Devices**
```bash
# Use multiple Airspy devices (if available)
airspy_rx -d 0 -r - -f 7100000 -s 912000 | ./spectrumserver --config config1.toml &
airspy_rx -d 1 -r - -f 14200000 -s 912000 | ./spectrumserver --config config2.toml &
```

## 📊 Performance Expectations

### **User Capacity**
- **912kHz:** 100-200 users
- **384kHz:** 200-300 users
- **192kHz:** 300-400 users

### **CPU Usage**
- **912kHz:** ~20-30% on quad-core
- **384kHz:** ~10-15% on quad-core
- **192kHz:** ~5-10% on quad-core

## 📝 Next Steps

1. **[Antenna Setup](Antenna-Setup)** - Optimize HF antennas
2. **[Performance Tuning](Performance)** - Fine-tune settings
3. **[Public Access](Public-Access)** - Share your HF WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more capabilities

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)