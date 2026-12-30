---
date: 2026-10-13
categories:
  - Gateway
  - Performance
share: assets/social/my-own-benchmark-refused-to-publish-my-numbers.png
description: "I made a benchmark that checks if its own results are good enough to be published. On the run I wanted to publish, it said no."
image: assets/thumbs/my-own-benchmark-refused-to-publish-my-numbers.jpg
---

# My own benchmark refused to publish my numbers

I made a benchmark that checks if its own results are good enough to be published. On the run I wanted to publish, it said no.

<!-- more -->

I don't trust gateway benchmarks much, and that includes my own. It is easy to get a nice number if you run the load generator on the same cores as the gateway, leave turbo on, and pick the best run. But then nobody can reproduce it, and neither can you.

The benchmark for [r7](https://github.com/ethlo/r7) is one command. It uses the published image, by digest, so I can't use something I built on my laptop. wrk and wrk2 are built from pinned commits. Before it starts it turns off SMT and turbo, sets the `performance` governor, and moves all other processes to separate cores. nginx is the backend, and nginx, the gateway and the load generator have their own cores. I use wrk to find the maximum throughput, and wrk2 to measure the p99 at a fixed rate, without coordinated omission.

It compares with two baselines. One is without a gateway, and shows the total cost of having one. The other is r7 with no filters and no journal, and I use that to see what a filter or a journal level costs.

Every report starts with PUBLISHABLE or NOT PUBLISHABLE. It will not be publishable if there are uncommitted changes, if some of the tuning failed, if a run is missing, or if the backend is not at least 10% faster than all the r7 results.

## The run of 11 October

This one was NOT PUBLISHABLE. My first thought was that the benchmark was wrong, but I read the reasons, and there were three:

- nginx as a gateway was as fast as the backend, so the number was really the limit of the backend.
- Spring Cloud Gateway could not handle the fixed 20,000 requests per second at all.
- r7 could not handle that rate either for the browser page with full journaling. The maximum there is 14,900.

<svg viewBox="0 0 680 128" role="img" aria-label="API GET, saturation in requests per second on two cores." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">API GET, saturation in requests per second on two cores.</text>
<text x="120" y="49" font-size="13" text-anchor="end" fill="currentColor">nginx</text>
<rect x="130" y="34" width="330.0" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="468.0" y="49" font-size="13" text-anchor="start" fill="currentColor">60,300, the backend's limit</text>
<text x="120" y="79" font-size="13" text-anchor="end" fill="currentColor">r7</text>
<rect x="130" y="64" width="238.6" height="20" rx="3" fill="#4f8cff"/>
<text x="376.6" y="79" font-size="13" text-anchor="start" fill="currentColor">43,600</text>
<text x="120" y="109" font-size="13" text-anchor="end" fill="currentColor">cloud-gateway</text>
<rect x="130" y="94" width="101.8" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="239.8" y="109" font-size="13" text-anchor="start" fill="currentColor">18,600</text>
</svg>

*The number for nginx is the limit of the backend, which was the first of the three reasons.*

I don't think any of these are measuring errors. If a gateway can't handle the rate, that is a result, and I would want to know it. I did not enjoy that one of them was about r7.

But with the rule I had written, they were errors. I could either publish it anyway with an explanation, or change the rule and show both results.

I changed the rule. These cases are now shown as results in the report, and the run doesn't fail because of them. The page I published has the original report with NOT PUBLISHABLE at the top, and also the new verdict for the same result files.

## Is that cheating?

I can see that it looks like it, since I changed the rule when it stopped me. I don't think it is, because the numbers are the same and you can read both verdicts. But I only found the problem with the rule because I wanted to publish that run. I hope I would have looked just as carefully if it had said PUBLISHABLE for a bad one.

All the numbers are from one run. Each throughput number has the spread of its three repeats, and if a difference is smaller than that it doesn't mean anything. Everything is on the [benchmark page](https://r7.ethlo.com/benchmarks/).
