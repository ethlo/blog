---
date: 2023-09-15
categories:
  - RC racing
share: assets/social/race-standings-from-lap-times-alone.png
description: "In RC racing you only get the time when each car crosses the finish line. I wanted to show who was ahead during the lap as well, and it is possible to get quite close."
---

# Race standings from lap times alone

In RC racing you only get the time when each car crosses the finish line. I wanted to show who was ahead during the lap as well, and it is possible to get quite close.

<!-- more -->

In real motorsport they have GPS and sector times. In RC there is a loop at start/finish, and afterwards you get a list of lap times for each driver. I film my races, but a video of one car going round is not very interesting for others. It gets better if you can see the position and the gap to the car ahead.

If you add up the laps for a driver, you know exactly when they crossed the line each time. When you do that for everyone you also know the order and the gaps at every crossing. Between the crossings I don't know anything, so I assume that each car has the same speed for the whole lap. That is never quite right, since nobody drives evenly, and somebody always crashes.

It still works surprisingly well. The error is only within one lap, and it is corrected at the next crossing, so it doesn't add up.

## Subtitles as an overlay

I did not want to write a video overlay, so [LapStats](https://github.com/ethlo/lapstats) writes an SRT file, which is a simple subtitle format. It has the stats for every time the driver passes start/finish. It works in any player, and you can upload it to YouTube. There is also a renderer in JavaScript and HTML, if you want it to look better.

The data comes from MyRCM, the timing system used at the races.

Here is [one with rendering](https://youtu.be/mcqrM_6t5hk), and [one with subtitles](https://youtu.be/wvPF6nZTDqk). I think it made the videos much more interesting to watch.

<div style="position:relative;padding-bottom:56.25%;height:0;margin:1em 0"><iframe src="https://www.youtube-nocookie.com/embed/mcqrM_6t5hk" title="Race video with rendered standings" loading="lazy" allowfullscreen style="position:absolute;top:0;left:0;width:100%;height:100%;border:0"></iframe></div>
