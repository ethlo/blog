---
date: 2019-10-01
categories:
  - Java
  - Spring
share: assets/social/scripts-inside-a-running-jvm.png
description: "Every client wants some small thing that no other client wants. It is usually only a few lines of code, but it doesn't belong in the main code base."
---

# Scripts inside a running JVM

Every client wants some small thing that no other client wants. It is usually only a few lines of code, but it doesn't belong in the main code base.

<!-- more -->

For example, one client needs three API calls to be done as one, in the same transaction. Another needs a report that is too heavy and too special to be a normal feature. If we add all of these to the core it fills up with special cases, but if we say no the integration is delayed.

So I made [Lamebda](https://github.com/ethlo/lamebda), a plugin system for Spring applications. You put a project folder next to the running application, with source files in Groovy or Java:

```groovy
@RestController
class MyController {
    @GetMapping("/my/{id}")
    def get(@PathVariable("id") int id) {
        return [requested: id]
    }
}
```

The application compiles it, loads it and makes it available under its own path. The script runs inside the JVM, so it can call the same services as the core does, in the same transaction. If the integration was a separate application using HTTP, you could not do several calls where either all or none of them are saved.

We use it for batching, for transactions that need several calls, and for services behind complex and heavy reports. The custom code can be changed every week, and we don't have to release the core for it.

## How isolated is it?

It is less isolated than it looks. The code is not in the main repository, but it runs in the same process, with the same database and the same memory. So a bad script can take down the whole application, and the scripts are not reviewed as carefully as the core.

Each project has its own class loader, so it can be reloaded when the files change.

*Update, November 2026: it is a slippery slope. When a component from a script is registered with other parts of the application, the old class loader can't be unloaded, and you get `NoClassDefFoundError` after a reload.*
