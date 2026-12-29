# Finding things

Finding records in MAGI by what they say, by how near their meaning lies to a question, and by what they connect to: searching a history by its words, retrieving passages of your documents, and asking a source tree what calls a function and what it calls. Every answer is exact as of the moment it is asked, says why each record was found, and never returns a record that was redacted.

## Synopsis

After reading this chapter, you will know:

- how to search a history by its words, within the values of a field, from the dashboard and from a script;
- how to keep documents in the store without copying them, and retrieve passages of them by words and by vectors together;
- how searches use the GPU, and how to let them;
- how to read a source tree into your store, and ask it where a name is defined, what calls it, and what it calls;
- how to ask a graph's whole shape: its separate parts, and its most connected vertices;
- how to ask how each vertex of a graph is reached: in the fewest steps, at the earliest moment, or along the most trusted path, and how to keep that answer current;
- how to follow what records are about, across the streams that name the same things;
- how to change the rules a tree is read by without disturbing the answers you are reading.

Before reading it, you should know:

- what a view is, and how to declare one: [Answers that stay current](answers-that-stay-current.md).

## Why it works this way

Search usually lives beside the data: an index another program builds from a copy, behind it by however long the copy takes, answering with scores that mean nothing outside the one search. A passage it finds may be from a file that has changed since, and a record you deleted may still be in it.

In MAGI a search is a view like any other. A text view, a vector view and a graph view are declared over a stream and answer from exactly what it holds at that moment: a text or vector view follows it when a question asks, and a graph view is kept current as the stream is written, so the first question after a load or a restart is answered about as quickly as any other. What was redacted from the stream is gone from every view over it. And instead of a score, each record found comes with why: its place in each ranking, the words of your question it holds and which it does not, and for a passage of a file, whether the file still holds it. A number from one search means nothing beside a number from another, so none is printed.

The same holds for code. A source tree read into the store is a set of facts, each the definition or the reference a grammar found, with the bytes it was read from. A question about the tree is answered from those facts, by rule, so the answer is what the code says and nothing is guessed.

## Searching a history by its words

A text view ranks a history's records by the words in their text fields, best first. yui declares one over its conversations, `yui/search`; a program of yours declares one with `--plan "text SOURCE FIELD[*WEIGHT],.. [keys FIELD,..]"`, where a weight counts a field's words more than once and `keys` names the fields a search may be narrowed by.

1. Press `6` for **Find**. The text views of your store are listed on the left.
2. Select one, press `/` and type your words. The search is asked as you type, once you pause, and the words are marked in each record found.
3. The answer below is the best records, one a row. Press `→` to move into them, and `enter` on one to open it in **Log**, at its place in its stream. Its options, **lines**, **where** and **not**, are changed as any option is: select it, press `enter`, type, and press `enter`; the search is asked again. The command it runs is the line under the options, and `y` copies it.

```tui magi-search
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ text views ───────────── 1 ─╮╭─ docs/words ───────────────────────────────────────────────────────────── magi find ─╮
│ > docs/words  925            ││ ▌ query       › rollback slot                                                        │
│                              ││   lines         10                                                                   │
│                              ││   where         -                                                                    │
│                              ││   not           -                                                                    │
│                              ││   vector view   -                                                                    │
│                              ││   vector file   -                                                                    │
│                              ││   current       -                                                                    │
│                              ││   the words to find                                                                  │
│                              ││                                                                                      │
│                              ││ $ magi find docs/words 'rollback slot' -n 10                                         │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ magi find ──────────────────────────────────────────────────────────────────────────── 10 rows · Enter follows one ─╮
│   rank   seq  words / vector    record                                                                               │
│      1   671  1 / -             path="handbook/machine/recovery.md" title="Recovery" body="Choosing a slot here bo.. │
│      2   571  2 / -             path="handbook/machine/lineage.md" title="Lineage" body="*A system as a generation.. │
│      3   664  3 / -             path="handbook/machine/recovery.md" title="Recovery" body="Rollback, the rescue sl.. │
│      4   919  4 / -             path="handbook/machine/yours-and-not-yours.md" title="Yours and not yours" body="S.. │
│      5   814  5 / -             path="handbook/machine/the-journal.md" title="The journal" body="Root's store and..  │
│      6   674  6 / -             path="handbook/machine/recovery.md" title="Recovery" body="The rescue slot is as o.. │
│      7   445  7 / -             path="handbook/machine/generations.md" title="Updates and generations" body="Neith.. │
│      8   875  8 / -             path="handbook/machine/what-the-machine-remembers.md" title="The machine's record".. │
│      9   670  9 / -             path="handbook/machine/recovery.md" title="Recovery" body="The machine boots its d.. │
│     10   673  10 / -            path="handbook/machine/recovery.md" title="Recovery" body="Choose it from the boot.. │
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
 Enter take it · Esc keep it as it was
```

