# SDR Device Setup 📡

Overview of all supported SDR devices and their setup guides.

## 🔍 Choose Your SDR Device

PhantomSDR-Plus supports a wide range of SDR hardware. Select your device below for detailed setup instructions.

## 📊 Device Comparison

| Device | Price | Frequency Range | Sample Rate | ADC Bits | Best For |
|--------|-------|----------------|-------------|----------|----------|
| **RTL-SDR** | $20-40 | 24MHz-1.7GHz* | 3.2MHz | 8-bit | Beginners, VHF/UHF |
| **HackRF One** | $350-400 | 1MHz-6GHz | 20MHz | 8-bit | Wideband, Research |
| **SDRPlay RSP1A** | $120-150 | 1kHz-2GHz | 10MHz | 14-bit | HF/VHF, High DR |
| **RX888 MK2** | $200-250 | 0Hz-200MHz | 64MHz | 16-bit | HF Direct Sampling |
| **Airspy HF+** | $200-250 | 9kHz-31MHz/60-260MHz | 912kHz | 16-bit | HF Specialist |

*RTL-SDR can also receive 0-30MHz with direct sampling mode

## 🏁 Getting Started

### **1. First-Time Users**
**Recommended:** Start with RTL-SDR
- Lowest cost entry point
- Easy to set up
- Great learning platform
- Wide community support

### **2. HF Enthusiasts**
**Recommended:** SDRPlay RSP1A or Airspy HF+
- Excellent HF performance
- High dynamic range
- Professional features
- Good frequency stability

### **3. Wideband Monitoring**
**Recommended:** HackRF One
- Up to 20MHz bandwidth
- Full spectrum coverage
- Research-grade features
- Transmit capability

### **4. Direct Sampling HF**
**Recommended:** RX888 MK2
- Ultra-wide bandwidth
- Direct sampling design
- Excellent for HF DXing
- Professional performance

## 📋 Setup Guides

### **RTL-SDR Dongles**
**[📖 RTL-SDR Setup Guide](RTL-SDR-Setup)**

Popular models: RTL-SDR Blog v3/v4, NooElec NESDR
- **Frequency:** 24MHz-1.7GHz (+ 0-30MHz direct sampling)
- **Sample Rate:** Up to 3.2MHz
- **Best For:** VHF/UHF monitoring, beginners
- **Setup Time:** 15 minutes

### **HackRF One**
**[📖 HackRF Setup Guide](HackRF-Setup)**

Wideband transceiver
- **Frequency:** 1MHz-6GHz
- **Sample Rate:** 2-20MHz
- **Best For:** Wideband monitoring, research
- **Setup Time:** 30 minutes

### **SDRPlay Devices**
**[📖 SDRPlay Setup Guide](SDRPlay-Setup)**

Models: RSP1A, RSP2, RSP2pro, RSPdx, RSPduo
- **Frequency:** 1kHz-2GHz
- **Sample Rate:** Up to 10MHz
- **Best For:** HF/VHF monitoring, high dynamic range
- **Setup Time:** 20 minutes

### **RX888 MK2**
**[📖 RX888 Setup Guide](RX888-Setup)**

Direct sampling SDR
- **Frequency:** 0Hz-200MHz
- **Sample Rate:** Up to 64MHz
- **Best For:** HF direct sampling, wideband HF
- **Setup Time:** 45 minutes

### **Airspy HF+**
**[📖 Airspy HF+ Setup Guide](Airspy-HF-Setup)**

HF specialist receiver
- **Frequency:** 9kHz-31MHz + 60-260MHz
- **Sample Rate:** Up to 912kHz
- **Best For:** HF DXing, shortwave listening
- **Setup Time:** 25 minutes

## 🎯 Quick Setup Summary

### **Step 1: Install PhantomSDR-Plus**
```bash
# Download latest release
wget https://github.com/Steven9101/PhantomSDR-Plus/releases/latest

# Install dependencies
sudo apt install libfftw3-bin libboost-iostreams1.83.0 libzstd1 libflac++10 \
                 libopus0 libliquid1 libcurl4 libgomp1 libgcc-s1 libstdc++6 \
                 ocl-icd-libopencl1 libclfft2
```

### **Step 2: Install SDR Software**
```bash
# RTL-SDR
sudo apt install rtl-sdr

# HackRF
sudo apt install hackrf

# SDRPlay (download from website)
wget https://www.sdrplay.com/software/SDRplay_RSP_API-Linux-3.15.2.run

# RX888 (custom software)
# See RX888 setup guide

# Airspy HF+
sudo apt install airspy
```

