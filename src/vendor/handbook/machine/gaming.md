# Gaming

Steam, titles built for x86, and borrowing a faster GPU from across the room.

## Synopsis

After reading this chapter, you will know:

- what is in place for Steam and Windows games, and what does not work yet
- how to play Quake with Nerv's ray-traced renderer, on free content or your own copy
- how to host and join a game of nQuake Champions on your network
- how a game will borrow a GPU from another machine

Before reading it, you should know:

- how the desktop is installed: [The desktop](desktop.md)
- that the GPU belongs to the operating system: [The GPU](compute-fabric.md)

## Why it works this way

Almost every game is built for x86 processors and Windows, and the GB10's processors are Arm. Translating a whole x86 system is slow, so Nerv translates only what has to be: the game's own code. Wine, the graphics translation and the driver underneath are native Arm, and FEX translates the rest as it runs.

A game is a Vulkan program, and Vulkan on Nerv goes through the same GPU service as everything else, so a game is a governed program like any other, and the GPU it draws on need not be in the machine in front of you.

## Not ready yet

Gaming on Nerv is in active development. The pieces below exist and are being proven one by one; Steam itself is not yet something to rely on. This chapter is written out in full once a Steam game runs from start to finish.

## What is there

```
$ doas dnf install nerv-gaming
$ steam
```

`nerv-gaming` brings Steam's launcher, FEX, which runs x86 programs on the GB10's Arm processors, the x86 system FEX runs them on, and the desktop Steam draws on, so a machine installed without one boots to the login screen afterwards. The first `steam` fetches Valve's signed Steam client, checks it, and starts it under FEX.

Windows games run through Proton, Nerv's build of it for Arm: Wine itself is native, the graphics translation is native Arm code, and only the game's own code is translated by FEX. An x86 Direct3D 11 program already draws on the GB10 this way, through the compute fabric. It registers in Steam as `nerv-proton-preview`, not yet as the default.

## What does not work yet

- Logging in to Steam and running a game from start to finish has not been shown.
- Games that use Steam's own API do not start yet.
- Remapping a controller in Steam Input is refused; a plain gamepad works.
- Linux games built for x86 are not part of the first release.
- DLSS has no path on Arm yet.

## Quake

Quake comes with the desktop and runs today, natively, doubling as the proof that the GPU path works: nQuake, in the launcher, or

```
$ quake
```

nQuake is Nerv's own Quake renderer, and what it plays first is nQuake Champions (below): Quake in which you pick a champion, in single player, co-op and deathmatch. It plays on LibreQuake's free content, and on your own copy of Quake too: install Quake through Steam, GOG or Epic and nQuake finds it, the original and the 2021 rerelease. With more than one to choose from, it asks at start which to play, and an "Always" answer starts that one from then on. The main menu has a Game row under its own: the arrows step through each game data as Champions and as plain Quake — "Champions: LibreQuake", "LibreQuake", "Champions: Quake (Steam)", "Quake (Steam)" and so on — and Enter plays the one shown, or the next one when the one shown is already playing. nQuake starts again on that game and opens its main menu; an "Always" choice of game data moves with the switch, and "Ask at start" stays as it was. A start always plays Champions; plain Quake is one step along the row, or `quake -game id1`. Options › Game › Game Data changes the game data, or makes it ask again, from the next start. `quake -librequake` and `quake -nolibrequake` choose on the command line, and the launcher's right-click menu offers plain LibreQuake, plain Quake, and Champions on your own Quake. `-basedir` names a folder holding Quake outright, and plays it plain unless `-game nchamps` is given too; `-game` naming any other mod plays that mod.

On a GB10, nQuake shows the first frame of a map about three seconds after it starts, and a change of map takes a little over a second.

