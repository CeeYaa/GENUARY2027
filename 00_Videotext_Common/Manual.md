# Teletext in vvvv: the common manual

How to read these patches, how to change them, and how to make your own page. All made of nodes. No C#.

## Words you will meet

| Word | What it means |
|---|---|
| Node | a box that does one job. Many connected nodes are a patch |
| Pin | the small connectors of a node: inputs at the top, outputs at the bottom |
| Link | the line from an output to an input. Values flow down along it |
| Process | a node that remembers something from one step to the next. It has a bar at the top and at the bottom |
| Operation | a node that only calculates. The same input always gives the same result |
| Pad | a small circle with a name. It keeps a value until the next step. One part of the patch writes it, another one reads it |
| Region | a frame around nodes. `ForEach` and `Repeat` run them several times, `Cache` only when an input has changed |
| Spread | a list of values |
| Layer | something drawn. A `Group` stacks layers: further right means further in front |
| Step | the days run at 25 steps per second. One step is 0.04 seconds |

## How to read a patch

Every patch here is built in the same way. Coloured frames with numbers, read from top to bottom. The text on the left says what happens in the frame. Below it, after *Formula*, stands the same calculation as one line of text.

| You want to | Do this |
|---|---|
| go inside a node | middle-click it, or `Alt` + left-click |
| go back | `Alt` + `Left` |
| see what a value is right now | hover the pin or the link |
| change a number | hover the pin, then drag up or down with the right mouse button, or double-click and type |
| find a number | pins that are drawn a little larger carry a value of their own |
| look for a word in the patch | `Ctrl` + `F` |
| undo | `Ctrl` + `Z` |

You do not have to stop anything. The page runs on while you change it.

## How a page is made

1. `Solo` turns mouse and keyboard into one value, the `Hand`. When nobody plays for eight seconds, it says so.
2. The day gets the `Hand` and nothing else. `Play` splits it into click, drag and release.
3. The day draws its picture with the blocks below. The picture is 1080 wide and 54 high per row: 15 rows in 4:5, 23 rows in 9:16. Down is plus.
4. `Page` puts it into the teletext page. `Screen` draws it at 60 pixels wide and enlarges it hard. That is where the blocks come from.
5. The day returns two things: `Layer`, the finished page, and `Tone`, a frequency for `Speaker`. 0 is silence.

**Colours are numbers.** Teletext has only eight: 0 black, 1 red, 2 green, 3 yellow, 4 blue, 5 magenta, 6 cyan, 7 white. The three bits of the number switch red, green and blue on.

## Drawing

| Block | What it draws |
|---|---|
| `Sheet` | The ground, one colour over the whole picture. |
| `Disc` | A filled circle. |
| `Hoop` | A ring. |
| `Box` | A rectangle from its top left corner. |
| `Shape` | A filled form made of points. |
| `Ribbon` | The area between two lines with the same number of points. |
| `Triangles` | Any number of filled triangles in one go. Three points and one colour each. |
| `Pen` | A line with round ends. |
| `Pens` | Many lines of one colour in one go. Pen draws a single one. |
| `Dots` | Many discs, each with its own size and colour. |
| `Cells` | Single blocks, counted in columns and rows. |
| `Letters` | A line of text in dot type. 30 columns, rows of 18 pixels. |
| `Ink` | A teletext colour without soft edges. |

## Page and hand

| Block | What it does |
|---|---|
| `Play` | Turns the hand into click, drag and release. If nobody plays, Point and Press come from the day. |
| `Screen` | The blocks are made here: draw small, enlarge hard. |
| `Page` | The teletext page: header, prompt, picture, news, four colour keys. |
| `Cross` | The pointer: a white cross of blocks with a black edge. |
| `Head` | Page number, clock and prompt. |
| `Prompt` | The coloured band with the prompt in double height. |
| `News` | What, when, where, and the four colour keys below. |
| `Keys` | The four colour keys. |

## Small calculations

| Operation | What it does |
|---|---|
| `ClockText` | Clock in the header: the real time of this computer. |
| `PathOf` | The paths of all characters of a text, one after the other. Line 1 of the file names the characters, then one line per character follows. |
| `Tint` | Teletext colour: 1 is red, 2 green, 4 blue, mixed in between. |
| `Dice` | A dice without memory: same number in, same number from 0 to 1 out. |
| `Heading` | Direction from an angle in cycles, y points down. |
| `Ease` | Soft step: 0 before From, 1 after To. |
| `Bell` | Bell: 1 in the middle, falls to 0 on both sides. |
| `Wrap` | Remainder of a division, always positive. |
| `Tap` | Demo: tap once every Period seconds. |
| `Drag` | Demo: every Period seconds, drag for as long as Length says. |
| `Curve` | A round line through all points (Catmull-Rom). |
| `Between` | The area between two lines as triangles: two for each pair of neighbouring points. |
| `Sign` | Sign: 1 or −1. |
| `Turned` | Rotate an arrow, angle in cycles. |
| `Toward` | One step towards a target, at most Reach far. |
| `Nearest` | The point nearest to a place. Without points: index −1. |

## The window of a day

In `Solo.vl` and `Sound.vl`:

| Block | What it does |
|---|---|
| `Solo` | Mouse and keyboard become the hand of the day. Leave it alone and the day plays itself. |
| `LetterKeys` | R starts again, F changes the format, S is the sound, Space presses in the middle. |
| `ColourKeys` | The bottom row of the page: red, green and yellow can be clicked. |
| `Settings` | Every wish has a letter and most have a colour. Format and sound are remembered. |
| `Beat25` | 25 steps per second, on every machine. |
| `Player` | Who plays, and where in the picture? |
| `Quiet` | After eight quiet seconds the day plays itself. |
| `Touch` | From the page to the picture: 1080 wide, 54 per row, it starts below the title. |
| `Fit` | Scales the page to the window. |
| `Speaker` | A simple square wave. Short taps ring out, held tones stay. |

## Make it fast

- **Many things, one call.** A hundred single strokes cost a hundred calls. `Pens` draws many lines of one colour in one go, `Triangles` many triangles in any colours. For day 18 that made the page more than three times as fast.
- **Fill with ribbons.** A large form with many corners is slow. `Ribbon` fills the area between two lines with triangles.
- **Do slow work once.** News, keys and prompt sit in `Cache` regions. They are built again only when something in them changes.
- **Lists that do not grow.** Sparks, trails and rings use the oldest place again. So a page runs for days without getting slower.
- **Switch off what nobody sees.** Most blocks have an input `Enabled`.

Press `F2` in the window to see how fast the page is.

## Make your own day

1. Copy the folder of a day, for example `01_FRANKENSTEIN`, and leave the copy next to `00_Videotext_Common`.
2. Open `P101.vl` in the copy. The window opens.
3. Go into the process of the day and delete the frames in the middle. Keep the first one (*Hand*) and the last one (*Page*).
4. Put a `Sheet` in, then a `Disc` at `Play.Mouse`. Connect both to a `Group`, and the `Group` to `Page.Picture`. Now something follows your hand.
5. Go on from there, one node at a time, so that you always see something.
6. Prompt, date and news come from `data/pages.txt`. `Page.Day` is the number of the line.

## Four traps

| Trap | What helps |
|---|---|
| A loop in the patch | If a value has to go back up, write it into a pad and read it in the next step. |
| `Hit` or `Down`? | `Hit` is true for one step only, when the hand goes down. `Down` stays true as long as it is pressed. |
| An angle looks wrong | A full turn is 1, not 360. |
| Everything is upside down | y points down: 0 is the top edge of the picture. |

[The files in this folder](README.md) · [All days](../README.md)
