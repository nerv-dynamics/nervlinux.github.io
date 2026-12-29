# Keeping a program's record

How a program of yours, or a script, keeps its record in MAGI instead of a file of its own: declaring the shape of its records, declaring the streams it writes, writing them, and choosing how durable each write is before it is answered. What it gets for that is a record only it can write, kept whole across a crash, readable by any program you allow, and ready for questions that stay answered.

## Synopsis

After reading this chapter, you will know:

- how to declare a type, so a record's fields have names;
- how to declare a stream, and what each of its columns says;
- how to write a state stream and a history stream from a script;
- how to write a change only if nothing else changed the key first, and how to make a retried write harmless;
- how durable a write is when it is answered, and how to choose.

Before reading it, you should know:

- what a store, a stream and a view are: [The machine's record](what-the-machine-remembers.md).

## Why it works this way

A program that keeps its history in a file of its own has to solve the same problems every other program solved: writing atomically, surviving a crash halfway through, not growing forever, and letting someone else read it without corrupting it. Most solve some of them.

In MAGI a program says once what it keeps, and the store holds it to that. A stream is declared with every property that matters stated, and none assumed: who writes it, how large it may grow, how sure a write must be before it is answered, and whether a retried write is a second record or the same one. magid refuses a declaration that leaves one out, and refuses a write that does not fit its declaration, before anything is written.

The writer is the program, as the kernel names it, not a name the program claims. A stream declared by your backup program is written by your backup program and nothing else, so its record is evidence of what that program did. A stream declared from a script through `magi` is written through `magi`, by any script of yours: the right home for the record of a shell script, and the reason a long-lived program declares its own.

A write is a batch, and a batch is kept whole or not at all, across every stream it touches. There is no half-written record to clean up after a crash, and no log file to rotate: a stream's retention says how much it keeps.

## Declaring a type

A type gives a record's fields names and kinds. It is a file named `PROGRAM.TYPE.schema`, one field to a line: its number, its name and its kind, with `?` for a field a record may leave out. A state stream's type names its key.

```
$ cat magi.job.schema
# a job a script runs
key name
1 name text
2 state text
3 owner text
$ magi type magi.job.schema
magi.job is at version 1
```

A program's types are named under it: a script's, written through `magi`, are `magi.TYPE`. The kinds are `bool`, the integers `i8` to `i64` and `u8` to `u64`, `f32`, `f64`, `text`, `bytes`, `time`, `blob` (a file taken into the store), `span` (a passage of one), `list<T>` and `map<K,V>`, and `vec<f32,N>` or `vec<f16,N>` for a vector.

To grow a type, add fields at the end and run `magi type` again: the type is at version 2, and records of version 1 still read. A field is never renamed or given another kind; a change that would do either is refused. `magi schema` lists every type a store holds, and `magi schema --installed` the ones packages installed.

## Declaring a stream

A stream is declared by its name, its kind and its type; every other column has a default, and the declaration made is said back whole, as a line you could type again:

```
$ magi declare jobs/tasks --kind state --schema magi.job
declared jobs/tasks as stream 1, written by magi (uid 1000)
  as: magi declare jobs/tasks --kind state --trust native --signing unsigned --retention 1G --idempotency none --durability group --schema magi.job --witness engine
```

| column | default | |
| --- | --- | --- |
| `--kind` | none: asked for on a terminal | `history`, `state` or `view` |
| `--schema` | `bytes` | a type, or `bytes` for records without fields |
| `--trust` | `native` | where the records come from: `native` (the program they describe wrote them), `upstream` (another program's own structured output), `parsed` (a reading of text), `inferred` (a model's proposal) |
| `--signing` | `unsigned` | `unsigned`: the chain proves order and integrity. `signed`: it also proves who wrote it ([Signing a stream](#signing-a-stream)) |
| `--retention` | `1G` | the most bytes it keeps, and for a history `:RECORDS` the most records. A history drops its oldest records to stay under it; a state stream refuses a change past it |
| `--consumer` | you | who reads it, in a word, for the person looking at the store |
| `--idempotency` | `none` | `none`, or `sequence` when the writer numbers its appends, so a retried one is recognised |
| `--durability` | `group` | the least a write is held to before it is answered: `lazy`, `group` or `sync` ([Choosing how durable a write is](#choosing-how-durable-a-write-is)) |
| `--witness` | `engine` | `engine`: the stream is complete wherever its writer held it open, and unwitnessed where none did. `source` is for an importer that marks completeness from its source's own numbering, as the journal does |
| `--readers` | none | a group whose members, from their own accounts, read the stream here; only this account reads it otherwise ([Reading another account's record](#reading-another-accounts-record)) |

`--like STREAM` takes another stream's kind and type. Every value that is wrong is said at once, each with what it may be. Run on a terminal without `--kind`, `magi declare NAME` asks for the kind and the type.

Declaring the same stream again, exactly, changes nothing, so a script can declare its streams every time it starts. Declaring it differently is refused, naming each column that differs: a stream's columns are fixed when it is declared, and to change one you retire the stream and declare it again. A view is declared by its `--plan` alone, which [Answers that stay current](answers-that-stay-current.md) covers.

When it worked, the stream is in `magi status`, and on the dashboard's **Overview**.

## Signing a stream

A stream's chain proves that its records are whole and in order. Declared `--signing signed`, it also proves that they were written here: magid makes the stream a key of its own, and signs the stream's latest record with it as the store goes along and whenever the store closes. Each signature is three signatures made together, by Ed25519, ML-DSA-87 and SLH-DSA, so forging one means breaking three unrelated kinds of mathematics at once.

```
$ magi declare jobs/runs --kind history --schema magi.run --signing signed
declared jobs/runs as stream 2, written by magi (uid 1000)
```

The key is kept beside the store, never in it, so a backup or any copy of the store carries the signatures and not the key, and a restore checks them against the key your machine holds ([Backing up to another machine](replicas.md#restoring-your-store)). A copy can be read and checked anywhere, and the stream can be continued only on the machine that holds its key: writing a signed stream elsewhere is refused, `its key is not on this machine`. Declaring the stream again with `--signing signed` keeps the key it has.

When it worked, `engram verify` on the store, or on any backup of it, checks every signature against the chain and names how far each signed stream is signed:

```
$ doas engram verify /var/lib/magi/stores/1000
ok: 2 streams, 300000 records (0 redacted), 1 segments, 0 history files
log: 16 batches to offset 10308878, commit dbea2506ddb8c4d5928c48424e5d19f00293ff1b7d49c688ddd6c48c187ce2d5
signed: 2 heads checked against the chain and their keys
  proof/signed: signed through record 150000
```

The records written since the last signature are covered by the chain until the next one.

## Writing a state stream

A state stream holds keys and their current values. With a type, `magi put` takes the record's fields:

```
$ magi put jobs/tasks name=backup state=due owner=ops
backup now at version 1
$ magi get jobs/tasks backup
v1 name="backup" state="due" owner="ops"
$ magi del jobs/tasks prune-cache
prune-cache now at version 7
```

The key comes from the type's `key` field. A stream with no type takes a key and a value, `magi put STREAM KEY VALUE`, or the value on standard input. `magi add STREAM KEY N` adds to a counter, and on a typed stream `magi add STREAM KEY FIELD=N` adds to one of the record's integer fields.

### Changing a key only if nothing else did

Two scripts that read a job, decide, and write it back can each undo the other. `--expect` makes the write conditional on the version you read:

```
$ magi put jobs/tasks name=backup state=running owner=ops --expect 1
backup now at version 6
$ magi put jobs/tasks name=backup state=running owner=ops --expect 1
magi: conflict: key name="backup" is at version 6, not at version 1
```

The second write is refused and changes nothing, and the script reads the key again. `--expect` works on `put`, `del` and `add`.

## Writing a history

A history keeps every record in the order it was written. `magi append` takes standard input as one record, or, with `--lines`, each line as a record:

```
$ printf 'backup: started\nbackup: 41 GiB to copy\n' | magi append jobs/log --lines
jobs/log 1..=2 (batch 11, durable)
$ magi tail jobs/log -n 2
1 12-27 21:05:31.115 backup: started
2 12-27 21:05:31.115 backup: 41 GiB to copy
```

The lines of one `append` are one batch: all of them are kept, or none.

A typed history takes a record's fields as words, or as JSON on standard input, one record a line with `--lines`, as `magi export` writes a record:

```
$ magi append jobs/runs job=backup host=eva-01 status=ok seconds=1210
jobs/runs 1..=1 (batch 12, durable)
```

The fields of each are checked against the type before it is kept. A program, such as yui or the journal, writes its records through magid's client directly.

### Making a retried write harmless

A script that is killed after it wrote, but before it heard the answer, cannot know whether its record was kept. A stream declared `--idempotency sequence` lets it simply try again: each append carries a token, and a token not above the last one kept is a duplicate, answered and not written.

```
$ echo "monday: 41 GiB, done in 12m" | magi append backup/runs --lines --token 1
backup/runs 1..=1 (batch 26, durable)
$ echo "monday: 41 GiB, done in 12m" | magi append backup/runs --lines --token 1
backup/runs: nothing new (batch 26, durable, 1 duplicate)
```

The lines of one append take the token and the numbers after it.

## Choosing how durable a write is

A write is answered when it is as safe as asked, and never sooner:

| durability | answered | a power cut loses |
| --- | --- | --- |
| `lazy` | once other programs can read it | at most the last second |
| `group` | once it is on the disk, synced together with every write that arrived beside it | nothing that was answered |
| `sync` | once it is on the disk, in a sync of its own | nothing that was answered |

The stream's declared durability is a floor: `--durability` on a write may ask for more, never for less. `group` is the one to choose for nearly everything. When many programs write at once, their writes share one sync, so each costs a fraction of a sync and none waits long: the machine takes tens of thousands of durable writes a second from many programs at once ([How fast MAGI is](how-fast-magi-is.md)). `lazy` is for a record that arrives continuously and can be sent again, such as the journal, which is synced at least once a second. `sync` is for a write whose own sync you need to see before anything else happens.

The answer says which it got: `durable` once synced.

## Reading what you wrote, from elsewhere

Another program of yours reads the stream with the same commands, or watches a view over it ([Answers that stay current](answers-that-stay-current.md)). Another account reads your store only where you said so. Root can, with `doas magi`, and a service writing root's store is read the same way.

Nothing on the machine can change a record once it is kept, the writer included. The ways a record goes are the ones you choose: its stream's retention dropping the oldest, a redaction, or retiring the stream ([Backup, redaction and retirement](backup-and-redaction.md)).

## Reading another account's record

A stream declared `--readers GROUP` is read by every member of GROUP from their own account, and nothing else in the store is:

```
magi --store root status                    # what root's store lets you read, and nothing more
magi --store root tail STREAM                # read one of those streams
```

- **Who reads is the kernel's word.** Membership is the group list the kernel gives your connection; nothing you send changes it.
- **A view reads with a group only where everything it reads does,** so nothing a group reads is derived from more than it may read.
- **Another account never writes your store**, except a system writer the machine's policy names, which records what happens in your home into streams of its own there. `magi status` says so beside each such stream: `written by WRITER (uid 0)`. You read it, redact it and retire it as your own.

## Reference

| command | |
| --- | --- |
| `magi type FILE` | declare a type, or its next version |
| `magi schema [TYPE]`, `magi schema --installed` | the types a store holds, or the ones packages installed |
| `magi declare NAME --kind K [--schema S] [--like STREAM] [--trust T] [--signing unsigned\|signed] [--retention SIZE[:N]] [--consumer WHO] [--idempotency I] [--durability D] [--witness W] [--readers GROUP]` | declare a stream; the defaults are in the table above |
| `magi declare NAME --plan P` | declare a view |
| `magi put STREAM FIELD=VALUE... [--expect V] [--durability D]` | set a typed state stream's record |
| `magi put STREAM KEY [VALUE] [--expect V] [--durability D]` | set a key; standard input without VALUE |
| `magi del STREAM KEY [--expect V]` | delete a key |
| `magi add STREAM KEY N\|FIELD=N [--expect V]` | add N to a counter, or to a typed record's integer field |
| `magi append STREAM [FIELD=VALUE...] [--lines] [--token N] [--durability D]` | a typed record by its fields, or standard input as records |
| `magi --store UID\|root VERB...` | the verb against another account's store, reading what its streams' readers let you |

Every limit a declaration and a write are held to is in [MAGI's limits](../reference/magi-limits.md); what an answer promises is in [What MAGI promises](../reference/magi-contract.md). `magi VERB --help` says one verb in full, with examples, and `magi --help` lists every one. Each write takes `--json` and `--jsonl` for its answer.
