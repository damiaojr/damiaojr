# damiaojr

Linux desktop tooling and shell plugins for [Omarchy](https://omarchy.org/).

## Omarchy Plugins

### [TunnelBear VPN](https://github.com/damiaojr/omarchy-tunnelbear)

Shell bar widget and keyboard-driven panel for connecting to TunnelBear OpenVPN servers via NetworkManager (`nmcli`).

- Live connection and country indicator
- 44 bundled server profiles with instant keyboard filtering
- Automatic rollback on failed switch
- Rootless operation and live Omarchy theme integration

```bash
omarchy plugin add https://github.com/damiaojr/omarchy-tunnelbear --enable
omarchy bar put io.github.damiaojr.tunnelbear --section right
```

### [Last.fm Scrobbler](https://github.com/damiaojr/omarchy-lastfm-scrobbler)

Shell bar plugin that scrobbles YouTube Music (or any MPRIS media player) to Last.fm.

- Now Playing updates and automatic scrobbling via MPRIS
- `" - Topic"` artist cleanup and offline retry queue
- In-bar progress panel
- Zero third-party Python dependencies

```bash
omarchy plugin add https://github.com/damiaojr/omarchy-lastfm-scrobbler --enable
```

## System & Hardware

### [Omarchy Face Auth](https://github.com/damiaojr/omarchy-face-auth)

Windows Hello–style active 850nm infrared face authentication for Omarchy Linux (`sudo`, `polkit-1`, and lock screen).

- Direct V4L2/Media Controller `ip3y` capture with alternating `lit − dark` active-IR anti-spoofing (no `v4l2loopback`)
- Native C++20 daemon (`onnxruntime-cpu`, YuNet + SFace, ~380 ms CPU unlock) and pure-C PAM module (`libpam` + `libc` only)
- Cloned Omarchy lock screen integration (`anansi.lock`) with wake/resume scanning and parallel password fallback
- Omarchy bar plugin (`anansi.face-auth`) for enrollment, live verification, toggle, and template management (`en` & `pt-BR`)

```bash
git clone https://github.com/damiaojr/omarchy-face-auth.git && cd omarchy-face-auth
./packaging/models/download-models.sh && cmake -B build && cmake --build build -j
```

### [Surface Laptop 1 IR Strobe Driver](https://github.com/damiaojr/surface-ir-ov7251)

Safety-bounded `ov7251` DKMS kernel module enabling the 850nm IR flood emitter on Microsoft Surface Laptop 1 (`MSHW0074` / `INT347E`) under `linux-surface` 7.3.x.

- Exposes `V4L2_CID_FLASH_STROBE_OE` scoped strictly to Surface Laptop 1 DMI + ACPI `MSHW0074`
- Built-in hardware safety limits: 45% duty-cycle cap, bounded pulse span (`52–776`), alternating `0xAA` frames, and automatic shutoff on stop/crash
- Persistent DKMS packaging (`updates/dkms/`, `BUILD_EXCLUSIVE_KERNEL="^7\.3\."`) with upstream re-sync helper
- Includes `test_strobe.py` optical verification utility (measured `9.35×` lit/dark IR contrast)

```bash
git clone https://github.com/damiaojr/surface-ir-ov7251.git && cd surface-ir-ov7251
sudo ./scripts/install-dkms.sh
```
