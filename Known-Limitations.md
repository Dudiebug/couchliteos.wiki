# Known Limitations

## Hardware and graphics

- **NVIDIA RTX 50 (Blackwell)** cards are not supported yet: Debian 13's NVIDIA
  driver and open driver both predate them. Expect at best a basic picture.
- **Secure Boot** stops NVIDIA's driver and Broadcom's `wl` Wi-Fi driver from
  loading. NVIDIA boxes fall back to the slower open driver; Broadcom chips that
  need `wl` have no Wi-Fi. Turn Secure Boot off to use them.
- On NVIDIA's driver, Moonlight may flicker or show old frames. Use the Basic
  Graphics boot entry and report your GPU.
- **Hybrid laptops** (Intel/AMD plus NVIDIA) use the GPU the firmware starts
  with, usually the integrated one; there is no switching to the NVIDIA GPU.
- When `wl` drives a Broadcom Wi-Fi chip, some older Broadcom laptops lose
  wired Ethernet (its driver is blocked along with the other Broadcom drivers).
- **Open nouveau driver** (older NVIDIA, or newer NVIDIA on the general ISO):
  Moonlight decodes in software, and Kepler GPUs stay at their boot clocks.
  The VIDEO DECODER FIRMWARE option is experimental.
- The installer itself has no extra firmware, so network hardware that needs
  firmware may not work *inside the installer*. The installed system has it.
- **4K60** is best effort. **HDR** is not supported.

## Updates and storage

- **No rollback:** SOFTWARE UPDATE replaces the system; the previous release
  is not kept. There is no backup or restore of pairings.
- A power cut while SOFTWARE UPDATE says INSTALLING can leave the box unable to
  boot; the fix is a reinstall, which erases the disk. An interrupted download
  is safe.
- Updates are checked with HTTPS from GitHub and the release's `SHA256SUMS`;
  the ISO and checksum file are not signed.
- Every update downloads the whole ISO (about 2 GB). The SOFTWARE UPDATE
  screen cannot install from a USB stick (the [command line](Updating#offline-update) can).
- 0.2.0 and older have no updater: reinstall once ([Updating](Updating)).
- A live USB cannot update itself, and without persistence it forgets
  pairings, Wi-Fi, Bluetooth and setup at every power-off.
- Making a persistence stick needs Linux.

## Apps

- **Remote Desktop:** the RDP client in Debian 13 is marked experimental by
  its developers. One session at a time. Saved passwords are stored
  unencrypted (root-only). Debian 13's xrdp may show its own login screen.
- **Moonlight** cannot open a paired PC's app list straight from the launcher;
  STREAM uses the app set in Settings > STREAMING > APPLICATION.
- **Steam is not installed.** Only controller support files from Debian's
  `steam-devices` package are included.
- Command apps must already be installed on the box.
- **Google Chrome:** some services (Disney+, for example) do not support
  Linux, so playback is not guaranteed.
- The controller mouse ON/OFF choice in the Guide menu lasts until the launcher
  restarts.

## Network

- **IPv4 only.** IPv6 is disabled.
- **Tailscale** is optional and off until you sign in. Relayed connections may
  be too slow for streaming or USB/IP.
- A PlayStation in another house cannot be reached through Tailscale.

## Input and Bluetooth

- The boot menu and the installer need a keyboard.
- The launcher uses a US keyboard layout.
- Bluetooth depends on the adapter's kernel and firmware support. There is no
  desktop Bluetooth app; use Settings > BLUETOOTH.
