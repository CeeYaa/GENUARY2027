# GENUARY2027
VVVVGAMMA www.visualprogramming.net and GENUARY www.genuary.art is an artificially generated month of time where we build code that makes beautiful things.
\#genuary #genuary2027 #madewithvvvv

![TempTitle](00_Videotext_Common/TempTitle.jpg)

One teletext page a day. Every page brings together the prompt of the day and something that happened on that date.
Every page is a patch, made only of nodes in VL, the language of [VVVVGAMMA](https://www.visualprogramming.net/). Open it, play it, take it apart.

## Start

1. Install [VVVVGAMMA](https://www.visualprogramming.net/) 7.4 or newer. The same files open in version 7 and in version 8.
2. Download the **whole repository**. The days share the folder `00_Videotext_Common`.
3. Open `01_FRANKENSTEIN/P101.vl`. The window opens by itself. P101 is 1 January, P102 is 2 January.

If vvvv says that VL.Audio is missing, install it: `nuget install VL.Audio -version 1.9.21`

Every day a new folder arrives. The older days stay as they are, so `git pull` is enough.

## Play

| Key | What it does |
|---|---|
| Mouse | click and drag. Every day answers in its own way |
| Space, green field | press in the middle |
| R, red field | start again |
| S, yellow field | sound on and off |
| F | 4:5 or 9:16 |
| nothing for 8 seconds | the page plays itself |

## Learn

| You want to | Look here |
|---|---|
| know what a day is about and how to play it | the `README.md` in its folder |
| know how it is made, and change it | the `Manual.md` in its folder |
| learn the words, or make your own page | [the common manual](00_Videotext_Common/Manual.md) |
| see all days in one window, like on a TV | [All in One](All_in_One/README.md) |

New to vvvv? Read the first half of [the common manual](00_Videotext_Common/Manual.md), then day 01.

## Folders

| Folder | What is in it |
|---|---|
| `01_FRANKENSTEIN` … | one folder per day. `P101.vl` is the window, `01_FRANKENSTEIN.vl` next to it is the page itself |
| [`00_Videotext_Common`](00_Videotext_Common/README.md) | what all days share: page, type, colours, hand, sound |
| [`All_in_One`](All_in_One/README.md) | every page so far in one window |

If you export a day as a program, put a copy of the folder `00_Videotext_Common` next to the folder of the exported program. It reads its texts from there.

## Credits

Concept, selection and direction: Daniel Huber. Patches built together with Claude through vvvv-cli.

## License

- Patches (`.vl`): [MIT](LICENSE)
- Pictures and texts: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), credit: Daniel Huber

Saved with vvvv gamma PREVIEW 2026.8.2-cli-0036. Needs VL.Skia, which comes with vvvv, and [VL.Audio 1.9.21](https://www.nuget.org/packages/VL.Audio).

## 01 · FRANKENSTEIN

[![01_FRANKENSTEIN](01_FRANKENSTEIN/P101.jpg)](01_FRANKENSTEIN/README.md)

Prompt: No AI could do this  
1 Jan 1818, London. "Frankenstein" is published. No name on the cover. Mary Shelley is 20.

Play: Draw a line. Later it repeats your move, slightly wrong.

[Open the day](01_FRANKENSTEIN/README.md) · [How it is made](01_FRANKENSTEIN/Manual.md)

## 02 · LUNA1

[![02_LUNA1](02_LUNA1/P102.jpg)](02_LUNA1/README.md)

Prompt: Y2K  
2 Jan 1959, Baikonur. Luna 1 heads for the Moon, misses it and becomes the first artificial planet.

Play: Aim at the Moon. If you aim well, it steps aside.

[Open the day](02_LUNA1/README.md) · [How it is made](02_LUNA1/Manual.md)
