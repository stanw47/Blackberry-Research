# BlackBerry Research — Central Hub

> A **multi-repo reverse-engineering collection**: one repo per BlackBerry
> device, plus this hub for cross-device mechanisms, the device-map standard,
> shared tooling, and the master status.
>
> Maintained by **[Williamson Security Solutions](https://williamsonsecuritysolutions.com)**.

---

## Disclaimer

> **Research aid, not a flashing guide.** Unlocking bootloaders, editing eMMC
> boot partitions, toggling write-protect, or flashing firmware can
> **permanently brick** a device. Everything here is for **educational /
> defensive research on devices the owner controls**. Firmware and proprietary
> blobs are **not** redistributed. **At your own risk.**

---

## The collection

| Device | Model | SoC | OS | Root | Unlock | Repo |
|---|---|---|---|---|---|---|
| **Classic** | SQC100-4 (Q20) | MSM8960 | BB10/QNX | rooted | HW-gated | [repo](https://github.com/stanw47/Blackberry-Classic-Research) |
| **Passport** | SQW100-1 | MSM8974AA | BB10/QNX | rooted | power-on WP | [repo](https://github.com/stanw47/Blackberry-Passport-Research) |
| **Passport (Android prototype)** | `oslo` / oslorow | MSM8974PRO-AA | Android 5.1 (AAA787) | vold-domain root | authboot-gated | [repo](https://github.com/stanw47/Blackberry-Passport-Research) |
| **Q10** (prototype) | Q10 | MSM8960 | BB10/QNX | pending | ? | [repo](https://github.com/stanw47/Blackberry-Q10-Research) |
| **Priv** | STV100-1 | MSM8992 | Android 6 | none | locked | [repo](https://github.com/stanw47/Blackberry-Priv-Research) |
| **KEYone** | BBB100-3 (Sprint) | MSM8953 | Android 7.1.1 | none | locked | [repo](https://github.com/stanw47/Blackberry-KeyOne-Research) |
| **KEY2** | BBF100-6 (India/APAC, dual-SIM) | SDM660 | Android to LineageOS 22.2 | rooted | unlocked | [repo](https://github.com/stanw47/Blackberry-Key2-Research) |
| **Bold 9930** | 9930 (Sprint) | MSM8655 | BBOS 7.1 | none | - | [repo](https://github.com/stanw47/Blackberry-9930-Research) |
| **8700** | 8700g (Electron) | PXA901 | BBOS 4.1.0.194 | none | signing-gated | [repo](https://github.com/stanw47/Blackberry-8700-Research) |

Machine-readable index: [`devices.yml`](devices.yml).

---

## How to contribute

- Browse the collection and open the repo for your device.
- Found an error, an improvement, or have a device/tool to share? Visit
  **[williamsonsecuritysolutions.com](https://williamsonsecuritysolutions.com)**
  and get in touch — **suggestions and corrections are very welcome.**
- Each device repo starts with the same layout and the same README structure,
  so you learn it once.

---

## Devices at a glance

### Classic (SQC100-4 / Q20)
- **Device details:** MSM8960 · BB10/QNX 10.3.3.3216 · ClassicNA.
- **Current status:** rooted (real uid-0), bootable, recoverable; unlock is
  hardware-gated.
- **Achieved:** real uid-0 via `pathtrust !__root`; eMMC read without desolder;
  permanent boot-WP proven.
- **In progress:** the **A11-on-QNX runtime port** (bionic shim runs; binder +
  A11 userland next).
- **Future plans:** break the binder resmgr EPERM wall; build the A11 userland.
- **Repo:** [Classic](https://github.com/stanw47/Blackberry-Classic-Research)

### Passport (SQW100-1)
- **Device details:** MSM8974AA · BB10/QNX · old board `BLACKBERRY-603C`;
  current (replacement) board `BLACKBERRY-E538`, WindermereEMEA.
- **Current status:** current unit **rooted (uid-0)** and bootable (reflashable
  in ~3 min); old board parked in the `11011` red-blink state.
- **Achieved:** driver forensics complete; **live `ext_csd` read — boot-partition
  WP is power-on (`B_PWR_WP_EN`), not fused**; `imggen` no-desolder Android path
  mapped; wipe/recovery ritual + exact `LDR_77` RAM-loader bring-up documented.
- **In progress:** user-area-boot experiment (the no-`boot0` Android lane);
  autoloader-compilation boot-region write; old-board recovery.
- **Future plans:** stage the balika Android user area through the signed
  updater + switch the boot source; UART capture / chip replacement on the old
  board.
- **Repo:** [Passport](https://github.com/stanw47/Blackberry-Passport-Research)
- **Wireless radio map:** [Passport radio map](devices/passport-wireless-radio-map.md)
  - Wi-Fi/Bluetooth/FM (BCM4339), NFC (BCM20795A1), cellular/GNSS, PPS/SSH/Term49 commands.

### Passport (Android prototype / `oslo`)
- **Device details:** MSM8974PRO-AA · native Android 5.1 (LMY47D, build AAA787) ·
  kernel 3.4.0-grsec-g0ea3e38 · retail-demo prototype; production-signed.
- **Current status:** alive; **rooted in the `vold` domain** (non-persistent,
  page-cache only); read-only historical specimen — no autoloader exists.
- **Achieved:** Dirty COW (CVE-2016-5195) via `PTRACE_POKEDATA`; root in `vold`
  (full generic `block_device` rw) by Dirty-COWing `/system/bin/fsck_msdos`;
  boot/recovery/modem + aboot/sbl1/tz/rpm/persist/sdi/oem/pad dumped; kernel →
  `vmlinux` (16.6 MB) + ramdisk; SELinux policy parsed (v26).
- **In progress:** kernel LPE from the dumped `vmlinux` for unrestricted root
  (secure partitions + complete block-level archive).
- **Future plans:** finish the archive; keep the unit read-only.
- **Repo:** [Passport](https://github.com/stanw47/Blackberry-Passport-Research)
  (secondary device in the same repo)

### Q10 (prototype)
- **Device details:** MSM8960 · BB10/QNX · prototype unit.
- **Current status:** **device incoming (~12 h)**; repo scaffolded.
- **Achieved:** —
- **In progress:** —
- **Future plans:** map L0->L1; test whether the engineering bootloader accepts
  unsigned images.
- **Repo:** [Q10](https://github.com/stanw47/Blackberry-Q10-Research)

### Priv (STV100-1)
- **Device details:** MSM8992 · Android 6.0.1 (AAW068) · venicena.
- **Current status:** not rooted; no public software path.
- **Achieved:** full `authboot`/RTAS + ECDSA boot gate decode; Widevine-trustlet
  underflow; factory/token stack shown dead.
- **In progress:** audit-only.
- **Future plans:** kernel 0-day, TrustZone/trustlet, or ISP/EDL (all gated).
- **Repo:** [Priv](https://github.com/stanw47/Blackberry-Priv-Research)

### KEYone (BBB100-3 V015)
- **Device details:** MSM8953 · Android 7.1.1 (ABL766) · **Sprint, carrier-locked**.
- **Current status:** locked; no root; one reachable kernel bug (DoS).
- **Achieved:** KGSL/IOMMU bug (CVE-2020-11261 / CVE-2023-33107 class)
  reproduced from `shell`; autoloader teardown (signed firehose + symbolized
  aboot).
- **In progress:** turning the KGSL bug into kernel R/W root.
- **Future plans:** complete the KGSL chain; or physical EDL `devinfo` patch.
- **Repo:** [KEYone](https://github.com/stanw47/Blackberry-KeyOne-Research)

### KEY2 (BBF100-6)
- **Device details:** SDM660 · Android 8.1 LineageOS 22.2 · **India/APAC,
  dual-SIM**.
- **Current status:** **unlocked + running LineageOS 22.2 (Android 15)**.
- **Achieved:** CVE-2021-1931 unlock (kibo); full tool RE; LineageOS port.
- **In progress:** ROM stability (SELinux/encryption, keyboard touchpad).
- **Future plans:** polish the ROM; possibly newer Android.
- **Repo:** [KEY2](https://github.com/stanw47/Blackberry-Key2-Research)

### Bold 9930
- **Device details:** MSM8655 · BBOS 7.1.0.1066 · **Sprint**.
- **Current status:** recon + signing-boundary mapped.
- **Achieved:** module dump; RRT signing wall mapped; BootROM first-contact;
  firmware + update protocol decoded.
- **In progress:** BootROM lane.
- **Future plans:** BootROM-based custom-code path.
- **Repo:** [9930](https://github.com/stanw47/Blackberry-9930-Research)

### BlackBerry 8700g (Electron)
- **Device details:** Intel PXA901 @ 312 MHz · BBOS 4.1.0.194 · 64 MB flash /
  16 MB RAM · quad-band GSM/EDGE · PIN `0x23d410f8`.
- **Current status:** alive; read-only USB access (JavaLoader); last active
  June 2008 per event log.
- **Achieved:** full module dump (**168/168**) including engineering screens
  (`net_rim_escreen*`), crypto/smartcard stack and preloaded games; event log,
  live screenshot, OS/BootROM metrics decoded.
- **In progress:** code-signing model (running our own `.cod`); escreen
  decompilation.
- **Future plans:** 2G field tooling (cell-ID mapper, downgrade canary);
  LLM thin-client experiments.
- **Repo:** [8700](https://github.com/stanw47/Blackberry-8700-Research)

---

## Community Activity (collection-wide)

- **BB10 (Classic / Passport / Q10):** end-of-life but actively preserved.
  **Oleksandr (bb10.root.sx)** documented the root/pathtrust ritual; **BerryCore
  (sw7ft)** provides a modern QNX userland (GCC/Python/Git, `qpkg`, a Chromium
  "Berry Browser" beta, an on-device LLM) for rooted devices; **balika011**
  ported LineageOS 18.1 to the Passport (eMMC swap), using the Android
  prototypes documented by **Guizmox** (AAA249–AAC014) as the reference devices;
  **Zinwa** sells Android-14 retrofit kits (Q25 for the Classic, P26 for the
  Passport); **ProjectBerry** archives stock ROMs.
- **Priv:** never rooted; audit plus hardware (eMMC swap) only; open
  software-root research (BBPriv-vibe-root) stalled on a physical-address leak.
- **KEYone:** no public unlock/root; the community reaches debloat/FRP; TWRP
  only runs on engineering units; Sugar QCT reloads stock firmware.
- **KEY2:** the success story - CVE-2021-1931 unlock (kibo) and LineageOS / /e/OS
  ports (BotchedRPR, krab-ubica, FumoEnterprises, tim-ecoder, ronnz98), plus a
  postmarketOS port.
- **9930:** hybrid-OS community (recombining RIM-signed modules); the 2014
  bootloader disclosure is the only door.
## Cross-device mechanisms

| Mechanism | Applies to | Doc |
|---|---|---|
| authboot / RTAS2 command gate | Priv, KEYone, (KEY2) | [cross-device/authboot-rtas.md](cross-device/authboot-rtas.md) |
| Permanent eMMC boot-partition write-protect (`bbss`) | Classic, Passport, Priv, KEYone | [cross-device/bbss-boot-wp.md](cross-device/bbss-boot-wp.md) |
| BB10 root ritual (`pathtrust`/`btool`/`__root`) | Classic, Passport, Q10 | [cross-device/bb10-root-pathtrust.md](cross-device/bb10-root-pathtrust.md) |
| Legacy LK `aboot` vs modern UEFI ABL | all Android | [cross-device/lk-vs-abl.md](cross-device/lk-vs-abl.md) |
| EDL / firehose | all Qualcomm | [cross-device/edl-firehose.md](cross-device/edl-firehose.md) |
| Bootloader crack catalog + KEYone overlap map | all devices | [cross-device/bootloader-crack-catalog.md](cross-device/bootloader-crack-catalog.md) |
| QNX `vtnvfs` / `/nvram` token storage | Classic, Passport, Priv, KEYone | [cross-device/qnx-vtnvfs.md](cross-device/qnx-vtnvfs.md) |

**Device-map standard:** [devmap/STANDARD.md](devmap/STANDARD.md) · maps in
[`devmaps/`](devmaps/) · compare with `toolchain/devmap.py diff`.

**Shared toolchain:** [`toolchain/`](toolchain/) (`devmap.py`,
`fastboot_libusb.py`, `fb_probe.py`, `lk_analyze.py`, `elf_triage.py`).

---

## Repository layout (this hub)

| Path | Contents |
|---|---|
| `README.md` | this file |
| `STATUS.md` | master status + changelog |
| `devices.yml` | machine-readable index |
| `devices/` | one summary card per device |
| `cross-device/` | mechanisms shared by multiple devices |
| `devmap/`, `devmaps/` | the device-map standard + collected maps |
| `toolchain/` | shared scripts |
| `templates/` | the standard device-repo + note templates |
| `docs/` | SSH connection guide |

---

## Citations & Acknowledgements

- **Oleksandr / bb10.root.sx** — BB10 root, pathtrust, RAM-loader research.
- **BBAndroids (balika011, imggen, passport_stage3)** — prototype-bootloader unlock.
- **BotchedRPR / kibo** and **Christopher Wade (Pen Test Partners)** — CVE-2021-1931.
- **Qualcomm** — the KGSL/IOMMU and ABL CVEs documented here.
- **CVE-2016-5195 (Dirty COW)** — the page-cache write primitive used to root the
  Passport Android prototype.
- The **XDA / CrackBerry / postmarketOS / bb10.root.sx** communities.

---

## License

Research notes and original scripts are provided for educational purposes;
third-party code retains its own license. See [LEGAL.md](LEGAL.md).
