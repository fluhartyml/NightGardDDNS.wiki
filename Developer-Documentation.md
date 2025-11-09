# Developer Documentation

Complete guide for developers integrating NightGardDDNS into Swift projects.

---

## Swift Package Manager Integration

### Add as Dependency

In your `Package.swift`:

```swift
let package = Package(
    name: "YourApp",
    dependencies: [
        .package(
            url: "https://github.com/fluhartyml/NightGardDDNS",
            from: "1.0.0"
        )
    ],
    targets: [
        .target(
            name: "YourApp",
            dependencies: ["NightGardDDNS"]
        )
    ]
)
```

### Xcode Project Integration

1. **File** → **Add Package Dependencies...**
2. Enter URL: `https://github.com/fluhartyml/NightGardDDNS`
3. Choose version rule: **"Up to Next Major"** (1.0.0 < 2.0.0)
4. Click **Add Package**
5. Select your target and click **Add Package**

---

## Quick Start

### Basic Usage

```swift
import SwiftUI
import NightGardDDNS

struct ContentView: View {
    @State private var ddnsService = DDNSService()

    var body: some View {
        VStack {
            Text("Status: \\(ddnsService.lastStatus)")
            Text("Public IP: \\(ddnsService.currentIP ?? "Unknown")")
            Text("Local IP: \\(ddnsService.localIP ?? "Unknown")")

            Button(ddnsService.isRunning ? "Stop" : "Start") {
                if ddnsService.isRunning {
                    ddnsService.stop()
                } else {
                    // Configure first
                    ddnsService.domain = "myserver"
                    ddnsService.token = "your-duckdns-token"
                    ddnsService.start()
                }
            }
        }
    }
}
```

---

## DDNSService API Reference

### Initialization

```swift
let service = DDNSService()
```

Automatically loads saved settings from UserDefaults and detects local IP immediately.

---

### Properties

#### Configuration (Persisted)

```swift
var domain: String
```
- DuckDNS subdomain (without .duckdns.org)
- Saved to UserDefaults automatically
- Example: `"myserver"`

```swift
var token: String
```
- DuckDNS API token
- Saved to UserDefaults automatically
- Keep private - controls your domain

```swift
var updateInterval: TimeInterval
```
- Seconds between IP checks
- Default: 300 (5 minutes)
- Saved to UserDefaults automatically

#### Observable State

```swift
var isRunning: Bool
```
- `true` if service is monitoring
- `false` if stopped

```swift
var lastStatus: String
```
- Human-readable status message
- Values: `"Idle"`, `"Running"`, `"Success"`, `"No change"`, `"Failed: Could not detect IP"`, `"Failed: Update error"`, `"Stopped"`

```swift
var currentIP: String?
```
- Most recent public IP detected
- `nil` if not yet detected

```swift
var localIP: String?
```
- Local network IP address
- Detected on init and when network changes
- `nil` if no active interface

```swift
var lastUpdateTime: Date?
```
- Timestamp of last successful DuckDNS update
- `nil` if no update has occurred

---

### Methods

#### start()

```swift
func start()
```

Begins monitoring IP address and automatic updates.

**Requirements:**
- `domain` must not be empty
- `token` must not be empty

**Behavior:**
- Performs immediate IP check and update
- Starts timer for periodic updates (every `updateInterval` seconds)
- Prints easter egg to console: `🌙 NightGard DDNS watching over [domain] • www.fluharty.me`

**Example:**
```swift
ddnsService.domain = "myserver"
ddnsService.token = "abc123..."
ddnsService.start()
```

---

#### stop()

```swift
func stop()
```

Stops monitoring and cancels the update timer.

**Example:**
```swift
ddnsService.stop()
```

---

#### performUpdate() async

```swift
func performUpdate() async
```

Manually triggers an IP check and update cycle.

**Behavior:**
1. Detects current public IP
2. Compares with last known IP
3. If changed: calls DuckDNS API
4. Updates `lastStatus` and `lastUpdateTime`

**Example:**
```swift
Task {
    await ddnsService.performUpdate()
}
```

---

## Architecture

### IP Detection

#### Local IP (BSD Sockets)

```swift
private func detectLocalIP()
```

- Uses `getifaddrs()` system call
- Checks `en0` and `en1` network interfaces
- Filters for IPv4 (AF_INET) addresses
- Falls back to `nil` if no interface found

#### Public IP (HTTP Services)

```swift
private func detectCurrentIP() async -> String?
```

Tries multiple services in order:
1. https://api.ipify.org
2. https://icanhazip.com
3. https://ifconfig.me/ip

Returns first successful response.

---

### Update Flow

1. Service starts → Immediate update triggered
2. `performUpdate()` called
3. Detect current public IP
4. Compare with last known IP
5. If changed → Call `updateDDNS(ip:)`
6. Update DuckDNS via HTTPS GET
7. Parse response (`"OK"` = success)
8. Update UI properties via `@Observable`
9. Schedule next update on timer

---

### Thread Safety

- All public methods marked `@MainActor`
- Timer callbacks use `Task { @MainActor in ... }`
- Network calls use `async/await`
- No data races or concurrency issues

---

### Persistence

