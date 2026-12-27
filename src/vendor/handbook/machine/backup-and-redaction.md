# Backup, redaction and retirement

Keeping a MAGI store safe, and taking things out of it on purpose: backing a store up while programs go on writing it, putting a backup back, taking everything out as plain files and making a store from them again, checking a store with no daemon, removing a record that should never have been kept, and ending a stream nothing writes any more so its space comes back.

## Synopsis

After reading this chapter, you will know:

- how to back up a store while it is in use, and how to put a backup back;
- how to export a store as plain files, and import one into a new store;
- how to check a store, a backup or a copy from another machine, with nothing running;
- how to remove a password or a token recorded by accident, from the record and from every answer over it;
- how to end a stream, and what goes with it.

Before reading it, you should know:

- what a store and a stream are, and reading them with `magi` and `doas magi`: [The machine's record](what-the-machine-remembers.md).

## Why it works this way

A record is only worth keeping if it can be kept safe, and only bearable to keep if a mistake in it can be undone. Both are usually the parts a program leaves to whoever runs it: copy the files while nothing writes them, hope a copy taken while something did is whole, and delete a line from a log by hand, leaving every index, count and cache that read it still holding it.

MAGI does each of these itself, and says what it did. A backup is taken while programs write, at one moment, and is verified before the command returns: the copy's last line is the same commit the store reported at that moment. An export is plain JSON any program reads, so a store outlives the version of MAGI that wrote it. A redaction removes what it names from every file of the store and from every view, index and count over it, and leaves a scar in its place, so the chain around it still verifies and the views say they no longer know that instant rather than give an answer that would tell what was there. Retiring a stream takes it, its records and its name away together.

Each of these has exact rules, including every case in which something kept is lost; [What MAGI promises](../reference/magi-contract.md) states them.

## Backing up a store

```
$ magi backup ~/backups/store-monday
$ doas magi backup /srv/backups/system-monday
```

The first backs up your store, the second the machine's. The directory must not exist yet. Programs go on writing while it runs; none waits for longer than the store takes to checkpoint. When it returns, the copy has been read back and verified, and its last line says where it ends:

```
DIR: FILES files, BYTES bytes; STREAMS streams, RECORDS records, BATCHES batches to offset END, commit DIGEST
```

- **The copy is a store.** Every record and every key in it is what the store held at that moment, and `engram verify` on it reports the same end and the same commit.
- **It leaves out** the indexes, which are built again, and everything after the moment, a redaction included: a record redacted after a backup is still in that backup ([What MAGI promises](../reference/magi-contract.md#backup)).

## Putting a backup back

A store's directory is `/var/lib/magi/stores/UID` for an account, and `/var/lib/magi/stores/system` for the machine.

1. Stop magid: `doas systemctl stop magid`. It finishes what it had begun and closes every store.
2. Move the store's directory aside: `doas mv /var/lib/magi/stores/1000 /var/lib/magi/stores/1000.old`.
3. Move the backup into its place: `doas mv ~/backups/store-monday /var/lib/magi/stores/1000`.
4. Start magid: `doas systemctl start magid`. It takes ownership of what is in its directory as it starts.

`magi status` then shows the store as it was at the backup. Programs that wrote it carry on from there.

## Taking the data out, and putting it in

```
$ magi export ~/exports/store
$ magi export ~/exports/monday --store ~/backups/store-monday
```

`magi export` writes everything a store holds as plain files: JSON, one value per line, with each type's schema beside it. It exports a backup it takes first, so the export is of one moment however busy the store is; `--store` exports a backup's directory instead. What each file holds is [The MAGI store format](../reference/magi-format.md#exports).

```
$ doas magi import ~/exports/store --store /var/lib/magi/import-1000
```

makes the store an export holds again, in the new directory, with no daemon. It is the store it was to every reader: each stream declared by the program that declared it, each record at its sequence number and time, redacted where it was redacted, each key at its version, and what the store knew of where each stream was complete. To serve it, put it in a store's place as a backup is put back. The programs that wrote it then carry on where they were.

Importing is root's, because making a store's directory is; nothing is ever imported through magid, so no program can write a record under another's name. A backup is the store's own files, read by a MAGI that reads their format; an export is how a store moves to a MAGI whose format has changed. What does not come across is [What MAGI promises](../reference/magi-contract.md#export-and-import).

## Checking a store with nothing running

`engram` reads a store's files directly, with no magid: a store copied off a machine, a backup, or one being checked by hand. It never writes.

```
$ engram verify ~/backups/store-monday
```

checks every record and every chain in it, and exits 1 if anything is wrong, naming what. The journal of a store is read the same way, with no magid, by `magi journal --store` ([When magid is broken](the-journal.md#when-magid-is-broken)).

## Removing something recorded by accident

A password pasted into the wrong prompt, or a token a program logged, can be taken out of a history stream, whichever program wrote it, and a key of a state stream along with everything it ever held:

```
$ magi tail yui/turns -n 20
$ magi redact yui/turns 48121
$ doas magi redact journal/entries 1048213
$ magi redact jobs/tasks --key backup
```

The record's number is the one `magi tail` shows; a key is written as `magi get` takes it. Several numbers or keys are redacted together. Before it does anything, `magi redact` says what it will hide, and asks; the answer is no unless you type `y`:

```
$ magi redact jobs/log 2
magi redact 1 record of jobs/log ends, for good:
  jobs/log: record 2 hidden
  wherever the store holds a copy; nothing brings them back
redact 1 record of jobs/log? [y/N] y
jobs/log: 2 redacted (batch 71)
```

`--dry-run` says it and does nothing; `--yes` does not ask. With no terminal to ask on, as in a script, it refuses unless given `--yes`, so nothing is redacted by a line that forgot it would be asked. A number the stream does not hold is refused, with the numbers it does. When `magi redact` returns:

- **No file of the store holds any of it.** It is gone from the stream, from every view over the stream, and from every index that was kept of it: the words a search finds, the counts, the columns and the connections between records.
- **A scar takes its place.** The record keeps its number and its time, so the chain around it still verifies and `engram verify` passes. Reading it says it was redacted, and nothing else.
- **The views do not know that instant any more.** A view over the stream answers that it has no knowledge at the record's time, rather than give a count that would tell what was there.
- **A redacted key is deleted.** Every change ever made to it is a scar, its name included. The key can be written again afterwards, and is then a key like any other.

A backup or an export taken before the redaction still holds what was redacted. Redact, then take a new backup and remove the old ones. What a redaction costs the views, and what it cannot reach, is [What MAGI promises](../reference/magi-contract.md#redaction).

> **Warning.** A redaction cannot be undone. What it removed is gone from the store.

## Ending a stream

A stream nothing writes any more keeps its space until `magi retire` ends it, whichever program wrote it:

```
$ magi retire yui/sessions/41 yui/sessions/42 --yes
yui/sessions/41, yui/sessions/42 retired (batch 1873)
```

It asks first as `magi redact` does, saying what goes with counts, with `--yes` and `--dry-run` the same. The streams named are retired together, or none is. Their records and keys are gone, their space comes back as the store's log moves on, and their names are free: a stream declared under one afterwards is a new one, empty.

A view lives as long as something it reads lives. One that reads only what is retired goes with it, in the same batch; one that still reads something else keeps answering from that, with a hole where the retired stream was ([What MAGI promises](../reference/magi-contract.md#retirement)). Asked first, `magi retire` says which:

```
$ magi retire jobs/tasks --dry-run
magi retire jobs/tasks, jobs/due, jobs/by-owner ends, for good:
  jobs/tasks: a state stream, its 5 keys and their space
  jobs/due: a view, and its 2 rows, with it: nothing it reads is left
  jobs/by-owner: a view, and its 5 rows, with it: nothing it reads is left
  their names, free for another declaration
  kept: jobs/late reads something still here, and answers from it, with a hole where a retired source was
nothing retired: --dry-run only says
```

On the dashboard, **retire** and **redact** in the palette (`:`) ask the same, in the same words, with `No` chosen until you choose otherwise.

Only the program that declared a stream, or the person whose store it is, retires it.

## Reference

| command | |
| --- | --- |
| `magi backup DIR` | the store copied into DIR as it is now, while it goes on, then verified |
| `magi export DIR [--store PATH]` | every type, stream, record and key as plain files |
| `magi import DIR --store NEW` | the store an export holds, made again in NEW |
| `engram verify DIR` | check every record and chain of a store's files, with no magid |
| `magi redact STREAM SEQ... [--yes] [--dry-run]` | remove records wherever they lie, and from every view |
| `magi redact STREAM --key KEY... [--yes] [--dry-run]` | delete keys, and remove every record that named them |
| `magi retire STREAM... [--yes] [--dry-run]` | end streams, so their space comes back and their names are free |

Each works on root's store with `doas`. `magi VERB --help` says each in full.
