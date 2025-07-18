# Installation Guide 🚀

Complete guide to installing PhantomSDR-Plus v2.0.0 on your system.

## 🖥️ System Requirements

### **Minimum Requirements**
- **OS:** Ubuntu 22.04 LTS, Debian Bookworm, or Raspberry Pi OS
- **CPU:** Dual-core processor (Intel i3, AMD equivalent, or ARM Cortex-A72+)
- **RAM:** 2GB (4GB recommended)
- **Storage:** 500MB free space
- **Network:** Stable internet connection

### **Recommended Requirements**
- **OS:** Ubuntu 22.04 LTS or Raspberry Pi OS (64-bit)
- **CPU:** Quad-core+ processor (Intel i5/i7, AMD Ryzen 5/7+, or ARM Cortex-A78+)
- **RAM:** 8GB+ (for high user counts)
- **GPU:** OpenCL-compatible GPU (optional but recommended for x86_64)
- **Storage:** 1GB+ free space

### **Supported Operating Systems**
- ✅ **Ubuntu 22.04 LTS** (Primary support - x86_64)
- ✅ **Debian Bookworm** (Tested - x86_64)
- ✅ **Raspberry Pi OS (64-bit)** (ARM64 support)

## 📦 Quick Installation (Recommended)

### 🖥️ **x86_64 Systems (Intel/AMD)**

#### **Step 1: Install Runtime Dependencies**

For Ubuntu/Debian:
```bash
sudo apt update
sudo apt install libfftw3-bin libboost-iostreams1.74.0 libzstd1 libflac++6v5 \
                 libopus0 libliquid1 libcurl4-openssl-dev libgomp1 libgcc-s1 libstdc++6
```

#### **Step 2: Install OpenCL Support (Required)**

```bash
# Base OpenCL libraries (required)
sudo apt install ocl-icd-libopencl1 libclfft2

# For CPU-based OpenCL (if no GPU available)
sudo apt install pocl-opencl-icd

# For NVIDIA GPUs
sudo apt install nvidia-opencl-icd-xxx  # Replace xxx with your driver version

# For AMD GPUs
sudo apt install mesa-opencl-icd
```

#### **Step 3: Download Release**

