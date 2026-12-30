---
date: 2022-03-11
categories:
  - Java
  - Performance
share: assets/social/seven-releases-in-two-weeks.png
image: assets/thumbs/seven-releases-in-two-weeks.jpg
description: "I spent two weeks on rewriting large parts of a library that already worked, and broke compatibility on the way."
---

# Seven releases in two weeks

I spent two weeks on rewriting large parts of a library that already worked, and broke compatibility on the way.

<!-- more -->

[itu](https://github.com/ethlo/itu) parses and formats RFC 3339 timestamps. I wrote it in 2017, and it has worked well for us, so there have not been many changes for a long time.

The reason I started on it again is that it is now used on Android phones. On a server nobody notices if a parser uses a bit more CPU, but on a phone it is noticed by every user. So there was more to gain now.

<svg viewBox="0 0 680 120" role="img" aria-label="itu releases from 2017 to March 2022: four early ones, a long gap, then seven in thirteen days" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Releases of itu, 2017 to March 2022.</text>
<line x1="20" y1="60" x2="660" y2="60" stroke="currentColor" stroke-opacity="0.5"/>
<g font-size="11" fill="currentColor" opacity="0.6" text-anchor="middle">
<text x="20" y="84">2017</text><text x="143" y="84">2018</text><text x="266" y="84">2019</text><text x="389" y="84">2020</text><text x="512" y="84">2021</text><text x="635" y="84">2022</text>
</g>
<g fill="currentColor" opacity="0.6">
<circle cx="39" cy="60" r="5"/><circle cx="151" cy="60" r="5"/><circle cx="153" cy="60" r="5"/><circle cx="342" cy="60" r="5"/>
</g>
<rect x="651" y="44" width="12" height="32" rx="4" fill="#4f8cff"/>
<text x="657" y="36" font-size="12" text-anchor="end" fill="currentColor">1.4.0 to 1.7.0, seven releases in 13 days</text>
<text x="496" y="106" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.75">a long gap</text>
</svg>

Between 26 February and 10 March there were seven releases, 1.4.0 to 1.7.0.

Formatting got a massive improvement in 1.5.0, and was nearly twice as fast again in 1.5.2. I rewrote the benchmarks in JMH, since a loop with a timer is not good enough. Leap seconds are now checked against the list of known ones. The lenient parsing returns its own `DateTime`, so you can parse both `2017-12-06` and `2017-12-06T12:30Z`, and see that the first one has no time.

![Nanoseconds per operation for itu, the JDK and Google's DateTime. itu is between 53 and 73 ns, the JDK between 338 and 1376 ns.](../assets/itu/performance-1.7.0.png)

*The plot from the 1.7.0 README.*

## Breaking changes

1.5.0 has a breaking change, even if it is a minor version. If you parsed null or an empty string it used to return null, and now it throws an exception, like the `java.time` classes do. In 1.6.0 I also removed the methods for `java.util.Date`.

I think both changes are right. Returning null hides bugs, and `java.util.Date` should have been gone long ago. But when a library has been quiet for years people don't expect this, and then their build fails after a small upgrade.

It should probably have been 2.0. I wanted to get the improvements out, and I didn't want to wait for a major version to fix something I thought was a mistake from the start. But I would be annoyed if another library did this to me.
