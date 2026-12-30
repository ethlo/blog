---
date: 2017-02-27
categories:
  - Java
  - Performance
share: assets/social/why-i-wrote-my-own-date-time-parser.png
description: "Many APIs send timestamps as epoch numbers, since a number is fast to parse. I wanted to see how much slower a readable timestamp really has to be, so I wrote a parser."
image: assets/thumbs/why-i-wrote-my-own-date-time-parser.jpg
---

# Why I wrote my own date-time parser

Many APIs send timestamps as a number, like `1488153600`. You can't see from the number if it is seconds or milliseconds, and if you guess wrong the date ends up in 1970 or in the year 49,000. The usual reason is that a number is fast to parse. I wanted to see how much of that is real, so I wrote a parser this weekend.

<!-- more -->

It only covers a very small part of date and time handling. I have not done anything with calendars or time zone rules, since `java.time` already does that well. My parser reads and writes one format, the one in RFC 3339:

```text
2017-12-27T23:45:32Z
2017-12-27T23:45:32.999Z
2017-12-27T18:45:32.999999-05:00
```

I think this is the format an API should use for timestamps. It has been a standard since 2002, but there are still a lot of APIs with their own date formats, or with epoch numbers.

I do understand why people use epoch numbers. A formatted timestamp normally goes through a general parser that can handle any pattern you give it, and that takes time for every field in every message. A number is a lot faster, but then nobody can read it in a log.

The parser in [itu](https://github.com/ethlo/itu) knows the format in advance. The year is always the first four characters, and the month is the two after the dash, so it just reads the digits at fixed positions and checks them.

<svg viewBox="0 0 680 172" role="img" aria-label="Timestamps parsed per second, in millions. Higher is better." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Timestamps parsed per second, in millions. Higher is better.</text>
<text x="180" y="49" font-size="13" text-anchor="end" fill="currentColor">java.time (Java 8)</text>
<rect x="190" y="34" width="13.3" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="211.3" y="49" font-size="13" fill="currentColor">0.55</text>
<text x="180" y="79" font-size="13" text-anchor="end" fill="currentColor">java.util (Java 7)</text>
<rect x="190" y="64" width="18.1" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="216.1" y="79" font-size="13" fill="currentColor">0.74</text>
<text x="180" y="109" font-size="13" text-anchor="end" fill="currentColor">Apache FastDateFormat</text>
<rect x="190" y="94" width="26.3" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="224.3" y="109" font-size="13" fill="currentColor">1.08</text>
<text x="180" y="139" font-size="13" text-anchor="end" fill="currentColor">itu</text>
<rect x="190" y="124" width="380" height="20" rx="3" fill="#4f8cff"/>
<text x="578" y="139" font-size="13" fill="currentColor">15.6</text>
</svg>

Formatting went from about 2 million per second to 12.7 million.

I would not trust these numbers completely. It is just a loop with a timer around it on my machine, and I wrote both the parser and the test. The two older ones were also given a single hard-coded format, so they would probably be slower in real use. But I don't think a factor of 28 over `java.time` is only a measuring error.

So a readable timestamp doesn't have to be slow, and I don't see speed as a good reason for using epoch numbers.

You should normally not write your own date and time handling, and I still agree with that. This is only for one format, and I use `java.time` for the rest.
