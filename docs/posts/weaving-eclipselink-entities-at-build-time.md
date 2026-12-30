---
date: 2013-02-21
categories:
  - Java
  - JPA
share: assets/social/weaving-eclipselink-entities-at-build-time.png
description: "EclipseLink has to change the entity classes to support lazy loading and change tracking properly. It can do this when the application starts, but that has been a pain in the neck on every server I have set it up on."
---

# Weaving EclipseLink entities at build time

EclipseLink has to change the entity classes to support lazy loading and change tracking properly. It can do this when the application starts, but that has been a pain in the neck on every server I have set it up on.

<!-- more -->

Load-time weaving needs a Java agent on the JVM command line, or an application server with a class loader that does it for you. So how the entities behave depends on how the server was started. If you forget the agent on one of the machines everything still works, but it is slower and the lazy relations are no longer lazy. There is no error, so it is easy to miss.

I would rather have the same code running in production as I have tested. Static weaving makes the same changes at build time, so the classes in the jar are already woven and there is nothing to set up on the server. EclipseLink has a tool for it, but it takes a lot of XML to use it from Maven, and you have to maintain a `persistence.xml` where every entity class is listed.

So I wrote a plugin for it:

```xml
<plugin>
    <groupId>com.ethlo.persistence.tools</groupId>
    <artifactId>eclipselink-maven-plugin</artifactId>
    <executions>
        <execution>
            <phase>process-classes</phase>
            <goals>
                <goal>weave</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

It finds the entity classes itself, so you don't need the list in `persistence.xml`. There is also a goal called `modelgen` that generates the canonical metamodel, so you don't have to set up an annotation processor.

I think this should have been a part of EclipseLink. The plugin is [on GitHub](https://github.com/ethlo/eclipselink-maven-plugin).

*Update, November 2026: I am still maintaining it, 13 years later. Most of the work has been to keep up with changes in other projects, such as Spring Boot 3.1 and the Persistence 3.2 schema. It has never been a problem for me, as it is mostly the early adopters who run into those.*
