# SDRPlay Setup Guide 🎛️

Complete guide to setting up SDRPlay devices with PhantomSDR-Plus.

## 📋 Overview

**SDRPlay** devices are professional-grade SDR receivers with excellent dynamic range and performance.

### **Supported Models**
- **RSP1A:** 1kHz - 2GHz, 14-bit ADC
- **RSP2/RSP2pro:** 1kHz - 2GHz, Multiple antennas
- **RSPdx:** 1kHz - 2GHz, HDR mode
- **RSPduo:** 1kHz - 2GHz, Dual tuner

### **Key Features**
- High dynamic range (>100dB)
- 14-bit ADC resolution
- Hardware AGC
- Bias-T support
- Professional software suite

## 🔧 Hardware Setup

### **1. Install SDRPlay API**

Download from [SDRPlay website](https://www.sdrplay.com/downloads/):

```bash
# For Ubuntu/Debian
wget https://www.sdrplay.com/software/SDRplay_RSP_API-Linux-3.15.2.run
chmod +x SDRplay_RSP_API-Linux-3.15.2.run
sudo ./SDRplay_RSP_API-Linux-3.15.2.run
```

### **2. Install rx_sdr Tools**

```bash
sudo apt update
sudo apt install rx-tools
```

Or build from source:
```bash
git clone https://github.com/rxseger/rx_tools.git
cd rx_tools
mkdir build && cd build
cmake ..
make && sudo make install
```

### **3. Test SDRPlay**

```bash
# Check if device is detected
rx_sdr -l

# Test signal reception
rx_sdr -d driver=sdrplay -f 100000000 -s 2000000 -n 1000000 test.bin
```

## ⚙️ Configuration

### **1. Copy SDRPlay Configuration**

```bash
cp config-rsp1a.toml config.toml
```

### **2. Edit Configuration**

```bash
nano config.toml
```

### **3. Key Settings**

```toml
[server]
port=80  # Different port for SDRPlay
threads=2

[websdr]
name="My SDRPlay WebSDR"
antenna="HF Dipole Array"
operator="YOUR_CALLSIGN"

[input]
sps=8000000        # Sample rate (up to 10MHz)
fft_size=1048576   # Large FFT for good resolution
frequency=4000000  # Center frequency (4MHz for HF)
signal="iq"        # SDRPlay provides IQ samples
accelerator="opencl" # Recommended for performance
smeter_offset=-10  # SDRPlay specific calibration

[input.driver]
name="stdin"
format="s16"       # SDRPlay uses 16-bit samples

[input.defaults]
frequency=3645000  # Default display frequency
modulation="LSB"   # Default mode for HF
```

## 🚀 Running PhantomSDR-Plus

### **Basic Usage**

```bash
# HF Bands (8MHz bandwidth)
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 - | ./spectrumserver --config config.toml

# VHF/UHF (6MHz bandwidth)
rx_sdr -d driver=sdrplay -f 145000000 -s 6000000 - | ./spectrumserver --config config.toml

# FM Broadcast (2MHz bandwidth)
rx_sdr -d driver=sdrplay -f 98000000 -s 2000000 - | ./spectrumserver --config config.toml
```

### **Advanced Options**

```bash
# With gain control
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 - | ./spectrumserver --config config.toml

# With different IF gain
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -G 40 - | ./spectrumserver --config config.toml

# With bias-T enabled
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -T - | ./spectrumserver --config config.toml
```

## 🎯 Recommended Settings

### **HF Monitoring (0-30MHz)**
```toml
sps=8000000        # 8MHz bandwidth
fft_size=1048576   # High resolution
frequency=4000000  # 4MHz center
audio_sps=12000    # Narrow for HF
smeter_offset=-10  # SDRPlay calibration
```

### **VHF/UHF Monitoring**
```toml
sps=6000000        # 6MHz bandwidth
fft_size=524288    # Medium resolution
frequency=145000000 # 2m band center
audio_sps=48000    # Wide for FM
smeter_offset=-10
```

### **Shortwave Broadcast**
```toml
sps=4000000        # 4MHz bandwidth
fft_size=524288    # Good resolution
frequency=15000000 # 15MHz center
audio_sps=12000    # Narrow for AM/SSB
smeter_offset=-8
```

## 🔧 Device-Specific Settings

### **RSP1A**
```bash
# Basic usage
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40

# With bias-T for active antenna
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -T

# Lower gain for strong signals
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 20
```

### **RSP2/RSP2pro**
```bash
# Antenna A
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -A A

# Antenna B
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -A B

# Hi-Z antenna port
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -A H
```

### **RSPdx**
```bash
# HDR mode for strong signals
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40 -H

# Normal mode
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 -g 40
```

## 📊 Gain Management

### **RF Gain Settings**
```bash
# List available gains
rx_sdr -d driver=sdrplay -g list

# Manual RF gain (0-59dB)
rx_sdr -d driver=sdrplay -g 40 ...

# AGC mode
rx_sdr -d driver=sdrplay -g 0 ...
```

### **IF Gain Settings**
```bash
# Manual IF gain (20-59dB)
rx_sdr -d driver=sdrplay -G 40 ...

# Automatic IF gain
rx_sdr -d driver=sdrplay -G 0 ...
```

### **Recommended Gain Values**

| Signal Strength | RF Gain | IF Gain | Notes |
|----------------|---------|---------|-------|
| Very Strong | 10-20 | 20-30 | Urban areas, nearby transmitters |
| Strong | 20-30 | 30-40 | Suburban areas |
| Medium | 30-40 | 40-50 | Rural areas |
| Weak | 40-50 | 50-59 | Remote areas, weak signals |

## 🐛 Troubleshooting

### **Device Not Found**
```bash
# Check if API is installed
ls /usr/local/lib/libsdrplay_api.so*

# Check device detection
rx_sdr -d driver=sdrplay -l

# Restart API service
sudo systemctl restart sdrplay
```

### **Poor Performance**
```bash
# Check sample rate
rx_sdr -d driver=sdrplay -f 4000000 -s 2000000 -n 1000000 test.bin

# Reduce sample rate
rx_sdr -d driver=sdrplay -s 4000000 ...

# Check USB connection
lsusb | grep SDRplay
```

### **Overload/Distortion**
```bash
# Reduce RF gain
rx_sdr -d driver=sdrplay -g 20 ...

# Enable AGC
rx_sdr -d driver=sdrplay -g 0 ...

# Use HDR mode (RSPdx)
rx_sdr -d driver=sdrplay -H ...
```

### **Frequency Drift**
```bash
# Check temperature
# SDRPlay devices have good frequency stability

# Use external reference (if available)
rx_sdr -d driver=sdrplay -X ...
```

## 🎛️ Advanced Features

### **Bias-T Support**
```bash
# Enable bias-T for active antennas
rx_sdr -d driver=sdrplay -T ...

# Typical bias-T applications:
# - Active GPS antennas
# - LNA powered antennas
# - Upconverters
```

### **Multiple Antenna Ports**
```bash
# RSP2/RSP2pro antenna selection
rx_sdr -d driver=sdrplay -A A ...  # Antenna A
rx_sdr -d driver=sdrplay -A B ...  # Antenna B
rx_sdr -d driver=sdrplay -A H ...  # Hi-Z port
```

### **Notch Filters**
```bash
# FM notch filter
rx_sdr -d driver=sdrplay -F ...

# DAB notch filter
rx_sdr -d driver=sdrplay -D ...
```

## 📊 Performance Optimization

### **System Requirements**

| Sample Rate | Min CPU | Recommended CPU | RAM |
|-------------|---------|-----------------|-----|
| 2MHz | Dual-core | Dual-core | 2GB |
| 4MHz | Dual-core | Quad-core | 4GB |
| 6MHz | Quad-core | Quad-core | 4GB |
| 8MHz | Quad-core | 6-core | 6GB |
| 10MHz | 6-core | 8-core | 8GB |

### **Optimization Settings**
```toml
# For high sample rates
fft_size=1048576
waterfall_size=4096
fft_threads=4
accelerator="opencl"

# For lower sample rates
fft_size=262144
waterfall_size=2048
fft_threads=2
accelerator="none"
```

## 🌐 Popular Applications

### **HF DXing**
- **Frequency:** 3-30MHz
- **Bandwidth:** 4-8MHz
- **Antenna:** HF dipole/loop
- **Gain:** Medium (30-40dB)

### **VHF/UHF Monitoring**
- **Frequency:** 144-148MHz, 430-440MHz
- **Bandwidth:** 4-6MHz
- **Antenna:** Vertical/Yagi
- **Gain:** Medium-High (40-50dB)

### **Shortwave Broadcast**
- **Frequency:** 3-30MHz
- **Bandwidth:** 4-8MHz
- **Antenna:** Long wire/loop
- **Gain:** Medium (30-40dB)

### **Weather Satellites**
- **Frequency:** 137-138MHz
- **Bandwidth:** 2-4MHz
- **Antenna:** QFH/Turnstile
- **Gain:** High (45-55dB)

## 📝 Next Steps

1. **[Antenna Setup](Antenna-Setup)** - Optimize antennas for your bands
2. **[Performance Tuning](Performance)** - Fine-tune for your system
3. **[Public Access](Public-Access)** - Share your professional WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more capabilities

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)