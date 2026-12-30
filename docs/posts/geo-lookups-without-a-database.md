---
date: 2017-10-24
categories:
  - Java
  - Geo
share: assets/social/geo-lookups-without-a-database.png
description: "In May I imported geo data for the whole world into MySQL. In October I removed the database again, and the library is simpler without it."
---

# Geo lookups without a database

In May I imported geo data for the whole world into MySQL. In October I removed the database again, and the library is simpler without it.

<!-- more -->

The data comes from two places. GeoNames has the places, with names, coordinates and the hierarchy from continent down to town. GeoLite2 maps IP ranges to locations. I wanted one library that could tell me where an IP address is, what is near a point, and if a town is inside a county.

I normally put data in a database, so I did that here as well. I imported the files, added spatial indexes and wrote the queries. It worked, but it also gave me a schema, an import that took a long time and encoding problems on the build server. And the database had to be running before I could run a single test.

Then I had a look at how the data is used. It only changes when I download a new file, and nobody else writes to it. So I don't need transactions or concurrent updates, and if something crashes I still have the source files. I was not using any of the things a database is good at.

This is from the commit log in October:

```text
2017-10-13 Load IP and locations into memory for maximum performance
2017-10-16 All geometry is removed from DB, and using inmem+file instead
2017-10-22 Rempved all SQL databases and use pure in.memory structures and files
2017-10-23 Now writing a dedicated MBR file on data import to make loading/startup a lot faster
```

[geodata](https://github.com/ethlo/geodata) now reads the data from files, into structures that are made for each type of lookup. The IP ranges are sorted, so I can use a binary search. To find what is near a point, each boundary has a bounding rectangle, and those are checked before the real geometry. Everything together is a few hundred megabytes.

I spent more time on finding the best structure for each lookup than the library really needed. But it is a lot easier to deploy now, since there is nothing to install or migrate.

I would still use a database if the data was changing.
