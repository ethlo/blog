---
date: 2018-05-15
categories:
  - Java
  - Geo
share: assets/social/a-map-tile-as-a-64-bit-integer.png
description: "I would like to know roughly where the users are, but I don't want to store exactly where they are. A quadkey is a good way to do that."
image: assets/thumbs/a-map-tile-as-a-64-bit-integer.jpg
---

# A map tile as a 64-bit integer

I would like to know roughly where the users are, but I don't want to store exactly where they are. A quadkey is a good way to do that.

<!-- more -->

It is useful to know how many users there are in an area, and when. But an exact position for each user is sensitive, and if you store it you also have to protect it for as long as you have it.

The quadkey comes from the Bing Maps tile system. The world is one square that is split in four, and each of those is split in four again, and so on. Every split adds a digit from 0 to 3, so a position at zoom level 18 is a string of 18 digits:

<svg viewBox="0 0 680 290" role="img" aria-label="A square split in four three times, with tile 213 marked" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">Each split adds one digit. The tile 213 is inside 21, which is inside 2.</text>
<rect x="20" y="36" width="120" height="120" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="80.0" y="103.0" font-size="20" text-anchor="middle" fill="currentColor" opacity="0.85">0</text>
<rect x="140" y="36" width="120" height="120" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="200.0" y="103.0" font-size="20" text-anchor="middle" fill="currentColor" opacity="0.85">1</text>
<rect x="20" y="156" width="120" height="120" fill="#4f8cff" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="140" y="156" width="120" height="120" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="200.0" y="223.0" font-size="20" text-anchor="middle" fill="currentColor" opacity="0.85">3</text>
<rect x="20" y="156" width="60" height="60" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="50.0" y="190.9" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.85">20</text>
<rect x="80" y="156" width="60" height="60" fill="#4f8cff" fill-opacity="0.25" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="20" y="216" width="60" height="60" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="50.0" y="250.9" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.85">22</text>
<rect x="80" y="216" width="60" height="60" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<text x="110.0" y="250.9" font-size="14" text-anchor="middle" fill="currentColor" opacity="0.85">23</text>
<rect x="80" y="156" width="30" height="30" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="110" y="156" width="30" height="30" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="80" y="186" width="30" height="30" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="110" y="186" width="30" height="30" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="110" y="186" width="30" height="30" fill="#4f8cff"/>
<text x="320" y="70" font-size="12" text-anchor="start" fill="currentColor" opacity="0.6">Key</text>
<text x="470" y="70" font-size="12" text-anchor="start" fill="currentColor" opacity="0.6">As bits</text>
<text x="320" y="100" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">2</text>
<text x="470" y="100" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">10</text>
<text x="320" y="134" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">21</text>
<text x="470" y="134" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">10 01</text>
<text x="320" y="168" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">213</text>
<text x="470" y="168" font-size="18" text-anchor="start" fill="currentColor" font-family="monospace">10 01 11</text>
<line x1="140" y1="201.0" x2="308" y2="162" stroke="#4f8cff" stroke-width="1.5"/>
<text x="320" y="214" font-size="12" text-anchor="start" fill="currentColor" opacity="0.75">Two bits per digit. A shorter key is a larger square,</text>
<text x="320" y="232" font-size="12" text-anchor="start" fill="currentColor" opacity="0.75">and a prefix of every key inside it.</text>
</svg>

```java
final Coordinate c = new Coordinate(40.757678, -73.969558);
QuadKey qk = new QuadKey(c, 18);     // about 0.6 m per pixel
qk.getAsString();                    // "032010110132031203"
qk.getAsLong();                      // 15104861027
```

The key of a tile is also the start of the key for every tile inside it. So to check if a point is inside a square you only have to compare the prefix, and with the integer version that is simple arithmetic. It also works well as a database index. You can find everything in an area with a range scan on one indexed column, and you don't need a spatial extension.

```java
QuadKey qk = new QuadKey(c1, 16);
qk.contains(c2);                     // true
```

You can also choose how accurate it should be. If you cut the key at a lower zoom level, the position becomes a square of a few hundred meters, or a few kilometers. Then you only store the square, so the exact position can't leak later.

This is not the same as making it anonymous. If there is only one person in a square, it is still that person. But I can decide the accuracy before I store anything, and keep only what I need.

[jquad](https://github.com/ethlo/jquad) is a small Java library for this. Each digit takes 2 bits, so the key fits in a 64-bit integer.
