# FAQ

### Which ISO should I download?

The general ISO for Intel or AMD graphics, older NVIDIA cards and Intel Macs;
the NVIDIA ISO for GTX 745/750/750 Ti, GTX 900 series and newer up to RTX 40.
Unsure about an NVIDIA card? Take the NVIDIA ISO: it falls back to the open
driver by itself. See [Hardware Compatibility](Hardware-Compatibility).

### Why does it forget my pairing and Wi-Fi after a reboot?

You are running the live USB without persistence, which starts fresh every
time. [Install to a disk](Install#install-to-a-disk) (recommended) or add a
[persistence stick](Install#optional-live-usb-with-a-persistence-stick).

### Can I use only a controller?

Yes, once the launcher is running: setup, Wi-Fi, Bluetooth, pairing, settings,
and typing (on-screen keyboard) all work with a controller. The boot menu and
the installer need a keyboard.

### My controller has no Guide button. How do I get Home?

Hold SELECT + START for 1.5 seconds (the default), or switch to L3 + R3 in
Settings > CONTROLS > HOME SHORTCUT. On a keyboard, press
Ctrl+Alt+H, or the key you chose in Settings > CONTROLS > KEYBOARD HOME KEY. See [Controls and Shortcuts](Controls-and-Shortcuts#going-home).

### How do I update?

Installed boxes on 0.2.1 or newer: Settings > SOFTWARE UPDATE. Version 0.2.0
and older (including MoonlightOS): reinstall once. See [Updating](Updating).

### I used MoonlightOS. Do I lose my settings?

A persistence stick made for MoonlightOS keeps its settings and pairings. An
old installed box has no updater, so the one-time reinstall erases it and you
pair again.

### Does my gaming PC need to run Linux?

No. Moonlight works with Sunshine on Windows or Linux (Windows PCs need
ViGEmBus for controllers). Only [USB/IP](USB-IP) needs a Linux gaming PC.

### Can I stream from outside my home?

Yes, with the optional Tailscale overlay; see
[Streaming away from home](Streaming-with-Moonlight#streaming-away-from-home-tailscale).
Never port-forward Sunshine to the internet.

### Can I run Steam or a desktop?

No. CouchLiteOS is a streaming appliance, not a desktop. Steam is not
installed. You can add web apps and programs that are already installed from
Settings > APPLICATIONS ([Web Apps and Browsers](Web-Apps-and-Browsers)).

### Do streaming services like Disney+ work?

Firefox and Google Chrome are included with DRM playback, but some services do
not officially support Linux, so playback is not guaranteed.

### Can the box wake my gaming PC, and can it sleep?

Yes. Opening Moonlight or STREAM wakes the gaming PC with Wake-on-LAN (once
Moonlight has seen it awake). Hold Guide / PS for 5 seconds to put the box to
sleep. See [First Setup](First-Setup#sleep-and-waking).

### Where are my settings stored? Can I build the ISO myself?

Settings and pairings are under `/var/lib/couchliteos`, logs under
`/var/log/couchliteos`. Building from source is described in
[docs/BUILDING.md](https://github.com/Dudiebug/couchliteos/blob/main/docs/BUILDING.md)
in the repository.
