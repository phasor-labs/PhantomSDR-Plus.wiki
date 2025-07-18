# First Run Guide 🚀

Get your PhantomSDR-Plus WebSDR running for the first time.

## 📋 Before You Start

Make sure you have:
- ✅ PhantomSDR-Plus installed
- ✅ SDR device connected and working
- ✅ Configuration file ready
- ✅ Dependencies installed

## 🔧 Basic Configuration

### **1. Copy Example Config**
```bash
# Choose your SDR device
cp config.example.rtlsdr.toml config.toml    # RTL-SDR
cp config.example.hackrf.toml config.toml    # HackRF
cp config-rsp1a.toml config.toml             # SDRPlay
```

### **2. Edit Basic Settings**
```bash
nano config.toml
```

Change these essential settings:
```toml
[websdr]
name="Your Station Name"       # Your WebSDR name
operator="YOUR_CALLSIGN"       # Your callsign
grid_locator="JO20KV"         # Your grid locator
email="your@email.com"        # Your contact email
```

## 🎯 First Test Run

### **RTL-SDR Test**
```bash
# Test 2m amateur band
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml
```

### **HackRF Test**
```bash
# Test FM broadcast band
hackrf_transfer -r - -f 98000000 -s 10000000 | ./spectrumserver --config config.toml
```

### **SDRPlay Test**
```bash
# Test HF bands
rx_sdr -d driver=sdrplay -f 7100000 -s 4000000 - | ./spectrumserver --config config.toml
```

## 🌐 Access Your WebSDR

1. **Open web browser**
2. **Go to:** `http://localhost:9002`
3. **You should see:** PhantomSDR-Plus interface

## ✅ What to Check

### **Audio Working?**
- Click on signals in the waterfall
- Should hear demodulated audio
- Try different modulation modes

### **Waterfall Display?**
- Should see spectrum display
- Signals appear as colored traces
- Try adjusting brightness

### **Controls Working?**
- Frequency tuning responds
- Mode changes work
- Volume control functions

## 🔧 Common First-Run Issues

### **No Web Interface**
- Check if port 9002 is blocked
- Try `http://127.0.0.1:9002`
- Check firewall settings

### **No Audio**
- Check SDR device connection
- Verify antenna connected
- Try different frequency

### **Poor Performance**
- Reduce `fft_size` in config
- Lower sample rate
- Check CPU usage

## 🎛️ Basic Tuning

### **Find Signals**
Try these known frequencies:
- **FM broadcast:** 88-108MHz
- **Aircraft:** 118-137MHz  
- **Amateur 2m:** 144-148MHz
- **Amateur 70cm:** 420-450MHz

### **Adjust Settings**
```toml
# For better performance
fft_size=65536
waterfall_size=1024

# For better quality
fft_size=131072
waterfall_size=2048
```

## 📊 Performance Check

### **CPU Usage**
- Should be <50% for basic setup
- If high, reduce `fft_size`
- Enable OpenCL if available

### **Memory Usage**
- Should be <2GB for most setups
- If high, reduce settings
- Check for memory leaks

## 🌐 Network Access

### **Local Network**
Find your server IP:
```bash
ip addr show
```

Access from other devices:
`http://your-server-ip:9002`

### **Firewall Setup**
```bash
# Allow port 9002
sudo ufw allow 9002/tcp
```

## 🔄 Stopping and Starting

### **Stop Server**
Press `Ctrl+C` in terminal

### **Start Again**
Run the same command that worked

### **Background Operation**
```bash
# Run in background
nohup rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config.toml &
```

## 📝 Next Steps

If everything is working:

1. **[Optimize Performance](Performance)** - Tune for your system
2. **[Configure Properly](Configuration)** - Full configuration
3. **[Public Access](Public-Access)** - Share your WebSDR
4. **[Advanced Features](Advanced-Features)** - Explore more options

## 🆘 Need Help?

If your first run isn't working:

1. **Check [Troubleshooting](Troubleshooting)** - Common problems
2. **Review [Installation](Installation)** - Make sure everything is installed
3. **Visit [Community Forum](https://phantomsdr.fun)** - Ask for help
4. **Check [FAQ](FAQ)** - Frequently asked questions

---

**🎉 Congratulations!** Your WebSDR is now running!