UserDefaults keys:
- `ddns_domain` - String
- `ddns_token` - String
- `ddns_interval` - Double (seconds)

Saved on property `didSet`, loaded in `init()`.

---

## Platform Requirements

```swift
platforms: [
    .iOS(.v17),
    .macOS(.v14)
]
```

**Swift Version:** 6.2+

**Frameworks:**
- Foundation
- Network (for local IP detection)
- SwiftUI (for `@Observable` macro)

---

## Sandbox Configuration (macOS)

For macOS apps, enable **App Sandbox** with network permissions:

1. Select target → **Signing & Capabilities**
2. Add **App Sandbox** capability
3. Under **Network**, enable:
   - ✅ **Outgoing Connections (Client)**

This allows HTTPS to:
- ipify.org
- icanhazip.com
- ifconfig.me
- duckdns.org

---

## CLI Demo Tool

The package includes a CLI demo tool for testing:

```bash
cd /path/to/NightGardDDNS
swift run DDNSDemoTool
```

**Purpose:**
- Allows AI coding assistants to test the module
- No GUI required
- Demonstrates core functionality
- Shows console output with easter egg

---

## Example: Settings View

```swift
import SwiftUI
import NightGardDDNS

struct SettingsView: View {
    @Binding var ddnsService: DDNSService
    @Environment(\\.dismiss) var dismiss

    var body: some View {
        Form {
            Section("DuckDNS Configuration") {
                TextField("Domain", text: $ddnsService.domain)
                    .help("Your subdomain (without .duckdns.org)")

                SecureField("Token", text: $ddnsService.token)
                    .help("API token from duckdns.org")

                Stepper("Update Interval: \\(Int(ddnsService.updateInterval))s",
                       value: $ddnsService.updateInterval,
                       in: 60...3600,
                       step: 60)
            }

            Button("Save") {
                dismiss()
            }
        }
        .frame(width: 400, height: 300)
    }
}
```

---

## Example: Full Implementation

```swift
import SwiftUI
import NightGardDDNS

@main
struct MyApp: App {
    @State private var ddnsService = DDNSService()

    var body: some Scene {
        WindowGroup {
            ContentView(ddnsService: $ddnsService)
                .onAppear {
                    // Auto-start if configured
                    if !ddnsService.domain.isEmpty &&
                       !ddnsService.token.isEmpty {
                        ddnsService.start()
                    }
                }
                .onDisappear {
                    // Stop when app closes
                    ddnsService.stop()
                }
        }
    }
}

struct ContentView: View {
    @Binding var ddnsService: DDNSService
    @State private var showSettings = false

    var body: some View {
        VStack(spacing: 20) {
            // Status display
            VStack(alignment: .leading, spacing: 10) {
                StatusRow(label: "Status", value: ddnsService.lastStatus)
                StatusRow(label: "Local IP", value: ddnsService.localIP ?? "Unknown")
                StatusRow(label: "Public IP", value: ddnsService.currentIP ?? "Unknown")
                StatusRow(label: "Service",
                         value: ddnsService.isRunning ? "Running" : "Stopped")
            }

            // Controls
            HStack {
                Button("Settings") {
                    showSettings = true
                }

                Button(ddnsService.isRunning ? "Stop" : "Start") {
                    if ddnsService.isRunning {
                        ddnsService.stop()
                    } else {
                        ddnsService.start()
                    }
                }
            }
        }
        .padding()
        .sheet(isPresented: $showSettings) {
            SettingsView(ddnsService: $ddnsService)
        }
    }
}

struct StatusRow: View {
    let label: String
    let value: String

    var body: some View {
        HStack {
            Text(label + ":")
            Spacer()
            Text(value)
                .foregroundColor(.blue)
        }
    }
}
```

---

## Building from Source

### Clone Repository

```bash
git clone https://github.com/fluhartyml/NightGardDDNS.git
cd NightGardDDNS
```

### Build Package

```bash
swift build
```

### Run Tests

```bash
swift test
```

### Run CLI Demo

```bash
swift run DDNSDemoTool
```

### Open in Xcode

```bash
open NightGardDDNS.xcodeproj
```

---

## Known Limitations (v1.0.0)

- Only DuckDNS provider supported
- IPv4 only (no IPv6)
- Hardcoded IP detection services
- Manual retry only (no automatic exponential backoff)

---

## Future Enhancements (Planned)

- Additional DDNS providers (Cloudflare, No-IP, Dynu, FreeDNS, Google Domains)
- IPv6 support
- Custom IP detection service configuration
- Combine publishers for reactive programming
- Network reachability monitoring
- Automatic retry with exponential backoff
- Pre-built SwiftUI view components
- Comprehensive unit test suite

---

## Contributing

NightGardDDNS is open source under GPL v3.

**To contribute:**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests
5. Submit a pull request

**Requirements:**
- Follow GPL v3 license terms
- Maintain attribution
- Document all changes
- Include tests for new features

---

## Support

- **Issues:** [GitHub Issues](https://github.com/fluhartyml/NightGardDDNS/issues)
- **Email:** michael@fluharty.com
- **Website:** [fluharty.me](https://fluharty.me)

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
