# Keys

One grammar for the keyboard, from the desktop inward: the same idea is the same key in Umbriel, in tmux and in nvim, and no outer layer takes a key an inner one needs. Caps Lock is a second Ctrl everywhere, the console included.

## Synopsis

After reading this chapter, you will know:

- the grammar: which modifier belongs to which layer, and what plain, Shift and Ctrl do in each
- how to move between and arrange windows on the desktop, windows and sessions in tmux, and splits in nvim
- what Caps Lock does, and how to have it back
- where each layer's keys are set, so you can change one

Before reading it, you should know:

- how the console, tmux and the editor are set up: [The first hour](the-first-hour.md)
- what Umbriel and Noctalia are, if you use a desktop: [The desktop](desktop.md)

## Why it works this way

Keys pass inward. On the desktop a key reaches Umbriel first, then the terminal, then tmux, then the program in the pane: nvim, yui or the shell. A key only clashes when an outer layer takes one an inner layer needs, so each layer has a modifier of its own and leaves the others alone:

| layer | modifier | its leader |
| --- | --- | --- |
| Umbriel, the desktop | Super | `Super+Space`, or a tap of Super: the launcher |
| tmux | Alt | `Alt+Space`, the prefix |
| nvim | `Ctrl+w` for splits | `Space` |

Inside each layer the same three rules hold. **hjkl** is the typing path, so every movement exists on the home row, and the **arrows** do the same for one-handed, casual use. **Plain** goes somewhere, **Shift** takes the thing along, and **Ctrl** resizes it. A resize moves the bottom-right corner: `h` narrower, `l` wider, `j` taller, `k` shorter, wherever the window or pane sits. And nothing uses a modifier and a number to get somewhere: you step with hjkl, or pick from an overview.

So once you know that Super is the desktop and Alt is tmux, the rest follows: `Super+l` is the next column, `Alt+l` the next tmux window, and the prefix then `l` the pane to the right.

## Moving around the desktop

Windows sit in columns on a strip that scrolls sideways, one strip per workspace.

1. `Super+h` and `Super+l` move the focus to the column on the left or right.
2. `Super+j` and `Super+k` move it to the window below or above in the column. Past the bottom or top of the column they carry on to the next or previous workspace.
3. Add Shift to take the window with you: `Super+Shift+h` and `Super+Shift+l` move the column, `Super+Shift+j` and `Super+Shift+k` move the window down or up, and past the edge onto the next or previous workspace.
4. Add Ctrl to size it: `Super+Ctrl+h` and `Super+Ctrl+l` make the column narrower or wider. `Super+Ctrl+k` maximizes the window and `Super+Ctrl+j` steps it back down, from fullscreen or maximized to its place in the column, and from there to minimized. With no window focused, `Super+Ctrl+k` brings back the one minimized last.

The arrows do the same as hjkl throughout. `Super+O` shows every workspace at once to pick from.

## Moving around tmux

Alt reaches tmux without the prefix:

1. `Alt+h` and `Alt+l` go to the previous or next window; `Alt+j` and `Alt+k` to the next or previous session.
2. `Alt+Shift+h` and `Alt+Shift+l` swap the window with its neighbour; `Alt+Shift+j` and `Alt+Shift+k` move it to the next or previous session, and you go with it.
3. The prefix is `Alt+Space`; `Ctrl+b` works too. After it, hjkl selects a pane and keeps doing so without the prefix for a moment, Shift+hjkl swaps the pane that way, and Ctrl+hjkl resizes it by its corner, also repeating.
4. After the prefix, `s` splits the pane below and `v` beside, as `Ctrl+w s` and `Ctrl+w v` do in nvim. `w` lists every session and window to pick from, `m` joins a pane from another window into this one, `M` sends this pane elsewhere, and `Space` opens a menu of the rest.

Inside tmux, fish's `Alt+←` and `Alt+→` (directory history), `Alt+h` (the manual page; `F1` still opens it) and `Alt+l` (list the token) give way to these. The bar turns its `Nerv` block yellow while tmux waits for a key after the prefix.

## Moving around nvim

`Ctrl+w` then hjkl moves to a split, as in any vim, and `Ctrl+h`, `Ctrl+j`, `Ctrl+k` and `Ctrl+l` alone do the same. `Ctrl+w` then Shift+hjkl moves the split to that side. `Ctrl+w` then Ctrl+hjkl, or Ctrl and an arrow, resizes it by its corner, one step each time. `Ctrl+w s` and `Ctrl+w v` split.

## Caps Lock

Caps Lock is a second Ctrl, on top of whatever layout the machine has: on the desktop and on every console. The setting is the machine's, in `/etc/vconsole.conf`, beside the layout:

```
$ grep XKB /etc/vconsole.conf
XKBLAYOUT=us
XKBVARIANT=dvorak
XKBOPTIONS=ctrl:nocaps
```

To have Caps Lock back, empty the line, `XKBOPTIONS=`, rather than deleting it: a file that names no options at all is given `ctrl:nocaps` once, when the keyboard package that brought this is installed or updated, and a line that is there, even empty, is never touched. Other XKB options go on the same line, separated by commas, such as `ctrl:nocaps,compose:ralt`; the console applies the ones that give Caps Lock a job (`ctrl:nocaps`, `ctrl:swapcaps`, `caps:escape`, `caps:swapescape`, `caps:none`), and the desktop and kmscon apply all of them. The console changes at the next boot; the desktop at the next login.

## Changing a key

Each layer has a file of yours whose settings win over Nerv's, and no update touches it:

| layer | Nerv's | yours |
| --- | --- | --- |
| Umbriel | `/usr/share/umbriel/config.toml` | `~/.config/umbriel/config.toml` |
| tmux | `/etc/tmux.conf` | `~/.config/tmux/tmux.conf` |
| nvim | `~/.config/nvim/plugin/keys.lua`, copied into a new account | the same file |

Umbriel takes a file of yours instead of the desktop's, so start it with the desktop's and add to it; a `[keybinds]` entry replaces or adds one chord and leaves the rest:

```toml
[include]
files = ["/etc/xdg/umbriel/config.toml"]

[keybinds]
"Mod+Escape" = "session-quit"
```

Umbriel applies the file when you save it. tmux reads yours at start, and the prefix then `r` reads both again.

## Reference

Umbriel, where `Mod` is Super:

| keys | |
| --- | --- |
| `Mod` alone, `Mod+Space` | the launcher |
| `Mod+Return` | a terminal |
| `Mod+H/L`, `Mod+Left/Right` | focus the column left or right |
| `Mod+J/K`, `Mod+Down/Up` | focus the window below or above, then the next or previous workspace |
| `Mod+Shift+H/L`, `Mod+Shift+Left/Right` | move the column |
| `Mod+Shift+J/K`, `Mod+Shift+Down/Up` | move the window down or up, then onto the next or previous workspace |
| `Mod+Ctrl+H/L`, `Mod+Ctrl+Left/Right` | narrower, wider |
| `Mod+Ctrl+K`, `Mod+Ctrl+Up` | maximize; with nothing focused, bring back the last minimized window |
| `Mod+Ctrl+J`, `Mod+Ctrl+Down` | leave fullscreen or maximize, then minimize |
| `Mod+R`, `Mod+Shift+R` | cycle the column's width |
| `Mod+F` | fullscreen |
| `Mod+T` | float the window |
| `Mod+S` | show or hide the scratchpad; `Mod+Shift+S` sends the window there, `Mod+Ctrl+S` brings it back |
| `Mod+O` | the overview of every workspace; the top-left corner opens it too |
| `Mod+1`…`9`, `Mod+Shift+1`…`9` | go to a workspace, or send the window there |
| `Mod+Q`, `Mod+Escape` | close the window |
| `Mod+Alt+L` | lock the screen |

The session ends from the session button in the control center on the bar, or `noctalia msg panel-toggle session`.

tmux, where the prefix is `Alt+Space` or `Ctrl+b`:

| keys | |
| --- | --- |
| `Alt+H/L`, `Alt+Left/Right` | previous, next window |
| `Alt+J/K`, `Alt+Down/Up` | next, previous session |
| `Alt+Shift+H/L`, `Alt+Shift+Left/Right` | swap the window left, right |
| `Alt+Shift+J/K`, `Alt+Shift+Down/Up` | move the window to the next, previous session |
| prefix, `h/j/k/l` or arrows | select a pane (repeats) |
| prefix, `Shift` + `h/j/k/l` or arrows | swap the pane that way |
| prefix, `Ctrl` + `h/j/k/l` or arrows | resize by the corner (repeats) |
| prefix, `s` / `v` | split below / beside |
| prefix, `m` / `M` | join a pane here / send this pane elsewhere |
| prefix, `w` | pick a session or window |
| prefix, `Space` | the menu |
| prefix, `r` | read the configuration again |

nvim:

| keys | |
| --- | --- |
| `Ctrl+h/j/k/l`, `Ctrl+w` `h/j/k/l` | focus a split |
| `Ctrl+w` `H/J/K/L`, `Ctrl+w` `Shift` + arrows | move the split to that side |
| `Ctrl+w` `Ctrl` + `h/j/k/l` or arrows | resize by the corner |
| `Ctrl+w` `s` / `v` | split below / beside |
