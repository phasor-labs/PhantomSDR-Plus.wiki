# Configuration Guide ⚙️

Complete guide to configuring PhantomSDR-Plus v2.0.0 for optimal performance.

## 📋 Overview

PhantomSDR-Plus uses TOML configuration files for all settings. This guide covers all available options and best practices.

## 🗂️ Configuration Structure

### **Main Configuration File**
- `config.toml` - Primary configuration file
- `config.example.toml` - Template for new installations

### **Device-Specific Examples**
- `config.example.rtlsdr.toml` - RTL-SDR dongles
- `config.example.hackrf.toml` - HackRF One
- `config-rsp1a.toml` - SDRPlay RSP1A
- `config-rx888mk2.toml` - RX888 MK2
- `config-airspyhf.toml` - Airspy HF+

## 🖥️ Server Configuration

### **[server] Section**

```toml
[server]
port=9002                    # Web server port
html_root="frontend/dist/"   # Path to web interface files
otherusers=1                 # Show other users (1=enabled, 0=disabled)
threads=4                    # Number of processing threads
```

#### **Port Selection**
- **9002:** Default port
- **80:** HTTP (requires root/sudo)
- **443:** HTTPS (requires SSL setup)
- **8080:** Alternative HTTP port

#### **Thread Configuration**
- **Single-core:** `threads=1`
- **Dual-core:** `threads=2`
- **Quad-core:** `threads=4`
- **8+ cores:** `threads=6-8`

## 🌐 WebSDR Configuration

### **[websdr] Section**

```toml
[websdr]
register_online=false                      # Register on sdr-list.xyz
name="My WebSDR Station"                   # Station name
antenna="Dipole Array"                     # Antenna description
grid_locator="JO20KV"                      # Grid locator (4-6 chars)
hostname=""                                # Domain name (optional)
operator="YOUR_CALLSIGN"                   # Operator callsign
email="your.email@example.com"             # Contact email
callsign_lookup_url="https://www.qrz.com/db/" # Callsign lookup URL
chat_enabled=true                          # Enable chat (new in v2.0.0)
```

#### **Registration Settings**
- **`register_online=true`:** Public listing on sdr-list.xyz
- **`register_online=false`:** Private WebSDR

#### **Grid Locator**
- **4 characters:** General area (e.g., "JO20")
- **6 characters:** More precise (e.g., "JO20KV")
- **8 characters:** Very precise (e.g., "JO20KV89")

## 📊 Connection Limits

### **[limits] Section**

```toml
[limits]
audio=1000      # Maximum audio connections
waterfall=1000  # Maximum waterfall connections  
events=1000     # Maximum event connections
```

#### **Recommended Values**
- **Small server:** `audio=50, waterfall=100, events=100`
- **Medium server:** `audio=200, waterfall=500, events=500`
- **Large server:** `audio=1000, waterfall=2000, events=2000`

## 📡 Input Configuration

### **[input] Section**

```toml
[input]
sps=2048000                 # Input sample rate
fft_size=131072            # FFT bins
brightness_offset=0         # Waterfall brightness
frequency=100000000         # Center frequency (Hz)
signal="iq"                # Signal type: "iq" or "real"
accelerator="opencl"        # GPU acceleration
audio_sps=48000            # Audio sample rate
audio_compression="flac"    # Audio compression
waterfall_size=2048        # Waterfall width
waterfall_compression="zstd" # Waterfall compression
smeter_offset=0            # S-meter calibration
```

#### **Sample Rate (sps)**
- **RTL-SDR:** 1024000-3200000
- **HackRF:** 2000000-20000000
- **SDRPlay:** 2000000-10000000
- **RX888:** 60000000-64000000

#### **FFT Size**
- **Small:** 32768, 65536
- **Medium:** 131072, 262144
- **Large:** 524288, 1048576
- **Huge:** 2097152, 4194304

#### **Signal Types**
- **"iq":** Complex samples (most SDRs)
- **"real":** Real samples (direct sampling)

#### **Accelerator Options**
- **"none":** CPU only
- **"opencl":** OpenCL GPU acceleration
- **"cuda":** CUDA GPU acceleration (if available, not in the prereleases)

## 🎚️ Driver Configuration

### **[input.driver] Section**

```toml
[input.driver]
name="stdin"    # Input driver
format="u8"     # Sample format
```

#### **Driver Types**
- **"stdin":** Piped input from SDR software

#### **Sample Formats**
- **"u8":** 8-bit unsigned (RTL-SDR)
- **"s8":** 8-bit signed (HackRF)
- **"s16":** 16-bit signed (SDRPlay, RX888)
- **"f32":** 32-bit float (GNU Radio)

## 🎯 Default Settings

### **[input.defaults] Section**

```toml
[input.defaults]
frequency=100000000  # Default frequency when users connect
modulation="FM"      # Default modulation mode
```

