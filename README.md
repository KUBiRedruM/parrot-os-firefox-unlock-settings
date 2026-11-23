# Permanently Unlock Firefox ESR Settings on Parrot OS

On **Parrot OS**, Firefox ESR ships with pre-configured system-wide hardening (`00parrot.js` and `policies.json`) that forces specific privacy/security settings (`lockPref`) and enables Enterprise Policies. As a result, any changes you make in `about:preferences` or `about:config` reset every time Firefox restarts.

This guide shows how to permanently disable Parrot OS's forced Firefox overrides using `dpkg-divert` so your custom settings persist—even across `apt` system updates.

---

## Why Settings Keep Resetting

Parrot OS enforces global rules across multiple system paths:
1. `/etc/firefox-esr/00parrot.js` — Global preference locks (`lockPref(...)`).
2. `/etc/firefox/policies/policies.json` & `/etc/firefox-esr/policies/policies.json` — Enterprise Policies (`about:policies`).
3. `/usr/share/firefox-esr/distribution/policies.json` & `/usr/share/firefox/distribution/policies.json` — Distribution-level policy overrides.

*(Note: On modern Debian/Parrot installs, user profiles are stored in `~/.config/mozilla/firefox/` rather than `~/.mozilla/firefox/`.)*

---

## Permanent Fix (Survives Updates)

### 1. Close All Running Firefox Instances
Make sure no background `firefox-esr` processes remain open:
```bash
pkill -9 firefox-esr
```

### 2. Divert and Disable System Overrides
Using `dpkg-divert` renames the files and tells `apt` not to restore them when `firefox-esr` or Parrot configuration packages update:

```bash
sudo dpkg-divert --add --rename --divert /etc/firefox-esr/00parrot.js.disabled /etc/firefox-esr/00parrot.js
sudo dpkg-divert --add --rename --divert /usr/share/firefox-esr/distribution/policies.json.disabled /usr/share/firefox-esr/distribution/policies.json
sudo dpkg-divert --add --rename --divert /etc/firefox/policies/policies.json.disabled /etc/firefox/policies/policies.json
sudo dpkg-divert --add --rename --divert /usr/share/firefox/distribution/policies.json.disabled /usr/share/firefox/distribution/policies.json
```

*(Optional)* If `/etc/firefox-esr/policies/policies.json` also exists on your system, divert it as well:
```bash
sudo dpkg-divert --add --rename --divert /etc/firefox-esr/policies/policies.json.disabled /etc/firefox-esr/policies/policies.json
```

### 3. Verify the Fix
1. Launch Firefox (`firefox &` or via your application menu).
2. Open a new tab and navigate to **`about:policies`**.
3. Confirm it states: **`The Enterprise Policies service is inactive.`**
4. Change any setting in `about:preferences` or `about:config`, restart Firefox, and verify it sticks.

---

## Troubleshooting

* **Still seeing `Active` on `about:policies`?**
  Check if any policy JSON files remain on your system:
  ```bash
  find /etc /usr/share -name "*policies*.json" 2>/dev/null
  ```
* **Want to restore Parrot OS's default hardened settings?**
  Remove the diversions using `--remove --rename`:
  ```bash
  sudo dpkg-divert --remove --rename /etc/firefox-esr/00parrot.js
  sudo dpkg-divert --remove --rename /usr/share/firefox-esr/distribution/policies.json
  sudo dpkg-divert --remove --rename /etc/firefox/policies/policies.json
  sudo dpkg-divert --remove --rename /usr/share/firefox/distribution/policies.json
  ```
## Quick Install (Automated Script)

Download and run the script directly:
```bash
chmod +x unlock-firefox.sh
./unlock-firefox.sh
```

To revert back to Parrot OS's default hardened policies at any time:
```bash
./unlock-firefox.sh --restore
```
