# Jio JODU51741 5G ODU + OpenWrt: Complete eSIM Setup & Troubleshooting Guide

> **✍️ Original author / Credit:** [u/Interesting-Fail7593](https://www.reddit.com/user/Interesting-Fail7593/) on [r/homelabindia](https://www.reddit.com/r/homelabindia/)
> **Original post:** [Jio JODU51741 5G ODU + OpenWrt: Complete eSIM Setup & Troubleshooting Guide](https://www.reddit.com/r/homelabindia/comments/1yqxwip/jio_jodu51741_5g_odu_openwrt_complete_esim_setup/)
> **Posted:** 2026-12-22 · **Flair:** 🛠️ Guide / Tutorial · **Score:** 65 (96% upvoted)

> **🙏 Credits:** All credit for this guide goes to **u/Interesting-Fail7593**. The unlock prerequisite is [JODU51741-Fastboot-Unlock](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock) by [dc-voltage](https://github.com/dc-voltage). See [CREDITS.md](CREDITS.md) for full attribution.

![Fast.com speed test - 500 Mbps](assets/speedtest_fast_500mbps.png)

> **Archive note:** This repository mirrors the full text and attached image of the Reddit post. Comments are not included. All credits go to the original author.

---

> **Disclaimer:** This guide is for educational and home-lab documentation purposes. All device identifiers (EID, IMEI, ICCID, IMSI, MACs, activation codes) below are replaced with placeholders.

## Hardware & Topology Overview

- **Outdoor Unit (ODU):** Jio `JODU51741` (Qualcomm SDX65 / Quectel RG520F-JO, eSIM-only, Sub6 `n78`) unlocked with [JODU51741-Fastboot-Unlock](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock)
- **Indoor Router(s):** OpenWrt router(s) (e.g., `JioRouter AX6000 JIDU6J11` / `JIDU6911` running OpenWrt)
- **Power:** Original Jio passive PoE injector

> [!CAUTION] **PoE Wiring Warning:** The `JIDU6911` / `JIDU6J11` Ethernet ports do **not** accept or output PoE. Always connect the PoE injector's `PoE` port **only** to the outdoor ODU, and its `LAN` port to the router's **blue WAN** port. Plugging the passive PoE port into a router or PC can permanently damage the Ethernet port.

```
Jio 5G Tower (n78)
       │
[ JODU51741 ODU ]  (192.168.225.1)
       │  (Outdoor Cat5e/Cat6 → PoE Injector "PoE" port)
[ PoE Injector ]
       │  (Patch cable from "LAN" port → Router Blue WAN port)
[ OpenWrt Router ] (192.168.31.1, DHCP + IPv6 Relay)
       │  (5 GHz Wi-Fi 6 / LAN)
[ PC / Phone ]
```

## Part 1: Unlock the JODU51741 ODU (Prerequisite)

Before starting any eSIM CLI or OpenWrt integration steps below, you **must** first unlock your `JODU51741` ODU using the community repository:

- **Repository:** [https://github.com/dc-voltage/JODU51741-Fastboot-Unlock](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock)

> [!WARNING] **Follow every step in the repository carefully!** Double-check all downloaded image sizes (make sure Git LFS binaries are actually downloaded, e.g., `unlocked_recoveryfs.ubi` is ~85.2 MiB and not a ~130-byte pointer file), do not interrupt power during Fastboot flashing, and complete the repository's steps in order:
> 
> *(Note: Even with Step 5 active, you do* ***not*** *need to unmask Jio's services to install your eSIM — Part 3 below shows how to install it directly via* `/usr/sbin/lpa`*.)*

## Part 2: (Optional) Temporary Dual-Router Lab Setup

> [!TIP] **When you can skip Part 2:** You only need this dual-router setup if your laptop has a single network connection (e.g. Wi-Fi only) and you want to stay on your home internet while accessing the ODU Web UI (`https://192.168.225.1/`) through a second router.
> 
> You can **skip straight to Part 3** with a **single router + ODU** if:

If your main router provides your home internet (`192.168.10.1`) and you want to work on a secondary OpenWrt router connected to the ODU **without losing internet on your laptop**:

### Physical Wiring (Temporary Lab Mode)

- **Main Router LAN Port 4** → **Secondary Router LAN Port 1** *(normal LAN port, NOT blue WAN)*
- **ODU (PoE injector** `LAN` **port)** → **Secondary Router Blue WAN Port**

### Finding & Configuring the Secondary OpenWrt Router Over IPv6

Even if the secondary router is on a different IPv4 subnet (e.g. `192.168.1.1`) and unreachable over IPv4, OpenWrt advertises **IPv6 Link-Local** on Layer 2:

```
# Discover OpenWrt routers on your Mac/Linux LAN interface (replace en0 with your interface)
ping6 -c 2 ff02::1%en0
ndp -an   # Linux: ip -6 neigh

# SSH into the secondary router using its IPv6 link-local address
ssh root@fe80::<secondary-router-ll>%en0
```

Once logged into the **secondary router**, run this UCI script to disable LAN DHCP/RA conflicts, assign a static IP on your main subnet (`192.168.10.2`), and keep the ODU isolated on `wan` without hijacking your default route:

```
# 1. Put Secondary LAN on Main Router's subnet (outside DHCP pool)
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.10.2'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='192.168.10.1'
uci -q delete network.lan.dns
uci add_list network.lan.dns='192.168.10.1'
uci set network.lan.delegate='0'

# 2. Disable DHCPv4, DHCPv6, and IPv6 RA on Secondary LAN
uci set dhcp.lan.ignore='1'
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ndp='disabled'

# 3. Keep ODU isolated on blue WAN port without overriding default internet/DNS
uci set network.wan.defaultroute='0'
uci set network.wan.peerdns='0'
uci -q set network.wan6.defaultroute='0'
uci -q set network.wan6.peerdns='0'

uci commit network
uci commit dhcp
/etc/init.d/dnsmasq restart
/etc/init.d/odhcpd restart
/etc/init.d/network restart
```

### Reaching the ODU (192.168.225.1) Directly From Your PC

Verify the secondary router got a DHCP lease (`192.168.225.x`) from the ODU:

```
ssh root@192.168.10.2 'ubus call network.interface.wan status'
```

Then add a temporary route on your PC (or use an SSH tunnel) to open `https://192.168.225.1/` directly:

```
# macOS (temporary route)
sudo route -n add -net 192.168.225.0/24 192.168.10.2

# Linux (temporary route)
sudo ip route add 192.168.225.0/24 via 192.168.10.2

# Alternative without sudo (SSH tunnel → open https://localhost:8443)
ssh -L 8443:192.168.225.1:443 root@192.168.10.2
```

*(Optional)* Add your SSH public key to OpenWrt Dropbear so you don't have to type the password repeatedly:

```
cat ~/.ssh/id_*.pub | ssh root@192.168.10.2 'cat >> /etc/dropbear/authorized_keys && chmod 600 /etc/dropbear/authorized_keys'
```

## Part 3: Installing a Jio True 5G eSIM via /usr/sbin/lpa (Works With Step 5 Active)

### Prerequisites

1. Request the Jio eSIM via the MyJio app / SMS using the ODU's **exact 32-digit EID** (found under ODU Web UI **Status → ODU Device** or via `/usr/sbin/lpa` option `6`).
2. Complete the mandatory **2-hour cooling period** and answer Jio's automated **IVR consent call** (`+91 2235072222`).
3. Ensure your Jio plan has **Jio True 5G (5G SA)** active (since `JODU51741` is an `n78` Sub6 5G SA device).
4. Have your activation code ready in standard GSMA LPA format:

> [!IMPORTANT] **Do NOT delete the original/old Jio eSIM profile before downloading the new one!** Even when an old AirFiber SIM has no active internet plan, it stays attached on Jio's IPv6 provisioning walled garden (`2409:40f2:...`), which **still allows HTTPS over IPv6 to** `smdprd.jio.com:443`. Deleting it first removes the ODU's path to download the new profile.

### Step 1: Connect USB-C and Verify Root ADB + SM-DP+ Connectivity

```
adb devices
adb root
# NOTE on macOS: If USB drops after `adb root`, simply unplug and replug the USB-C cable
# (do NOT reboot the ODU — adbd stays running as root after replug).
adb shell id
```

Verify from inside the ODU that `smdprd.jio.com` is reachable over IPv6:

```
adb shell 'curl -6 -k -I -m 6 https://smdprd.jio.com/'
```

You should see a TLS handshake to `2405:200:1601:c0f0::6b` with certificate `CN=*.jio.com`. *(IPv4* `curl -4` *timing out is normal on the walled-garden profile.)*

### Step 2: Download & Enable the New eSIM Using /usr/sbin/lpa

Because Step 5 of `JODU51741-Fastboot-Unlock` masks Jio background services, the Web UI's **Add eSIM** button silently does nothing. Using the ODU's built-in official Jio LPA SDK CLI (`/usr/sbin/lpa`, `JLPA-SDK-3.3.3`) installs the profile directly **without unmasking any Jio ACS/CWMP services**:

```
adb shell /usr/sbin/lpa
```

Inside the interactive `/usr/sbin/lpa` menu, enter these choices in order:

1. `5` — *LPA Initialize* → wait for `LPA Initialized successfully`
2. `6` — *Get EID* → confirm it matches the 32-digit EID you gave Jio
3. `9` — *Get Profiles Info* → note your current profile(s)
4. `25` — *Download profile using activation code without confirmation code*
   
   - When prompted `Please Enter activationCode`, paste your full string: `LPA:1$smdprd.jio.com$<32-CHAR-CODE>`
   - Wait **~60–90 seconds** while progress advances from `3%` (`LPA_GET_EUICC_INFO1_START`) through `LPA_INITIATE_AUTHENTICATION`, `LPA_AUTHENTICATE_SERVER`, `LPA_HANDLE_NOTIFICATION`, until you see:
5. `15` then `16` — *Get error code & description* → should report `0x0` (`LPA no Error`)
6. `9` — *Get Profiles Info* → confirm your new Jio ICCID appears (`Profile class : 2`, `Profile state : 0`)
7. `10` — *Enable profile by iccid* → enter your **new 20-digit ICCID** → should print `Enable profile success` (automatically disables the old profile as a safe fallback)
8. `29` then `30` — *LPA uninitialize* & *Exit*

### Step 3: Reboot the ODU (Required After Switching Profiles)

`/data/jio_lpa_config.ini` notes that live eUICC refresh (`refreshFlag`) is not supported, so reboot the ODU once your old mobile SIM drops signal / Jio confirms the SIM upgrade:

```
# Via Step 6 CGI (or `adb shell reboot` / power-cycle PoE)
curl -sS -k "https://192.168.225.1/cgi-bin/odu_ctrl.cgi?action=reboot"
```

Wait ~45 seconds, then verify cellular attachment and confirm Step 5 protections are still intact:

```
# Check ODU status (ICCID, Operator, 5G NR signal)
curl -sS -k https://192.168.225.1/cgi-bin/odu_status.cgi

# Verify Step 5 Jio services are still masked (when USB connected)
adb shell 'systemctl is-enabled jio_edc.service jio_heartbeat.service cwmpCPE.service cwmpscript.service'
```

## Part 4: Configuring Standalone OpenWrt Router for Jio True 5G (IPv4 + Native IPv6)

Once the ODU is online, configure your OpenWrt router (`ssh root@192.168.10.2`) as a standalone 5G router on its own subnet (`192.168.31.1/24`) with **IPv6 Relay** (Jio True 5G hands out a `/64` prefix via SLAAC on the ODU rather than DHCPv6-PD, so `odhcpd` relay gives all Wi-Fi/LAN clients native Jio IPv6 alongside IPv4):

```
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.31.1'
uci set network.lan.netmask='255.255.255.0'
uci -q delete network.lan.gateway
uci -q delete network.lan.dns
uci -q delete network.lan.delegate

uci set network.wan.defaultroute='1'
uci set network.wan.peerdns='1'
uci set network.wan6.defaultroute='1'
uci set network.wan6.peerdns='1'

uci set dhcp.lan.ignore='0'
uci set dhcp.lan.start='100'
uci set dhcp.lan.limit='150'
uci set dhcp.lan.leasetime='12h'
uci set dhcp.lan.dhcpv4='server'
uci set dhcp.lan.ra='relay'
uci set dhcp.lan.dhcpv6='relay'
uci set dhcp.lan.ndp='relay'

uci set dhcp.wan6='dhcp'
uci set dhcp.wan6.interface='wan6'
uci set dhcp.wan6.master='1'
uci set dhcp.wan6.ra='relay'
uci set dhcp.wan6.dhcpv6='relay'
uci set dhcp.wan6.ndp='relay'

uci commit network
uci commit dhcp
/etc/init.d/dnsmasq restart
/etc/init.d/odhcpd restart
/etc/init.d/network restart
```

Then:

1. **Unplug** the temporary cable between Main Router Port 4 and Secondary Router LAN 1.
2. **Remove** the temporary static route on your PC:
3. Connect to your OpenWrt router's **5 GHz Wi-Fi** and verify both IPv4 & IPv6:

## Part 5: Troubleshooting Guide (All Real Issues & Diagnostic Commands)

### 1. Web UI "Add eSIM" Shows "Adding profile...", Reloads After 10s, and Nothing Installs

- **Symptoms:** `POST /cgi-bin/cgi/req_esim_install_profile.cgi` returns `{"result": true}`, page reloads after 10 seconds, and no new profile appears.
- **How to diagnose via ADB:**
- **Root Cause:** After Step 5 masks `jio_edc` / `jio_heartbeat` / `cwmpCPE` / `cwmpscript`, `/tmp/gmsg` logs `[sys_event_notify] Connecting socket fail` and `traf-monitor` never invokes `jio_lpa_download_profile()`. Additionally, `esim-settings.html` hardcodes a 10-second reload timer while the real SM-DP+ handshake takes ~65 seconds.
- **Fix:** Use `/usr/sbin/lpa` (Option `25`) directly via `adb shell` as shown in Part 3.

### 2. ODU Web UI Says "Invalid Credentials" Even With the Correct Password

- **Root Cause:** `login.html` displays the generic *"The username or password is incorrect"* message for **any** error other than `'Refuse login'` (including active single-user session locks from another browser or a missing `QSESSIONID` cookie if you opened `/cgi-bin/cm/login.html` directly instead of `/`).
- **Fix:**
  
  - Always open `https://192.168.225.1/` (root URL) in a single browser.
  - Check Chrome DevTools → **Network** → `login_req.cgi` → **Response** to see the actual server `"error"` string.
  - Ensure username (`admin`) is explicitly entered (it is blank by default).

### 3. adb root Drops USB Connection on macOS

- **Symptoms:** Running `adb root && sleep 2 && adb shell ...` returns `timeout expired while waiting for device` or empty `adb devices`.
- **Cause:** Switching Qualcomm SDX65 USB `adbd` to root re-enumerates the USB gadget and can stall macOS USB enumeration.
- **Fix:** Do not chain `sleep` after `adb root`. If USB drops, unplug and replug the USB-C cable (without rebooting the ODU) — `adbd` remains `uid=0(root)` immediately on reconnect.

### 4. After Enabling New eSIM, ODU Stays DISCONNECTED(SEARCHING)

- **Diagnostic AT commands:**
- **What to check:**
  
  - `AT+CIMI` matches your new eSIM's IMSI.
  - `AT+CGDCONT?` shows `1,IPV4V6,jionet`.
  - Your old physical Jio SIM has lost signal (confirming carrier cutover completed).
  - **Reboot the ODU** — live profile switching leaves stale `QCMAP` / `3gcm` state until reboot.

### 5. Step 6 odu_status.cgi Hangs / Times Out (Empty response (rc=4))

- **Symptoms:** `https://192.168.225.1/` still loads fast (`< 0.3s`), but `/cgi-bin/odu_status.cgi` hangs forever until timeout.
- **Root Cause:** `3gcmif` uses a single shared IPC queue to `3gcm` and is **not concurrency-safe** (`/var/log/messages` logs `3gcmif: main ERROR!! wait for cmd_id = 47 ... but receiving cmd_id = 31`). Concurrent hits from LuCI's 5-second Overview polling + another poller or SMS query wedge `3gcmif`.
- **Fix:**
  
  1. Reboot the ODU once to clear the wedged `3gcmif` IPC.
  2. Serialize all ODU HTTP calls on OpenWrt with a single lock (`/tmp/odu_rpc.lock`) and a single background poller caching `/tmp/odu_status_cache.json`, so LuCI's 5-second Overview refresh reads from RAM cache (`< 2 ms`) instead of hitting `odu_status.cgi` concurrently.

### 6. IPv4 ping [1.1.1.1](http://1.1.1.1/) Fails Even Though Internet Works

- **Cause:** Jio True 5G uses IPv6-native routing with 464XLAT/CLAT (`192.0.0.2/27` on `rmnet_data0`), and ICMP to `1.1.1.1` can be dropped while normal IPv4/IPv6 traffic works fine.
- **Fix:** Test IPv4 with `ping -c 2 8.8.8.8` and `curl -4 https://api.ipify.org`, and IPv6 with `ping6 -c 2 2606:4700:4700::1111`.

### 7. Slow Speeds (~90 Mbps or ~280 Mbps vs 400–500+ Mbps)

Run these checks on your OpenWrt router (`ssh root@192.168.31.1`):

```
# 1. Check WAN Ethernet speed (must be 1000 / full, not 100) and cable CRC errors
cat /sys/class/net/wan/speed /sys/class/net/wan/duplex
grep -H . /sys/class/net/wan/statistics/rx_errors /sys/class/net/wan/statistics/tx_errors /sys/class/net/wan/statistics/rx_crc_errors

# 2. Check which Wi-Fi band & PHY bitrate your device is actually using
iw dev | grep -E "Interface|ssid|channel|width"
iw dev phy1-ap0 station dump | grep -iE "Station|signal|bitrate"
iw dev phy0-ap0 station dump | grep -iE "Station|signal|bitrate"
```

- **~90 Mbps cap:** You are either on **2.4 GHz** `HE20` (switch to **5 GHz** `HE80`) or your Ethernet cable negotiated `100 Mbps` instead of `1000 Mbps`.
- **Cat5e vs Cat6:** A healthy Cat5e cable carries full `1000 Mbps` with `0` CRC errors (verify with the counters above). Upgrade to outdoor UV-rated pure copper Cat6 only for weatherproofing / long PoE runs.
- **~250–300 Mbps on Google Speed Test:** Google's built-in test uses a **single-stream M-Lab server** (often in another city). Test with multi-stream [**fast.com**](https://fast.com/) or [**speedtest.net**](https://www.speedtest.net/) on a local Jio server (e.g., 500+ Mbps vs ~280 Mbps on single-stream M-Lab).
- **Low Upload / High Variance:** `JODU51741` uses a **directional** `n78` **panel antenna**. Aim it outdoors toward the Jio tower targeting `RSRP -65 to -75 dBm` and `SINR 20+ dB`.

### 8. LuCI 404 on /_28_odu.js When Packaging Files on macOS

- **Cause:** macOS `tar` embeds hidden AppleDouble `._*` metadata files into tarballs; BusyBox `tar` on OpenWrt extracts them as literal `._28_odu.js` files, which LuCI tries to load as `/_28_odu.js`.
- **Fix:** Always pack tarballs on macOS with `COPYFILE_DISABLE=1 tar --no-xattrs -czf ...`, and clean any stray files on OpenWrt with:

---

## Source & Credits

- **Original post:** [Jio JODU51741 5G ODU + OpenWrt: Complete eSIM Setup & Troubleshooting Guide](https://www.reddit.com/r/homelabindia/comments/1yqxwip/jio_jodu51741_5g_odu_openwrt_complete_esim_setup/)
- **Author:** [u/Interesting-Fail7593](https://www.reddit.com/user/Interesting-Fail7593/)
- **Subreddit:** [r/homelabindia](https://www.reddit.com/r/homelabindia/)
- **Archived:** 2026-12-22 (post content only, comments excluded)
- **Files in this repo:**
  - README.md — full guide (this file)
  - ssets/speedtest_fast_500mbps.png — image attached to the post (Fast.com 500 Mbps result)
  - source/reddit_post_original.md — verbatim markdown extracted from the post
  - source/post_metadata.json — post metadata (title, author, timestamp, flair, etc.)