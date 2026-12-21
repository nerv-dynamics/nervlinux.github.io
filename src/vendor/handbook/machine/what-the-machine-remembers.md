# The machine's record

MAGI is the machine's own record: one service, `magid`, that keeps what Nerv's programs record and the machine's journal, knows which program wrote every record, keeps the answers to questions current as records arrive, and knows where its record is complete. This chapter says what it keeps and how to read it; the chapters after it show how to write a record of your own, ask it questions, find things in it, and keep it safe.

## Synopsis

After reading this chapter, you will know:

- what a store, a stream and a view are, and who may write each;
- how to open the MAGI dashboard and read what a store holds;
- how to read a stream's records, yours and the machine's, from the dashboard and from a script;
- what a hole in the record means, and why the record says where it has one;
- which chapter to read next for what you want to do.

Before reading it, you should know:

- how to open a terminal and use `doas` ([The first hour](the-first-hour.md)).

## Why it works this way

Every program keeps its history its own way: a log file, a directory of JSON, a database file of its own. A file belongs to whoever can write it, so anything running as you can change a program's history and leave no mark, nothing can tell what a program recorded from what something else wrote in its name, and a question that crosses programs, such as what changed on this machine before a build started failing, has nowhere to be asked.

MAGI is that one place, and it is a service rather than a library. One daemon writes every store on the machine, and nothing else writes them. Because every write goes through it, it can do four things a file cannot:

- **Say who wrote what.** magid asks the kernel which user and which program is at the other end of its socket, and a program writes only the streams it declared. A writer that cannot reach magid leaves a file, and magid takes it in under the name the kernel gave it. A record in a program's stream is that program's.
- **Show a changed record.** Records are chained by hash, so a record altered on the disk after the fact is found, and a batch of records is kept whole or not at all.
- **Keep answers current.** A question you declare, such as which jobs are due or how many times each unit failed, is a view, and it changes in the same batch as the records it reads. It is never behind them, and a program waiting on it is told when it changes.
- **Know where it is complete.** A record arrives with what its writer knows about what came before it. Where the record has a gap, MAGI says so, so a span it does not cover is never mistaken for one in which nothing happened.

What follows for you: one command reads any program's history, one dashboard shows every store's state, and an answer comes with how far it can be trusted. Idle, magid sets no timer and wakes nothing; it starts at boot, and closes a store nobody is using.

## What a store holds

**A store per account.** Yours holds what your programs record, and only you, and root, can read it. Root's store is the machine's own: the journal, and what system services record. `magi` reads your store; `doas magi` reads root's. Every store is in `@data`, which every slot mounts, so booting another slot changes the system and never what was recorded ([What a slot is](generations.md#what-a-slot-is)).

**Streams.** A store holds streams, each written by one program, and named like a path: `jobs/tasks`, `journal/entries`, `yui/turns`. There are three kinds:

| kind | |
| --- | --- |
| history | records in the order they were written, each kept as it was written: the journal, a conversation, a build log |
| state | keys and their current values: a list of jobs, an index of packages, a conversation's place |
| view | a question over other streams, kept current: an index, a filter, a join, a count, a search |

**Types.** A record of a typed stream has named fields: a job's `name`, `state` and `owner`. A package installs the types its programs write in `/usr/share/magi/schemas`. A type grows by versions, each adding fields and never renaming or changing one, so a reader written today reads next year's records.

**Time.** Every record carries the boot it was written in and how far into that boot, with the wall clock kept beside it for what it is. A machine whose clock was wrong for a week still has that week in the right order.

