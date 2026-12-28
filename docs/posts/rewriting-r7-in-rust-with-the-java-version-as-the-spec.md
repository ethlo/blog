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

This week r7, my HTTP gateway, stopped being a Java program. The Rust version replaced it on main, starts in 49 ms instead of 707 ms, and serves the browser workload at twice the throughput on the same two cores. This post is about how I got there without breaking a single config file or journal, and why I first decided not to do it.

<!-- more -->

r7 exists because I wanted a gateway that [remembers](a-gateway-that-remembers-every-request.md). Every exchange that passes through it goes on record: headers, and full bodies if you ask, written to a local journal with secret header and query values stored as keyed fingerprints. A tailer ships that record as WARC and JSON lines into the tools you already run. Around that sits one `routes.yaml`, checked strictly before the gateway serves a single request, and routing that is fixed and predictable. No scripting. Those three things, the journal, clean configuration and predictable routing, are the whole product.

![r7 --validate-only refusing a routes.yaml with a misspelt option and a bad duration, with file, line and column for each](../assets/r7-rust/config-errors.png)

*A config with two mistakes. r7 refuses to start and names both, with file, line and column.*

I started r7 because I wanted a clean, strong solution with full auditing built in. Not an afterthought bolted onto a proxy that was designed for something else.

## What the Java version got right

The first r7 was Java on [Helidon Níma](why-r7-moved-from-undertow-to-helidon-nima.md), one virtual thread per connection, on JDK 27. It did the job. It reached three betas, and in October's benchmark it sustained 2.3 to 2.9 times the throughput of cloud-gateway on the same two cores. Writing blocking code on virtual threads made the request path easy to read, and plug-ins were plain Java classes implementing stage interfaces.

It also taught me where the cost of a gateway really is. A profile of the plain GET path in October showed that the upstream read timeout armed and cancelled a scheduler timer for every blocking read. Moving that to one sweeper thread cut CPU per request by 30%. The journal's first batch writer had a p99 above a second under load; batching writes every 10 ms brought it to 38.5 ms on the same pinned setup.

## Where it hit limits

Three limits stayed, and none of them were in my code.

- **The scheduler.** Under saturation, new connections sat unstarted for 5 to 20 seconds. The cause is in the JDK: a new virtual thread is always submitted to the ForkJoinPool's external queue, while socket wake-ups go to each carrier's local queue, and a carrier drains its local queue fully before it looks elsewhere. I wrote a plain-JDK reproducer and posted it to loom-dev, and the analysis was confirmed there, but the fix is not scheduled. The workaround, platform-thread pollers, costs 15 to 20% CPU per request.
- **Memory.** The JVM holds about 100 MB before the first request: metaspace, code cache, the AOT cache, GC structures, thread stacks. Under load the Java gateway held 270 to 304 MB.
- **Startup.** With an AOT cache and a plain classpath, the Java gateway still needed 707 ms to its first answer.

None of that matters much for one gateway per environment. It matters for sidecars, for many small instances, and for scaling to zero. And none of it decided the port. The scheduler issue in particular was a good story and a good bug report, nothing more.

## A 175-line experiment, and the advice not to port

In early December I measured instead of guessing. A minimal Rust proxy on hyper and tokio, 175 lines, did what a plain r7 route does with the journal off: pooled keep-alive upstream connections, streamed bodies, hop-by-hop and forwarding headers handled. No route matching, no filters, no journal. A lower bound for a Rust r7, not a Rust r7.

On two pinned cores at a fixed 15,000 requests per second, it used 40 to 46 µs of CPU per request. nginx on the same cores used 39 to 59. Java r7 with the journal off used 61 to 74 on the API GET and 90 to 97 on the browser page. Memory under load was 14 to 16 MB for the Rust proxy and 222 to 241 MB for r7.

The conclusion at the time was: don't port. nginx and the Rust proxy landed in the same place, so most of the CPU gap looked like r7's own path rather than the JVM. A rewrite is a lot for one person, and it would drop the extension model I had sold as a pillar: plug-ins in plain Java.

Two and a half weeks later I did it anyway. What changed was not the numbers but the cost side of the argument. I build r7 with AI coding agents, and they have become so strong that the implementation language matters less than it used to. A full rewrite is no longer a year of one person's evenings if the plan is right and the work is checked by a harness. And the extension pillar did not have to die with Java: with a proper plug-in harness, an agent writes a tested plug-in in minutes, in whatever language the gateway is written in. For the record, I still think Java looks prettier than Rust.

