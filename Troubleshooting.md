# Troubleshooting Guide 🔧

Common problems and solutions for PhantomSDR-Plus.

## 🚨 Quick Diagnosis

### **Check These First**
1. **Dependencies installed?** → [Installation Guide](Installation)
2. **SDR detected?** → Run `rtl_test` / `hackrf_info` / `rx_sdr -l`
3. **Config file valid?** → Check TOML syntax
4. **Permissions correct?** → Check file/device permissions
5. **Firewall blocking?** → Check port accessibility

## 💻 Installation Issues

### **❌ Package Dependencies Missing**

**Symptoms:**
- `error while loading shared libraries`
- `cannot find library` errors

**Solutions:**
```bash
# Ubuntu/Debian - Install missing libraries
sudo apt install libfftw3-bin libboost-iostreams1.83.0 libzstd1 \
                 libflac++10 libopus0 libliquid1 libcurl4

# Check what's missing
ldd ./spectrumserver | grep "not found"

# Install specific missing library
sudo apt install <library-name>
```

### **❌ OpenCL Not Available**

**Symptoms:**
- `OpenCL not available` error
- Poor performance with high sample rates

**Solutions:**
```bash
# Install OpenCL runtime
sudo apt install ocl-icd-libopencl1 libclfft2

# For CPU-only systems
sudo apt install pocl-opencl-icd

# For NVIDIA GPUs
sudo apt install nvidia-opencl-dev

# For AMD GPUs
sudo apt install mesa-opencl-icd

# Test OpenCL
clinfo
```

## 📡 SDR Device Issues

### **❌ RTL-SDR Not Detected**

**Symptoms:**
- `No supported devices found`
- `rtl_test` fails

**Solutions:**
```bash
# Check USB connection
lsusb | grep RTL

# Install RTL-SDR tools
sudo apt install rtl-sdr

# Blacklist DVB driver
echo 'blacklist dvb_usb_rtl28xxu' | sudo tee -a /etc/modprobe.d/blacklist-rtl.conf
sudo modprobe -r dvb_usb_rtl28xxu

# Fix permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Test device
rtl_test -t
```

### **❌ HackRF Not Detected**

**Symptoms:**
- `hackrf_info` returns no devices
- `No HackRF boards found`

**Solutions:**
```bash
# Install HackRF tools
sudo apt install hackrf

# Check USB connection
lsusb | grep HackRF

# Install udev rules
sudo cp /usr/share/hackrf/udev/53-hackrf.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules

# Update firmware if needed
hackrf_spiflash -w hackrf_one_usb.bin

# Test device
hackrf_info
```

### **❌ SDRPlay Not Working**

**Symptoms:**
- `rx_sdr -d driver=sdrplay` fails
- Device not recognized

**Solutions:**
```bash
# Install SDRPlay API
wget https://www.sdrplay.com/software/SDRplay_RSP_API-Linux-3.x.x.run
chmod +x SDRplay_RSP_API-Linux-3.x.x.run
sudo ./SDRplay_RSP_API-Linux-3.x.x.run

# Install rx_tools
sudo apt install rx-tools

# Restart API service
sudo systemctl restart sdrplay

# Test device
rx_sdr -d driver=sdrplay -l
```

## 🔧 Configuration Issues

### **❌ Invalid TOML Syntax**

**Symptoms:**
- `Failed to parse configuration`
- `TOML syntax error`

**Solutions:**
```bash
# Check TOML syntax online: https://www.toml-lint.com/
# Common issues:
# - Missing quotes around strings
# - Incorrect section headers
# - Invalid escape sequences

# Example fixes:
name="My WebSDR"           # ✓ Correct
name=My WebSDR             # ✗ Wrong - missing quotes

[websdr]                   # ✓ Correct
websdr                     # ✗ Wrong - missing brackets
```

### **❌ Permission Denied**

**Symptoms:**
- `Permission denied` when starting
- Cannot access device files

**Solutions:**
```bash
# Make executable
chmod +x spectrumserver

# Fix device permissions
sudo chmod 666 /dev/bus/usb/xxx/xxx

# Add user to dialout group
sudo usermod -a -G dialout $USER
# Log out and back in

# Check file ownership
ls -la spectrumserver
```

### **❌ Port Already in Use**

**Symptoms:**
- `Address already in use`
- `bind: Address already in use`

**Solutions:**
```bash
# Check what's using the port
sudo netstat -tulpn | grep :9002

# Kill existing process
sudo kill -9 <PID>

# Use different port
port=9003  # In config.toml

# Check firewall
sudo ufw status
sudo ufw allow 9002/tcp
```

## 🖥️ Performance Issues

### **❌ High CPU Usage**

**Symptoms:**
- CPU usage >90%
- System becomes unresponsive
- Choppy audio/waterfall

