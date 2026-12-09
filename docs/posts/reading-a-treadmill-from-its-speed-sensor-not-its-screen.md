---
date: 2026-12-09
categories:
  - Home Assistant
thumb: assets/treadmill/installed-on-side-rail.jpg
description: "I wanted my treadmill runs in Tracktual, next to the workouts from my Garmin. I ended up ignoring the treadmill's screen and measuring the belt instead, and the belt turned out to be more honest than the screen."
share: assets/social/reading-a-treadmill-from-its-speed-sensor-not-its-screen.png
image: assets/thumbs/reading-a-treadmill-from-its-speed-sensor-not-its-screen.jpg
---

# Reading a treadmill from its speed sensor, not its screen

I wanted my treadmill runs in [Tracktual](https://tracktual.com), next to the workouts from my Garmin watch, with speed and incline every second. I ended up ignoring the screen completely and measuring the belt instead, and the belt turned out to be more honest than the screen.

<!-- more -->

The treadmill is a Sportsmaster with a blue LCD console: time, speed, incline, distance and calories. No Bluetooth, no app, nothing that speaks a protocol I could just listen to. Under the hood there is a 3 HP three-phase motor on an inverter, an incline motor, and a small power board with a harness running up to the console.

![The treadmill console](../assets/treadmill/console.jpg)

*Everything I wanted is on this screen. None of it leaves it.*

## Not decoding the console

The first plan was the obvious one. Tap the wires between the motor bay and the console, put a logic analyser on them, and work out what the board tells the screen. I ordered an analyser, test hooks, a level shifter and some optocouplers for it.

Then it struck me that I did not need what the console *says*. I needed what the treadmill *does*. Speed is the belt moving, and something already counts that, because the console shows it. Incline is the deck tilting, and gravity measures that for free.

So the plan became two sensors and an ESP32:

- the treadmill's own speed sensor at the front roller, tapped in parallel with the console
- an ADXL345 accelerometer on the frame, for incline from gravity and for footfalls from the shaking

What I lose is everything that only exists inside the console: the program, the speed you asked for and the calorie guess. I can live with that. Time and distance can be worked out from the belt, and the watch already has my heart rate.

![The motor bay](../assets/treadmill/motor-bay.jpg)

*The motor bay. The inverter is the grey box at the bottom, the motor is above it.*

The board is a T-Display, an ESP32 with a small screen, running ESPHome. Mine is a TENSTAR copy of the LilyGO board, and ESPHome treats it the same. It sends to Home Assistant, which is where the data lands first. It is powered by a USB charger, not by the treadmill. The only thing the two share is ground.

![The ADXL345 being soldered to the T-Display in helping hands](../assets/treadmill/wiring-the-accelerometer.jpg)

*The ADXL345 on I2C, four wires plus two to tie CS and SDO.*

## The sensor was not 12 volts

The speed sensor is a Hall sensor with three wires: supply, ground and signal. The signal is open collector. The sensor pulls it to ground when the magnet on the roller passes, and something on the board pulls it up the rest of the time.

I measured 12 V between two of the pins and took that as the signal level. The divider was sized for it, 100k over 34.7k, which gives about 3.1 V into the ESP32. The resistors came from a box I found in a drawer, which is why the bottom half is three 10k and a 4.7k in series.

![Resistors found in a drawer](../assets/treadmill/resistors.jpg)

*The parts budget.*

![The divider soldered to the T-Display](../assets/treadmill/divider-on-bench.jpg)

The first check of the divider read OL, open circuit. It turned out the probe was not touching bare metal. The halves measured 99.4k and 34.6k.

![The multimeter reading OL](../assets/treadmill/multimeter-ol.jpg)

*OL. Not a broken joint, just a probe on the insulation.*

The easiest place to tap turned out to be the sensor cable right at the front roller. That cable is red, black and white, not the red, black and blue I had read about for the sensor, so I measured again before soldering. White against black, turning the roller by hand, flipped between 0 and 5.9 V.

So the 12 V I had measured was the sensor's supply. The signal is pulled up to about 6 V. Through my divider, 6 V became 1.5 V, which the ESP32 does not reliably read as high.

The fix was a smaller top resistor, three 10k in series for 30k. That gives 3.16 V with nothing else on the line, and about 2.7 V with a typical 10k pull-up on the board. Both are a clean high and safely under 3.3 V. I went a bit lower than an even split on purpose, because the divider sags the line a little and there has to be margin on the low side as well.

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

*The console keeps its wires. The divider only listens.*

![The board taped next to the front roller](../assets/treadmill/tap-at-front-roller.jpg)

*Tapped at the front roller, short wires and far from the inverter.*

## Speed, three ways

The first version counted pulses per second. At 10 km/h on the console it showed 6.3 to 6.5, which gave me the scale: 0.248 m of belt per pulse, about 11 pulses a second at 10 km/h. It also flickered, because one pulse more or less in a second is 3%.

So I switched to timing the gap between pulses instead, ESPHome's `pulse_meter`. That gives a speed for every pulse rather than once a second. It was much worse. The baseline was 10.2 km/h, with readings of 30 and more in between.

The log showed why. Now and then a second edge arrived a few milliseconds after a real one. Noise from the motor or the inverter, most likely. Counting per second had averaged those away. Timing each gap took them literally, and a 4 ms gap is a very fast belt.

There are now three layers against it. Edges closer than 20 ms to the last one are ignored, since real pulses are at least 45 ms apart even at 20 km/h. A median of the last five readings throws out the odd one that gets through. And anything over 25 km/h is dropped, because the treadmill does not go that fast.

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

The suggested hardware fix was a 100 nF capacitor across the bottom resistor. I had 10 µF and 470 µF, which would have smeared the real pulses out too, and a bag of unmarked ceramics. The software fix was enough, so they stayed in the bag.

Against the console it is now within about 1%: 6 reads 6.0, 8 reads 8.0, 15 reads 15.2 and 20 reads 20.1. I suspect part of that last bit is the console. It probably shows the speed it asked the inverter for, and the sensor measures what the belt actually does.

## The console's incline is a level, not a slope

The ADXL345 gives incline from gravity. A slow average of the three axes is gravity, and the angle of that against the board is the slope of whatever the board is stuck to. I taped it to the side rail with double-sided tape and calibrated it at console level 0, 10 and 15. A straight line through those three was within 0.1.

Then I checked the levels in between, and 8 showed 7.1. I went through all of them with nobody on the belt and waited for each to settle:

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

Zero came back to 0.0 every time, so the tape was not creeping. The ends match the console to within a few tenths. In the middle the lift gives less than it claims: level 6 is 5.3%, and level 8 is 6.8%. Then 10 catches up again. A lift arm moving in an arc would bend the whole curve smoothly, so that is not what this is. Between 4 and 6 the slope rises 1.0%, between 8 and 10 it rises 3.0%. My guess is that the console's targets for 6 and 8 are simply set low, but I have not found out why.

So the box now reports both. Incline is the real slope, which is the honest number for training data. Incline level maps that back to what the console would say, through the table above, so the two can be compared.

## Steps from the shaking

What is left after taking gravity out of the accelerometer is vibration, and each footfall is a jolt. More than a threshold, and at least 250 ms since the last one, counts as a step. That gives steps, cadence and an "on belt" sensor that knows whether someone is actually on the treadmill.

My first threshold was 0.45 g, and I ran on it, landing hard on my heels, and it counted nothing. The side rail shakes far less than I had guessed. I logged the biggest jolt per second while standing still, walking and running:

- standing still: 0.01 to 0.02 g
- the belt alone at 6 km/h, me standing on the side rails: 0.06 to 0.07 g
- walking: 0.07 to 0.18 g
- running: 0.11 to 0.23 g

The motor alone gets almost as far as a soft walking step. At 0.06 g it counted about one step a second with nobody on the belt. At 0.09 g the motor stays out, walking cadence reads 120 to 126, and the occasional soft step is missed. It works, but there is not much room.

## A box that is quiet when nobody runs

Once it was in Home Assistant, it sent data all the time. Every sensor published on a fixed interval, so the database filled up with a treadmill standing still. Now each value is only sent when it changes by more than a little: 0.1 km/h for speed, 0.2% for incline. When the belt stops, one 0 goes out and then it is quiet.

The screen on the T-Display shows speed in large digits, with incline, the console level, cadence and distance below. It is dark until someone presses the button or the belt starts moving, and it goes dark a minute after it stops.

![The box on the side rail, next to the motor and the front roller](../assets/treadmill/installed-on-side-rail.jpg)

*Installed, for now, on the side rail next to the motor. That motor is what fakes the footsteps.*

## Into Tracktual

The point of all this was Tracktual. On a treadmill my watch only guesses the pace from my wrist, and it knows nothing about the incline. Now the treadmill's own speed and slope go there too, next to the heart rate the watch records for the same run.

Tracktual takes measurements as JSON, in batches, from a device of your own. You add the device under Settings in Tracktual, a treadmill under gym equipment, and get a key for it. The key is shown once.

Home Assistant does the sending. An automation fires on every change of speed, incline or someone being on the belt, and posts one sample with the time the value changed, not the time it was sent:

```json
{"samples": [{"t": "2026-12-05T19:40:12.481+00:00", "running": true,
              "speed_kmh": 8.0, "incline_pct": 6.8, "cadence": 124}]}
```

Tracktual holds each reading until the next one, so a change is all it needs. That fits the quiet box: nothing goes out while the belt stands still, except the moment it stops. Cadence rides along with the other changes instead of triggering on its own, since it changes with every step. And when the watch records a run at the same time, that run gets the belt's speed.

Tracktual also shows the treadmill live on its front page while it runs. Here it is next to the console during the same run:

![Tracktual showing the treadmill live: 6.8 km/h, 5.3 % incline, 1 h 8 min, 7.73 km](../assets/treadmill/tracktual-live.png)

![The console during the same run: 6.7 km/h at incline level 6](../assets/treadmill/console-during-run.jpg)

*Tracktual says 6.8 km/h and 5.3%. The console says 6.7 and level 6, and level 6 is exactly the one the table above puts at 5.3%.*

## What it cost

| Part | Price |
|------|------:|
| T-Display ESP32 (TENSTAR) | 41 kr |
| GY-291 ADXL345 | 39 kr |
| Resistors, wire, USB charger | from the drawer |
| **Total** | **80 kr** |

The T-Displays came in a pack of three, so there are two more waiting for a reason.

For the plan I did not follow I also bought a logic analyser, hook clips, a level shifter, an optocoupler module and an ESP32-S3, about 200 kr together. The plan that did not happen cost more than twice the one that did. They will come in handy. They always say that.

## What is left

It already works well enough that I use it every time. One step is left: the accelerometer is still taped to the side rail, next to the motor. It is moving to the underside of the deck board, under where the feet land, so the footfalls should stand out more from the motor. Only the sensor moves; the T-Display stays where I can see it.

![The underside of the treadmill deck](../assets/treadmill/under-the-deck.jpg)

*Where the sensor is going. Down there it will also have to fight the dust bunnies for the space, and they have been there for years.*

After the move, the incline table and the step threshold need measuring again.

What I have now is a treadmill that reports what it actually does. For a treadmill with no Bluetooth, that is more than the console ever told me.
