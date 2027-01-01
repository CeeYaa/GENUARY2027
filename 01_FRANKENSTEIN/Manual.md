# 01 · FRANKENSTEIN: how it is made

*No AI could do this*

A string lies between two poles. A click sends a current through it. When you leave it alone, it repeats the last thing you drew, a little more wrong each time.

New to vvvv? [The common manual](../00_Videotext_Common/Manual.md) explains the words, how to look inside a node and how to change a number.

## 1 · Read the patch

Open `P101.vl`. You see four frames: hand, day, sound, window. The day is the node `Frankenstein`. Middle-click it to go inside.

![The process Frankenstein](P101_patch.png)

Every frame is one thought. Read them from top to bottom:

1. **Hand**: When nobody plays, Mimic taps or repeats the remembered gesture with a growing error.
2. **Strike**: A click kicks the string at its place.
3. **String**: 61 points on springs. While pressed, the hand pulls them along.
4. **Echo**: Two older positions, a new one every three steps.
5. **Picture**: Echoes behind, the string in front, two poles, the lightning.
6. **Page**: The picture goes into the teletext page, with prompt, news and cross.

## 2 · The parts

A process remembers something or draws something. Middle-click one to look inside.

| Process | What it does |
|---|---|
| `FrankensteinScene` | Red table, the string with its two echoes, two poles and the lightning. |
| `Mimic` | Remembers how you drag and repeats it wrong. |
| `Pole` | A yellow clamp with a minus sign. |
| `Lightning` | The bolt from below, just under half a second. |

An operation only calculates: the same input always gives the same result. They are all in *Definitions*.

| Operation | What it does |
|---|---|
| `Strike` | The strike: a bell with waves around the place At. |
| `Swing` | The string: four small steps. Neighbours pull, the hand pulls at At to the height To. |
| `StringLine` | Heights become a line. At rest it breathes a little. |

## 3 · What you can learn here

**A spring for every point** (in `Swing`)  
The string is a list of 61 heights and 61 speeds. Every point is pulled towards its two neighbours, towards zero, and is slowed down a little. That is all it takes to get a string that moves like a real one.

**Small steps are calmer** (in `Swing`)  
The sum runs four times per step in a `Repeat` region. Strong springs explode when the step is too large. Four small steps cost little and stay stable.

**Remember a gesture** (in `Mimic`)  
While you press, every place is added to a list. When you let go, the list is kept if it is long enough. Playing it back is only reading it one entry at a time.

## 4 · Try it

Change one number while the patch is running, and watch what happens. `Ctrl+Z` brings the old one back.

- In `Swing`, change the `1.5` to `0.2`. That is the brake: now the string swings much longer.
- In `Frankenstein`, change the `3` in frame 4 to `8`. The two echoes hang further behind.
- In `FrankensteinScene`, change the `34` to `6`. The string becomes a thin wire.

[The page of this day](README.md) · [All days](../README.md)
