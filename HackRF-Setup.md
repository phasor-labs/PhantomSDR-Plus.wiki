# HackRF Setup Guide 🛰️

Complete guide to setting up HackRF One with PhantomSDR-Plus.

## 📋 Overview

**HackRF One** is a powerful wideband SDR transceiver, perfect for high-bandwidth monitoring with PhantomSDR-Plus.

### **Specifications**
- **Frequency Range:** 1MHz - 6GHz
- **Sample Rate:** 2MHz - 20MHz
- **ADC Resolution:** 8-bit
- **Interface:** USB 2.0 (High Speed)
- **Cost:** $350-400 USD

### **Key Features**
- Half-duplex transceiver
- High bandwidth capability
- Open source hardware
- External clock input
- GPIO expansion

## 🔧 Hardware Setup

### **1. Install HackRF Tools**

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install hackrf
```

Fedora:
```bash
sudo dnf install hackrf
```

From source:
```bash
git clone https://github.com/mossmann/hackrf.git
cd hackrf/host
mkdir build && cd build
cmake ..
make && sudo make install
sudo ldconfig
```

### **2. Update Firmware**

```bash
# Check current firmware
hackrf_info

# Update firmware (if needed)
hackrf_spiflash -w hackrf_one_usb.bin
```

### **3. Test HackRF**

```bash
# Check if device is detected
hackrf_info

# Test signal reception
hackrf_transfer -r /dev/null -f 100000000 -s 20000000
```

## ⚙️ Configuration

### **1. Copy SDRPlay Configuration**

```toml
# PhantomSDR-Plus v2.0.0 Configuration Example - HackRF
# This configuration is optimized for HackRF One SDR
# Usage: hackrf_transfer -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml

[server]
port=9002 # Server port for web interface
html_root="frontend/dist/" # Path to web interface files
otherusers=1 # Show other users' listening frequencies (1=enabled, 0=disabled)
threads=2 # Number of processing threads (HackRF benefits from multiple threads)

[websdr]
register_online=false # Register WebSDR on https://sdr-list.xyz (true=public, false=private)
name="My HackRF WebSDR" # Station name displayed on sdr-list.xyz and web interface
antenna="Wideband Antenna" # Antenna description shown to users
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
# HackRF optimized settings - High sample rate capability
sps=20000000 # Input sample rate (HackRF: 2-20MHz, 20MHz = 20MHz bandwidth)
fft_size=1048576 # FFT bins for spectral analysis (large for high sample rates)
brightness_offset=0 # Waterfall brightness adjustment (-50 to +50, negative = darker)
frequency=98000000 # Center frequency in Hz (98MHz for FM broadcast band)
signal="iq" # Signal type: "iq" for complex samples (HackRF provides IQ)
accelerator="opencl" # GPU acceleration recommended for high sample rates
audio_sps=192000 # Audio sample rate for demodulated output (high for wideband)
audio_compression="flac" # Audio compression: "flac" (lossless only)
waterfall_size=2048 # Waterfall display width in pixels
waterfall_compression="zstd" # Waterfall compression: "zstd" only
smeter_offset=0 # S-meter calibration offset in dB

[input.driver]
name="stdin" # Input driver: "stdin" for piped data from hackrf_transfer
format="s8" # Sample format for HackRF: s8 (8-bit signed integers)

[input.defaults]
# Default settings when users first connect
frequency=92400000 # Default frequency to display (92.4MHz FM)
modulation="WBFM" # Default modulation mode: AM, FM, USB, LSB, CW, WBFM

```

### **2. Put it into the Configuration**

```bash
nano config.toml
```

## 🚀 Running PhantomSDR-Plus

### **Basic Usage**

```bash
# FM Broadcast Band (20MHz bandwidth)
hackrf_transfer -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml

# 2m Amateur Band (10MHz bandwidth)
hackrf_transfer -r - -f 145000000 -s 10000000 | ./spectrumserver --config config.toml

# Aircraft Band (8MHz bandwidth)
hackrf_transfer -r - -f 125000000 -s 8000000 | ./spectrumserver --config config.toml
```

### **Advanced Options**

```bash
# With gain control
hackrf_transfer -r - -f 98000000 -s 20000000 -l 32 -g 40 | ./spectrumserver --config config.toml

# Lower sample rate for narrow monitoring
hackrf_transfer -r - -f 145000000 -s 4000000 | ./spectrumserver --config config.toml

