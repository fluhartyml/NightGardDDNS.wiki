# Download & Install

Get NightGardDDNS running on your Mac in minutes.

---

## System Requirements

- **macOS 26.0 or later**
- **Internet connection** (for IP detection and DDNS updates)
- **DuckDNS account** (free - see below)

---

## Step 1: Download NightGardDDNS

**[📥 Download NightGardDDNS v1.0.0](https://github.com/fluhartyml/NightGardDDNS/releases/latest)**

Click the link above to download the latest version. The download will be a `.dmg` or `.zip` file.

---

## Step 2: Install the App

### If you downloaded a DMG:
1. Double-click the downloaded `.dmg` file
2. Drag **NightGardDDNS.app** to your **Applications** folder
3. Eject the disk image

### If you downloaded a ZIP:
1. Double-click the downloaded `.zip` file to extract it
2. Drag **NightGardDDNS.app** to your **Applications** folder

---

## Step 3: First Launch

1. Open **Applications** folder
2. Double-click **NightGardDDNS**

**First time only:** macOS may show a security warning because the app is not from the App Store.

**To open it:**
- Right-click (or Control-click) the app
- Select "Open" from the menu
- Click "Open" in the dialog

This only needs to be done once. Future launches will work normally.

---

## Step 4: Get DuckDNS Credentials

NightGardDDNS requires a DuckDNS account to work.

### Create a DuckDNS Account (Free)

1. **Visit:** [www.duckdns.org](https://www.duckdns.org)
2. **Sign in** using one of these options:
   - GitHub
   - Google
   - Reddit
   - Twitter/X
3. **Create a subdomain:**
   - Enter your desired subdomain (e.g., `myserver`)
   - This becomes: `myserver.duckdns.org`
   - Click "Add domain"
4. **Copy your token:**
   - At the top of the page, you'll see your token
   - It looks like: `a7c4a856-3e6f-40e7-84d6-d06fe646b8a1`
   - Copy this entire string

---

## Step 5: Configure NightGardDDNS

1. **Launch NightGardDDNS** if not already open
2. **Click the "Settings" button**
3. **Enter your information:**
   - **Domain:** Your subdomain ONLY (without .duckdns.org)
     - ✅ Correct: `myserver`
     - ❌ Wrong: `myserver.duckdns.org`
   - **Token:** Paste the token from DuckDNS
   - **Update Interval:** Leave at 300 seconds (5 minutes) or adjust
4. **Click "Save"**

Your settings are now saved and will persist between app launches.

---

## Step 6: Start Monitoring

1. **Click the "Start" button** in the main window
2. Watch the console message appear:
   ```
   🌙 NightGard DDNS watching over [your-domain] • www.fluharty.me
   ```
3. **Verify it's working:**
   - **Local IP** should show your network IP (e.g., `192.168.1.100`)
   - **Public IP** should show your internet IP (e.g., `98.97.23.221`)
   - **Domain** should be clickable and open in Safari
   - **Status** should show "Success" after first update
   - **Service** should show "Running" in green

---

## What Happens Next?

NightGardDDNS will now:
- ✅ Check your public IP every 5 minutes (or your configured interval)
- ✅ Update DuckDNS only when your IP changes
- ✅ Display status updates in real-time
- ✅ Continue running even if you close the window (check menu bar)

**Note:** The app must be running to monitor your IP. If you quit the app, monitoring stops.

---

## Troubleshooting Installation

### "App can't be opened because it is from an unidentified developer"
**Solution:** Right-click the app and select "Open", then click "Open" in the dialog.

### "App is damaged and can't be opened"
**Solution:** The app wasn't properly notarized. Try re-downloading, or contact support.

### "Could not detect IP" after starting
**Solution:** Check your internet connection. See [Troubleshooting](Troubleshooting) page.

### "Update error" status
**Solution:** Verify your domain and token are correct in Settings. See [Troubleshooting](Troubleshooting) page.

---

## Next Steps

- [📖 Read the User Guide](User-Guide) to learn all features
- [❓ Check the FAQ](FAQ) for common questions
- [🔧 Troubleshooting](Troubleshooting) if something isn't working

---

**Footer Navigation:**
[Home](Home) • [Download](Download-&-Install) • [User Guide](User-Guide) • [Developer Docs](Developer-Documentation) • [FAQ](FAQ) • [License](License-&-Attribution)

[🔗 GitHub](https://github.com/fluhartyml) • [🔗 X](https://x.com/fluhartyml) • [🔗 LinkedIn](https://linkedin.com/in/fluhartyml)

© 2025 Michael Lee Fluharty. All rights reserved. • Licensed under GPL v3
