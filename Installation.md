# Installation Guide 🚀

Complete guide to installing PhantomSDR-Plus v2.0.0 on your system.

## 🖥️ System Requirements

### **Minimum Requirements**
- **OS:** Ubuntu 22.04 LTS or Debian Bookworm
- **CPU:** Dual-core processor (Intel i3 or AMD equivalent)
- **RAM:** 2GB (4GB recommended)
- **Storage:** 500MB free space
- **Network:** Stable internet connection

### **Recommended Requirements**
- **OS:** Ubuntu 22.04 LTS
- **CPU:** Quad-core+ processor (Intel i5/i7 or AMD Ryzen 5/7+)
- **RAM:** 8GB+ (for high user counts)
- **GPU:** OpenCL-compatible GPU (optional but recommended)
- **Storage:** 1GB+ free space

### **Supported Operating Systems**
- ✅ **Ubuntu 22.04 LTS** (Primary support)
- ✅ **Debian Bookworm** (Tested)
- ✅ **Fedora** (Community support)
- ❌ **Ubuntu 24.04** (Not supported due to compilation issues)

## 📦 Quick Installation (Recommended)

### **Step 1: Install Runtime Dependencies**

For Ubuntu/Debian:
```bash
sudo apt update
sudo apt install libfftw3-bin libboost-iostreams1.83.0 libzstd1 libflac++10 \
                 libopus0 libliquid1 libcurl4 libgomp1 libgcc-s1 libstdc++6
```

### **Step 2: Install OpenCL Support (Required)**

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

### **Step 3: Download Release**

1. Go to [Releases](https://github.com/Steven9101/PhantomSDR-Plus/releases)
2. Download the latest `phantomsdr-plus-x.x.x-linux-x86_64.tar.gz`
3. Extract the archive:

```bash
tar -xzf phantomsdr-plus-*.tar.gz
cd phantomsdr-plus-*
```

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

Verify OpenCL is working:
```bash
clinfo
```

Run a basic test:
```bash
# Example with RTL-SDR
rtl_sdr -f 100000000 -s 2048000 - | ./spectrumserver --config config.toml
```

## 🔧 Building from Source (Advanced)

### **Install Build Dependencies**

Ubuntu/Debian:
```bash
sudo apt install build-essential cmake pkg-config meson libfftw3-dev \
                 libwebsocketpp-dev libflac++-dev zlib1g-dev libzstd-dev \
                 libboost-all-dev libopus-dev libliquid-dev git psmisc \
                 libclfft-dev ocl-icd-opencl-dev nlohmann-json3-dev
```

Fedora:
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

# Compile
meson compile -C build

# Built binary will be at: ./build/spectrumserver
```

### **Automated Build Script**

```bash
chmod +x *.sh
sudo ./install.sh
```

> ⚠️ **Important:** Restart your terminal after running install.sh


## 🧪 Verify Installation

### **Check Dependencies**
```bash
# Verify OpenCL
clinfo

# Check library dependencies
ldd ./spectrumserver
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

## 📊 Performance Optimization

### **GPU Acceleration**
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

## 🆘 Common Issues

### **OpenCL Not Found**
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