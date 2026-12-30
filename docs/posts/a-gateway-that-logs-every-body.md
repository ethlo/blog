---
date: 2023-03-20
categories:
  - Gateway
share: assets/social/a-gateway-that-logs-every-body.png
image: assets/thumbs/a-gateway-that-logs-every-body.jpg
description: "When a request is rejected, the client often says 'We sent it correctly', and most of the time I have not been able to check it. So I made a gateway that logs everything."
---

# A gateway that logs every body

When a request is rejected, the client often says "We sent it correctly", and most of the time I have not been able to check it. So I made a gateway that logs everything.

<!-- more -->

It happens when we get a new client, and even more when it is a client's client. They use someone else's system to integrate with us, and often they don't know what that system sends. We can see in our logs that the request was rejected, but not what was in it. The application only logs what it understood, and the problem is usually in the rest.

[cloud-gateway](https://github.com/ethlo/cloud-gateway) is a reverse proxy built on Spring Cloud Gateway. It logs the full request and response, with headers and body, to ClickHouse, and there is a Grafana dashboard for it.

```bash
docker-compose up -d
curl -uuser:pass http://localhost:6464/get
```

Then you can see the traffic in Grafana on port 3000.

![Grafana dashboard with request rate, status codes and the latest requests](../assets/gateway/cloud-gateway-dashboard.png)

*Added later: the dashboard during a test run in October 2023, with ApacheBench against httpbin.*

Now I can look up the request and see what they sent. Sometimes they did send it correctly, and then the problem is on our side.

The bodies can have both personal data and secrets, so you have to be careful with this. It needs access control and a short retention time, and it should only be on where you need it. I would have questioned it if someone else had suggested it, but I think it is worth it for support and for fixing errors afterwards.