The experiment's numbers came from a cloud sandbox and were indicative. The final numbers below come from the dedicated benchmark machine.

## Java as the spec: golden files first

A port at parity needs a definition of parity. Before writing any Rust, I had the Java gateway write down what it does, as files, into a `compat/` directory in the repo:

- **391 configuration cases**: every YAML snippet in the docs, generated schema cases for every filter and predicate, and hand-written edge cases. Each records the exit code, the exact stdout and stderr of `--validate-only`, and the effective configuration.
- **187 HTTP scripts**: raw requests, the upstream's answers, what the client got back, the journal written, and the counters each script adds.
- **Journals** written by the Java gateway, including damaged ones: truncated, zeroed, bad CRC, never sealed.
- **13 vector files** for the small functions that decide a lot: fingerprints, CIDR ranges, redacted queries, target URLs, regexes, YAML parsing and binding.

![How the golden files held the Rust port to the Java gateway's behaviour](../assets/r7-rust/golden-files.png)

The Rust tests read every expected result and fail on any difference, naming the file and showing both versions. The final journal gate was end to end: the Java tailer reads journals written by the Rust gateway and must produce output identical to what it produces from the Java gateway's journals for the same traffic.

One rule made this work: when the corpus exposed a Java-ism, Java was fixed first, the golden files regenerated, and Rust then copied the fixed behaviour. That turned the port into a bug hunt in the original. The tailer lost open exchanges on restart. A repeated request body with a CDXJ index kept a WARC file from ever being sealed. The metrics registry dropped the history of routes that had no request since a restart. The YAML parser crashed on a surrogate pair at a 1,024-character boundary. Java config error messages now all have one format, and secrets never appear in them. All of that was fixed in Java before the Rust code matched it.

The port ran as eight milestones: compat harness, config, data plane, journal writer, management port, tailer, images and plug-ins, cutover. The design was approved on December 26. The Rust gateway was feature complete on the evening of December 27, and Java left main on December 28. It lives on in the [`java` branch](https://github.com/ethlo/r7/tree/java).

Two days for a rewrite of a gateway sounds reckless, so here is how. The port was written by AI coding agents. I planned it, reviewed it and made the decisions; the agents wrote the code, milestone by milestone, and every pull request also went through an automated code review. The golden files are what made that safe. An agent cannot argue with a diff against what the Java gateway actually did, and neither can I. Without the corpus I would not have trusted a two-day port by anyone, human or not. I wrote about [the rules behind that way of working](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

## What was hard

**Regular expressions.** Route configs use Java regex syntax, and a Rust regex crate does not mean the same thing: `\d` and `\w` are ASCII in Java unless you ask for Unicode, `(?i)` folds ASCII only, character classes nest and intersect. r7 now carries a character class parser that follows `java.util.regex.Pattern`, compared against JDK 27 on 120,000 random patterns. The few remaining corners are listed in the [limitations](https://github.com/ethlo/r7/blob/main/design/limitations.md).

**The journal format is a contract.** Shard selection uses Java's `String.hashCode` with its bit spread. Attributes were written as the low byte of each UTF-16 unit. Query parameters are decoded the way `URLDecoder` decodes them, and names compare the way `String.CASE_INSENSITIVE_ORDER` compares. The Rust writer reproduces all of it, because existing journals must stay readable.

**Knowing what not to copy.** Early on I caught the port matching the quirks of Java libraries: Helidon's byte handling, a JWT library's fetch timings, a rate limiter's rounding. I asked: "Why the obsession with matching Java libs. These are not Java spec'ed standards!" From then on the rule was narrower. Match Java exactly on configuration, the journal and r7's own HTTP answers. Everywhere else, follow the RFCs and accept what a well-maintained crate does.

**HTTP parsing.** I chose hyper to parse requests and upstream responses rather than a hand-written codec, because parser bugs are security bugs. hyper reads six of the HTTP scripts differently from Helidon: chunk extensions and trailers, Content-Length beside Transfer-Encoding, a repeated identical Content-Length, a fragment in the target, a bare LF, Transfer-Encoding in HTTP/1.0. Those six are listed in the repo, and the test fails if one of them starts matching, so the list stays true. hyper also sends header names in lowercase. I accepted that, in both directions and in the journal.

**The first Rust data plane was slower than Java.** In the sandbox it used 76 to 85 µs per API GET, against 49 for Java. A profile showed glibc malloc taking about a third of the time, plus wake-ups across threads. One single-threaded runtime per core with `SO_REUSEPORT` listeners, mimalloc and fat LTO brought it to 42. Profile-guided optimisation in the image build saved another 5 to 10%.

## What I left out

Parity was the goal for configuration and data, not for every moving part. Some things had no meaning outside the JVM, and some were a chance to make r7 smaller.

- **Plug-in jars.** Java plug-ins were jars on a classpath. Rust plug-ins are crates compiled into the binary. An `r7-builder` image does the assembly, in the style of xcaddy: you list your plug-in crates in a small file, build `FROM` the builder, and get a normal r7 image out. To check the docs were enough, I gave an agent with no prior context only the public documentation and asked for a static-files plug-in. It worked on the first try, in about 25 minutes, but it had to read r7's source to find parts of the API. That went into the docs, a test harness and a project template. The second agent started from the template and built a tested API-key gate in about 10 minutes, six of them waiting on Docker, without reading any source.
- **A separate reaper.** Retention moved into the gateway, so r7 is now one binary and one image. There is no default time to live: a journal segment is kept until every listed tailer has read it. The record comes before disk space.
- **logback.xml.** Log levels come from one `R7_LOG` variable.
- **JVM settings and metrics.** The `r7_jvm_*` metrics and the poller mode switch are gone, and a resident memory metric replaced the heap figures.
- **Settings that did nothing.** Where a Java setting had no effect in the new design, it was removed rather than accepted and ignored.
- **HTTP/2.** The Rust gateway speaks HTTP/1.1. Both hops around a gateway are usually short, so HTTP/2 brings little there. It comes back when there is a real gRPC need, designed as one piece: h2c from clients, h2 upstream and trailers.
- **The servlet adapter** was not ported.

## The result, measured

Both gateways ran in one benchmark run on December 28, on my dedicated benchmark machine: an Intel Core i5-12500 with SMT and turbo off, the gateway pinned to two cores under a 990 MB memory limit, nginx as the backend on its own core. Throughput is wrk's saturation figure; latency and CPU are wrk2's at a fixed 20,000 requests per second, free of coordinated omission. The verdict was PUBLISHABLE, and the [full report](https://github.com/ethlo/r7/blob/main/docs/assets/benchmarks/20261228-110527/REPORT.md) is in the repo.

![Saturation throughput, Java r7 vs Rust r7](../assets/r7-rust/throughput.png)

![p99 latency at 20,000 requests per second, Java r7 vs Rust r7](../assets/r7-rust/latency.png)

![Memory held, Java r7 vs Rust r7](../assets/r7-rust/memory.png)

CPU per request at 20,000 requests per second fell from 54.3 to 32.5 µs on the browser page and from 40.4 to 27.0 µs on the API GET, journal off. With `METADATA`, 59.9 to 37.6 and 47.1 to 30.8.

The Rust API GET figure is the backend's limit, so its own ceiling is higher. Startup to the first answer through a route went from 707 ms to 49 ms, median of five. Idle memory went from 99 MB held to 11 MB.

![Startup to the first answer: 707 ms for Java r7, 49 ms for Rust r7](../assets/r7-rust/startup.png)

Against nginx as a reverse proxy, the question that drove the port's performance work, r7 adds 0.5 ms at p99 on the browser page and nothing measurable on the API GET. nginx itself adds 0.4 and 0.3 ms over its own baseline. I set myself the goal of beating nginx. Somewhere along the way I decided that plus or minus 10% against nginx has no consequence, and stopped tuning for parity's sake. The journal's cost matters more than the last few percent of plain proxying: recording every exchange at `METADATA` adds 0.2 ms at p99.

The tailer moved too. Reading 400,000 exchanges to JSON lines in the sandbox, the Rust tailer used 11 to 13 µs of CPU per exchange and 17 MB of memory. The Java tailer used 32 to 33 µs and 760 MB, for identical output.

The code got smaller as well: about 51,000 lines of Rust, tests and fuzz targets included, replace about 94,000 lines of Java and its tests.

## What's next

The Rust r7 has served three of my own sites since December 28. Next it runs in a couple of staging environments with real traffic, and what they find gets fixed before 1.0. The product does not change: every exchange on record, one configuration file checked before it serves, routing you can predict. It just costs a lot less to run.

![The r7 dashboard on the management port: requests, errors, journal disk and memory, traffic by status class, and every route in match order with its journal levels](../assets/r7-rust/dashboard.png)

*The dashboard of 1.0.0-beta.4 with three demo routes. One of them points at nothing, to show how errors look.*

The code is Apache 2.0 at [github.com/ethlo/r7](https://github.com/ethlo/r7), and the Java version stays readable on the `java` branch.