# With external clock
hackrf_transfer -r - -f 98000000 -s 20000000 -H | ./spectrumserver --config config.toml
```

## 🎯 Recommended Settings

### **Wideband FM Monitoring**
```toml
sps=20000000       # Full 20MHz bandwidth
fft_size=1048576   # Large FFT for resolution
frequency=98000000 # FM broadcast center
audio_sps=192000   # High audio rate for stereo
accelerator="opencl" # GPU acceleration essential
```

### **Amateur Band Monitoring**
```toml
sps=10000000       # 10MHz bandwidth
fft_size=524288    # Medium FFT size
frequency=145000000 # 2m band center
audio_sps=48000    # Medium audio rate
```

### **Aircraft Band**
```toml
sps=8000000        # 8MHz bandwidth
fft_size=262144    # Smaller FFT for voice
frequency=125000000 # Aircraft band center
audio_sps=12000    # Narrow for AM voice
```

### **Cellular Band**
```toml
sps=20000000       # Full bandwidth
fft_size=1048576   # Large FFT
frequency=900000000 # GSM 900 center
audio_sps=48000    # Medium audio rate
```

## 🔧 Optimization Tips

### **1. Gain Settings**

```bash
# IF gain (0-40dB, default 16)
hackrf_transfer -l 32 ...

# Baseband gain (0-62dB, default 16)
hackrf_transfer -g 40 ...

# RF amp (0 or 14dB, default 0)
hackrf_transfer -a 1 ...

# Combined example
hackrf_transfer -l 32 -g 40 -a 1 ...
```

### **2. Sample Rate Selection**
- **20MHz:** Maximum bandwidth, requires powerful CPU/GPU
- **10MHz:** Good compromise for most uses
- **8MHz:** Good for aircraft, amateur bands
- **4MHz:** Good for narrow band monitoring
- **2MHz:** Minimum rate, very narrow monitoring

### **3. Performance Tuning**

```toml
# For 20MHz sample rate
fft_size=1048576
waterfall_size=4096
fft_threads=4
accelerator="opencl"  # Essential for high rates

# For lower sample rates
fft_size=262144
waterfall_size=2048
fft_threads=2
accelerator="none"
```

## 📊 Frequency Planning

### **Popular Bands for HackRF**

#### **VHF/UHF**
- **88-108MHz:** FM Broadcast (20MHz covers entire band)
- **144-148MHz:** 2m Amateur Band
- **430-440MHz:** 70cm Amateur Band
- **108-137MHz:** Aircraft Communications

#### **UHF/SHF**
- **400-470MHz:** PMR/GMRS/Business
- **800-900MHz:** Cellular/Trunked Radio
- **1.2-1.3GHz:** 23cm Amateur Band
- **2.4GHz:** ISM Band (WiFi, etc.)

### **Bandwidth Considerations**
- **20MHz:** Covers entire FM broadcast band
- **10MHz:** Covers most amateur bands
- **8MHz:** Good for aircraft band
- **4MHz:** Good for narrow band monitoring

## 🐛 Troubleshooting

### **Device Not Found**
```bash
# Check USB connection
lsusb | grep HackRF

# Check permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Install udev rules
sudo cp hackrf.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
```

### **High CPU Usage**
```bash
# Enable GPU acceleration
accelerator="opencl"

# Reduce sample rate
hackrf_transfer -s 10000000 ...

# Increase threads
threads=4
```

### **Poor Performance**
```bash
# Check for USB issues
hackrf_transfer -r /dev/null -s 20000000

# Reduce FFT size
fft_size=524288

# Lower waterfall quality
waterfall_size=2048
```

### **Frequency Drift**
```bash
# Use external clock reference
hackrf_transfer -H ...

# Check temperature
hackrf_info
```

## 🎛️ Advanced Features

### **External Clock Reference**
```bash
# Use external 10MHz reference
hackrf_transfer -H -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml
```

### **Antenna Port Selection**
```bash
# Use different antenna ports (if available)
hackrf_transfer -u 1 ...  # Port 1
hackrf_transfer -u 2 ...  # Port 2
```

### **Multiple HackRF Devices**
```bash
# List devices
hackrf_info

# Use specific device
hackrf_transfer -d <serial> ...
```

## 🌡️ Thermal Management

### **Heat Considerations**
- HackRF can get warm during operation
- Ensure adequate ventilation
- Consider heatsinks for extended use
- Monitor performance for thermal throttling

### **Power Management**
```bash
# Check power consumption
hackrf_info

# Reduce power with lower sample rates
hackrf_transfer -s 4000000 ...
```

## 📊 Performance Expectations

### **System Requirements by Sample Rate**

| Sample Rate | Min CPU | Recommended CPU | GPU Required |
|-------------|---------|-----------------|--------------|
| 2MHz | Dual-core | Dual-core | No |
| 4MHz | Dual-core | Quad-core | No |
| 8MHz | Quad-core | Quad-core | No |
| 10MHz | Quad-core | 6-core | Recommended |
| 20MHz | Quad-core | 6-core | Recommended |

### **Memory Usage**
- **10MHz:** ~200MB RAM
- **20MHz:** ~400MB RAM
- **With OpenCL:** +GPU memory

## 📝 Next Steps

1. **[Antenna Setup](Antenna-Setup)** - Optimize antennas for wideband
2. **[Performance Tuning](Performance)** - GPU acceleration setup
3. **[Public Access](Public-Access)** - Share your wideband WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more capabilities

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)