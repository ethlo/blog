---
date: 2026-11-17
categories:
  - 3D printing
share: assets/social/a-k2-firmware-update-deletes-your-config-and-your-root.png
description: "I rooted my printer and changed the config, and then a firmware update removed my changes. I can't really complain about that, but the update also left the printer in a state where it didn't start."
---

# A K2 firmware update deletes your config and your root

I rooted my printer and changed the config, and then a firmware update removed my changes. I can't really complain about that, but the update also left the printer in a state where it didn't start.

<!-- more -->

On 17 November I updated the K2 Pro to 1.1.8.3. Afterwards it was in an error state and would not print. Klipper said:

```text
Include file printdrop.cfg does not exist
```

The update had reset the config files from the factory, and deleted the one file I had added. But it didn't touch `printer.cfg`, and that one still had my include:

```text
[include printdrop.cfg]
```

If it had kept both, everything would have worked. If it had removed both I would have lost my macros, but the printer would have started.

I had also lost root access. The SSH host key was changed, and my key was not accepted.

## The fix

The file API in Moonraker still works after the update, and you don't need root for that. So I uploaded the missing file to the config folder and ran `FIRMWARE_RESTART`. A normal `RESTART` is not enough.

Then Klipper was ready again. I still had the calibration from 1 November, since it is stored in `printer.cfg`.

## Next time

I assume every update will do the same. I now have the config file in my own repo, so it only takes a minute to put it back.

If you have added your own include on a K2, make sure you have a copy of the file somewhere else before you update.
