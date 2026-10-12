# PlayStation with chiaki-ng

**chiaki-ng** streams a PS4 or PS5 to CouchLiteOS over Remote Play.

## Register the console

1. On the PS4 / PS5, enable Remote Play. Keep the console on the same home
   network as CouchLiteOS.
2. Choose **CHIAKI-NG** in GAMES on the home screen (or OPEN CHIAKI-NG in the Setup
   Wizard) and follow chiaki-ng's registration steps for your console and
   PlayStation account.
3. In chiaki-ng's settings, choose Vulkan rendering and PipeWire audio. Check
   controller input and sound.
4. Reboot and confirm the console is still listed (on a live USB this needs
   persistence; see [Install](Install#live-usb-or-installed)).

The PS button and touchpad go to the console. Hold **Select + Start** (Share +
Options) for 1.5 s to return to CouchLiteOS; close chiaki-ng from ACTIVE
APPLICATIONS.

## Limits

- The console must be reachable on your local network. Tailscale on
  CouchLiteOS does not reach a PlayStation in another house.
- HDR is experimental and not supported.

## Black screen

1. In chiaki-ng's settings try Vulkan, then OpenGL. Keep HDR off.
2. If that does not help, Gamescope is installed but off. In TERMINAL, edit
   `/var/lib/couchliteos/config.ini` and set:

   ```ini
   [chiaki-ng]
   gamescope = true
   ```

   Only use this when there is a display problem.
