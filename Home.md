# Welcome to the PhantomSDR-Plus Wiki! 🎯

**PhantomSDR-Plus v2.0.0** - The high-performance WebSDR server for the modern age.

## 🚀 Quick Start

New to PhantomSDR-Plus? Get up and running in minutes:

1. **[Installation Guide](Installation)** - Download releases and install dependencies
2. **[Choose Your SDR](SDR-Setup)** - Device-specific setup instructions
3. **[Configuration](Configuration)** - Customize your WebSDR settings
4. **[First Run](First-Run)** - Launch your WebSDR and start listening

## 📡 Supported SDR Devices

PhantomSDR-Plus supports a wide range of SDR hardware:

| Device | Frequency Range | Sample Rate | Setup Guide |
|--------|----------------|-------------|-------------|
| **RTL-SDR** | 24MHz - 1.7GHz | Up to 3.2MHz | [RTL-SDR Setup](RTL-SDR-Setup) |
| **HackRF One** | 1MHz - 6GHz | Up to 20MHz | [HackRF Setup](HackRF-Setup) |
| **SDRPlay RSP1A** | 1kHz - 2GHz | Up to 10MHz | [SDRPlay Setup](SDRPlay-Setup) |
| **RX888 MK2** | 0Hz - 200MHz | Up to 64MHz | [RX888 Setup](RX888-Setup) |
| **Airspy HF+** | 9kHz - 31MHz/60-260MHz | Up to 912kHz | [Airspy HF+ Setup](Airspy-HF-Setup) |

* RTL-SDR can go lower using direct-sampling

## 🎨 What's New in v2.0.0

- **Complete UI Overhaul** - Modern, responsive design
- **Custom AGC Controls** - Fine-tune attack/release timing
- **Smart Bands Menu** - Auto-detects your ITU Region
- **Bookmark Import/Export** - Save and share frequencies
- **Built-in Lookups** - Callsign and frequency information
- **Enhanced Chat System** - Improved stability and features
- **Auto-reconnect** - Robust WebSocket handling

## 📚 Documentation

### Getting Started
- [Installation Guide](Installation) - System requirements and setup
- [Quick Start Tutorial](Quick-Start) - Get running in 5 minutes
- [Configuration Overview](Configuration) - Understanding config files

### SDR Setup Guides
- [RTL-SDR Setup](RTL-SDR-Setup) - Popular USB dongles
- [HackRF Setup](HackRF-Setup) - Wideband transceiver
- [SDRPlay Setup](SDRPlay-Setup) - Professional receivers
- [RX888 Setup](RX888-Setup) - Direct sampling SDR
- [Airspy HF+ Setup](Airspy-HF-Setup) - HF specialist

### Advanced Topics
- [Performance Optimization](Performance) - GPU acceleration and tuning
- [Multi-user Setup](Multi-user) - Handling hundreds of users
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [API Reference](API-Reference) - WebSocket and REST APIs

## 🛠️ Configuration Examples

Ready-to-use configuration files for popular setups:

- **[RTL-SDR FM/Amateur](RTL-SDR-Config)** - 2m/70cm amateur bands
- **[HackRF Wideband](HackRF-Config)** - 20MHz bandwidth scanning
- **[RSP1A HF](RSP1A-Config)** - HF amateur and broadcast bands
- **[RX888 Direct Sampling](RX888-Config)** - LF/MF/HF coverage
- **[Airspy HF+ MW/SW](Airspy-HF-Config)** - Medium/shortwave listening

## 🔧 Common Tasks

- **[Add a New SDR](Adding-SDR)** - Integrate additional hardware
- **[Customize the Interface](UI-Customization)** - Themes and layouts
- **[Set up Public Access](Public-Access)** - Share your WebSDR
- **[Performance Tuning](Performance-Tuning)** - Optimize for your hardware
- **[Backup & Restore](Backup-Restore)** - Save your configuration

## 💡 Tips & Tricks

- **Use OpenCL acceleration** for better performance with high sample rates
- **Adjust brightness_offset** if your waterfall appears too dark/bright
- **Enable chat** to build a community around your WebSDR
- **Register on sdr-list.xyz** to share your station with the world
- **Use multiple threads** for better performance on multi-core systems

## 🆘 Need Help?

- **[FAQ](FAQ)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Common problems and solutions
- **[Community Forum](https://phantomsdr.fun)** - Ask questions and share tips
- **[GitHub Issues](https://github.com/Steven9101/PhantomSDR-Plus/issues)** - Report bugs

## 🤝 Contributing

Help make PhantomSDR-Plus even better:

- **[Contributing Guide](Contributing)** - How to contribute code

---

**Ready to get started?** 👉 [Installation Guide](Installation)

**Have questions?** 💬 [Community Forum](https://phantomsdr.fun)

**Found a bug?** 🐛 [Report it](https://github.com/Steven9101/PhantomSDR-Plus/issues)