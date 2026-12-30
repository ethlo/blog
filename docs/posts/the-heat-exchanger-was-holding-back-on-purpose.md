---
date: 2026-11-19
slug: the-heat-exchanger-was-holding-back-on-purpose
categories:
  - House
  - Home Assistant
share: assets/social/the-heat-exchanger-was-holding-back-on-purpose.png
description: "The new ventilation has halved the radon in the house. But it also took about 640 watts of heat out of the house, and most of that was because of one setting."
image: assets/thumbs/the-heat-exchanger-was-holding-back-on-purpose.jpg
---

# The heat exchanger was holding back, on purpose

The new ventilation has halved the radon in the house. But it also took about 640 watts of heat out of the house, and most of that was because of one setting.

<!-- more -->

In the [last post about the ventilation](/balancing-ventilation-44-watts-for-200-m3h/) I wrote that I had not measured the heat recovery, and that I would see how it worked in the winter.

## Collecting the data

We have had an Airthings in the living room since November 2021, and it measures radon every five minutes. Home Assistant only had the last two weeks, so I exported the rest from the Airthings web page. I put it in the ClickHouse database where I already have the data from Home Assistant. I also added hourly weather from two met.no stations a few kilometres away, and the electricity for every hour since 2021 from Tibber.

This is almost two million rows. I used an AI agent with read-only access to the database to look through it, so it was easy to check new ideas.

<svg viewBox="0 0 680 192" role="img" aria-label="Radon in the living room, January to March average, Bq/m³. 2022: 111, 2023: 119, 2024: 113, 2025: 111, 2026: 57, the first winter with balanced ventilation." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Radon in the living room, January to March, Bq/m³</text>
<text x="180" y="49" font-size="13" text-anchor="end" fill="currentColor">2022</text>
<rect x="190" y="34" width="351.5" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="549.5" y="49" font-size="13" fill="currentColor">111</text>
<text x="180" y="79" font-size="13" text-anchor="end" fill="currentColor">2023</text>
<rect x="190" y="64" width="376.8" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="574.8" y="79" font-size="13" fill="currentColor">119</text>
<text x="180" y="109" font-size="13" text-anchor="end" fill="currentColor">2024</text>
<rect x="190" y="94" width="357.8" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="555.8" y="109" font-size="13" fill="currentColor">113</text>
<text x="180" y="139" font-size="13" text-anchor="end" fill="currentColor">2025</text>
<rect x="190" y="124" width="351.5" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="549.5" y="139" font-size="13" fill="currentColor">111</text>
<text x="180" y="169" font-size="13" text-anchor="end" fill="currentColor">2026</text>
<rect x="190" y="154" width="180.5" height="20" rx="3" fill="#4f8cff"/>
<text x="378.5" y="169" font-size="13" fill="currentColor">57, with ventilation</text>
</svg>

The first winter with balanced ventilation has about half the radon of the four before it. The average for the year went from around 70 to 42 Bq/m³.

## Was it just a mild winter?

There is less radon in a mild winter, so I also compared days with the same outdoor temperature.

<svg viewBox="0 0 680 268" role="img" aria-label="Radon by daily outdoor temperature, Bq/m³, before and after the ventilation: lower at every temperature, by about half on cold days." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Radon by outdoor temperature that day, Bq/m³</text>
<text x="180" y="51" font-size="13" text-anchor="end" fill="currentColor">below −8 °C</text>
<rect x="190" y="34" width="293.1" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="489.1" y="45" font-size="11" fill="currentColor" opacity="0.8">81</text>
<rect x="190" y="49" width="173.7" height="13" rx="3" fill="#4f8cff"/>
<text x="369.7" y="60" font-size="11" fill="currentColor">48</text>
<text x="180" y="85" font-size="13" text-anchor="end" fill="currentColor">−8 to −3 °C</text>
<rect x="190" y="68" width="322.1" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="518.1" y="79" font-size="11" fill="currentColor" opacity="0.8">89</text>
<rect x="190" y="83" width="166.5" height="13" rx="3" fill="#4f8cff"/>
<text x="362.5" y="94" font-size="11" fill="currentColor">46</text>
<text x="180" y="119" font-size="13" text-anchor="end" fill="currentColor">−3 to 2 °C</text>
<rect x="190" y="102" width="347.4" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="543.4" y="113" font-size="11" fill="currentColor" opacity="0.8">96</text>
<rect x="190" y="117" width="231.6" height="13" rx="3" fill="#4f8cff"/>
<text x="427.6" y="128" font-size="11" fill="currentColor">64</text>
<text x="180" y="153" font-size="13" text-anchor="end" fill="currentColor">2 to 7 °C</text>
<rect x="190" y="136" width="358.3" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="554.3" y="147" font-size="11" fill="currentColor" opacity="0.8">99</text>
<rect x="190" y="151" width="206.3" height="13" rx="3" fill="#4f8cff"/>
<text x="402.3" y="162" font-size="11" fill="currentColor">57</text>
<text x="180" y="187" font-size="13" text-anchor="end" fill="currentColor">7 to 12 °C</text>
<rect x="190" y="170" width="264.2" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="460.2" y="181" font-size="11" fill="currentColor" opacity="0.8">73</text>
<rect x="190" y="185" width="213.5" height="13" rx="3" fill="#4f8cff"/>
<text x="409.5" y="196" font-size="11" fill="currentColor">59</text>
<text x="180" y="221" font-size="13" text-anchor="end" fill="currentColor">above 12 °C</text>
<rect x="190" y="204" width="126.7" height="13" rx="3" fill="currentColor" opacity="0.35"/>
<text x="322.7" y="215" font-size="11" fill="currentColor" opacity="0.8">35</text>
<rect x="190" y="219" width="94.1" height="13" rx="3" fill="#4f8cff"/>
<text x="290.1" y="230" font-size="11" fill="currentColor">26</text>
<rect x="190" y="246" width="12" height="12" rx="2" fill="currentColor" opacity="0.35"/><text x="208" y="257" font-size="12" fill="currentColor">Before (Nov 2021 to May 2025)</text>
<rect x="420" y="246" width="12" height="12" rx="2" fill="#4f8cff"/><text x="438" y="257" font-size="12" fill="currentColor">With ventilation</text>
</svg>