From a script:

```
$ magi find docs/words "rollback slot" -n 2
2 found in docs/words for "rollback slot", best first
1. seq 656: 1st by words
   words: rollback in body; slot in body
   path="handbook/machine/recovery.md" title="Recovery" body="Choosing a slot here boots it this once. ..."
2. seq 556: 2nd by words
   words: rollback in body; slot in body
   path="handbook/machine/lineage.md" title="Lineage" body="*A system as a generation you can boot, ..."
$ magi find docs/words rollbak
nothing found in docs/words: no record of the 907 in docs/chunks holds any of rollbak
```

Each record found is printed as a numbered entry: its sequence in the stream and its place in the ranking (`1st by words`), then `words:`, each word of yours it holds with the fields it is in, and after `not found:` any it does not, then the record itself. Nothing found says how many records were looked at. `--where FIELD=VALUE` keeps only records with that value in a key field, `--not FIELD=VALUE` leaves them out, and `-n` says how many.

A text view's index is kept as its stream is written, beside the writer, and kept on disk, so the first search is as fast as the ones after it, after a restart too.

## Finding passages of your documents

A document can be kept in the store without copying it. `magi blob` takes a file in:

```
$ magi blob rollback.md
7984e06be7748a1261732217420d8a23e9524342290d744c29b0f679237cd45a 63 copied rollback.md
```

The line is the file's hash, its length, and how it was taken in. On btrfs, as Nerv installs `/home`, it says `shared`: the store's copy shares the file's bytes and costs no space of its own. On another filesystem, such as the `tmpfs` this one was on, it says `copied`. A record then names a passage by its blob and where the passage lies in it, a field of kind `span`, and a text view over those records searches the passages' words.

A vector view finds the records whose vectors lie nearest one you give it, by cosine similarity, if a program gave each record a vector: `--plan "vectors SOURCE FIELD"`, the field a `vec<f32,N>` or `vec<f16,N>`. Nothing on the machine makes vectors yet; finding passages by their words needs no model.

`magi find` asks a text view, a vector view or both, ranked together, and so does **Find** when its **vector view** or **current** is set; `magi find --vector VIEW FILE` asks a vector view alone:

```
$ magi find notes/search "rollback slot" --vector notes/near query.vec -n 5 \
    --current notes/files
```

The query vector is a file of numbers separated by spaces, or `-` for standard input. Each passage found says its place in each ranking (`2nd by words, 1st by vector`), the words it holds, and `source:` the file and lines it came from and whether the file still holds them. With `--current FILES`, a state stream that says which blob each file holds now, a passage of a file taken in again since is left out.

## Searching on the GPU

A search, a scan of a stream's columns (its groups, the first of them by an aggregate, a join to a small stream), or a question of a whole graph (its clusters, its most-connected vertices, everything a vertex reaches) that reads enough to be faster on the GPU runs there. It answers with the same records in the same order, or the same groups, to the bit. magid uses the GPU by default. The first time it starts on a machine, and again whenever the GPU, its driver or MAGI itself changes, it measures from what size the GPU is faster. It does this in the background, once the GPU and the processors are idle, and it takes about ten seconds, of which the GPU is busy for less than one. Until the measurement is in, everything runs on the processors, and nothing waits for it. The journal says when it measured, and what it found:

```
$ journalctl -u magid | grep GPU
magid: the GPU is measured, in 10.6 s: text from 25569 postings; ...; column scans from 524288 rows; tables from 65536 rows; graphs: reach from 100672 edges, components from 198310, degree from 198310
```

It keeps the result in `/var/lib/magi/gpu-profile` and measures again only when what it measured on changes, never on a schedule. The GPU's code, compiled for your GPU and driver, is kept beside it in `/var/lib/magi/gpu-profile-kernels`, so a magid started again does not compile it again. What a store held on the GPU when it closed is copied back as the store opens, so the first question after a restart does not wait for it. To measure by hand, seeing each size it tries:

```
$ doas /usr/libexec/magid profile
```

