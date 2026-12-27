# nerv-tui

The look every Nerv terminal interface shares — cage, magi, yui, the installer and S2's dashboard — as a Rust library (`src/nerv-tui`, on ratatui). It is how a new interface gets the same colours, keys and shapes as the others without drawing them again. This page says what each part is for; each module's documentation says how to use it.

## Colour

`theme()` is Myelin by role: `brand`, `focus`, `attention` (what waits on you), `ok`, `busy` (what is at work), `danger`, `warm`, `outside`, and the neutrals from `bg` to `faint`. An interface draws in these roles, never in raw colours, so yellow means "this waits on you" everywhere. `NERV_THEME=light` switches every interface to Myelin's light mode.

A frame is drawn in Myelin's values and then brought to what the terminal can show by `theme::lower`:

| the terminal | what it gets |
| --- | --- |
| `COLORTERM=truecolor` | every value, the ground painted |
| a `…-256color` `TERM` | the nearest of the 256-colour table (its grey ramp for Myelin's greys), the ground the terminal's own |
| a Linux console (`TERM=linux`) | the sixteen colours, by the hue each value leans to |
| `NO_COLOR` | none: the chosen row, a key and a filled meter reversed, an accent bold |

`NERV_COLOR=truecolor|256|16|none` overrides what is detected.

## Shapes

| module | what it is |
| --- | --- |
| `panel` | the rounded frame every region is drawn in, its title inset in the top rule; `too_small` says what an interface needs instead of drawing it unreadably |
| `tabs` | a tab bar, each page with its key, the open one a chip; where each tab is, for a click |
| `hints` | one table of keys from which both the footer and the help are drawn, so they cannot disagree |
| `keys` | the leader, `ctrl+space`, which opens an interface's commands |
| `picker` | a searched list, and the path of pickers a command menu is |
| `form` | named values set one at a time: choices made at run time, a note after each value, and rows that are off, with why, which the arrows pass over |
| `field` | a line of text being edited |
| `card` | what is asked or told over everything, with what is behind dimmed; `Ask` is a question that only `y`/`enter` or `esc`/`n` answers, and shows the command that does what yes does |
| `notice` | a notice in the footer's corner for eight seconds, in the colour of how it went; a failure is also kept until dismissed |
| `chart` | readings over time: columns fixed to the clock, where a gap is no reading and never a zero; bars in eighths, a sparkline, a meter, and the axis of time with events marked |
| `log` | a file followed as it grows, reading only what was appended, and a view of it that keeps to the newest until scrolled back |
| `motion` | brief effects when something opens, changes or asks; `NERV_MOTION=off` turns them off |
| `term` | the terminal taken and given back, even after a crash: raw mode, the alternate screen, paste, the mouse |
| `text` | text wrapped, cut and padded to a width, and sizes as people read them |
