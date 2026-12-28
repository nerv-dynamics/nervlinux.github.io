# The journal

The machine's journal: what every service, the kernel and the initrd said, kept for every boot in MAGI, read with `journalctl` for the boot that is running and with `magi journal` for any boot at all, and how to go from a symptom to its cause with it.

## Synopsis

After reading this chapter, you will know:

- what the journal keeps of a boot, from the initrd to the last line before the machine stops;
- how to read an earlier boot, by unit, by priority and by time, and when magid itself is broken;
- how to find why a program stopped, a service will not start, something was refused, or the machine is slow;
- what a boot that crashed said last, even one that died before it started a service;
- how to ask for one kind of entry, with its fields: failed units, SELinux denials, crashes, OOM kills, logins and `doas`;
- how to see what changed on the machine in the hour before something broke;
- what a power cut can cost, and what is no longer answered the way it was.

Before reading it, you should know:

- [The machine's record](what-the-machine-remembers.md): MAGI, its stores, and reading them with `doas`.

## Why it works this way

A log is worth most on the boot that went wrong, and that is the boot a log on disk is least likely to have whole: the end of a boot that hung, or the start of one that never got far enough to write anything.

So the machine keeps one copy of its journal, in one place, written once. journald holds the boot that is running in memory, and `magi-journal` takes each entry into root's MAGI store as journald receives it, as the stream `journal/entries`. It starts before any service and stops after every other program, so the boot it keeps begins at the initrd's first line and ends after the last unit has stopped. When magid is not running, before it starts, after it stops, or because it is what broke, the journal goes to disk in `/var/lib/magi-journal`, and magid takes it in when it comes back. No boot's log depends on magid having worked during it.

Root's store and that spool are in `@data`, beside the slots, which every slot mounts ([What a slot is](generations.md#what-a-slot-is)). So the machine has one journal whichever slot booted: the attempts of a slot that failed are read from the slot the machine went back to, as earlier boots.

journald numbers every entry it receives, so the journal also knows where it is complete. A run with no number missing is marked complete, a gap is a hole with a count, and a boot held from its first entry is complete from the moment the boot began. A question asked of the journal is answered together with where the answer is complete, so a span the record does not cover is never mistaken for one in which nothing happened.

## What it keeps

- **Every entry, whole,** its message included: who logged it, from which unit and as which user, at what priority, when, and what it said. A single value over 64 KiB, such as a core dump carried in the journal, is left out and its length kept.
- **Every boot of every slot,** in root's store, up to 1 GiB, the oldest dropped first. The spool on disk holds at most 256 MiB.
- **A boot that panics leaves its last words, and the next boot records them,** under the boot that died, even one that died before it started a service ([A boot that crashed](#a-boot-that-crashed)).
- **A power cut loses at most what magid took in its last second,** and nothing logged at `crit` or worse: such an entry is on the disk before the next one is taken. journald's own files kept up to five minutes in memory.
- **This boot in memory as well:** journald holds up to 128 MiB of it, which is what `journalctl` and `systemctl status` read.

## Reading an earlier boot

1. Run `doas magi` and press `3` for **Journal**.
2. Select an option with `↑` and `↓` and press `enter` to change it: **boot** as `-b` counts boots, **unit**, **priority** (`←` and `→` step through them), **grep**, **since** and **until**. The entries come below, asked again at every change, and the command it ran is the line under the options; `y` copies it. **show** set to `boots` lists the boots instead.

Run as yourself, `magi` reads your store, which holds no journal: its **Journal** screen says so, and that `doas magi` reads root's.

```tui magi-journal
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ journal ───────────────────────────────────────────────────────────────────────────────────────────── magi journal ─╮
│ ▌ show         ‹ entries ›                                                                                           │
│   boot         0                                                                                                     │
│   unit         -                                                                                                     │
│   priority     ‹ any ›                                                                                               │
│   identifier   -                                                                                                     │
│   grep         -                                                                                                     │
│   since        -                                                                                                     │
│   until        -                                                                                                     │
│   lines        200                                                                                                   │
│   output       ‹ short ›                                                                                             │
│   file         -                                                                                                     │
│   the entries; the boots it holds (--list-boots); or whether it holds every entry of an export (--compare FILE)      │
│                                                                                                                      │
│ $ magi journal -b 0 -n 200                                                                                           │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ answer ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ 12-27 21:37:04.614 eva-01 cage[1021]: sealed @nerv-2: 214 MiB                                                        │
│ 12-27 21:38:05.614 eva-01 kernel[1022]: nvme0: temperature above threshold, 71 C                                     │
│ 12-27 21:39:06.614 eva-01 dnf[1023]: upgraded 14 packages                                                            │
│ 12-27 21:40:07.614 eva-01 magid[1024]: store 1000 opened                                                             │
│ 12-27 21:41:08.614 eva-01 systemd[1025]: Started magid.service - MAGI.                                               │
│ 12-27 21:42:09.614 eva-01 cage[1026]: sealing @nerv-2                                                                │
│ 12-27 21:43:10.614 eva-01 cage[1027]: seal failed: the ESP has 12 MiB free, 31 MiB needed                            │
│ 12-27 21:44:11.614 eva-01 systemd[1028]: cage.service: Failed with result 'exit-code'.                               │
│ 12-27 21:45:12.614 eva-01 sshd[1029]: Accepted publickey for me from 192.0.2.10 port 51122                           │
│ 12-27 21:46:13.614 eva-01 magi-journal[1030]: taking the journal into journal/entries                                │
│ 12-27 21:47:14.614 eva-01 nerv-power[1031]: profile balanced                                                         │
│ 12-27 21:48:15.614 eva-01 cage[1032]: sealing @nerv-2                                                                │
│ 12-27 21:49:16.614 eva-01 cage[1033]: sealed @nerv-2: 214 MiB                                                        │
│ 12-27 21:50:17.614 eva-01 kernel[1034]: nvme0: temperature above threshold, 71 C                                     │
│ 12-27 21:51:18.614 eva-01 dnf[1035]: upgraded 14 packages                                                            │
│ - done in 0s                                                                                                         │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 ↑↓ option · Enter change · a ask · Esc the list · ? help
```

From a script, as root, since the journal is root's store's: `magi journal` run as anyone else says so, and that `doas magi journal` reads it, as the dashboard's **Journal** screen does:

```
$ doas magi journal --list-boots
$ doas magi journal -b -1 -p err
$ doas magi journal -b -1 -u myservice
$ doas magi journal -b -2 --since "2026-11-23 09:00" --until "2026-11-23 09:30"
```

`--list-boots` prints each boot the journal holds, its offset, its id, its first and last entry's time and how many entries it has. `-b` counts boots as `journalctl` does: `-b` alone is the last, `-b -1` the one before, `-b 1` the first held, or a boot's id. `-u` is a unit's own lines and systemd's lines about it, `-p` a priority and worse, `-t` a syslog identifier, `-g` lines whose message holds a text, ignoring case when the text is all lower case, and `-n` the last lines only. `--since` and `--until` take local time, `YYYY-MM-DD HH:MM:SS` (a `Z` after it for UTC), `@SECONDS`, or `-1h` before now. Each line's time is local, as every time `magi` writes is.

What you see is one line an entry, the time, the host, the program and its process, and the message; a message of several lines is indented under its first.

```
$ doas magi journal --list-boots
   0 35e9bc4aae5d44b1baf6e2a16ebf0bc5 11-23 15:10:44.892 11-23 15:11:17.248     10000 entries
$ doas magi journal -n 1
11-23 15:11:17.248 nerv01 jcost1093178[1093633]: jcost1093178 run 2 line 5000
```

## One kind of entry

Some entries say something about the machine in fields of their own, and root's store keeps each kind as a view of the journal, with those fields named and typed. Nothing is copied: a row is the entry's place and the fields read from it.

| view | its rows | fields |
| --- | --- | --- |
| `journal/failed-units` | each unit systemd marked failed | the unit, its result, the message |
| `journal/selinux-denials` | each access SELinux refused | `scontext` (who asked), `tcontext` and `tclass` (what it asked for), the message |
| `journal/crashes` | each program that dumped core | `pid`, `uid`, `signal`, `comm`, and the crash's fields |
| `journal/oom-kills` | each process the kernel killed when memory ran out | the kernel's line |
| `journal/logins` | each session started and ended | `user`, `session`, the message |
| `journal/doas` | each command run through `doas`, and each failed attempt | the message, which names who ran what, from where |

`magi facts` lists a view's rows in each of the last three boots, each boot with where its answer is complete; `--boots N` asks for more or fewer:

```
$ doas magi facts journal/selinux-denials --boots 1
boot 2aef78a8f90942f0b22f857c4db8a3c4 (1 of the last 1)
  boot .. 11-23 15:10:57.552  complete
  11-23 15:10:57.552 .. now  pending
  11-23 15:10:48.862 #7160 audit_type=1400 scontext="system_u:system_r:storage_setup_t:s0" tcontext="system_u:object_r:run_t:s0" tclass="dir" message="AVC avc:  denied  { create } for  pid=272 comm=\"mount\" name=\"mount\" …"
```

Each row is its time, the entry it came from, and its fields. A view's rows are true of the entries the journal holds; where the journal is not complete, neither is the view.

## What changed before it broke

A failure is often the first sign of a change made a little earlier: a package upgraded, a slot made or promoted, firmware applied. `magi before` takes each row of a view, a failed unit or a crash, and lists beside it what changed on the machine in the hour before it, in the same boot: what cage did to the slots and how the boot was judged ([What happened to each slot](generations.md#what-happened-to-each-slot)), each package a transaction changed ([The record of every transaction](software.md#the-record-of-every-transaction)), and what the firmware was given ([Firmware](firmware.md)).

1. Find the failure: `doas magi facts journal/failed-units`.
2. Ask what came before it: `doas magi before journal/failed-units --boots 1`. On the dashboard, select the view on **Views** (`5`) and press `b`.

What you see is each failure, then each change before it, with how long before:

```
$ doas magi before journal/failed-units --boots 1
boot 2aef78a8f90942f0b22f857c4db8a3c4 (1 of the last 1)
  …
  journal/failed-units 11-23 15:10:55.067 #7594 fields={…, "MESSAGE": b"streams-broken.service: Failed with result 'exit-code'.", …}
    -2.996s cage/slots verb="booted" slot="@nerv-streams" result="ok" kernel="7.3.9" packages="3216c7d755895850" outcome="booted" wall_us=1797533903551404
    -1.600s cage/slots verb="new" slot="@streams-proof" result="ok" kernel="7.3.9" packages="3216c7d755895850" from="@nerv-streams" loginuid=4242 wall_us=1797533904947652
    -1.231s cage/slots verb="exec" slot="@streams-proof" result="ok" kernel="7.3.9" packages="3216c7d755895850" changed="nothing" detail="true" loginuid=4242 wall_us=1797533905316484
    -1.083s cage/slots verb="delete" slot="@streams-proof" result="ok" kernel="7.3.9" packages="3216c7d755895850" loginuid=4242 wall_us=1797533905464566
    -0.523s rpm/transactions op="upgrade" name="nerv-check-updates" evr="0.1.0-18.nerv" arch="aarch64" from="0.1.0-17.nerv" repo="@commandline" disturl="nerv+git:…" tid=1797533905 result="ok" uid=0 loginuid=4242 command="dnf -y --no-gpgchecks --disable-repo=* install /var/tmp/sp/later/nerv-check-updates-0.1.0-18.nerv.aarch64.rpm" root="/" wall_us=1797533906024328
```

`--within 10m` narrows the hour, `--boots N` reaches further back, and `--from` names the streams to look in. A failure with nothing before it says so. The changes are compared on the clock the journal keeps, not the wall clock, so a clock set wrong at boot cannot reorder them.

## A boot that crashed

When the kernel panics, on a bug or on a processor stuck for 20 seconds, it writes the end of its log into the firmware's storage and restarts the machine 10 seconds later; an oops it survives is written the same way. The next boot moves it out of the firmware and files it in `journal/kernel-crashes`: why the kernel stopped, the line that says what happened and the log's last lines, under the boot that crashed. A boot that died before it started a service is kept as a boot of its own, after the boot before it.

1. See what each crash said: `doas magi tail journal/kernel-crashes`.
2. See what changed before it: `doas magi before journal/kernel-crashes`. For a boot that died before anything ran, that is what the boot before it changed last.

```
$ doas magi tail journal/kernel-crashes
1 12-28 13:34:19.936 reason="Panic" dump=1 named=true wall_s=1798461259 headline="Kernel panic - not syncing: sysrq triggered crash" text="…"
2 d14dc1ac+0.231423000s reason="Panic" dump=1 named=false wall_s=1798461282 headline="Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)" text="…"
```

`named=false` is a boot that died before anything named it. A machine that stops without a panic, because it lost power or hung where the kernel could not tell, leaves nothing to file.

## A program that stopped

What it said before it stopped, and anything the kernel said about it, is in this boot's journal:

```
$ journalctl -b -p warning
```

`umalloc` ends a program at the first sign of a heap bug, by design ([The allocator](what-nerv-is.md#the-allocator)). To have it say what it found, run the program again with `umalloc_show_errors=1` in its environment.

## A service that will not start

```
$ systemctl status myservice
$ journalctl -b -u myservice
```

The first shows its state and its last lines; the second, everything it logged this boot. A service that failed on the previous boot is in `doas magi journal -b -1 -u myservice`.

## Something was refused

Three things on the machine refuse by design, and each says so in its own place:

- **SELinux** logs every denial: `doas magi facts journal/selinux-denials` lists them with who asked and what it asked for ([One kind of entry](#one-kind-of-entry)), and `journalctl -g 'avc: +denied'` shows this boot's as they happen.
- **The firewall** drops what nobody opened; `doas nft list table inet nerv` shows what is open ([The firewall](networking.md#the-firewall)).
- **The GPU** admits only members of `video`; `id` shows whether you are one ([Who may use the GPU](compute-fabric.md#who-may-use-the-gpu)).

## The machine is slow

```
$ btop
```

shows the processors, memory, disks, network and the GPU in one screen. `procs` sorts processes, `dust` shows where the disk went, and `axon` shows who is using the GPU, here and across the fleet. A program that is waiting on memory rather than computing shows as pressure: `cat /proc/pressure/memory`.

## When magid is broken

The store is read from its files, with no magid:

```
$ doas magi journal --store /var/lib/magi/stores/system -b -1 -p err
```

Whatever magid did not take before it broke is in the spool, `/var/lib/magi-journal`, as journald's own export format, a text file `grep` reads; magid takes it in first when it runs again, in whichever slot runs next.

## Checking the journal against journald

`--compare` takes entries in journald's export format and says which of them MAGI does not hold, or holds otherwise. For the boot that is running:

```
$ doas journalctl -D /run/log/journal -o export > /tmp/now.export
$ doas magi journal --compare /tmp/now.export
boot 35e9bc4aae5d44b1baf6e2a16ebf0bc5: 10000 entries; MAGI holds 10000 of them, 0 otherwise
every one of 10000 entries is in MAGI, as journald holds it
```

It exits 1 when any entry is missing, and names the first of them.

## What is answered differently

- **`journalctl -b -1`, and every earlier boot,** answer nothing: journald no longer has them. `magi journal` does.
- **`coredumpctl` lists only this boot's crashes.** The cores stay in `/var/lib/systemd/coredump` as before, and each crash's entry is in the journal: `doas magi journal -b -1 -u systemd-coredump` names the program, its signal and the core's file. `magi journal -o export` writes journald's export format, which `systemd-journal-remote` turns back into a journal file for `coredumpctl --file` and `journalctl --file`.
- **An account that may not read the system journal no longer reads its own services' lines** with `journalctl --user`: journald keeps one journal in memory, root's, and MAGI keeps it in root's store.
- **A slot whose MAGI is older than the store** answers no earlier boot. A newer slot's MAGI may have written something into root's store that an older one does not know; the older one then refuses the store, says why in its own log, and changes nothing in it. That boot is not lost: its journal goes to the spool, `journalctl` reads it while it runs, and the next slot with a MAGI that knows the store takes it in, as one more boot.
- **Journal files written before** stay where they are: `journalctl -D /var/log/journal` still reads them, and journald no longer adds to them or removes them. An entry of theirs without a message ID was taken into MAGI without its text, so those files hold the only copy of that text.

## Reference

| command | |
| --- | --- |
| `journalctl -b`, `systemctl status UNIT` | this boot, from journald's memory |
| `magi journal [-b N] [-u UNIT] [-p PRIORITY] [-t ID] [-g TEXT]` | any boot the journal holds |
| `magi journal [--since T] [--until T] [-n N]` | a span of it, or its last lines |
| `magi journal -o short\|short-monotonic\|cat\|export\|json` | each line with the wall clock, seconds into its boot, the message alone, journald's export format, or one JSON object an entry, its fields by name; `--jsonl` and `--json` are `-o json` |
| `magi journal --list-boots` | the boots it holds |
| `magi journal --store DIR` | a store read from its files, with no magid |
| `magi journal --compare FILE` | which entries of an export MAGI does not hold |
| `magi facts journal/KIND [--boots N]` | one kind of entry, with its fields: `failed-units`, `selinux-denials`, `crashes`, `oom-kills`, `logins`, `doas` |
| `magi before VIEW [--within D] [--boots N] [--from S,…]` | each row of a view, with what changed in the hour before it |
| `magi tail journal/kernel-crashes` | what each boot that crashed said last |

Every option is in `magi journal --help` and `tldr magi`.
