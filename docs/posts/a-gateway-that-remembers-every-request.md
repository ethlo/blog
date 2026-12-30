---
date: 2026-10-12
categories:
  - Gateway
share: assets/social/a-gateway-that-remembers-every-request.png
image: assets/thumbs/a-gateway-that-remembers-every-request.jpg
description: "r7 is my new gateway. It can record every request with the full body, and for API calls that costs about a third of the throughput. I think that is worth it."
---

# A gateway that remembers every request

I have made a new gateway that can record every request with the full body. It costs about a third of the throughput, and I think that is worth it.

<!-- more -->

I have been asked many times what a client actually sent us. It is usually when we get a new client, and even more when it is a client's client, and nobody in the meeting knows what their system sends. One side says the request was correct and the other says it was not. If it is recorded you can check it in a minute.

I have had this since 2023 in [cloud-gateway](https://github.com/ethlo/cloud-gateway), which is built on Spring Cloud Gateway. It works, but there are two things I don't like.

The first is the configuration, since Spring accepts anything. You can write `foo.bar=baz` and it starts without a warning, so you don't know if a setting is used at all. If a filter name is misspelled, you find out when a request fails.

The second is that recording makes the requests slower.

## What r7 does differently

[r7](https://github.com/ethlo/r7) has one `routes.yaml`, and it is checked before it accepts any requests. If there are unknown keys, misspelled filters, bad regular expressions or missing variables it will not start, and you get a message about what is wrong. If you make a mistake when changing the config for a running gateway, the change is rejected and it continues with the old routes.

![The r7 status page with one row per route](../assets/gateway/r7-overview.png)

*The status page, here with demo routes. The last column shows the journal level per route.*

```yaml
routes:
  - id: api
    match:
      - PathPrefix:
          prefix: /api
    upstream:
      targets:
        - url: http://backend:8080
    journal:
      request:
        level: FULL
      response:
        level: FULL
```

The journal is written to memory-mapped files on local disk, so the client doesn't have to wait for a network call. A separate process, the tailer, reads the files afterwards and sends them on as JSON lines or as WARC, the format used by web archives. Secret headers and query values are stored as fingerprints.

## What it costs

I measured it on two cores, compared to the same gateway with the journal off:

| Journal level | Throughput lost |
|---|---:|
| `METADATA` | 4 to 14% |
| `HEADERS` | 21 to 25% |
| `FULL` | 34 to 54% |

<svg viewBox="0 0 680 144" role="img" aria-label="Throughput lost per journal level" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">Throughput lost per journal level, percent. Lowest to highest across the scenarios.</text>
<text x="100" y="49" font-size="13" text-anchor="end" fill="currentColor">METADATA</text>
<rect x="110" y="34" width="480.0" height="20" rx="3" fill="currentColor" opacity="0.08"/>
<rect x="142.0" y="34" width="80.0" height="20" rx="3" fill="#4f8cff"/>
<text x="230.0" y="49" font-size="13" text-anchor="start" fill="currentColor">4 to 14%</text>
<text x="100" y="79" font-size="13" text-anchor="end" fill="currentColor">HEADERS</text>
<rect x="110" y="64" width="480.0" height="20" rx="3" fill="currentColor" opacity="0.08"/>
<rect x="278.0" y="64" width="32.0" height="20" rx="3" fill="#4f8cff"/>
<text x="318.0" y="79" font-size="13" text-anchor="start" fill="currentColor">21 to 25%</text>
<text x="100" y="109" font-size="13" text-anchor="end" fill="currentColor">FULL</text>
<rect x="110" y="94" width="480.0" height="20" rx="3" fill="currentColor" opacity="0.08"/>
<rect x="382.0" y="94" width="160.0" height="20" rx="3" fill="#4f8cff"/>
<text x="550.0" y="109" font-size="13" text-anchor="start" fill="currentColor">34 to 54%</text>
<text x="110.0" y="136" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">0%</text>
<text x="270.0" y="136" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">20%</text>
<text x="430.0" y="136" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">40%</text>
<text x="590.0" y="136" font-size="11" text-anchor="middle" fill="currentColor" opacity="0.6">60%</text>
</svg>

The 54% is for a browser page, where 8 KB of HTML is recorded for every request. For API calls `FULL` costs about a third of the throughput, and adds about 1.5 ms at p99 with 20,000 requests per second.

I would only use `FULL` on the routes where I need it, and record the headers or nothing on the others. You can set it for each route, and it can also record more when a response fails.

## Status

On the same two cores r7 has 2.3 to 2.9 times the throughput of cloud-gateway. nginx is a lot faster than both, and r7 adds about 2 ms at p99 compared to it. So if you only need a reverse proxy you should use nginx.

r7 is pre-release. It doesn't terminate TLS and it has no scripting language, and both are on purpose.
