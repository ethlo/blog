---
date: 2026-09-30
categories:
  - Gateway
  - Security
share: assets/social/rate-limit-ipv6-by-the-64-not-the-address.png
description: "The rate limiter in my gateway did nothing for IPv6 clients. I wrote it myself, and I should have known better."
image: assets/thumbs/rate-limit-ipv6-by-the-64-not-the-address.jpg
---

# Rate limit IPv6 by the /64, not the address

The rate limiter in my gateway did nothing for IPv6 clients. I wrote it myself, and I should have known better.

<!-- more -->

The limiter in r7 has a token bucket for each client, and I used the IP address as the client. That works for IPv4, where one address is usually one client, or one office behind NAT.

With IPv6 a subscriber normally gets a whole /64. That is 2⁶⁴ addresses, about 18 quintillion, and they can use any of them. So a client can use a new address for every request, and get a new, full bucket each time.

<svg viewBox="0 0 680 130" role="img" aria-label="An IPv6 address split into the 64 bits the provider assigns and the 64 bits the client picks" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">An IPv6 address. Documentation prefix, not a real one.</text>
<rect x="0" y="34" width="336" height="44" rx="4" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<rect x="344" y="34" width="336" height="44" rx="4" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.4"/>
<text x="168" y="62" font-size="17" text-anchor="middle" fill="currentColor" font-family="monospace">2001:0db8:1234:5678</text>
<text x="512" y="62" font-size="17" text-anchor="middle" fill="currentColor" font-family="monospace">xxxx:xxxx:xxxx:xxxx</text>
<text x="168" y="100" font-size="13" text-anchor="middle" fill="currentColor">64 bits from the provider</text>
<text x="512" y="100" font-size="13" text-anchor="middle" fill="currentColor">64 bits the client picks</text>
<text x="168" y="120" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.7">one subscriber, and now one bucket</text>
<text x="512" y="120" font-size="12" text-anchor="middle" fill="currentColor" opacity="0.7">was one bucket per value</text>
</svg>

It is actually worse than having no limit. The buckets are kept in memory, up to `max_buckets`. So the same client will also fill the table, and push out the buckets for everyone else.

This is kinda humiliating, as I have known for years how IPv6 addresses are handed out. I just did it the way I have always done it for IPv4, without thinking.

## The fix

For IPv6 the limiter now uses the first 64 bits of the address. For IPv4 it still uses the full address.

```yaml
rate_limiter:
  capacity: 100
  refill_tokens: 100
  refill_period: 1s
  ipv6_prefix_length: 64
```

The default is 64, so you don't have to set it. You can use 56 or 48 if you see providers that give more than a /64 to each customer.

It was fixed before the first beta. If you have your own rate limiter, you should check what it uses as the key.
