---
date: 2026-10-02
categories:
  - Gateway
share: assets/social/why-r7-moved-from-undertow-to-helidon-nima.png
description: "I have replaced the HTTP server in r7, so that every request now runs on its own virtual thread, including the call to the upstream. This was five months into the project, and a week and a half before the first beta."
---

# Why r7 moved from Undertow to Helidon Níma

I have replaced the HTTP server in r7, so that every request now runs on its own virtual thread, including the call to the upstream. This was five months into the project, and a week and a half before the first beta.

<!-- more -->

r7 started on Undertow. It is a good server, and I didn't have any bugs or performance problems that forced me to change.

I just liked the way Helidon Níma works better. When every request has its own virtual thread, the code can be written in the order things happen. It reads the request, runs the filters, calls the upstream and writes the response. It can block while it waits, since a blocked virtual thread costs almost nothing.

So there are no worker pools to configure, and the request is not moved between an I/O thread and a worker. There is no reactive code either. I have written a gateway on a reactive stack before, and the stack traces tell you very little about what your code was doing. Debugging it is a pain in the neck.

This matters because others should be able to write their own filters. A filter is plain Java that runs on the thread for the request, so if it blocks, it only blocks that request. I think that is worth more than a few percent of performance.

## What it took

It was less work than I feared. I had already changed the request guards and the tests so they didn't depend on the server, and then I could run the end-to-end tests with both. When they passed on Helidon I removed Undertow and the settings that belonged to it, which were the read timeout, the proxy client and the "advanced" block.

I would normally question a change like this so late. But after the first beta there could be people using the old settings, so it was easier to do it now.
