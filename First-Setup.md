# First Setup

## The Setup Wizard

The first time the launcher starts, the Setup Wizard opens. It works the same
from a controller or a keyboard. Choose **START SETUP**, **SKIP SETUP**, or
**EXIT TO LAUNCHER**; if you left it halfway, it offers **CONTINUE SETUP** or
**START OVER**.

| Step | What it does |
|---|---|
| NETWORK | Joins Wi-Fi (including hidden networks via **OTHER NETWORK (HIDDEN)**) or confirms the cable. A wrong password is reported as such and not saved. |
| CONTROLLER | Pairs a wireless controller over Bluetooth, or checks a wired one. Use a wired controller or a keyboard until the wireless one is paired. |
| DISPLAY AND SOUND | Picks the picture size (NATIVE is usually best) and plays a test tone on each output until you hear it. |
| STREAMING PC | Finds and pairs your gaming PC for Moonlight (see [Streaming with Moonlight](Streaming-with-Moonlight)). |
| TV CONTROL | Only when an HDMI-CEC adapter and TV are found. |
| TAILSCALE, CHIAKI-NG, MORE APPS | Optional extras. |

Every step has **SKIP THIS STEP**. Rerun it any time from **Settings > SETUP
WIZARD**; at the end, **REDO SKIPPED OR FAILED STEPS** repeats only what is
not done.

On a live USB without persistence, setup and pairings are forgotten at
power-off; see [Install](Install#live-usb-or-installed).

## The home screen

| Row | Does |
|---|---|
| STREAM *PC NAME* | One press: wakes the gaming PC if needed and starts streaming. Shown once a PC is paired or chosen. |
| MOONLIGHT, CHIAKI-NG, FIREFOX, GOOGLE CHROME, TERMINAL, TAILSCALE | The apps (reorder or hide them in Settings > APPLICATIONS) |
| Your pinned Remote Desktop and web app buttons | See [Remote Desktop](Remote-Desktop) and [Web Apps and Browsers](Web-Apps-and-Browsers) |
| SETTINGS, SLEEP, REBOOT, SHUTDOWN | SLEEP asks first |

The home screen also says whether the gaming PC is reachable, and shows **NO
CONTROLLER FOUND** when none is connected.

## Settings at a glance

| Settings row | What is there |
|---|---|
| DISPLAY | RESOLUTION, REFRESH RATE, APPLY DISPLAY MODE (15-second preview: if the picture is bad it goes back by itself), SCREEN EDGES (for TVs that cut off the picture), TEXT SIZE |
| AUDIO | The AUDIO OUTPUT list (TV over HDMI/DisplayPort, speakers, Bluetooth), VOLUME and MUTE |
| BLUETOOTH | Turn Bluetooth on/off, scan, pair, connect, forget devices |
| NETWORK | JOIN A WI-FI NETWORK; ADVANCED NETWORK SETTINGS (NEEDS A KEYBOARD) |
| SLEEP & SCREEN | BLANK SCREEN AFTER, SLEEP AFTER, and what can wake the box (WAKE-ON-LAN, WAKE FROM) |
| APPLICATIONS | Enable, disable, reorder (Left/Right) or delete apps; ADD COMMAND APPLICATION, ADD WEB APPLICATION |
| REMOTE DESKTOP | Saved RDP connections ([Remote Desktop](Remote-Desktop)) |
| STREAMING | AUTO-STREAM AT STARTUP, PC, APPLICATION, WAKE PC, OPTIMIZE STREAM SETTINGS, PAIR A / ANOTHER GAMING PC, STREAM CHECK, SMOOTHER STREAM, VIDEO DECODER FIRMWARE (older NVIDIA only) |
| ACTIVE APPLICATIONS | Same as pressing Guide ([Controls and Shortcuts](Controls-and-Shortcuts)) |
| TAILSCALE | Optional remote access ([Streaming with Moonlight](Streaming-with-Moonlight#streaming-away-from-home-tailscale)) |
| TV CONTROL | HDMI-CEC switches and TEST REMOTE BUTTONS (below) |
| SOFTWARE UPDATE, CHECK FOR UPDATES | [Updating](Updating) |
| CONTROLS | Home shortcuts, mouse speeds, CONTROLLER BUTTONS help ([Controls and Shortcuts](Controls-and-Shortcuts)) |
| SETUP WIZARD | Rerun setup |
| GENERATE SUPPORT FILE | Save diagnostics to a USB drive ([Reporting a Bug](Reporting-a-Bug)) |
| SYSTEM DIAGNOSTICS | Hardware, driver, network and audio details on screen |

## Sleep and waking

- **Sleep:** hold **Guide / PS** for 5 seconds, or choose SLEEP on the home
  screen. It never sleeps while a game has the controller.
- **Wake the box:** a Bluetooth controller (through a USB Bluetooth adapter),
  a USB keyboard, or the power button. SLEEP warns if nothing connected can
  wake it. Settings > SLEEP & SCREEN shows what can.
- **Wake the gaming PC:** opening Moonlight or STREAM *PC NAME* wakes it
  (Wake-on-LAN) first; Settings > STREAMING > WAKE PC does it by hand. The PC
  needs Wake-on-LAN turned on, and Moonlight must have seen it awake once.
- After waking, auto-stream counts down 15 seconds so the TV and controller can
  come back first.

## TV control (HDMI-CEC)

Most PCs cannot talk HDMI-CEC on their own; you need a USB CEC adapter (such
as a Pulse-Eight). With one, **Settings > TV CONTROL** offers:

- TURN TV ON AT START/WAKE (and switch to this input)
- SLEEP WHEN TV TURNS OFF
- TV STANDBY WHEN PC SLEEPS (only if the TV is showing CouchLiteOS)
- TEST REMOTE BUTTONS: shows which TV remote buttons reach the box

The TV remote's arrows, OK and Back move around the launcher and reach running
apps. Without an adapter the screen says **NO CEC ADAPTER FOUND**.
