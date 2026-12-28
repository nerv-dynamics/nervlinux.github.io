# The GPU

How every program on a Nerv machine reaches a GPU: through axon, one boundary that answers for the GPU here and for any GPU in your fleet, knows who is using it, and keeps a driver fault inside the program that caused it. `axon` is also the program that shows you all of it, live.

## Synopsis

After reading this chapter, you will know:

- why no program on the machine loads NVIDIA's driver, and what that gives you
- who may use the GPU, and how to see who is
- how to run a program against a GPU in another machine, or on several GPUs at once
- how this machine's GPU is served to your fleet, and how a Linux machine that does not run Nerv serves its own
- how a Linux computer that does not run Nerv uses the fleet's GPUs
- how to run a program on another machine's processors, and how graphics and video reach the GPU
- what running a fleet for an organisation adds

Before reading it, you should know:

- how a program's memory is limited: [Running something risky on the GPU](the-first-hour.md#running-something-risky-on-the-gpu)
- for the parts across machines, Plexus, which decides which of your machines may reach which: [Plexus](plexus.md)

## Why it works this way

A GPU driver is the largest piece of code most machines run that nobody on them can read, and on an ordinary system every program that uses the GPU loads it into itself. A fault in it takes that program down, and often the desktop beside it; it brings its own C library into every process that touches it; and nothing on the machine can say, in one place, who is using the GPU and for what.

On Nerv, no program loads NVIDIA's driver. `libcuda.so.1` on the default library path is axon's, and so are `libcudart.so.13`, `libvulkan.so.1`, `libnvidia-ml.so.1`, `libnccl.so.2` and `libnvcuvid.so.1`. Each takes the calls a program makes and forwards them to `axond`, the one process that answers for the GPU, which starts a worker holding the vendor's libraries for that program's session alone. A program that brings its own CUDA runtime, as a PyTorch wheel does, loads it as it always did, and it runs over axon's driver.

A program cannot tell the difference: the same binary, unmodified, with nothing to link against. What it gains is a boundary. A driver fault ends one session rather than the desktop beside it, the vendor's glibc libraries live in that worker and nowhere else, and every use of the GPU passes one place that knows who is using it. On the same machine the boundary costs little: a session hands over a region of shared memory once, and every call after crosses through it, in under two microseconds a round trip.

And because a program's calls already cross a boundary, they can cross a network. The GPU in another machine is reached the same way as the one under the desk, which is what the rest of this chapter puts to work.

Plan 9 served every resource to programs over one protocol rather than through a library each; axon does that for the GPU.

## Who may use the GPU

`axond` asks the kernel who connected, and admits members of the `video` group. Everything else on the machine is refused at the socket, before a worker starts. `id` shows whether you are a member, and [Accounts and keys](accounts-and-keys.md) how to add someone.

