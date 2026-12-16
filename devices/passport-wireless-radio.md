# Wireless radio map, access and command guide - BlackBerry Passport (BB10/QNX)

**Device card:** [`devices/passport.md`](passport.md)  
**Device repo:** https://github.com/stanw47/Blackberry-Passport-Research

**Device covered:** `BLACKBERRY-E538`, Passport SQW100-1 (Windermere EMEA Rev 05),
BB10 10.3.3.3216, QNX 8.0, Qualcomm MSM8974AA (Snapdragon 801).

**Snapshot date:** 2026-12-17. Hardware facts and command syntax are stable;
live values in this note (connected state, signal, location on/off, etc.) are
examples from that date and will change.

**Purpose:** one place to answer, for every wireless radio in the Passport:

1. What controller/hardware is it?
2. Where does QNX expose it (processes, devices, PPS objects, firmware)?
3. How do I inspect it from **SSH** or **Term49**?
4. What commands can I safely use to interact with it, and what should I avoid?

This note expands the earlier Blackberry-Passport-Research note
`notes/linux-player-radio-2026-12-12.md`; it does not replace the handoff state
in `notes/HANDOFF-2026-12-13.md`.

---

## 0. The short version

| Radio | Controller / silicon | How QNX talks to it | Best CLI entry point |
|---|---|---|---|
| **Wi-Fi** | Broadcom **BCM4339** (`BCM4339XKUBG`) | SDIO + Broadcom DHD driver | `wl_bcm_dhd -i bcm0 ...` (root), PPS `/pps/services/wifi/*` |
| **Bluetooth** | **Same BCM4339** combo | UART HCI on `/dev/ser2` + QNX `io-bluetooth` | PPS `/pps/services/bluetooth/*`; UI for pairing |
| **FM radio** | **Same BCM4339** (integrated FM receiver, stereo + RDS) | `/dev/serfm1`, `/dev/io-fm`, `libfm_bcm43xx` | Music app UI; PPS `/pps/services/fmradio/status` |
| **NFC** | Broadcom **BCM20795A1** (13.56 MHz NCI controller) | I2C + `nfcservice-nfca3`, `/dev/nfc/*` | PPS `/pps/services/nfc/*`; UI for normal use |
| **Cellular** | **MSM8974AA integrated modem/MPSS** + WTR1625L RF transceiver + RFMD RF7389 PA | QMI over `/dev/ipc_router`; rmnet interfaces `msm0..7` | PPS `/pps/services/cellular/*`, `ifconfig msm0` |
| **GNSS** | **Qualcomm qct_gps / QMI LOC** subsystem | `/dev/geolocation/qct_gps`, `libqct-gps.so` | PPS `/pps/services/geolocation/*`, `/pps/services/gps_xtra/status` |

**Golden rules**

- **Read-only first.** Most useful diagnostics are just `cat` on a PPS file or
  a `status` command.
- **Root is explicit.** Wi-Fi vendor commands (`wl_bcm_dhd`), `tcpdump`, and
  private PPS files need root through `/base/bin/__root`. Do not assume a
  Term49 prompt is root.
- **Do not write PPS `control` files blindly.** They are real control surfaces,
  not log files. Wrong attributes can change radio state or drop connectivity.
- **Use USB as the control channel during Wi-Fi experiments.** SSH over
  `ncm0` (`169.254.0.1`) survives monitor mode, channel changes, MAC changes,
  or Wi-Fi disconnects.
- **Restore anything you change.** In particular, save the current Wi-Fi MAC
  before spoofing and restore it afterwards. Never write
  `perm_etheraddr`/NVRAM for routine work.
- **Only monitor, capture, spoof, or test on networks you own or are
  authorized to test.**

---

## 1. Access: SSH and Term49

### 1.1 SSH from the PC (host -> phone)

The phone is rooted; the normal user is `devuser`. Two paths exist:

- **USB NCM control channel (recommended for radio work):** phone `ncm0` is
  `169.254.0.1`, PC side is `169.254.0.2`. No Wi-Fi dependence.
- **Wi-Fi LAN:** the `bcm0` address shown by `ifconfig bcm0`.

On this setup the Windows host reaches the phone with `Connect.jar` providing
the USB tunnel and a fresh SSH key enrolled per session. The exact helper paths
and current key are in `notes/HANDOFF-2026-12-13.md` (section 3) in the
`Blackberry-Passport-Research` repo. Use the existing procedure there; do not
hard-code or copy the device password into scripts or notes.

Typical SSH invocation shape (Windows OpenSSH needs the legacy QNX algorithms
spelled out):

```text
ssh -i C:\bb\keys\<session-key> ^
  -o HostKeyAlgorithms=+ssh-rsa ^
  -o PubkeyAcceptedAlgorithms=+ssh-rsa ^
  -o MACs=+hmac-sha1 ^
  -o KexAlgorithms=+diffie-hellman-group14-sha1 ^
  -o Ciphers=+aes128-cbc ^
  -o StrictHostKeyChecking=no -o UserKnownHostsFile=NUL ^
  devuser@169.254.0.1
```

Cleanup after SSH work:

- Empty `/var/etc/ssh/authorized_keys` and `/var/etc/ssh/authorized_keys2`
  (as root) when finished.
- Stop `Connect.jar`.
- No persistent SSH keys are intended to remain on the phone.

### 1.2 Root from SSH or Term49: `/base/bin/__root`

The device has the setuid/setgid root bridge:

```text
/base/bin/__root        # mode rwsrwsrwx root:nto, world executable
/var/rootdata/use.root  # present on this phone
```

The proven way to run root commands is to pipe a script to it:

```sh
echo 'wl_bcm_dhd -i bcm0 status' | /base/bin/__root
```

For multi-command scripts:

```sh
cat > /accounts/1000/shared/misc/radio_check.sh <<'EOF'
#!/bin/sh
export PATH=/base/bin:/base/sbin:/base/usr/bin:/base/usr/sbin:/bin:/usr/bin:/sbin:/usr/sbin
wl_bcm_dhd -i bcm0 status
cat /pps/services/wifi/status_public
EOF
/base/bin/__root < /accounts/1000/shared/misc/radio_check.sh
```

Notes about the root shell:

- It is a QNX `ksh`, not Linux bash.
- `head`, `tr`, `curl`, `wget`, `python`, `python3`, `openssl`, `nc`, `telnet`
  were **not present in the base PATH** on this check.
- Present and useful: `cat`, `tail`, `grep`, `awk`, `sed`, `sort`, `find`,
  `ifconfig`, `netstat`, `route`, `traceroute`, `tcpdump`, `wl_bcm_dhd`,
  `wpa_cli`, `sloginfo`, `slog2info`, `pidin`.