### **Step 3: Configure**
```bash
# Copy appropriate config
cp config.example.rtlsdr.toml config.toml     # RTL-SDR
cp config.example.hackrf.toml config.toml     # HackRF
cp config-rsp1a.toml config.toml              # SDRPlay
cp config-rx888mk2.toml config.toml           # RX888
cp config-airspyhf.toml config.toml           # Airspy HF+

# Edit configuration
nano config.toml
```

### **Step 4: Run**
```bash
# RTL-SDR
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml

# HackRF
hackrf_transfer -r - -f 98000000 -s 20000000 | ./spectrumserver --config config.toml

# SDRPlay
rx_sdr -d driver=sdrplay -f 4000000 -s 8000000 - | ./spectrumserver --config config.toml

# RX888
rx888_stream -s 60000000 | ./spectrumserver --config config.toml

# Airspy HF+
airspy_rx -r - -f 456000 -s 912000 | ./spectrumserver --config config.toml
```

## 🔧 Hardware Requirements

### **Minimum System Requirements**
- **CPU:** Dual-core processor
- **RAM:** 2GB
- **USB:** USB 2.0 port
- **OS:** Ubuntu 22.04 or Debian Bookworm

### **Recommended by Sample Rate**
| Sample Rate | CPU | RAM | GPU |
|-------------|-----|-----|-----|
| <5MHz | Dual-core | 4GB | Optional |
| 5-10MHz | Quad-core | 6GB | Recommended |
| 10-20MHz | 6-core | 8GB | Required |
| 20MHz+ | 8-core | 16GB | Required |

## 🎛️ Feature Comparison

### **Frequency Coverage**
- **HF (0-30MHz):** RX888 MK2, Airspy HF+, SDRPlay, RTL-SDR (direct sampling)
- **VHF (30-300MHz):** All devices
- **UHF (300MHz-3GHz):** RTL-SDR, HackRF, SDRPlay
- **Microwave (3GHz+):** HackRF only

### **Dynamic Range**
1. **SDRPlay RSP1A:** >100dB (14-bit ADC)
2. **RX888 MK2:** >90dB (16-bit ADC)
3. **Airspy HF+:** >90dB (16-bit ADC)
4. **RTL-SDR:** ~50dB (8-bit ADC)
5. **HackRF:** ~50dB (8-bit ADC)

### **Bandwidth**
1. **RX888 MK2:** Up to 64MHz
2. **HackRF:** Up to 20MHz
3. **SDRPlay:** Up to 10MHz
4. **RTL-SDR:** Up to 3.2MHz
5. **Airspy HF+:** Up to 912kHz

## 🌟 Recommended Setups

### **Budget Setup ($20-40)**
- **Device:** RTL-SDR Blog v3
- **Antenna:** Simple dipole or discone
- **Use Case:** VHF/UHF monitoring, learning

### **Amateur Radio Setup ($120-150)**
- **Device:** SDRPlay RSP1A
- **Antenna:** HF dipole array + VHF/UHF vertical
- **Use Case:** HF DXing, amateur bands

### **Wideband Setup ($350-400)**
- **Device:** HackRF One
- **Antenna:** Wideband discone
- **Use Case:** Spectrum analysis, research

### **Professional Setup ($200-250)**
- **Device:** RX888 MK2
- **Antenna:** Professional HF array
- **Use Case:** HF monitoring, DXing

## 🔍 Troubleshooting

### **Device Not Detected**
1. Check USB connection
2. Install device drivers
3. Check permissions
4. Try different USB port

### **Poor Performance**
1. Reduce sample rate
2. Enable GPU acceleration
3. Check system resources
4. Optimize configuration

### **No Signal**
1. Check antenna connection
2. Verify frequency range
3. Adjust gain settings
4. Check for interference

## 📚 Additional Resources

- **[Installation Guide](Installation)** - System setup
- **[Configuration Guide](Configuration)** - Config file reference
- **[Performance Tuning](Performance)** - Optimization tips
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[FAQ](FAQ)** - Frequently asked questions

## 📝 Next Steps

1. **Choose your SDR** from the list above
2. **Follow the setup guide** for your specific device
3. **Configure PhantomSDR-Plus** with appropriate settings
4. **Test your setup** with known signals
5. **Optimize performance** for your system

---

**Need help choosing?** Ask on the [Community Forum](https://phantomsdr.fun)