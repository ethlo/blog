---
date: 2026-12-28
categories:
  - Gateway
  - AI
description: "I rewrote my gateway from Java to Rust in two days with AI agents, held to the Java version by golden files. It starts in 49 ms instead of 707, and the port found bugs in the original."
thumb: assets/r7-rust/dashboard.png
share: assets/social/rewriting-r7-in-rust-with-the-java-version-as-the-spec.png
image: assets/thumbs/rewriting-r7-in-rust-with-the-java-version-as-the-spec.jpg
---

# Rewriting r7 in Rust, with the Java version as the spec

This week r7, my HTTP gateway, stopped being a Java program. The Rust version starts in 49 ms instead of 707 ms, and serves the browser workload at twice the throughput on the same two cores. No config file or journal broke on the way. I had first decided not to do it.

<!-- more -->

I wanted a gateway that [remembers](a-gateway-that-remembers-every-request.md), with full auditing built in from the start and not bolted onto a proxy made for something else. That is r7. It does three things:

- **The journal.** Every exchange is written to local disk: headers, and full bodies if you ask. Secret header and query values are stored as keyed fingerprints. A tailer ships the record as WARC and JSON lines to the tools you already run.
- **Clean configuration.** There is one `routes.yaml`, checked strictly before the gateway serves a single request.
- **Predictable routing.** It is fixed, and there is no scripting.

![r7 --validate-only refusing a routes.yaml with a misspelt option and a bad duration, with file, line and column for each](../assets/r7-rust/config-errors.png)

*A config with two mistakes. r7 refuses to start and names both, with file, line and column.*

## What the Java version got right

The first r7 was Java on [Helidon Níma](why-r7-moved-from-undertow-to-helidon-nima.md), with one virtual thread per connection, on JDK 27. It did the job. It reached three betas, and in October's benchmark it sustained 2.3 to 2.9 times the throughput of cloud-gateway on the same two cores. The request path was plain blocking code and easy to read. Plug-ins were plain Java classes.

It also taught me where a gateway spends its time. In October a profile of the plain GET path showed that every blocking read armed and cancelled a timer for the upstream read timeout. Moving that to one sweeper thread cut CPU per request by 30%. The first batch writer for the journal had a p99 above a second under load. Writing a batch every 10 ms brought it to 38.5 ms on the same pinned setup.

## Where it hit limits

Three limits stayed, and none of them were in my code.

- **The scheduler.** Under saturation, new connections waited 5 to 20 seconds to start. The cause is in the JDK. A new virtual thread goes to the ForkJoinPool's external queue, socket wake-ups go to each carrier's local queue, and a carrier empties its local queue before it looks elsewhere. I posted a plain-JDK reproducer to loom-dev and the analysis was confirmed there, but the fix is not scheduled. The workaround is platform-thread pollers, and it costs 15 to 20% CPU per request.
- **Memory.** The JVM holds about 100 MB before the first request. Under load the Java gateway held 270 to 304 MB.
- **Startup.** Even with an AOT cache and a plain classpath, the first answer took 707 ms.

None of that matters much for one gateway per environment. It matters for sidecars, for many small instances and for scaling to zero. It was not why I ported it, though. The scheduler issue was a good bug report and nothing more.

## A 175-line experiment said no

In early December I measured instead of guessing. I had a minimal Rust proxy on hyper and tokio, 175 lines. It did what a plain r7 route does with the journal off: pooled upstream connections, streamed bodies, and the hop-by-hop and forwarding headers. It had no route matching, no filters and no journal, so it was a lower bound for a Rust r7.

On two pinned cores at a fixed 15,000 requests per second:

| | CPU per request | Memory under load |
| --- | --- | --- |
| Rust proxy | 40 to 46 µs | 14 to 16 MB |
| nginx | 39 to 59 µs | |
| Java r7, API GET | 61 to 74 µs | 222 to 241 MB |
| Java r7, browser page | 90 to 97 µs | 222 to 241 MB |

*r7 with the journal off. Measured in a cloud sandbox, so indicative only. The final numbers below are from the dedicated benchmark machine.*

My conclusion was: don't port. nginx and the Rust proxy landed in the same place, so most of the gap looked like r7's own path and not the JVM. A rewrite is a lot for one person. It would also drop plug-ins in plain Java, which I had sold as a pillar.

