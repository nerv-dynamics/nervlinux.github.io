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

History kept as state, current with every batch:

| plan | the view holds |
| --- | --- |
| `fold S [BY[/WIDTH],..] [each F,..\|F..F] [keep F,..\|*] [where COND..] [del COND..] [merge F=M,..]` | for each value of BY, the state S's records leave: each kept field as the newest record has it; per merge, `F_sum`, `F_max`, `F_min` or `F_q` (`quantiles:E%`) beside it, while `union` and `append` combine `F` in place; and `count`, the records folded in. A record `del` holds for removes the key |
| `asof L FOLD ON LKEEP FKEEP` | each record of L with the state FOLD held for it at the record's time |

A fold is read like a state stream (`magi get`, `magi range`, a watch) and the state-stream views above read it as their source. A key field that is the time the thing held, as its type says (`when held`), may be bucketed: a rollup of plant tags per second is

```
magi declare plant/per-second --plan 'fold plant/frames tag,at/1s merge v=add,v=max,v=min,v=quantiles:1%'
```

keeping per tag and second `v_sum` (f64, in record order), `v_max`, `v_min`, `count`, and `v_q`, a quantile sketch answering within 1% that merges exactly into a day's or a month's; `v` itself is the newest value. `magi rebucket VIEW WIDTH` reads the rows of a fold each (below) at a wider width, a whole multiple of its own, without the frames: counts and extremes as a day's fold would keep them, the sketches merged exactly, and each sum the seconds' sums added in order, within their rounding of a day's. A redacted record is taken out of its key's state; one older than a fold's cap lets it hold takes the key with it, and the fold says it is incomplete there. Retention takes nothing from a fold: what a stream's retention drops stays in the state. A wide record, a frame of a thousand tags, is folded a field at a time with `each`: `fold plant/frames line,at/1s each t0..t999 merge value=add,value=max,value=min,value=quantiles:1%` keeps a row per line, second and tag, with `tag`, `value` and `value_sum`, `value_max`, `value_min`, `value_q`; by no field, `fold plant/frames each t0..t999` keeps each tag's newest value.

`WITHIN` and `PER` are durations, `500ms`, `5s`, `2m`. A view may read another view, so a count of the failures a filter keeps is one view over the other. A text view, a vector view, a graph view and a fixpoint kept over a graph are views too, which [Finding things](finding-things.md) covers.

## Declaring a view

A view is declared by its question, `--plan`; that it is a view follows from the plan:

```
$ magi declare jobs/due --plan "filter jobs/tasks state == due"
declared jobs/due as stream 6, written by magi (uid 1000)
  as: magi declare jobs/due --kind view --trust native --signing unsigned --retention 1G --idempotency none --durability group --schema bytes --witness engine --plan 'filter jobs/tasks state == due'
```

The second line is the whole declaration made, every column given or its default, as a line you could type again; the consumer is said only when you gave one.

`--dry-run` declares nothing, and says the declaration and, for an index, a filter or a projection, the rows the view would hold, worked out from its source as it is now:

```
$ magi declare jobs/due --plan "filter jobs/tasks state == due" --dry-run
magi declare jobs/due --kind view --trust native --signing unsigned --retention 1G --idempotency none --durability group --schema bytes --witness engine --plan 'filter jobs/tasks state == due'
would hold 2 rows, of the 3 records of jobs/tasks:
  name="backup" state="due" owner="a"
  name="gc" state="due" owner="a"
nothing declared: --dry-run only says
```

On the dashboard, `n` on **Views** opens the same declaration as a form: a name, a kind, and a view's plan or a stream's type. A view's rows show under the form as its plan is typed, and `a` declares it with the command line the form shows. A row that leaves a view fades out where it was on **Facts**.

A plan that names a field or a stream the store does not have is refused, with the name it probably meant.

