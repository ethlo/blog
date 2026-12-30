---
date: 2026-12-10
categories:
  - AI
description: "I am building a game mostly with AI agents. They read the wiki, the decision records and the notes on every task, so for once it is worth writing them."
share: assets/social/shared-context-independent-execution.png
image: assets/thumbs/shared-context-independent-execution.jpg
---

# Shared context, independent execution

I am building a game, [BLASTFLOOR](https://blastfloor.com), and for the past months AI agents have done most of the work. They read the documentation, the decision records and the notes before every task, so for once it is worth writing them.

<!-- more -->

In most organisations I know of, a lot of this goes stale. The wiki page describes the system as it was two reorganisations ago, and the handover document is written on the last day and nobody opens it. There are decision records, but people don't read them before they decide something else.

I don't think the agents are smarter than people. But I can make reading the right documents a part of every task, and then they use them.

![A BLASTFLOOR match on the Vertigo map: a rail gun shot across a tall industrial shaft above a lava pit](../assets/shared-context/vertigo-railgun.jpg)

*BLASTFLOOR, on the Vertigo map.*

## How it works

The engine, game, server, tools and website are all in one codebase. I make the decisions, and one agent coordinates. It plans the work and splits it into tasks, and each task goes to a new agent that opens a pull request, shows that it works and merges it.

All of them start with the same instructions, decision records and project memory. They don't go looking for this themselves, so the task has to point them to it. I wrote about [the rules I use](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

Each task also says which files the agent owns, so several can work at the same time. When one of them finds out something, it is written down and the next one can use it. For some of the decisions there is also a check in the build, so it fails if someone breaks them.

A developer would not read the wiki before every small change, as it takes too much time. The same goes for asking someone else to reproduce a bug or run a test, since you have to send a message and wait, or have a meeting. With agents this costs so little that I can do it for every task.

The examples below are all from a few hours of work.

## Screenshots and builds

The agents run in the cloud and have no GPU. When one of them needed a screenshot, the coordinator had to ask an agent on my bake PC and send the picture back. It took minutes each time, and a few hundred words of explaining.

One of the agents then made a workflow so that any agent can ask for screenshots itself. The first run took 3.8 minutes, and 3 minutes of that was building the game client. Taking the pictures took 6 seconds. So it changed the workflow to reuse the client, and an hour later it took 23 seconds.

The test builds were also slow. We had moved some folders, and the asset cache used the file paths in its keys, so it thought everything had changed. Now it uses the content instead, and the build takes 11 minutes and not 29.

It was the same with the level bakes. The bake took 48 seconds, but it also spent almost 8 minutes on re-encoding prop textures that had not changed. Now it only does that when the props on a map change.

| | Before | After |
| --- | --- | --- |
| Screenshots | 3.8 min | 23 sec |
| Test build | 29 min | 11 min |
| Level bake | 11.5 min | 3.1 min |

These are simple fixes, but they matter. When a screenshot takes 23 seconds the agents use it to check their own work, and before that they were often guessing.

## The game that froze on my phone

The game froze on my phone. There is no developer console on a phone, so I could only describe what I saw.

Within a few hours the agents had added a report button in the game that sends a picture, the settings, the build and the log. They also made the page save its own boot log, and send it if the game stops responding.

The next log showed that the game was not frozen. It had loaded and was running at 30 to 67 frames per second, with music. There were two other bugs. The menu didn't react when I tapped it, because the position of the finger was already gone when the tap ended. That was fixed within the hour. The other one was that the screen was milky white everywhere except the lava.

I wrote "milky white", so the agent working on the rendering started looking for too much haze or fog. It made test links that turn off fog, haze, sun, lamps and reflections one at a time, so I could test it on the phone.

Then I sent some plain screenshots, and the coordinator saw that it was not haze. The walls and floors were not drawn at all, so I was looking at the sky. The props, the bots, the gun and the lava were there. After that they could look at the code that draws the level, and leave the fog alone.

My own description sent us in the wrong direction both times, and it was the log and the screenshots that helped.

## Working at the same time

We also cleaned up the repository, from hundreds of old branches to one code branch. The history is kept in archive tags. At the same time other agents worked on the screenshots, the report button and a new map.

This mostly worked without conflicts, since each task said which files it owned, and the parts of the engine have defined public interfaces. There were a few overlaps, and the coordinator handled those.

The coordinator used to send screenshots and logs back and forth. The agents get the pictures and logs themselves now, so it can mostly do the planning, and that is still needed.

When I decide something it is written down with a date, in my own words. I said "I will never go back to Unreal for this project", and that is now in the record, so the next agent doesn't have to ask. If they need me to decide something I get a small card with a recommendation, and they continue with the recommended option until I answer.

## Problems

The agents write a lot of notes, and many of them are not worth keeping. It can be a rule from last week, a workaround for a tool we don't use any more, or something about a machine that is gone. If I don't clean up, it ends up like the wikis I complained about, only faster. We went through the project memory in the same hours and removed everything about the old engine. Notes now have a date and a source, and when I change a rule the old one is replaced.

They also like to build too much. For the screenshots, one proposal was a capture service that went through the queue for bug reports, with its own state and its own ways to fail. I called it a brittle mess, and asked why the reporting queue should have anything to do with screenshots. We went for the simple workflow instead.

So somebody has to say no, and somebody has to go through the notes and decide what is still true. I don't trust the agents to do that, so that is most of my job on this project now.
