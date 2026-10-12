# CouchLiteOS

CouchLiteOS (formerly MoonlightOS) turns an old PC into a game-streaming box for
the couch. It is based on Debian 13 and starts straight into a TV interface,
in the style of the PS3, that works with a controller, a keyboard or a TV
remote. Your games come first, with their covers. It is a streaming appliance,
not a general-purpose desktop.

![The CouchLiteOS home screen with the games of a paired gaming PC](images/home.png)

**Current release: v0.3.0.** [Download the latest release](https://github.com/Dudiebug/couchliteos/releases/latest)

## What it does

| You want to... | Use | Page |
|---|---|---|
| Play games from your gaming PC on the TV | Moonlight + Sunshine on the PC | [Streaming with Moonlight](Streaming-with-Moonlight) |
| Play your PS4 / PS5 on the TV | chiaki-ng | [PlayStation with chiaki-ng](PlayStation-with-chiaki-ng) |
| Use a Windows or Linux PC remotely | Remote Desktop (RDP) | [Remote Desktop](Remote-Desktop) |
| Watch or browse the web, play lo-fi music | Firefox or Google Chrome (you pick one), web apps, LO-FI RADIO | [Web Apps and Browsers](Web-Apps-and-Browsers) |
| Pass a wheel or HOTAS through to a Linux gaming PC | USB/IP | [USB/IP](USB-IP) |

Also included: a guided Setup Wizard, a quick menu over any app, game covers
and per-game stream settings, fourteen themes, Wi-Fi and Bluetooth (controllers,
headphones and speakers) from the controller, sleep and Wake-on-LAN, HDMI-CEC TV
control, an on-screen keyboard and typing on your phone, a controller mouse for
browsers, and updates from the couch that you can undo.

## Get started

1. [Install](Install): pick the right ISO, write the USB stick, boot it, and
   (recommended) install to the disk.
2. [First Setup](First-Setup): the Setup Wizard and a tour of Settings.
3. [The Home Screen](Home-Screen): the categories and what the screen shows.
4. [Controls and Shortcuts](Controls-and-Shortcuts): Home, the quick menu,
   the on-screen keyboard, typing on your phone, and the controller mouse.
5. [Streaming with Moonlight](Streaming-with-Moonlight): pair your gaming PC.
6. [Themes and Appearance](Themes-and-Appearance): colours, background and the
   classic look.

Already running an older version? See [Updating](Updating). Boxes with 0.2.0
or MoonlightOS update from the USB stick and keep their settings.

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
