# Troubleshooting

Solutions to common issues with NightGardDDNS.

---

## Installation Issues

### "App can't be opened because it is from an unidentified developer"

**Problem:** macOS Gatekeeper blocks apps not from the App Store.

**Solution:**
1. Right-click (or Control-click) **NightGardDDNS.app**
2. Select **Open** from the menu
3. Click **Open** in the security dialog

This only needs to be done once. Future launches will work normally.

---

### "App is damaged and can't be opened"

**Problem:** App failed notarization or download was corrupted.

**Solutions:**
1. Re-download the app from GitHub Releases
2. Verify the download completed (check file size)
3. If problem persists, [report an issue](https://github.com/fluhartyml/NightGardDDNS/issues)

---

### App opens but immediately crashes

**Problem:** Missing system requirements or corrupted preferences.

**Solutions:**
1. Verify you're running **macOS 26 or later**
2. Delete preferences:
   ```bash
   defaults delete com.fluharty.NightGardDDNS
   ```
3. Restart the app
4. If crash persists, check Console.app for crash logs

---

## Connection Issues

### "Could not detect IP" Status

**Problem:** Unable to reach IP detection services.

**Possible Causes:**
- No internet connection
- Firewall blocking outbound HTTPS
- All IP detection services are down (unlikely)
- VPN or proxy interfering

**Solutions:**

**1. Check Internet Connection:**
- Open Safari and visit any website
- Verify you can access https://ipify.org

**2. Check Firewall:**
- Open **System Settings** → **Network** → **Firewall**
- If enabled, add NightGardDDNS to allowed apps
- Or temporarily disable firewall to test

**3. Check VPN:**
- Some VPNs block certain services
- Temporarily disable VPN and test
- If VPN is required, add exception for:
  - ipify.org
  - icanhazip.com
  - ifconfig.me

**4. Check App Sandbox (Developers):**
- If you built from source, verify **Outgoing Connections (Client)** is enabled
- Target → Signing & Capabilities → App Sandbox → Network

**5. Test in Terminal:**
```bash
curl https://api.ipify.org
```
Should return your public IP. If not, it's a network/firewall issue.

---

### "Failed: Update error" Status

**Problem:** DuckDNS API call failed.

**Possible Causes:**
- Incorrect domain or token
- DuckDNS service is down
- Network connectivity issues
- API rate limiting (rare)

**Solutions:**

**1. Verify Domain:**
- Open **Settings**
- Domain should be **subdomain only** (no .duckdns.org)
- ✅ Correct: `myserver`
- ❌ Wrong: `myserver.duckdns.org`

**2. Verify Token:**
- Log in to [duckdns.org](https://www.duckdns.org)
- Copy your token from the top of the page
- Paste exactly into Settings (no extra spaces)
- Token looks like: `a7c4a856-3e6f-40e7-84d6-d06fe646b8a1`

**3. Check DuckDNS Status:**
- Visit [duckdns.org](https://www.duckdns.org)
- If site is down, service is temporarily unavailable
- Wait and retry later

**4. Test API Manually:**
```bash
curl "https://www.duckdns.org/update?domains=YOUR_DOMAIN&token=YOUR_TOKEN&ip="
```
Should return `OK`. If not, check domain/token are correct.

**5. Check Network Connection:**
- Same solutions as "Could not detect IP" above

---

## Display Issues

### Local IP shows "Check Network Settings"

**Problem:** No active network interface detected.

**Solutions:**

**1. Connect to Network:**
- Connect to WiFi or plug in ethernet cable
- Verify connection in **System Settings** → **Network**

**2. Check Interface Names:**
- NightGardDDNS checks `en0` and `en1` interfaces
- Most Macs use these for WiFi/Ethernet
- If using unusual setup (USB ethernet, etc.), local IP may not detect

**3. Restart Network:**
- Turn WiFi off and on
- Or disconnect/reconnect ethernet

**4. Check in Terminal:**
```bash
ifconfig | grep "inet "
```
Should show your local IP. If not, it's a system network issue.

---

### Status never changes from "Idle"

**Problem:** Service not started or configuration missing.

**Solutions:**
1. Verify domain and token are configured in **Settings**
2. Click the **Start** button
3. Check for console message: `🌙 NightGard DDNS watching over [domain]`

---

### Updates happening but domain not working

**Problem:** DNS is updated but services aren't accessible.

**Solutions:**

**1. Verify Port Forwarding:**
- NightGardDDNS only updates DNS
- You must configure port forwarding on your router
- Forward external ports to your server's local IP
- Example: Port 443 → 192.168.1.100:443

**2. Test Services Locally First:**
- Click **Local IP** link in app
- Verify your server is accessible on local network
- If not working locally, fix server first

**3. Check DNS Propagation:**
- In Terminal: `nslookup yourdomain.duckdns.org`
- Should show your current public IP
- If not, DuckDNS update may not have propagated yet (wait 1-2 minutes)

**4. Verify Firewall Rules:**
- Server firewall must allow incoming connections
- Router firewall must allow port forwarding

---

## Performance Issues

### App using high CPU

**Problem:** Unusual for this app - should be very lightweight.

**Solutions:**
1. Check **Update Interval** in Settings
   - If set too low (<60s), increase to 300s
2. Restart the app
3. Check Console.app for error loops
4. [Report issue](https://github.com/fluhartyml/NightGardDDNS/issues) with details

---

### Updates not happening on schedule

**Problem:** Timer not firing or app stopped.

**Solutions:**
1. Verify **Service** shows "Running" (green)
2. Check **Last Update** timestamp
3. Restart the service (Stop → Start)
4. Verify **Update Interval** is reasonable (not 3600s = 1 hour)

---

## Development Issues (Building from Source)

### Build Error: "Cannot find 'DDNSService' in scope"

**Problem:** Module not imported.

**Solution:**
```swift
import NightGardDDNS  // Add this at top of file
```

---

### Build Error: Sandbox blocking network

**Problem:** App Sandbox configured without network permissions.

**Solution:**
1. Select target → **Signing & Capabilities**
2. Add **App Sandbox** capability if missing
3. Under **Network**, enable:
   - ✅ **Outgoing Connections (Client)**
4. Clean build folder (**⇧⌘K**) and rebuild

---

### UI not updating when service starts

**Problem:** Missing `@Observable` macro or incorrect state management.

**Solution:**
1. Ensure `DDNSService` is declared with `@Observable` and `@MainActor`
2. Ensure view uses `@State private var ddnsService = DDNSService()`
3. Verify Swift 6.2 is being used

---

### Local IP detection build errors

**Problem:** BSD socket code compatibility issues.

**Solution:**
- Use the simplified BSD socket implementation in v1.0.0
- Avoid Network framework NWPathMonitor (type inference issues)
- See commit history for correct implementation

---

## Getting More Help

### Enable Debug Logging

1. Open **Console.app** (in /Applications/Utilities/)
2. In search bar, filter for: **NightGard**
3. Run NightGardDDNS and watch for errors
4. Look for:
   - IP detection failures
   - API call errors
   - Network permission denials

---

### Collect Diagnostic Information

When reporting issues, include:

1. **macOS version:**
   ```bash
   sw_vers
   ```

2. **App version:** Check **About** in app menu

3. **Error messages:** From Console.app (filter "NightGard")

4. **Network test:**
   ```bash
   curl https://api.ipify.org
   curl "https://www.duckdns.org/update?domains=test&token=test&ip="
   ```

5. **Steps to reproduce:** What you did before the issue occurred

---

### Report a Bug

If you can't solve the issue:

1. [Create an issue on GitHub](https://github.com/fluhartyml/NightGardDDNS/issues)
2. Include diagnostic information above
3. Describe expected vs actual behavior
4. Include screenshots if helpful

---

### Community Support

- **GitHub Discussions:** (if enabled)
- **Email:** michael@fluharty.com
- **Website:** [fluharty.me](https://fluharty.me)

---

## Known Issues (v1.0.0)

### IPv6 not supported
**Status:** Planned for future release
**Workaround:** Use IPv4 only

### Only DuckDNS supported
**Status:** Additional providers planned
**Workaround:** Use DuckDNS (it's free!)

### No automatic retry on transient failures
**Status:** Exponential backoff planned
**Workaround:** Manual restart if needed

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
