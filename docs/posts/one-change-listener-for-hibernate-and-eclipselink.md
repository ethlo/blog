---
date: 2016-02-01
categories:
  - Java
  - JPA
share: assets/social/one-change-listener-for-hibernate-and-eclipselink.png
image: assets/thumbs/one-change-listener-for-hibernate-and-eclipselink.jpg
description: "When core data changes there are often other things that must happen as well. The cache must be cleared, the search index must be updated, and the audit log needs to know what the value was before. In my previous job I had one mechanism for all three, and I missed it in the new one, so I built it again from scratch."
---

# One change listener for Hibernate and EclipseLink

When core data changes there are often other things that must happen as well. The cache must be cleared, the search index must be updated, and the audit log needs to know what the value was before. In my previous job I had one mechanism for all three, and I missed it in the new one, so I built it again from scratch.

<!-- more -->

Spring has events, and since 4.2 it can send them at the end of a transaction. Spring Data JPA has auditing, but it only tells you who changed something and when, and not what the data was before. I wouldn't really call that auditing.

Hibernate and EclipseLink do know what has changed, but they have different ways of telling you. Hibernate has interceptors, and EclipseLink has descriptor listeners. So if you write the audit log for one of them, it is a lot of work to change to the other.

![Hibernate and EclipseLink each report changes in their own way, and Dachs turns both into one kind of event](../assets/dachs/flow.png)

[Dachs](https://github.com/ethlo/dachs), the Data Change Snitch, sits between them and your code. It collects everything that is created, updated and deleted in a transaction, and gives it to you as one change set:

```java
public interface EntityChangeSetListener
{
	void preDataChanged(EntityDataChangeSet changeset);
	void postDataChanged(EntityDataChangeSet changeset);
	void begin();
}
```

`preDataChanged` runs just before commit, and an exception there aborts the transaction. `postDataChanged` runs just after. I use the first one for the audit log, since a change that can't be logged should not be saved. The cache and the search index use the second one, so they don't get changes that are rolled back.

## Why not use what is there?

Hibernate Envers does auditing, and most caches have some kind of invalidation. But then I would have three different mechanisms that all need to know the same thing, that an entity was changed from this to that. I prefer to find that out in one place, and have three listeners.

It supports Hibernate and EclipseLink so far.