It is lower at all temperatures, and about half on the cold days. January and February 2026 were also cold, with weeks below −5 °C. Before the ventilation there was a little more radon on windy days, but snow on the ground made no difference. I think the main reason is just that we get three hundred cubic metres of fresh air every hour.

## The electricity

Then I did the same for the electricity. This is the use per day compared to the outdoor temperature, for each heating season:

| Season | Power at 0 °C | Extra per degree colder |
|---|---:|---:|
| 2023/24 | 3.5 kW | 2.2 kWh/day |
| 2024/25 | 3.5 kW | 2.3 kWh/day |
| 2025/26, with ventilation | 4.3 kW | 3.1 kWh/day |

With the same weather we now use about 750 W more. The fresh air has to be heated, but the unit has a rotating heat exchanger that is rated up to 95%, and the electric reheater has been off for months. So 750 W was too much.

## The set point

The unit sends its temperatures to Home Assistant. For two weeks the supply air was 15.5 °C every day. The air from the rooms was 20 to 21 °C, and it was around zero outside. The heat exchanger only ran at 20 to 38% of its speed.

This was because the set point for the supply air was 16 °C. When the supply air gets to the set point, the unit slows down the heat exchanger, and the rest of the heat goes out with the exhaust air. I had set it low so the reheater would not use much. But the reheater was off, so I didn't save anything, I just lost heat.

When you blow 300 m³/h of 15.5 °C air into a 22 °C house, the floor heating and the heat pump have to add about 640 W. With the fans in addition it is close to the 750 W.

The 84% I saw on the dashboard is correct, but that is what the heat exchanger can do. With my set point we only got about 75%.

| | Set point 16 °C | Set point 20.5 °C |
|---|---:|---:|
| Exchanger speed | 20–38% | 100% |
| Supply air | 15.5 °C | 19 °C |
| Exhaust air | 5–8 °C | 3 °C |
| Heat taken from the house | ~640 W | ~100 W |

My wife had said all autumn that the living room felt cold, and this is probably why.

## The new settings

When it is below 18 °C outside, the set point is now 20.5 °C, so we keep as much of the heat as possible. Above 19 °C it is 16 °C, and then the outside air goes past the heat exchanger and cools the house. I use the median of four sensors around the house for the outside temperature, since the sensor in the unit shows about 3 °C too much.

If CO2, radon, humidity in the bathrooms and air pressure are all fine, the unit also goes down to the lowest mode, 200 m³/h. That is still more than the requirement.

I also use the duct sensors for more now. The pressure in a duct follows the square of the airflow, so with the numbers from the balancing I can calculate the airflow in m³/h. If it goes down at the same fan speed, the filter is getting clogged. The filter warning in the unit is just a six-month timer.

## What I got wrong

I thought the set point was only for comfort, and I didn't realise that it decides how much of the heat we keep.

I had also connected the tubes on the sensor boxes to the wrong ports. I found out when I turned on the cooker hood. It should give underpressure in the house, but the sensor said overpressure. At the same time I felt cold air coming in around the attic hatch. Most of the winter it is the opposite, with a slight overpressure at the top of the house, so warm and moist air goes up into the cold attic. I will fix that with a sealing strip.

The radon is still half of what it was, and the extra heat we use for it is now about a sixth.