- `id`, `whoami`, and `$UID` are not reliable indicators in QNX root `ksh`;
  verify root by running a root-only operation instead.
- `/base/bin/__root` can run a command from Term49 as well as SSH; use the same
  pipe/script patterns.

### 1.3 Term49 on the phone

Installed package path on this unit:

```text
/apps/com.example.Term49.gYABgFEqMSpja5S6kL.DWpWmq50
```

What Term49 does, from its installed package/source behavior:

- It is a native BB10 terminal emulator built around **mksh**.
- Its shell starts as `mksh -l` and prepends its private tools
  (`mksh`, `ssh`, `scp`, `sftp`, `ssh-keygen`) from its app `native/root/bin`
  to `PATH`.
- It `chdir`s to the app `$HOME`; it reads prefs from `.term49rc` in that
  `$HOME` (created on first run). If it has never been launched, the sandbox
  data directory may not exist yet.
- Use `/accounts/1000/shared/misc` as the shared working directory for scripts
  and captures so SSH, Term49, and BerrySploit all see the same files.

Inside Term49, set a predictable QNX PATH first:

```sh
export PATH=/base/bin:/base/sbin:/base/usr/bin:/base/usr/sbin:/bin:/usr/bin:/sbin:/usr/sbin:$PATH
```

A tiny root helper for Term49 (and for devuser SSH):

```sh
r() { echo "$*" | /base/bin/__root; }
r 'wl_bcm_dhd -i bcm0 status'
```

For complex quoting or multiple commands, write a script and pipe the script
file as shown in section 1.2. That avoids shell-quoting mistakes.

Term49 includes its own `ssh`, `scp`, and `sftp`, so it can also connect out
from the phone or copy files within the shared filesystem. It does **not**
need an SSH tunnel to the phone for local radio commands.

**BerryCore note:** earlier notes recorded BerryCore v0.90.0 at
`/accounts/1000/shared/misc/berrycore`. On the 2026-12-17 check that directory
was not present (`berrycore`, `clitools` absent). The base QNX commands in this
note still work. If BerryCore is reinstalled later, source its `env.sh` for
extra Unix utilities; do not assume it is present.

### 1.4 How to read and write QNX PPS

Most radio status lives in **PPS** (Persistent Publish/Subscribe) under
`/pps/services/...`. QNX exposes PPS objects as files:

```sh
# Read a snapshot
cat /pps/services/wifi/status_public

# Watch changes until Ctrl-C (quote the '?')
cat '/pps/services/wifi/status_public?wait,delta'
```

Permissions vary by object. If `cat` returns permission denied from devuser or
Term49, wrap it:

```sh
echo 'cat /pps/services/cellular/radioctrl/status_private' | /base/bin/__root
```

Writing follows QNX's attribute format:

```text
# Append/update one attribute in a control object (if you know the attribute):
echo 'attribute_name:type:value' >> /pps/services/.../control

# Types: plain string with ::, number with :n:, boolean with :b:, JSON with :json:
```

Only use `>>` on a control object when you specifically know the object's
documented/observed protocol. `>` replaces the whole object and can wipe other
attributes. The commands in the radio sections below are intentionally
read-only unless an interaction subsection explicitly says otherwise.

---

## 2. Wi-Fi - Broadcom BCM4339

### 2.1 Hardware and capabilities

- **Chip:** Broadcom **BCM4339** combo (`BCM4339XKUBG`), shared with Bluetooth
  and FM radio.
- **Standards:** IEEE 802.11a/b/g/n/ac, dual-band:
  - 2.4 GHz: 802.11b/g/n
  - 5 GHz: 802.11a/n/ac
- **Streams:** **1x1 single-stream**, 20/40/80 MHz, VHT up to 433.3 Mbps PHY.
  It is not a 2x2 MIMO part.
- **Interfaces:** `bcm0` is the station interface; `bcm1` is the second/P2P
  interface. Wi-Fi Direct / P2P uses `bcm1` and `wifi_p2p_mgr`.
- **Other functions on the same radio:** Wi-Fi Direct, Miracast/Wi-Fi Display,
  mobile hotspot/tethering, DLNA, 802.11k/r features.
- **QNX driver/CLI:** Broadcom DHD stack; `/base/usr/sbin/wl_bcm_dhd`
  (`wl0 ... version 6.38.9.13`, also symlinked at `/var/wlan/wl`). The
  executable is root/`nto` only, so run `wl_bcm_dhd` through `/base/bin/__root`.
- **Firmware/config files:**
  - `/base/lib/firmware/bcm/firmware_bcm4339.bin`
  - `/base/lib/firmware/bcm/bcm_cfg_bcm4339_windermereemea_11.ini`
  - `/base/lib/firmware/bcm/bcm_blob_bcm4339_windermereemea.bin`
  - `/base/lib/firmware/bcm/lte_coex/lte_coex_windermereemea.cfg`
  - `/base/lib/firmware/bcm/wlan_sar_windermereemea.cfg`
  - `/var/wlan/` symlinks point at these plus `dhd`, `wl`, `wlm`, `wpa_cli`.

### 2.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| Station interface | `bcm0` |
| P2P/second interface | `bcm1` |
| WPA supplicant | `/base/usr/sbin/wpa_supplicant` (`-Dbroadcom -i bcm0`) |
| QNX Wi-Fi PPS glue | `/base/usr/sbin/wpa_pps` |
| Network manager | `/base/usr/sbin/net_pps`, `wireless_manager` |
| P2P manager | `/sbin/wifi_p2p_mgr` |
| DHCP/auto-IP | `dhclient`, `autoipd` (network manager owns these) |
| Supplicant socket | `/var/wlan/wpa_supplicant/bcm0` |
| Config | `/etc/wpa_supplicant.conf` (WPS/device settings; saved networks are in PPS/UI) |
| Wi-Fi PPS | `/pps/services/wifi/`, `/pps/services/wifi_p2p/` |
| Addressing PPS | `/pps/services/networking/status_public`, `/pps/services/networking/interfaces/bcm0`, `bcm1` |

Useful PPS files:

- `/pps/services/wifi/status_public` - world-readable summary: `radio_power`,
  `wifi_connected`, `wifi_connection_state`, `scan_results`, `user_profiles`,
  `wlan_p2p_power`, `wlan_p2p_state`.
- `/pps/services/wifi/status` - richer wpa-owned state: `ip_config`,
  `wifi_status`, `wifi_macaddress`, `wifi_connected_*`, link quality, last
  event. Root normally needed.
- `/pps/services/wifi/status_p2p` - P2P summary.
- `/pps/services/wifi_p2p/manager/status`, `manager/control`, `send/control` -
  P2P manager/send control and state.
