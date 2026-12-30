---
date: 2019-08-16
categories:
  - Java
  - Performance
share: assets/social/a-stopwatch-you-can-leave-on-in-production.png
image: assets/thumbs/a-stopwatch-you-can-leave-on-in-production.jpg
description: "I like profilers, but I can't use one in production, and that is often where I need it. So I made a stopwatch that I can leave in the code."
---

# A stopwatch you can leave on in production

I like profilers, but I can't use one in production, and that is often where I need it. So I made a stopwatch that I can leave in the code.

<!-- more -->

A profiler can show you things you didn't think of, but it also slows down the application, and that affects what you measure. You don't want to attach one to a live system just because an export is slow.

What I can do in production is to take the time before and after each step, add it up and print it. [Chronograph](https://github.com/ethlo/chronograph) does that, with a name for each step:

```java
final Chronograph chronograph = Chronograph.create();
chronograph.timed("lookup", this::lookup);
chronograph.timed("transform", this::transform);
System.out.println(chronograph.prettyPrint());
```

The same task can be timed many times, and you get the average, the total, the count and the percentage of the whole:

```text
--------------------------------------------------------------------------------
| Task                  | Average      | Total        | Invocations   | %      |
--------------------------------------------------------------------------------
| lookup                |    188.88 μs |     37.048 s |       196,143 |  79.7% |
| transform             |     32.62 μs |      6.398 s |       196,143 |  13.8% |
| sort                  |    306.97 ms |    306.97 ms |             1 |   0.7% |
| xml                   |     16.68 ms |     16.68 ms |             1 |   0.0% |
| serializing           |      1.677 s |      1.677 s |             1 |   3.6% |
| gzip-compressing      |      1.043 s |      1.043 s |             1 |   2.2% |
--------------------------------------------------------------------------------
| Total: 46.489 s                                                              |
--------------------------------------------------------------------------------
```

Here you can see that `lookup` only takes 189 microseconds, but it is done 196,143 times, so it is 37 of the 46 seconds. The sort and the gzip take much longer each time, but they are only done once, so they hardly matter.

A profiler would have found this too. But I can write this table to the log, and turn it on with a setting when someone complains.

## Limitations

It only measures the steps I have added. If the time is spent somewhere else, you only see that the sum is less than the total, and not why. A profiler doesn't have that problem.

![Chronograph output with nested tasks and overhead rows](../assets/chronograph/nested-2025.png)

*Added later: output from February 2025. Tasks can be nested now, and the time that is not covered by a task is shown as `<overhead>`. Here that is 300 of the 516 ms in the request.*

`System.nanoTime()` has nanosecond resolution, but it is not that precise. It doesn't matter for steps that take microseconds or more, but for real micro-benchmarks you should use JMH.