**Solutions:**
```bash
# Enable GPU acceleration
accelerator="opencl"

# Reduce FFT size
fft_size=65536

# Reduce sample rate
sps=1024000

# Reduce waterfall quality
waterfall_size=1024

# Increase threads
threads=4
```

### **❌ Low Waterfall FPS**

**Symptoms:**
- Waterfall updates slowly
- Choppy or laggy display

**Solutions:**
```bash
# Increase FFT size
fft_size=262144

# Enable GPU acceleration
accelerator="opencl"

# Reduce waterfall size
waterfall_size=1024

# Check system resources
htop
```

### **❌ Poor Audio Quality**

**Symptoms:**
- Distorted audio
- Choppy playback
- Audio dropouts

**Solutions:**
```bash
# Increase audio sample rate
audio_sps=48000

# Reduce CPU load
fft_size=131072
waterfall_size=2048
```

## 🌐 Network Issues

### **❌ Cannot Access Web Interface**

**Symptoms:**
- Browser shows "connection refused"
- Cannot reach http://localhost:9002

**Solutions:**
```bash
# Check if server is running
ps aux | grep spectrumserver

# Check port binding
sudo netstat -tulpn | grep :9002

# Test local connection
curl http://localhost:9002

# Check firewall
sudo ufw status
sudo ufw allow 9002/tcp

# Try different port
port=8080  # In config.toml
```

### **❌ External Access Not Working**

**Symptoms:**
- Local access works, remote doesn't
- Network users cannot connect

**Solutions:**
```bash
# Check server binding
netstat -tulpn | grep :9002

# Allow external connections
sudo ufw allow from any to any port 9002

# Check router/firewall
# Forward port 9002 to your server IP

# Test external access
curl http://your-server-ip:9002
```

## 📊 Signal Issues

### **❌ No Signal Visible**

**Symptoms:**
- Waterfall shows only noise
- No signals detected

**Solutions:**
```bash
# Check antenna connection
# Verify frequency range
# Check gain settings

# RTL-SDR gain
rtl_sdr -g 42 ...

# HackRF gain
hackrf_transfer -l 32 -g 40 ...

# Test with known strong signal
rtl_sdr -f 100000000 -s 2048000 ...  # FM broadcast
```

### **❌ Signal Overload**

**Symptoms:**
- Waterfall shows streaks/artifacts
- Strong signals cause distortion

**Solutions:**
```bash
# Reduce gain
rtl_sdr -g 20 ...
hackrf_transfer -l 16 -g 20 ...

# Add attenuator
# Use better filtering
# Check for nearby transmitters
```

### **❌ S-Meter Incorrect**

**Symptoms:**
- S-meter shows wrong values
- All signals appear S9+

**Solutions:**
```bash
# Calibrate S-meter offset
smeter_offset=-10  # In config.toml

# Device-specific offsets:
# RTL-SDR: 0 to +10
# SDRPlay: -10 to -15
# HackRF: -5 to +5
# Airspy HF+: -12 to -8
```


## 📞 Getting Help

### **Before Asking for Help**
1. **Check this guide** - Most issues are covered here
2. **Search existing issues** - GitHub issues, forum posts
3. **Gather information** - System specs, config files, error messages
4. **Try basic solutions** - Restart, reduce settings, test with minimal config

### **Where to Get Help**
- **[FAQ](FAQ)** - Common questions
- **[Community Forum](https://phantomsdr.fun)** - Community support
- **[GitHub Issues](https://github.com/Steven9101/PhantomSDR-Plus/issues)** - Bug reports
- **[Discord/IRC]** - Real-time chat (if available)

### **What to Include**
- **System info:** OS, CPU, RAM, GPU
- **SDR info:** Device model, software versions
- **Config file:** Your configuration (remove sensitive info)
- **Error messages:** Full error text
- **Steps to reproduce:** What you did when it failed

## 🔧 Emergency Recovery

### **Reset to Defaults**
```bash
# Use example config
cp config.example.toml config.toml

# Minimal test config
cat > config.toml << EOF
[server]
port=9002
html_root="frontend/dist/"
threads=1

[websdr]
register_online=false
name="Test"
antenna="Test"
grid_locator="JO20"
operator="TEST"
email="test@test.com"
chat_enabled=false

[input]
sps=1024000
fft_size=65536
frequency=100000000
signal="iq"
accelerator="none"
audio_sps=12000

[input.driver]
name="stdin"
format="u8"

[input.defaults]
frequency=100000000
modulation="FM"
EOF
```

### **Clean Reinstall**
```bash
# Remove old installation
rm -rf phantomsdr-plus-*

# Download fresh release
wget https://github.com/Steven9101/PhantomSDR-Plus/releases/latest

# Extract and configure
tar -xzf phantomsdr-plus-*.tar.gz
cd phantomsdr-plus-*
cp config.example.toml config.toml
```

---

**Still having issues?** Visit the [Community Forum](https://phantomsdr.fun) or [Report a Bug](https://github.com/Steven9101/PhantomSDR-Plus/issues)