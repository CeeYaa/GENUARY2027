# All in One

`All_in_One.vl` shows every page so far in one window, like a television with a remote control. It needs the folders of all days.

| Key | What it does |
|---|---|
| 1 0 1 | go to a page |
| Left, Right | turn the page |
| cyan field | next page |

Inside a page everything works as in the single day: mouse, Space, R, S and F.

## How it is made

- **Remote** listens to the digits and the arrows and says which page is wanted.
- **Pages** has one node per day. Only the day you see is calculated, all the others wait. So 31 days cost no more than one.
- **Sound** and **Window** are the same as in a single day.

A day knows nothing about the others. It gets the `Hand` and returns `Layer` and `Tone`. That is why the same file runs alone and in here.

[The common manual](../00_Videotext_Common/Manual.md) · [All days](../README.md)
