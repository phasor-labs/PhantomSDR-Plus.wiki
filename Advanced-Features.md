# Advanced Features 🔬

Explore advanced PhantomSDR-Plus features and capabilities.

## 🎨 UI Customization (v2.0.0)

### **Custom Background**
```bash
# Add custom background image
cp your-background.jpg frontend/dist/assets/background.jpg
# or
cp your-background.png frontend/dist/assets/background.png
```

### **Chat Configuration**
```toml
[websdr]
chat_enabled=true     # Enable/disable without rebuilding frontend
```

## 🔧 Advanced AGC Control (v2.0.0)

### **Custom AGC Settings**
PhantomSDR-Plus v2.0.0 includes advanced AGC controls:
- **Attack time:** 0.1-100ms
- **Release time:** 10-1000ms
- **Speed modes:** Fast, Medium, Slow, Default

These are configured through the web interface, not the config file.

## 📊 Debug and Statistics

### **Debug Tab (v2.0.0)**
Access real-time statistics:
- Signal strength history
- Performance metrics
- System diagnostics
- User connection info

### **Server Info Panel**
- Operator information
- Callsign lookup integration
- Station details
- Contact information

## 🎯 Band Plans (v2.0.0)

### **ITU Region Auto-Detection**
- Automatically detects your ITU region
- Shows correct amateur band plans
- Displays frequency allocations
- Interactive band navigation

## 🔖 Bookmark Management (v2.0.0)

### **Import/Export Bookmarks**
- Save favorite frequencies
- Export bookmark lists
- Share frequency collections
- Import from other users

## 🗺️ Frequency Markers

### **Custom Markers**
Create `markers.json` in your config directory:
```json
{
  "markers": [
    {
      "frequency": 7100000,
      "name": "40m CW",
      "mode": "CW"
    },
    {
      "frequency": 14200000,
      "name": "20m Phone",
      "mode": "USB"
    },
    {
      "frequency": 145500000,
      "name": "2m Simplex",
      "mode": "FM"
    }
  ]
}
```

## 🔄 Auto-Reconnect (v2.0.0)

### **WebSocket Reliability**
- Automatic reconnection on connection loss
- Improved error handling
- Better user experience during network issues

## 🎵 Audio Configuration

### **Audio Formats**
```toml
[input]
audio_compression="flac"  # Lossless compression only
audio_sps=12000          # 12kHz for narrow, 48kHz for wide
```

### **Audio Buffer Settings**
- Configurable buffer sizes
- Optimized for different network conditions
- Reduced latency options

## 🖥️ Multi-Instance Setup

### **Multiple SDRs**
Run multiple instances with different SDRs:
```bash
# Terminal 1 - VHF
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config-vhf.toml &

# Terminal 2 - UHF  
rtl_sdr -f 435000000 -s 2880000 - | ./spectrumserver --config config-uhf.toml &
```

### **Different Ports**
```toml
# config-vhf.toml
[server]
port=9002

# config-uhf.toml
[server]
port=9003
```

## 🎛️ Fine-Tuning (v2.0.0)

### **Precise Frequency Control**
- Fine-tuning controls are back in v2.0.0
- Precise frequency adjustment
- Step size selection
- Frequency lock options

## 📡 Direct Sampling

### **RTL-SDR Direct Sampling**
```bash
# HF reception with direct sampling
rtl_sdr -D 2 -f 7100000 -s 2048000 - | ./spectrumserver --config config.toml
```

### **Configuration for Direct Sampling**
```toml
[input]
signal="real"      # For direct sampling
frequency=7100000  # HF frequency
```

## 🔍 Lookup Integration

### **Callsign Lookup**
```toml
[websdr]
callsign_lookup_url="https://www.qrz.com/db/"  # QRZ.com lookup
```

### **Frequency Lookup**
Built-in frequency database for:
- Amateur band plans
- Broadcast stations
- Utility frequencies
- Navigation aids

## 🔧 Advanced Configuration

### **Threading Control**
```toml
[server]
threads=4          # Main processing threads
fft_threads=4      # FFT processing threads
```

### **Buffer Management**
```toml
[input]
fft_size=131072    # FFT buffer size
waterfall_size=2048 # Waterfall buffer size
```


## 📝 Next Steps

1. **[Performance Optimization](Performance)** - Advanced tuning
2. **[Configuration Reference](Configuration)** - All settings
3. **[Community Forum](https://phantomsdr.fun)** - Share experiences
4. **[Troubleshooting](Troubleshooting)** - Advanced problems

---

**🚀 Explore the full potential of PhantomSDR-Plus!**