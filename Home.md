# CouchLiteOS

CouchLiteOS (formerly MoonlightOS) turns an old PC into a game-streaming box for
the couch. It is based on Debian 13 and starts straight into a simple full-screen
launcher that works with a controller or a TV remote. It is a streaming
appliance, not a general-purpose desktop.

**Current release: v0.2.4.** [Download the latest release](https://github.com/Dudiebug/couchliteos/releases/latest)

## What it does

| You want to... | Use | Page |
|---|---|---|
| Play games from your gaming PC on the TV | Moonlight + Sunshine on the PC | [Streaming with Moonlight](Streaming-with-Moonlight) |
| Play your PS4 / PS5 on the TV | chiaki-ng | [PlayStation with chiaki-ng](PlayStation-with-chiaki-ng) |
| Use a Windows or Linux PC remotely | Remote Desktop (RDP) | [Remote Desktop](Remote-Desktop) |
| Watch or browse the web | Firefox, Google Chrome, web apps | [Web Apps and Browsers](Web-Apps-and-Browsers) |
| Pass a wheel or HOTAS through to a Linux gaming PC | USB/IP | [USB/IP](USB-IP) |

Also included: a guided Setup Wizard, Wi-Fi and Bluetooth from the controller,
sleep and Wake-on-LAN, HDMI-CEC TV control, an on-screen keyboard, a controller
mouse for browsers, brightness and volume keys, and in-place updates for
installed boxes.

## Get started

1. [Install](Install): pick the right ISO, write the USB stick, boot it, and
   (recommended) install to the disk.
2. [First Setup](First-Setup): the Setup Wizard and a tour of Settings.
3. [Controls and Shortcuts](Controls-and-Shortcuts): Home, the Guide menu,
   the on-screen keyboard, and the controller mouse.
4. [Streaming with Moonlight](Streaming-with-Moonlight): pair your gaming PC.

## Which ISO?

| Your graphics | Download |
|---|---|
| Intel or AMD, or no NVIDIA card | `couchliteos-<version>-amd64.iso` (general) |
| NVIDIA GTX 745 / 750 / 750 Ti, GTX 900 series and newer, up to RTX 40 | `couchliteos-<version>-nvidia-amd64.iso` |
| Older NVIDIA (Kepler and before, including the iMac Late 2013) | general |

Details: [Hardware Compatibility](Hardware-Compatibility).

## Help

- [Troubleshooting](Troubleshooting) and [Known Limitations](Known-Limitations)
- [FAQ](FAQ)
- Something broken? [Reporting a Bug](Reporting-a-Bug) explains how to attach
  a support file.