1. Go to [Releases](https://github.com/Steven9101/PhantomSDR-Plus/releases)
2. Download the latest `phantomsdr-plus-2.0.0-opencl-linux-x86_64`
3. Extract the archive:

```bash
tar -xzf phantomsdr-plus-2.0.0-opencl-linux-x86_64.tar.gz
cd phantomsdr-plus-2.0.0-opencl-linux-x86_64
```

---

### 🍓 **Raspberry Pi Systems (ARM64)**

#### **Step 1: Install Runtime Dependencies**

For **Raspberry Pi OS (64-bit)** and **ARM64**:
```bash
sudo apt update
sudo apt install libfftw3-single3 libboost-iostreams1.74.0 libzstd1 libopus0 \
                 libliquid1 libcurl4-openssl-dev libgomp1 libgcc-s1 libstdc++6 \
                 libflac-dev
```

#### **Step 2: Download ARM Release**

1. Go to [Releases](https://github.com/Steven9101/PhantomSDR-Plus/releases)
2. Download the appropriate ARM release:
   - **ARM64 (Pi 4/5):** `phantomsdr-plus-2.0.0-release-linux-arm64.tar.gz`
3. Extract the archive:

```bash
tar -xzf phantomsdr-plus-2.0.0-release-linux-arm64.tar.gz
cd phantomsdr-plus-2.0.0-release-linux-arm64
```

#### **🍓 Raspberry Pi Specific Features:**
- 🔥 **ARM-optimized binaries** for maximum performance
- 🌡️ **CPU temperature monitoring** with automatic warnings
- 🔋 **Lower power consumption** compared to x86_64
- 🛡️ **Automatic thermal throttling detection**
- 🚫 **No OpenCL dependency** (most ARM devices lack compatible GPUs)

#### **⚡ Performance Tips for Raspberry Pi:**
- 🧊 **Use active cooling** (heatsink + fan recommended)
- 🔌 **Ensure adequate power supply** (3A minimum for Pi 4, 5A for Pi 5)
- 💾 **Use fast SD card** (Class 10 or better, A2 rating preferred)
- 🌡️ **Monitor temperature:** `vcgencmd measure_temp`

---

### **Step 4: Configure for Your SDR**

1. Copy the example configuration:
```bash
cp config.example.toml config.toml
```

2. Edit the configuration:
```bash
nano config.toml
```

3. See [SDR Setup Guides](SDR-Setup) for device-specific configuration

### **Step 5: Test Installation**

For **x86_64 systems**, verify OpenCL is working:
```bash
clinfo
```

For **Raspberry Pi**, use the convenient start script:
```bash
./start.sh
```

For **all systems**, run a basic test:
```bash
# Example with RTL-SDR
rtl_sdr -f 100000000 -s 2048000 - | ./spectrumserver --config config.toml
```

## 🔧 Building from Source (Advanced)

### **Install Build Dependencies**

#### **x86_64 Ubuntu/Debian:**
```bash
sudo apt install build-essential cmake pkg-config meson ninja-build git \
                 libfftw3-dev libwebsocketpp-dev libflac++-dev zlib1g-dev libzstd-dev \
                 libboost-all-dev libopus-dev libliquid-dev libcurl4-openssl-dev \
                 libclfft-dev ocl-icd-opencl-dev libfec-dev nlohmann-json3-dev \
                 patchelf nodejs npm
```

#### **Raspberry Pi (ARM64):**
```bash
sudo apt install build-essential cmake pkg-config meson ninja-build git \
                 libfftw3-dev libwebsocketpp-dev libflac++-dev zlib1g-dev libzstd-dev \
                 libboost-all-dev libopus-dev libliquid-dev libcurl4-openssl-dev \
                 libfec-dev nlohmann-json3-dev patchelf

# Install Node.js 20 LTS for frontend builds
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
```

#### **Fedora:**
```bash
sudo dnf install g++ meson cmake fftw3-devel websocketpp-devel flac-devel \
                 zlib-devel boost-devel libzstd-devel opus-devel \
                 liquid-dsp-devel git
```

### **Build Process**

```bash
# Clone repository
git clone --recursive https://github.com/Steven9101/PhantomSDR-Plus.git
cd PhantomSDR-Plus

# Configure build
meson build --optimization 3

# For ARM builds, add architecture flags
meson build --optimization 3 -Dc_args='-march=armv8-a' -Dcpp_args='-march=armv8-a'

# Compile
meson compile -C build

# Built binary will be at: ./build/spectrumserver
```

### **Automated Build Script**

For **x86_64**:
```bash
chmod +x *.sh
sudo ./install.sh
```


> ⚠️ **Important:** Restart your terminal after running install.sh

## 🧪 Verify Installation

### **Check Dependencies**
```bash
# For x86_64 - Verify OpenCL
clinfo

# For all systems - Check library dependencies
ldd ./spectrumserver

# For Raspberry Pi - Check CPU temperature
vcgencmd measure_temp
```

### **Test Configuration**
```bash
# Test configuration file
./spectrumserver --config config.toml --test-config
```

## 🌐 Web Interface Setup

### **Frontend Dependencies**
The web interface is pre-built in releases. For development:

```bash
cd frontend
npm install
npm run build
```

### **Default URLs**
- **Local:** http://localhost:9002
- **Network:** http://your-server-ip:9002

## 🔧 Post-Installation Configuration

### **Firewall Setup**
```bash
# Allow web interface port
sudo ufw allow 9002/tcp

# For public access
sudo ufw allow from any to any port 9002
```

### **🍓 Raspberry Pi Specific Configuration**


#### **Monitor System Health:**
```bash
# Create a monitoring script
cat > monitor.sh << 'EOF'
#!/bin/bash
while true; do
    echo "CPU Temp: $(vcgencmd measure_temp)"
    echo "CPU Freq: $(vcgencmd measure_clock arm)"
    echo "Throttling: $(vcgencmd get_throttled)"
    echo "Memory: $(free -h | grep Mem)"
    echo "---"
    sleep 5
done
EOF
chmod +x monitor.sh
```

## 📊 Performance Optimization

### **GPU Acceleration (x86_64 only)**
```bash
# Verify OpenCL devices
clinfo

# Enable in config.toml
accelerator="opencl"
```

### **Memory Settings**
```bash
# Increase shared memory (if needed)
echo 'kernel.shmmax = 268435456' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### **🍓 Raspberry Pi Optimization**
```bash
# Set performance governor
echo 'performance' | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```

## 🆘 Common Issues

### **OpenCL Not Found (x86_64)**
```bash
# Install OpenCL runtime
sudo apt install ocl-icd-libopencl1 libclfft2

# For CPU fallback
sudo apt install pocl-opencl-icd
```

### **Library Missing**
```bash
# Check missing libraries
ldd ./spectrumserver | grep "not found"

# Install missing packages
sudo apt install <missing-package>
```

### **Permission Denied**
```bash
# Make executable
chmod +x spectrumserver

# Check file permissions
ls -la spectrumserver
```

### **🍓 Raspberry Pi Specific Issues**


#### **Power Supply Issues**
```bash
# Check for under-voltage
vcgencmd get_throttled

# 0x0 = OK, anything else indicates power issues
# Use a higher capacity power supply (3A+ for Pi 4, 5A+ for Pi 5)
```


## 🔄 Updating

### **From Release**
1. Download new release
2. Backup your `config.toml`
3. Extract new version
4. Copy back your configuration
5. Restart PhantomSDR-Plus

### **From Source**
```bash
git pull origin main
git submodule update --recursive
meson compile -C build
```

## 📝 Next Steps

1. **[Configure Your SDR](SDR-Setup)** - Set up your specific hardware
2. **[First Run](First-Run)** - Launch and test your WebSDR
3. **[Performance Tuning](Performance)** - Optimize for your system
4. **[Public Access](Public-Access)** - Share your WebSDR with the world

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)

## 🏗️ Architecture-Specific Notes

### **🖥️ x86_64 Features:**
- **OpenCL GPU acceleration** for enhanced performance
- **Full optimization** for desktop/server environments
- **All audio codecs** and DSP features included
- **Maximum performance** for high user counts

---

**🎉 Enjoy your PhantomSDR-Plus installation!** 🎉