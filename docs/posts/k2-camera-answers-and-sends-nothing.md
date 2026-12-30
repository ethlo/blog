---
date: 2026-11-18
draft: true
categories:
  - 3D printing
share: assets/social/k2-camera-answers-and-sends-nothing.png
description: "I wanted to show the camera on my Creality K2 Pro in my own print page, without using the Creality cloud. It took two weeks before I got a picture, because the printer always answers OK, even when it can't use what you send."
---

# The K2 camera answers every offer and then sends nothing

I wanted to show the camera on my Creality K2 Pro in my own print page, without using the Creality cloud. It took two weeks before I got a picture, because the printer always answers OK, even when it can't use what you send.

<!-- more -->

The printer has a local stream over WebRTC, but it is not documented. You send one POST with the offer as base64 JSON, and get the answer back the same way.

On 1 November I got an answer and an H264 track, but no frames. ICE completed on my side, but there was no reply to the DTLS ClientHello. It was the same with Chrome and aiortc. In Creality's phone app the video worked, through the cloud.

I tried the endpoint on 443 that needs a token, `sendrecv` instead of `recvonly`, only LAN candidates, and waiting for 170 seconds in case it was slow to start. I got a 200 and a valid answer every time, but never any video.

So I put it behind a flag and assumed it was the firmware. That was only half right.

## What was wrong with my offer

Later I saw that Creality Print for Linux could show the local video with the same firmware, so there had to be something wrong with my offer. I captured the traffic with tcpdump and compared them.

The printer wants the ICE candidates as the last lines of the SDP, after `ice-ufrag` and `ice-pwd`, with a number and a generation. Browsers and aiortc put them earlier. That is also valid, but then the printer doesn't find them, and it doesn't know where to send the video. This is what a browser sends:

```text
m=video 9 UDP/TLS/RTP/SAVPF 96
c=IN IP4 0.0.0.0
a=candidate:1 1 udp 2113937151 3f6a.local 51234 typ host
a=ice-ufrag:Xk2p
a=ice-pwd:...
a=rtpmap:96 H264/90000
```

And this is what the printer can read:

```text
m=video 9 UDP/TLS/RTP/SAVPF 96
c=IN IP4 0.0.0.0
a=ice-ufrag:Xk2p
a=ice-pwd:...
a=rtpmap:96 H264/90000
a=candidate:0 1 udp 2113937151 192.0.2.10 51234 typ host generation 0
```

There were two more problems. The certificate in the printer is RSA, so it needs RSA cipher suites in the DTLS handshake. aiortc only offers ECDSA, so the handshake fails with alert 40. Browsers also hide their address behind a `something.local` name that the printer can't look up, so I replace it with the address the request came from.

This is the code that changes the offer:

```python
def fix_offer(sdp: str, client_ip: str | None = None) -> str:
    lines = sdp.splitlines()
    candidates = [l for l in lines if l.startswith("a=candidate:")]
    rest = [l for l in lines if not l.startswith(("a=candidate:", "a=end-of-candidates"))]
    for i, line in enumerate(candidates):
        line = re.sub(r"^a=candidate:\S+", f"a=candidate:{i}", line)
        if client_ip:
            line = re.sub(r" \S+\.local (\d+ typ host)", rf" {client_ip} \1", line)
        rest.append(line if " generation " in line else line + " generation 0")
    return "\r\n".join(rest) + "\r\n"
```

I had to change the answer as well. The printer uses a payload type that was not in the offer, and it splits the H264 `fmtp` over two lines. aiortc only keeps the last line, so it loses `packetization-mode=1` and doesn't find a common codec.

One of the problems was on my side. aiortc 1.10.1 could not decode the stream, but 1.16.0 can. The first frame comes after about 6 seconds.

## The software

It looks like they have only tested this with their own client, and it only works if you write the SDP the same way as they do.

I can live with that, but it should not return 200 when it can't use the offer. If it had given me an error message, I would have needed an evening and not two weeks.

The camera is good, and so is the rest of the hardware. It is annoying that they didn't spend more time on the software.

I have only tested this on one K2 Pro with firmware 1.1.8.3, and not on the K1 or the K2 Plus. The browser must also be able to reach the printer directly. When I use it through a tunnel, I send the frames as MJPEG at about 5 fps instead.
