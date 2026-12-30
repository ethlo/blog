---
date: 2026-12-28
categories:
  - Gateway
  - AI
description: "I rewrote my gateway from Java to Rust in two days with AI agents, and used files recorded from the Java version to check that it does the same. It starts in 49 ms instead of 707."
thumb: assets/r7-rust/dashboard.png
share: assets/social/rewriting-r7-in-rust-with-the-java-version-as-the-spec.png
image: assets/thumbs/rewriting-r7-in-rust-with-the-java-version-as-the-spec.jpg
---

# Rewriting r7 in Rust, with the Java version as the spec

This week I replaced the Java version of r7, my HTTP gateway, with one in Rust. It starts in 49 ms instead of 707 ms, and has twice the throughput on the browser workload with the same two cores. The configuration files and journals still work as before.

<!-- more -->

I made r7 because I wanted a gateway that [remembers](a-gateway-that-remembers-every-request.md), with full auditing as a part of the design. It writes every exchange to a journal on local disk, either only the headers or the full bodies as well. Secret headers and query values are stored as keyed fingerprints. A separate program, the tailer, reads the journal and writes WARC and JSON lines, so it can be used in other tools.

All the configuration is in one `routes.yaml`, and r7 checks it strictly before it starts. The routing is fixed and there is no scripting, so it is easy to see where a request will go.

![r7 --validate-only refusing a routes.yaml with a misspelt option and a bad duration, with file, line and column for each](../assets/r7-rust/config-errors.png)

*A config with two mistakes. r7 refuses to start and shows file, line and column for both.*

## The Java version

The first r7 was written in Java on [Helidon Níma](why-r7-moved-from-undertow-to-helidon-nima.md), with one virtual thread per connection, on JDK 27. It did the job, and got as far as three betas. In the benchmark in October it had 2.3 to 2.9 times the throughput of cloud-gateway on the same two cores. With virtual threads I could write plain blocking code, so it was easy to read, and the plug-ins were plain Java classes.

I also learned a lot about what a gateway spends its time on. When I profiled plain GET requests in October, I saw that every blocking read started and cancelled a timer for the read timeout. I moved that to one thread that checks all of them, and CPU per request went down by 30%. The journal was also slow at first, with a p99 of more than a second under load. Writing a batch every 10 ms brought it down to 38.5 ms.

There were three problems I could not fix in my own code.

The first one is the scheduler in the JDK. When the gateway was saturated, new connections could wait 5 to 20 seconds before they started. New virtual threads are put in a shared queue, but each carrier thread empties its own local queue first, and that is where the socket wake-ups go. I posted a small reproducer to loom-dev and they confirmed the analysis, but a fix is not scheduled. There is a workaround with platform-thread pollers, but it costs 15 to 20% CPU per request.

The second is memory. The JVM uses about 100 MB before the first request, and under load the gateway used 270 to 304 MB. The third is startup, which was still 707 ms with an AOT cache and a plain classpath.

This doesn't matter much if you have one gateway per environment. It matters if you want to run it as a sidecar, run many small instances or scale to zero.

## First I decided not to do it

In early December I wrote a minimal proxy in Rust, 175 lines on hyper and tokio, to see how much there was to gain. It did about the same as a plain r7 route with the journal off, but had no route matching and no filters. A real r7 in Rust would have to be slower than this.

I ran it on two pinned cores with a fixed 15,000 requests per second:

| | CPU per request | Memory under load |
| --- | --- | --- |
| Rust proxy | 40 to 46 µs | 14 to 16 MB |
| nginx | 39 to 59 µs | |
| Java r7, API GET | 61 to 74 µs | 222 to 241 MB |
| Java r7, browser page | 90 to 97 µs | 222 to 241 MB |

*r7 with the journal off. This was in a cloud sandbox, so the numbers are only an indication.*

The Rust proxy and nginx used about the same, so it looked like most of the difference was in the r7 code and not in the JVM. A rewrite is also a lot of work for one person, and I would lose the plug-ins in Java, which I had promoted as an important feature. So I decided not to port it.