Its renderer is under Options › nQuake, and lists only what can be changed right now. **Ray-traced light** lights every surface from every light the map describes, its sun and every surface that glows, and traces what moves in each frame: monsters and doors cast shadows where they stand, and muzzle flashes, explosions and particles light the room exactly. **Bounce light** adds the light reflected off every surface and the sky's own, so none of the map's baked lighting is used. **Volumetric fog** fills a map's fog with shafts of light. Water, slime and lava reflect what is above them, show what is below through a body of their own colour, and focus light into caustics on the bottom. A texture pack's normal and gloss maps (DarkPlaces' `_norm` and `_gloss`) bend the light on the walls. **HDR & bloom** adapts the exposure like an eye and lets the brightest things glow.

The **High** preset turns all of it on except the fog, with the **anti-alias and upscale** row: the scene is drawn with fewer pixels than the screen has and gathered back to the screen's resolution over several frames, anti-aliased and sharpened. On auto it draws about as many pixels as 1280×720, and fewer at high frame rates; TAA anti-aliases at the screen's own resolution, and quality, balanced and performance draw the scene 1.5, 2 and 3 times smaller each way. Your own lightning gun's beam is drawn every frame along where you are aiming, so it stays on the crosshair as you turn instead of trailing behind it; what it hits is still decided by the server, and other players' beams are drawn as the server sends them. Options › Graphics › Show FPS puts the frame rate, the mean frame time and the longest recent frame in the corner. With vsync on, Max FPS starts a little under the display's refresh, 224 on a 240 Hz display, and is the only frame cap. On a machine without the desktop, `doas dnf install nerv-quake` brings it.

In nQuake Champions each player picks a champion, with a trait that is always on and an ability on a cooldown. It is what `quake` plays, in single player and co-op on the game's own episodes and in deathmatch on LibreQuake's `lqdm1` to `lqdm13` or on the Free Deathmatch maps below; on your own copy of Quake it plays id's episodes and deathmatch maps the same way. The list opens when you first spawn, on a new game in single player and on each map in deathmatch, and H opens it again. In deathmatch your first pick of a map is yours until the map changes, alive or dead, and the list and the HUD say so; a player who joins mid-match picks once too, and on the next map the list opens again with your last champion under the cursor. With deathmatch off, in single player or co-op, a pick takes effect at once and can change at any time. F uses the ability, and the HUD shows its cooldown. Both keys are in Options › Key Bindings, as Champion ability and Choose champion. Everyone moves as classic Quake does unless their champion says otherwise:

| Champion | Always | Ability |
| --- | --- | --- |
| Vector | CPMA-style movement: steer in the air holding only forward, gain speed strafing with only a side key, jump higher off a step, start and stop quicker | Overdrive: all the speed you carry along the floor, turned at once the way your movement keys point, diagonals too, or the way you look with none held; from a standstill it gives a run's speed, and adds nothing to more |
| Lark | a second jump in the air | a dash: a burst of about 240 units in 0.15 seconds the way your keys point, or the way you look, with no gravity while it lasts; then you move as fast as before it, the way it went |
| Relay | no damage from your own explosions, which still push you | throw an orb; press again to teleport to it |
| Tether | jump at a wall in the air to cling to it, and again to jump off | a grappling hook; press again to let go |
| Bastion | armour that regenerates to 25 | in the air, a slam that hurts everyone near where you land |
| Shade | silent footsteps | a cloak, until it runs out or you fire; monsters do not see you unless they touch you, and one already after you loses you within a second or two |
| Static | sees the footsteps of other players and of walking monsters | a pulse that shows the nearest 16 enemies and monsters through walls |
| Skid | no falling damage | a slide, for as long as you like: steer it with your view; it keeps its speed, bleeding toward a run's on the flat, gaining downhill and losing uphill; the key again or a jump ends it, and a jump keeps the speed; pressed in the air, it starts where you land |

The Free Deathmatch maps come with the desktop too, or with `doas dnf install nerv-quake-maps-dm`: twelve deathmatch maps rebuilt from their authors' free map sources with LibreQuake's textures, so none of them needs your own copy of Quake. Six are id Software's own, from the GPL release of Quake's map sources: The Dark Zone, The Abandoned Base, The Bad Place, Claustrophobopolis, Castle of the Damned and Shub-Niggurath's Pit. Three are spirit's (Not This Time, Ultima Ratio, Zeal and Fury), two Aardappel's (DM2-ish, DM4-ish), and one is The Catalyst, THCT's Reflex map as fourier ported it to Quake. Each is called `ndm_` and its original name — `ndm_dm6`, `ndm_catalyst` — so none takes the place of a map of the same name in your own copy of Quake. Multiplayer › New Game lists them as the Free Deathmatch episode.

Any champion can carry the railgun, the eighth weapon: one shot of 90 damage that lands at once, for 5 cells, every 1.5 seconds. Its shot is a green beam with a spiral wound round it that hangs in the air and is gone in under half a second, and every player sees it. It is a pickup of its own, beside every weapon the map already has, on the maps with the sightlines for it: nine of LibreQuake's, Solstice, Hyperborea, Psychofuge, Ghost Quarter, The Outlands, Lucifer's Gambit, The Wicked Night, Javelin and Death Provides No Return (lqdm1, lqdm3, lqdm4, lqdm6 and lqdm9 to lqdm13), and nine of the Free Deathmatch maps, each time in one place, away from the other weapons; the close-quarters maps have none. It comes back 30 seconds after it is taken, and gives 15 cells. 9 chooses it, and it sits between the lightning gun and the axe when you step through the weapons; Options › Key Bindings lists it as Railgun. The host's `nchamps_railgun` decides whether it appears as each map loads: 0 nowhere, 1 on those maps.

The names and kits are placeholders, and so are the looks: champions wear LibreQuake's own models and sounds for now. Your own movement is decided by the server, as in all of NetQuake, so on a LAN a dash or a slide is immediate and over the internet it lands a round trip late. A game without champions — plain Quake from the Game row or `quake -game id1` — plays and records exactly as before.

## Hosting a game

A game of nQuake Champions is hosted by one machine and joined from the others, over UDP port 26000; everyone plays through that one port.

The firewall opens the port while a game is hosted and closes it when the game ends; there is nothing to set up. The port is open exactly while something on the machine has it bound, and nQuake binds it only to host: a machine that plays elsewhere, or alone, has it closed, and a packet sent to it then is dropped, as for any port nobody opened. The rule names no address, so it holds on whatever network the machine is on.

To host and play on the same machine, start `quake` and choose Multiplayer › New Game: set Max players, Game Type to Deathmatch, a Frag Limit and a Time Limit, the Deathmatch Arena episode and a level from lqdm1 to lqdm13 (or the Free Deathmatch episode and one of its maps), then Begin game. The console does the same with `maxplayers 8`, `deathmatch 1`, `fraglimit 20`, `timelimit 10` and `map lqdm1`.

A dedicated server needs no display and does not use the GPU, so any machine with nerv-quake installed can run one, and it takes commands typed into its terminal:

```
$ quake -game nchamps -dedicated 8 +deathmatch 1 +fraglimit 20 +timelimit 10 +map lqdm1
```

`-dedicated` takes the number of players, and `-port` moves the game off 26000. The firewall opens only 26000, so a game on another port needs a rule of your own ([The firewall](networking.md#the-firewall)).

To join, choose Multiplayer › Join Game and type the host's address under Join game at, or type it in the console:

```
connect 192.168.1.20
```

Or choose Search for local games, which lists every game hosted on the networks the machine is on. It asks each network's broadcast address and lets the answers to that question back in for three seconds, from that network only. A game across a router answers no broadcast, so join it by address.

The server decides each ability's cooldown, in seconds; [Reference](#reference) lists them. Change one in the host's console, where it applies from the next use, or as the server starts, with `+set nchamps_cooldown_lark 6` before `+map`.

## Borrowing a faster GPU

A game is a Vulkan program, and Vulkan is the compute fabric's ([Graphics](compute-fabric.md#graphics)), so a game can draw on a GPU in another machine. Playing that way, with the frames rendered across the room and shown here, and splitting a game's rendering across two GB10s, are on the roadmap.

## Reference

| command | what it does |
| --- | --- |
| `quake` | starts nQuake Champions, asking which game data to play it on if there is a choice; the main menu's Game row switches later |
| `quake -librequake`, `quake -nolibrequake` | Champions on LibreQuake, or on your own copy of Quake |
| `quake -game id1` | plain Quake, without champions |
| `quake -basedir DIR` | plays the Quake in that folder, plain; with `-game nchamps`, Champions on it |
| `quake -game nchamps -dedicated N +map lqdm1` | runs a dedicated server for N players; `-port` moves it off 26000 |
| `connect ADDRESS` | joins a game, in the console |

nQuake's console settings:

| setting | what it does |
| --- | --- |
| `nq_luxel` | ray-traced light detail: a sample every 4, 8 or 16 units |
| `nq_exposure` | holds the exposure instead of adapting it |
| `nq_sharpen` | how much the upscaled image is sharpened, from 0 to 1 |
| `nq_truelightning` | 1, the default, draws your own lightning gun's beam along where you aim this frame; 0 where the server last sent it |
| `host_maxfps` | the frame cap |

Whether nQuake Champions' railgun appears, read as each map loads:

| setting | what it does |
| --- | --- |
| `nchamps_railgun` | 0 nowhere; 1, the default, a railgun of its own on lqdm1, lqdm3, lqdm4, lqdm6 and lqdm9 to lqdm13 and on nine of the Free Deathmatch maps, in deathmatch, beside the weapons each map has |

nQuake Champions' cooldowns, in seconds, as the server starts them:

| setting | default |
| --- | --- |
| `nchamps_cooldown_vector` | 12 |
| `nchamps_cooldown_lark` | 8 |
| `nchamps_cooldown_relay` | 12 |
| `nchamps_cooldown_tether` | 6 |
| `nchamps_cooldown_bastion` | 10 |
| `nchamps_cooldown_shade` | 16 |
| `nchamps_cooldown_static` | 20 |
| `nchamps_cooldown_skid` | 2, from the end of the slide |
