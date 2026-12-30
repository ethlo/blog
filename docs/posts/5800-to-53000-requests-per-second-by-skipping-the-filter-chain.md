---
date: 2025-09-19
categories:
  - Java
  - Spring
  - Performance
share: assets/social/5800-to-53000-requests-per-second-by-skipping-the-filter-chain.png
description: "I made a Spring endpoint nine times faster this week, by skipping most of the filters. That includes the security filters, so you have to be careful with it."
image: assets/thumbs/5800-to-53000-requests-per-second-by-skipping-the-filter-chain.jpg
---

# 5,800 to 53,000 req/s by skipping the filter chain

I made a Spring endpoint nine times faster this week, by skipping most of the filters. That includes the security filters, so you have to be careful with it.

<!-- more -->

A minimal echo endpoint with standard Spring MVC gave 5,800 requests per second. The same endpoint with my fast path gave 53,000. I measured it in a real application with several hundred mappings.

<svg viewBox="0 0 680 98" role="img" aria-label="Echo endpoint, requests per second. Higher is better." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">Echo endpoint, requests per second. Higher is better.</text>
<text x="180" y="49" font-size="13" text-anchor="end" fill="currentColor">Standard Spring MVC</text>
<rect x="190" y="34" width="41.6" height="20" rx="3" fill="currentColor" opacity="0.35"/>
<text x="239.6" y="49" font-size="13" text-anchor="start" fill="currentColor">5,800</text>
<text x="180" y="79" font-size="13" text-anchor="end" fill="currentColor">Fast path</text>
<rect x="190" y="64" width="380.0" height="20" rx="3" fill="#4f8cff"/>
<text x="578.0" y="79" font-size="13" text-anchor="start" fill="currentColor">53,000</text>
</svg>

So for a simple endpoint, about nine tenths of the time is spent before your code runs. The request goes through every servlet filter. The security filter chain parses the same path again for each pattern it has, and then the `DispatcherServlet` has to find the handler. With hundreds of mappings and a long list of security patterns this takes a lot more time than the echo itself.

## What the library does

[spring-mvc-fastpath](https://github.com/ethlo/spring-mvc-fastpath) is a Spring Boot starter. You mark the endpoints that need to be fast:

```java
@MvcAccelerator
@GetMapping("/echo")
public String echo(@RequestParam String value)
{
    return value;
}
```

These requests don't go through the `DispatcherServlet`, and they only run the filters you list:

```yaml
mvc:
  accelerator:
    fast-filter-chain:
      mode: ANNOTATED
      fail-if-filter-missing: true
      included-filters:
        - com.example.filters.MyCustomLoggingFilter
```

There is also a request matcher that caches the parsed path during a request, so the security chain doesn't have to parse it again for every pattern. You can use that one by itself, and it is safe.

## Security

If you don't list a filter it does not run. So if you forget the one that does authentication, the endpoint is open, and you will not get any warning. This is the first thing in the README. `fail-if-filter-missing` is on by default, so the application will not start if there is a typo in a class name, but it can't help you if you forget the filter altogether.

I normally say no to shortcuts around security, and this is one. For most endpoints it is not worth it. If the handler does a database call, the time spent in the framework is only a small part of the request. It is for the few endpoints that are called all the time and do almost nothing.

We don't use it in production, and I am not sure we should.
