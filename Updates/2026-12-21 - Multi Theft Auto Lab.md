---
type: update
date: 2026-12-21
project:
  - Multi Theft Auto
publish: true
---
If you know anything about me, you'll know I learned programming from making game mods, specifially mods for GTA San Andreas and for Multi Theft Auto.

I have the itch to make something again. I have been learning a lot of the past 10 or so years and i thought now might be a time to look back on what I did, and see how far I have come.

I am glad I did this. I felt like I hadn't come any further, learned anything new, improved really at all.

Oh I was wrong.

Looking back on my old code is embarrassing, ways I thought were the only and best possible way to do something, seem like the worst and plenty of alternatives come to mind.

So lets have a little fun. Let's make a freeroam server to try out all of my mad scientist experiments.

## What happens if I just keep driving?

I've been entertaining the idea of starting another Multi Theft Auto server. With the assistance of AI agents, I think some of the more ridiculous ideas I've had over the years might actually be achievable by one person.

I wanted to do something really experimental. One of my initial thoughts was an infinitely generated Backrooms server. Another was utilizing all of MTA's available dimensions to create one enormous, interconnected world.

Somewhere along the way, those ideas evolved into something resembling *The Long Drive*, with zombies, multiplayer, vehicle maintenance, scavenging, and some genuinely weird shit to discover along the way.

I'm particularly fond of the idea of using the radio in your car to tune into alternate realities. Imagine discovering a particular frequency that, when tuned to while driving through a specific tunnel, deposits you into an entirely different version of the world.

Anyway, before I get too carried away designing a game I may never actually make, I wanted to explore some of the technical limitations.

### How big could we make the world?

MTA supports 65,536 dimension IDs. Conveniently, that works out to a 256 × 256 grid.

If I were to allocate a usable area of 4 × 4 kilometers to each dimension, I could theoretically construct a world measuring 1,024 kilometers across, with a total area of 1,048,576 square kilometers.

Driving from one end to the other at 100 km/h would take over ten real-world hours.

Obviously, I have very little interest in spending the remainder of my natural life placing trees in the MTA map editor, so procedural generation would be a necessity.

### Generating terrain at runtime

One of my initial assumptions was that I would be limited to replacing existing GTA models. Apparently, I've been away from MTA for a while, because [engineRequestModel](https://wiki.multitheftauto.com/wiki/EngineRequestModel) allows you to allocate additional model IDs dynamically.

Even more interesting is that both [engineLoadDFF](https://wiki.multitheftauto.com/wiki/EngineLoadDFF) and [engineLoadCOL](https://wiki.multitheftauto.com/wiki/EngineLoadCOL) accept raw binary data.

So, could I generate the actual terrain geometry and its corresponding collision mesh in Lua, in memory, fast enough to keep up with someone driving down the highway?

I had ChatGPT put together a proof of concept using Lua 5.1.5 and benchmark three different terrain resolutions.

Each chunk represents 250 × 250 meters of terrain, generated using four layers of procedural noise, with a section graded for a highway.

| Resolution | Triangles | Average generation time |
| --- | ---: | ---: |
| 16 × 16 | 512 | 0.34 ms |
| 32 × 32 | 2,048 | 1.16 ms |
| 64 × 64 | 8,192 | 4.59 ms |

The trick is to generate the underlying mesh topology once and reuse it. The triangle indices, horizontal vertex positions, UV coordinates and much of the binary structure remain identical. The elevation and vertex colors change with the terrain.

The generated files were also independently parsed using DragonFF. All 27 sample pairs passed validation, and all 36 adjacent terrain boundaries matched perfectly.

These benchmarks were performed in standalone Lua. I still need to determine how much overhead GTA introduces when actually loading, rendering and applying collision to these models.

Assuming a 5 × 5 grid of active chunks around the player, driving in a straight line at 200 km/h would require five new chunks every 4.5 seconds.

At the medium resolution, generating those five chunks averaged 5.81 milliseconds.

I'm considerably less concerned about Lua being able to keep up now.

### World borders

This is where I'm currently stumped.

Imagine I'm driving down the highway at 200 km/h with someone chasing me. I'm approaching the eastern edge of the map and need to transition into the western edge of the next dimension.

There's another player parked on the shoulder just beyond that boundary.

I can simulate the presence of that player in my dimension and vice versa. I can generate the terrain ahead of time. I can theoretically preserve my velocity, rotation and relative position when transitioning between dimensions.

But what happens if there is even a quarter-second interruption during that transition?

At 200 km/h, I've traveled almost 14 meters in that time.

What happens if that player pulls out in front of me? What happens to the person chasing me? How do I reconcile a collision that should have occurred while one of us was waiting for the game to load?

One potential solution is to allow dimensions to geographically overlap.

| Dimension | Start | End |
| --- | ---: | ---: |
| 1 | 0 km | 4 km |
| 2 | 2 km | 6 km |
| 3 | 4 km | 8 km |
| 4 | 6 km | 10 km |

This would give me two kilometers of identical terrain between adjacent dimensions, or roughly 36 seconds of opportunity to transition a player traveling at 200 km/h.

It also introduces an interesting possibility.

Why do I need to transition the person driving down the highway at all?

I could potentially transition the stationary player into my dimension before I ever encounter them. The server could determine which players belong together based on their proximity, direction of travel and current interactions.

Of course, this only postpones the problem. Eventually, someone has to move, and a sufficiently long chain of interacting players could span multiple dimensions.

Another possibility would be designing sections of highway that occupy identical physical coordinates in adjacent dimensions. A winding mountain tunnel, for example, could allow me to change the player's dimension without changing their physical position. MTA even supports making objects visible across all dimensions using dimension `-1`.

Whether any of this can be accomplished without a perceptible interruption remains to be seen.

### What next?

I have a small experimental MTA resource ready to test the terrain generation and collision loading. Beyond that, I'd like to experiment with transitioning moving vehicles between dimensions, preserving their momentum, and eventually introducing additional players into the equation.

I'm particularly interested in seeing how much of the world's design I could automate. Generating elevation, geographical regions, road networks, settlements and individual buildings, then applying another layer of procedural generation to simulate the aftermath of an apocalypse.

I like the idea of creating a world so large that even I haven't explored it all. Someone could send me a screenshot of something they discovered on my own server, and I could genuinely have no idea where the hell they are.

For the time being, though, I have a pretty good idea of how to generate a million square kilometers of terrain, and some asshole parked on the side of the road is giving me problems.