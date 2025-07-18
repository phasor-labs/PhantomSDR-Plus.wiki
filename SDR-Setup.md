# RTL-SDR Setup Guide 📡

Complete guide to setting up RTL-SDR dongles with PhantomSDR-Plus.

## 📋 Overview

**RTL-SDR** dongles are the most popular and affordable SDR devices, perfect for getting started with PhantomSDR-Plus.

### **Specifications**
- **Frequency Range:** 24MHz - 1.7GHz (with some gaps, or below 24mhz using direct sampling explained below)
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

```bash
cp config.example.rtlsdr.toml config.toml
```

### **2. Edit Configuration**

```bash
nano config.toml
```

### **3. Key Settings**

```toml
[server]
port=9002
threads=1  # RTL-SDR works well with single thread

[websdr]
name="My RTL-SDR WebSDR"
antenna="Discone Antenna"
operator="YOUR_CALLSIGN"

[input]
sps=2880000        # Sample rate (2.88MHz typical)
fft_size=131072    # FFT bins
frequency=145000000 # Center frequency (145MHz)
signal="iq"        # RTL-SDR provides IQ samples
accelerator="none" # OpenCL optional for RTL-SDR

[input.driver]
name="stdin"
format="u8"        # RTL-SDR uses unsigned 8-bit samples

[input.defaults]
frequency=145500000 # Default display frequency
modulation="FM"     # Default mode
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