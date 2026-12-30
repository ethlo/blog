---
date: 2026-12-09
categories:
  - Home Assistant
thumb: assets/treadmill/installed-on-side-rail.jpg
description: "I wanted speed and incline from my treadmill in Tracktual, but it has no Bluetooth. So I tapped its speed sensor and put an accelerometer on the frame, with an ESP32 to send it all to Home Assistant."
share: assets/social/reading-a-treadmill-from-its-speed-sensor-not-its-screen.png
image: assets/thumbs/reading-a-treadmill-from-its-speed-sensor-not-its-screen.jpg
---

# Reading a treadmill from its speed sensor, not its screen

I wanted my treadmill runs in [Tracktual](https://tracktual.com), next to the workouts from my Garmin watch, with speed and incline every second. The treadmill can't send that anywhere itself, so I tapped the speed sensor it already has and put an accelerometer on the frame. An ESP32 reads both and sends it to Home Assistant.

<!-- more -->

The treadmill is a Sportsmaster with a blue LCD console that shows time, speed, incline, distance and calories. It has no Bluetooth and no app. Under the hood there is a 3 HP three-phase motor on an inverter, a motor for the incline, and a small power board with cables up to the console.

![The treadmill console](../assets/treadmill/console.jpg)

*The console. It shows everything I wanted, but it has no way to send it anywhere.*

## Not decoding the console

The first plan was to tap the wires between the motor bay and the console, put a logic analyser on them and work out what the board tells the screen. I ordered an analyser, test hooks, a level shifter and some optocouplers for it.

Then I realised I didn't really need any of that. The console shows the speed, so there has to be a speed sensor somewhere, and I could read that directly. For the incline I could use an accelerometer.

So I ended up with two sensors and an ESP32:

- the treadmill's own speed sensor at the front roller, tapped in parallel with the console
- an ADXL345 accelerometer on the frame, for the incline and for counting steps

This way I don't get the program, the speed I asked for or the calories, but I don't need those. Time and distance can be calculated from the speed, and the watch already has my heart rate.

![The motor bay](../assets/treadmill/motor-bay.jpg)

*The motor bay. The inverter is the grey box at the bottom, the motor is above it.*

The board is a T-Display, an ESP32 with a small screen, running ESPHome. Mine is a TENSTAR copy of the LilyGO board, and it works the same in ESPHome. It sends the data to Home Assistant. I power it from a USB charger, so it only shares ground with the treadmill.

![The ADXL345 being soldered to the T-Display in helping hands](../assets/treadmill/wiring-the-accelerometer.jpg)

*The ADXL345 on I2C, four wires plus two to tie CS and SDO.*

## The sensor was not 12 volts

The speed sensor is a Hall sensor with three wires: supply, ground and signal. The signal is open collector, so the sensor pulls it to ground when the magnet on the roller passes, and the board pulls it up the rest of the time.

I measured 12 V between two of the pins and took that as the signal level. The divider was sized for it, 100k over 34.7k, which gives about 3.1 V into the ESP32. I used resistors I found in a drawer, so the bottom half is three 10k and a 4.7k in series.

![Resistors found in a drawer](../assets/treadmill/resistors.jpg)

*The resistors from the drawer.*

![The divider soldered to the T-Display](../assets/treadmill/divider-on-bench.jpg)

When I checked the divider the multimeter said OL, open circuit, but it was just the probe not touching bare metal. The halves measured 99.4k and 34.6k.

![The multimeter reading OL](../assets/treadmill/multimeter-ol.jpg)

*OL, because the probe was on the insulation.*

The easiest place to connect was the sensor cable at the front roller. I had read that the wires should be red, black and blue, but mine are red, black and white, so I measured again before soldering. When I turned the roller by hand, the white wire switched between 0 and 5.9 V.

So the 12 V I had measured was the sensor's supply. The signal is only about 6 V, and with my divider that became 1.5 V, which is too low for the ESP32 to reliably read as high.

I replaced the top resistor with three 10k in series, so 30k. That gives 3.16 V with nothing else on the line, and about 2.7 V if the board has a typical 10k pull-up. The ESP32 reads both as high, and both are below the 3.3 V it can take.

![The finished board with both resistor chains](../assets/treadmill/finished-board.jpg)

*The finished board. Blue goes to the sensor's signal, white to its ground, green to GPIO 32.*

<svg viewBox="0 0 640 170" role="img" aria-label="The sensor's white signal wire goes through 30k to the ESP32's GPIO 32. From GPIO 32, 34.7k goes to the sensor's black ground wire, which is also the ESP32's ground. The red 12 volt wire is left alone." style="width:100%;max-width:640px;height:auto;font-family:inherit">
<g fill="none" stroke="currentColor" stroke-opacity="0.5">
<rect x="0" y="20" width="130" height="130" rx="5"/>
<line x1="130" y1="50" x2="200" y2="50"/><line x1="290" y1="50" x2="330" y2="50"/>
<line x1="330" y1="50" x2="330" y2="80"/><line x1="330" y1="80" x2="490" y2="80"/>
<line x1="330" y1="80" x2="330" y2="100"/><line x1="330" y1="150" x2="330" y2="125"/>
<line x1="130" y1="125" x2="200" y2="125"/><line x1="200" y1="125" x2="200" y2="150"/><line x1="200" y1="150" x2="490" y2="150"/>
<line x1="130" y1="90" x2="160" y2="90" stroke-dasharray="3 3"/>
</g>
<rect x="200" y="38" width="90" height="24" rx="3" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<rect x="315" y="100" width="30" height="25" rx="3" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<rect x="490" y="60" width="150" height="100" rx="5" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<g font-size="13" fill="currentColor">
<text x="65" y="15" text-anchor="middle">Hall sensor</text>
<text x="10" y="55">white, signal</text><text x="10" y="94">red, 12 V</text><text x="10" y="130">black, ground</text>
<text x="245" y="55" text-anchor="middle">30k</text>
<text x="355" y="117">34.7k</text>
<text x="565" y="85" text-anchor="middle">GPIO 32</text><text x="565" y="145" text-anchor="middle">GND</text>
<text x="565" y="115" text-anchor="middle" opacity="0.6">ESP32</text>
</g>
<text x="410" y="74" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">0 or ~3 V</text>
<text x="168" y="94" font-size="11" fill="currentColor" opacity="0.6">not used</text>
</svg>

*The divider is connected in parallel, so the console still works as before.*

![The board taped next to the front roller](../assets/treadmill/tap-at-front-roller.jpg)

*Tapped at the front roller, short wires and far from the inverter.*

## Getting a stable speed

The first version counted pulses per second. At 10 km/h on the console it showed 6.3 to 6.5, and from that I could calculate that one pulse is 0.248 m of belt, or about 11 pulses a second at 10 km/h. The value was also jumping up and down a bit, since one pulse more or less in a second is 3%.

So I switched to `pulse_meter` in ESPHome, which measures the time between pulses. That was much worse. It showed 10.2 km/h most of the time, but with readings of 30 and more in between.

In the log I could see an extra pulse now and then, a few milliseconds after a real one. It is most likely noise from the motor or the inverter. I didn't notice it when I counted per second, but when measuring the time between pulses, 4 ms is a very fast belt.

I ended up with three filters. Pulses less than 20 ms after the last one are ignored, since real ones are at least 45 ms apart even at 20 km/h. Then I use the median of the last five readings, and drop anything over 25 km/h, since the treadmill doesn't go that fast.

```yaml
- platform: pulse_meter
  id: belt_speed
  pin:
    number: GPIO32
    mode: INPUT       # no pull-up: the divider sets the level
    inverted: true    # time the falling edge, when the magnet passes
  internal_filter: 20ms
  timeout: 2s         # no pulse for 2 s means 0 km/h
```

I could also have put a 100 nF capacitor across the bottom resistor, but I only had 10 µF and 470 µF, which are too big, and a bag of unmarked ones. The filters were enough, so I left it at that.

It is now within about 1% of the console: 6 reads 6.0, 8 reads 8.0, 15 reads 15.2 and 20 reads 20.1. The console probably shows the speed it asked for and not the measured one, so some of the difference may be there.

## The incline on the console is not the real slope

The ADXL345 measures acceleration on three axes, and when it is averaged over some time, what is left is gravity. From that I get the angle of the sensor. I taped it to the side rail with double-sided tape and calibrated it at console level 0, 10 and 15. A straight line through those three was within 0.1.

Then I checked level 8, and it showed 7.1. So I went through the levels with nobody on the belt, and waited for each one to settle:

| Console | Measured |
|--------:|---------:|
| 0 | 0.0 % |
| 2 | 2.2 % |
| 4 | 4.3 % |
| 6 | 5.3 % |
| 8 | 6.8 % |
| 10 | 9.8 % |
| 12 | 12.0 % |
| 14 | 13.9 % |
| 15 | 14.9 % |

It went back to 0.0 every time, so the tape was not moving. Most levels are within a few tenths of the console, but level 6 is 5.3% and level 8 is 6.8%. I first thought it was because the lift arm moves in an arc, but then the error would change gradually. Here it rises 1.0% from 4 to 6 and 3.0% from 8 to 10. I assume the console just has too low values for 6 and 8, but I haven't found out why.

I now send both values. Incline is the measured slope, and that is the one I use for training data. Incline level is what the console should say, calculated from the table above.

## Steps from the shaking

The accelerometer also picks up the shaking when I run. If it is above a threshold, and at least 250 ms since the last one, I count it as a step. From that I get steps, cadence and whether there is someone on the treadmill.

My first threshold was 0.45 g. I ran on it, landing hard on my heels, and it counted nothing. The side rail shakes a lot less than I thought. So I logged the highest value per second:

- standing still: 0.01 to 0.02 g
- the belt alone at 6 km/h, me standing on the side rails: 0.06 to 0.07 g
- walking: 0.07 to 0.18 g
- running: 0.11 to 0.23 g

So the motor alone is almost the same as a soft walking step. With the threshold at 0.06 g it counted about one step a second with nobody on the belt. With 0.09 g it ignores the motor, and I get a cadence of 120 to 126 when walking, but it misses a soft step now and then.

## Too much data in Home Assistant

At first every sensor sent its value on a fixed interval, so the database was filling up even when the treadmill was standing still. Now a value is only sent when it has changed enough, 0.1 km/h for speed and 0.2% for incline. When the belt stops it sends one 0, and then nothing until it starts again.

The screen on the T-Display shows speed in large digits, with incline, the console level, cadence and distance below. It is dark until someone presses the button or the belt starts moving, and it goes dark a minute after it stops.

![The box on the side rail, next to the motor and the front roller](../assets/treadmill/installed-on-side-rail.jpg)

*Installed on the side rail for now, right next to the motor.*

## Into Tracktual

On a treadmill my watch has to guess the pace from how my arm moves, and it doesn't know the incline. Now Tracktual gets both from the treadmill, and the heart rate from the watch.

Tracktual can receive measurements as JSON from your own devices. You add the treadmill under Settings, as gym equipment, and get a key for it. The key is only shown once.

I use an automation in Home Assistant to send it. It runs when the speed or incline changes, or when someone steps on or off, and sends one sample with the time of the change:

```json
{"samples": [{"t": "2026-12-05T19:40:12.481+00:00", "running": true,
              "speed_kmh": 8.0, "incline_pct": 6.8, "cadence": 124}]}
```

Tracktual keeps the last value until it gets a new one, so sending the changes is enough. Cadence changes all the time, so I only include it when one of the others changes. If the watch records a run at the same time, that run gets the speed from the treadmill.

Tracktual also shows the treadmill live on its front page while it runs. Here it is next to the console during the same run:

![Tracktual showing the treadmill live: 6.8 km/h, 5.3 % incline, 1 h 8 min, 7.73 km](../assets/treadmill/tracktual-live.png)

![The console during the same run: 6.7 km/h at incline level 6](../assets/treadmill/console-during-run.jpg)

*Tracktual says 6.8 km/h and 5.3%. The console says 6.7 and level 6, which is 5.3% in the table above.*

## What it cost

| Part | Price |
|------|------:|
| T-Display ESP32 (TENSTAR) | 41 kr |
| GY-291 ADXL345 | 39 kr |
| Resistors, wire, USB charger | from the drawer |
| **Total** | **80 kr** |

The T-Displays came in a pack of three, so I have two left that I don't have a use for yet.

For the first plan I also bought a logic analyser, hook clips, a level shifter, an optocoupler module and an ESP32-S3, about 200 kr together. So I spent more than twice as much on parts I didn't use. I guess I will find a use for them at some point.

## What is left

It works well enough that I use it every time, but I still want to move the accelerometer. Now it is taped to the side rail, next to the motor. I will put it under the deck, below where the feet land, so it should be easier to tell steps from the motor. The T-Display stays where it is, so I can see it.

![The underside of the treadmill deck](../assets/treadmill/under-the-deck.jpg)

*This is where the sensor is going, together with the dust bunnies that have been there for years.*

After that I have to measure the incline table and the step threshold again.