- `/pps/services/networking/status_public` - default interface/gateway/DNS.
- `/pps/services/networking/interfaces/bcm0` - link address, IP, gateway, DNS,
  up/connected state.
- `/pps/services/wifi/control`, `limited/control`, `restricted/control` -
  writable control objects; **do not experiment on these without a known
  protocol**.

### 2.3 Read-only checks (SSH and Term49)

Run as root via the helper for anything using `wl_bcm_dhd`:

```sh
# Root helper reminder
export PATH=/base/bin:/base/sbin:/base/usr/bin:/base/usr/sbin:/bin:/usr/bin:/sbin:/usr/sbin:$PATH
r() { echo "$*" | /base/bin/__root; }

r 'ifconfig -a'
r 'ifconfig bcm0'
r 'wl_bcm_dhd -i bcm0 status'
r 'wl_bcm_dhd -i bcm0 ver'
r 'wl_bcm_dhd -i bcm0 cap'
r 'wl_bcm_dhd -i bcm0 channel'
r 'wl_bcm_dhd -i bcm0 chanspec'
r 'wl_bcm_dhd -i bcm0 cur_etheraddr'
r 'wl_bcm_dhd -i bcm0 perm_etheraddr'
r 'cat /pps/services/wifi/status_public'
r 'cat /pps/services/wifi/status'
r 'cat /pps/services/networking/status_public'
r 'cat /pps/services/networking/interfaces/bcm0'
r 'netstat -rn'
r 'pidin | grep -Ei "wpa|wireless|p2p|dhclient"'
```

What the fields mean:

- `wl status` shows current SSID/BSSID/channel, RSSI/noise, rates, security
  (RSN/WPA-PSK/AES-CCMP), and VHT capabilities.
- `wl ver` shows the QNX Broadcom driver version (`6.38.9.13` on this unit).
- `wl cap` lists driver capabilities (monitor, promisc, P2P, VHT, etc.).
- `cur_etheraddr` is the active MAC; `perm_etheraddr` is Broadcom's default
  value (`00:90:4C:C5:12:38` on this unit), **not** the factory board MAC.
- `wifi/status_public` `wifi_connection_state` is the easiest quick check of
  connected/SSID/channel; `scan_results` is a JSON array of the last scan.
- `networking/interfaces/bcm0` is the best source for current IP/DNS/gateway.

### 2.4 Interacting with Wi-Fi

#### A. Monitor mode and packet capture

Monitor mode works on the internal BCM4339, but it is QNX/Broadcom-specific.
There is no new `mon` interface: frames arrive on `bcm0`.

```sh
# Root shell/script; substitute a writable capture path
wl_bcm_dhd -i bcm0 channel <channel-number>       # optional: park on target channel
wl_bcm_dhd -i bcm0 monitor 1
wl_bcm_dhd -i bcm0 monitor_promisc_level +promisc
tcpdump -i bcm0 -w /accounts/1000/shared/misc/wifi_capture.pcap

# Stop capture with Ctrl-C, then leave monitor mode:
wl_bcm_dhd -i bcm0 monitor 0
wl_bcm_dhd -i bcm0 monitor_promisc_level 0
```

Important details:

- **One channel at a time.** `wl_bcm_dhd ... channel <n>` changes the radio
  channel; the associated station link may drop or need to reconnect. Use USB
  `ncm0` for control while doing this.
- **Scanning while associated:** the stock driver blocks/limits `wl scan` /
  `escan` while associated. Monitor capture on a single channel is the reliable
  way to discover APs; BerrySploit already implements monitor capture + AP
  parsing.
- **Capture format:** QNX `tcpdump` labels the file as Ethernet (DLT 1), but
  `wl monitor 1` frames are really 802.11 frames and can contain an 8-byte
  Broadcom monitor field plus normal Ethernet duplicates. Convert before using
  `aircrack-ng`:

  ```text
  python tools/linux-player/qnx_mon_pcap.py wifi_capture.pcap capture_80211.pcap
  ```

  The converter drops Ethernet duplicates, moves LLC/SNAP back next to the
  802.11 header, and writes link type 105 (`DLT_IEEE802_11`).
- **Do not run `tcpdump -y IEEE802_11` on `bcm0`:** the QNX driver rejects that
  DLT request.

#### B. Injection / deauth: known blocked on stock driver

- `wl_bcm_dhd ... actframe` exists but sends **Vendor-specific Action frames**
  only, not arbitrary 802.11 deauth frames.
- `pkteng_start` is exposed by `wl` but the QNX/BCM4339 path returned
  `Operation not supported` / unusable for deauth; `frameburst` is a fixed
  test-burst pattern.
- `aireplay-ng`/`aircrack-ng` live injection does not understand this QNX
  driver.
- **Conclusion:** real deauth injection is not available on the stock driver.
  BerrySploit's WPA2 workflow therefore relies on capturing a natural
  client reconnect/handshake. Deeper Broadcom radiotap/firmware research or a
  different radio is required for real injection.

#### C. MAC address spoofing (volatile)

The Broadcom CLI exposes get/set of the current hardware address:

```sh
# Read current and Broadcom default (run as root)
wl_bcm_dhd -i bcm0 cur_etheraddr
wl_bcm_dhd -i bcm0 perm_etheraddr

# Save the current value somewhere safe FIRST, then:
wl_bcm_dhd -i bcm0 cur_etheraddr 02:XX:XX:XX:XX:XX

# Reconnect Wi-Fi (toggle Wi-Fi in Settings or otherwise reassociate) and verify:
wl_bcm_dhd -i bcm0 cur_etheraddr
ifconfig bcm0

# Restore the saved original:
wl_bcm_dhd -i bcm0 cur_etheraddr <saved-original>
```

Rules and caveats:

- Use a **locally administered unicast** MAC (`02`, `06`, `0A`, `0E`, ... in
  the first octet). Do not clone a real neighbor's MAC.
- **Restore from your recorded snapshot.** Do not restore from
  `perm_etheraddr`; that is a Broadcom default value, not this phone's factory
  MAC. Rebooting/driver reload should return to the default current MAC, but
  verify.
- The command surface/capability was verified with `wl cur_etheraddr` and the
  driver help; the live set is intentionally left as a controlled procedure
  because changing the MAC while associated can drop the current link and DHCP
  lease.
- `bcm1` (P2P) has its own MAC and is not changed by the `bcm0` command.
- Bluetooth has a separate MAC (`btaddr` in Bluetooth PPS); `wl` does not
  change it.
- Some enterprise 802.1X/device-authenticated networks reject changed MACs.
  Captive portals may treat a new MAC as a new client and re-prompt for login
  or payment; this is not a reliable auth/payment bypass.

