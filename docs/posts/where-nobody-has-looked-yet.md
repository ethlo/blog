---
date: 2018-02-05
categories:
  - Geo
share: assets/social/where-nobody-has-looked-yet.png
description: "I have started on an app that tracks where people are, even if I don't like software that does that. The idea came after a search for a missing person near where I grew up."
image: assets/thumbs/where-nobody-has-looked-yet.jpg
---

# Where nobody has looked yet

I have started on an app that tracks where people are, even if I don't like software that does that. The idea came after a search for a missing person near where I grew up.

<!-- more -->

In a search there are many people walking for many hours, and most of them are volunteers. They are sent out in different directions, come back, and are sent out again. In the end nobody knows exactly where they have walked.

It would be useful to see where nobody has been, since there is little point in searching the same place ten times. So the app logs where you walk, and everyone in the same search shares a project. The tracks are shown together as a heat map, and then you can see which places need a closer look. It should work for a person, a car or a boat.

<svg viewBox="0 0 680 250" role="img" aria-label="A grid of squares over a search area. Squares that searchers have walked through are shaded, darker for more passes. A cluster of unshaded squares is marked as a cold spot." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">A sketch of the idea. Shaded squares have been walked, darker for more passes.</text>
<g stroke="currentColor" stroke-opacity="0.25" fill="#4f8cff">
<rect x="0" y="30" width="40" height="40" fill-opacity="0.15"/><rect x="40" y="30" width="40" height="40" fill-opacity="0.3"/><rect x="80" y="30" width="40" height="40" fill-opacity="0.3"/><rect x="120" y="30" width="40" height="40" fill-opacity="0.15"/><rect x="160" y="30" width="40" height="40" fill-opacity="0.15"/><rect x="200" y="30" width="40" height="40" fill-opacity="0.3"/><rect x="240" y="30" width="40" height="40" fill-opacity="0.15"/><rect x="280" y="30" width="40" height="40" fill-opacity="0"/><rect x="320" y="30" width="40" height="40" fill-opacity="0.15"/><rect x="360" y="30" width="40" height="40" fill-opacity="0.15"/>
<rect x="0" y="70" width="40" height="40" fill-opacity="0.3"/><rect x="40" y="70" width="40" height="40" fill-opacity="0.6"/><rect x="80" y="70" width="40" height="40" fill-opacity="0.6"/><rect x="120" y="70" width="40" height="40" fill-opacity="0.3"/><rect x="160" y="70" width="40" height="40" fill-opacity="0.3"/><rect x="200" y="70" width="40" height="40" fill-opacity="0.15"/><rect x="240" y="70" width="40" height="40" fill-opacity="0"/><rect x="280" y="70" width="40" height="40" fill-opacity="0"/><rect x="320" y="70" width="40" height="40" fill-opacity="0"/><rect x="360" y="70" width="40" height="40" fill-opacity="0.15"/>
<rect x="0" y="110" width="40" height="40" fill-opacity="0.3"/><rect x="40" y="110" width="40" height="40" fill-opacity="0.8"/><rect x="80" y="110" width="40" height="40" fill-opacity="0.6"/><rect x="120" y="110" width="40" height="40" fill-opacity="0.6"/><rect x="160" y="110" width="40" height="40" fill-opacity="0.3"/><rect x="200" y="110" width="40" height="40" fill-opacity="0.15"/><rect x="240" y="110" width="40" height="40" fill-opacity="0"/><rect x="280" y="110" width="40" height="40" fill-opacity="0"/><rect x="320" y="110" width="40" height="40" fill-opacity="0.15"/><rect x="360" y="110" width="40" height="40" fill-opacity="0.3"/>
<rect x="0" y="150" width="40" height="40" fill-opacity="0.15"/><rect x="40" y="150" width="40" height="40" fill-opacity="0.3"/><rect x="80" y="150" width="40" height="40" fill-opacity="0.6"/><rect x="120" y="150" width="40" height="40" fill-opacity="0.8"/><rect x="160" y="150" width="40" height="40" fill-opacity="0.6"/><rect x="200" y="150" width="40" height="40" fill-opacity="0.3"/><rect x="240" y="150" width="40" height="40" fill-opacity="0.15"/><rect x="280" y="150" width="40" height="40" fill-opacity="0.15"/><rect x="320" y="150" width="40" height="40" fill-opacity="0.3"/><rect x="360" y="150" width="40" height="40" fill-opacity="0.3"/>
<rect x="0" y="190" width="40" height="40" fill-opacity="0"/><rect x="40" y="190" width="40" height="40" fill-opacity="0.15"/><rect x="80" y="190" width="40" height="40" fill-opacity="0.3"/><rect x="120" y="190" width="40" height="40" fill-opacity="0.3"/><rect x="160" y="190" width="40" height="40" fill-opacity="0.6"/><rect x="200" y="190" width="40" height="40" fill-opacity="0.6"/><rect x="240" y="190" width="40" height="40" fill-opacity="0.3"/><rect x="280" y="190" width="40" height="40" fill-opacity="0.3"/><rect x="320" y="190" width="40" height="40" fill-opacity="0.15"/><rect x="360" y="190" width="40" height="40" fill-opacity="0.15"/>
</g>
<rect x="240" y="70" width="80" height="80" fill="none" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4"/>
<line x1="320" y1="110" x2="440" y2="110" stroke="currentColor" stroke-opacity="0.6"/>
<text x="448" y="106" font-size="13" fill="currentColor">Nobody has been here.</text>
<text x="448" y="124" font-size="12" fill="currentColor" opacity="0.7">This is where to look closer.</text>
</svg>

## Privacy

This is a location tracker. It records where a person is every few seconds and sends it to a server, and normally I would argue against collecting that kind of data.

So I want people to have to choose it. You join a search by scanning a barcode, and by doing that you agree to share your location with that search. There is no account that follows you around, and the tracking is only for that project.

I am not sure if that is enough. The same data also says where each of the volunteers was that night, and for how long. So it should not be very accurate, and it should be deleted when the search is over.

I have started with an Android app, since that is what I know. I hope it is never needed.
