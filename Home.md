# NightGardDDNS

**Dynamic DNS Service Module for macOS**

🌙 NightGard DDNS watching over your domain • [www.fluharty.me](https://fluharty.me)

---

## What is NightGardDDNS?

NightGardDDNS is a production-ready Dynamic DNS (DDNS) update service for macOS. It automatically monitors your public IP address and updates your DDNS provider when changes are detected, ensuring your domain always points to your current location.

**Current Features:**
- ✅ Automatic local and public IP detection
- ✅ DuckDNS provider support
- ✅ Configurable update intervals (default: 5 minutes)
- ✅ SwiftUI interface with real-time status updates
- ✅ Settings persistence between app launches
- ✅ Blue neon knight (♞) themed UI

**Supported Platforms:**
- macOS 26+ (Sonoma and later)

---

## Two Ways to Use NightGardDDNS

### 🖥️ Option 1: Download the App (For Everyone)

The easiest way to use NightGardDDNS is to download the compiled macOS application.

**[📥 Download NightGardDDNS for macOS 26+](https://github.com/fluhartyml/NightGardDDNS/releases/latest)**

Requirements:
- macOS 26 or later
- DuckDNS account and token (free)

👉 [**Installation Guide**](Download-&-Install)

---

### 💻 Option 2: Use as Swift Package (For Developers)

If you're a developer, you can integrate NightGardDDNS into your own Swift projects or fork the source code.

**Swift Package Manager:**
```swift
.package(url: "https://github.com/fluhartyml/NightGardDDNS", from: "1.0.0")
```

**Clone & Build:**
```bash
git clone https://github.com/fluhartyml/NightGardDDNS.git
cd NightGardDDNS
open NightGardDDNS.xcodeproj
```

👉 [**Developer Documentation**](Developer-Documentation)

---

## Documentation

### For Users
- [📥 Download & Install](Download-&-Install)
- [📖 User Guide](User-Guide)
- [❓ FAQ](FAQ)
- [🔧 Troubleshooting](Troubleshooting)

### For Developers
- [💻 Developer Documentation](Developer-Documentation)
- [📋 API Reference](API-Reference)
- [🏗️ Architecture](Architecture)

### Other
- [📜 License & Attribution](License-&-Attribution)
- [📝 Changelog](Changelog)

---

## Quick Start

1. **Get DuckDNS credentials:**
   - Visit [duckdns.org](https://www.duckdns.org)
   - Sign in and create a domain
   - Copy your token

2. **Download & Install:**
   - Download the latest release
   - Open the DMG and drag to Applications
   - Launch NightGardDDNS

3. **Configure:**
   - Click "Settings"
   - Enter your DuckDNS domain (without .duckdns.org)
   - Enter your token
   - Click "Save"

4. **Start Monitoring:**
   - Click "Start"
   - Watch the blue knight glow! 🌙♞

---

## About the Project

NightGardDDNS was extracted from **wWw NGPortal** (2025-11-09) as part of the NightGard Module Library initiative - creating reusable "Lego brick" Swift packages for rapid application development.

**License:** GNU General Public License v3.0 (GPL v3)
**"Share and Share Alike with Attribution Required"**

This project demonstrates transparent human-AI collaboration in open source development. The git history includes co-authorship attribution as required by GPL v3.

---

## Support

- **Website:** [fluharty.me](https://fluharty.me)
- **GitHub Issues:** [Report a bug](https://github.com/fluhartyml/NightGardDDNS/issues)
- **Email:** michael@fluharty.com
- **EULA:** [Full License Terms](https://github.com/fluhartyml/fluhartyml.github.io/wiki/EULA-End-User-License-Agreement)

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
