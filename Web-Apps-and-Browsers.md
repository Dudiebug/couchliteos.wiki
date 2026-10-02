# Web Apps and Browsers

## Browsers

| App | Notes |
|---|---|
| FIREFOX | Firefox ESR, full screen, keeps its profile, bookmarks and logins |
| GOOGLE CHROME | Official Google Chrome Stable, keeps its profile |

Both use the [controller mouse](Controls-and-Shortcuts#controller-mouse-browsers-and-web-apps)
by default: left stick points, A clicks, right stick scrolls, B goes back,
X / Triangle opens the on-screen keyboard. Press **Guide** to return to the
launcher; close the browser from the Guide menu with Y / Square.

On a live USB without persistence, browser logins are forgotten at power-off.

## Add a web app

**Settings > APPLICATIONS > ADD WEB APPLICATION**: type a NAME and an
`http://` or `https://` address. The web app gets its own home-screen button
and opens full screen in Google Chrome (kiosk mode), with the controller mouse
on.

## Add a command app

**Settings > APPLICATIONS > ADD COMMAND APPLICATION**: NAME, ABSOLUTE COMMAND,
optional ARGUMENTS, RUN IN TERMINAL? and optional environment values
(`KEY=value;OTHER=value`). The program must already be installed on the box.

## Manage apps

In **Settings > APPLICATIONS**, pick an app to ENABLE, DISABLE or DELETE it
(the built-in apps cannot be deleted), or press Left/Right on it to move it.

## Streaming services

- Firefox has DRM playback (Encrypted Media Extensions) turned on; like any
  Firefox, it downloads the Widevine module the first time a site needs it.
- Some services, Disney+ for example, do not officially support Linux, so
  playback is not guaranteed in either browser.
- Protected video always shows black inside a Moonlight stream; play it in a
  browser on CouchLiteOS instead.
