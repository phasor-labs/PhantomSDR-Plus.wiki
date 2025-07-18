# Performance Guide 🚀

## 📊 User Bandwidth

Each user consumes approximately **400kbps** bandwidth.

## 🔧 Key Settings

### **Main Performance Settings**
```toml
[server]
threads=4           # Set to your CPU core count
fft_threads=4       # Usually same as threads

[input]
fft_size=131072     # 65536 (fast), 131072 (balanced), 262144+ (high quality)
waterfall_size=2048 # 1024 (low bandwidth), 2048 (balanced), 4096+ (high quality)
accelerator="opencl" # "opencl" for GPU, "none" for CPU only
```

## 🎮 GPU Acceleration

### **OpenCL Setup**
```bash
# Install OpenCL (required for pre-built releases)
sudo apt install ocl-icd-libopencl1 libclfft2

# Test if working
clinfo
```

GPU acceleration helps with high sample rates (10MHz+) and many users.

## 📊 Performance Expectations

### **Sample Rate vs Users**
| Sample Rate | Max Users | Notes |
|-------------|-----------|-------|
| 1-5MHz | 200+ | CPU sufficient |
| 5-15MHz | 100+ | GPU recommended |
| 15-30MHz | 50+ | GPU recommended |
| 30MHz+ | 25+ | GPU helpful |

### **User Capacity Planning**
- **10 users:** 4Mbps bandwidth needed
- **50 users:** 20Mbps bandwidth needed
- **100 users:** 40Mbps bandwidth needed
- **200 users:** 80Mbps bandwidth needed

## 🔧 Quick Optimization

### **High CPU Usage?**
- Reduce `fft_size` to 65536
- Enable `accelerator="opencl"`
- Reduce sample rate

### **High Bandwidth Usage?**
- Reduce `waterfall_size` to 1024
- Reduce `audio_sps` to 12000
- Limit max users in `[limits]` section

### **Low Performance?**
- Increase `threads` to match CPU cores
- Use `accelerator="opencl"` 
- Increase `fft_size` for better quality

## 📊 System Requirements

### **Basic Setup**
- **CPU:** Dual-core
- **RAM:** 4GB
- **Network:** 10Mbps
- **Users:** 10-25

### **High Performance Setup**
- **CPU:** 6+ cores
- **RAM:** 16GB+
- **GPU:** OpenCL support
- **Network:** 100Mbps+
- **Users:** 100-200+

---

**Need help?** Check [Configuration](Configuration) for detailed settings or [Troubleshooting](Troubleshooting) for common issues.