#### **Modulation Types**
- **"AM":** Amplitude Modulation
- **"FM":** Frequency Modulation (narrow)
- **"WBFM":** Wideband FM (broadcast)
- **"USB":** Upper Side Band
- **"LSB":** Lower Side Band
- **"CW":** Continuous Wave

## 🎨 Advanced Settings

### **FFT Threads**
```toml
fft_threads=4  # Number of FFT processing threads
```

### **Brightness Control**
```toml
brightness_offset=0  # Waterfall brightness (-50 to +50)
```
- **Negative values:** Darker waterfall
- **Positive values:** Brighter waterfall

### **S-Meter Calibration**
```toml
smeter_offset=0  # S-meter offset in dB
```

## 🖼️ UI Customization (v2.0.0)

### **Custom Background**
Place a `background.jpg` or `background.png` file in `frontend/dist/assets/` to customize the UI background.

### **Chat Configuration**
```toml
chat_enabled=true  # Enable/disable chat without rebuilding frontend
```

## 📝 Example Configurations

### **RTL-SDR Amateur Radio**
```toml
[server]
port=9002
threads=1

[websdr]
register_online=false
name="Amateur Radio WebSDR"
antenna="2m/70cm Dual Band"
operator="YOUR_CALL"

[input]
sps=2880000
fft_size=131072
frequency=145000000
signal="iq"
accelerator="none"
audio_sps=12000

[input.driver]
name="stdin"
format="u8"

[input.defaults]
frequency=145500000
modulation="FM"
```

### **HackRF Wideband**
```toml
[server]
port=9002
threads=4

[websdr]
register_online=true
name="Wideband Scanner"
antenna="Discone"
operator="YOUR_CALL"

[input]
sps=20000000
fft_size=1048576
frequency=98000000
signal="iq"
accelerator="opencl"
audio_sps=192000

[input.driver]
name="stdin"
format="s8"

[input.defaults]
frequency=92400000
modulation="WBFM"
```

### **SDRPlay HF**
```toml
[server]
port=80
threads=2

[websdr]
register_online=true
name="HF WebSDR"
antenna="HF Dipole Array"
operator="YOUR_CALL"

[input]
sps=8000000
fft_size=1048576
frequency=4000000
signal="iq"
accelerator="opencl"
audio_sps=12000
smeter_offset=-10

[input.driver]
name="stdin"
format="s16"

[input.defaults]
frequency=3645000
modulation="LSB"
```

## 🔧 Performance Tuning

### **Low-End Systems**
```toml
fft_size=65536
waterfall_size=1024
audio_sps=12000
fft_threads=2
accelerator="none"
```

### **High-End Systems**
```toml
fft_size=1048576
waterfall_size=4096
audio_sps=192000
fft_threads=8
accelerator="opencl"
```

## 🌐 Public WebSDR Settings

### **Registration Configuration**
```toml
[websdr]
register_online=true
name="Descriptive Station Name"
antenna="Detailed Antenna Info"
grid_locator="JO20KV"
hostname="your-domain.com"
operator="YOUR_CALLSIGN"
email="contact@your-domain.com"
```

### **Firewall Configuration**
```bash
# Allow WebSDR port
sudo ufw allow 9002/tcp

# For HTTP
sudo ufw allow 80/tcp

# For HTTPS
sudo ufw allow 443/tcp
```

## 🔍 Validation

### **Test Configuration**
```bash
# Check configuration syntax
./spectrumserver --config config.toml --test-config

# Validate with actual SDR
rtl_sdr -f 100000000 -s 2048000 -n 1000000 - | ./spectrumserver --config config.toml
```

## 📊 Monitoring

### **Log Files**
```bash
# Run with logging
./spectrumserver --config config.toml 2>&1 | tee phantomsdr.log

# Monitor log file
tail -f phantomsdr.log
```

### **Performance Metrics**
- Monitor CPU usage with `htop`
- Check GPU usage with `nvidia-smi` or `clinfo`
- Monitor network usage with `iftop`

## 🆘 Common Issues

### **Configuration Errors**
- **Invalid TOML syntax:** Check brackets, quotes, and commas
- **Missing sections:** Ensure all required sections exist
- **Type mismatches:** Numbers vs strings

### **Performance Issues**
- **High CPU:** Reduce `fft_size` or enable GPU acceleration
- **Low FPS:** Increase `fft_size` or reduce `waterfall_size`
- **Memory issues:** Reduce sample rate or FFT size

## 📝 Next Steps

1. **[Device Setup](SDR-Setup)** - Configure your specific SDR
2. **[Performance Tuning](Performance)** - Optimize for your system
3. **[Troubleshooting](Troubleshooting)** - Solve common problems
4. **[Advanced Features](Advanced-Features)** - Explore more options

---

**Need help?** Check the [FAQ](FAQ) or visit the [Community Forum](https://phantomsdr.fun)