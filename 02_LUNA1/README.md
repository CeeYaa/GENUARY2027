# 02 · LUNA1

![02_LUNA1](P102.jpg)

**Prompt:** Y2K  
**2 Jan 1959, Baikonur:** Luna 1 heads for the Moon, misses it and becomes the first artificial planet.

You aim at the Moon, and you always miss. Each probe is steered so that it passes by a hair, and the Moon steps aside a little.

## Play

| Hand | What it does |
|---|---|
| Click | send a probe straight at the Moon |
| Drag and let go | a slingshot: the probe flies the other way, faster the further you pull |
| Space, green field | press in the middle |
| R, red field | start again |
| S, yellow field | sound on and off |
| F | 4:5 or 9:16 |
| nothing for 8 seconds | the page plays itself |

## Start

1. Install [vvvv gamma](https://www.visualprogramming.net/) 7.4 or newer.
2. Download the **whole repository**. This folder needs its neighbour `00_Videotext_Common`.
3. Open `P102.vl`. The window opens by itself.

If vvvv says that VL.Audio is missing: `nuget install VL.Audio -version 1.9.21`

## How it is made

Open `02_LUNA1.vl` and in it the process `NearMiss`. It is the whole day on one page, read from top to bottom.

What you can learn here:

- A list of moving things
- Steer with one sideways push
- A ball made of stripes

**[The manual](Manual.md)** explains the patch frame by frame, with small changes to try.

## Files

| File | What it is |
|---|---|
| [`P102.vl`](P102.vl) | the window. Open this one |
| [`02_LUNA1.vl`](02_LUNA1.vl) | the page itself, all nodes of the day |
| [`Manual.md`](Manual.md) | how the patch works |
| `P102.jpg`, `P102_patch.png` | the pictures of these two texts |

Saved with vvvv gamma PREVIEW 2026.8.2-cli-0036. Needs VL.Skia (comes with vvvv) and [VL.Audio 1.9.21](https://www.nuget.org/packages/VL.Audio).

[← 01 · FRANKENSTEIN](../01_FRANKENSTEIN/README.md) · [Manual of this day](Manual.md) · [All days](../README.md)
