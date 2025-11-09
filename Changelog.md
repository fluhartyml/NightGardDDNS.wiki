# Changelog

All notable changes to NightGardDDNS will be documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.0.0] - 2025-11-09

### 🎉 Initial Release - Production Ready

First public release of NightGardDDNS - Dynamic DNS service module extracted from wWw NGPortal.

### Added

**Core Functionality:**
- ✅ Automatic public IP detection with fallback services (ipify.org, icanhazip.com, ifconfig.me)
- ✅ Local IP detection via BSD sockets (en0/en1 interfaces)
- ✅ DuckDNS provider support with full API integration
- ✅ Smart update logic (only updates when IP actually changes)
- ✅ Timer-based automatic monitoring (configurable interval, default 5 minutes)

**User Interface:**
- ✅ macOS demo app with "Liquid Glass" dark theme
- ✅ Blue neon knight (♞) icon with cyan gradient glow
- ✅ SwiftUI @Observable integration for reactive UI updates
- ✅ Real-time status display with color coding
- ✅ Clickable IP/domain links (opens in Safari)
- ✅ Settings sheet for configuration
- ✅ Start/Stop buttons with visual feedback
- ✅ Last update timestamp display

**Persistence:**
- ✅ UserDefaults storage for domain, token, and update interval
- ✅ Settings survive app restarts
- ✅ No external database required

**Developer Features:**
- ✅ Swift Package Manager distribution
- ✅ CLI demo tool for AI assistants (`swift run DDNSDemoTool`)
- ✅ @MainActor thread safety throughout
- ✅ Async/await networking
- ✅ Clean, documented API

**Documentation:**
- ✅ Comprehensive developer notes (600+ lines)
- ✅ Complete API reference
- ✅ Integration guide for Swift Package Manager and Xcode
- ✅ Technical architecture documentation
- ✅ Troubleshooting guide with all build errors and solutions
- ✅ GPL v3 license and attribution requirements
- ✅ Version history and testing verification

**Easter Eggs:**
- ✅ Console message: `🌙 NightGard DDNS watching over [domain] • www.fluharty.me`
- ✅ Blue neon knight represents protection and vigilance

### Fixed

**Build Errors Resolved:**
- Fixed `NWInterface.InterfaceType.allCases` build error → Switched to BSD sockets
- Fixed closure parameter type inference with Network framework → Simplified approach
- Fixed `.cursor(.pointingHand)` SwiftUI modifier error → Used `.onHover` with NSCursor
- Fixed App Sandbox blocking network access → Added "Outgoing Connections (Client)" entitlement

### Tested

**Production Verification:**
- ✅ Successfully detects local IP (192.168.x.x)
- ✅ Successfully detects public IP from internet
- ✅ Successfully updates nightgard.duckdns.org
- ✅ Settings persist between app launches
- ✅ Clickable links open Safari correctly
- ✅ Timer updates work on 5-minute interval
- ✅ Start/Stop functionality works as expected
- ✅ Status messages display accurately

### Known Limitations (v1.0)

- Only DuckDNS provider supported (more providers planned)
- IPv4 only (IPv6 planned)
- Hardcoded IP detection services (custom configuration planned)
- Manual retry only (automatic exponential backoff planned)

### Contributors

- **Michael Fluharty** - Architecture, Implementation, Testing
- **Claude AI Assistant** - Code generation, Build troubleshooting, Documentation

**Git Co-Authorship:**
All commits include transparent human-AI collaboration attribution as required by GPL v3.

### Links

- **Release Tag:** [v1.0.0](https://github.com/fluhartyml/NightGardDDNS/releases/tag/v1.0.0)
- **Blog Post:** [Pioneering Human-AI Collaboration in GPL Open Source](https://fluharty.me/posts/claude-sessions/nightgard-ddns-v1.html)
- **Commit:** `c8fc7b6` - "Add comprehensive GPL v3 licensing documentation"

---

## Future Releases

### Planned for v1.1.0

**Additional DDNS Providers:**
- Cloudflare DDNS
- No-IP
- Dynu
- FreeDNS
- Google Domains DDNS

**Enhancements:**
- Custom IP detection service configuration
- Network reachability monitoring
- Animated ticker for public IP display

### Planned for v1.2.0

**IPv6 Support:**
- Dual-stack IP detection (IPv4 + IPv6)
- IPv6-only mode
- Configurable IP version preference

**Reliability:**
- Automatic retry with exponential backoff
- Persistent failure notifications
- Update history log

### Planned for v2.0.0

**Advanced Features:**
- Multiple domain support
- Combine publishers for reactive programming
- Pre-built SwiftUI view components
- iOS app version
- watchOS complications
- Widget support

**Developer Experience:**
- Comprehensive unit test suite
- CI/CD automation
- CocoaPods support
- Documentation website

---

## How to Update

### For App Users

1. Visit [GitHub Releases](https://github.com/fluhartyml/NightGardDDNS/releases)
2. Download the latest version
3. Replace your existing app
4. Your settings are preserved (stored in UserDefaults)

### For Developers (Swift Package)

Update your `Package.swift`:

```swift
.package(url: "https://github.com/fluhartyml/NightGardDDNS", from: "1.1.0")
```

Or in Xcode:
1. File → Package Dependencies
2. Select NightGardDDNS
3. Update to Latest Version

---

## Version Numbering

NightGardDDNS follows [Semantic Versioning](https://semver.org/):

**MAJOR.MINOR.PATCH**

- **MAJOR** - Incompatible API changes
- **MINOR** - New features (backwards compatible)
- **PATCH** - Bug fixes (backwards compatible)

Example: `1.2.3`
- `1` = Major version (breaking changes)
- `2` = Minor version (new features)
- `3` = Patch version (bug fixes)

---

## Release Notes Format

Each release will include:

**Added** - New features and capabilities
**Changed** - Changes to existing features
**Deprecated** - Features being phased out
**Removed** - Features that were removed
**Fixed** - Bug fixes and corrections
**Security** - Security vulnerability fixes

---

## Stay Updated

**Watch the Repository:**
1. Visit [github.com/fluhartyml/NightGardDDNS](https://github.com/fluhartyml/NightGardDDNS)
2. Click "Watch" → "Releases only"
3. Get notified of new versions

**Follow Development:**
- **GitHub:** Issues and pull requests
- **Blog:** [fluharty.me](https://fluharty.me) for major announcements
- **X:** [@fluhartyml](https://x.com/fluhartyml)

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