The GPU is reached through axon, like any other program's ([The GPU](compute-fabric.md)), so it shows there as magid's while a search runs. [How fast MAGI is](how-fast-magi-is.md) says what it buys.

## Reading a source tree into your store

`magi-code` reads a source tree into your store: every function, type and module it defines, every call and import, and the function each one is in. It reads Rust and shell scripts by tree-sitter grammars and rule files.

```
$ cd ~/src/magi
$ magi-code index
292 files in 0.6s: 271 read (271 indexed, 0 partial, 0 failed), 0 unchanged, 21 not parsed, 0 gone
62886 facts written, 0 retracted, in code.a/magi/facts: 62886 facts there
readers see it as code/magi/
not parsed, no grammar: 8 toml, 4 captures, 3 facts, 3 ptx, 2 scm, 1 lock
```

The tree is named for its directory, here `magi`, unless `--name` says otherwise. A tree in git is read as `git ls-files` lists it. Run `magi-code index` again after a change: it reads only the files that changed, and a file's facts follow it, so an edited or deleted file leaves nothing stale behind. `magi facts code/magi/uncovered` lists every file whose facts are not all in, and why: a language with no grammar, a syntax error the parse recovered from, or a file the parser could not read.

## Asking a tree where, what calls it, and what it calls

Where a name is defined and used:

```
$ magi facts code/magi/names block_stop
v55774 path="crates/magid/src/sys.rs" start=3159 rule="definition.function" name="block_stop" end=3464 line=95 scope="" blob=0xec11… lang="rust"
v51449 path="crates/magid/src/bin/magid.rs" start=3407 rule="reference.call" name="block_stop" end=3431 line=76 scope="main" blob=0x9f1d… lang="rust"
```

Each line is one fact: the file and line, the bytes it was read from, the rule that found it, and in `scope` the function it is in. `block_stop,reference.call` asks for the calls alone. A name is matched as it is written, so two functions of one name in different modules are both answered. `blob` is the hash of the file when it was read, and `magi-code show PATH START END BLOB` prints those bytes and says whether the file still holds them.

On the dashboard, the same is **Facts** (`4`): select a tree's `names`, press `/` and type the name, then `enter` on a fact to follow it to the file that held it and its bytes, and `enter` again for the bytes themselves:

```tui magi
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ views ───────────────── 11 ─╮╭─ why ───────────────────────────────────────────────────────────────────── Esc back ─╮
│   jobs/due  2                ││ row of code.a/cage/names                                                             │
│   jobs/by-owner  5           ││   v6258 path="src/cmdline.rs" start=1272 rule="definition.function"                  │
│   jobs/failed  2             ││   name="base_cmdline" end=1377 line=22 scope=""                                      │
│ > code.a/cage/names  15667   ││   blob=0xaa35eca0393bf29addfc6c2723fc6215f87905f56a7280d1498827a8b1c6e8f6            │
│   code.a/cage/uncovered  4   ││   projector=0xb29c806d1046f194f2e427265700782bd923f5dd0c1974e494775cd484d62b9b       │
│   journal/failed-units  0    ││   lang="rust"                                                                        │
│   journal/selinux-denials  0 ││ key path="src/cmdline.rs" start=1272 rule="definition.function" name="base_cmdline"  │
│   journal/crashes  0         ││ of code.a/cage/facts, written by magi-code (uid 1000), version 6258                  │
│   journal/oom-kills  0       ││   path="src/cmdline.rs" start=1272 rule="definition.function" name="base_cmdline"    │
│   journal/logins  0          ││ end=1377 line=22 scope=""                                                            │
│   journal/doas  0            ││ blob=0xaa35eca0393bf29addfc6c2723fc6215f87905f56a7280d1498827a8b1c6e8f6              │
│                              ││ projector=0xb29c806d1046f194f2e427265700782bd923f5dd0c1974e494775cd484d62b9b         │
│                              ││ lang="rust"                                                                          │
│                              ││ bytes                                                                                │
│                              ││   src/cmdline.rs [1272, 1377) of blob aa35eca0393bf29a                               │
│                              ││   Enter: magi-code show, if the file still holds them                                │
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
│ $ magi-code show src/cmdline.rs 1272 1377 aa35eca0393bf29addfc6c2723fc6215f87905f56a7280d1498827a8b1c6e8f6           │
│ src/cmdline.rs:22: bytes 1272..1377 of blob aa35eca0393bf29addfc6c2723fc6215f87905f56a7280d1498827a8b1c6e8f6, veri.. │
│ pub fn base_cmdline() -> String {                                                                                    │
│     base_cmdline_from(&read_opt("/proc/cmdline").unwrap_or_default())                                                │
│ }                                                                                                                    │
│ - done in 0s                                                                                                         │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · : Ctrl-p every verb · ? help · q quit
```

