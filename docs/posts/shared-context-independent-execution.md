---
date: 2026-12-10
categories:
  - AI
description: "Wikis, decision records and handovers tend to go stale with people. With AI agents doing the work on a game, the same practices suddenly pay off on every task, and the human job moves to deciding what is still true."
share: assets/social/shared-context-independent-execution.png
image: assets/thumbs/shared-context-independent-execution.jpg
---

# Shared context, independent execution

For decades, organisations have tried to solve knowledge sharing with wikis, decision records, tickets and handovers, and a lot of it goes stale. Building a game mostly with AI agents, I found the same practices suddenly pay off, on every single task.

<!-- more -->

We built documentation systems, wikis and knowledge bases. We added ticketing systems, architecture decision records, status meetings, cross-team coordination and mandatory handovers.

And somehow a lot of it ends up stale, bureaucratic or disconnected from the actual work. The wiki page describes the system as it was two reorganisations ago. The decision record exists, but nobody reads it before making the opposite decision. The handover document is written on the last day and opened by no one.

For the past months I have been building a game, [BLASTFLOOR](https://blastfloor.com), mostly with AI agents doing the work. Engine, game, server, tools and the website, in one codebase. What surprised me is that the old practices suddenly work. Not because the agents are smarter than people, but because we can make reading the relevant documents part of every task, and the agents actually use that context.

![A BLASTFLOOR match on the Vertigo map: a rail gun shot across a tall industrial shaft above a lava pit](../assets/shared-context/vertigo-railgun.jpg)

*BLASTFLOOR, on the Vertigo map.*

## What changes when agents are the readers

The setup is simple. One person (me) decides. A coordinating agent plans the work and splits it into tasks. Short-lived agent threads each take one task, open a pull request, prove it and merge it. Every task starts from the same repository instructions, the same decision records and the same project memory. That part is a workflow, not a property of the agents: they read what the task points them to, and the task points them to what matters. I wrote about [the rules behind it](rules-that-make-an-ai-agent-useful-on-side-projects.md) earlier.

Five things work differently from what I know from organisations:

1. **Documentation is executable context.** A decision record is applied in the next commit, and a build guard enforces it.
2. **Sharing removes duplicated discovery.** One agent's finding is the next agent's starting point.
3. **Explicit ownership matters.** Each brief names the files a thread owns, so threads work in parallel without negotiating.
4. **Feedback is actionable.** A screenshot, failing test or crash log starts the next cycle directly.
5. **Coordination has a measurable cost.** Every hand-off is waiting time; agents that fetch for themselves remove it.

None of this is new advice. What is new is the price. A developer does not consult the wiki before every small change, because the overhead is not worth it. A handover between two people is expensive. Getting someone else to reproduce a screenshot or run a test takes a meeting, or at least a message and a wait. With agents working on shared, machine-readable information, those costs collapse. Good organisational practice becomes affordable at a granularity that used to be impractical: every task can have its own explicit context, owner, evidence and verification cycle.

## Evidence from the project

The claim is easy to make, so here is what it looked like in practice over a few hours of recent work.

### Turnaround is the bottleneck

The agents in the cloud have no GPU, so every screenshot used to go through the coordinator to an agent on my bake PC and back. Each relay was minutes of waiting and a few hundred words of retelling. One thread built a workflow that lets any agent request a batch of shots by itself. The first run took 3.8 minutes. The thread looked at where the time went (3 minutes building the game client, 6 seconds taking the shots) and made the client reusable. An hour later a warm round took 23 seconds from request to result.

The same pattern hit the test builds. A move of folders made the asset cache believe every input had changed, because its keys included file paths. Keying the cache on content instead took the build from 29 to 11 minutes. The level bakes had the same problem: the bake itself took 48 seconds, but almost 8 minutes went to re-encoding prop textures that had not changed. Now they are kept between bakes and redone only when a map's props change.

| Loop | Before | After |
| --- | --- | --- |
| Screenshot round | 3.8 min | 23 sec |
| Test build | 29 min | 11 min |
| Level bake | 11.5 min | 3.1 min |

Neither change is clever. But a loop that answers in 23 seconds is a loop an agent will actually use to check its own work, instead of guessing.

### Information from data, not from relays

The game froze on my phone. I could describe it, but a phone has no developer console, so my description was all anyone had. Within a few hours the agents added an in-game report button (picture, settings, build and log in one click) and made the page keep its own boot log and send it automatically when a run stops answering.

The next log reached the right thread directly. It showed the game was not hung at all. It loaded fully and ran at 30 to 67 frames per second, with music playing. Two separate bugs hid behind "it hangs". The menu ignored taps, because the finger's position was gone on the frame the tap ended; that was fixed within the hour. And the screen was milky white everywhere except the lava.

The white screen is the better lesson, because words failed twice. My description, "milky white", sent the rendering agent looking for haze or fog adding too much light. It shipped one-tap test links that switch off fog, haze, sun, lamps and reflections one at a time, so I could narrow it down on the phone without any developer tools. Then I sent plain screenshots, and the coordinator saw what neither of us had put into words: it was not haze at all. The level's walls and floors were not being drawn, and I was looking straight through them at the sky. Props, bots, the gun and the lava were all there. One picture moved the search from the fog code to the level drawing path.

A description is an interpretation. A log or a screenshot is data, and an agent can act on data directly.

### Clear boundaries make parallel work boring

In the same stretch we cleaned up the repository: from hundreds of old branches to one code branch, with the history kept in archive tags. Several threads worked at once on the cleanup, the screenshot workflow, the report tool and a new map. They did not step on each other, because each brief named the files it owned and each engine crate has a defined public interface. The few real overlaps went through the coordinator.

This is where the coordinator's role became clear to me. There are two kinds of coordination. Coordination of work, deciding what gets done, in what order and by whom, still has value, and the coordinator still does it. Coordination of information, carrying a screenshot, a log or a finding from one place to another, can often be removed. The screenshot workflow and the report tool both did exactly that: the coordinator used to relay pictures and logs, and now the threads fetch them themselves. Every relay we removed made the feedback loop faster and left the coordinator with fewer, more meaningful responsibilities.

Decisions are written down with a date and my own words, in decision records and project memory. When I said "I will never go back to Unreal for this project", that sentence went into the record. The next agent does not need to ask me again. When a choice really is mine, it comes to me as a small decision card with a recommendation, and the work continues on the recommended option while I am away.

## The flip side

Shared context is not free, and agents do not only consume it. They produce it, fast, and not all of it is good.

**Stale notes.** Agents write memory notes as eagerly as they read them. A rule from last week, a workaround for a tool we have since retired, a note about a machine that no longer exists. Left alone, the shared memory becomes exactly the stale wiki I described at the start, just written faster. Alongside everything above, we trimmed the project memory and dropped every line from the previous engine era. Notes carry a date and a source, and when I override a rule, the old line is replaced, not appended to.

**Over-engineering.** Given a problem, an agent will happily build a system. At one point the proposal for screenshots was a capture service routed through the bug-report queue, with its own state and its own failure modes. I called it a brittle mess: why should the reporting queue have anything to do with screenshots? What we kept was the plain workflow any agent can start, which is what the 23 seconds above came from.

**Someone has to exercise judgement.** Both problems have the same fix: a person who prunes, challenges and refuses.

## The job that is left

Agents do not remove communication problems. What they do is make structured, persistent, machine-readable knowledge pay off on every task, instead of on the rare occasion someone opens the wiki. That moves the human job. I no longer spend my time passing information along or reminding anyone of a decision. I spend it deciding, and pruning.

The agents can maintain and use the context. But they cannot be trusted to decide, indefinitely, which parts of it are still true, relevant and worth keeping. Someone has to do that. If anything, that is the main job now.