**Limits.** A store has a budget, 10% of the disk unless root sets another, and every stream a byte cap it declared. What is over a limit is refused before anything is written, never cut short ([MAGI's limits](../reference/magi-limits.md)). What an answer from magid promises across a crash, a power cut, an update and a rollback is [What MAGI promises](../reference/magi-contract.md).

Today the machine's journal is kept here ([The journal](the-journal.md)), and so are yui's conversations ([Agents](agents.md#conversations)), geofront's record of the packages in a repository it builds into ([Building your own](building-your-own.md)), the runs and claims of [Experiments](experiments.md), and the code index of any source tree you read in ([Finding things](finding-things.md)).

## Opening the dashboard

Run `magi` with no arguments at a terminal, or `magi tui`:

```tui magi-overview
 MAGI  1 Overview  2 Log  3 Facts  4 Views  5 Claims  6 Peers  7 Ask                         uid 1000  store 1bd1189b
╭─ magid ─────────────────────────────────────╮╭─ streams ───────────────────────────────────────────── Enter opens ─╮
│ magid     answered in 1.6 ms                ││ jobs/tasks                        state    magi.job 6..=5           │
│ socket    /run/magi/magid.sock              ││ jobs/due                          view     filter jobs/tasks stat.. │
│ store     1bd1189b7499c4eaa63bb699307ee32.. ││ jobs/by-owner                     view     index jobs/tasks owner   │
│ as        magi-tui                          ││ jobs/log                          history  bytes 1..=5              │
│ boot      0de497612521413dae4be744b602c135  ││ code/magi.partitions              state    magi.code-partition 4... │
│ log       15.9 MiB visible, 15.9 MiB dura.. ││ code/magi.retracted               state    magi.code-retracted 1... │
│ streams   1 history, 5 state, 5 views, 1 .. ││ code.a/magi/files                 state    magi.code-file 293..=292 │
│                                             ││ code.a/magi/facts                 state    magi.code-fact 62887.... │
│                                             ││ code.a/magi/names                 view     index code.a/magi/fact.. │
│                                             ││ code.a/magi/uncovered             view     filter code.a/magi/fil.. │
│                                             ││ code.a/magi/calls                 view     edges code.a/magi/fact.. │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
│                                             ││                                                                     │
╰─────────────────────────────────────────────╯╰─────────────────────────────────────────────────────────────────────╯
╭─ output ───────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                        │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-7 screen  ↑↓ select  Enter open  Esc back  r region  / query  ? help  q quit
```

- **magid**, on the left, says how quickly magid answered, which store this is, which boot it is, and how much the store's log holds.
- **streams** lists every stream with its kind, its type or its view's question, and the records it holds.
- **output**, at the bottom, shows every command the dashboard runs, as you would type it, and what it printed.
- The top line names the seven screens, which `1` to `7` open; the bottom line lists the keys, and `?` explains each one.

The seven screens are **Overview**, **Log** (a stream's records), **Facts** (a view's rows, each followed to the record it stands for), **Views** (each view's question, and where it is complete), **Claims** (the claims of [Experiments](experiments.md), soonest due first), **Peers** (none: MAGI does not share a record between machines yet), and **Ask** (searching a text view).

The dashboard writes nothing. Every action runs the `magi` command it shows, and what you type is only ever a query. `c` stops a command that is taking too long. To read root's store, run it as `doas magi`.

From a script: `magi status` prints the store, and every stream with its kind, its type and its records.

```
$ magi status
store       1bd1189b7499c4eaa63bb699307ee32c (uid 1000, through magid)
log         16704081 bytes visible, 16704081 durable, 24 batches
jobs/tasks  state magi.job  records 6..=5
jobs/due  view filter jobs/tasks state == due
jobs/by-owner  view index jobs/tasks owner
jobs/log  history bytes  records 1..=5
...
```

## Reading a stream

1. Press `2` for **Log**.
2. Select a stream with `↑` and `↓`. Its last records fill the pane on the right, each with its number, its boot and the seconds into that boot, and what it says.

```tui magi-log
 MAGI  1 Overview  2 Log  3 Facts  4 Views  5 Claims  6 Peers  7 Ask                         uid 1000  store 1bd1189b
╭─ streams ──────────────── 6 ─╮╭─ jobs/log ───────────────────────────────────────────────────────── records 1..=5 ─╮
│ jobs/tasks                   ││ ~~ hole  0de49761 +0.000000s..+10290.722093s: the store cannot say every record .. │
│ jobs/log                     ││      1 0de49761+10289.778156668s backup: started                                   │
│ code/magi.partitions         ││      2 0de49761+10289.778156668s backup: 41 GiB to copy                            │
│ code/magi.retracted          ││      3 0de49761+10289.778156668s rotate-logs: 12 files rotated                     │
│ code.a/magi/files            ││      4 0de49761+10289.778156668s reindex: waiting for the build host               │
│ code.a/magi/facts            ││      5 0de49761+10289.778156668s mirror-sync: 3 of 7 mirrors done                  │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
│                              ││                                                                                    │
╰──────────────────────────────╯╰────────────────────────────────────────────────────────────────────────────────────╯
╭─ output ───────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                        │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
│                                                                                                                    │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-7 screen  ↑↓ select  Enter open  Esc back  r region  / query  ? help  q quit
```

The `~~ hole` line is the record being honest: the stream was declared ten thousand seconds into this boot, so nothing in it can say what happened before then. A line like it appears wherever the store cannot say that every record is there, whether the writer started late, lost track, or a span was never sent. [Answers that stay current](answers-that-stay-current.md#where-an-answer-is-complete) explains how a writer marks a span complete, and what a question does with one that is not.

From a script:

```
$ magi tail jobs/log -n 3
$ doas magi tail journal/entries -n 5
```

`tail` prints a stream's last records, ten unless `-n` says otherwise. A state stream is read by key instead: `magi get jobs/tasks backup` prints one key's record, and `magi range jobs/tasks` every key in order, with `--from` and `--to` to bound them.

## Reading the machine's record

Root's store holds what the machine itself records. The commands are the same, run with `doas`:

```
$ doas magi status
$ doas magi journal -b -1 -p err
$ doas magi facts journal/failed-units
```

The second prints the errors of the previous boot, and [The journal](the-journal.md) covers it in full. The third says which units failed in each of the last three boots, and for each boot whether that list is complete: a boot marked complete had no other failures.

Some streams in root's store belong to services: `geofront/…` to geofront, `claim/…` to Balthasar, `journal/…` to magi-journal, `health/…` to magi-health, `cage/…` to cage and `rpm/…` to the package manager. cage and the package manager never wait for magid: each leaves a file, and magid takes it in under the name the kernel gave it, as it does for magi-journal and magi-health while magid is not running. Reading them is safe; only the program that declared a stream writes it.

## Where to go next

| to | read |
| --- | --- |
| record something from your own program or script | [Keeping a program's record](keeping-a-record.md) |
| keep an answer current, start a unit when something becomes true, or know how complete an answer is | [Answers that stay current](answers-that-stay-current.md) |
| find records by their words or by a vector, or ask a source tree what calls what | [Finding things](finding-things.md) |
| read any boot's journal | [The journal](the-journal.md) |
| see what changed before something broke | [What changed before it broke](the-journal.md#what-changed-before-it-broke) |
| back up a store, move it, remove something recorded by accident, or end a stream | [Backup, redaction and retirement](backup-and-redaction.md) |
| know how fast it is | [How fast MAGI is](how-fast-magi-is.md) |

## Reference

The keys in the dashboard:

| key | |
| --- | --- |
| `1` to `7` | Overview, Log, Facts, Views, Claims, Peers, Ask |
| `tab`, `shift+tab` | the next screen, the one before |
| `↑` `↓`, `j` `k` | select |
| `←` `→`, `h` `l` | the list, or what the selection holds |
| `PgUp` `PgDn` | scroll the output pane |
| `enter` | open the selection: a row's chain, a claim's trial, a view's rows |
| `esc` | back up the chain |
| `r` | where the selected stream or view is complete |
| `/` | type a query: on **Facts**, what the rows' keys begin with; elsewhere, words for **Ask** |
| `c` | cancel the running command |
| `ctrl+r` | read the store again now |
| `?` | every key, explained |
| `q` | quit |

The commands for reading:

| command | |
| --- | --- |
| `magi status` | the store, and every stream |
| `magi tail STREAM [-n N]` | a history stream's last records |
| `magi get STREAM KEY` | one key of a state stream or a view |
| `magi range STREAM [--from K] [--to K] [-n N]` | a state stream's keys, in order |
| `magi region STREAM` | where a stream or a view is complete, per boot |
| `magi schema [TYPE]`, `magi schema --installed` | the types a store holds, or the ones packages installed |
| `magi journal …` | the machine's journal ([The journal](the-journal.md)) |

`magi --help` lists every command, and `tldr magi` the ones used most. With `doas`, each reads root's store instead of yours.