What calls a function, and what it calls, is a graph: `code/NAME/calls` holds the tree's calls as edges, from each function to what it calls, and `magi graph reach` follows them to any depth.

```
$ magi graph reach code/cage/calls base_cmdline --in --depth 2
base_cmdline: 6 reached, in 1 of 1 graph
  hops  graph            vertex
     0  code/cage/calls  base_cmdline
     1  code/cage/calls  cmd_seal
     2  code/cage/calls  cmd_rescue
     2  code/cage/calls  cmd_try
     2  code/cage/calls  cmd_update
     2  code/cage/calls  main
```

Each line is how many calls away a function is, the graph it is in, and its name. A seed the graph has no edge for is refused, with the vertex it probably meant. `--in` follows calls backwards, to what calls the seed; without it, forwards, to what the seed calls; `--both` both ways. Several seeds are asked at once by naming them all. `--depth N` stops after N calls.

On the dashboard, **Graph** (`8`) lists the graph views. Select one, press `→`, and set **seeds** to the vertices to start from; **direction** and **depth** are `--in` or `--both` and `--depth`. Each vertex reached is a row of the answer, and `enter` on one asks the reach again from it.

A graph's whole shape is a question of its own. `magi graph components` says how many separate parts a graph falls into, following an edge whichever way it points, and the largest of them, each named by its first vertex in value order; `magi graph degree` names the vertices with the most edges, out, in (`--in`) or both:

```
$ magi graph components code/cage/calls -n 3
1259 vertices, 8351 edges, 4 components
the largest, each named by its first vertex in value order, 3:
vertices  first vertex
    1251  Artifact
       4  CONTROL
       2  LVFS_CA
$ magi graph degree code/cage/calls --in -n 3
1259 vertices, 8351 edges, 1032 with an edge in
the most edges, 3:
degree  vertex
   291  format
   204  map
   197  new
```

A vertex is in the graph while an edge names it, and an edge counts once however many records name it. On **Graph**, set **question** to `components` or `degree`:

```tui magi-graph
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ graph views ──────────── 3 ─╮╭─ code.a/cage/calls ────────────────────────────────────────────── magi graph degree ─╮
│   jobs/graph  3              ││   question    ‹ degree ›                                                             │
│   yui/lineage-graph  8       ││   seeds       -                                                                      │
│ > code.a/cage/calls  8351    ││   by          ‹ hops ›                                                               │
│                              ││   direction   ‹ in ›                                                                 │
│                              ││   depth       -                                                                      │
│                              ││   band        -                                                                      │
│                              ││   at least    -                                                                      │
│                              ││   as of       -                                                                      │
│                              ││   largest     8                                                                      │
│                              ││   with        -                                                                      │
│                              ││   same        -                                                                      │
│                              ││                                                                                      │
│                              ││                                                                                      │
│                              ││ $ magi graph degree code.a/cage/calls --in -n 8                                      │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ magi graph degree ───────────────────────────────────────────────────────────────────── 8 rows · Enter follows one ─╮
│     degree  vertex                                                                                                   │
│ >      291  format                                                                                                   │
│        204  map                                                                                                      │
│        197  new                                                                                                      │
│        173  join                                                                                                     │
│        169  Ok                                                                                                       │
│        161  Some                                                                                                     │
│        153  iter                                                                                                     │
│        153  to_string                                                                                                │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · : Ctrl-p every verb · ? help · q quit
```

Two trees are two graphs, and one rule joins them, so calls are followed across both. Reading a tree again by new rules beside the live copy, withdrawing a file, and joining trees are all in [magi-code](../reference/magi-code.md).

## Asking how each vertex is reached

A graph view's edges may carry a label: a number each record gives its edge, such as the moment it happened or how far what moved along it is trusted. yui records what could have influenced what as it works, in `yui/lineage`: one edge per record, from a turn to the turns that saw it, from a turn to the calls it made, from a call to its result, from a result to the files it wrote. Each edge is labelled with who said what moved along it: 3 for you, 2 for this machine, 1 for another agent, 0 for anything from outside, such as a fetched web page. Its graph view, `yui/lineage-graph`, is `edges yui/lineage from=from to=to label=trust`; a view of yours names its label the same way, `--plan "edges SOURCE from=FIELD to=FIELD label=FIELD"`, the field a number.

