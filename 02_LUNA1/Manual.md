# 02 · LUNA1: how it is made

*Y2K*

You aim at the Moon, and you always miss. Each probe is steered so that it passes by a hair, and the Moon steps aside a little.

New to vvvv? [The common manual](../00_Videotext_Common/Manual.md) explains the words, how to look inside a node and how to change a number.

## 1 · Read the patch

Open `P102.vl`. You see four frames: hand, day, sound, window. The day is the node `NearMiss`. Middle-click it to go inside.

![The process NearMiss](P102_patch.png)

Every frame is one thought. Read them from top to bottom:

1. **Hand**: When nobody plays, a probe starts from the lower left every 2.8 seconds.
2. **Launch**: A click aims straight at the Moon. Dragging pulls a slingshot.
3. **Flight**: Up to eleven probes. Every one is steered and pushes the Moon a little.
4. **Moon**: A spring pulls it back to its place.
5. **Picture**: Trails, Moon, probes, slingshot.
6. **Page**: The picture goes into the teletext page, with prompt, news and cross.

## 2 · The parts

A process remembers something or draws something. Middle-click one to look inside.

| Process | What it does |
|---|---|
| `Flight` | The list of probes. Each one is steered so that it misses by a hair. |
| `MoonPath` | The Moon hangs on a spring. |
| `NearMissScene` | Trails, Moon, probes and the slingshot. |
| `Probes` | Trails and heads, each probe in another colour. |
| `Moon` | A ball of stripes that turns slowly. |

An operation only calculates: the same input always gives the same result. They are all in *Definitions*.

| Operation | What it does |
|---|---|
| `Flyby` | Flyby: in front of the Moon the probe turns away, and the Moon takes the recoil. Behind it the probe turns further. |

## 3 · What you can learn here

**A list of moving things** (in `Flight`)  
Places, speeds, trails and the question "is it still flying?" are four lists with the same order. A new probe is added at the end, and `TakeLast` keeps only the newest eleven.

**Steer with one sideways push** (in `Flyby`)  
The dot product tells whether the Moon is in front or behind. The sideways distance tells how close it will be. Both together decide how far the probe turns in this step.

**A ball made of stripes** (in `Moon`)  
Twenty flat boxes, one per row. The width of each comes from the circle formula (Pythagoras). The colours move through the rows, and the ball seems to turn.

## 4 · Try it

Change one number while the patch is running, and watch what happens. `Ctrl+Z` brings the old one back.

- In `MoonPath`, change the `0.928` to `0.99`. The Moon hardly slows down any more and sways for a long time.
- In `Flyby`, change the `0.0318` to `0.1`. The probes turn away in a much tighter curve.
- In `NearMiss`, change the `2.8` in frame 1 to `0.7`, then wait. The page plays itself with four times as many probes.

[← 01 · FRANKENSTEIN](../01_FRANKENSTEIN/Manual.md) · [The page of this day](README.md) · [All days](../README.md)
