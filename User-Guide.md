# User Guide

Complete guide to using the NightGardDDNS macOS application.

---

## Interface Overview

The NightGardDDNS app features a dark "Liquid Glass" theme with a blue neon knight (♞) as its centerpiece.

### Main Window Elements

**1. Blue Neon Knight Icon**
- Centered at top with cyan gradient glow
- Represents NightGard watching over your domain

**2. Status Information Display**
- **Status:** Current operation status
- **Local IP:** Your network IP address (clickable to open in Safari)
- **Public IP:** Your internet IP address (clickable to open in Safari)
- **Domain:** Your DuckDNS domain (clickable to open in Safari)
- **Last Update:** Timestamp of last successful update
- **Service:** Shows if monitoring is Running (green) or Stopped (red)

**3. Control Buttons**
- **Settings:** Opens configuration sheet
- **Start/Stop:** Begins or halts IP monitoring

---

## Understanding Status Messages

### "Idle"
- Service has not been started yet
- Click "Start" to begin monitoring

### "Running"
- Service is actively monitoring your IP
- Updates will occur automatically

### "No change"
- Your IP was checked but hasn't changed
- No update was sent to DuckDNS (saves API calls)

### "Success"
- IP was updated successfully at DuckDNS
- Your domain now points to your current IP

### "Failed: Could not detect IP"
- Unable to reach IP detection services
- Check your internet connection
- See [Troubleshooting](Troubleshooting) for solutions

### "Failed: Update error"
- DuckDNS API call failed
- Verify your domain and token in Settings
- See [Troubleshooting](Troubleshooting) for solutions

### "Stopped"
- Service was manually stopped via Stop button
- No monitoring is occurring

---

## Clickable Links

All IP addresses and your domain are clickable:

**Local IP** (e.g., `192.168.1.100`)
- Opens `http://192.168.1.100` in Safari
- Access your local network services

**Public IP** (e.g., `98.97.23.221`)
- Opens `http://98.97.23.221` in Safari
- Access your server from the internet

**Domain** (e.g., `myserver.duckdns.org`)
- Opens `http://myserver.duckdns.org` in Safari
- Use your friendly domain name instead of IP

These links help you quickly test if your services are accessible.

---

## Settings Configuration

Click the **Settings** button to configure NightGardDDNS.

### Domain
- Enter ONLY your subdomain name
- ✅ Correct: `myserver`
- ❌ Wrong: `myserver.duckdns.org`
- This is the name you created at DuckDNS

### Token
- Paste your DuckDNS token here
- Found at the top of duckdns.org after logging in
- Looks like: `a7c4a856-3e6f-40e7-84d6-d06fe646b8a1`
- Keep this private - it controls your domain

### Update Interval
- How often to check for IP changes (in seconds)
- **Default:** 300 seconds (5 minutes)
- **Minimum recommended:** 60 seconds (1 minute)
- Lower values = more frequent checks, more API calls
- Higher values = less frequent checks, slower to detect changes

**Save** - Click to save your settings (persists between app launches)

---

## Starting and Stopping

### To Start Monitoring:
1. Ensure domain and token are configured in Settings
2. Click the **Start** button
3. Watch for the console message: `🌙 NightGard DDNS watching over [domain]`
4. Verify status shows "Success" after first update

### To Stop Monitoring:
1. Click the **Stop** button
2. Status will change to "Stopped"
3. No further updates will occur until you start again

**Note:** Closing the window does NOT stop the service. You must click Stop or quit the app.

---

## How It Works

### IP Detection
1. **Local IP:** Detected using BSD sockets (en0/en1 interfaces)
2. **Public IP:** Detected using multiple fallback services:
   - ipify.org
   - icanhazip.com
   - ifconfig.me

If one service is down, the next is tried automatically.

### Update Logic
1. Check current public IP
2. Compare with last known IP
3. If changed:
   - Update DuckDNS via HTTPS
   - Show "Success" status
   - Update "Last Update" timestamp
4. If unchanged:
   - Show "No change" status
   - No API call made (saves bandwidth and API limits)

### Timing
- Updates occur every `Update Interval` seconds
- First update happens immediately after clicking Start
- Timer continues running even if window is closed

---

## Privacy & Network Access

### What Data Is Sent?

NightGardDDNS only sends:
- Your domain name → to DuckDNS
- Your token → to DuckDNS (for authentication)
- Your public IP → to DuckDNS (to update DNS record)

**No other data** is collected, stored, or transmitted.

### Network Connections

The app makes HTTPS requests to:
- **ipify.org** - IP detection (no data stored by them)
- **icanhazip.com** - IP detection (no data stored by them)
- **ifconfig.me** - IP detection (no data stored by them)
- **duckdns.org** - DDNS updates (stores your IP/domain as part of the service)

All connections use HTTPS (encrypted).

---

## Tips & Best Practices

### Choosing Update Interval
- **5 minutes (300s):** Good default for most users
- **1 minute (60s):** If you need fast updates (e.g., remote access critical)
- **15 minutes (900s):** If your IP rarely changes (saves resources)

### Keeping the App Running
- NightGardDDNS must be running to monitor your IP
- Consider adding it to Login Items (System Settings → General → Login Items)
- The app is lightweight and uses minimal resources

### Testing Your Setup
1. After starting, click your domain link
2. It should open your router/server (if port forwarding configured)
3. If using HTTPS, remember to use `https://` in your browser

### Multiple Domains
- NightGardDDNS supports ONE domain per instance
- To monitor multiple domains, run multiple instances (not recommended)
- Better solution: Use DuckDNS to point multiple subdomains to same IP (configure in DuckDNS web interface)

---

## Advanced Usage

### Console Messages
Open Console.app and filter for "NightGard" to see detailed logs:
- IP detection results
- Update API calls
- Error messages

Useful for debugging issues.

### Port Forwarding
NightGardDDNS only updates DNS - it doesn't configure port forwarding.

To access services from the internet:
1. Configure port forwarding on your router
2. Point external ports to your server's local IP
3. Use your DuckDNS domain to access from anywhere

Example: Forward port 443 → 192.168.1.100:443 for HTTPS

---

## Uninstalling

To remove NightGardDDNS:

1. **Stop the service** (click Stop button)
2. **Quit the app** (⌘Q or NightGardDDNS → Quit)
3. **Delete the app:**
   - Open Applications folder
   - Drag NightGardDDNS to Trash
   - Empty Trash
4. **Remove settings (optional):**
   - Open Terminal
   - Run: `defaults delete com.fluharty.NightGardDDNS`

Your DuckDNS domain and token remain active at duckdns.org - delete there if no longer needed.

---

## Need Help?

- [❓ Check the FAQ](FAQ) for common questions
- [🔧 Troubleshooting](Troubleshooting) for specific issues
- [📧 Email Support](mailto:michael@fluharty.com)
- [🐛 Report a Bug](https://github.com/fluhartyml/NightGardDDNS/issues)

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