Two and a half weeks later I did it anyway. The numbers were the same, but a rewrite had become cheap. I build r7 with AI coding agents, and they are now so strong that the language matters less than it used to. With the right plan, and a harness that checks the work, a full rewrite no longer takes a year of evenings.

The plug-ins did not have to go either. With a proper harness an agent writes a tested plug-in in minutes, in whatever language the gateway is written in.

For the record, I still think Java looks prettier than Rust.

## Golden files first

The port should do what the Java version did, so I needed that written down. Before any Rust, I had the Java gateway record what it does, as files in a `compat/` directory in the repo:

- **391 configuration cases.** They cover every YAML snippet in the docs, generated cases for every filter and predicate, and hand-written edge cases. Each records the exit code, the exact output of `--validate-only` and the effective configuration.
- **187 HTTP scripts.** Each has the raw request, the upstream's answer, what the client got back, the journal written and the counters it adds.
- **Journals** written by the Java gateway, also damaged ones: truncated, zeroed, bad CRC, never sealed.
- **13 vector files** for the small functions that decide a lot, such as fingerprints, CIDR ranges, regexes and YAML parsing.

![How the golden files held the Rust port to the Java gateway's behaviour](../assets/r7-rust/golden-files.png)

The Rust tests read every expected result and fail on any difference. The last journal test was end to end. The Java tailer reads journals written by the Rust gateway, and the output must be identical to what it makes from Java journals for the same traffic.

One rule made this work. When the files exposed a Java-ism, Java was fixed first, the golden files were made again, and Rust copied the fixed behaviour. So the port became a bug hunt in the original:

- The tailer lost open exchanges on restart.
- A repeated request body with a CDXJ index kept a WARC file from ever being sealed.
- The metrics registry dropped the history of routes with no request since a restart.
- The YAML parser crashed on a surrogate pair at a 1,024-character boundary.

Java's config error messages also got one format, and secrets never appear in them. All of it was fixed in Java before the Rust code matched it.

## Two days

I approved the design on December 26. The Rust gateway was feature complete on the evening of December 27, and Java left main on December 28. It lives on in the [`java` branch](https://github.com/ethlo/r7/tree/java).

That sounds reckless. The agents wrote the code, in eight milestones. I planned it, reviewed it and made the decisions, and every pull request also went through an automated code review.

The golden files made it safe. An agent cannot argue with a diff against what the Java gateway actually did, and neither can I. Without them I would not have trusted a two-day port by anyone, human or not. I wrote about [the rules behind that way of working](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

## What was hard

**Regular expressions.** Route configs use Java regex syntax, and a Rust regex crate reads the same pattern differently. `\d` and `\w` are ASCII in Java unless you ask for Unicode, `(?i)` folds ASCII only, and character classes nest and intersect. r7 now has its own character class parser that follows `java.util.regex.Pattern`. It was compared with JDK 27 on 120,000 random patterns. The few corners left are listed in the [limitations](https://github.com/ethlo/r7/blob/main/design/limitations.md).

**The journal format.** Existing journals must stay readable, so the Rust writer copies some very Java things. Shards are picked with `String.hashCode` and its bit spread. Attributes are the low byte of each UTF-16 unit. Query parameters are decoded the way `URLDecoder` does it, and names compare like `String.CASE_INSENSITIVE_ORDER`.

**Knowing what not to copy.** Early on I caught the port matching the quirks of Java libraries: Helidon's byte handling, a JWT library's fetch timings, a rate limiter's rounding. I asked: "Why the obsession with matching Java libs. These are not Java spec'ed standards!" After that the rule was narrower. Match Java exactly on configuration, the journal and r7's own HTTP answers. Everywhere else, follow the RFCs and accept what a well-maintained crate does.

**HTTP parsing.** I chose hyper over a hand-written parser, because parser bugs are security bugs. hyper reads six of the HTTP scripts differently from Helidon, for example a bare LF, or Content-Length beside Transfer-Encoding. All six are listed in the repo, and the test fails if one of them starts matching, so the list stays true. hyper also sends header names in lowercase. I accepted that, in both directions and in the journal.

**The first Rust version was slower than Java.** In the sandbox it used 76 to 85 µs per API GET, against 49 for Java. A third of the time was glibc malloc, and then there were wake-ups across threads. One single-threaded runtime per core with `SO_REUSEPORT` listeners, mimalloc and fat LTO brought it to 42. Profile-guided optimisation in the image build saved another 5 to 10%.

## What I left out

Some things had no meaning outside the JVM, and some were a chance to make r7 smaller.

- **Plug-in jars.** Rust plug-ins are crates compiled into the binary. You list them in a small file, build `FROM` the `r7-builder` image and get a normal r7 image out, in the style of xcaddy.
- **A separate reaper.** Retention moved into the gateway, so r7 is now one binary and one image. There is no default time to live. A journal segment is kept until every listed tailer has read it, since the record comes before disk space.
- **logback.xml.** Log levels come from one `R7_LOG` variable.
- **JVM settings and metrics.** The `r7_jvm_*` metrics and the poller mode switch are gone, and a resident memory metric replaced the heap figures.
- **Settings that did nothing.** Where a Java setting had no effect in the new design, I removed it.
- **HTTP/2.** The Rust gateway speaks HTTP/1.1. Both hops around a gateway are usually short, so HTTP/2 brings little there. It comes back when there is a real gRPC need.
- **The servlet adapter** was not ported.

I tested the plug-in docs on agents. The first got only the public documentation and was asked for a static-files plug-in. It worked on the first try, in about 25 minutes, but it had to read r7's source to find parts of the API. So I improved the docs and added a test harness and a project template. The second agent started from the template and built a tested API-key gate in about 10 minutes, six of them waiting on Docker. It read no source.

## The result, measured

Both gateways ran in one benchmark run on December 28, on my dedicated benchmark machine. It is an Intel Core i5-12500 with SMT and turbo off. The gateway was pinned to two cores with a 990 MB memory limit, and nginx was the backend on its own core.

Throughput is wrk at saturation. Latency and CPU are from wrk2 at a fixed 20,000 requests per second, free of coordinated omission. The verdict was PUBLISHABLE, and the [full report](https://github.com/ethlo/r7/blob/main/docs/assets/benchmarks/20261228-110527/REPORT.md) is in the repo.

![Saturation throughput, Java r7 vs Rust r7](../assets/r7-rust/throughput.png)

*The Rust figure for the API GET is the backend's limit, so its own ceiling is higher.*

![p99 latency at 20,000 requests per second, Java r7 vs Rust r7](../assets/r7-rust/latency.png)

![Memory held, Java r7 vs Rust r7](../assets/r7-rust/memory.png)

| CPU per request | Java | Rust |
| --- | --- | --- |
| Browser page, journal off | 54.3 µs | 32.5 µs |
| API GET, journal off | 40.4 µs | 27.0 µs |
| Browser page, `METADATA` | 59.9 µs | 37.6 µs |
| API GET, `METADATA` | 47.1 µs | 30.8 µs |

Startup to the first answer through a route went from 707 ms to 49 ms, median of five. Idle memory went from 99 MB to 11 MB.

![Startup to the first answer: 707 ms for Java r7, 49 ms for Rust r7](../assets/r7-rust/startup.png)

I set myself the goal of beating nginx as a reverse proxy. r7 adds 0.5 ms at p99 on the browser page and nothing measurable on the API GET. nginx adds 0.4 and 0.3 ms over its own baseline. Somewhere along the way I decided that plus or minus 10% against nginx has no consequence, and stopped tuning for it. The cost of the journal matters more. Recording every exchange at `METADATA` adds 0.2 ms at p99.

The tailer got cheaper too. I had it read 400,000 exchanges to JSON lines in the sandbox. The Rust tailer used 11 to 13 µs of CPU per exchange and 17 MB of memory. The Java tailer used 32 to 33 µs and 760 MB, for identical output.

There is also less code. About 51,000 lines of Rust, with tests and fuzz targets, replace about 94,000 lines of Java and its tests.

## What's next

The Rust r7 has served three of my own sites since December 28. Next it runs in a couple of staging environments with real traffic, and what they find gets fixed before 1.0. The product is the same. It just costs a lot less to run.

![The r7 dashboard on the management port: requests, errors, journal disk and memory, traffic by status class, and every route in match order with its journal levels](../assets/r7-rust/dashboard.png)

*The dashboard of 1.0.0-beta.4 with three demo routes. One of them points at nothing, to show how errors look.*

The code is Apache 2.0 at [github.com/ethlo/r7](https://github.com/ethlo/r7), and the Java version is still there on the `java` branch.