`magi graph paths` follows the edges from each seed as `magi graph reach` does, and gives each vertex it reaches the best path to it, by the measure `--by` chooses:

| `--by` | each vertex reached holds |
| --- | --- |
| `hops`, unless said | the fewest edges from the seed |
| `earliest` | the earliest the seed could have influenced it: the least label at the end of a path whose labels never go back in time. It follows edges forward only |
| `trust` | how and by whom its paths were said: how-said, `reported` (a program's own word), `parsed` (read from text) or `inferred` (a model's), and who-said, `operator`, `machine`, `peer` or `outside`. A path is as trusted as its least trusted edge in each, and a vertex holds the best of its paths', shown as `reported/machine`; two paths neither better than the other are both shown |

What could have influenced a file an agent wrote, and how and by whom the best paths from each of them to the file were said:

```
$ magi graph paths yui/lineage-graph file:/home/me/notes.md --in --by trust
file:/home/me/notes.md: 9 reached
  trust             vertex
  seed              file:/home/me/notes.md
  reported/machine  call:c/4/f1
  reported/machine  result:r/4/f1
  reported/machine  turn:1
  reported/peer     call:c/9/f2
  reported/peer     turn:3
  reported/outside  call:c/7/web
  reported/outside  result:r/7/web
  reported/outside  turn:2
```

`--in` follows the edges backwards, from the file to what led to it. Each vertex is listed best first, and the seed itself holds no value. The page fetched by `call:c/7/web`, and the turn that read its result, hold `reported/outside`: whatever they gave the file passed through something from outside; `turn:3`, another agent's, holds `reported/peer`. Every edge of yui's lineage is reported, yui's own word. `--at-least reported/machine` keeps only what a path at least that pair in both reaches: what you and this machine gave. `--band LO..HI` follows only the edges whose label lies between LO and HI, both included, for `earliest` and `hops`. `--depth N` stops after N edges. Over a history, `--as-of SEQ` asks the graph as it stood when the history held its records up to SEQ, the number `magi tail` prints first.

On **Graph**, set **question** to `paths`, **seeds** to the vertices to start from, and **by**, **direction**, **depth**, **band**, **at least** and **as of** to its options:

```tui magi-paths
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ graph views ──────────── 3 ─╮╭─ yui/lineage-graph ─────────────────────────────────────────────── magi graph paths ─╮
│   jobs/graph  3              ││   question    ‹ paths ›                                                              │
│ > yui/lineage-graph  8       ││   seeds       file:/home/me/notes.md                                                 │
│   code.a/cage/calls  8351    ││   by          ‹ trust ›                                                              │
│                              ││ ▌ direction   ‹ in ›                                                                 │
│                              ││   depth       -                                                                      │
│                              ││   band        -                                                                      │
│                              ││   at least    -                                                                      │
│                              ││   as of       -                                                                      │
│                              ││   largest     10                                                                     │
│                              ││   with        -                                                                      │
│                              ││   same        -                                                                      │
│                              ││   along the edges, against them, or both                                             │
│                              ││                                                                                      │
│                              ││ $ magi graph paths yui/lineage-graph file:/home/me/notes.md --by trust --in          │
╰──────────────────────────────╯╰──────────────────────────────────────────────────────────────────────────────────────╯
╭─ magi graph paths ────────────────────────────────────────────────────────────────────── 9 rows · Enter follows one ─╮
│   best        vertex                                                                                                 │
│   seed        file:/home/me/notes.md                                                                                 │
│   2           call:c/4/f1                                                                                            │
│   2           result:r/4/f1                                                                                          │
│   2           turn:1                                                                                                 │
│   1           call:c/9/f2                                                                                            │
│   1           turn:3                                                                                                 │
│   0           call:c/7/web                                                                                           │
│   0           result:r/7/web                                                                                         │
│   0           turn:2                                                                                                 │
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

A fixpoint asked often, or followed as it changes, is declared as a view and kept current as its graph is written, each new or withdrawn edge changing only the rows it moves. Its plan is `fixpoint GRAPH value=VALUE [dir=in|both] [depth=K] [band=LO..HI] seeds=A,B,..`, with `\,` for a comma in a seed:

```
$ magi declare notes/sources \
    --plan "fixpoint yui/lineage-graph value=trust dir=in seeds=file:/home/me/notes.md"
