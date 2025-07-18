# Quick Start Guide ⚡

Get PhantomSDR-Plus running in 5 minutes!

## 🚀 5-Minute Setup

### **Step 1: Download & Install (2 minutes)**

```bash
# Download latest release
wget https://github.com/Steven9101/PhantomSDR-Plus/releases/latest/download/phantomsdr-plus-2.0.0-linux-x86_64.tar.gz

# Extract
tar -xzf phantomsdr-plus-*.tar.gz
cd phantomsdr-plus-*

# Install dependencies
sudo apt install libfftw3-bin libboost-iostreams1.83.0 libzstd1 libflac++10 \
                 libopus0 libliquid1 libcurl4 libgomp1 libgcc-s1 libstdc++6 \
                 ocl-icd-libopencl1 libclfft2 rtl-sdr
```

### **Step 2: Configure (1 minute)**

```bash
# Copy config for your SDR
cp config.example.rtlsdr.toml config.toml    # RTL-SDR
# OR
cp config.example.hackrf.toml config.toml    # HackRF
# OR  
cp config-rsp1a.toml config.toml             # SDRPlay

# Edit basic settings
nano config.toml
```

**Quick edits:**
- Change `name="My WebSDR"` to your station name
- Change `operator="YOUR_CALLSIGN"` to your callsign
- Change `grid_locator="JO20KV"` to your location

### **Step 3: Run (1 minute)**

```bash
# RTL-SDR
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml

# HackRF
hackrf_transfer -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml

# SDRPlay
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 - | ./spectrumserver --config config.toml
```

### **Step 4: Access (1 minute)**

Open browser: **http://localhost:9002**

🎉 **Done!** Your WebSDR is running!

## 🎯 Device-Specific Quick Start

### **RTL-SDR (Most Common)**
```bash
# Install RTL-SDR tools
sudo apt install rtl-sdr

# Test device
rtl_test -t

# Configure
cp config.example.rtlsdr.toml config.toml

# Run for 2m amateur band
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml
```

### **HackRF One**
```bash
# Install HackRF tools
sudo apt install hackrf

# Test device
hackrf_info

# Configure
cp config.example.hackrf.toml config.toml

# Run for FM broadcast
hackrf_transfer -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml
```

### **SDRPlay**
```bash
# Install SDRPlay API (download from sdrplay.com)
wget https://www.sdrplay.com/software/SDRplay_RSP_API-Linux-3.x.x.run
chmod +x SDRplay_RSP_API-Linux-3.x.x.run
sudo ./SDRplay_RSP_API-Linux-3.x.x.run

# Install rx_tools
sudo apt install rx-tools

# Configure
cp config-rsp1a.toml config.toml

# Run for HF bands
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 - | ./spectrumserver --config config.toml
```

## 🔧 Common Issues & Quick Fixes

### **"No supported devices found"**
```bash
# Check USB connection
lsusb | grep -i rtl
lsusb | grep -i hackrf
lsusb | grep -i sdrplay

# Fix permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Install device drivers
sudo apt install rtl-sdr hackrf rx-tools
```

### **"Address already in use"**
```bash
# Kill existing process
sudo pkill spectrumserver

# Or use different port
port=9003  # In config.toml
```

### **"Cannot find shared libraries"**
```bash
# Install missing dependencies
sudo apt install libfftw3-bin libboost-iostreams1.83.0 libzstd1 \
                 libflac++10 libopus0 libliquid1 libcurl4

# Check what's missing
ldd ./spectrumserver | grep "not found"
```

### **"OpenCL not available"**
```bash
# Install OpenCL (required for releases)
sudo apt install ocl-icd-libopencl1 libclfft2

# For CPU-only systems
sudo apt install pocl-opencl-icd
```

## 📊 Quick Performance Tips

### **Low-End System**
```toml
# In config.toml
fft_size=65536
waterfall_size=1024
audio_sps=12000
accelerator="none"
```

### **High-End System**
```toml
# In config.toml  
fft_size=262144
waterfall_size=4096
audio_sps=48000
accelerator="opencl"
```

### **Reduce CPU Usage**
```bash
# Lower sample rate
rtl_sdr -s 1024000 ...  # Instead of 2880000

# Reduce threads
threads=1  # In config.toml
```

## 🌐 Quick Network Setup

### **Local Access Only**
```toml
# Default - works immediately
port=9002
```

### **Network Access**
```bash
# Allow through firewall
sudo ufw allow 9002/tcp

# Access from other devices
http://your-server-ip:9002
```

### **Public Access**
```toml
# In config.toml
register_online=true
name="Your Station Name"
hostname="your-domain.com"
```

## 🎛️ Quick Frequency Guide

### **Popular Frequencies to Try**

#### **RTL-SDR**
- **145.500MHz:** 2m amateur repeater
- **100.000MHz:** FM broadcast
- **124.000MHz:** Aircraft communications
- **446.000MHz:** PMR446

#### **HackRF**  
- **98.000MHz:** FM broadcast (20MHz shows entire band)
- **145.000MHz:** 2m amateur band
- **433.920MHz:** ISM band
- **1090.000MHz:** ADS-B aircraft

#### **SDRPlay (HF)**
- **3.650MHz:** 80m amateur band
- **7.100MHz:** 40m amateur band
- **14.200MHz:** 20m amateur band
- **9.400MHz:** Shortwave broadcast

## 📱 Quick Mobile Setup

### **Phone/Tablet Access**
1. Connect phone to same WiFi
2. Open browser
3. Go to: `http://your-server-ip:9002`
4. Works on mobile browsers!

### **Mobile-Friendly Settings**
```toml
# Reduce bandwidth for mobile
waterfall_size=1024
audio_sps=12000
```

## 🔄 Quick Restart Commands

### **Restart PhantomSDR-Plus**
```bash
# Stop current instance
Ctrl+C

# Start again
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml
```

### **Change Frequency**
```bash
# Stop and restart with new frequency
rtl_sdr -f 100000000 -s 2880000 - | ./spectrumserver --config config.toml
```

## 🎯 What's Next?

### **After Quick Start**
1. **[Choose Your SDR](SDR-Setup)** - Detailed setup for your device
2. **[Optimize Performance](Performance)** - Fine-tune settings
3. **[Configure Properly](Configuration)** - Full configuration guide
4. **[Go Public](Public-Access)** - Share your WebSDR

### **Learn More**
- **[FAQ](FAQ)** - Common questions
- **[Troubleshooting](Troubleshooting)** - Fix problems
- **[Community](https://phantomsdr.fun)** - Get help

## 🆘 Need Help?

### **Still Not Working?**
1. **Check [Troubleshooting](Troubleshooting)** - Common solutions
2. **Visit [Community Forum](https://phantomsdr.fun)** - Ask for help
3. **Check [FAQ](FAQ)** - Frequently asked questions

### **What to Include When Asking for Help**
- Your operating system (Ubuntu 22.04, etc.)
- SDR device model
- Error messages (copy/paste full text)
- What you tried already

---

**🚀 Ready to go deeper?** Check out the [Configuration Guide](Configuration) for advanced settings!