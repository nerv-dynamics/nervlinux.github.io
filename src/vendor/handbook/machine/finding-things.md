# Finding things

Finding records in MAGI by what they say, by how near their meaning lies to a question, and by what they connect to: searching a history by its words, retrieving passages of your documents, and asking a source tree what calls a function and what it calls. Every answer is exact as of the moment it is asked, says why each record was found, and never returns a record that was redacted.

## Synopsis

After reading this chapter, you will know:

- how to search a history by its words, within the values of a field, from the dashboard and from a script;
- how to keep documents in the store without copying them, and retrieve passages of them by words and by vectors together;
- how searches use the GPU, and how to let them;
- how to read a source tree into your store, and ask it where a name is defined, what calls it, and what it calls;
- how to change the rules a tree is read by without disturbing the answers you are reading.

Before reading it, you should know:

- what a view is, and how to declare one: [Answers that stay current](answers-that-stay-current.md).

## Why it works this way

Search usually lives beside the data: an index another program builds from a copy, behind it by however long the copy takes, answering with scores that mean nothing outside the one search. A passage it finds may be from a file that has changed since, and a record you deleted may still be in it.

In MAGI a search is a view like any other. A text view, a vector view and a graph view are declared over a stream and answer from exactly what it holds at that moment: a text or vector view follows it when a question asks, and a graph view is kept current as the stream is written, so the first question after a load or a restart is answered about as quickly as any other. What was redacted from the stream is gone from every view over it. And instead of a score, each record found comes with why: its place in each ranking, the words of your question it holds and which it does not, and for a passage of a file, whether the file still holds it. A number from one search means nothing beside a number from another, so none is printed.

The same holds for code. A source tree read into the store is a set of facts, each the definition or the reference a grammar found, with the bytes it was read from. A question about the tree is answered from those facts, by rule, so the answer is what the code says and nothing is guessed.

## Searching a history by its words

A text view ranks a history's records by the words in their text fields, best first. yui declares one over its conversations, `yui/search`; a program of yours declares one with `--plan "text SOURCE FIELD[*WEIGHT],.. [keys FIELD,..]"`, where a weight counts a field's words more than once and `keys` names the fields a search may be narrowed by.

1. Press `7` for **Ask**. The text views of your store are listed on the left, with each one's plan.
2. Select one, press `/`, type your words and press `enter`.
3. The **output** pane shows the command the dashboard ran, and the best records.

From a script:

```
$ magi search yui/search "rollback slot" --where project=nerv-linux -n 5
```

Each record found is printed as a numbered entry: its sequence in the stream and its place in the ranking (`1. seq 48121: lexical 1`), then `words:`, each word of yours it holds with the fields it is in, and after `not found:` any it does not, then the record itself. `--where FIELD=VALUE` keeps only records with that value in a key field, `--not FIELD=VALUE` leaves them out, and `-n` says how many.

A text view's index follows its stream when a search first asks, so the first search after many records arrive takes longer than the ones after it.

## Finding passages of your documents

A document can be kept in the store without copying it. `magi blob` takes a file in:

```
$ magi blob rollback.md
7984e06be7748a1261732217420d8a23e9524342290d744c29b0f679237cd45a 63 copied rollback.md
```

The line is the file's hash, its length, and how it was taken in. On btrfs, as Nerv installs `/home`, it says `shared`: the store's copy shares the file's bytes and costs no space of its own. On another filesystem, such as the `tmpfs` this one was on, it says `copied`. A record then names a passage by its blob and where the passage lies in it, a field of kind `span`, and a text view over those records searches the passages' words.

A vector view finds the records whose vectors lie nearest one you give it, by cosine similarity, if a program gave each record a vector: `--plan "vectors SOURCE FIELD"`, the field a `vec<f32,N>` or `vec<f16,N>`. Nothing on the machine makes vectors yet; finding passages by their words needs no model.

`magi retrieve` asks a text view, a vector view or both, ranked together:

```
$ magi retrieve --text notes/search "rollback slot" --vector notes/near query.vec -n 5 \
    --current notes/files
```

The query vector is a file of numbers separated by spaces, or `-` for standard input. Each passage found says its place in each ranking (`lexical 2, vector 1`), the words it holds, and `source:` the file and lines it came from and whether the file still holds them. With `--current FILES`, a state stream that says which blob each file holds now, a passage of a file taken in again since is left out.

## Searching on the GPU

A search, or a scan of a stream's columns, that reads enough to be faster on the GPU runs there. It answers with the same records in the same order, or the same groups, to the bit. magid uses the GPU by default. The first time it starts on a machine, and again whenever the GPU, its driver or MAGI itself changes, it measures from what size the GPU is faster. It does this in the background, once the GPU and the processors are idle, and it takes about ten seconds, of which the GPU is busy for less than one. Until the measurement is in, everything runs on the processors, and nothing waits for it. The journal says when it measured, and what it found:

```
$ journalctl -u magid | grep GPU
magid: the GPU is measured, in 10.6 s: text from 25569 postings; ...; column scans from 524288 rows
```