#### D. Captive portal checks

Base QNX has no `curl`/`wget`/`python`; BerrySploit already has native HTTP
probing, and Term49 bundles `ssh`/`scp`/`sftp` but not curl. Options:

- Use BerrySploit's native HTTP probe/portal helper (section to be added in
  the app), or a small compiled helper.
- If `curl`/`wget` is later available (BerryCore/custom binary), the probe
  logic is:

  ```text
  http://connectivitycheck.gstatic.com/generate_204
  http://captive.apple.com/hotspot-detect.html
  http://www.msftconnecttest.com/connecttest.txt
  ```

  A `204`/expected body means open internet; a `200`/`302` with a portal page
  or `Location:` header means captive portal. Many portals hijack DNS and
  intercept any plain HTTP request, so a failed DNS lookup does not prove there
  is no portal.
- Check the default gateway/interface first:
  `cat /pps/services/networking/status_public`.
- Open the portal page in the native BB10 Browser (long URLs can be copied via
  BerrySploit's detail/copy pages); after login, recheck
  `/pps/services/networking/status_public` and retry the HTTP probe.
- HTTPS-only interception will produce certificate errors; use plain HTTP for
  detection and the Browser for the login page.

#### E. Wi-Fi Direct / Miracast / hotspot

- Wi-Fi Direct: `bcm1`, `wifi_p2p_mgr`, `/pps/services/wifi_p2p/manager/status`,
  `/pps/services/wifi/status_public` (`wlan_p2p_power`, `wlan_p2p_state`).
- Miracast/Wi-Fi Display: `/pps/services/miracast/status` (control exists too;
  use UI unless you know the protocol).
- Hotspot/tethering: PPS `/pps/services/wifi` (`lan_tether_*`,
  `lan_tether_interface::bcm1`) and `/pps/services/networking/tethering`.
- These are not extra radios; they share the BCM4339.

---

## 3. Bluetooth - same Broadcom BCM4339 combo

### 3.1 Hardware and capabilities

- **Controller:** same Broadcom **BCM4339** combo; 2.4 GHz ISM (2402-2480 MHz),
  Class 1 per Passport specification.
- **Bluetooth version:** Passport is specified as Bluetooth 4.0 + LE; the
  BCM4339 silicon supports Bluetooth 4.1 + BLE. QNX currently exposes both
  Classic and BLE/GATT.
- **Firmware/HCD:** `/base/lib/firmware/bluetooth/BCM_BCM4339_Windermere.hcd`;
  QNX PPS reports firmware `BCM4339 <W Series-0060>`.
- **Physical path:** UART HCI on `/dev/ser2`, handled by
  `/base/sbin/devc-uartdm_hci-winbt` (started with the Windermere HCD file),
  then QNX `io-bluetooth` and the QNX Bluetooth profile managers.

### 3.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| HCI UART | `/dev/ser2` |
| UART/Bluetooth driver | `/base/sbin/devc-uartdm_hci-winbt` |
| Bluetooth manager | `/base/sbin/io-bluetooth`, `/base/usr/sbin/blueman` |
| BLE GATT | `/base/usr/sbin/bluegatt`, `/dev/io-bluetooth/blemgr`, `/dev/io-bluetooth/btmgr` |
| Profile setup | `/base/etc/system/config/bluetooth-phone-qc-bcm.conf` |
| PPS settings | `/pps/services/bluetooth/settings` |
| PPS status | `/pps/services/bluetooth/status/a2dp`, `status/hfpg` |
| PPS public APIs | `/pps/services/bluetooth/public/control`, `btle`, `btgatt`, `btgattsrv`, `service` |
| Other PPS | `/pps/services/bluetooth/network/status`, `map_services/`, `remote_devices/`, `bthid/`, `auth/` |

The config file has a generic/stale-looking `patchfile` line (`BCM4334.hcd`),
but the running `devc-uartdm_hci-winbt` command uses the correct
`BCM_BCM4339_Windermere.hcd`. Trust the running process/HCD for hardware ID.

### 3.3 Read-only checks

```sh
cat /pps/services/bluetooth/settings
cat /pps/services/bluetooth/status/a2dp
cat /pps/services/bluetooth/status/hfpg
cat /pps/services/bluetooth/public/btle
cat /pps/services/bluetooth/public/btgatt
ls -l /pps/services/bluetooth/remote_devices
ls -l /dev/ser2 /dev/io-bluetooth
pidin | grep -Ei 'bluetooth|blueman|bluegatt|uartdm'
```

How to read `settings`:

- `enabled:b:true` - Bluetooth service enabled.
- `bt_disabled:n:0` - radio not disabled (0 = enabled).
- `low_energy_disabled:n:0` - BLE enabled.
- `firmware::BCM4339 <W Series-0060>` - controller firmware string.
- `btaddr::...` - Bluetooth MAC address (separate from Wi-Fi `bcm0` MAC).
- `hfp_disabled:n:1` in the 2026-12-17 snapshot means HFP is disabled in
  settings; `a2dp`, `spp`, `pan`, etc. have their own flags. Absence of an
  active connection is normal when nothing is paired/connected.
- `/pps/services/bluetooth/public/btle` and `btgatt` files are writable
  public control/status endpoints; treat writes as protocol-level changes.

### 3.4 Interacting with Bluetooth

- **Normal use:** pair, scan, connect, enable/disable via BB10 Settings >
  Networks and Connections > Bluetooth. That is the supported control path.
- **No standard Bluetooth CLI is installed** on the base QNX image: there is
  no `hcitool`, `bluetoothctl`, `gatttool`, `l2ping`, or `sdptool`.
- `blueman` and `bluegatt` are services/daemons, not interactive scan CLIs.
  `pps-bluetooth`, `BtTransportDevice`, `btftmapp` exist in the image as
  system/factory plumbing; do not use factory/test tools for normal pairing.
- Scripted pairing/scanning/GATT would require talking to
  `/pps/services/bluetooth/public/*` or `io-bluetooth` APIs (undocumented
  protocol) or writing a QNX app; there is no one-line safe CLI equivalent to
  Wi-Fi's `wl`.
- **Bluetooth MAC spoofing:** not supported through `wl_bcm_dhd`; the Bluetooth
  MAC comes from the Bluetooth controller/NVRAM and would require vendor/NVRAM
  changes. Do not confuse `btaddr` with the Wi-Fi `cur_etheraddr`.
- Use `slog2info`/`sloginfo` to inspect Bluetooth service logs if pairing fails;
  root may be needed for full logs.

---

## 4. FM radio - integrated in BCM4339

### 4.1 Hardware and capabilities

- **Receiver:** integrated FM receiver inside the **BCM4339** combo.
- **Features:** FM stereo + RDS (Passport specification); receive-only.
- **Antenna:** the wired headset/headphones act as the FM antenna; without a
  headset plugged into the 3.5 mm jack, reception is not expected to work.
- **QNX stack:** Broadcom FM library `/base/lib/libfm_bcm43xx.so`, `/dev/io-fm`,
  `/dev/serfm1`, `/pps/services/fmradio/status`.

### 4.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| FM control device | `/dev/io-fm` |
| FM serial/transport | `/dev/serfm1` (owned by `io-bluetooth`/Bluetooth group) |
| FM library | `/base/lib/libfm_bcm43xx.so` (also `libfm.so`, `libfmcmdlib.so`) |
| PPS status | `/pps/services/fmradio/status` |
| Test/factory helpers | `/base/bin/fmtransport`, `/base/bin/fmftmapp` (internal factory tools, not normal CLI) |

The normal Music app starts the FM service when FM Radio is opened with
headphones connected. In the 2026-12-17 check, `fmresmgr` was not running and
`/pps/services/fmradio/status` contained only `@status` (idle). That is not a
failure indication.

### 4.3 Read-only checks and interaction

```sh
cat /pps/services/fmradio/status
ls -l /dev/io-fm /dev/serfm1
ls -l /base/lib/libfm_bcm43xx.so*
pidin | grep -Ei 'fm|fmres'
```

- **Normal interaction:** plug in headphones, open **Music -> FM Radio** (or
  the BB10 radio UI), tune/scan there. FM may be hidden by carrier/admin
  policy in the Music app.
- **No documented CLI** exists for tuning or RDS readout. `fmtransport` and
  `fmftmapp` are internal/factory test utilities; avoid them unless doing
  controlled factory-mode work.
- **Do not open `/dev/serfm1` directly** while Bluetooth/FM services are
  active; it is shared combo transport plumbing. There is no FM transmit mode
  on this hardware.

---

## 5. NFC - Broadcom BCM20795A1

### 5.1 Hardware and capabilities

- **Controller:** Broadcom **BCM20795A1** (NFC NCI controller), separate from
  the BCM4339 combo.
- **Active firmware:** `/var/etc/nfc/nfcFirmware.version` is a symlink to
  `/etc/nfc/nfcFirmware.version.BCM20795A1` and reports
  `FW Patch 0003.0078`; the QNX tuning config selects the BCM20795A1
  (`20795A10`) configuration for `WINDERMEREEMEA`.
- **Interface:** I2C to the application processor; 13.56 MHz NFC.
- **Modes:** reader/writer, card emulation/HCE, peer-to-peer; secure-element
  routing to embedded SE (`ese`) and SIM/UICC (`uicc`).
- **Physical:** NFC antenna coil is in the back cover area.

### 5.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| NFC service | `/base/usr/bin/nfcservice-nfca3` (and `nfcservice`, `nfc_ctrlinit`) |
| Device endpoints | `/dev/nfc/public`, `/dev/nfc/internal`, `/dev/nfc/ese`, `/dev/nfc/uicc` |
| Libraries | `/base/lib/libnfca3.so`, `/base/lib/dll/nfca3_nfa.so`, `stp-handler-nfc.so` |
| PPS root | `/pps/services/nfc/` |
| PPS status/info | `/pps/services/nfc/status`, `info`, `channel_status`, `vendor_info` |
| PPS settings | `/pps/services/nfc/settings`, `controller/settings`, `nfca/settings` |
| PPS security | `/pps/services/nfc/seServices`, `escr_control`, `aid_handlers`, `defaultHandlers` |
| Test object | `/pps/services/nfc/test/control`, `/pps/services/nfc/test/status` (factory/escreen use) |
| Firmware/config | `/base/etc/nfc/`, `/var/etc/nfc/` |
| Android runtime equivalent | `nfc_nci.bcm2079x` HAL / `/dev/bcm2079x` in the separate Android prototype dump, not the BB10 QNX stack |

### 5.3 Read-only checks

```sh
cat /pps/services/nfc/status
cat /pps/services/nfc/info
cat /pps/services/nfc/settings
cat /pps/services/nfc/controller/settings
cat /pps/services/nfc/channel_status
cat /pps/services/nfc/vendor_info
ls -l /var/etc/nfc/nfcFirmware.version
ls -l /dev/nfc
ls -l /base/etc/nfc
pidin | grep -i nfc
```

Understanding the fields:

- `/pps/services/nfc/status` has `serviceEnabled`; in the 2026-12-17 check it
  was `false`, while `/pps/services/nfc/controller/settings` had
  `ControllerEnable:b:true`. If NFC seems dead, first enable NFC in BB10
  Settings; the controller itself was present.
- `/pps/services/nfc/info` shows live events/counters:
  `CARD_DETECT`, `EMULATION`, `P2P_LINK_INITIATOR`, `P2P_LINK_TARGET`
  (all zero when idle).
- `channel_status`, `seServices`, and `escr_control` show NCI/secure-element
  state; read them as snapshots.

### 5.4 Interacting with NFC

- **Normal use:** BB10 Settings -> NFC for on/off; tag reading/writing, Android
  Beam/P2P, HCE/card emulation, and secure-element apps use the system NFC
  service. There is no stock `nfc-tool` CLI for dump/emulate.
- `/pps/services/nfc/test` exists for factory/escreen diagnostics; do not
  write `test/control` or `escr_control` without the matching test protocol.
- Raw NCI/tag I/O from a custom native app would need to own/coordinate with
  `nfcservice-nfca3` and `/dev/nfc`; starting a second owner can conflict with
  the system service. For the Android prototype, remember it uses its own
  `/dev/bcm2079x` HAL and is not the BB10 QNX path.
- Do not stop `nfcservice-nfca3` casually; it is part of normal NFC operation.

---

## 6. Cellular - Qualcomm MSM8974AA modem / MPSS

### 6.1 Hardware and capabilities

- **Modem:** integrated in the **Qualcomm MSM8974AA (Snapdragon 801)** SoC;
  there is no separate discrete cellular modem chip in the software inventory.
  QNX loads the modem firmware as a standalone subsystem image:
  - `/radio/lib/firmware/modem.mdt`
  - `/radio/lib/firmware/qdsp6sw.mbn`
  - `/radio/lib/firmware/mba.mbn`
  - `/radio/lib/firmware/dsp2.mbn`
- **RF path (from Passport teardown/spec):** Qualcomm **WTR1625L** RF
  transceiver and **RFMD RF7389** power amplifier, plus the board's filters,
  duplexers, switches, and antennas.
- **Active QNX firmware on 2026-12-17:** `MPSS.DI.2.0.1.c1.16-00029-M8974AAAAANPZM-1`
  (SVN 20, Feb 10 2016). Radio stack build: `Official SBA 8974 QNX CS8.16`
  (`/radio/mp.p4build`); `/radio/adsp.p4build` shows ADSP `M8974`.
- **Technologies enabled on this EMEA unit:** GSM, UMTS, LTE. CDMA capability
  is 0; this is not a CDMA/Verizon-style unit.
- **Bands (from QNX capability masks; match Passport specs):**
  - **GSM:** 850 / 900 / 1800 / 1900 MHz (mask 15 = bands 1-4)
  - **UMTS/HSPA+:** bands 1, 2, 4, 5/6, 8 (mask 187 = bits for
    1,2,4,5,6,8; 2100/1900/1700/850/900 MHz class)
  - **LTE:** bands **1, 2, 3, 4, 5, 7, 8, 13, 17, 20**
    (594143 = 0x910DF = `1,2,3,4,5,7,8,13,17,20`)
  - LTE Cat 4 class; single **nano-SIM** (4FF), 1.8 V/3.0 V.
- Live example on 2026-12-17: active network was LTE; `active_bands` LTE mask
  was 4 (band 3) and data interface `msm0` was up.

### 6.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| Radio manager | `/radio/bin/modemcond`, `qct_rrm`, `cellular-restarter` |
| Cellular services | `/radio/bin/cellular-services`, `cellular-control`, `cellular-voice-service`, `pi_service`, `ims_rrm` |
| QMI/AT/diagnostic helpers | `/base/bin/mis`, `/base/bin/qcnv`, `/radio/bin/atparser`, `diag_mux`/`rim_diag_mux` |
| Data interfaces | `msm0`..`msm7` (`msm0` is the active data bearer; others idle/point-to-point) |
| QMI transport | `/dev/ipc_router` |
| Modem devices | `/dev/msm0`, `/dev/qmux`, `/dev/diag`, `/dev/rimdiag`, `/dev/modemcond`, `/dev/radio/` |
| Config/firmware | `/radio/etc/modem_cfg`, `supported_devices.txt`, `/radio/mp.p4build`, `/radio/lib/firmware/` |
| PPS cellular root | `/pps/services/cellular/` |
| PPS status | `/pps/services/cellular/radioctrl/status_public`, `status_cell_public`, `status_private`, `status_persistent` |
| Engineering | `/pps/services/cellular/engineering/` |
| SMS | `/pps/services/cellular/sms/` (`status`, `options`, `control_*`) |
| SIM/UICC | `/pps/services/cellular/uicc/` |
| Modem0 view | `/pps/services/radioctrl/modem0/status_public`, `status_private`, `status_persistent` |
| Address data | `/pps/services/networking/interfaces/msm0` .. `msm7` |
| Voice/IMS | `/pps/services/cellular-voice-service/`, `/pps/services/phone/`, `/pps/services/ims/`, `/pps/services/vsim/` |
| Radio UI/routing | `/pps/services/unifiedradiomgr/status`, `/pps/services/wireless_manager/` |

### 6.3 Read-only checks

```sh
# Basic data/interface state
ifconfig msm0
netstat -rn
cat /pps/services/networking/interfaces/msm0

# Public cellular status (readable via root if needed)
cat /pps/services/cellular/radioctrl/status_public
cat /pps/services/cellular/radioctrl/status_cell_public
cat /pps/services/cellular/radioctrl/status_persistent
cat /pps/services/radioctrl/modem0/status_public

# SMS/SIM service state
cat /pps/services/cellular/sms/status
ls -l /pps/services/cellular/uicc

# Root-only / more sensitive snapshots
echo 'cat /pps/services/cellular/radioctrl/status_private' | /base/bin/__root
echo 'cat /pps/services/cellular/radioctrl/status_cell_private' | /base/bin/__root
echo 'cat /pps/services/cellular-voice-service/status_private' | /base/bin/__root

# Process and firmware/config checks
pidin | grep -Ei 'modemcond|qct_rrm|cellular|qmi|mis'
cat /radio/mp.p4build
cat /radio/adsp.p4build
cat /radio/etc/modem_cfg
cat /radio/etc/supported_devices.txt
cat /radio/etc/radio.version
ls -l /radio/lib/firmware
```

Remember: the base PATH has `tail`, not `head`; do not try to `head` or
`strings` files that are not installed. `modem.mdt` and `qdsp6sw.mbn` are
binary firmware images; use `ls -l` for metadata, not `cat` for content.

Reading `status_public` fields:

- `radio_device_info.modem_fw_version` - active MPSS firmware string.
- `band_capability` - JSON bitmasks (`gsm`, `umts`, `lte`, `cdma`) described
  above.
- `active_bands` - currently active bands (example: `lte:4` = band 3).
- `provider_capability.tech` - this unit reports `["gsm","umts","lte"]`.
- `network_technology` - current RAT (example: `["lte"]`).
- `status_cell_public` - network name, roaming state, signal bars/RSSI.
- `status_private` - serving cell info, RSRP/RSRQ/SNR, EARFCN/frequency,
  TAC/cell ID (root required).

### 6.4 Interacting with cellular

- **Normal control** (mobile data on/off, airplane mode, network selection,
  APN, SIM PIN, calling, SMS/MMS) is through BB10 Settings/Phone/Messages or
  `/pps/services/phone` and `/pps/services/cellular` clients.
- **Do not run `dhclient` on `msm0`.** The cellular stack configures its
  point-to-point bearer; `msm0` is not a Wi-Fi/Ethernet DHCP client.
- **PPS control objects** under `/pps/services/cellular/.../control*` are
  real state/control interfaces (radio power, network scan, SMS send, SIM
  operations). Attribute names are service-specific; writing blindly can drop
  data/voice or put the modem in an unexpected state. Snapshot first and use
  supported app/UI paths for normal changes.
- **SMS/USSD/QMI:** there is no `qmicli` or `mmcli` installed. The radio stack
  uses QMI over `/dev/ipc_router` and the libraries under `/radio/lib/`
  (`libqmi_*.so`, `libqmi_rim_vs.so`, `libqmi_loc.so`, etc.). `/base/bin/qcnv`
  is a research/Qualcomm NV/QMI utility, not a normal status CLI; treat it as
  advanced/risky and do not write NV items unless you have a verified backup
  and a specific reason.
- **Diagnostics:** `slog2info`/`sloginfo` show service logs; `diag_mux`,
  `/dev/diag`, `qxdmlogger` exist for Qualcomm diag logging. These are
  diagnostic plumbing, not required for normal checks.
- **Firmware/baseband** is closed/proprietary; do not attempt to modify it for
  routine work.

---

## 7. GNSS - Qualcomm qct_gps / QMI LOC

### 7.1 Hardware and capabilities

- **GNSS:** Qualcomm location subsystem (`qct_gps`, QMI LOC service), not a
  separate third-party GNSS chip visible in software.
- **Constellations/features:** GPS + GLONASS, assisted/autonomous/simultaneous
  GPS, user-plane and control-plane A-GPS, OTDOA (Passport specification).
- **Location provider:** `/base/etc/system/config/location/qct_gps.xml`
  declares provider `qct_gps`, library `/base/lib/libqct-gps.so`, class `gnss`.
- **Firmware/helper:** `/base/lib/firmware/gps/ai2_patch128.ce`.

### 7.2 Where it lives in QNX

| Item | Path / process |
|---|---|
| Location driver/manager | `/base/bin/io-locp`, `location_manager`, `location_service`, `rimlocp` |
| Device endpoints | `/dev/geolocation/qct_gps`, `/dev/geolocation/rimlocp` |
| Libraries | `/base/lib/libqct-gps.so`, `/radio/lib/libqmi_loc.so`, `liblcs.so`, `/base/lib/libloc_*.so` |
| PPS root | `/pps/services/geolocation/` |
| PPS status | `/pps/services/geolocation/status`, `provider_stats`, `clients` |
| PPS settings | `/pps/services/geolocation/settings/{common,gps,gnss,location_manager,...}` |
| PPS RIM provider | `/pps/services/geolocation/rimlocp/{diagnostic_mode,download_info,diagnostic_control,scan_status}` |
| PPS data miner | `/pps/services/geolocation/data_miner_service/*` (battery/network-location bookkeeping) |
| A-GPS/XTRA | `/pps/services/gps_xtra/status` |
| Android runtime equivalent | `libloc_*`, `gps.default.so`, `com.qualcomm.location`, `xtwifi` in the Android prototype dump |

### 7.3 Read-only checks

```sh
cat /pps/services/geolocation/status
cat /pps/services/geolocation/provider_stats
cat /pps/services/geolocation/settings/gps
cat /pps/services/geolocation/settings/gnss
cat /pps/services/geolocation/settings/location_manager
cat /pps/services/gps_xtra/status
echo 'cat /pps/services/geolocation/clients' | /base/bin/__root
ls -l /dev/geolocation
pidin | grep -Ei 'locp|location|rimlocp'
```

Interpretation:

- `/pps/services/geolocation/status` in the 2026-12-17 snapshot was:

  ```text
  location_manager_location_on:false
  location_manager_location_gnss_on:false
  location_manager_battery_save_on:false
  ```

  So GNSS was **off** at that moment; no fix should be expected until
  Location Services/GNSS is enabled in BB10 Settings or requested by a
  location client.
- `provider_stats` shows `qct_gps` and `rimlocp` states (e.g. `idle`).
- `gps_xtra/status` shows XTRA file time/last update/timeout/wakeup time.

### 7.4 Interacting with GNSS

- **Enable:** BB10 Settings -> Location Services (and per-app location
  permissions). This is the supported way to turn GNSS on/off.
- **No `gpsd`/`gpsctl`/`gpsmon` CLI** is installed. The QNX location API
  (`location_manager`/`location_service`, `libqct-gps.so`) and QMI LOC
  (`libqmi_loc.so` over `/dev/ipc_router`) are the interfaces a QNX/BB10 app
  would use. `/base/bin/rimlocp` is the RIM location provider daemon, not an
  interactive fix tool.
- `/pps/services/geolocation/control`, `control_priv`, and
  `rimlocp/diagnostic_control` are control/diagnostic surfaces; **do not write
  them blindly**. Diagnostic mode is for controlled testing only.
- A-GPS data (XTRA) status can be read without enabling GNSS; the status file
  is informational.

---

## 8. Shared/derived wireless features

| Feature | Radio used | Where to inspect |
|---|---|---|
| Wi-Fi Direct / P2P | BCM4339 (`bcm1`) | `/pps/services/wifi/status_public`, `/pps/services/wifi_p2p/manager/status`, `pidin` -> `wifi_p2p_mgr` |
| Miracast / Wi-Fi Display | BCM4339 (P2P path) | `/pps/services/miracast/status`, `/pps/services/wifi_p2p/` |
| Mobile hotspot / tethering | BCM4339 / radio stack | `/pps/services/wifi` (`lan_tether_*`), `/pps/services/networking/tethering` |
| DLNA / local sharing | BCM4339 Wi-Fi | apps/services; no separate radio |
| NFC card emulation / HCE / SE | BCM20795A1 + eSE/UICC | `/pps/services/nfc/`, `/dev/nfc/ese`, `/dev/nfc/uicc`, `/pps/services/smartcard/` |
| Mobile voice/data/SMS | MSM8974AA modem | `/pps/services/cellular/`, `/pps/services/phone/`, `/pps/services/cellular/sms/`, `msm0` |
| A-GPS/XTRA assistance | Qualcomm modem/location | `/pps/services/gps_xtra/status`, `/pps/services/geolocation/` |

**USB NCM control channel (`ncm0`, `169.254.0.1`)** is not a wireless radio, but
it is the safe management path while changing Wi-Fi channel, monitor mode, or
MAC. Keep it available during Wi-Fi tests.

**Not present / not exposed on this BB10 unit:** UWB, mmWave, Wi-Fi 6/6E,
Bluetooth 5, FM transmit, IR blaster, wireless charging/Qi, CDMA, eSIM
(single nano-SIM). The Android prototype ROM has generic ANT HAL packages, but
BB10/QNX has no active ANT stack and ANT is not in the Passport radio spec.

---

## 9. One-page command cheat sheet

All commands run from SSH (as `devuser`) or Term49; use the `r()` helper or a
script piped to `/base/bin/__root` for root-only commands.

| Radio | Fast read-only status | Main interaction | Notes / warnings |
|---|---|---|---|
| **Wi-Fi** | `r 'wl_bcm_dhd -i bcm0 status'`; `r 'cat /pps/services/wifi/status_public'`; `r 'cat /pps/services/networking/interfaces/bcm0'` | `r 'wl_bcm_dhd -i bcm0 channel <n>'`; monitor + `tcpdump`; MAC set via `cur_etheraddr`; P2P/Miracast/hotspot via UI/PPS | `wl` and `tcpdump` need root; monitor is single-channel; deauth injection blocked; MAC spoof is volatile, restore snapshot |
| **Bluetooth** | `cat /pps/services/bluetooth/settings`; `cat /pps/services/bluetooth/public/btle` | Pair/scan/connect in BB10 Settings; PPS public APIs only with protocol knowledge | No `hcitool`/`bluetoothctl`; Bluetooth MAC separate from Wi-Fi MAC |
| **FM** | `cat /pps/services/fmradio/status`; `ls -l /dev/serfm1 /dev/io-fm` | Plug in headphones; use Music -> FM Radio | Idle status is empty; no CLI tuning; receive-only |
| **NFC** | `cat /pps/services/nfc/status`; `cat /pps/services/nfc/info`; `ls -l /var/etc/nfc/nfcFirmware.version` | Toggle NFC/pair/tags in Settings/apps; PPS test object is factory-only | Current check had `serviceEnabled::false`; don't own `/dev/nfc` concurrently |
| **Cellular** | `cat /pps/services/cellular/radioctrl/status_public`; `cat /pps/services/cellular/radioctrl/status_cell_public`; `ifconfig msm0` | Settings for data/SIM/network; PPS/QMI APIs for custom work | No `qmicli`/`mmcli`; don't `dhclient msm0`; PPS control writes can cut service |
| **GNSS** | `cat /pps/services/geolocation/status`; `cat /pps/services/gps_xtra/status` | Enable Location Services in Settings; app/QNX location API | Current check had GNSS off; no `gpsd`/`gpsctl`; don't write diagnostic controls |

---

## 10. Known gotchas and limitations

1. **Root/PATH:** `wl_bcm_dhd` is root/`nto` only; use `/base/bin/__root`. The
   root shell `$UID` may be empty; don't use it to test privilege.
2. **QNX shell missing tools:** `head`, `tr`, `curl`, `wget`, `python`,
   `python3`, `openssl`, `nc`, `telnet` were absent from the base PATH. Use
   `tail`, `grep`, `awk`, `sed`, `sort`, `cat`, etc.
3. **`wpa_cli` quirk:** `/var/wlan/wpa_supplicant/bcm0` exists, but
   `wpa_cli -p /var/wlan/wpa_supplicant -i bcm0 status` returned
   `'STATUS' command failed.` on this build. Use `wl_bcm_dhd` and PPS
   `/pps/services/wifi/status` instead.
4. **Wi-Fi monitor capture needs conversion:** QNX labels it Ethernet; run
   `tools/linux-player/qnx_mon_pcap.py` before aircrack-ng.
5. **`wl scan`/`escan` while associated is blocked/limited** on the stock
   driver; monitor capture is the reliable discovery path.
6. **Deauth/injection is blocked** (`wl actframe` = vendor action only;
   `pkteng` unsupported; `frameburst` fixed test burst). Use natural client
   reconnects for handshake capture.
7. **MAC restore:** `perm_etheraddr` is Broadcom default, not the device
   factory MAC. Save `cur_etheraddr` before changing. Changing MAC may require
   Wi-Fi toggle/reconnect and DHCP renewal; restore afterwards and verify.
8. **No CLI for Bluetooth pairing, FM tuning, NFC tag I/O, or GNSS fixes.**
   Those are controlled by BB10 services/apps and PPS/API protocols; do not
   treat internal factory binaries as user CLIs.
9. **PPS writes are real control operations.** Read first; `>>` updates an
   attribute, `>` replaces the object; wrong attributes can break connectivity.
10. **Do not modify modem/NV/NVRAM/OTP** for routine diagnostics. `qcnv` is a
    research utility, not a supported control path.
11. **Clean up SSH:** after host sessions, empty `authorized_keys` and
    `authorized_keys2` and stop `Connect.jar`; don't leave persistent keys.
12. **Wi-Fi tests may drop the link:** keep USB `ncm0`/SSH as the control
    path; avoid running monitor capture or channel changes over Wi-Fi SSH.

---

## 11. Live verification notes (2026-12-17)

Observed on the current phone (no personal network IDs reproduced here):

- `uname -a`: `QNX BLACKBERRY-E538 8.0.0 ... MSM8974AA_ES1.1_PVS14SB1_WINDERMEREEMEA_Rev:05 armle`
  and `/base/etc/os.version` = `10.3.3.3216`.
- `/base/bin/__root` present (`root:nto`, setuid/setgid, world-executable);
  `/var/rootdata/use.root` present.
- Wi-Fi: `bcm0`/`bcm1` present; `wl_bcm_dhd -i bcm0 ver` reports
  `wl0 ... version 6.38.9.13`; `wl status` returned full AP/security/VHT info.
  `cur_etheraddr` returns the active factory MAC on this unit (record it at
  runtime before any spoof; do not hard-code it in a public note).
  `perm_etheraddr` returned Broadcom's default `00:90:4C:C5:12:38`, which is
  **not** the factory board MAC.
- Bluetooth: PPS `settings` reports `enabled:b:true`, `low_energy_disabled:n:0`,
  firmware `BCM4339 <W Series-0060>`, plus a separate `btaddr` MAC (not the
  same value as the `bcm0` MAC).
- NFC: active `/var/etc/nfc/nfcFirmware.version` -> `BCM20795A1`; reports
  `FW Patch 0003.0078`; `/pps/services/nfc/status` showed
  `serviceEnabled::false` at the check; controller setting `ControllerEnable:b:true`.
- Cellular:
  - `MPSS.DI.2.0.1.c1.16-00029-M8974AAAAANPZM-1` (SVN 20, Feb 10 2016).
  - `provider_capability.tech` = gsm/umts/lte; `band_capability.cdma` = 0.
  - `band_capability`: gsm 15, umts 187, lte 594143 (decoded in section 6.1).
  - Active RAT was LTE; active band mask = 4 (band 3); `msm0` up with
    point-to-point IP.
- GNSS: `/pps/services/geolocation/status` showed location and GNSS off;
  `provider_stats` showed `qct_gps`/`rimlocp` idle.
- Base PATH did not contain `curl`, `wget`, `python*`, `nc`, `telnet`,
  `openssl`, `head`, or `tr`; `/accounts/1000/shared/misc/berrycore` was absent.
- Not exercised in this live check (documented from earlier notes/tests):
  setting `cur_etheraddr` on the live associated link, monitor capture commands,
  and any PPS control writes. Treat those as controlled procedures, not
  passive reads.

Related notes in the `Blackberry-Passport-Research` repo:

- `notes/linux-player-radio-2026-12-12.md` - original radio findings, pcap
  converter, injection/capture history.
- `notes/HANDOFF-2026-12-13.md` - current device/build/access state and
  BerrySploit/Linux Player handoff.
- `notes/berrycore-runtime-audit-2026-12-11.md` - historical Term49/BerryCore
  audit (BerryCore directory was not present on the 2026-12-17 check).
- `notes/session34-qcnv-restored.md` - QMI/`qcnv` research history.
