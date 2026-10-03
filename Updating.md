# Updating

How you update depends on where CouchLiteOS lives and which version you have.

| Your setup | How to update | Pairings and settings |
|---|---|---|
| Installed to a disk, **0.2.1 or newer** | **Settings > SOFTWARE UPDATE** (below) | **Kept**: pairings, Wi-Fi, Bluetooth, Remote Desktop connections, Tailscale, your user accounts, and settings |
| Installed to a disk, **0.2.0 or older** (including MoonlightOS) | Run the installer from the new ISO, once ([Install](Install#install-to-a-disk)) | **Lost**: the installer erases the disk. Pair again. These versions have no updater, so this is the last reinstall needed. |
| Live USB with a persistence stick | Write the new ISO to the ISO stick only; keep the persistence stick | **Kept** on the persistence stick |
| Live USB without persistence | Write the new ISO | Nothing was kept anyway |

Writing an ISO to a stick replaces **everything** on that stick, including any
persistence partition you put on the same stick.

CouchLiteOS was called MoonlightOS before v0.2.0. Live USB persistence sticks
made for MoonlightOS keep their settings and pairings; CouchLiteOS uses their
old folders automatically.

## Settings > SOFTWARE UPDATE

For boxes installed to a disk, version 0.2.1 or newer.

1. Connect to the network (Settings > NETWORK) and plug the box into power.
   Close any running app; the update will not start while one is open.
2. Open **Settings > SOFTWARE UPDATE**. It shows the installed version and
   ISO type. Choose **CHECK FOR UPDATES**.
3. If a newer release has a file for your box (the same kind, general or
   NVIDIA, that you installed), choose **INSTALL UPDATE** and confirm.
   The NVIDIA ISO is added a little after the general one; until then an
   NVIDIA box says **THIS RELEASE HAS NO FILE FOR THIS BOX**. Try again later.
4. The box downloads the ISO (about 2 GB; it needs that much free space plus
   4 GiB), checks it against the release's `SHA256SUMS`, installs it, and
   restarts.
   - **B** cancels while it downloads. An interrupted download resumes next
     time.
   - Once it says **INSTALLING** it cannot be stopped. **Keep the box plugged
     in until it restarts.**
5. After the restart, a "what's new" screen lists the changes.

On a live USB the SOFTWARE UPDATE screen explains that updates need an
installed box and where to get the new ISO.

### Automatic update check

**Settings > CHECK FOR UPDATES** switches the background check ON or OFF.
When ON, the box looks for a newer release at every start, then every few hours
while it stays on. When there is one, the Home screen asks once whether to open
SOFTWARE UPDATE now (never over a running app or stream), and the SETTINGS row
and the SOFTWARE UPDATE row keep saying UPDATE AVAILABLE. When OFF, nothing is
sent. It never installs anything by itself.

### Good to know

- There is **no rollback**: the update replaces the system and the previous
  release is not kept.
- A power cut during INSTALLING can leave the box unable to boot; the fix is a
  reinstall from the ISO, which erases the disk.
- Packages you added yourself with `apt` stay on the disk but are not rebuilt;
  they may stop working after an update.
- Every update downloads the whole ISO.

## Offline update

The SOFTWARE UPDATE screen only downloads from GitHub. To install from an ISO
file you copied onto the box, run in TERMINAL:

```bash
sudo /usr/libexec/couchliteos-updater apply-iso /path/to/couchliteos-<version>-amd64.iso
```

It runs the same checks and the same install; add `--no-reboot` to stop before
the restart.