Fields are named as the source's type names them. A view declared over a stream that already holds records is filled from them in the batch that declares it, so it is current from the moment the command returns. When it worked, it is on the dashboard's **Views** screen with its plan.

## Reading an answer

1. Press `4` for **Facts**. Every view that holds rows is listed on the left, with how many it holds, history views included.
2. Select a view. Its rows fill the right, each as the record it stands for.
3. Press `/` and type what the rows' keys begin with, to narrow them.

```tui magi-facts
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ views ───────────────── 11 ─╮╭─ jobs/due ────────────────────────────────────────────────────────────────── 2 rows ─╮
│ > jobs/due  2                ││ > v1 name="backup" state="due" owner="ops"                                           │
│   jobs/by-owner  5           ││   v3 name="reindex" state="due" owner="build"                                        │
│   jobs/failed  2             ││                                                                                      │
│   code.a/cage/names  15667   ││                                                                                      │
│   code.a/cage/uncovered  4   ││                                                                                      │
│   journal/failed-units  0    ││                                                                                      │
│   journal/selinux-denials  0 ││                                                                                      │
│   journal/crashes  0         ││                                                                                      │
│   journal/oom-kills  0       ││                                                                                      │
│   journal/logins  0          ││                                                                                      │
│   journal/doas  0            ││                                                                                      │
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

Each row is the record as it is now, and the screen follows the view: set the backup to `running` from another terminal, and within a second its row is gone; set another job due, and its row slides in.

From a script:

```
$ magi facts jobs/due
v1 name="backup" state="due" owner="ops"
v3 name="reindex" state="due" owner="build"
$ magi facts jobs/by-owner build
v3 name="reindex" state="due" owner="build"
```

`magi facts VIEW KEY` gives only the rows whose key begins with KEY: for an index, the value you are looking up. An empty answer says why: `jobs/due has no rows: jobs/tasks holds 5 keys, and none is one of filter jobs/tasks state == due`.

### An answer over boots

A history view's rows are keyed by time, so `magi facts` asks it boot by boot: the rows of each of the last three boots, or `--boots N`, each boot with where its rows are complete.

```
$ doas magi facts journal/failed-units
$ doas magi facts journal/failed-units --boots 10
```

A boot marked complete had no other failures. A boot with a hole says between which times it cannot say, and a row is never shown as missing when it is only unknown.

### Following a row to its record

On **Facts**, press `→` to move into the rows, select one, and press `enter`. The pane shows what `magi why` says of it: the view's row, and every record it came from, with the program that wrote it, when, and its version; for a record read from a file, the bytes it was read from, which a second `enter` shows. `esc` goes back up. Every row of every view can be followed this way: nothing in an answer is without the record that made it.

From a script, `magi why VIEW KEY` follows a row the whole way down: every record it was made of, through every view between, each with the program that wrote it, when, and its version. A history view's row is named by the record number `facts` shows (`#7`); a count's by its counted fields, which follows its newest window; any other's by its key:

```
$ magi why jobs/due backup
key name="backup" of jobs/tasks, written by magi (uid 1000), version 4
  name="backup" state="due" owner="ops"
$ magi why jobs/fails '#7'
record #7 of jobs/runs, written by magi (uid 1000) at 12-27 22:41:59.946, version 7
  name="job7" status="failed" host="h2"
```

A record of a history stream is followed the same way, by its number: `magi why STREAM #SEQ`. A record that says what caused it, in a pair of fields its type marks `is record STREAM_FIELD,SEQ_FIELD` (a stream of the same store and a record number in it), is followed to that record, and that one to its cause, as far as the record goes; each is shown as the cause of the one before. A record that names no cause is said to, and where its stream has a hole between the record before it and it, the hole is named: the cause may be in it, and nothing is made up.

