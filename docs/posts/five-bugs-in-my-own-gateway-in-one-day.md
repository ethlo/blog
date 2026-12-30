---
date: 2026-09-19
categories:
  - Gateway
share: assets/social/five-bugs-in-my-own-gateway-in-one-day.png
description: "On 18 September I registered five bugs in my own gateway. I didn't find any of them myself. They were found by an AI review, in code I have used since 2023."
---

# Five bugs in my own gateway in one day

On 18 September I registered five bugs in my own gateway. I didn't find any of them myself. They were found by an AI review, in code I have used since 2023.

<!-- more -->

I did not expect much from it, as the code has been reviewed before and has handled real traffic for years. This is what it found:

- When the gateway writes request and response bodies to file, some of the data could be missing. `AsynchronousFileChannel.write` is allowed to write only a part of the buffer, but my code was done after the first callback. So the end of a body could be lost, with no error.
- Services that were removed from the configuration still got traffic until the gateway was restarted.
- If the upstream closed the connection in the middle of a response, the buffer files were not deleted. The access log also said 200, even if the client never got the full response.
- A `Content-Type` header with errors in it gave an exception in the logging code, so that request was not logged.
- The ClickHouse connection pool was never closed.

The first one bothers me the most. The reason I have this gateway is to see what a client sent us, and then it could lose the end of the body without telling anyone.

I know that a write can be short, as everyone who has worked with I/O does. I still wrote the code as if it could not happen, and I have read it many times since without noticing. It works in all the tests, since it almost never happens when writing to a local file.

When I review code I mostly look at what it does. The AI also seems to check each call against what the API is allowed to do, and I don't have the patience for that when I get to the fifth file.

The second bug came from fixing another one. Earlier all the routes were removed on every refresh. That was a bug, but it also cleaned up the services that were gone. When I fixed it that no longer happened, and this was found in the review of the fix.

I think AI reviews are powerful, even if it is also a bit uncomfortable. All five bugs are fixed.
