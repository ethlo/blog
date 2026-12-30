---
date: 2026-09-23
categories:
  - Java
  - Performance
share: assets/social/itu-21-to-67-times-faster-than-java-time.png
description: "In September 2026 I spent three days on making a date parser faster, even if it already used less than a microsecond."
image: assets/thumbs/itu-21-to-67-times-faster-than-java-time.jpg
---

# Parsing ISO-8601 21 to 67 times faster than java.time

In September 2026 I spent three days on making a date parser faster, even if it already used less than a microsecond.

<!-- more -->

ITU is my library for timestamps in RFC 3339, and the part of ISO-8601 around it. I have had it since 2017.

Version 1.16.0 parses a timestamp in 18 to 28 ns. `java.time` needs 542 to 577 ns for the same input on the same JDK, so it is 21 to 30 times faster. With lenient parsing it is 46 to 67 times faster. It doesn't allocate anything if you parse from a `char[]` or `byte[]`.

<svg viewBox="0 0 680 342" role="img" aria-label="Slowest input per operation, ns/op. Lower is better." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" fill="currentColor" opacity="0.75">Slowest input per operation, ns/op. Lower is better.</text>
<text x="180" y="49" font-size="13" text-anchor="end" fill="currentColor">parse, ITU</text>
<rect x="190" y="34" width="13.5" height="20" rx="3" fill="#4f8cff"/>
<text x="211.5" y="49" font-size="13" fill="currentColor">28 ns</text>
<text x="180" y="79" font-size="13" text-anchor="end" fill="currentColor">parse, JDK</text>
<rect x="190" y="64" width="278.2" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="476.2" y="79" font-size="13" fill="currentColor">577 ns</text>
<text x="180" y="109" font-size="13" text-anchor="end" fill="currentColor">parseLenient, ITU</text>
<rect x="190" y="94" width="8.2" height="20" rx="3" fill="#4f8cff"/>
<text x="206.2" y="109" font-size="13" fill="currentColor">17 ns</text>
<text x="180" y="139" font-size="13" text-anchor="end" fill="currentColor">parseLenient, JDK</text>
<rect x="190" y="124" width="380.0" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="578.0" y="139" font-size="13" fill="currentColor">788 ns</text>
<text x="180" y="169" font-size="13" text-anchor="end" fill="currentColor">formatSeconds, ITU</text>
<rect x="190" y="154" width="7.7" height="20" rx="3" fill="#4f8cff"/>
<text x="205.7" y="169" font-size="13" fill="currentColor">16 ns</text>
<text x="180" y="199" font-size="13" text-anchor="end" fill="currentColor">formatSeconds, JDK</text>
<rect x="190" y="184" width="48.2" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="246.2" y="199" font-size="13" fill="currentColor">100 ns</text>
<text x="180" y="229" font-size="13" text-anchor="end" fill="currentColor">formatNanos, ITU</text>
<rect x="190" y="214" width="15.9" height="20" rx="3" fill="#4f8cff"/>
<text x="213.9" y="229" font-size="13" fill="currentColor">33 ns</text>
<text x="180" y="259" font-size="13" text-anchor="end" fill="currentColor">formatNanos, JDK</text>
<rect x="190" y="244" width="55.5" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="253.5" y="259" font-size="13" fill="currentColor">115 ns</text>
<text x="180" y="289" font-size="13" text-anchor="end" fill="currentColor">parseDuration, ITU</text>
<rect x="190" y="274" width="25.1" height="20" rx="3" fill="#4f8cff"/>
<text x="223.1" y="289" font-size="13" fill="currentColor">52 ns</text>
<text x="180" y="319" font-size="13" text-anchor="end" fill="currentColor">parseDuration, JDK</text>
<rect x="190" y="304" width="119.1" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="317.1" y="319" font-size="13" fill="currentColor">247 ns</text>
</svg>

I measured it with JMH on an i9-13900H laptop with JDK 25.0.4. The [full report](https://ethlo.github.io/date-time-wars/) has all the inputs, with error bars.

## Does it matter?

For one timestamp it doesn't matter, as half a microsecond is nothing. It can matter for a service that parses several timestamps in every request, or for a phone that parses thousands when it syncs.

But I mostly did it because I like this kind of work. I usually tell people to measure before they optimise, and to stop when it is fast enough, and then I should have stopped years ago.

## Keeping the numbers

I have tried to make this parser faster several times over the years. I measured each time and kept what helped, but I didn't keep the numbers. So I didn't know what I had already tried.

This time I wrote a log with every attempt and its numbers, also for the ones I didn't keep. It has a section called "Dead ends, do not retry without a new reason". For example, I tried to write the fields into the buffer as soon as they were parsed. It looked like an obvious improvement, but it made no difference.

I should have done this from the start.

## What makes it fast

The parser knows the format, so it can read the digits at fixed positions. If the input is 19 characters or more, it doesn't have to check the length for each field. Dates are converted to day counts with Ben Joffe's algorithm. When formatting, it writes two digits at a time from a table, directly into the caller's buffer.

`isValid` is hundreds of times faster than the JDK for invalid input. That is just because the JDK creates an exception with a stack trace, and ITU returns false.

## Where it is not faster

Formatting a duration takes about the same time as in the JDK, and for some inputs it is slower. This is also in the report.

ITU does less than the JDK as well. It has no locales, no patterns, and only the ISO calendar, so if you need those you should use something else. I have included `Instant.parse` in the benchmark, since it is the fastest one that is built in.

The benchmarks are in [date-time-wars](https://github.com/ethlo/date-time-wars), so you can run them on your own hardware.