declared notes/sources as stream 29, written by magi (uid 1000)
  as: magi declare notes/sources --kind view ... --plan 'fixpoint yui/lineage-graph value=trust dir=in seeds=file:/home/me/notes.md'
$ magi facts notes/sources
seed="file:/home/me/notes.md" vertex="call:c/4/f1" trust=2
seed="file:/home/me/notes.md" vertex="call:c/7/web" trust=0
seed="file:/home/me/notes.md" vertex="call:c/9/f2" trust=1
seed="file:/home/me/notes.md" vertex="file:/home/me/notes.md"
seed="file:/home/me/notes.md" vertex="result:r/4/f1" trust=2
seed="file:/home/me/notes.md" vertex="result:r/7/web" trust=0
seed="file:/home/me/notes.md" vertex="turn:1" trust=2
seed="file:/home/me/notes.md" vertex="turn:2" trust=0
seed="file:/home/me/notes.md" vertex="turn:3" trust=1
```

Each row is the batch that last moved it, a seed, a vertex the seed reaches, and its value, in the order of the seeds and then of the vertices. `magi facts VIEW SEED` reads one seed's rows and `magi get VIEW SEED,VERTEX` one row. A kept `earliest` or `trust` takes no depth. On the dashboard, **Facts** shows its rows, and a program of yours watches it as it watches any view, told each row that comes or goes as the batch that moved it is kept ([Answers that stay current](answers-that-stay-current.md)).

## Following what records are about

A type can say what its records are about: a file, a package version, the record that caused it. A graph view of `roles SOURCE` follows from that, with no edge declared: each record, `record:STREAM,SEQ` (a state key is `entry:STREAM,0xKEY`), has an edge to each thing it names, named as its owner names it: `file:/usr/bin/x`, `package:x,1-1,aarch64`. A `\` or `,` in a name is escaped by a `\`.

Two such graphs meet at a name both hold, so `magi graph reach` over them follows a crash into a package's file list:

```
$ magi declare t/crash-graph --kind view --plan "roles t/crashes"
$ magi declare t/ships-graph --kind view --plan "roles t/ships"
$ magi graph reach t/crash-graph,t/ships-graph record:t/crashes,1 --both
record:t/crashes,1: 5 reached, in 2 of 2 graphs
  hops  graph          vertex
     0  t/crash-graph  record:t/crashes,1
     1  t/crash-graph  file:/usr/bin/x
     1  t/ships-graph  file:/usr/bin/x
     2  t/ships-graph  record:t/ships,1
     3  t/ships-graph  package:x,1-1,aarch64
```

The journal names the program a crash dumped core for and the unit that logged it, so `roles journal/entries` reaches from a crash's entry to its program and to every other crash of it. An entry redacted takes its edges with it.

## Reference

| command | |
| --- | --- |
| `magi find VIEW WORDS [-n N] [--where F=V] [--not F=V]` | a text view's best records for the words |
| `magi find VIEW WORDS --vector VIEW FILE [--current FILES]`, `magi find --vector VIEW FILE` | a text view and a vector view ranked together, or a vector view alone |
| `magi blob FILE...` | take files in, for records to name passages of |
| `magi graph reach VIEW[,VIEW..] SEED... [--in \| --both] [--depth N] [--same VIEW]` | what each seed reaches along graph views |
| `magi graph paths VIEW SEED... [--by hops\|earliest\|trust] [--in \| --both] [--depth N] [--band LO..HI] [--at-least HOW/WHO] [--as-of SEQ]` | the best path from each seed to every vertex it reaches |
| `magi graph components VIEW [-n N]` | how many separate parts a graph falls into, and the largest |
| `magi graph degree VIEW [--in \| --both] [-n N]` | the vertices with the most edges |
| `magi graph same NS rule NAME A B BY`, `ask`, `yes`, `no` | join two trees' names, and answer what a rule could not settle |
| `magi-code index [DIR] [--name NAME] [--rules DIR]` | read a source tree into your store |
| `magi-code show PATH START END BLOB` | the bytes a fact was read from, if the file still holds them |
| `doas /usr/libexec/magid profile` | measure by hand where the GPU is faster (magid measures it itself) |

Each `magi` verb here takes `--json` and `--jsonl`. `magi graph --help` lists the graph's questions, `magi --help` every verb, and `magi-code` with no arguments its flags.
