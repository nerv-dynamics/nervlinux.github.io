# The machine's record

MAGI is the machine's own record: one service, `magid`, that keeps what Nerv's programs record and the machine's journal, knows which program wrote every record, keeps the answers to questions current as records arrive, and knows where its record is complete. This chapter says what it keeps and how to read it; the chapters after it show how to write a record of your own, ask it questions, find things in it, and keep it safe.

## Synopsis

After reading this chapter, you will know:

- what a store, a stream and a view are, and who may write each;
- how to open the MAGI dashboard and read what a store holds;
- how to read a stream's records, yours and the machine's, from the dashboard and from a script;
- what a hole in the record means, what unwitnessed time means, and why the record says which it has;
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

**Time.** Every record carries the boot it was written in and how far into that boot, so a machine whose clock was wrong for a week still has that week in the right order. magid notes what the wall clock said as each boot went, and every time is shown by it, in your local zone: `12-27 21:05:31.115`, with the year in front when it is not this one. The dashboard says how long ago, `3m ago`. `--raw-time` shows a time as the store keeps it, the boot and the seconds into it.

**Limits.** A store has a budget, 10% of the disk unless root sets another, and every stream a byte cap it declared. What is over a limit is refused before anything is written, never cut short ([MAGI's limits](../reference/magi-limits.md)). What an answer from magid promises across a crash, a power cut, an update and a rollback is [What MAGI promises](../reference/magi-contract.md).

Today the machine's journal is kept here ([The journal](the-journal.md)), and so are yui's conversations ([Agents](agents.md#conversations)), geofront's record of the packages in a repository it builds into ([Building your own](building-your-own.md)), the runs and claims of [Experiments](experiments.md), and the code index of any source tree you read in ([Finding things](finding-things.md)).

## Opening the dashboard

Run `magi` with no arguments at a terminal, or `magi tui`:

```tui magi-overview
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ magid ──────────────────────────────────────╮╭─ streams ────────────────────────────────────────────── Enter opens ─╮
│ magid     answered in 2.0 ms                 ││ > jobs/runs            history   10 records    idle  magi.run        │
│ socket    /home/me/.local/state/magi/demo/.. ││   jobs/hosts           history    3 records    idle  magi.host       │
│ store     2e180481e6754bb5f2687de0dd018e5f.. ││   jobs/tasks           state         5 keys    idle  magi.job        │
│ as        magi-tui                           ││   jobs/deps            state         3 keys    idle  magi.dep        │
│ boot      0de497612521413dae4be744b602c135   ││   jobs/log             history    5 records    idle  bytes           │
│ log       3.9 MiB visible, 3.9 MiB durable.. ││   jobs/due             view          2 rows          filter jobs/t.. │
│ streams   6 history, 6 state, 15 views, 1..  ││   jobs/by-owner        view          5 rows          index jobs/ta.. │
│ writing   nothing in the last 10 s           ││   jobs/graph           view          3 rows          edges jobs/de.. │
│ holds     987 records, 15736 keys, 24967 r.. ││   jobs/failed          view          2 rows          hfilter jobs/.. │
│                                              ││   docs/chunks          history  925 records    idle  magi.chunk      │
│                                              ││   docs/words           view        925 rows          text docs/chu.. │
│                                              ││   yui/lineage          history    8 records    idle  magi.lineage    │
│                                              ││   yui/lineage-graph    view          8 rows          edges yui/lin.. │
│                                              ││   code/cage.partitions state          1 key    idle  magi.code-par.. │
│                                              ││   code/cage.retracted  state         0 keys    idle  magi.code-ret.. │
│                                              ││   code.a/cage/files    state        60 keys    idle  magi.code-file  │
│                                              ││   code.a/cage/facts    state     15667 keys    idle  magi.code-fact  │
│                                              ││   code.a/cage/names    view      15667 rows          index code.a/.. │
│                                              ││   code.a/cage/uncove.. view          4 rows          filter code.a.. │
│                                              ││   code.a/cage/calls    view       8351 rows          edges code.a/.. │
│                                              ││   journal/entries      history   36 records    idle  magi.journal    │
│                                              ││   journal/failed-units view          0 rows          hfilter journ.. │
│                                              ││   journal/selinux-de.. view          0 rows          hfilter journ.. │
│                                              ││   journal/crashes      view          0 rows          hfilter journ.. │
╰──────────────────────────────────────────────╯╰──────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                          │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · : Ctrl-p every verb · ? help · q quit
```

- **magid**, on the left, says how quickly magid answered, which store this is, which boot it is, how much the store's log holds, and what is being written into it now.
- **streams** lists every stream with its kind, how many records, keys or rows it holds, how many a second are written into it, and its type or its view's question. A view that still reads a retired source beside a live one says which, and answers from the rest.
- **output**, at the bottom, shows every command the dashboard runs, as you would type it, and what it printed.
- The top line names the screens, which `1` to `9` and `0` open, the one on show in brackets; the bottom line lists the keys, and `?` explains each one.

What is on screen is read again every second, so a record written anywhere shows without a key pressed: a row that arrived slides in, and a screen's name in the top line says `+3` for what changed in its streams since you last looked at it.

The screens are **Overview**, **Log** (a history's records, or a state stream's keys), **Journal** (the machine's journal, by boot, unit and priority), **Facts** (a view's rows, each followed to the record it stands for), **Views** (each view's question, and where it is complete), **Find** (a text view's best records), **Scan** (a history counted, summed and ranked), **Graph** (what a graph reaches, how each vertex is reached, and the graph's whole shape), **Claims** (the claims of [Experiments](experiments.md), soonest due first, there while the store has claims), and **Replicas** (the stores this machine keeps of your others, any of which the dashboard can read instead of this one).

Every verb of the `magi` command is also on the dashboard, by the same name, the ones that write included. `:` lists every screen and every verb (so do `ctrl+p` and `ctrl+space`); choose one, answer what it asks for, and it runs. **Journal**, **Find**, **Scan** and **Graph** each show their command's options as a form: select an option, press `enter` to change it, and the question is asked again with the command line shown under the form, as you would type it. `y` copies that command line, to paste into a terminal or a script.

```tui magi-palette
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ magid ──────────────────────────────────────╮╭─ streams ────────────────────────────────────────────── Enter opens ─╮
│ magid     answered in 1.9 ms                 ││ > jobs/runs            history   10 records    idle  magi.run        │
│ socket    /home/me/.local/state/magi/demo/.. ││   jobs/hosts           history    3 records    idle  magi.host       │
│ store     2e180481e6754bb5f2687de0dd018e5f.. ││   jobs/tasks           state         5 keys    idle  magi.job        │
│ as        magi-tui                           ││   jobs/deps            state         3 keys    idle  magi.dep        │
│ boot      0de╭ MAGI ──────────────────────────────────────────────────────────────────────────────────╮tes           │
│ log       3.9│› ret▏                                                                                  │lter jobs/t.. │
│ streams   6 h│────────────────────────────────────────────────────────────────────────────────────────│dex jobs/ta.. │
│ writing   not│▌ retire  end streams so the space they held comes back, and their names are free; a v..│ges jobs/de.. │
│ holds     987│  restore  bring your store back from the replica another machine keeps of it, into an..│ilter jobs/.. │
│              │  redact  hide records wherever they lie, and from every view; or delete a state strea..│gi.chunk      │
│              │  graph components  a graph view's whole graph: how many separate parts it falls into,..│xt docs/chu.. │
│              │────────────────────────────────────────────────────────────────────────────────────────│gi.lineage    │
│              │ end streams so the space they held comes back, and their names are free; a view lives  │ges yui/lin.. │
│              │ as long as something it reads lives: one whose every source goes goes with them, and   │gi.code-par.. │
│              ╰────────────────────────────────────────────────────────── enter choose · esc back · ↑↓ ╯gi.code-ret.. │
│                                              ││   code.a/cage/files    state        60 keys    idle  magi.code-file  │
│                                              ││   code.a/cage/facts    state     15667 keys    idle  magi.code-fact  │
│                                              ││   code.a/cage/names    view      15667 rows          index code.a/.. │
│                                              ││   code.a/cage/uncove.. view          4 rows          filter code.a.. │
│                                              ││   code.a/cage/calls    view       8351 rows          edges code.a/.. │
│                                              ││   journal/entries      history   36 records    idle  magi.journal    │
│                                              ││   journal/failed-units view          0 rows          hfilter journ.. │
│                                              ││   journal/selinux-de.. view          0 rows          hfilter journ.. │
│                                              ││   journal/crashes      view          0 rows          hfilter journ.. │
╰──────────────────────────────────────────────╯╰──────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                          │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 Enter take · Esc back · ctrl+space close
```

Typing narrows the list; `esc` goes back a step.

Every action runs the `magi` command it shows. What ends something for good, retiring a stream, redacting records or restoring a store, is asked first, in the words of the command's own `--dry-run`: what it ends, with counts. `No` is chosen until you choose otherwise; `y` or `enter` on the act does it. `c` stops a command that is taking too long. To read root's store, run it as `doas magi`.

From a script: `magi status` prints the store, and every stream with its kind, its type and what it holds.

```
$ magi status
store       1bd1189b7499c4eaa63bb699307ee32c (uid 1000, through magid)
log         16704081 bytes visible, 16704081 durable, 24 batches
jobs/tasks     state magi.job  5 keys
jobs/due       view filter jobs/tasks state == due  2 rows
jobs/by-owner  view index jobs/tasks owner  5 rows
jobs/log       history bytes  5 records
...
```

## Reading a stream

1. Press `2` for **Log**.
2. Select a stream with `↑` and `↓`. Its last records fill the pane on the right, each with its number, how long ago it was written, and what it says. The newest is at the bottom, and while the selection is on it the pane follows new records as they are written.

```tui magi-log
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ streams ─────────────── 12 ─╮╭─ jobs/log ─────────────────────────────────────────────── records 1..=5 · following ─╮
│   jobs/runs                  ││        1  14s ago  backup: started                                                   │
│   jobs/hosts                 ││        2  14s ago  backup: 41 GiB to copy                                            │
│   jobs/tasks                 ││        3  14s ago  rotate-logs: 12 files rotated                                     │
│   jobs/deps                  ││        4  14s ago  reindex: waiting for the build host                               │
│ > jobs/log                   ││        5  14s ago  mirror-sync: 3 of 7 mirrors done                                  │
│   docs/chunks                ││                                                                                      │
│   yui/lineage                ││                                                                                      │
│   code/cage.partitions       ││                                                                                      │
│   code/cage.retracted        ││                                                                                      │
│   code.a/cage/files          ││                                                                                      │
│   code.a/cage/facts          ││                                                                                      │
│   journal/entries            ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││ --------------------------------------------------------~  - unwitnessed  ~ pending  │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                          │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · : Ctrl-p every verb · ? help · q quit
```

A record written by a command that comes and goes, as these were, is written while no writer holds the stream open. That time is **unwitnessed**: every record written is there, and nothing vouches that nothing else happened, which is all a short-lived writer can offer. A `~~ hole` line appears only where records may be missing: a writer that lost track, a span never sent, records retention forgot, or one that was redacted. [Answers that stay current](answers-that-stay-current.md#where-an-answer-is-complete) explains how a writer marks a span complete, and what a question does with one that is not.

From a script:

```
$ magi tail jobs/log -n 3
3 12-27 21:05:31.115 rotate-logs: 12 files rotated
4 12-27 21:05:31.115 reindex: waiting for the build host
5 12-27 21:05:31.115 mirror-sync: 3 of 7 mirrors done
$ magi tail jobs/log -f
$ doas magi tail journal/entries -n 5
```

`tail` prints a stream's last records, ten unless `-n` says otherwise, and with `-f` every record after them as it is written, until you stop it with `ctrl+c`. A state stream is read by key instead: `magi get jobs/tasks backup` prints one key's record, and `magi range jobs/tasks` every key in order, with `--from` and `--to` to bound them.

## Reading from a program

Every verb that answers writes text for a person, piped or not, so `magi tail jobs/log | grep backup` works as it reads. For a program, `--jsonl` writes the answer as JSON records, one a line, as each is had, and `--json` as one array once it is whole:

```
$ magi tail jobs/log -n 1 --jsonl
{"stream":"jobs/log","seq":5,"boot":"0de497612521413dae4be744b602c135","mono_ns":891723379271147,"wall_ns":1798405531115000000,"redacted":false,"text":"mirror-sync: 3 of 7 mirrors done"}
```

A record's field names are the same whichever way it is asked, and a field is added, never renamed. A record's fields are data, typed as its stream's type has them, never a line of text to take apart. An answer that does not end, `tail -f`, writes one record a line under `--json` as well, as each comes, so stopping it loses nothing. A short flag takes its value attached, as `-n5`. A command exits 0 when it answered, an empty answer included, which says why it is empty; 1 when the store refused or something failed; and 2 when the command line is not one `magi` takes, with a line that says exactly what was wrong and what was probably meant. `magi VERB --help`, or `magi help VERB`, says one verb in full, with examples.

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
| find a command you ran, or forget one | [Your shell's history](shell-history.md) |
| see what changed before something broke | [What changed before it broke](the-journal.md#what-changed-before-it-broke) |
| back up a store, move it, remove something recorded by accident, or end a stream | [Backup, redaction and retirement](backup-and-redaction.md) |
| know how fast it is | [How fast MAGI is](how-fast-magi-is.md) |

## Reference

The keys in the dashboard:

| key | |
| --- | --- |
| `1` to `9`, `0` | Overview, Log, Journal, Facts, Views, Find, Scan, Graph, Claims, Replicas |
| `tab`, `shift+tab` | the next screen, the one before |
| `↑` `↓`, `j` `k` | select |
| `←` `→`, `h` `l` | the list, or what the selection holds, or a question's options and its answer |
| `PgUp` `PgDn` | scroll the output pane |
| `enter` | open the selection: a row's chain, a claim's trial, a view's rows; follow an answer's row; read a replica; change an option |
| `esc` | back up the chain, or from a question's options to its list |
| `a` | ask the screen's question again |
| `r` | where the selected stream or view is complete |
| `b` | on **Views**, what changed on the machine before each row of a history view |
| `/` | type a query: on **Facts**, what the rows' keys begin with; elsewhere, words for **Find** |
| `:`, `ctrl+p`, `ctrl+space` | every screen, and every verb of `magi` |
| `y` | copy the command the screen shows |
| `c` | cancel the running command |
| `ctrl+r` | read the store again now |
| `?` | every key, explained; `↑` `↓` scroll it |
| `q` | quit |

The selected row is marked `>` in its gutter as well as by its colour, so it shows on a terminal without colour. Colours follow what the terminal can draw: full colour where `COLORTERM` says `truecolor`, else 256 or 16 colours, and none with `NO_COLOR` set; `NERV_COLOR=truecolor|256|16|none` chooses.

The commands for reading:

| command | |
| --- | --- |
| `magi status` | the store, and every stream with what it holds |
| `magi tail STREAM [-n N] [-f]` | a history stream's last records, and with `-f` the ones written after |
| `magi get STREAM KEY` | one key of a state stream or a view |
| `magi range STREAM [--from K] [--to K] [-n N]` | a state stream's keys, in order |
| `magi rebucket VIEW WIDTH` | a fold each's rows at a wider bucket, a whole multiple of its own |
| `magi region STREAM` | where a stream or a view is complete, per boot |
| `magi why VIEW KEY\|#SEQ`, `magi why STREAM #SEQ` | every record a view's row came from, or a record's causes, with its writer, time and version |
| `magi schema [TYPE]`, `magi schema --installed` | the types a store holds, or the ones packages installed |
| `magi journal …` | the machine's journal ([The journal](the-journal.md)) |

Every one takes `--json`, `--jsonl` and `--raw-time`. `magi --help` lists every command, `magi VERB --help` one in full, `magi --version` says which `magi` this is, and `tldr magi` lists the ones used most. With `doas`, each reads root's store instead of yours.
