# What Nerv is

Nerv is a Linux distribution built from source for NVIDIA's Grace Blackwell machines. Like FreeBSD's base system, it is one tree, built together and versioned together; like Fedora, it is RPM-based and takes up new things early.

| | |
| --- | --- |
| C library | musl, with `umalloc` as its `malloc` |
| Toolchain | LLVM: clang and lld, with libc++ for C++ |
| Kernel | Linux, kept current |
| Init | systemd |
| `/bin/sh` | `dash` |
| Core utilities | uutils coreutils, and busybox for the rest of POSIX |
| Login shell | `fish` |
| Becoming root | `doas` |
| Packages | RPM and dnf5, Nerv's repository beside Fedora's |
| Root filesystem | btrfs, one subvolume per generation, on LUKS unlocked by the TPM |
| Boot | a signed unified kernel image |
| Mandatory access control | SELinux, enforcing, with a policy written for Nerv |
| Containers | podman, rootless |
| Console | kmscon |

## Synopsis

After reading this chapter, you will know:

- what Nerv is made of, from the C library to the console
- where it departs from other Linux distributions, and what each departure gives you
- how it keeps the standard tools underneath while modern ones answer at the prompt
- how the allocator under every program defends it, and what that costs
- which machines it runs on, and under what licence

Before reading it, you should know:

- why Nerv exists at all: [Why an operating system, still](why-an-operating-system-still.md)

## Why it works this way

Nerv expects you to learn new things. When people have thought hard about a tool and built a better one, Nerv ships the better one under the name you reach for, and the old habit gives way to a new one. Writing `sd old new` instead of `sed 's/old/new/'` is the small end of that. Generations instead of upgrades in place, a GPU governed like any other device, and tools whose output is a typed record rather than text to be parsed are the large end.

Like Fedora, Nerv takes up new things early, and it goes further than most distributions do. A tool is replaced when its successor is better at the same job, and `workstation` makes the change rather than leaving it as an option to find.

There is a line, and Nerv keeps to it. A new tool takes a classic name only when it answers the same question: `top` becoming `btop` is a better view of the same processes. `nvidia-smi` stays the vendor's own table, because a fleet-wide view is a different answer to a different question, and a name that means one thing at the prompt and another in a script cannot be trusted. The standard interfaces underneath stay where they are, so what changes is what you meet at the prompt, never what your scripts depend on.

## Where it departs

**musl, not glibc.** Everything Nerv builds links against musl. A program built for glibc runs from Fedora's packages, which install beside Nerv's own, or in a container. NVIDIA's driver libraries are the one piece of glibc code in the base system. See [Software](software.md).

**The GPU is the operating system's.** `libcuda.so.1` on a Nerv machine is axon, which forwards every driver call over a socket to the one process that holds the device. A program cannot tell the difference, a container gets the GPU by being handed that socket, and the GPU it reaches may be in another machine. `nvidia-smi` is axon too, and prints the vendor's table byte for byte.

**A program can run on another machine.** `axon exec --on MACHINE -- PROGRAM` places it on that machine's processors and GPU as it starts, and it never moves after that. It runs on the system it came from: its `/usr` and `/etc` arrive file by file as they are opened, and your home is served back to it over 9P by a process running as you. If the network drops, the program pauses at the point it needs its origin and carries on when the link returns, with its open files and locks intact. It is Plan 9's `cpu`, on Linux. See [The GPU](compute-fabric.md).

**The system is never changed in place.** `cage update` builds the next root in a new subvolume beside the running one, upgrades it, labels it for SELinux, builds its initrd, signs its boot image, boots it in a virtual machine where it can, and only then makes it the default. The new slot boots on trial and falls back by itself if it never comes up. `dnf` installs and removes software, but it does not update the machine. See [Updates and generations](generations.md).

**Every process is in a domain.** SELinux enforces from the first boot, and nothing on the machine runs unconfined.

**The heap defends itself.** `umalloc` is a hardened allocator under every program, the web browser included: of the 33 heap attacks Nerv tests against, glibc's allocator lets 8 succeed and `umalloc` 1. See [The allocator](#the-allocator).

**No man pages.** Every Nerv tool documents itself with `--help`, and `tldr` covers the rest, the classic tools included.

## Standard underneath, modern at the prompt

Nerv ships every core utility in POSIX.1-2024. A script written to the standard runs as written, and the `core` profile is a complete Unix with nothing else on it.

