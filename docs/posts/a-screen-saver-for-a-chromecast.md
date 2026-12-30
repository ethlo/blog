---
date: 2015-07-28
categories:
  - Home
share: assets/social/a-screen-saver-for-a-chromecast.png
description: "I have a plasma TV and a Chromecast, and a plasma doesn't like images that stand still. So I wrote a small script that works as a screen saver."
---

# A screen saver for a Chromecast, to save a plasma TV

I have a plasma TV and a Chromecast, and a plasma doesn't like images that stand still. So I wrote a small script that works as a screen saver.

<!-- more -->

When nothing is playing, the Chromecast goes to Backdrop mode. It shows nice photos, but there is a clock and some text on top of them that never move, and over time that is not good for a plasma. It is the same if someone pauses a programme and forgets about it.

There is no setting to turn it off, which I find strange for a device that is connected to a TV all day. So I wrote a Python script that watches the Chromecast. When it has been in Backdrop, idle or paused for too long, the script starts the default player with something random from a list of media URLs. It stops when someone starts to watch something.

```text
21:35:23 - Dicovered chromecast devices: ['LivingRoom']
21:35:58 - Discovered idle/paused player
21:36:03 - Discovered active player, resetting idle timer
21:40:43 - Discovered idle/paused player
21:41:43 - Current application has been idle too long, starting screensaver
```

It works with the default media player, NRK TV and TV 2 Sumo. It does not work with Netflix or HBO Nordic, because the script can't read their media status. Then it doesn't know if a film is paused or playing, and I don't want a screen saver to start in the middle of a film.

The code is in [castsaver](https://github.com/ethlo/castsaver). It uses PyChromecast, which does most of the work. It is not the cleanest code I have written, but it only took an evening.

*Update, November 2026: it ran for a couple of years.*
