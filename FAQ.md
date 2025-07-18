# Frequently Asked Questions 📋

Common questions and solutions for PhantomSDR-Plus setup and configuration.

## 🖥️ Display & Performance

### ❓ Is your waterfall looking low quality and you want higher quality?

**Solution:** Increase the waterfall resolution

```toml
waterfall_size=2048
```

**💡 Explanation:** 
- Higher values = better quality waterfall
- More network bandwidth and resources required
- Recommended values: `1024`, `2048`, `4096`
- For high-end setups, try `8192` or higher

---

### ❓ Is your waterfall too low fps / running too slow?

**Solution:** Increase the FFT size for better performance

```toml
fft_size=131072
```

**💡 Explanation:**
- Higher values = faster waterfall updates (up to max FPS)
- Always use powers of 2: `65536`, `131072`, `262144`, `524288`
- Don't use odd numbers - multiply by 2 or 4
- Balance between speed and CPU usage

---

### ❓ What is fft_threads?

**Solution:** Configure FFT processing threads

```toml
fft_threads=4
```

**💡 Explanation:**
- Controls how many CPU cores are used for FFT processing
- Converts time domain signals to frequency domain (for waterfall)
- **Recommended settings:**
  - Dual-core: `2`
  - Quad-core: `4` 
  - 8-core: `6-8`
  - 16-core: `8-12`
- Don't exceed your CPU core count

---

## 🔊 Audio & Bandwidth

### ❓ Do you want to save bandwidth?

**Solution:** Reduce the audio sample rate

```toml
audio_sps=48000
```

**💡 Explanation:**
- Lower values = less bandwidth usage
- Limits maximum demodulation bandwidth
- **Recommended by band:**
  - **HF (shortwave):** `12000` or `15000` (narrow signals)
  - **VHF/UHF:** `48000` or `96000` (wider signals)
  - **Wideband:** `192000` or higher
- Users can't listen wider than this setting

---

## 📊 Signal Measurements

### ❓ Is the S-Meter showing incorrect values?

**Solution:** Adjust the S-meter calibration

```toml
smeter_offset=0
```

**💡 Explanation:**
- Calibrates S-meter readings for your specific hardware
- **Positive values:** Increase S-meter readings
- **Negative values:** Decrease S-meter readings
- **Typical adjustments:**
  - RTL-SDR: `0` to `+10`
  - SDRPlay: `-5` to `-15`
  - HackRF: `-10` to `+5`
  - Airspy HF+: `-12` to `-8`

---

## 🗺️ Markers & Navigation

### ❓ How to add frequency markers?

**Solution:** Create a `markers.json` file

Create a file named `markers.json` in the same folder as your `config.toml`:

```json
{
  "markers": [
    {
      "frequency": 7100000,
      "name": "40m Band",
      "mode": "LSB"
    },
    {
      "frequency": 14200000,
      "name": "20m Band", 
      "mode": "USB"
    },
    {
      "frequency": 28400000,
      "name": "10m Band",
      "mode": "USB"
    },
    {
      "frequency": 100300000,
      "name": "Radio Station",
      "mode": "FM"
    }
  ]
}
```

**💡 Explanation:**
- Available since **PhantomSDR-Plus v1.5.0**
- Frequency in Hz (not MHz)
- Supported modes: `AM`, `FM`, `USB`, `LSB`, `CW`, `WBFM`
- Markers appear as clickable points on the waterfall
- Great for marking amateur bands, broadcast stations, or points of interest

---

## 🔧 Quick Reference

### **Performance Settings**
| Setting | Low-end Hardware | Mid-range | High-end |
|---------|------------------|-----------|----------|
| `fft_size` | `65536` | `131072` | `262144+` |
| `waterfall_size` | `1024` | `2048` | `4096+` |
| `fft_threads` | `2` | `4` | `8+` |
| `audio_sps` | `12000` | `48000` | `192000` |

### **Common S-Meter Offsets**
| SDR Device | Typical Offset |
|------------|----------------|
| RTL-SDR | `0` to `+10` |
| SDRPlay RSP1A | `-10` to `-15` |
| HackRF One | `-5` to `+5` |
| Airspy HF+ | `-12` to `-8` |
| RX888 MK2 | `-5` to `+5` |

---

## 🆘 Still Need Help?

- **[Troubleshooting Guide](Troubleshooting)** - Common problems and solutions
- **[Performance Optimization](Performance)** - Advanced tuning tips
- **[Community Forum](https://phantomsdr.fun)** - Ask the community
- **[GitHub Issues](https://github.com/Steven9101/PhantomSDR-Plus/issues)** - Report bugs

---

**💡 Pro Tip:** Always restart PhantomSDR-Plus after changing configuration settings for them to take effect!