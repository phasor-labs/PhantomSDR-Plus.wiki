# Public Access Setup 🌐

Share your WebSDR with the world by setting up public access.

## 📋 Before Going Public

### **Requirements**
- ✅ Stable internet connection (50Mbps+ recommended)
- ✅ Static IP or dynamic DNS
- ✅ Router with port forwarding capability
- ✅ WebSDR working locally
- ✅ Good antenna system

### **Legal Considerations**
- Check local regulations for SDR operation
- Ensure your setup complies with RF exposure limits
- Consider any broadcasting restrictions

## 🔧 Configuration for Public Access

### **1. Edit config.toml**
```toml
[websdr]
register_online=true                    # Register on sdr-list.xyz
name="Your Station Name WebSDR"         # Descriptive name
antenna="Your Antenna Description"      # Antenna info
grid_locator="JO20KV"                  # Your grid locator
hostname="your-domain.com"             # Your domain (optional)
operator="YOUR_CALLSIGN"               # Your callsign
email="your@email.com"                 # Public contact email
```

### **2. Set Connection Limits**
```toml
[limits]
audio=100              # Max audio users
waterfall=200          # Max waterfall users
events=200             # Max event users
```

### **3. Optimize for Multiple Users**
```toml
[server]
threads=4              # Use multiple threads

[input]
fft_size=131072        # Balanced performance
waterfall_size=2048    # Good quality
accelerator="opencl"   # Use GPU if available
```

## 🌐 Network Setup

### **1. Port Forwarding**
Configure your router to forward port 9002:
- **External Port:** 9002
- **Internal Port:** 9002
- **Protocol:** TCP
- **Internal IP:** Your server's IP

### **2. Firewall Configuration**
```bash
# Allow port 9002
sudo ufw allow 9002/tcp

# Check status
sudo ufw status
```

### **3. Test External Access**
Use an external service to test:
- Visit `http://your-external-ip:9002`
- Ask someone else to try accessing it

## 🔗 Domain Name (Optional)

### **Dynamic DNS**
If you don't have a static IP:
- Use services like DuckDNS, No-IP, or DynDNS
- Configure your router for dynamic DNS updates
- Update `hostname` in config.toml

### **Static IP**
If you have a static IP:
- Register a domain name
- Point A record to your IP
- Update `hostname` in config.toml

## 📊 Performance Planning

### **Bandwidth Requirements**
Each user needs ~400kbps:
- **25 users:** 10Mbps
- **50 users:** 20Mbps
- **100 users:** 40Mbps
- **200 users:** 80Mbps

### **System Requirements**
```toml
# For 50+ users
[server]
threads=4

[input]
fft_size=131072
waterfall_size=2048
accelerator="opencl"
```

## 🗺️ Registration on sdr-list.xyz

### **Automatic Registration**
With `register_online=true`, your WebSDR will:
- Automatically appear on sdr-list.xyz
- Show your station info
- Display current user count
- Provide direct access link

### **Station Information**
Make sure these are accurate:
- **Name:** Descriptive and unique
- **Antenna:** What you're using
- **Grid locator:** Your location
- **Operator:** Your callsign
- **Email:** Public contact info

## 🔒 Security Considerations

### **Basic Security**
- Keep system updated
- Use strong passwords
- Monitor access logs
- Consider fail2ban for SSH

### **Resource Limits**
```toml
[limits]
audio=100      # Prevent overload
waterfall=200  # Reasonable limits
events=200     # Control connections
```

### **Monitoring**
```bash
# Monitor connections
netstat -an | grep :9002

# Monitor system resources
htop
```

## 📊 Monitoring Your Public WebSDR

### **User Statistics**
- Check current user count on sdr-list.xyz
- Monitor system resources
- Watch bandwidth usage

### **Performance Monitoring**
```bash
# Check bandwidth usage
vnstat -i eth0

# Monitor system load
uptime

# Check memory usage
free -h
```

## 🔧 Common Issues

### **Cannot Access Externally**
- Check port forwarding
- Verify firewall settings
- Test with external IP checker
- Check router configuration

### **High Bandwidth Usage**
- Reduce `waterfall_size`
- Lower `audio_sps`
- Implement user limits

### **Poor Performance**
- Enable GPU acceleration
- Increase `threads`
- Reduce `fft_size`
- Upgrade hardware

## 📋 Maintenance

### **Regular Tasks**
- Monitor user feedback
- Check system performance
- Update software
- Test external access

### **System Updates**
```bash
# Update system
sudo apt update && sudo apt upgrade

# Restart services if needed
sudo systemctl restart phantomsdr
```

## 👥 Community Guidelines

### **Good Practices**
- Provide accurate station information
- Maintain stable operation
- Respond to user feedback
- Keep good frequency coverage

### **Station Description**
Include helpful information:
- Antenna type and location
- Coverage area
- Special features
- Operating schedule

## 🔄 Backup and Recovery

### **Configuration Backup**
```bash
# Backup config
cp config.toml config.toml.backup

# Backup entire setup
tar -czf websdr-backup.tar.gz config.toml spectrumserver
```

### **Recovery Planning**
- Document your setup
- Keep hardware spares
- Have backup internet connection
- Plan for power outages

## 📊 Advanced Features

### **Multiple Bands**
Run multiple instances for different bands:
```bash
# 2m band
rtl_sdr -f 145000000 -s 2880000 - | ./spectrumserver --config config-vhf.toml &

# 70cm band  
rtl_sdr -f 435000000 -s 2880000 - | ./spectrumserver --config config-uhf.toml &
```

### **Specialized Coverage**
- HF bands for DX
- VHF/UHF for local traffic
- Aircraft bands
- Marine bands

## 📝 Next Steps

1. **[Performance Optimization](Performance)** - Handle more users
2. **[Advanced Configuration](Configuration)** - Fine-tune settings
3. **[Community Forum](https://phantomsdr.fun)** - Connect with other operators
4. **[Troubleshooting](Troubleshooting)** - Solve issues

---

**🌍 Welcome to the global WebSDR community!**