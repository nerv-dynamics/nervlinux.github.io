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

nQuake is Nerv's own Quake renderer. It plays LibreQuake's free content, and your own copy of Quake too: install Quake through Steam, GOG or Epic and nQuake finds it. With more than one to choose from, it asks at start which to play, and an "Always" answer starts that one from then on; Options › Game › Game Data changes the choice or makes it ask again, from the next start. `quake -librequake` and `quake -nolibrequake` choose on the command line, and the launcher's right-click menu offers "Play LibreQuake" and "Play Quake". `-basedir` names a folder holding Quake outright.

On a GB10, nQuake shows the first frame of a map about three seconds after it starts, and a change of map takes a little over a second.

Its renderer is under Options › nQuake, and lists only what can be changed right now. **Ray-traced light** lights every surface from every light the map describes, its sun and every surface that glows, and traces what moves in each frame: monsters and doors cast shadows where they stand, and muzzle flashes, explosions and particles light the room exactly. **Bounce light** adds the light reflected off every surface and the sky's own, so none of the map's baked lighting is used. **Volumetric fog** fills a map's fog with shafts of light. Water, slime and lava reflect what is above them, show what is below through a body of their own colour, and focus light into caustics on the bottom. A texture pack's normal and gloss maps (DarkPlaces' `_norm` and `_gloss`) bend the light on the walls. **HDR & bloom** adapts the exposure like an eye and lets the brightest things glow.

The **High** preset turns all of it on except the fog, with the **anti-alias and upscale** row: the scene is drawn with fewer pixels than the screen has and gathered back to the screen's resolution over several frames, anti-aliased and sharpened. On auto it draws about as many pixels as 1280×720, and fewer at high frame rates; TAA anti-aliases at the screen's own resolution, and quality, balanced and performance draw the scene 1.5, 2 and 3 times smaller each way. Options › Graphics › Show FPS puts the frame rate, the mean frame time and the longest recent frame in the corner. With vsync on, Max FPS starts a little under the display's refresh, 224 on a 240 Hz display, and is the only frame cap. On a machine without the desktop, `doas dnf install nerv-quake` brings it.

nQuake Champions is deathmatch in which each player picks a champion, with a trait that is always on and an ability on a cooldown: `quake -game nchamps`, or "nQuake Champions" in the launcher, then a deathmatch on LibreQuake's `lqdm1` to `lqdm13`. The list opens when you first spawn on a map, and H opens it again. In deathmatch your first pick of a map is yours until the map changes, alive or dead, and the list and the HUD say so; a player who joins mid-match picks once too, and on the next map the list opens again with your last champion under the cursor. With deathmatch off, in single player or co-op, a pick takes effect at once and can change at any time. F uses the ability, and the HUD shows its cooldown. Both keys are in Options › Key Bindings, as Champion ability and Choose champion. Everyone moves as classic Quake does unless their champion says otherwise:

| Champion | Always | Ability |
| --- | --- | --- |
| Vector | CPMA-style movement: steer in the air holding only forward, gain speed strafing with only a side key, jump higher off a step, start and stop quicker | Overdrive: the first press banks your speed, shown on the HUD; a second within 5 seconds sends you that fast the way you look, never slower than you already are |
| Lark | a second jump in the air | a dash the way you are moving |
| Relay | no damage from your own explosions, which still push you | throw an orb; press again to teleport to it |
| Tether | jump at a wall in the air to cling to it, and again to jump off | a grappling hook; press again to let go |
| Bastion | armour that regenerates to 25 | in the air, a slam that hurts everyone near where you land |
| Shade | silent footsteps | a cloak, until it runs out or you fire |
| Static | sees other players' footsteps | a pulse that shows every enemy nearby through walls |
| Skid | crouch (C or Ctrl) at speed to slide | a boost that speeds up the slide and keeps it going |

The names and kits are placeholders, and so are the looks: champions wear LibreQuake's own models and sounds for now. Your own movement is decided by the server, as in all of NetQuake, so on a LAN a dash or a slide is immediate and over the internet it lands a round trip late. A game without champions, `quake` on its own included, plays and records exactly as before.

## Hosting a game

A game of nQuake Champions is hosted by one machine and joined from the others, over UDP port 26000; everyone plays through that one port.

The firewall opens the port while a game is hosted and closes it when the game ends; there is nothing to set up. The port is open exactly while something on the machine has it bound, and nQuake binds it only to host: a machine that plays elsewhere, or alone, has it closed, and a packet sent to it then is dropped, as for any port nobody opened. The rule names no address, so it holds on whatever network the machine is on.

To host and play on the same machine, start `quake -game nchamps` and choose Multiplayer › New Game: set Max players, Game Type to Deathmatch, a Frag Limit and a Time Limit, the Deathmatch Arena episode and a level from lqdm1 to lqdm13, then Begin game. The console does the same with `maxplayers 8`, `deathmatch 1`, `fraglimit 20`, `timelimit 10` and `map lqdm1`.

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
| `quake` | starts nQuake, asking which game data to play if there is a choice |
| `quake -librequake`, `quake -nolibrequake` | plays LibreQuake, or your own copy of Quake |
| `quake -basedir DIR` | plays the Quake in that folder |
| `quake -game nchamps` | starts nQuake Champions |
| `quake -game nchamps -dedicated N +map lqdm1` | runs a dedicated server for N players; `-port` moves it off 26000 |
| `connect ADDRESS` | joins a game, in the console |

The renderer's console settings:

| setting | what it does |
| --- | --- |
| `nq_luxel` | ray-traced light detail: a sample every 4, 8 or 16 units |
| `nq_exposure` | holds the exposure instead of adapting it |
| `nq_sharpen` | how much the upscaled image is sharpened, from 0 to 1 |
| `host_maxfps` | the frame cap |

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
| `nchamps_cooldown_skid` | 7 |
