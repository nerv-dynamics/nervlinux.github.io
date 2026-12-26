# Answers that stay current

A question you ask MAGI once and then read for as long as you like: which jobs are due, which units failed in each of the last three boots, how many times each one failed in every five seconds. It is a view, kept current by magid in the same batch as the records it reads, so its answer is never behind them and costs what the answer is, not what the history is. Every answer also says where it is complete, and a unit can start the moment an answer holds a row.

## Synopsis

After reading this chapter, you will know:

- what a view is, and the questions a view can be;
- how to declare one, read its rows, and follow a row back to the record it stands for;
- how to read where an answer is complete, and what a hole means;
- how to start a systemd unit when an answer holds a row, with nothing polling;
- how to ask a history a question once, grouped, ranked and joined, with no view.

Before reading it, you should know:

- how to declare a stream and write it: [Keeping a program's record](keeping-a-record.md).

## Why it works this way

A program that wants to know something about its history usually asks again: reads the log, filters it, counts it, and does it every time the answer is wanted, or every second in case it changed. The cost grows with the history, and between two asks the answer is stale.

A view turns that around. You declare the question once. From then on, every batch that changes a record the question reads changes the answer in the same batch, by exactly the difference that record makes: a job set to `due` adds one row, set to `done` takes it away. No batch is answered before the views it touches have moved, so a reader never sees a record without its consequences, and a program watching the view is told as the batch is kept. A question costs a write what that write changes, and reading the answer costs the answer's size.

The second half is what an answer leaves out. A list of failed units is only worth something if you know it is the whole list. MAGI keeps, for every stream and every view, where it is complete, where it is not known yet, and where records are missing and always will be, and every answer carries it. The journal, for one, knows from journald's own numbering exactly which entries it holds, so "these units failed in the last boot" comes with whether that is every one.

## The questions a view can be

Over a state stream, whose keys hold current values:

| plan | the view holds |
| --- | --- |
| `index S FIELD,..` | S's keys ordered by those fields, so a value finds its records |
| `filter S COND [and\|or COND].. [keep FIELD,..]` | the keys of the records COND holds for. A COND is `FIELD OP VALUE` with `==`, `!=`, `<`, `<=`, `>`, `>=`, or `has FIELD`, or `not COND` |
| `project S FIELD,..` | each record with only those fields |
| `join L FIELD R [keep FIELD,..] [with FIELD,..]` | each record of L with the record of R its FIELD names, if there is one |

Over a history stream, whose records arrive in order, every row keyed by its time:

| plan | the view holds |
| --- | --- |
| `hfilter S KEEP [where COND..]` | the records COND holds for, with the fields KEEP names |
| `hband L R L=R,.. WITHIN LKEEP RKEEP` | each record of L with every record of R that matches it within a span of time, such as a failure and the restart that followed it |
| `hanti L R L=R,.. WITHIN KEEP` | each record of L that no record of R matched within the span: a failure that nothing restarted within 100 ms |
| `hcount S BY PER [where COND..]` | how many records there were for each value of the BY fields, in each window of PER |

A count's window is known only once it is over, so while one is still open the count holds its running figure instead: how many records of the window have arrived so far, with `open=true`. The figure is exact for what has arrived, and changes as each batch adds to it. When the window is decided, the same row becomes the window's count, without `open`; if the window turns out to have a hole, the figure is taken away. A program watching a count therefore sees a new record within about a millisecond, not when its window ends. A view over a count is only ever given decided counts.

`WITHIN` and `PER` are durations, `500ms`, `5s`, `2m`. A view may read another view, so a count of the failures a filter keeps is one view over the other. A text view, a vector view, a graph view and a fixpoint kept over a graph are views too, which [Finding things](finding-things.md) covers.

## Declaring a view

A view is declared as any stream is, with `--kind view` and its question as `--plan`:

```
$ magi declare jobs/due --kind view --schema bytes \
    --plan "filter jobs/tasks state == due" \
    --trust native --signing unsigned --retention 1M \
    --consumer jobs --idempotency none --durability group --witness engine
declared jobs/due as stream 2, written by magi (uid 1000)
```

Fields are named as the source's type names them. A view declared over a stream that already holds records is filled from them in the batch that declares it, so it is current from the moment the command returns. When it worked, it is on the dashboard's **Views** screen with its plan.

## Reading an answer

1. Press `4` for **Facts**. Every view that holds rows is listed on the left.
2. Select a view. Its rows fill the right, each as the record it stands for.
3. Press `/` and type what the rows' keys begin with, to narrow them.

```tui magi-facts
 MAGI  1 Overview  2 Log  3 Journal  4 Facts  5 Views  6 Search  7 Scan  8 Graph  9 Claims  0 Replicas
╭─ views with rows ──────── 4 ─╮╭─ jobs/due ────────────────────────────────────────────────────────────────── 2 rows ─╮
│ jobs/due                     ││ 1 name="backup" state="due" owner="ops"                                              │
│ jobs/by-owner                ││ 3 name="reindex" state="due" owner="build"                                           │
│ code.a/cage/names            ││                                                                                      │
│ code.a/cage/uncovered        ││                                                                                      │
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
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ each action runs the magi command; its output is shown here                                                          │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · ctrl+space every verb · ? help · q quit
```

Each row is the record as it is now. Set the backup to `running` from another terminal, press `ctrl+r` to read the store again, and its row is gone.

From a script:

```
$ magi facts jobs/due
1 name="backup" state="due" owner="ops"
3 name="reindex" state="due" owner="build"
$ magi facts jobs/by-owner build
3 name="reindex" state="due" owner="build"
```

`magi facts VIEW KEY` gives only the rows whose key begins with KEY: for an index, the value you are looking up.

### An answer over boots

A history view's rows are keyed by time, so `magi facts` asks it boot by boot: the rows of each of the last three boots, or `--boots N`, each boot with where its rows are complete.

```
$ doas magi facts journal/failed-units
$ doas magi facts journal/failed-units --boots 10
```

A boot marked complete had no other failures. A boot with a hole says between which times it cannot say, and a row is never shown as missing when it is only unknown.

### Following a row to its record

On **Facts**, press `→` to move into the rows, select one, and press `enter`. The pane shows the chain behind it: the view's row, the record in its source, and, for a record that names a file, the record that took the file in and the bytes it was read from. `esc` goes back up. Every row of every view can be followed this way: nothing in an answer is without the record that made it.

## Where an answer is complete

Every stream and every view knows, for every span of time, one of three things:

| | |
| --- | --- |
| complete | it holds every record there is |
| pending | not known yet: nothing has said whether every record is there |
| hole | records are missing, and always will be |

A view's region follows its sources: a filter is complete where its source is, a band where both sides are within its span, a count over a window where its source covers the whole window. Intersecting a complete span with a hole gives a hole; with pending, pending.

1. Press `5` for **Views**, and select a view. The pane shows its plan and where it is complete.
2. Press `r` to ask again; the **output** pane shows the command and its answer.

```tui magi-views
 MAGI  1 Overview  2 Log  3 Journal  4 Facts  5 Views  6 Search  7 Scan  8 Graph  9 Claims  0 Replicas
╭─ views ──────────────────── 8 ─╮╭─ jobs/due ───────────────────────────── Enter: magi facts | r: region | b: before ─╮
│ jobs/due                       ││ holds     rows                                                                     │
│ jobs/by-owner                  ││ plan                                                                               │
│ jobs/graph                     ││   filter jobs/tasks state == due                                                   │
│ jobs/failed                    ││ complete over                                                                      │
│ code.a/cage/names              ││   0de49761  0..373041480578200  hole                                               │
│ code.a/cage/uncovered          ││   0de49761  373041480578200..end  pending                                          │
│ code.a/cage/calls              ││                                                                                    │
│ docs/words                     ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
╰────────────────────────────────╯╰────────────────────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ $ magi region jobs/due                                                                                               │
│ 0de497612521413dae4be744b602c135  0..373041480578200  hole                                                           │
│ 0de497612521413dae4be744b602c135  373041480578200..end  pending                                                      │
│ - done in 0s                                                                                                         │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · ctrl+space every verb · ? help · q quit
```

Each line is a boot, a span of nanoseconds into it, and what is known there. Here the jobs were declared ten thousand seconds into the boot, so the time before is a hole: no record from then can ever be in the view.

From a script: `magi region STREAM`.

> **Note.** Who says a stream is complete depends on how it was declared. A stream declared `--witness source` is complete only where its writer marks it so from its source's own numbering, which is how the journal knows a gap from a quiet hour. [The journal](the-journal.md) shows it at work.

## Starting a unit when something becomes true

systemd starts a unit when a socket is connected to, a path appears, a device is plugged in or a time comes. MAGI adds what a store knows: a view that holds a row is a file, and a path unit starts a unit on it. The unit says which fact it starts on; nothing that writes the store can name a unit, and nothing polls.

- **While a view holds at least one row,** `/run/magi/views/STORE/VIEW` exists, with each `/` in the view's name written `:`. `STORE` is your uid, or `system` for root's store. A count's running figure is a row, so a count's file appears with the first record of a window.
- **It appears once the change is kept:** a batch written `group` or `sync` once it is on the disk, a `lazy` one once it is visible, and before the program that wrote it is answered. It goes when the view is empty again.
- **Your directory is yours.** Only you and root can read it, and only magid writes it.
- **From boot.** magid opens every store as the machine starts, so a fact that was true before a reboot starts its unit again.

A user unit that runs a job whenever one is due:

```ini
# ~/.config/systemd/user/jobs-due.path
[Path]
PathExists=/run/magi/views/%U/jobs:due
Unit=jobs-run.service

[Install]
WantedBy=default.target
```

1. Write `jobs-run.service` to do the job, and to set it done when it finishes, with `magi put jobs/tasks name=backup state=done owner=ops`. A unit is started again while the fact holds, so the job retires it.
2. Run `systemctl --user enable --now jobs-due.path`.
3. Set a job due: `magi put jobs/tasks name=backup state=due owner=ops`.

`systemctl --user status jobs-run.service` shows it started, and once it has set the job done, `ls /run/magi/views/$(id -u)/` no longer lists `jobs:due`. A system unit starts on root's store the same way, from `/run/magi/views/system/`.

## A program told when an answer changes

A program of yours does not poll a view either. It watches it through magid's client: it is sent every row the view holds, then each row that came, changed or went, as the batch that moved it is kept, in the order the batches were kept. A view of any size can be watched; the rows it starts with are exactly the view as it stood when the watch began, and every change after them is sent once. The dashboard, the path units above, and yui's conversations all follow their answers this way.

## A question asked once

A view is for a question you will ask again. A question you ask once of a history needs no view: `magi scan` reads a typed history stream a field at a time and answers it there, counting the records of each group of values, summing a field, or taking its least and its most.

1. Press `7` for **Scan**, and select a history stream on the left.
2. Press `→` for its options. Select **by**, press `enter`, type the fields to group by, and press `enter` again. The answer comes below, and every option you change asks again.
3. To rank the groups, set **order** to `top` (greatest first) or `bottom`, with **groups** saying how many and **ranked by** which aggregate.
4. To group by what another stream says about a record, such as the rack each host is in, set **join** to that stream and the two fields that must be equal: `jobs/hosts host=host`. Its fields are then named `dim.FIELD`.

```tui magi-scan
 MAGI  1 Overview  2 Log  3 Journal  4 Facts  5 Views  6 Search  7 Scan  8 Graph  9 Claims  0 Replicas
╭─ typed histories ──────── 4 ─╮╭─ jobs/runs ────────────────────────────────────────────────────────────── magi scan ─╮
│ jobs/runs                    ││   by           dim.rack                                                              │
│ jobs/hosts                   ││ ▌ aggregates   count,sum:seconds,max:seconds                                         │
│ journal/entries              ││   where        -                                                                     │
│ docs/chunks                  ││   order        ‹ top ›                                                               │
│                              ││   groups       10                                                                    │
│                              ││   ranked by    count                                                                 │
│                              ││   join         jobs/hosts host=host                                                  │
│                              ││   --agg: count, sum:COL, min:COL, max:COL; comma-separated                           │
│                              ││                                                                                      │
│                              ││ $ ..k --agg count,sum:seconds,max:seconds --top 10 count --join jobs/hosts host=host │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ answer ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ $ magi scan jobs/runs --by dim.rack --agg count,sum:seconds,max:seconds --top 10 count --join jobs/hosts host=host   │
│ dim.rack  count  sum:seconds  max:seconds                                                                            │
│ rack-a        7         3266         1210                                                                            │
│ rack-b        3          557          402                                                                            │
│ 2 groups                                                                                                             │
│ - done in 0s                                                                                                         │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 ↑↓ option · Enter change · a ask · Esc the list · ? help
```

From a script, the line under the options:

```
$ magi scan jobs/runs --by dim.rack --agg count,sum:seconds,max:seconds --join jobs/hosts host=host
dim.rack  count  sum:seconds  max:seconds
rack-a        7         3266         1210
rack-b        3          557          402
2 groups
$ magi scan jobs/runs --by job --where 'status == failed'
job      count
backup       1
reindex      1
2 groups
```

A column is a field, `FIELD.KEY` for one key of a field that maps text to text (the journal's `trusted._SYSTEMD_UNIT`), or `dim.FIELD` for the joined stream's. An aggregate is `count`, `sum:FIELD` of an integer field, `min:FIELD` or `max:FIELD`. `--where` takes a condition in the words of a view's plan, and `FIELD begins TEXT` as well. `--top N AGG` keeps the N groups greatest by an aggregate, `--bottom N AGG` the least. A join is inner: a record with no partner is not counted, and the stream joined is meant to be small. A large scan runs on the GPU where the machine has one, with the same answer ([How fast MAGI is](how-fast-magi-is.md)).

## Reference

| command | |
| --- | --- |
| `magi declare NAME --kind view --plan PLAN …` | declare a view |
| `magi facts VIEW` | a state view's rows, each as the record it stands for |
| `magi facts VIEW KEY` | those whose key begins with KEY |
| `magi facts VIEW [--boots N]` | a history view's rows in each of the last N boots (three), each boot with where they are complete |
| `magi get VIEW KEY`, `magi range VIEW` | a view read by key, as a state stream is |
| `magi region STREAM` | where a stream or view is complete, per boot |
| `magi scan STREAM [--by COL,..] [--agg AGG,..] [--where COND] [--top N AGG\|--bottom N AGG] [--join DIM ON=KEY]` | a typed history's records grouped, counted, summed, or their least and most |

On the dashboard: **Facts** (`4`) reads a view, `/` narrows it, `enter` follows a row; **Views** (`5`) shows each plan, and `r` where it is complete; **Scan** (`7`) asks a question once. What a view keeps, and what a redaction does to it, is in [What MAGI promises](../reference/magi-contract.md).
