# How fast MAGI is

What the machine's record does, measured: how many durable writes it takes from many programs at once, how soon a program hears that an answer changed, what keeping answers current costs a write, and how quickly it finds records by their words, by a vector and by what they connect to. Every figure here is stated with the machine, the size and the durability it was measured at, and this chapter shows how to measure the first ones on your own machine.

## Synopsis

After reading this chapter, you will know:

- what MAGI does on a GB10 workstation, for each kind of question it answers;
- what each figure was measured at: the machine, the sizes, the durability;
- why a store shared by every program is fast where a file per program is not;
- how to measure many writers, and where the GPU is used, on your own machine.

Before reading it, you should know:

- what streams and views are, and how durable a write is when it is answered: [Keeping a program's record](keeping-a-record.md) and [Answers that stay current](answers-that-stay-current.md).

## Why it works this way

Four things in MAGI's design are where its speed comes from, and each is a consequence of one service writing every store.

**Many writers share one sync.** A durable write is answered once it is on the disk, and the disk's sync is the expensive part. magid commits whatever has arrived together under one sync, so when many programs write at once, each pays a fraction of one. A program on its own pays one sync, about what the disk costs.

**An answer moves by the difference.** A view is never computed again from the history. Each write changes each answer by what that write contributes, in the same batch, so keeping an answer costs a write what the write changes, and reading it costs the answer's size, however long the history behind it.

**A change is pushed, not polled.** A program following an answer is sent each change as the batch that made it is kept. It hears sooner than any program asking on a timer, and spends nothing while nothing changes.

**Searches read what they need.** A text search reads the postings of the words asked, and a search for the nearest vectors scans a compact code of each vector and rescores only the best candidates exactly. Both run on the GPU from the size where that is faster on your machine, and so do a scan of a stream's columns (its groups, the first of them by an aggregate, a join to a small stream) and a question of a whole graph, with the same answers to the bit. magid measures that size itself, and uses the GPU by default.

## The figures

Measured on 17 December 2026 on a GB10 workstation: 10 Cortex-X925 and 10 Cortex-A725 cores, 128 GB of memory, ext4 on NVMe, the processes on the X925 cores. The GPU figures are from a second GB10 the same day, through axon. Each figure is the median of two or three runs, and every answer was checked against the records before it was timed.

**Many programs writing at once.**

| | |
| --- | --- |
| 64 programs each saving a 200-byte record, each answered once synced | 95,000 writes a second, p99 2.2 ms |
| 64 programs each saving a 400-byte session turn, synced | 76,000 a second, p99 2.6 ms |
| one program on its own, synced | 140 µs at the median, 1.07 times a bare sync of the same bytes on the same disk (measured 23 November 2026) |

**Answers kept current.**

| | |
| --- | --- |
| saving 200,000 records with three answers kept current, synced in batches of 1,024 | 2.5 µs a record, wall time |
| a journal arriving at 20,000 entries a second with four answers kept, 2,000,000 entries behind it: from a failure's arrival to another program holding it | 0.34 ms at the median, 0.72 ms p99 |
| which units failed in each of the last three boots, over 25 boots kept, and where that list is complete | 0.39 ms |

**Finding things.**

| | |
| --- | --- |
| the best 8 of 2,000,000 lines for a common word | 28 ms |
| the same for a rare word | 0.03 ms |
| taking a line in, its words indexed as it arrives | 2.6 µs a line (measured on 22 December 2026 on the GPU workstation, btrfs on LUKS) |
| the best 8 of 2,000,000 lines for a common word, the first search after magid starts again | 47 ms (the same machine and day) |
| the 10 nearest of 1,000,000 vectors of 384 dimensions, exactly, one core | 15 ms |
| the same on the GPU | 1.2 ms (NVFP4 codes), 1.8 ms (int8) |
| the 10 nearest of 1,000,000 vectors of 1,024 dimensions, on the GPU | 2.5 ms (NVFP4), 4.1 ms (int8) |
| what 1,000 functions call, two calls deep, in a call graph of 2,000,000 calls | 10 ms |
| what one function calls, three calls deep, in the same graph | 0.3 ms |
| the same, just after 1,000 more calls were added (59,000 functions reached) | 14 ms |

**Questions of many rows, on the GPU.** Measured on 21 December 2026 on the GB10 workstation that
has the GPU, through axon, every answer checked against the rows before it was timed. A journal of
1,000,000,000 entries, each a time, a priority, one of 1,000 units, a process, one of 1,000,000
users and a size, kept as a stream's column runs on disk; the columns a question reads held on the
GPU after the first question reads them.

| | |
| --- | --- |
| the warnings and worse, by unit, with their bytes | 0.16 s |
| the ten users who logged the most bytes | 0.77 s |
| every entry's bytes by its unit's team, joined to a table of 900 units | 0.18 s |
| the first of these questions, its columns copied to the GPU as it asks | 0.9 s |

**Graphs, on the GPU.** The same machine and day, a call graph of 100,000,000 calls between
10,000,000 functions, held on the GPU:

| | |
| --- | --- |
| how many separate clusters it falls into, and the largest | 0.14 s (1.5 s on one core) |
| everything one function reaches, either way, as far as it goes | 0.17 s (4.4 s on one core) |
| the functions called from the most places | 2 ms (80 ms on one core) |

**Recovery.** After the process is killed outright, a store of 1,000,000 to 2,000,000 records answers again in 25 to 35 ms, with every write it had answered as durable (measured 23 November 2026, the same kind of machine).

**A backup on another machine** ([Backing up to another machine](replicas.md)). Measured on 21 December 2026 on a GB10 workstation, with btrfs on LUKS on NVMe, and source and replica on the same machine. The figure for a write is the time from the source answering a `sync` write until the source hears that its replica has the write on its own disk.

| | |
| --- | --- |
| one 200-byte record at a time, each written `sync` | 0.75 ms at the median, 1.4 ms p99 |
| 1,000,000 records of 200 bytes, written as fast as the source takes them | held by the replica 1.8 s after the first, 109 MiB/s |
| 97 MiB written while the replica was stopped | held 0.74 s after it started again |

Between two GB10 workstations, measured on 23 December 2026, with the backup kept on the second machine and the two connected over the local network through an encrypted pipe:

| | |
| --- | --- |
| one 200-byte record at a time, each written `sync` | 5.5 ms at the median, 9.4 ms p99 |
| 1,000,000 records of 200 bytes, written as fast as the source takes them | held by the backup 3.9 s after the first, 49 MiB/s |
| 97 MiB written while the backup was stopped | held 3.6 s after it started again, 27 MiB/s |
| a store of 290 MiB and 1,500,000 records restored from the backup, checked whole | 9.3 to 10.7 s |

## Measuring many writers on your machine

`magi bench` runs a seeded workload and says what it cost. By default it runs in its own process, on a scratch store it makes in your cache directory and removes when it is done, so a measurement leaves nothing behind. `--magid` runs it through magid instead, many clients at once, on streams of its own, `bench/…`, in your store, which it retires when it is done:

```
$ magi bench --magid --clients 64 --records 64000 --size 200 --durability group
64000 records of 200 B in batches of 1, 64 clients, group: 131010 records/s; per call p50 474.7 us, p99 889.0 us
  through magid, in your store; its 4 streams retired
```

This one ran on a store in memory, so its syncs cost nothing; on your disk the figure is your disk's. `--clients 1` shows what one program pays, and `--durability sync` what a sync of its own costs. The difference between a run with `--magid` and one without is what the socket and magid add to a batch. `--store DIR` runs it in a directory you choose, and leaves it there to look at.

## Measuring the GPU on your machine

magid measures by itself, the first time it finds the GPU and whenever the GPU, its driver or MAGI changes, from what size each kind of search, and each column scan, is faster on the GPU ([Searching on the GPU](finding-things.md#searching-on-the-gpu)). To measure by hand and see every size it tries:

```
$ doas /usr/libexec/magid profile
```

The line it prints says, for a text search, for each code of a vector search, for a column scan and for each kind of graph question, the size from which the GPU is used; `never` means the processors are faster at every size it tried. A running magid keeps the profile it has until what it measured on changes.

On a GB10, a scan of 20,000,000 journal entries by unit and priority takes 2 to 4 ms on the GPU and 7 to 12 ms across every processor core; a text search of 2,000,000 lines for a common word takes 6 ms on the GPU and 29 ms on one core (measured 21 December 2026).

## Reference

| what it measures | command |
| --- | --- |
| one writer in this process, on a scratch store it removes | `magi bench [--records N] [--size B] [--batch N] [--durability D]` |
| many writers through magid, on streams it retires after | `magi bench --magid [--clients N] [--buffered] ...` |
| the same in a directory you keep | `magi bench --store DIR` |
| where the GPU pays (magid measures it itself) | `doas /usr/libexec/magid profile` |

What an answer promises is in [What MAGI promises](../reference/magi-contract.md); the sizes and rates a store holds to are in [MAGI's limits](../reference/magi-limits.md).
