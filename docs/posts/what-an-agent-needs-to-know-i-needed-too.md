---
date: 2026-11-14
categories:
  - AI
share: assets/social/what-an-agent-needs-to-know-i-needed-too.png
image: assets/thumbs/what-an-agent-needs-to-know-i-needed-too.jpg
description: "I made a page that collects everything an AI agent needs to know to help me at work. I find it useful myself as well, also without the agent."
---

# What an agent needs to know, I needed too

I made a page that collects everything an AI agent needs to know to help me at work. I find it useful myself as well, also without the agent.

<!-- more -->

If an agent is going to help with a pull request, it needs to know which PR it is, what the ticket says, who is waiting for whom, and what the reviewer asked for last. People on the team mostly know this already, but the agent doesn't, so I had to collect it.

That became [Clearsky](https://clearsky.ethlo.com). It is a local page with reviews, my PRs, tickets, mentions, today's meetings and a stand-up summary. There is also a coding agent that runs in a sandbox. It runs on 127.0.0.1 and uses the logins that are already on the machine, so there is no server and you don't have to create any tokens.

![The Clearsky work list with made-up data, grouped by what needs you, your tickets and what you are waiting on](../assets/clearsky/work.png)

*The work list. The data is made up, as in all the screenshots here.*

## What needs me

I had to decide what "needs me" means, and I had never really thought about that before.

A review request needs me, and so does one of my own PRs if it has new comments. If my PR is waiting for someone else it should not be in the same list. Comments from a bot don't count as a review, and if I was the last one to answer in a thread, it is not my turn.

With these rules I get one list, and before I had to look in five browser tabs. Each row also shows what I have to do next, for example review it, read the new commits, fix the failing checks or reply.

It is the same with the stand-up. To make a summary of my day, the agent needs to know which PRs I opened and reviewed, which tickets I moved and what I committed. When all of that is collected, most of the summary is already there.

![A stand-up summary built from PRs, tickets and commits, with made-up data](../assets/clearsky/standup.webp)

*A stand-up summary for yesterday.*

A new colleague would need the same information, and I need it myself on a Monday. But we don't usually make it for people, since they manage without.

## The agent

The chat uses GitHub Copilot CLI or Claude Code. It runs in my clone of the repo, and it gets the PR or ticket.

![An agent chat that fixes review comments, runs the tests as a background job, reviews its own change and pushes](../assets/clearsky/copilot.webp)

*A chat on a PR.*

I didn't want to approve every shell command, so the agent runs in a sandbox. It can only use my folders and a list of hosts. It is allowed to read, but if it wants to push, change a ticket or use a new host, it has to wait until I click Allow. It never gets access to my GitHub login.

Clearsky itself only reads, so it never replies, merges or marks anything as read.

I use the chat, but if I could only keep one of them it would be the list.

## Try it

You need Node 22 and git. `clearsky try` starts it with made-up data, so you can look at it before you log in to anything.

```sh
git clone https://github.com/ethlo/clearsky
cd clearsky
sh scripts/install.sh   # never uses sudo
clearsky try            # made-up data, no logins
clearsky serve          # http://127.0.0.1:7777
```
