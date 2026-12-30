---
date: 2026-12-10
categories:
  - AI
description: "Wikis, decision records and handover documents go stale because nobody reads them. AI agents do read them, on every task. My job is now mostly to decide what is still true."
share: assets/social/shared-context-independent-execution.png
image: assets/thumbs/shared-context-independent-execution.jpg
---

# Shared context, independent execution

Wikis, decision records and handover documents mostly go stale, since nobody reads them. I am building a game with AI agents, and they do read them, on every task. So now they pay off.

<!-- more -->

You probably know how it goes. The wiki page describes the system as it was two reorganisations ago. The decision record exists, but nobody reads it before deciding the opposite. The handover document is written on the last day and opened by no one.

The game is [BLASTFLOOR](https://blastfloor.com). For the past months agents have done most of the work on it: engine, game, server, tools and website, in one codebase. The agents are not smarter than people. But I can make reading the right documents a part of every task, and then they use what they read.

![A BLASTFLOOR match on the Vertigo map: a rail gun shot across a tall industrial shaft above a lava pit](../assets/shared-context/vertigo-railgun.jpg)

*BLASTFLOOR, on the Vertigo map.*

## How it works

I decide. A coordinating agent plans the work and splits it into tasks. Each task goes to a short-lived agent thread that opens a pull request, proves it works and merges it.

Every task starts from the same repository instructions, decision records and project memory. The agents don't do this on their own. They read what the task points them to. I wrote about [the rules behind it](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

Five things are different from what I know from organisations:

1. **Decision records get used.** One is applied in the next commit, and a build guard enforces it.
2. **Things are found out once.** What one agent finds is where the next one starts.
3. **Every file has an owner.** Each brief names the files a thread owns, so threads work in parallel without negotiating.
4. **Feedback starts work.** A screenshot, a failing test or a crash log starts the next round directly.
5. **Waiting is visible.** Every hand-off costs time I can measure. Agents that fetch things themselves don't wait.

This is old advice, and it used to cost too much. A developer does not read the wiki before every small change. It isn't worth the time. Getting someone else to reproduce a screenshot or run a test takes a meeting, or at least a message and a wait. For an agent it is cheap enough to do on every task, however small.

## A few hours of it

These are all from the same few hours of recent work.

### Waiting was the slow part

The agents in the cloud have no GPU. Every screenshot went through the coordinator to an agent on my bake PC and back, with minutes of waiting and a few hundred words of retelling each time.

One thread built a workflow that lets any agent request a batch of shots itself. The first run took 3.8 minutes. Building the game client was 3 minutes of that, and taking the shots was 6 seconds. So the thread made the client reusable. An hour later a warm round took 23 seconds.

The test builds had the same kind of problem. Some folders were moved, and the asset cache thought every input had changed, since its keys included file paths. With keys made from the content, the build went from 29 to 11 minutes.

In the level bakes, the bake itself took 48 seconds. Almost 8 minutes went to re-encoding prop textures that had not changed. Now they are kept, and redone only when a map's props change.

| Loop | Before | After |
| --- | --- | --- |
| Screenshot round | 3.8 min | 23 sec |
| Test build | 29 min | 11 min |
| Level bake | 11.5 min | 3.1 min |

None of these fixes are clever. But when an answer takes 23 seconds, an agent checks its own work instead of guessing.

### Send the log, not the story

The game froze on my phone. A phone has no developer console, so all anyone had was my description.

Within a few hours the agents had added a report button in the game. One click sends the picture, settings, build and log. They also made the page keep its own boot log and send it when a run stops answering.

The next log went straight to the right thread. The game was not hung at all. It loaded fully and ran at 30 to 67 frames per second, with music playing. "It hangs" was two separate bugs. The menu ignored taps, because the finger's position was gone on the frame the tap ended. That was fixed within the hour. And the screen was milky white everywhere except the lava.

"Milky white" was my description, and it sent the rendering agent looking for haze or fog. It made test links that switch off fog, haze, sun, lamps and reflections one at a time, so I could narrow it down on the phone.

Then I sent plain screenshots, and the coordinator saw it. The level's walls and floors were not drawn, and I was looking straight through them at the sky. Props, bots, the gun and the lava were all there. We had been looking in the fog code, and the bug was in the level drawing.

A description is my interpretation. A screenshot or a log is data, and an agent can act on it directly.

### Threads that stay out of each other's way

In the same hours we cleaned up the repository, from hundreds of old branches to one code branch, with the history kept in archive tags. Several threads worked at once, on the cleanup, the screenshot workflow, the report tool and a new map.

They did not step on each other. Each brief named the files it owned, and each engine crate has a defined public interface. The few real overlaps went through the coordinator.

The coordinator used to do two jobs. One is deciding what gets done, in what order and by whom. It still does that, and it is still needed. The other was carrying screenshots, logs and findings back and forth. Most of that is gone, since the threads now fetch pictures and logs themselves.

My decisions are written down with a date, in my own words. When I said "I will never go back to Unreal for this project", that sentence went into the record, and the next agent does not need to ask. When a choice really is mine, I get a small card with a recommendation. The work continues on the recommended option while I am away.

## What goes wrong

Agents also write, fast, and not all of it is good.

**Stale notes.** Agents write memory notes as eagerly as they read them: a rule from last week, a workaround for a tool we have retired, a note about a machine that no longer exists. Leave it alone and you get the same stale wiki, only faster. We trimmed the project memory in the same hours and dropped every line about the previous engine. Notes now carry a date and a source. When I override a rule, the old line is replaced.

**Over-engineering.** Give an agent a problem and it will happily build a system. One proposal for screenshots was a capture service routed through the bug-report queue, with its own state and its own ways to fail. I called it a brittle mess. Why should the reporting queue have anything to do with screenshots? We kept the plain workflow that any agent can start, and that is the one that takes 23 seconds.

The fix for both is a person who says no.

## What is left for me

I no longer pass information along or remind anyone of a decision. I decide things, and I delete notes that are no longer true.

I don't trust the agents with that last part. They can use the notes and keep them up, but someone has to decide what is still true.
