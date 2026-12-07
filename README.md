# openipc-xm510-ar0130-ircut
# XM510 + AR0130 Day/Night IR-Cut & Low-Light Controller for OpenIPC

Lightweight, pure POSIX-shell solution for **Xiongmai XM510** IP cameras paired with the **OnSemi AR0130** CMOS sensor running **OpenIPC**.

It provides reliable hardware IR-Cut filter switching, prevents oscillation with the vendor `/usr/bin/isp` daemon, and tunes the ISP pipeline (AWB/gamma, 15-point DRC curve, and AR0130 sensor exposure/gain) for clean day and night imaging—without requiring any cross-compiled C binaries.

---

## Features

- **Zero C Compilation Required:** Uses standard OpenIPC/BusyBox utilities (`devmem`, `dd`, `printf`, `xm_isp_cmd`, `wget`).
- **Reliable H-Bridge Switching:** Uses a double-pulse sequence (`2 × 300 ms`) with proper register unlock/lock (`0x10020100`) to prevent mechanical IR-Cut filter sticking.
- **No ISP Day/Night Oscillation:** Freezes `/usr/bin/isp`'s internal day/night polling loop cleanly via `/proc/$isp_pid/mem`.
- **Flexible Trigger Sources (`/etc/ircut.conf`):**
  - `TRIGGER="ldr"`: Automatic hardware light-sensor switching via the XM510 SAR-ADC (`0x100200fc`) with hysteresis.
  - `TRIGGER="majestic"`: Solar schedule switching (`nightMode.switchBy: sun`) by reading Majestic's `picture_night` metric—ideal for cameras with a disconnected or faulty IR-LED/LDR board.
- **Selectable Night Exposure Profiles (`/etc/ircut.conf`):**
  - `NIGHT_PROFILE="balanced"`: `1/50s` exposure (`375` lines) and `1.5x` sensor gain (`0x0030`) with highlight roll-off to avoid overexposure from nearby IR LEDs.
  - `NIGHT_PROFILE="max"`: `1/25s` exposure (`746` lines), maximum on-chip analog/digital sensor gain (`0x03FF`), and steep shadow-lift DRC for dark outdoor scenes without IR illumination.

---

## Repository Layout

```text
.
├── README.md
├── docs/
│   └── xm510-ar0130-ircut-nightmode.md   # OpenIPC Wiki documentation
└── rootfs/
    ├── etc/
    │   ├── init.d/
    │   │   └── S98ircut                  # SysV init service
    │   └── ircut.conf.example            # Optional per-camera configuration
    ├── mnt/
    │   └── mtd/
    │       └── Config/
    │           └── Json/
    │               └── format            # Required vendor ISP 960p/PAL stub
    └── usr/
        └── sbin/
            ├── ircut                     # Main controller & daemon script
            └── xmprop                    # Required vendor ISP resolution stub
```

---

## Installation

1. **Copy the `rootfs` files to your camera:**
   ```sh
   scp -r rootfs/* root@<CAMERA_IP>:/
   ```

2. **Set executable permissions on the camera:**
   ```sh
   chmod +x /usr/sbin/ircut /usr/sbin/xmprop /etc/init.d/S98ircut
   ```

3. **Configure `/etc/majestic.yaml`:**
   Ensure Majestic's built-in IR-Cut pin control is disabled (`irCutPin` unset). If using `TRIGGER="majestic"`, configure your coordinates and solar switching in `/etc/majestic.yaml`:
   ```yaml
   nightMode:
     switchBy: sun
   calibration:
     latitude: 49.6881
     longitude: 8.1595
   ```

4. **(Optional) Customize `/etc/ircut.conf`:**
   By default, the daemon uses the onboard LDR (`TRIGGER="ldr"`) and indoor IR-LED tuning (`NIGHT_PROFILE="balanced"`). For an outdoor camera without working IR LEDs, create `/etc/ircut.conf`:
   ```sh
   cat << 'EOF' > /etc/ircut.conf
   TRIGGER="majestic"
   NIGHT_PROFILE="max"
   EOF
   ```

5. **Reboot the camera** so `/usr/bin/isp` initializes with `/usr/sbin/xmprop` and `/mnt/mtd/Config/Json/format`:
   ```sh
   reboot
   ```

---

## Usage & Diagnostics

```sh
/usr/sbin/ircut status   # Show active mode, trigger, profile, LDR ADC, luma & AR0130 registers
/usr/sbin/ircut day      # Manually switch to DAY mode
/usr/sbin/ircut night    # Manually switch to NIGHT mode
```

Example status output:
```text
Mode: day | Trigger: majestic | Profile: max | LDR: 10 (0x0000000A) | Luma: 1248 (0x000004E0)
I2C [dev=0x10, reg=0x3012] = 0x0058 (88)
I2C [dev=0x10, reg=0x305E] = 0x0020 (32)
```

---

## Technical Notes (Why No C Binary Is Needed)

1. **H-Bridge Register Unlock (`0x10020100`):**
   The XM510 protects its IR-Cut H-bridge registers (`0x10020104` direction, `0x10020108` trigger) with a magic unlock key (`0x1acce551` written to `0x10020100`). Because these are standard memory-mapped I/O registers, `devmem` can unlock, pulse, and re-lock (`0x00000000`) them directly from shell.
2. **Preventing `/usr/bin/isp` Day/Night Oscillation:**
   Even with `xm_isp_cmd 14 "debug 1"`, `/usr/bin/isp` continues evaluating its internal day/night state flag at offset `0x46368`, which would otherwise overwrite manual ISP/sensor register changes within seconds. Patching that single byte in `/proc/$isp_pid/mem` via `dd` freezes the vendor daemon's day/night state machine cleanly without needing `ptrace` or a custom C wrapper.