Two and a half weeks later I did it anyway. I build r7 with AI coding agents, and they have become so good that the language doesn't matter as much as it used to. I no longer think a rewrite like this takes a year of evenings, as long as there is a good plan and a way to check the result. The agents can also write a plug-in with tests in minutes, so having them in Java is not that important any more.

I still think Java looks prettier than Rust.

## Recording what the Java version does

To be able to check the Rust version I needed to know exactly what the Java version does. So before we wrote any Rust, I had the Java gateway record it as files, in a `compat/` directory in the repo:

- 391 configurations, with the exit code, the output of `--validate-only` and the effective configuration for each. They include every YAML snippet in the docs, generated ones for all the filters and predicates, and some hand-written edge cases.
- 187 HTTP scripts, with the request, the answer from the upstream, what the client got back, and what was written to the journal and the counters.
- Journals from the Java gateway, including some that are damaged.
- 13 files with test values for small functions, such as fingerprints, CIDR ranges, regexes and YAML parsing.

![How the golden files held the Rust port to the Java gateway's behaviour](../assets/r7-rust/golden-files.png)

The Rust tests compare with these files and fail if anything is different. At the end we also let the Java tailer read journals from the Rust gateway, and the output had to be identical to what it gives for the Java journals with the same traffic.

While doing this we found bugs in the Java version. We fixed those in Java first, recorded the files again, and then made Rust do the same. The tailer lost open exchanges when it was restarted. A repeated request body could keep a WARC file from ever being sealed, if it had a CDXJ index. The metrics lost the history for routes that had no requests since a restart, and the YAML parser crashed on a surrogate pair at a 1,024-character boundary. We also cleaned up the error messages for the configuration, so they have the same format and never show secrets.

## Two days

The design was approved on December 26, the Rust gateway had all the features on the evening of December 27, and on December 28 Java was removed from main. The Java code is still in the [`java` branch](https://github.com/ethlo/r7/tree/java).

I know two days sounds reckless for a gateway. The agents wrote the code, in eight steps, and I did the planning, the review and the decisions. Every pull request also had an automated code review. I would still not have trusted it without the recorded files, and that would be the same if people had written it. I wrote about [how I work with the agents](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

## What was difficult

The route configuration uses Java regular expressions, and the regex crate in Rust doesn't treat them the same way. For example, `\d` and `\w` only match ASCII in Java unless you ask for Unicode, and `(?i)` only works for ASCII letters. r7 now has its own parser for character classes that does what `java.util.regex.Pattern` does. We compared it with JDK 27 on 120,000 random patterns, and the differences that are left are listed in the [limitations](https://github.com/ethlo/r7/blob/main/design/limitations.md).

The old journals must still be readable, so the Rust version also has to write them the way Java did. That means it has its own version of `String.hashCode`, `URLDecoder` and `String.CASE_INSENSITIVE_ORDER`.

At one point the agents went too far with this, and started to copy how the Java libraries behave, such as how Helidon handles bytes and how a rate limiter rounds. I asked: "Why the obsession with matching Java libs. These are not Java spec'ed standards!" After that we only matched Java for the configuration, the journal and the answers r7 itself gives. For the rest we follow the RFCs, and accept what a well-maintained crate does.

I chose hyper for the HTTP parsing and didn't want to write my own, since bugs in a parser quickly become security problems. It handles six of the HTTP scripts differently from Helidon, for example when there is both a Content-Length and a Transfer-Encoding. Those are listed in the repo, and there is a test that fails if the list is no longer correct. It also sends all header names in lowercase, and I accepted that.

The first Rust version was actually slower than Java. It used 76 to 85 µs per API GET in the sandbox, and Java used 49. About a third of the time was memory allocation in glibc, and some of it was threads waking each other up. We changed to one single-threaded runtime per core with `SO_REUSEPORT`, and used mimalloc and fat LTO, and then it was down to 42. Profile-guided optimisation gave another 5 to 10%.

## What is different

- Plug-ins are Rust crates that are compiled into the binary, and no longer jars. You list them in a small file and build from the `r7-builder` image, a bit like xcaddy.
- The gateway deletes old journal segments itself, so there is only one binary and one image. A segment is kept until all the listed tailers have read it, and there is no default time limit.
- The log levels are set with `R7_LOG`, and `logback.xml` is gone.
- The JVM settings and the `r7_jvm_*` metrics are gone. There is a metric for resident memory instead.
- Settings that no longer had any effect are removed.
- There is no HTTP/2 for now. I don't think it helps much on the short hops around a gateway, but I will add it when someone needs gRPC.
- The servlet adapter was not ported.

To test the documentation for the plug-ins, I gave it to an agent that knew nothing about r7, and asked for a plug-in that serves static files. It worked on the first try and took about 25 minutes, but the agent had to look in the r7 source code to find some of the API. So we improved the docs and made a test harness and a project template. The next agent used the template to make an API key check in about 10 minutes, and six of those were waiting for Docker. It didn't need to look at the source.

## Results

I ran both versions in the same benchmark on December 28, on a dedicated machine with an Intel Core i5-12500, with SMT and turbo off. The gateway had two cores and 990 MB of memory, and nginx was the backend on a core of its own. Throughput is measured with wrk at saturation, and latency and CPU with wrk2 at 20,000 requests per second. The benchmark checks its own results and said PUBLISHABLE. The [full report](https://github.com/ethlo/r7/blob/main/docs/assets/benchmarks/20261228-110527/REPORT.md) is in the repo.

![Saturation throughput, Java r7 vs Rust r7](../assets/r7-rust/throughput.png)

*For the API GET it is the backend that is the limit for the Rust version, so r7 itself can do more.*

![p99 latency at 20,000 requests per second, Java r7 vs Rust r7](../assets/r7-rust/latency.png)

![Memory held, Java r7 vs Rust r7](../assets/r7-rust/memory.png)

| CPU per request | Java | Rust |
| --- | --- | --- |
| Browser page, journal off | 54.3 µs | 32.5 µs |
| API GET, journal off | 40.4 µs | 27.0 µs |
| Browser page, `METADATA` | 59.9 µs | 37.6 µs |
| API GET, `METADATA` | 47.1 µs | 30.8 µs |

The time from start to the first answer went from 707 ms to 49 ms, as the median of five. Memory when idle went from 99 MB to 11 MB.

![Startup to the first answer: 707 ms for Java r7, 49 ms for Rust r7](../assets/r7-rust/startup.png)

My goal was to beat nginx as a reverse proxy. On the browser page r7 adds 0.5 ms at p99 and nginx adds 0.4 ms. On the API GET nginx adds 0.3 ms, and for r7 it is too little to measure. After a while I decided that plus or minus 10% compared to nginx has no consequence, so I stopped there. I care more about what the journal costs, and with `METADATA` for every exchange that is 0.2 ms at p99.

The tailer also uses a lot less. I tested it in the sandbox with 400,000 exchanges to JSON lines. The Rust version used 11 to 13 µs of CPU per exchange and 17 MB of memory, and the Java version used 32 to 33 µs and 760 MB. The output was identical.

It is also less code. There are about 51,000 lines of Rust, including tests and fuzz targets, and there were about 94,000 lines of Java with its tests.

## Next

The Rust version has been running for three of my own sites since December 28. Next I will run it in a couple of staging environments with real traffic, and fix what we find there before 1.0.

![The r7 dashboard on the management port: requests, errors, journal disk and memory, traffic by status class, and every route in match order with its journal levels](../assets/r7-rust/dashboard.png)

*The dashboard of 1.0.0-beta.4 with three demo routes. One of them points at nothing, to show how errors look.*

The code is on [github.com/ethlo/r7](https://github.com/ethlo/r7), with the Apache 2.0 license.
