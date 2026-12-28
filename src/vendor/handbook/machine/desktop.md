# The desktop

Umbriel, Noctalia and foot, for machines that install one: getting a desktop, logging in, the keys you use, the shell around your windows, the live background and the screensaver, the browser, X11 programs, sound, the power profile and the keyboard.

## Synopsis

After reading this chapter, you will know:

- how to install a desktop, log in, and find your way around Umbriel's windows and Noctalia's bar
- what the live background and the screensaver do, and how to turn them off
- how light and dark, the displays, the terminal, the browser and the file manager are set up
- how X11 programs, sound, the power profile and the keyboard layout work on the desktop
- where each setting lives, so that your changes outlast every update

Before reading it, you should know:

- how to install software and become root: [The first hour](the-first-hour.md)
- that the GPU belongs to the operating system: [What Nerv is](what-nerv-is.md#where-it-departs)

## Why it works this way

A Linux desktop is usually assembled piece by piece, with a theme that covers some programs and not others. Nerv ships one desktop, made as a whole. The compositor, the shell, the terminal, the browser, the file manager and every GTK program share one set of colours, one typeface and one light or dark mode, and change together when you change it.

Everything on the screen is drawn by the GPU, through the same service every other program uses, video included.

Your settings are kept apart from Nerv's: what you choose lives in your home and wins over Nerv's defaults, so an update never undoes it.

And the desktop sends nothing anywhere unless you ask: no telemetry, no downloads at start, and no indexing of your files.

## Installing a desktop

The `workstation-gui` profile installs one, from the start or onto a console machine later:

```
$ doas dnf install nerv-workstation-gui
```

Nothing in it touches the boot path, so it installs into the running system without an update. The graphical login comes with it and takes over the first console from the next boot; `doas systemctl start greetd.service` brings it up now instead. A session needs the `seat` group, which arrives with the desktop: the machine's administrators, the accounts in `wheel`, are put in it then, and any other account joins with `doas usermod -aG seat you` and logs in again ([Groups](accounts-and-keys.md#groups)).

## Logging in

The greeter takes over the first console and logs you in to an Umbriel session. Without it, log in on a free console, `Ctrl+Alt+F2`, and start one by hand:

```
$ umbriel-session
```

`Ctrl+Alt+F1` goes back to the first console. A session starts only at the machine itself, never over SSH, and only once the GPU service is running, since every window is drawn through it.

## Umbriel

Umbriel is the compositor: it draws the windows and decides where they go. Windows sit in columns on a strip that scrolls sideways, each new one opening at half the screen's width, and every display has its own workspaces.

`Mod` is the key with the logo on it. The keys follow one grammar with tmux and nvim, Super for the desktop: `Super+hjkl` or the arrows to move the focus, Shift to move the window, Ctrl to size it; [Keys](keys.md) has them all.

Umbriel's settings for the desktop are in `/etc/xdg/umbriel/config.toml`. It includes Nerv's defaults, `/usr/share/umbriel/config.toml`, which include upstream's annotated example of every setting, `upstream.toml` beside them. A `~/.config/umbriel/config.toml` of your own replaces the desktop's file, so start it with these lines; what you set below them wins:

```
[include]
files = ["/etc/xdg/umbriel/config.toml"]
```

An older account's own file, which includes `/usr/share/umbriel/config.toml`, needs no change. Umbriel applies a change the moment you save it. `umbriel outputs` lists the displays it drives.

The pointer is Phinger, light on Nerv's dark surfaces; `[input.cursor] theme` and `size` in your config choose another from `/usr/share/icons`, such as `phinger-cursors-dark`.

## Minimized windows

A window's minimize button, or a click on its taskbar icon while it has the focus, hides it; its icon stays in the taskbar, marked with a minus, and a click brings it back, in a column of its own after the one you are working in. Pinned and fullscreen windows do not minimize.

## Noctalia

Noctalia is the shell around your windows: the bar, the launcher, notifications, the wallpaper and the lock screen. Its wallpaper is the one you see while the [live background](#the-live-background-and-the-screensaver) is off. It comes in Myelin, Nerv's colours, set in Nerv's own typeface, Ashinoko, and dark.

Nerv's settings for it are in `/etc/xdg/noctalia/nerv.toml`. What you choose in its Settings panel, saved in `~/.local/state/noctalia/settings.toml`, and anything you put in `~/.config/noctalia/` win over Nerv's, and an update never touches either.

Umbriel's borders, title bars and overview wear the same colours, and change with them when the shell switches between dark and light.

## The live background and the screensaver

The desktop's background is drift: a slow flight through a field of light, drawn on the GPU for every display, at most 24 frames a second and at half the display's resolution, which the compositor scales up. After five minutes without input the same flight comes to the front of every display as the screensaver, and the first key or click puts the desktop back; that key or click reaches no window. A program that asks the compositor to keep the display awake, as video players do and as the caffeine button on the bar does, keeps the screensaver away. The screensaver never locks the machine and never turns a display off.

`drift off` gives the background back to Noctalia's wallpaper, which then shows the frame that was on screen, saved at the display's full resolution; `drift on` brings the flight back. `drift pause` holds the background still on the frame it shows, `drift resume` sets it moving again, and `drift toggle` does whichever applies. Pausing and turning off apply to the background only: the screensaver flies regardless. Each choice outlasts a logout, and a paused background comes back on the frame it was paused on.

```
$ drift off
desktop=off motion=running screensaver=waiting outputs=1
$ drift status
desktop=off motion=running screensaver=waiting outputs=1
```

With the background off, the wallpaper is Noctalia's to change in its Settings like any other. The stills drift hands it are kept in `~/.local/state/drift/snapshots`, the latest for each display. The lock screen shows the desktop as it was when it locked, blurred, whichever background is on. `systemctl --user mask drift` turns off both the background and the screensaver for your account.

The drift button on the bar shows the same state, a ripple, a pause sign or a struck-through ripple; click it to pause or resume, and right-click to turn the background off or on.

## Light and dark

The desktop is dark, and the shell's dark or light mode is every program's. Programs ask the desktop which one it is, through the desktop portal, and are told when it changes, so Browser and GTK 4 programs already open turn with the shell, in Myelin's accent colour for that mode. Choosing light, dark or automatic is done in Noctalia's Settings panel or the control center, and stays chosen.

Before the shell has said anything, at a first login or in a program started before it, everything is dark: the portal answers dark, and GTK's machine-wide settings in `/etc/xdg/gtk-3.0` and `/etc/xdg/gtk-4.0` choose the dark theme. The login screen, Luciole and foot start dark too.

## The bar

The bar runs along the top of every display.

| where | what |
| --- | --- |
| left | the launcher; your workspaces, by number; the taskbar, one icon for each window on this display; the workspace's layout, which opens a panel to change it and act on the focused window |
| middle | the date and time; what is playing, while something is |
| right | the privacy indicator; the tray; four groups that show their first button and unfold on hover: CPU, memory and GPU use; drift, the [live background](#the-live-background-and-the-screensaver), caffeine, the clipboard history and a screenshot; volume, Bluetooth, brightness, the power profile and the displays; network and [Plexus](plexus.md#on-the-desktop); then the battery, notifications and the control center |

The GPU figure is the same one `axon` shows. Right-clicking an empty stretch of the bar opens the control center, and the shell's Settings changes what the bar holds.

For OLED displays, the bar's icons and labels move one pixel every two minutes, at most three pixels from their place, so the same pixels are not lit for hours. Nothing moves while the pointer is on the bar or one of its panels is open, and the bar and the space windows leave for it stay put. To change it, in `~/.config/noctalia/config.toml`:

```toml
[bar.main]
pixel_shift = 0             # pixels each way, 0 to 8; 0 keeps the bar still
pixel_shift_interval = 120  # seconds between one-pixel moves, 10 to 3600
```

## The tray

A program that keeps running without a window, such as Steam or a chat client, keeps an icon in the tray, in Myelin's colours. The tray is a drawer: click its arrow on the bar to open it. Closing a program's window leaves its icon there; click the icon to bring the program back, or right-click it for the program's menu.

## Displays

The displays button on the bar sets each display's resolution, refresh rate and scale, and turns one off; right-click it to arrange the displays by dragging them where they stand on your desk. A change applies at once and is already saved, to `~/.config/umbriel/outputs.toml`, which Umbriel's config includes. Keep `[output.*]` sections out of `~/.config/umbriel/config.toml`, where they would override that file.

Adaptive sync is on for every display that supports it, and a fullscreen game that asks to tear may; **Advanced settings** in the displays panel turns either off for a display.

## Plugins

The layout, displays, drift and Plexus buttons are Noctalia plugins, and they come installed with the desktop. Noctalia's plugin store, its community templates and the calculator's exchange rates are off, so the shell downloads nothing at start; each is turned on in Settings, the store under Settings → Plugins.

## foot

`foot` is the terminal, `Mod+Return` away. The key runs `footclient`, which opens a window in a foot server that starts with your session, so the terminal is there at once. It comes in Myelin and Ashinoko from `/etc/xdg/foot/foot.ini`, a little see-through, so the desktop shows blurred behind it; a `~/.config/foot/foot.ini` of your own replaces that file entirely, and `include=/usr/share/foot/themes/myelin` in it keeps the colours.

## Browser

Browser is the web browser that comes with the desktop: `browser` from a terminal, *Browser* in the launcher. It is built from Firefox's source, so pages work as they do in Firefox, and it runs on Nerv's own C library and allocator. It is not called Firefox, because Mozilla's name and logos belong to Mozilla's own builds.

It follows the desktop's [light or dark](#light-and-dark) scheme in Myelin's colours, and pages are shown in the same scheme; an open window changes when the shell does. The interface is set in Ashinoko, and so is any page that does not choose its own fonts. A new tab is a blank page with the cursor in the address bar.

It starts where you left off, and searches go to DuckDuckGo.

Video is decoded by the GPU's video engine: H.264, HEVC, VP8, VP9 and AV1, in 8 and 10 bits, which covers what YouTube and the other video sites serve, and the video of a call in VP8, VP9 or AV1. The frames go from the video engine to the screen without passing through the processor, in the colours the video declares, so high-resolution video plays smoothly at a small part of the processor's effort. A call whose VP9 carries several sizes at once is decoded by the processor. Tabs you are not looking at run on the machine's efficiency cores at a low clock, however busy their pages are; a tab playing sound is not slowed.

Video a site encrypts for DRM, as Vimeo and the subscription services do, plays once you allow it. It takes Widevine, Google's proprietary DRM module, which Browser does not have until a site asks: choose *Enable DRM*, and Browser downloads Widevine from Google, checks Google's signature on it, and plays the video once you reload the page. Widevine only decrypts such video, and the GPU decodes it as it decodes any other. A few services require that Widevine decode their video itself, usually at HD sizes; that video is decoded on the processor. *Settings → General → Play DRM-controlled content* turns DRM off again and removes Widevine.

It sends nothing you did not ask it to, and fetches no plugin you did not ask for. Once DRM is on, it asks Google once a day whether Widevine has a newer version, naming the module, the platform and the architecture and nothing else. There is no telemetry, no studies or experiments, no crash reporting, no sponsored tiles or suggestions, and no Pocket. Tracking protection is on Strict, every page is loaded over HTTPS, and names are looked up by the system's own resolver. uBlock Origin is installed and on for every user; you can switch it off in *Settings → Extensions*, but not remove it. Browser never offers to save a password or to translate a page.

Every download asks where to go, in the desktop's file chooser. Sync is in *Settings → Sync*, for a Mozilla account, and nothing else asks you to sign in.

Browser uses Firefox's profile folders, so a profile from Firefox carries over as it is, and pages see it as Firefox.

## Files

Luciole is the file manager: the launcher finds it as *Luciole*, and `luciole` starts it from a terminal, `luciole ~/Downloads` in a folder. It browses in a grid, a list or columns, with tabs, windows and a split view, and draws thumbnails of images and the first page of PDFs beside the listing. It opens archives as folders and makes new ones. Thumbnails are drawn in helper processes with limits on their memory and time, so a broken file costs its thumbnail and never the window. Nothing indexes your files in the background: a search looks through the folder you are in, when you ask.

Other programs use it too. Browser's Open and Save dialogs are Luciole's, as are those of any program that asks the desktop for one, and "Show in folder" in a browser opens the folder in Luciole.

`Ctrl+,` opens its settings, which it keeps in `~/.config/luciole/`. Its colours are the desktop's: the shell writes them to `~/.config/luciole/colors.toml` whenever its palette changes.

## X11 programs

Programs written for X11 run on the desktop beside Wayland ones, in windows of their own. Every session has an X display, and programs started from it find it in `DISPLAY`:

```
$ echo $DISPLAY
:0
```

The X server is Xwayland. The session starts it when the first X11 program connects, and again if it stops. It draws with the GPU, and so does an X11 program using OpenGL. Nothing needs installing: it comes with the desktop.

## Sound

PipeWire is the sound server, for every program, and starts with your session. Programs that play through ALSA, Browser among them, reach it as ALSA's default device. `wpctl status` shows the outputs and inputs, and `wpctl set-default` picks one.

## Power

The power profile button on the bar switches the machine's power profile, the same one `doas power PROFILE` sets from a terminal: power-saver, balanced, and performance where it changes something on that machine. Whoever is logged in at the machine may switch it; from anywhere else, it takes `doas power`.

A program may hold power-saver or performance while it runs, and the bar shows the held profile. The hold ends when the program lets go or exits, and the profile goes back to what it was. Choosing a profile yourself, on the bar or with `power`, ends every hold. `power` with no arguments says which profile is in force and why.

## GTK programs

GTK programs, GTK 3 and GTK 4 alike, come in Myelin and in Ashinoko Sans, dark or light with the shell. The shell writes their colours to `noctalia.css` and their settings to `settings.ini` in `~/.config/gtk-3.0` and `~/.config/gtk-4.0` whenever its palette or mode changes. A GTK 4 program already open turns with the shell, since it also asks the desktop for [light or dark](#light-and-dark); a GTK 3 program takes the new mode when it is next opened. `gtk.css` in the same folders is yours: it imports the colours, and CSS you add below that line applies on top of them.

`settings.ini` is the shell's and is written again on every change; to set something there yourself, edit a copy of `/usr/share/nerv-noctalia-config/gtk-settings.ini` in `~/.config/noctalia/` and name it as `input_path` under `[theme.templates.user.gtk-settings]` in `~/.config/noctalia/noctalia.toml`.

## Icons

Programs draw Nerv's icons, Myelin: Lucide's line drawings in Myelin's colours, for places, kinds of file and common actions, with the Adwaita theme beneath them for everything else. A `gtk-icon-theme-name` line in your copy of the GTK settings template, as above, picks another.

## The keyboard

The machine has one keyboard layout, for the console and the desktop alike. `nerv-keymap` sets both:

```
$ doas nerv-keymap de
$ doas nerv-keymap de:nodeadkeys     # an XKB layout and variant
$ nerv-keymap                        # what is set now
```

`nerv-keymap --list` shows the friendly names. The console changes at once; the desktop takes the new layout at the next login. Both are recorded in `/etc/vconsole.conf`, and so is the rule that makes Caps Lock a second Ctrl on top of any layout ([Caps Lock](keys.md#caps-lock)).

## What is still in progress

Command-line tools for screenshots and the clipboard, and the Trash, network locations, removable drives and video thumbnails in Luciole, are on the roadmap.

## Reference

Umbriel's keys, with tmux's and nvim's, are in [Keys](keys.md#reference).

The commands:

| command | what it does |
| --- | --- |
| `umbriel outputs` | lists the displays Umbriel drives |
| `doas nerv-keymap LAYOUT` | sets the keyboard layout for the console and the desktop |
| `doas power PROFILE` | sets the power profile; `power` alone says which is in force and why |
| `wpctl status`, `wpctl set-default ID` | lists the sound outputs and inputs, or picks one |
