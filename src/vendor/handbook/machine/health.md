# The machine's health

The machine's temperatures, clocks, power and device health, recorded for every boot in MAGI: which boots ended because the machine was cut off rather than shut down, what it was doing in its last minutes, how hot each boot ran and how long anything was held down by heat, and the warning it gives before it gets there.

## Synopsis

After reading this chapter, you will know:

- what the machine records about its own health, and how often;
- how to tell a boot that was shut down from one that was cut off, and see the minutes before the cut;
- how to find each boot's hottest reading and the time its GPU and CPUs spent throttled;
- what the warning in the journal means, and what the machine does not do about heat.

Before reading it, you should know:

- [The machine's record](what-the-machine-remembers.md): MAGI, its stores, and reading them with `doas`.
- [The journal](the-journal.md): what the machine said, for any boot.

## Why it works this way

When a machine powers itself off under load, nothing logs it. The journal of that boot simply stops, because the cut came from below the operating system: the board's firmware protecting the chip from heat, or a supply that gave out. What would explain it is the temperatures and the power draw in the minutes before, and on most systems those were on a screen nobody was watching, or nowhere.

So the machine keeps them, the way it keeps its journal. `magi-health` samples every temperature sensor, each group of CPUs, each GPU, the power profile, each NVMe drive's health log and the memory controllers' error counts, and writes them into root's MAGI store as one stream per kind of device: `health/thermal`, `health/cpu`, `health/gpu`, `health/power`, `health/nvme` and `health/memory`. Each record is one sensor, one CPU group or one device at one moment, typed, so a question such as "the hottest reading of each boot" is answered from the columns of the stream with nothing declared in advance.

It looks once a second while the machine is hot (anything at 60 °C or above, or rising fast), its GPU is working, or anything is being throttled, and keeps every reading. Otherwise it looks once every ten seconds and writes only what changed, so an idle machine wakes it six times a minute and its streams barely grow. At the fastest heating measured on a GB10, a second is about half a degree, so the climb from 60 °C to the firmware's cutoff is some seventy samples.

The GPU is read through the compute fabric, as any program reads it, with one session held for as long as the recorder runs ([The GPU](compute-fabric.md)). A machine without a GPU records everything else.

When magid is not running, before it starts, after it stops, or because it is what broke, samples go to disk in `/var/lib/magi-health` and magid takes them in when it is back. Samples are kept with the time they were taken, so a boot's record does not depend on magid having worked during it.

## Which boots were cut off

```
$ doas magi-health boots
```

On the MAGI dashboard (`doas magi`), the same is **health boots** in the palette (`:`), and **health before** the next section's.

Each boot the recorder has samples in, oldest first: its id, whether it **shut down** (the machine reached its shutdown), was **cut off** (the record stops with no shutdown: power lost, a reset, a hang the watchdog ended) or is **running**, how long it ran, its hottest reading and which sensor, the GPU's hottest reading and highest draw, and the time the GPU and the CPUs spent throttled by heat or power.

```
$ doas magi-health boots
boot       ended         uptime hottest                            gpu    gpu W gpu throttled cpu throttled
0de49761   running        4h42m 95.1 °C acpitz/0               58.0 °C      6.1          2 s          0 s
```

This GB10 reached 95 °C on its CPUs alone, with the GPU idle: a reason to read this table before trusting a long run to the machine.

## The minutes before a cut

```
$ doas magi-health before
$ doas magi-health before --minutes 30 --boot 0de497612521413dae4be744b602c135
```

The first shows the last ten minutes of each recent boot that was cut off; the second, the last thirty of one boot, cut off or not. One line a sample: how long before the end, the hottest reading, the GPU's temperature, draw, use and the reasons its clocks were held down, and the CPUs' load and throttling.

```
$ doas magi-health before --minutes 1 --boot 0de497612521413dae4be744b602c135
boot 0de497612521413dae4be744b602c135 (running): its last minute, to 4h42m after it started
 s before   hottest       gpu   gpu W  gpu%    reasons  cpu busy  cooling
     59.0   89.9 °C   57.0 °C     5.9     0      0x400     100 %        0
     58.0   89.3 °C   57.0 °C     5.9     0      0x400     100 %        0
     57.0   90.3 °C   57.0 °C     5.9     0      0x400     100 %        0
     56.0   90.6 °C   57.0 °C     5.9     0      0x400     100 %        0
     55.0   91.4 °C   57.0 °C     6.0     0      0x400     100 %        0
```

A climb of the hottest reading in the last minute, with the GPU busy and drawing near its limit, is heat. A cut with every reading cool is not: look at the journal of that boot for the last thing it said ([The journal](the-journal.md)).

## Each reading now

```
$ magi-health now
```

Takes one sample of every sensor, with everything read, and prints it without keeping it: a quick way to see what the machine reads and what it calls each sensor.

```
$ magi-health now
health/thermal sensor=acpitz/0 milli_c=68000
health/thermal sensor=acpitz/1 milli_c=52800
...
health/cpu group=0:a725 cpus=0-4 busy_pm=0 khz=338000 khz_mean=338000 khz_top=2808000 cooling=0 limited=0 throttled=false
health/cpu group=0:x925 cpus=5-9 busy_pm=500 khz=3900000 khz_mean=2076018 khz_top=3900000 cooling=0 limited=0 throttled=false
...
health/gpu gpu=0 milli_c=50000 mw=4794 util_pct=0 mem_util_pct=0 sm_mhz=208 mem_used=16608161792 reasons=1024 throttled=false pstate=8 energy_mj=79550990
health/power profile=balanced
health/thermal sensor=mlx5:0000:01:00.0/asic milli_c=56000
health/thermal sensor=mt7925_phy0/temp1 milli_c=50000
# NVMe health not read: /dev/nvme0: Permission denied (os error 13)
```

It reads everything but the NVMe drives' health log, which only the recorder may ask a drive for, even as root; the last one it took is `doas magi tail health/nvme -n 1`.

## The warning

A reading at or above 90 °C puts one line in the journal at priority `warning`, with the sensor, how fast it is rising and the temperature at which the firmware cuts the machine's power:

```
magi-health: acpitz/0 is at 90.7 °C, rising 1.50 °C/s; the firmware cuts this machine's power at 104.8 °C
```

It says so once, and again only after every reading has been 5 °C under. Each reading at 90 °C or above is also a row of the view `health/hot`, and each GPU reading of `health/gpu-hot`:

```
$ doas magi facts health/hot
$ doas magi facts health/gpu-throttled
```

The machine takes no action on heat: it does not stop work or slow anything down. What to stop is a decision for whoever owns the work, and a unit can be started on the fact itself ([Answers that stay current](answers-that-stay-current.md)).

## Reference

| command | what it does |
| --- | --- |
| `magi-health boots [--boots N]` | each of the last N boots (10): how it ended, its hottest reading, the GPU's, and time throttled |
| `magi-health before [--minutes N] [--boot ID]` | the last N minutes (10) of each boot that was cut off, or of one boot |
| `magi-health now` | one sample of everything, printed, not kept |

| stream | one record is |
| --- | --- |
| `health/thermal` | one temperature sensor: the SoC's thermal zones each sample, the devices' own sensors once a minute while hot and every ten minutes otherwise |
| `health/cpu` | one group of CPUs (a cluster's cores of one kind): load, clocks and throttling |
| `health/gpu` | one GPU: temperature, power, use, clocks, memory, the reasons its clocks are held down, its energy counter |
| `health/power` | the power profile, and each power sensor the board has |
| `health/nvme` | one NVMe drive's health log: temperature, wear, spare, media errors, unsafe shutdowns |
| `health/memory` | one memory controller's corrected and uncorrected errors |

| view | its rows |
| --- | --- |
| `health/hot` | each temperature at or above 90 °C |
| `health/gpu-hot` | each GPU reading at or above 90 °C |
| `health/gpu-throttled` | each GPU sample held down by heat or power |
| `health/cpu-throttled` | each CPU sample the kernel throttled for heat |
| `health/shutdowns` | each boot that reached its shutdown |

The streams are read with `magi` like any other ([The machine's record](what-the-machine-remembers.md)). The recorder runs as `magi-health.service`; `systemctl status magi-health` shows it, and `tldr magi-health` lists the commands.