```
$ magi why jobs/deploys '#12'
record #12 of jobs/deploys, written by deployer (uid 1000) at 12-27 23:02:11.304, version 12
  name="web" state="failed" cause_stream="jobs/builds" cause_seq=40
record #40 of jobs/builds, written by builder (uid 1000) at 12-27 22:58:40.017, version 40
  the cause of record #12 of jobs/deploys, which names it
  name="web" state="failed"
```

### When a source is retired

A view lives as long as something it reads lives. `magi retire jobs/tasks` retires, with it, every view that reads nothing else, and says so before it does; a view that also reads a stream still here keeps answering from it, with a hole where `jobs/tasks` was, and `status` names the retired source. A stream declared again under the retired name is another stream, which no view declared over the old one reads.

## Where an answer is complete

Every stream and every view knows, for every span of time, one of four things:

| | |
| --- | --- |
| complete | it holds every record there is: its writer held it open and vouched for the span |
| unwitnessed | no writer held it open: every record written is there, and nothing vouches that nothing else happened, which is all a command that writes and exits can offer |
| pending | not known yet: nothing has said whether every record is there |
| hole | records may be missing, and always will be: a writer lost track, a span was never sent, retention forgot it, or a record was redacted |

A view's region follows its sources: a filter is complete where its source is, a band where both sides are within its span, a count over a window where its source covers the whole window. Intersecting a complete span with a hole gives a hole; with pending, pending. A view is unwitnessed where its sources are, and a hole only where a source's hole reaches it, or where the view let go of rows it held.

1. Press `5` for **Views**, and select a view. The pane shows its plan, and under it a ribbon of the boot so far: each run as wide as its time, `=` complete, `-` unwitnessed, `~` pending and `!` a hole, coloured as the dashboard colours them, with a legend that names only what is there. A hole is said again in words, with when it was. **Log** and **Facts** draw the same ribbon under the stream or view they show.
2. Press `r` to ask again; the **output** pane shows the command and its answer.

```tui magi-views
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ views ─────────────────── 15 ─╮╭─ jobs/due ───────────────────────────────────── Enter facts · r region · b before ─╮
│ > jobs/due  2                  ││ holds     2 rows                                                                   │
│   jobs/by-owner  5             ││ plan                                                                               │
│   jobs/graph  3                ││   filter jobs/tasks state == due                                                   │
│   jobs/failed  2               ││ unwitnessed: no writer held the stream open then, as with one written only by      │
│   docs/words  925              ││ commands that come and go; every record written is here, and nothing vouches that  │
│   yui/lineage-graph  8         ││ nothing else happened                                                              │
│   code.a/cage/names  15667     ││                                                                                    │
│   code.a/cage/uncovered  4     ││                                                                                    │
│   code.a/cage/calls  8351      ││                                                                                    │
│   journal/failed-units  0      ││                                                                                    │
│   journal/selinux-denials  0   ││                                                                                    │
│   journal/crashes  0           ││                                                                                    │
│   journal/oom-kills  0         ││                                                                                    │
│   journal/logins  0            ││                                                                                    │
│   journal/doas  0              ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││                                                                                    │
│                                ││ ------------------------------------------------------~  - unwitnessed  ~ pending  │
╰────────────────────────────────╯╰────────────────────────────────────────────────────────────────────────────────────╯
╭─ output ─────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ $ magi region jobs/due                                                                                               │
│ boot 0de49761                                                                                                        │
│   boot .. 12-27 23:49:27.742  unwitnessed                                                                            │
│   12-27 23:49:27.742 .. now  pending                                                                                 │
│ unwitnessed: no writer held the stream open then, as with one written only by commands that come and go; every rec.. │
│ - done in 0s                                                                                                         │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · : Ctrl-p every verb · ? help · q quit
```

Each line is a boot, a span of it as the wall clock read it, and what is known there; `r` asks it again in the **output** pane.

From a script:

```
$ magi region jobs/due
boot 0de49761
  boot .. 12-27 21:58:19.959  hole
  12-27 21:58:19.959 .. now  pending
```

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
2. Press `→` for its options. Select **by**, press `enter`, type the fields to group by, and press `enter` again. The answer comes below as rows, and every option you change asks again.
3. To rank the groups, set **order** to `top` (greatest first) or `bottom`, with **groups** saying how many and **ranked by** which aggregate.
4. To group by what another stream says about a record, such as the rack each host is in, set **join** to that stream and the two fields that must be equal: `jobs/hosts host=host`. It may be a state stream, each key's record as it is now, which a lookup like a host's rack naturally is, or a small history stream. Its fields are then named `dim.FIELD`.

```tui magi-scan
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ typed histories ──────── 5 ─╮╭─ jobs/runs ────────────────────────────────────────────────────────────── magi scan ─╮
│ > jobs/runs                  ││   by           dim.rack                                                              │
│   jobs/hosts                 ││   aggregates   count,sum:seconds,max:seconds                                         │
│   docs/chunks                ││   where        -                                                                     │
│   yui/lineage                ││ ▌ order        ‹ top ›                                                               │
│   journal/entries            ││   groups       10                                                                    │
│                              ││   ranked by    count                                                                 │
│                              ││   join         jobs/hosts host=host                                                  │
│                              ││   every group in the order of its keys, or the first by an aggregate, greatest (top) │
│                              ││   or least (bottom)                                                                  │
│                              ││ $ ..k --agg count,sum:seconds,max:seconds --top 10 count --join jobs/hosts host=host │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ magi scan ───────────────────────────────────────────────────────────────────────────────────────────────── 2 rows ─╮
│   dim.rack     count        sum:seconds  max:seconds                                                                 │
│   rack-a       7            3671         1210                                                                        │
│   rack-b       3            557          282                                                                         │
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

A column is a field, `FIELD.KEY` for one key of a field that maps text to text (the journal's `trusted._SYSTEMD_UNIT`), or `dim.FIELD` for the joined stream's. An aggregate is `count`, `sum:FIELD` of an integer field, `min:FIELD`, `max:FIELD`, or `median:FIELD`: the lower median of the group's values, exactly, where a fold's quantiles answer within their stated error. `--where` takes a condition in the words of a view's plan, and `FIELD begins TEXT` as well. `--top N AGG` keeps the N groups greatest by an aggregate, `--bottom N AGG` the least. A join is inner: a record with no partner is not counted, and the stream joined is meant to be small. A large scan runs on the GPU where the machine has one, with the same answer ([How fast MAGI is](how-fast-magi-is.md)).

## Reference

| command | |
| --- | --- |
| `magi declare NAME --plan PLAN` | declare a view |
| `magi why VIEW KEY\|#SEQ`, `magi why STREAM #SEQ` | every record a view's row came from, or a record's causes, with its writer, time and version |
| `magi facts VIEW` | a state view's rows, each as the record it stands for |
| `magi facts VIEW KEY` | those whose key begins with KEY |
| `magi facts VIEW [--boots N]` | a history view's rows in each of the last N boots (three), each boot with where they are complete |
| `magi get VIEW KEY`, `magi range VIEW` | a view read by key, as a state stream is |
| `magi region STREAM` | where a stream or view is complete, per boot: complete, unwitnessed, pending or a hole |
| `magi retire STREAM` | retire a stream, and every view that reads nothing else |
| `magi scan STREAM [--by COL,..] [--agg AGG,..] [--where COND] [--top N AGG\|--bottom N AGG] [--join DIM ON=KEY]` | a typed history's records grouped, counted, summed, or their least and most |

Each takes `--json` and `--jsonl`. On the dashboard: **Facts** (`4`) reads a view, `/` narrows it, `enter` follows a row; **Views** (`5`) shows each plan, and `r` where it is complete; **Scan** (`7`) asks a question once. What a view keeps, and what a redaction does to it, is in [What MAGI promises](../reference/magi-contract.md).