A container gets the GPU by being handed the same socket: [The GPU in a container](containers.md#the-gpu-in-a-container).

## Opening axon

Run `axon` with no arguments:

```tui axon
 axon   1 machine · 1 answering · 1 GPU · 0% busy · 80.8 GiB free                                    every 2 s · ? keys
╭ GPUs ────────────────────────────────────────────────────────────────────────────────────────── best place first · o ╮
│     MACHINE GPU    BUSY                          FREE MEMORY           POWER TEMP  USING IT                          │
│ ▶ ● nerv-1 0 GB10            ▁▁▁▁▁▁▁▁▁▁▁▁▁   0% ▕███▍░░░░░░▏   81 GiB   5 W  46°  greeter                            │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭ nerv-1 · GPU 0 · NVIDIA GB10 ────────────────────────────────────────────────────────────────────────── this machine ╮
│  1 gpus   2 sessions   3 links   4 machine                                                                           │
│                                                                                                                      │
│ driver 620.70.06 · CUDA 13.5 · P8 · compute Default · persistence off · display off                                  │
│ GPU-00000000-0000-0000-0000-000000000000 · 0000000F:01:00.0                                                          │
│                                                                                                                      │
│ busy 0%   memory controller 0%                                                                                       │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                              ⢀⣀⣀⣀⣀⣀⣀ │
│                                                                                                                      │
│ memory 41.0 of 121.8 GiB  34%  · 80.8 GiB free                                                                       │
│                                                                                                                      │
│                                                                                                              ⢠⣴⣤⣶⣶⣶⣶ │
│                                                                                                                      │
│ power 5 W    ▆▇▇▆▇▆▇▇▇▇▇▇▇   temperature 46 °C    ▄▄▄▄▄▄▄▄▄▄▄▄▄                                                      │
│                                                                                                                      │
│ using it                                                                                                             │
│   greeter                                                                                                            │
│                                                                                                                      │
│ processes                                                                                                            │
│    PID  T    MEMORY  PROGRAM                                                                                         │
│   1138  C  32.5 MiB  /usr/libexec/axon/axon-vendor                                                                   │
│   1138  G  32.5 MiB  /usr/libexec/axon/axon-vendor                                                                   │
╰───────────────────────────────────────────────────────────────────────────────────────────────────────────────↓ more─╯
 ⏎ use this GPU  r run…  x run there…  ↑↓ GPU  ←→ page  o order  ⇥ page  ? keys  q quit
```

- **The top line** sums up the fleet: how many machines and GPUs, how many answer, how busy they are, and how much memory is free.
- **The board** has every GPU of every machine, one row each, the best place for work first: the least busy, then the most memory free. Each row shows the GPU's use over the last minute, its free memory, its power and temperature, and who is using it: the people holding sessions on it, the machines they came from, and the programs on it. A machine that does not answer has one row, which says what kind of failure it is: off or off the fleet's network, axon not running there, no grant, an axon too old to talk to, or no answer in time; its page says what to do about it. A machine running another release of axon is marked `≠`. `↑` and `↓` move between GPUs; `o` lists them in the fleet's own order instead.
- **The page**, under the board, is the selected GPU and its machine in detail, in four pages: `1` the GPU, `2` the sessions using the machine's GPUs, `3` the links between machines, `4` the machine itself. `←` and `→` move between them, and `tab` gives the keyboard to the page, to scroll it.

`?` lists every key, and `q` leaves; both are always at the right of the bottom line. `d` shows the details a page keeps out of the way: addresses, processor features, the method behind a figure, and a failure's own words.

## Seeing what is using the GPU

1. Select one of the machine's GPUs, and press `2` for its sessions.
2. The page shows every program holding one of the machine's GPUs by its name, its user and the machine it came from, with how much memory it holds; every session the machine is serving, with its user, where it came from and since when, including those from other machines; and, on this machine's page, every program here whose GPU calls cross axon, where they went, and what the crossing cost.

The GPUs page, `1`, shows each GPU's use, memory, power and temperature over the last minutes, and the processes holding a context on it.

From a script: `axon` into a pipe prints the same fleet as one plain table, and `--format=csv`, `json` or `tmux` give the telemetry scripts and the tmux bar read; `axon help telemetry` lists them. `axon status` gives the fleet in one line per machine: whether it answers and if not why, its axon release, and its GPUs' use and free memory. `nvidia-smi` is axon as well: it answers for this machine and prints the vendor's own table byte for byte, so scripts written for it keep working. `btop`'s GPU panel reads the same telemetry.

## Which machines are in the view

The fleet is this machine and every machine on which [Plexus](plexus.md) lets you use the GPU: through the fleet owner's fleet GPUs, or a grant they made for you on that machine. Nothing is configured here. Press `f` to ask for the fleet again after a grant changed.

Commands take a machine as Plexus names it: `--on gpu2`. This machine also answers to `local`, `.` and its hostname. A command given no machine uses the session in `AXON_SESSION` if it is set; `axon run --device 1` with neither uses this machine's second GPU. `axon run` with no machine at all picks a GPU itself: of those with room for the program, the fastest in bfloat16 (or in what `--prefer` names: `fp32`, `tf32`, `fp16`, `fp8`, `int8`, `fp4`, or `memory` for memory bandwidth) and the most idle, less what reaching it costs, and it says on one line why. A machine that did not answer is left out for half a minute rather than waited for on every run.

`axon probe MACHINE` asks a machine what it offers and what you may do there, and when it cannot reach it, says why and what to do; it costs nothing. What costs, `axon measure link`, `node`, `topology` or `contention`, says its cost and asks first.

## A GPU on another machine

1. Select the GPU on the board, with `↑` and `↓`.
2. Press `enter`. A shell opens whose GPU programs run on the selected GPU.
3. Run the program as you would here. Leaving the shell, with `exit`, brings the board back.

For one program, `r` asks for its command line and runs it the same way; what it printed stays on the screen until you press `enter`.

Nothing else on either machine is affected. The program, its files and its environment stay on this machine; only its GPU work moves.

From a script:

```
$ ./driver_axpy
device: NVIDIA GB10
65536 elements correct
$ axon run --on gpu2 ./driver_axpy
axon: GPU 0 on gpu2 (NVIDIA A800 40GB Active, 39 GiB)
device: NVIDIA A800 40GB Active
65536 elements correct
```

Every GPU program on Nerv goes through axon, so axon says as little as it can in its output: nothing for a GPU on this machine, and for one on another machine a line naming it, only when the output is a terminal. `AXON_LOG` changes that: `quiet` says only what stops the program, `info` also says which GPU every program got, and `debug` what axon decided and why, for a bug report.

The GPU must be one the program can drive. A CUDA program runs on NVIDIA GPUs, here or anywhere in the fleet, and not on an AMD one: axon moves the program's calls, not its meaning.

The network is in the way of a GPU in a way it is not of a disk, so what makes this affordable is the shape of the work. A program that records its kernels into a CUDA graph replays a whole pass in one round trip instead of one per launch, which is how inference engines already run a decode step. A kernel that does many operations per byte it moves gains the most: the GB10 runs double precision at a small fraction of its single-precision rate, so a double-precision job is often faster on a data-centre GPU across the room than on the one under the desk.

A session from another machine survives the connection dropping. Its worker holds the session, and takes the program back once it proves the session's token.

## Several GPUs at once

```
$ axon run --on local,gpu2 ./train
```

gives the program one GPU on each machine, as CUDA devices 0, 1 and so on, in that order; `local` is this machine. Several GPUs of one machine are `AXON_DEVICE=0,1`, which holds them together so they can reach each other's memory, as GPUs in one machine can; with both, each machine gives the GPUs the list names. NCCL is axon's too: collectives between GPUs on different machines move over the network with one-sided RDMA writes, and the reduction runs on the GPU, in rank order, on the program's stream. A program written for several GPUs with NCCL runs across machines as it is. Machines joined by a cable between their ConnectX ports need nothing else ([The ConnectX ports](networking.md#the-connectx-ports)).

## Serving this machine's GPU

Every machine serves its GPU to the users Plexus lets reach it, and to no one else. Who may use which machine's GPU is the fleet owner's decision, made in Plexus, and it is never configured on the machine. When a grant runs out or is withdrawn, or a machine is retired from the fleet, its sessions here end.

Another machine reaches this one only over Plexus's network, which encrypts everything that crosses it. A program never connects to another machine itself: this machine's axon checks that your grant covers the machine, makes the connection, and hands it to the program.

`axon serve` makes a Linux workstation or server with an NVIDIA GPU that does not run Nerv serve its GPU as a Nerv machine does. The machine must already be in the fleet in Plexus and have `nftables`. Run it from the machine you are sitting at, as yourself rather than through `doas`, so that `ssh` uses your own keys:

```
$ axon serve gpu2
```

The machine is named as `ssh` knows it.

It copies `axond` across and starts it there; `--dry-run` shows what it would do.

## From a computer that does not run Nerv

A program on a Linux computer that does not run Nerv can use a GPU in your fleet with the axon client, from [nervlinux.org/downloads](https://nervlinux.org/downloads/). It is one archive, for Arm64 or x86-64, for any Linux with glibc 2.34 or newer: Ubuntu 22.04, Debian 12, RHEL 9 and later. A program there reaches another machine as it does on Nerv, through its own machine's axon, so the computer runs axon's service too, with or without a GPU of its own.

1. Join the computer to your fleet in [Plexus](plexus.md), and install `nftables`.
2. Unpack the archive anywhere, and install axon's service from it, once:

   ```
   $ sudo bin/axon setup
   ```

   `--dry-run` shows what it would do. If you are not in the `video` group, it says how to join it, which you do once and then log in again.
3. Run the program against a GPU:

   ```
   $ bin/axon run --on gpu2 -- python3 train.py
   ```

Everything else in the archive runs from where it was unpacked. To upgrade, unpack the newer archive and run `sudo bin/axon setup` from it again; `sudo bin/axon setup --remove` takes out what it installed.

## Running a program on another machine's processors

```
$ axon exec --on build1 -- make -j64
```

runs a program on another machine's processors. Without `--on`, axon picks the machine whose processors do the most, after how busy they are and the cost of reaching it, and says where and why before the program starts. It is placed there once, when it starts, and never moves after that. It runs on this machine's system, not that one's: its `/usr` and `/etc` arrive file by file as they are opened, each one verified, so nothing needs installing on the other machine. Your home is served back to it over 9P by a process running as you, which the kernel confines to your home. In axon, `x` places one command this way on the selected GPU's machine.

Running programs on another machine is its own permission, apart from using its GPU: the fleet owner gives it with **fleet programs** in [Plexus](plexus.md), or with a grant of the service `axon-exec` for you on that machine. There the program runs as the account with your user id, the same number as here, and never as root or a system account; a machine with no such account refuses it and says so. On a machine that enforces SELinux it runs confined as a person's program, as a login's would. Withdrawing the permission ends the program.

It behaves as if it ran here:

- it gets your environment and your working directory;
- your terminal is its terminal, and what you type reaches it;
- `Ctrl-C` and the other signals reach it and every process it starts;
- its exit status is yours: the program's own, or 128 plus the signal that ended it. A failure of `axon exec` itself exits 255, as `ssh` does.

Only what you can read here is sent; a file or directory you cannot read does not exist for the program either.

If the network drops, the program pauses at the point it needs this machine and carries on when the link returns, with its open files and locks intact. The other machine must run the same instruction set: a program built for Arm runs on another Arm machine, never on an x86 one. Before it is placed, the processor features it was built for are checked against the other machine's, so a program never lands where it cannot run.

## Reaching a service on another machine

```
$ axon listen notebook 8888          # on gpu2: offer its port 8888 under the name notebook
$ axon forward gpu2 notebook 8888    # here: localhost:8888 reaches it
```

reaches a program listening on a port of another machine, as `ssh -L` does, with nothing to set up: no port opened, no firewall rule, no key. The connection travels inside the fleet's encrypted network, and only you reach what you offer: the same user, from a machine where you may run programs. `axon listen` offers the port until it is stopped. `axon forward` without a port here takes a free one and says which.

## Memory and limits

GPU memory on a GB10 is the machine's memory, so a limit on a program's memory holds its GPU memory too. Give work you do not trust yet a limit of its own, as [Running something risky on the GPU](the-first-hour.md#running-something-risky-on-the-gpu) shows; past it, an allocation is refused with an ordinary out-of-memory error, and nothing else on the machine notices.

## Graphics

The desktop reaches the GPU the same way. Mesa on Nerv draws OpenGL through Zink, which is Vulkan, and Vulkan is axon's, so the compositor, a browser and a game are all sessions, and a Vulkan program can run against a GPU on another machine as a CUDA one can.

## Video

ffmpeg's NVDEC decoders, `h264_cuvid`, `hevc_cuvid` and the rest, reach the board's video engine through axon, with NVIDIA's own parser and decoder running in the worker. ffmpeg's libraries bring axon's `libnvcuvid.so.1` with them, so every program that decodes through ffmpeg, Browser among them, has the video engine without anything more to install.

Decoded frames are the session's GPU memory, as they are with NVIDIA's library. A decode axon will not do is refused with an error that says why, never done some other way.

## Running a fleet

For an organisation, a fleet is more than a key: which teams may use which GPUs, which machines are enrolled, which generation each one runs, and what they report. A management plane that does this, self-hosted and able to run air-gapped, and supported generations that stay frozen and patched for an agreed period, are in development for organisations; [nervlinux.org/enterprise](https://nervlinux.org/enterprise/) describes them.

## Reference

The keys in axon:

| key | |
| --- | --- |
| `↑` `↓`, `k` `j` | select a GPU; scroll, on a page |
| `PgUp` `PgDn`, `g` `G` | scroll a page by a screen; to its top or end |
| `enter`, `s` | a shell whose GPU programs run on the selected GPU |
| `r` | run one command whose GPU programs run on the selected GPU |
| `x` | run one command on the selected GPU's machine, your home served from here; not on this machine |
| `L` | log in on the selected GPU's machine (`axon shell`); not on this machine |
| `o` | the best place for work first, or the fleet in its own order |
| `←` `→`, `h` `l`, `1` `2` `3` `4`, `[` `]` | the GPU, sessions, links and machine pages |
| `tab`, `esc` | move between the board and the page; back to the board |
| `d` | show or hide the details: addresses, processor features, methods, a failure's own words |
| `c` | ask the machine's compute service again |
| `f` | ask for the fleet again, and read the cables again |
| `m` | measure the link to the selected machine, or on this machine what moving data between its GPUs costs; it asks first |
| `p` | measure this machine's GPUs and processors; it asks first |
| `+` `-` | sample more or less often |
| `?`, `q` | every key, in a list that scrolls; quit |

On the board, `●` is a machine that answers, `◐` one slow to answer, `○` one that does not, and `≠` one running another release of axon.

The commands, for scripts:

| command | |
| --- | --- |
| `axon` | the fleet view; into a pipe, a table (`--format=csv`, `json`, `tmux`) |
| `axon status` | the fleet, one line per machine |
| `axon run [--on MACHINE[,MACHINE…]] [--device N] [--prefer FORMAT] PROGRAM` | run a program against GPUs elsewhere, or several at once |
| `axon exec [--on MACHINE] [--] PROGRAM` | run a program on another machine's processors |
| `axon shell MACHINE [COMMAND]` | log in on another machine of the fleet |
| `axon listen NAME PORT` | offer this machine's port PORT to your other machines, under NAME |
| `axon forward MACHINE NAME [LOCALPORT]` | reach NAME on MACHINE at a port here, as `ssh -L` does |
| `axon probe [MACHINE]` | ask a machine what it offers, and why it does not answer |
| `axon measure link\|node\|topology\|contention [MACHINE]` | measure, after saying the cost and asking (`--yes` for a script) |
| `axon serve SSH_DESTINATION` | make a machine that does not run Nerv serve its GPU |
| `axon setup` | install axon's service on a Linux that is not Nerv |
| `nvidia-smi` | this machine's GPUs in the vendor's table, from axon |

Every command takes `-h` for a short page with examples and `--help` for all of it; `axon help` lists the topics, among them `picking`, `environment`, `telemetry`, `forwarding` and `exit-codes`. A command exits 2 when it was given wrong, 255 when axon itself failed or refused, and otherwise with the program's own status; a view given `--strict` exits 3 when a machine did not answer.
