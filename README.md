# Raspberry Pi Zero W — SSH Setup

## Overview

Get SSH access to a Raspberry Pi Zero W using this Ubuntu workstation to flash the microSD card.

**Current status:** ✅ Complete — Pi is online and accessible via SSH.

**Pi IP:** `<PI_IP>` / `raspberrypi.local`

---

## Prerequisites

- Raspberry Pi Zero W (assembled, powered on)
- MicroSD card (29.7GB) + USB adapter
- Wi-Fi network credentials
- Another machine on the same network (for SSH client)

---

## Completed Steps

<details>
<summary><strong>OS Setup (Steps 1–6)</strong></summary>

### Step 1: Flash Raspberry Pi OS Lite to microSD

```sh
wget -O /tmp/raspios-lite.img.xz "https://downloads.raspberrypi.com/raspios_lite_armhf/images/raspios_lite_armhf-2024-11-19/2024-11-19-raspios-bookworm-armhf-lite.img.xz"
xz -d /tmp/raspios-lite.img.xz
sudo dd if=/tmp/raspios-lite.img of=/dev/sdc bs=4M status=progress conv=fsync
```

### Step 2: Enable SSH

```sh
sudo mount /dev/sdc1 /mnt/piboot
sudo touch /mnt/piboot/ssh
```

### Step 3: Create user (via custom.toml on first boot)

```sh
echo 'YOUR_PASSWORD' | openssl passwd -6 -stdin
sudo nano /mnt/piboot/custom.toml
```

### Step 4: Configure Wi-Fi (NetworkManager)

Created `/etc/NetworkManager/system-connections/wifi.nmconnection`:

```ini
[connection]
id=<WIFI_SSID>
type=wifi
autoconnect=true

[wifi]
mode=infrastructure
ssid=<WIFI_SSID>

[wifi-security]
key-mgmt=wpa-psk
psk=<HEX_PSK_FROM_wpa_passphrase>

[ipv4]
method=auto

[ipv6]
method=auto
```

File must be `chmod 600`.

**Generate hex PSK:**
```sh
wpa_passphrase "YOUR_SSID" "YOUR_PASSWORD"
```

### Step 5: Fix rfkill (Wi-Fi was blocked by default)

```sh
echo -n "0" | sudo tee /media/flaniganp/rootfs/var/lib/systemd/rfkill/platform-3f300000.mmcnr:wlan
echo -n "0" | sudo tee /media/flaniganp/rootfs/var/lib/systemd/rfkill/platform-soc:firmware:wifi:wlan
```

### Step 6: Boot and connect

```sh
ping raspberrypi.local
ssh <USERNAME>@raspberrypi.local
```

</details>

<details>
<summary><strong>Pi-hole Installation & Configuration (Steps 7–8)</strong></summary>

### Step 7: Install Pi-hole

```sh
curl -sSL https://install.pi-hole.net | sudo TERM=xterm bash /dev/stdin --unattended
sudo pihole setpassword
```

### Step 8: Configure Pi-hole

**Upstream DNS — Cloudflare:**

Edit `/etc/pihole/pihole.toml`:
```toml
upstreams = [
  "1.1.1.1",
  "1.0.0.1"
]
```

**Blocklists:**

| List | Domains |
|------|---------|
| StevenBlack Unified (default) | 82,208 |
| StevenBlack Unified+All (fakenews, gambling, porn, social) | 169,674 |

Added via API:
```sh
curl -X POST 'http://localhost/api/lists?type=block' \
  -H 'Content-Type: application/json' \
  -H 'sid: <SESSION_ID>' \
  -d '{"address":"https://raw.githubusercontent.com/StevenBlack/hosts/master/alternates/fakenews-gambling-porn-social/hosts","comment":"StevenBlack Unified+All","enabled":true,"groups":[0]}'
sudo pihole -g
```

**Privacy level 2** (hide domains and clients in query log):
```toml
privacylevel = 2
```

| Level | What's shown |
|-------|-------------|
| 0 | Show everything |
| 1 | Hide domains |
| 2 | Hide domains and clients |
| 3 | Anonymous mode |

</details>

<details>
<summary><strong>Router Configuration (Steps 9–10)</strong></summary>

### Step 9: Assign static IP on router

**Router:** ASUS GT-AX6000 at `<ROUTER_IP>`

1. **LAN** → **DHCP Server**
2. Scroll to **Manually Assigned IP**
3. Add entry:
   - **MAC:** `<PI_MAC_ADDRESS>`
   - **IP:** `<PI_IP>`
4. Click **+**, then **Apply**

### Step 10: Set Pi-hole as network DNS

**Option A — via DHCP (recommended, forces all LAN clients):**

1. **LAN** → **DHCP Server**
2. **DNS Server (Optional):** `<PI_IP>`
3. **Apply**

**Option B — via WAN:**

1. **WAN** → **Internet Connection**
2. **DNS Server 1:** `<PI_IP>`
3. **DNS Server 2:** `8.8.8.8` (fallback)
4. **Apply**

</details>

---

## Access Points

| Service | URL |
|---------|-----|
| SSH | `ssh <USERNAME>@<PI_IP>` |
| Pi-hole Admin | http://<PI_IP>/admin |
| Router Admin | http://<ROUTER_IP> |

---

## Troubleshooting Notes

| Issue | Root Cause | Fix |
|-------|-----------|-----|
| Wi-Fi not connecting | rfkill blocking wlan | Set rfkill state files to `0` |
| Wi-Fi not connecting | `#` in password | Use hex PSK from `wpa_passphrase` |
| Wi-Fi not connecting | NetworkManager `WirelessEnabled=false` | Set to `true` in NetworkManager.state |
| `.local` doesn't resolve | mDNS not running yet | Use `nmap -sn <SUBNET>/24` |

---

## Connection Info

```sh
ssh <USERNAME>@raspberrypi.local
# or
ssh <USERNAME>@<PI_IP>
```

---

## Notes

- Pi Zero W uses `brcmfmac43430` Wi-Fi chipset
- Raspberry Pi OS Bookworm uses NetworkManager (not wpa_supplicant) by default
- rfkill state is persisted in `/var/lib/systemd/rfkill/`
- If password has special characters (`#`, `$`, etc.), always use hex PSK

---

## Appendix

### Block Disney Plus Ads

Source: r/pihole — u/tisbutaskratch

Disney Plus ads bypass Pi-hole by requesting `diproton-ads-prod-us-east-1.hulu.com.akadns.net`.

**Fix — add regex deny rule in Pi-hole:**

```
diproton-ads-[^\.]*\.hulu\.com\.akadns\.net
```

Add via: Pi-hole Admin → Domains → Regex filter (deny) → paste the above → Add

Works on Phone, iPad, and Roku.
