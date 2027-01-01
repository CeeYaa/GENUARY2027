# 01 · FRANKENSTEIN

![01_FRANKENSTEIN](P101.jpg)

**Prompt:** No AI could do this  
**1 Jan 1818, London:** "Frankenstein" is published. No name on the cover. Mary Shelley is 20.

A string lies between two poles. A click sends a current through it. When you leave it alone, it repeats the last thing you drew, a little more wrong each time.

## Play

| Hand | What it does |
|---|---|
| Click | strike the string, with lightning |
| Drag | pull the string. Later it repeats your move, slightly wrong |
| Space, green field | press in the middle |
| R, red field | start again |
| S, yellow field | sound on and off |
| F | 4:5 or 9:16 |
| nothing for 8 seconds | the page plays itself |

## Start

1. Install [vvvv gamma](https://www.visualprogramming.net/) 7.4 or newer.
2. Download the **whole repository**. This folder needs its neighbour `00_Videotext_Common`.
3. Open `P101.vl`. The window opens by itself.

If vvvv says that VL.Audio is missing: `nuget install VL.Audio -version 1.9.21`

## How it is made

Open `01_FRANKENSTEIN.vl` and in it the process `Frankenstein`. It is the whole day on one page, read from top to bottom.

What you can learn here:

- A spring for every point
- Small steps are calmer
- Remember a gesture

**[The manual](Manual.md)** explains the patch frame by frame, with small changes to try.

## Files

| File | What it is |
|---|---|
| [`P101.vl`](P101.vl) | the window. Open this one |
| [`01_FRANKENSTEIN.vl`](01_FRANKENSTEIN.vl) | the page itself, all nodes of the day |
| [`Manual.md`](Manual.md) | how the patch works |
| `P101.jpg`, `P101_patch.png` | the pictures of these two texts |

Saved with vvvv gamma PREVIEW 2026.8.2-cli-0036. Needs VL.Skia (comes with vvvv) and [VL.Audio 1.9.21](https://www.nuget.org/packages/VL.Audio).

[Manual of this day](Manual.md) · [All days](../README.md)
