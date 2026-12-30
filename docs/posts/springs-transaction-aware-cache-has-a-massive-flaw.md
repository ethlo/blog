---
date: 2019-08-05
categories:
  - Java
  - Spring
share: assets/social/springs-transaction-aware-cache-has-a-massive-flaw.png
description: "Spring's TransactionAwareCacheDecorator holds back cache writes until commit, also from your own transaction. So you can write a value, read it back, and get the old one."
image: assets/thumbs/springs-transaction-aware-cache-has-a-massive-flaw.jpg
---

# Spring's transaction-aware cache has a massive flaw

Spring has a decorator that makes sure the cache is not updated if the transaction is rolled back. The problem is that you can't see your own changes either, before the transaction is committed.

<!-- more -->

I understand why it is there. If you write to a cache inside a transaction and it is rolled back, the cache has a value that never existed in the database. So `TransactionAwareCacheDecorator` waits with the write until commit. But then this happens:

```java
cache.put("foo", "bar");
cache.get("foo");   // null, until the transaction has committed
```

That one is quite easy to discover. It is worse if the key already had a value. Then you update it, and for the rest of the transaction you still get the old one. There is no error and nothing in the log. I can't think of a case where anyone wants that.

<svg viewBox="0 0 680 142" role="img" aria-label="Timeline of put, get, commit and get. Spring returns the old value before commit, the replacement returns the new one." style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">One transaction, with the key already cached as “old”.</text>
<line x1="20" y1="70" x2="660" y2="70" stroke="currentColor" stroke-opacity="0.5"/>
<rect x="20" y="64" width="420" height="12" rx="3" fill="currentColor" opacity="0.15"/>
<circle cx="60" cy="70" r="5" fill="currentColor"/>
<text x="60" y="50" font-size="13" text-anchor="middle" fill="currentColor" font-family="monospace">put(k, new)</text>
<circle cx="250" cy="70" r="5" fill="currentColor"/>
<text x="250" y="50" font-size="13" text-anchor="middle" fill="currentColor" font-family="monospace">get(k)</text>
<circle cx="440" cy="70" r="5" fill="currentColor"/>
<text x="440" y="50" font-size="13" text-anchor="middle" fill="currentColor" font-family="monospace">commit</text>
<circle cx="620" cy="70" r="5" fill="currentColor"/>
<text x="620" y="50" font-size="13" text-anchor="middle" fill="currentColor" font-family="monospace">get(k)</text>
<text x="20" y="104" font-size="12" text-anchor="start" fill="currentColor" opacity="0.6">Spring</text>
<text x="20" y="130" font-size="12" text-anchor="start" fill="currentColor" opacity="0.6">Mine</text>
<text x="250" y="104" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600">old</text>
<text x="620" y="104" font-size="14" text-anchor="middle" fill="currentColor">new</text>
<text x="250" y="130" font-size="14" text-anchor="middle" fill="#4f8cff" font-weight="600">new</text>
<text x="620" y="130" font-size="14" text-anchor="middle" fill="#4f8cff">new</text>
</svg>

So your code may use old data without knowing it. Or if there was no value in the cache, every read goes to the database until commit, and then you don't get much help from the cache.

The name says transaction aware, so I expected it to handle this.

## What I did instead

[spring-tx-cache-decorator](https://github.com/ethlo/spring-tx-cache-decorator) has a temporary cache for each transaction. It looks there first when you read, and then in the real cache. On commit the values are copied to the real cache, and on rollback they are thrown away. It is the same for `evict` and `clear`, so you see your own changes, but nobody else does until commit.

```java
final Cache myCache = myCacheManager.getCache("my-cache");
final Cache wrapped = new EnhancedTransactionAwareCacheDecorator(myCache, cacheCacheResult);
```

This is the rollback test:

```java
@Test
public void testInvokePutInsideTransactionWithRollback()
{
    mockTxnManager(true);
    decoratorA.put("foo", "bar");

    // Make sure the transient cache holds this
    assertThat(decoratorA.get("foo", String.class)).isEqualTo("bar");

    // Should not yet be in the cache itself
    assertThat(realCacheA).doesNotContainKeys("foo");

    // Rollback
    mockTransactionEnd(false);

    // Make sure the cache does not hold it
    assertThat(decoratorA.get("foo", String.class)).isNull();
}
```

There is also a flag called `cacheCacheResult`. With that on, values that are read from the real cache are also kept in the temporary one. If you use a remote cache, the second read in the same transaction is then just a map lookup. It is off by default, since it only helps if you read the same key more than once.

## It is not a transactional cache

This does not make the cache transactional, it only makes sure that nothing is written to the real cache before commit. The isolation is roughly read committed, so when another transaction commits a change you will see it at once. There is no locking. If two transactions write the same key, both are written, in the order they commit.

## Why not fix it in Spring?

It has been reported as [issue 17353](https://github.com/spring-projects/spring-framework/issues/17353). I assume they keep it like this for compatibility, and it was quicker to write my own than to wait. I am still surprised that this is the default.