It keeps the result in `/var/lib/magi/gpu-profile` and measures again only when what it measured on changes, never on a schedule. To measure by hand, seeing each size it tries:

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
55774 path="crates/magid/src/sys.rs" start=3159 rule="definition.function" name="block_stop" end=3464 line=95 scope="" blob=0xec11… lang="rust"
51449 path="crates/magid/src/bin/magid.rs" start=3407 rule="reference.call" name="block_stop" end=3431 line=76 scope="main" blob=0x9f1d… lang="rust"
```

Each line is one fact: the file and line, the bytes it was read from, the rule that found it, and in `scope` the function it is in. `block_stop,reference.call` asks for the calls alone. A name is matched as it is written, so two functions of one name in different modules are both answered. `blob` is the hash of the file when it was read, and `magi-code show PATH START END BLOB` prints those bytes and says whether the file still holds them.

On the dashboard, the same is **Facts** (`3`): select `code/magi/names`, press `/` and type the name, then `enter` on a fact to follow it to the file that held it and its bytes:

```tui magi
 MAGI  1 Overview  2 Log  3 Facts  4 Views  5 Claims  6 Peers  7 Ask                 uid 1000  store 355f4c98
╭─ views with rows ──────── 6 ─╮╭─ provenance ──────────────────────────────────────────────────── Esc back ─╮
│ code.a/nerv-wip/names        ││ row of code.a/nerv-linux/names                                             │
│ code.a/nerv-wip/uncovered    ││ record in code.a/nerv-linux/facts                                          │
│ claim/unverified             ││   path="src/cage/src/cmdline.rs" start=1272 rule="definition.function"     │
│ claim/pending                ││   name="base_cmdline" end=1377 line=22 scope=""                            │
│ code.a/nerv-linux/names      ││   blob=0x7a34cac21365268eac85a4f66ecea7fcbfd84f34a06d5a11f7ecb8a63d27f5dd  │
│ code.a/nerv-linux/uncovered  ││   projector=0xb29c806d1046f194f2e427265700782bd923f5dd0c1974e494775cd484d6 │
│                              ││   2b9b lang="rust"                                                         │
│                              ││ taken in by code.a/nerv-linux/files                                        │
│                              ││   path="src/cage/src/cmdline.rs"                                           │
│                              ││   blob=0x7a34cac21365268eac85a4f66ecea7fcbfd84f34a06d5a11f7ecb8a63d27f5dd  │
│                              ││   size=13906 lang="rust" state="indexed"                                   │
│                              ││   projector=0xb29c806d1046f194f2e427265700782bd923f5dd0c1974e494775cd484d6 │
│                              ││   2b9b facts=128                                                           │
│                              ││   digest=0xc643166463166015fd2d22a9e93196d18e750c4869ab66a4f62d363bfadd8ae │
│                              ││   e                                                                        │
│                              ││   holds the blob this record was read from                                 │
│                              ││ bytes                                                                      │
│                              ││   src/cage/src/cmdline.rs [1272, 1377) of blob 7a34cac21365268e            │
│                              ││   Enter: magi-code show, if the file still holds them                      │
│                              ││                                                                            │
│                              ││                                                                            │
│                              ││                                                                            │
╰──────────────────────────────╯╰────────────────────────────────────────────────────────────────────────────╯
╭─ output ───────────────────────────────────────────────────────────────────────────────────────────────────╮
│ $ magi-code show src/cage/src/cmdline.rs 1272 1377 7a34cac21365268eac85a4f66ecea7fcbfd84f34a06d5a11f7ecb.. │
│ src/cage/src/cmdline.rs:22: bytes 1272..1377 of blob 7a34cac21365268eac85a4f66ecea7fcbfd84f34a06d5a11f7e.. │
│ pub fn base_cmdline() -> String {                                                                          │
│     base_cmdline_from(&read_opt("/proc/cmdline").unwrap_or_default())                                      │
│ }                                                                                                          │
│ - done in 0s                                                                                               │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
 1-7 screen  ↑↓ select  Enter open  Esc back  r region  / query  ? help  q quit
```

What calls a function, and what it calls, is a graph: `code/NAME/calls` holds the tree's calls as edges, from each function to what it calls, and `magi reach` follows them to any depth.

```
$ magi reach code/magi/calls block_stop --in --depth 2
block_stop: 2 reached, in 1 of 1 graph
    0  code/magi/calls           block_stop
    1  code/magi/calls           main
```

Each line is how many calls away a function is, the graph it is in, and its name. `--in` follows calls backwards, to what calls the seed; without it, forwards, to what the seed calls; `--both` both ways. Several seeds are asked at once by naming them all. `--depth N` stops after N calls.

Two trees are two graphs, and one rule joins them, so calls are followed across both. Reading a tree again by new rules beside the live copy, withdrawing a file, and joining trees are all in [magi-code](../reference/magi-code.md).

## Reference

| command | |
| --- | --- |
| `magi search VIEW WORDS [-n N] [--where F=V] [--not F=V]` | a text view's best records for the words |
| `magi retrieve [--text VIEW WORDS] [--vector VIEW FILE] [-n N] [--where F=V] [--current FILES]` | a text view, a vector view or both, ranked together |
| `magi blob FILE...` | take files in, for records to name passages of |
| `magi reach VIEW[,VIEW..] SEED... [--in \| --both] [--depth N] [--same VIEW]` | what each seed reaches along graph views |
| `magi same NS rule NAME A B BY`, `ask`, `yes`, `no` | join two trees' names, and answer what a rule could not settle |
| `magi-code index [DIR] [--name NAME] [--rules DIR]` | read a source tree into your store |
| `magi-code show PATH START END BLOB` | the bytes a fact was read from, if the file still holds them |
| `doas /usr/libexec/magid profile` | measure by hand where the GPU is faster (magid measures it itself) |

`magi --help` and `magi-code` with no arguments list every flag.