At the prompt, the `workstation` profile gives the classic names to the tools that replaced them: `grep` is ripgrep, `find` is fd, `sed` is sd, `ls` is eza, `du` is dust. Each answers the same question its predecessor did, better. [The first hour](the-first-hour.md#the-tools-that-replace-the-ones-you-know) has the full table.

They are their own tools, with their own flags. Ripgrep already searches directories recursively, and its `-r` means *replace*:

```
$ grep -n TODO notes.txt
2:TODO: renew the certificate
$ grep -rn TODO notes.txt
n: renew the certificate
$ command grep -rn TODO notes.txt
2:TODO: renew the certificate
```

The new names are fish aliases, and only an interactive shell reads them: a script, a `doas` command and anything a unit runs get the POSIX tools. `command` reaches the classic tool from the prompt. To keep a classic name at your own prompt, change it in your own configuration, as [Where the defaults live](the-first-hour.md#where-the-defaults-live-and-how-to-change-one) describes; an update keeps your change.

## The allocator

Every program on the machine gets its memory from `umalloc`, Nerv's hardened allocator, which is the C library's `malloc`. It is part of `libc`, like `printf`. The web browser uses it too: Browser is built without the allocator Firefox normally brings.

Heap bugs end with the program stopping, not with the program doing what an attacker wanted. Guard pages sit between heap regions, free lists are signed, and placement is randomised. Each of these kills the process the moment it happens: freeing the same pointer twice, freeing a pointer into the middle of a block, freeing an address that never came from `malloc`, overwriting a free-list link, and writing through a pointer after it was freed. The first 256 bytes of every block are overwritten as it is freed, so a program that reads a block after freeing it finds filler there, not the previous owner's data.

Freed memory goes back to the system on its own, as soon as a megabyte of it is waiting, whether or not the program allocates again: a program that frees everything it allocated is left holding a few megabytes, where glibc's allocator keeps over a hundred. `malloc_trim(0)` hands back the rest at once. The system's services do that under memory pressure, and Browser does it when a tab goes idle or into the background: after a page lets go of a few hundred megabytes, an idle Browser holds about 9% less memory than it would without it.

The compiler adds to it. Every package is built with `_FORTIFY_SOURCE=3`, a stack protector, branch protection and read-only relocations, so a `memcpy` past the end of a buffer of known size stops the program instead of corrupting it. Nerv supplies the fortified headers for musl itself.

`umalloc` guards its own bookkeeping; a program that overwrites its own data inside one valid allocation is outside what an allocator can see. A program with a latent heap bug stops instead of carrying on. Of the 33 heap attacks Nerv tests against, glibc's allocator lets 8 succeed, Firefox's own allocator 2 or 3, and `umalloc` 1.

It is fast as well, and lean. Measured on a GB10 against glibc 2.39's allocator and against mozjemalloc, the allocator Firefox normally ships with, using the same programs built the same way for each:

| | `umalloc` against glibc | `umalloc` against mozjemalloc |
| --- | --- | --- |
| Browser, Speedometer 3.1 | the same score, 19% less memory | 3.5% slower, 3% less memory |
| Browser, JetStream 3 | 1.3% slower, 16% less memory | 1.3% slower, 2% less memory |
| twenty clang processes compiling at once | 4% faster | |
| a single-threaded program that allocates constantly (cfrac) | 3% slower | 44% faster |
| another (espresso) | 4% faster | 32% faster |
| a realistic mix of sizes and lifetimes | 1.5× faster | 5× faster |
| sixteen processes at once, as `make -j` runs | 2× faster | 1.3× faster |
| threads freeing each other's memory (xmalloc-test) | 2.6× faster | over 100× faster |
| mixed-size threaded stress (mstress) | a third slower, 44% less memory | 15× faster |
| server-style threads (larson, glibc-thread) | 40% slower | over 300× faster |

It reports what it is doing when you ask. Its options are read from the environment under either prefix, `umalloc_` or `mimalloc_`:

```
$ umalloc_verbose=1 ls
umalloc: process init: 0x75B2EC
umalloc: reserved 1048576 KiB memory
v3.5.4
option 'show_errors': 0
...
```

`umalloc_show_stats=1` prints a summary at exit instead. Both write to standard error, so they never mix into a program's output.

The heap is named in the process's memory map, so how much of a program is its heap is one command away: `grep -A4 umalloc /proc/PID/smaps` lists each `[anon:umalloc]` mapping with its resident size.

## The machines it runs on

Nerv runs on machines built on NVIDIA's GB10, the Grace Blackwell chip in the DGX Spark and its siblings from other makers, and nothing else. One platform is what lets it treat the GPU as its own. RTX Spark and GB300 are on the roadmap. It installs over the network, from a second computer beside the one you are installing; see [Install](install.md).

## Licence

Nerv is open source under Apache-2.0, from the base system and its kernel patches to axon, cage and S2; patches to other projects keep those projects' licences. Every package is built from source, and nothing in Nerv calls home.
