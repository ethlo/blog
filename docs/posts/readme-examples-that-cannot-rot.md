---
date: 2024-02-12
categories:
  - Java
share: assets/social/readme-examples-that-cannot-rot.png
description: "I change my APIs a lot while I work on them, and then the examples in the README are often wrong afterwards. Now the examples are tests, and the README is generated from them."
---

# README examples that cannot rot

I change my APIs a lot while I work on them, and then the examples in the README are often wrong afterwards. Now the examples are tests, and the README is generated from them.

<!-- more -->

When I rename a method the compiler finds everything that uses it, but not the examples in the README. So it still shows the old name, and it is mostly read by people who don't know the library yet. I have released wrong examples that way. I could try to be more careful, but I know myself well enough to not rely on that.

The examples are now in a package under `src/test/java`, so they are compiled and run like the other tests. [source-extractor-maven-plugin](https://github.com/ethlo/source-extractor-maven-plugin) reads those files during the build, takes the body of each method, and puts it into the README with a template.

```java
/**
 * The simplest and fastest way to parse an RFC-3339 timestamp by far!
 */
@Test
void parseRfc3339()
{
    final String text = "2012-12-27T19:07:22.123456789-03:00";
    final OffsetDateTime dateTime = ITU.parseDateTime(text);
    assertThat(dateTime.toString()).isEqualTo(text);
}
```

The method name is used as the heading, the Javadoc as the description, and the body as the code block, with a link to the line in the source. The README in the root of the repository is generated, so I edit a template instead.

It took three days from the first commit to a release, and [itu](https://github.com/ethlo/itu) got its README generated with it the same week.

## Limitations

The examples look like tests, because that is what they are. They use assertions to show what the library returns, and if I wrote them by hand I would have used a comment. So some of them are a bit stiff to read, but I prefer that to examples that are wrong.

It only works with Maven, and it does it the way I wanted it for my own projects.
