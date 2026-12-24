---
title: "Make it work. Make it correct. Make it fast. Make it inspectable."
slug: building-rgb-with-codex
date: 2026-12-24T15:32:31-08:00
draft: false
categories: ["codex", "rust", "workflow"]
---

*Building a Rust Game Boy SDK with Codex.*

I wanted to write a game for my ModRetro Chromatic.

I also wanted to see how far I could take a software project with Codex doing all the coding. What would happen if I treated Codex as a team of software engineers, organized the work into independent tasks, established engineering practices and gave the agents the tools to verify their own work?

The result is [RGB](https://github.com/pmenglund/rgb), short for Rust Game Boy. It started as an experiment in running Rust on a Game Boy and grew into a game development SDK, a virtual machine, an emulator, development tools and several games.

The initial feasibility pilot took about three and a half hours and consumed more than 131 million tokens.

It also failed its performance test.

## Make it work

The Game Boy is an interesting target for a coding agent. It has very limited resources, an unusual processor, strict timing requirements and a development ecosystem largely built around C and assembly.

I wanted to develop games using Rust and Cargo, with as little knowledge of the underlying hardware as possible.

My starting point was GB Studio, an open source game development environment for the Game Boy. Games built with GB Studio use a virtual machine called GBVM to execute game scripts. Its implementation is available in C under the MIT license.

What if we ported GBVM to Rust?

That would give us a working reference implementation and a way to measure whether our implementation was correct.

### Planning the work

Before asking Codex to implement anything, I spent some time working with it on the project definition.

We captured the results in a handful of documents.

- [INTENT.md](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/INTENT.md) describes what I wanted to accomplish and what was outside the scope of the project.
- [ARCHITECTURE.md](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/ARCHITECTURE.md) describes the proposed architecture and the boundaries between components.
- [PILOT.md](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/PILOT.md) contains the backlog, dependencies and acceptance criteria.
- [AGENTS.md](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/AGENTS.md) describes how I expected the agents to work.

One decision I made early on was that I was willing to build an existing Rust compiler fork from source. If getting Rust to run on the Game Boy required us to start maintaining a compiler backend, I wanted Codex to stop and bring that decision back to me.

I wanted the agents to have considerable autonomy within the scope of the project. Decisions that materially changed that scope were mine.

### Organizing the agents

I divided the work into areas with explicit dependencies.

| Workstream | Responsibility |
| --- | --- |
| Foundation | Upstream versions, licensing, repository structure and build environment |
| Toolchain | Compile Rust for the Game Boy and produce a bootable cartridge |
| Reference | Build and instrument the original C implementation |
| Runtime | Implement the virtual machine in Rust |
| Hardware abstraction | Graphics, input, memory and timing |
| Verification | Differential testing and regression detection |
| Performance | Establish resource budgets and benchmark both implementations |
| Integration | Combine the results and verify the complete system |

My main Codex session was responsible for implementation and coordination. I used planning agents for more substantial changes and separate review agents for QA, architecture and security.

I asked the agents to give each task its own branch and isolated working directory, with explicit dependencies and acceptance criteria.

I also asked them to maintain an engineering journal. I wanted to know what they had tried, what had failed, what decisions they had made, how long the work had taken and how many tokens they had consumed.

This turned out to be useful for more than writing this blog post. It gave subsequent agents a way to understand previous decisions without having to reconstruct them from a long conversation.

### The first cartridge

One of the first questions was whether the existing Rust toolchain could produce a working Game Boy cartridge.

Codex identified an existing compiler fork targeting the SM83 processor, built it from source on my Mac and produced a 32 KiB cartridge.

The [compiler build](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/T01/PROGRESS.md) took 10 minutes and 2 seconds.

To verify that the Rust program was actually executing, Codex built a test that sent two different challenges to the running cartridge through memory and checked its replies.

It also built a deliberately incorrect version to demonstrate that the test would catch a wrong answer.

That last part would become a recurring theme throughout the project.

## Make it correct

There’s an obvious problem with asking an AI agent to implement a system and write the tests for it.

What happens when it makes the same incorrect assumption in both?

Having an existing implementation of GBVM gave me a way to address that problem.

We [pinned the exact version of GBVM](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/reference/lock.json) shipped with GB Studio 4.3.3 and used it as the reference implementation for the Rust port.

The objective was to execute identical bytecode on both implementations and compare their observable behavior.

### Giving agents independent ways to verify their work

The reference workstream built an instrumented C cartridge that allowed us to observe the interpreter as it executed instructions.

The verification workstream could then compare the program counter, stack contents, global variables, memory writes and scheduling decisions against the Rust implementation.

One of the early discoveries was that an upstream example [printed a success message](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/R01/PROGRESS.md) without ever entering the virtual machine.

It successfully demonstrated that the cartridge could be compiled, linked and booted. It told us very little about the interpreter.

Codex replaced the test entry point with one that actually executed a script and recorded what happened.

We then generated small, valid bytecode programs and executed them against both implementations.

The first set contained 32 programs covering nine instructions and 830 instruction executions.

They all matched.

So we deliberately broke the Rust implementation.

We introduced a fault that discarded a write to a global variable. The first generated program caught it. A [reduction tool](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/Q01/PROGRESS.md) that Codex had built then shrank the failing program from 26 operations to four while preserving the original failure.

That [four-operation program](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/compatibility/regressions/dropped-global.json) became a permanent regression test.

Now we had a way to test the implementation and a way to test the tests.

### Independent code review

I also wanted agents that hadn’t been involved in implementing a feature to review it.

- **QA** looked for missing test cases, incorrect assumptions and ways a broken implementation could pass.
- **Architecture** looked at interfaces, ownership, maintainability and interactions between components.
- **Security** reviewed dependencies, build inputs and execution boundaries.

The reviewers had access to the repository and the acceptance criteria. The implementing agent was responsible for addressing their findings and rerunning verification.

For example, an architecture reviewer discovered that holding down a direction while powering on the cartridge could cause the Rust player to move one frame earlier than the C player.

A QA reviewer extended the gameplay replay to include walking into a pillar.

These are small details, but they’re precisely the sort of details that are easy to miss when you’re concentrating on getting something working.

### The first game

The first playable demonstration was a deliberately simple game called *Lantern Room*.

You walk around a room, stand next to a lantern and press A to light it. A 12-byte GBVM script controls the lighting event.

We built two versions of the game. One used the original C runtime and the other used the Rust implementation.

Both received the same controller inputs in the PyBoy emulator.

Once each game was ready, we [compared 66 frames of gameplay](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/P01/PROGRESS.md), including the internal game state, tile map, rendered pixels and interrupt behavior.

Every frame matched.

There was just one problem.

## Make it fast

A Game Boy frame lasts 70,224 CPU clock cycles.

Before measuring the Rust implementation, I [approved a performance budget](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/B01/PROGRESS.md) that reserved 20% of each frame for additional game logic and content.

That left us with 56,179 active cycles per frame.

Here’s what the [first performance report](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/B02/PROGRESS.md) looked like.

| Workload | C | Rust | Result |
| --- | ---: | ---: | --- |
| Light the lantern | 6,880 | 59,512 | Failed |
| Copy eight words | 39,568 | 215,368 | Failed |
| Push and pop 32 words | 48,020 | 262,692 | Failed |

<figure style="margin: 1.5rem auto; max-width: 52rem">
  <video controls muted playsinline preload="none" width="1248" height="800" style="display: block; width: 100%; height: auto; border-radius: 10px" poster="lantern-room-poster.png" aria-label="Lantern Room replay with player input, magnified lantern and measured CPU cycles. Frame 38 exceeds the budget.">
    <source src="lantern-room.mp4" type="video/mp4">
    <a href="lantern-room.mp4">Watch the Lantern Room replay</a>
  </video>
  <figcaption>All 66 frames of the original Rust replay, tinted and slowed down. Watch the CPU meter on frame 38, just before the lantern changes.</figcaption>
</figure>

The game looked fine when you played it. It still had enough time to finish the lantern update before the next display frame.

But it had exceeded the budget we had agreed on.

The agent responsible for evaluating performance reported that the pilot had failed its CPU budget.

I was quite happy with that result. The agents had implemented the system, verified its behavior and identified that it failed one of the original acceptance criteria.

Now we had a well-defined optimization problem.

### Giving Codex a feedback loop

At this point, Codex had a working implementation, an independent reference implementation, reproducible benchmarks, a regression suite and explicit performance and memory budgets.

It could make a change, compile a cartridge, run it in an emulator, measure the result and check that the behavior was preserved.

This is a particularly good fit for a coding agent. It can explore different implementations and get objective feedback on each one without having to ask me whether the result looks better.

The [first profiling exercise](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/B02/PROFILE.md) revealed that 37,416 cycles of the busiest frame were spent clearing memory.

When the player lit the lantern, the game reset the virtual machine, clearing memory that had already been initialized when the game started.

The distinction between starting a script and resetting the virtual machine became explicit in the API.

```diff
- vm.reset(0, script.origin());
+ vm.start_script(0, script.origin());
```

That change [reduced the cost of the lantern frame](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/V03/PROGRESS.md) from 59,512 cycles to 19,356.

Subsequent optimization tasks tackled bytecode fetching, instruction decoding, stack operations, variable access and scheduling.

Some seemingly obvious optimizations did absolutely nothing. Adding aggressive inline hints to the bytecode readers produced identical timings. Other changes improved one benchmark while increasing memory consumption or slowing another.

The agents recorded those experiments too.

Eventually, the results for the compact Rust interpreter looked like this.

| Workload | Original Rust | Optimized Rust | C |
| --- | ---: | ---: | ---: |
| Light the lantern | 59,512 | 6,292 | 6,880 |
| Copy eight words | 215,368 | 28,784 | 39,568 |
| Push and pop 32 words | 262,692 | 33,888 | 48,020 |

All three workloads were now within the original performance budget.

The optimized Rust implementation also used fewer cycles than C on those particular measurements.

There were still important differences. Across the entire 66-frame gameplay replay, Rust consumed 73% more active CPU cycles than C. The extended Rust interpreter, which supports all 134 GBVM instructions, consumed between 2.34 and 3.84 times the C cycles across 15 measured workloads.

The [full performance comparison](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/GBVM-BENCHMARKS.md) is available in the repository. These measurements come from emulation. Physical Chromatic verification is a separate step.

## Make it inspectable

This is where the project took a direction I hadn’t fully appreciated when I started.

Once Codex could build games, I wanted it to help me develop and debug them while I was playing.

I wanted to be able to start a game, move around and ask Codex questions like these.

- Where am I?
- Why can’t I walk through that door?
- Did I pick up the key?
- What happened just before I died?
- Can you reproduce that bug?

The first step was to give Codex access to the [emulator’s framebuffer](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/P04/PROGRESS.md).

Now I could play a game and ask Codex what was on the screen. It could inspect the actual 160 × 144 pixel image and describe what it saw.

That worked surprisingly well.

But there’s a limit to how much you can learn from looking at a game.

### Giving Codex access to game state

One of the advantages of building your own SDK is that you get to decide what information is available to your development tools.

I wanted game developers to be able to explicitly declare which parts of their game state Codex could inspect.

In a game called *Pressure Plate*, the player steps on a switch that opens a door.

Here’s how the game [declares its inspectable state](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/examples/pressure-plate-rom/src/inspect_fields.rs).

```rust
inspect_fields! {
    |room|
    player_x: u8 = room.player.0,
    player_y: u8 = room.player.1,
    door_open: bool = room.door_open,
}
```

When I launch the game with [inspection enabled](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/examples/pressure-plate-rom/starter-guide.md), the build process generates a description of the fields and their locations in memory, tied to that particular cartridge.

The emulator can then return a screenshot along with the corresponding game state. Here are the three fields after stepping on the switch.

```json
{
  "player_x": 7,
  "player_y": 9,
  "door_open": true
}
```

Codex doesn’t need to understand the memory layout of every game I write. It doesn’t need to rediscover where a variable lives every time the compiler generates a new binary.

The SDK takes care of that.

### When the game disagrees with itself

To test this, we created two versions of Pressure Plate.

The first worked correctly. The second contained a deliberately introduced bug that prevented the door from being redrawn when the player stepped on the switch.

Both versions reported exactly the same game state.

<figure style="max-width: 42rem; margin: 1.5rem auto">
  <div style="display: flex; gap: 4%; text-align: center">
    <div style="width: 48%"><strong>A</strong><img src="door-a.png" width="160" height="144" style="display: block; width: 100%; image-rendering: pixelated" alt="The player stands on the switch and bars still block the doorway in the center wall."></div>
    <div style="width: 48%"><strong>B</strong><img src="door-b.png" width="160" height="144" style="display: block; width: 100%; image-rendering: pixelated" alt="The player stands on the same switch and the passage through the center wall is open."></div>
  </div>
  <figcaption>Both builds report <code>door_open = true</code>. Look at the wall just to the right of the player.</figcaption>
</figure>

We gave a fresh Codex reviewer the two screenshots and their corresponding game states, without telling it which version was broken or showing it the source code.

It correctly identified the bars in A and the open passage in B.

That gave us a useful way to distinguish a problem in the game logic from a problem in the rendering code.

Interestingly, both the QA and architecture reviewers [found a problem with the inspection mechanism itself](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/P05/PROGRESS.md).

The original implementation could report that the door was open one frame before the display showed it opening.

For that single frame, a perfectly functioning game looked exactly like the deliberately broken version.

We changed the implementation so that the published game state corresponds to the completed display frame. We also added a regression test that checks the very first frame on which the door is reported as open.

### Do I have the key now?

The next experiment was the reverse.

Could Codex distinguish two different game states when the screenshots were identical?

We added a key to the game. Walking over it added it to the player’s inventory. Walking away allowed the player to return to the original starting position.

Once the inventory logic was implemented, exposing it to Codex required one additional line.

```rust
has_key: bool = room.has_key,
```

I launched the game, asked Codex to check my inventory, picked up the key and returned to the starting square.

> Do I have the key now?

The [two screenshots](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/P06/PROGRESS.md) were pixel-for-pixel identical.

Codex could tell me that I had the key because the game exposed the information it needed to answer the question.

Of the [230,676 tokens recorded for the inventory query](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/P06/manual-playtest/token-usage.json), 230,016 were cached input, 519 were uncached input and 141 were output.

What made the question answerable was a single bit of game state.

### An emulator designed for agents

This idea eventually extended into RGB Pocket, the Mac emulator that Codex built as part of the project.

Through the [Model Context Protocol (MCP)](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/pocket/mcp/README.md), an agent can connect to a running game, inspect named game state, retrieve screenshots and examine recent frame history.

I can continue playing while Codex observes the game. I can also explicitly hand over control and let it interact with the game itself, then take control back.

This opens up some interesting possibilities for automated playtesting, bug reproduction and regression testing.

It also changes how I think about designing an SDK.

Traditionally, I would spend a lot of time thinking about the API that a developer uses to create a game.

Now I’m also thinking about the API that a coding agent uses to understand a running game.

## How much time and how many tokens?

One of my requirements from the beginning was that the agents record their work.

I was curious about how much of the effort would go into implementation, planning, testing and review.

The first recorded task of the feasibility pilot started on December 7, 2026, at 5:35 p.m. Pacific. The last recorded task finished at 9:03 p.m.

The elapsed time was **3 hours, 27 minutes and 50 seconds**.

The 13 measured task windows accounted for 3 hours, 1 minute and 26 seconds, including waiting. The remaining time was between tasks.

Here’s how the measured token usage was distributed across the different roles.

| Agent role | Tasks | Tokens |
| --- | ---: | ---: |
| Main session | 13 | 99,878,003 |
| QA review | 12 | 19,917,854 |
| Architecture review | 5 | 6,798,049 |
| Planning | 5 | 4,166,889 |
| Security review | 2 | 858,676 |
| **Measured total** | | **131,619,471** |

The review agents alone accounted for roughly 21% of the measured tokens.

I consider that a worthwhile investment given the issues they found.

There’s also an important detail hidden in that 131 million figure.

| Token category | Tokens |
| --- | ---: |
| Cached input | 129,281,408 |
| Uncached input | 1,904,188 |
| Output | 433,875 |
| **Measured total** | **131,619,471** |

**98.2% of the measured tokens were cached input.**

That puts the headline number into perspective. As agents work through a project, they repeatedly operate on context that they have already seen.

These figures are [partial measurements of the initial pilot](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/I01/effort.json). They exclude some planning and shared work, the subsequent performance optimization effort, the emulator, the additional games and the later development of the SDK.

I don’t have a reliable measurement of my own active time or the total dollar cost of the project.

### Running agents in parallel

The initial pilot consisted of a series of dependent tasks. As the project grew, there were more opportunities to parallelize the work.

A good example was adding game inspection, playtesting and persistent saves to [RGB Arcade](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/initiatives/multicart/phase-2.md), a cartridge containing three games.

I divided the implementation across several agents.

| Agent | Responsibility |
| --- | --- |
| Cartridge and integration | Shared runtime, inspection support and combined verification |
| Launcher | Building and launching the correct cartridge |
| Playtesting | Controlling and replaying *The Lost Raven* |
| Persistence | Battery-backed saves and emulator integration |

The [launcher](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/MC08/PROGRESS.md), [playtesting](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/MC10/PROGRESS.md) and [persistence](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/MC12/PROGRESS.md) tasks started within 27 seconds of each other, working from the same commit in separate Git worktrees.

Each had its own responsibilities and acceptance criteria.

The integration work brought their changes together and exercised them as a complete system. All 48 combinations of build options and game order were built twice and produced matching pairs.

The [combined implementation and verification window](https://github.com/pmenglund/rgb/blob/6152c40ef19deee696dfd1606d4564f04838d029/docs/journal/MC14/PROGRESS.md) lasted **50 minutes and 27 seconds**.

That window includes overlapping work. I don’t have a token count for that particular run.

What made parallel development practical was having well-defined interfaces, isolated working directories and ownership of the integration process.

## What I learned

When I started this project, I was primarily interested in how much code Codex could write and how quickly it could write it.

I ended up spending much more time thinking about how to organize the work.

A few things stood out.

**Invest in the specification.** An agent can make a lot of decisions independently when it understands the objective, constraints and acceptance criteria.

**Give agents objective feedback.** Compilers, emulators, automated tests, reference implementations and benchmarks allow agents to evaluate their own progress.

**Make failures useful.** A reproducible failure is an excellent starting point for the next agent.

**Use independent reviewers.** Some of the most interesting bugs were found by agents reviewing assumptions made by other agents.

**Design the development environment with agents in mind.** If an agent needs to understand a running application, think about what information you can expose to help it do that reliably.

That last point is probably the most interesting thing I’ve taken away from RGB.

We spend a lot of time building tools that make developers more productive. Compilers, debuggers, profilers, test frameworks and IDEs are all examples of that.

I think there’s an equally interesting opportunity to build tools that make coding agents more productive.

And when you’re building your own SDK, you have the opportunity to design that support into it from the beginning.

Make it work.

Make it correct.

Make it fast.

**Make it inspectable.**

<style>
.post-single:has(#make-it-inspectable) {
  max-width: 55rem;
  overflow-wrap: anywhere;
}
.post-single:has(#make-it-inspectable) table {
  display: block;
  overflow-x: auto;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
  margin-block: 1.25rem;
  text-align: left;
  overflow-wrap: normal;
}
.post-single:has(#make-it-inspectable) :is(th, td) {
  border-bottom: 1px solid var(--line);
  padding: .5rem clamp(.35rem, 1.2vw, .9rem);
  vertical-align: top;
}
.post-single:has(#make-it-inspectable) th {
  background: #eff5ff;
}
.post-single:has(#make-it-inspectable) figcaption {
  margin-top: .5rem;
  font-size: .94rem;
  color: var(--muted);
}
</style>
