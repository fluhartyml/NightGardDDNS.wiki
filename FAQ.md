# Frequently Asked Questions (FAQ)

Common questions about NightGardDDNS.

---

## General Questions

### What is Dynamic DNS (DDNS)?

Dynamic DNS is a service that keeps your domain name pointing to your current IP address, even when your IP changes.

**Why you need it:**
- Most home internet connections have "dynamic" IPs that change periodically
- If you run a server at home, you need a way for people to find it
- DDNS automatically updates your DNS record when your IP changes
- You get a consistent domain name instead of memorizing changing IP addresses

**Example:** Instead of connecting to `98.97.23.221` (which might change tomorrow), you connect to `myserver.duckdns.org` (which always works).

---

### Is NightGardDDNS free?

**The app:** Yes, NightGardDDNS is free and open source (GPL v3 license).

**DuckDNS service:** Yes, DuckDNS is completely free - no limits, no premium tiers.

**Requirements:** You only need:
- A Mac running macOS 26+
- An internet connection
- A free DuckDNS account

---

### Why does NightGardDDNS need network permissions?

NightGardDDNS makes HTTPS requests to:
1. **Detect your public IP** (ipify.org, icanhazip.com, ifconfig.me)
2. **Update DuckDNS** (duckdns.org)

Without network access, the app cannot function. The app is sandboxed and only connects to these specific services.

**Privacy:** No personal data is collected or sent beyond what's required for DDNS functionality.

---

### Is my data safe?

Yes. NightGardDDNS:
- ✅ Uses HTTPS for all connections (encrypted)
- ✅ Stores settings locally (UserDefaults - sandboxed)
- ✅ Never sends data to third parties
- ✅ Open source (you can inspect the code)

The only data transmitted:
- Your public IP → to DuckDNS (required for DNS update)
- Your token → to DuckDNS (for authentication)
- Your domain → to DuckDNS (to identify which record to update)

---

## Setup & Configuration

### Where do I get a DuckDNS token?

1. Visit [www.duckdns.org](https://www.duckdns.org)
2. Sign in with GitHub, Google, Reddit, or Twitter/X
3. Your token appears at the top of the page
4. Copy the entire string (looks like `a7c4a856-3e6f-40e7-84d6-d06fe646b8a1`)

---

### Can I use NightGardDDNS with other DDNS providers?

**Currently:** No, only DuckDNS is supported in v1.0.0.

**Future:** Support for additional providers (Cloudflare, No-IP, Dynu, etc.) is planned for future releases.

---

### Do I need to enter ".duckdns.org" in the domain field?

**No!** Only enter your subdomain name.

- ✅ Correct: `myserver`
- ❌ Wrong: `myserver.duckdns.org`

The app automatically appends `.duckdns.org` when making API calls.

---

### What update interval should I use?

**Recommended:** 300 seconds (5 minutes) - good balance

**Use shorter interval (60-120s) if:**
- You need immediate updates when IP changes
- You access your server frequently from remote locations
- Your IP changes often

**Use longer interval (600-900s) if:**
- Your IP rarely changes
- You want to minimize API calls
- You're not time-sensitive about updates

**Note:** DuckDNS has no rate limits, so you can use any interval you prefer.

---

## Technical Questions

### Does NightGardDDNS work with IPv6?

**No,** v1.0.0 only supports IPv4.

IPv6 support is planned for a future release.

---

### Can I run NightGardDDNS on iOS?

**No,** the current app is macOS only (macOS 26+).

The underlying Swift package (DDNSService) is designed for iOS 17+ as well, so an iOS version is technically possible but not currently available.

---

### Does NightGardDDNS run in the background?

**Yes,** once started, NightGardDDNS continues running even if you close the window.

**To completely stop it:**
- Click the "Stop" button, OR
- Quit the app (⌘Q or NightGardDDNS → Quit)

---

### Can I run NightGardDDNS on startup?

Yes! Add it to Login Items:

1. Open **System Settings**
2. Go to **General** → **Login Items**
3. Click the **+** button
4. Navigate to Applications and select **NightGardDDNS**

The app will now launch automatically when you log in.

---

### Does NightGardDDNS configure port forwarding?

**No,** NightGardDDNS only updates DNS records.

To access services from the internet, you need to:
1. Configure port forwarding on your router
2. Forward external ports to your server's local IP
3. Use your DuckDNS domain to connect

Example: Forward port 443 → 192.168.1.100:443 for HTTPS access.

---

## Troubleshooting

### Why does it say "Could not detect IP"?

**Possible causes:**
1. No internet connection
2. Firewall blocking outbound HTTPS
3. IP detection services are down
4. Network configuration issues

**Solutions:**
- Check your internet connection
- Verify "Outgoing Connections" is enabled in App Sandbox (if you built from source)
- See [Troubleshooting](Troubleshooting) page for detailed solutions

---

### Why does it say "Update error"?

**Possible causes:**
1. Incorrect domain or token in Settings
2. DuckDNS service is down
3. Network connectivity issues

**Solutions:**
- Verify domain (subdomain only, no .duckdns.org)
- Verify token is correct (copy/paste from duckdns.org)
- Check DuckDNS status at their website
- See [Troubleshooting](Troubleshooting) page for detailed solutions

---

### Why does Local IP show "Check Network Settings"?

**Possible causes:**
1. Not connected to WiFi or ethernet
2. Using a VPN or unusual network interface
3. Network interface is not en0 or en1

**Solutions:**
- Connect to WiFi or plug in ethernet cable
- Disable VPN temporarily
- Check System Settings → Network for active interfaces

---

### Can I monitor multiple domains?

Not with a single instance. NightGardDDNS monitors one domain per instance.

**Workarounds:**
1. Run multiple instances of the app (not recommended)
2. Use DuckDNS web interface to point multiple subdomains to the same IP

---

## License & Development

### What license is NightGardDDNS under?

**GNU General Public License v3.0 (GPL v3)**

"Share and Share Alike with Attribution Required"

This means:
- ✅ Free to use, modify, and distribute
- ✅ Source code must be provided
- ✅ Modifications must also be GPL v3
- ✅ Attribution to Michael Fluharty required

See [License & Attribution](License-&-Attribution) for full details.

---

### Can I contribute to NightGardDDNS?

Yes! NightGardDDNS is open source.

**To contribute:**
1. Fork the repository on GitHub
2. Make your changes
3. Submit a pull request
4. Follow GPL v3 requirements

See [Developer Documentation](Developer-Documentation) for technical details.

---

### Why does the git history show co-authorship with Claude AI?

NightGardDDNS was developed through transparent human-AI collaboration.

**The GPL v3 license requires:**
- Attribution to all contributors
- Documentation of changes made
- Maintaining license information

The co-authorship attribution is both:
1. **Legally required** by GPL v3 "Share and Share Alike"
2. **Transparent documentation** of how modern open source works

See the [blog post](https://fluharty.me/posts/claude-sessions/nightgard-ddns-v1.html) for the complete story of this pioneering approach to open source development.

---

## Still Have Questions?

- [🔧 Check Troubleshooting](Troubleshooting)
- [📖 Read User Guide](User-Guide)
- [💻 Developer Documentation](Developer-Documentation)
- [📧 Email Support](mailto:michael@fluharty.com)
- [🐛 Report Issue on GitHub](https://github.com/fluhartyml/NightGardDDNS/issues)

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
