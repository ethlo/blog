---
date: 2017-02-10
categories:
  - Java
  - Databases
share: assets/social/a-kafka-like-queue-on-mysql.png
description: "You are usually told not to build a message queue on a database. I just did it anyway, and I think it was the right choice for us."
image: assets/thumbs/a-kafka-like-queue-on-mysql.jpg
---

# A Kafka-like queue on MySQL

You are usually told not to build a message queue on a database. I just did it anyway, and I think it was the right choice for us.

<!-- more -->

I didn't need much. The events must be kept for a few days, and a client that reconnects must be able to say "I have seen up to message 45,610" and get the rest. There are a few tens of messages per second.

Kafka can do this, and it is what I would use if there were a lot more messages. But then we would have to run a Kafka cluster with ZooKeeper and monitoring, and someone would have to know what to do when a broker has problems. For tens of messages per second that is too much, and we already run MySQL.

So I made [kfka](https://github.com/ethlo/kfka), which has the part of Kafka I needed. The messages are rows in one table, and the client keeps track of its own offset.

<svg viewBox="0 0 680 136" role="img" aria-label="Messages 45,608 to 45,613 in a row, with the client's last seen id at 45,610 and the following three delivered" style="width:100%;max-width:680px;height:auto;font-family:inherit">
<text x="0" y="16" font-size="13" text-anchor="start" fill="currentColor" opacity="0.75">One table, ordered by id. The client says what it saw last and gets the rest.</text>
<rect x="0" y="40" width="104" height="40" rx="4" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.4"/>
<text x="52.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,608</text>
<rect x="115" y="40" width="104" height="40" rx="4" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.4"/>
<text x="167.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,609</text>
<rect x="230" y="40" width="104" height="40" rx="4" fill="currentColor" fill-opacity="0.08" stroke="currentColor" stroke-opacity="0.4"/>
<text x="282.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,610</text>
<rect x="345" y="40" width="104" height="40" rx="4" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<text x="397.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,611</text>
<rect x="460" y="40" width="104" height="40" rx="4" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<text x="512.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,612</text>
<rect x="575" y="40" width="104" height="40" rx="4" fill="#4f8cff" fill-opacity="0.25" stroke="#4f8cff"/>
<text x="627.0" y="65" font-size="14" text-anchor="middle" fill="currentColor" font-family="monospace">45,613</text>
<line x1="282.0" y1="86" x2="282.0" y2="108" stroke="currentColor" stroke-opacity="0.6"/>
<text x="282.0" y="126" font-size="12" text-anchor="middle" fill="currentColor">lastSeenMessageId</text>
<line x1="345" y1="98" x2="679" y2="98" stroke="#4f8cff" stroke-width="2"/>
<text x="512.0" y="126" font-size="12" text-anchor="middle" fill="currentColor">delivered on reconnect, then live</text>
</svg>

```java
kfkaManager.addListener((msg) ->
{
    // handle message
},
new KfkaPredicate()
    .topic("chat")
    .lastSeenMessageId(45_610)       // next message will be 45,611
    .addPropertyMatch("userId", 123));
```

A new listener can also ask for up to the last 100 messages before it gets the live ones. This is useful with server-sent events and websockets, since the browser loses the connection now and then and has to continue from where it was.

As it is just a table you can also filter on your own columns, here `userId`. Kafka can't do that for you. Old messages are deleted by a timer after the retention time.

## Limitations

There are no partitions and no consumer groups, and it can't be faster than one MySQL table. If we get a hundred times as many messages we will need something else.

*Update, November 2026: we never had to replace it. It has worked for everything we have used it for, also for the largest customers.*
