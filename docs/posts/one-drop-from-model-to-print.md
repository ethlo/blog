---
date: 2026-11-02
categories:
  - 3D printing
share: assets/social/one-drop-from-model-to-print.png
image: assets/thumbs/one-drop-from-model-to-print.jpg
description: "I wanted to print by just dropping a file on a web page, without having to look at all the settings in the slicer. So I made printdrop."
---

# One drop from model to print

I wanted to print by just dropping a file on a web page, without having to look at all the settings in the slicer. So I made printdrop.

<!-- more -->

A slicer has hundreds of settings. I know what a fair share of them do, but I don't want to see them when I am printing a cable clip. I just want to choose the model and the material and start.

In printdrop you drop an STL or a 3MF on the page. It slices it with OrcaSlicer in the background, finds the CFS slot with the right material, checks the printer and starts the print.

![printdrop with a model dropped, a filament chosen and one Print button](../assets/printdrop/ready.png)

*A dropped model. Filament, quality and Print.*

```bash
curl -F file=@part.stl -F material=PETG -F slot=auto http://printer-host/api/jobs
```

I had to make some choices in advance, such as which profile and layer height to use, and when the bed is warm enough to skip a part of the start routine. I use the bed as warm if it is within 10 °C of the target, or if the last print ended less than 20 minutes ago. It works for me most of the time, and I prefer that to having another setting.

## The first print

The first print went fine until 99%, and then it paused with the nozzle at 140 °C.

At the end of a print the printer cuts the filament and pulls it back into the CFS. The filament sensor saw that the filament was gone, so it reported a runout and paused the print. This was at the very last line.

I changed the end macro so it turns off the sensor before the cut. It is still on during the print, so it will pause if the filament really runs out.

When I hide the settings I have to be more careful with the macros, since there is nothing on the page that shows a problem like this.

## Where the time goes

For a short print most of the time is not spent on printing. The printer has to heat, home, clean the nozzle, load filament and purge. The start macro now heats the bed, nozzle and chamber at the same time, and only homes once. The end macro leaves the filament in the toolhead, so the next print with the same slot doesn't have to load it again. That saves about 70 seconds.

The macros print a marker for each phase, and the page shows how many seconds each of them took. I made this first, so I could see what was worth improving.

![printdrop while a print is running](../assets/printdrop/printing.png)

*While it prints.*

## What it checks first

Klipper must be ready, the macros must be there and the printer must be idle. A firmware update can remove the macros, and then printdrop puts them back, but only when the printer is idle.

I made it for one printer and one person, so it doesn't support anything else.
