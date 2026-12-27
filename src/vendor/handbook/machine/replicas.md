# Backing up to another machine

Keeping a backup of your MAGI store on another of your machines, and bringing your store back from it. The backup follows your store as it is written, says how current it is and where it has gaps, and gives your store back checked whole: every record against its chain, and every signature against a key only your machine holds. Another machine may keep your backup only while your organisation's Plexus grants it.

## Synopsis

After reading this chapter, you will know:

- how to let another machine keep a backup of your store, and how to take that away;
- how to keep a backup, and see how current it is and where it has gaps;
- how to bring your store back from its backup, and what is checked before it is;
- what a backup gives back as its source does, and what it refuses.

Before reading it, you should know:

- what a store, a stream and a view are, and reading them with `magi`: [The machine's record](what-the-machine-remembers.md);
- signing a stream, which lets a restore prove its records are yours: [Keeping a program's record](keeping-a-record.md#signing-a-stream);
- what redaction and retirement do: [Backup, redaction and retirement](backup-and-redaction.md);
- what an organisation's grants are, and granting one service: [Plexus](plexus.md).

## Why it works this way

Every stream in a store has one writer, on one machine. So keeping that store on a second machine needs no agreement between the two: one machine writes, and the other copies what it wrote, in the order it wrote it, and checks each piece as it arrives. The copy is the same store, file for file, so it is a backup that is never more than a few milliseconds old while the two machines can reach each other.

A backup you cannot trust is worse than none, so a restore trusts nothing the backup says about itself. Each piece must continue the chain of hashes your store was written with, and a signed stream's signatures must be made by a key your own machine holds, never by one the backup brings. A machine that keeps your backup can lose it or damage it, but it cannot hand you records you did not write.

A backup that stopped following is stale, and says so. When the link between the machines is cut, the backup still holds what it had, and the cut stays on record as a gap: when it began, how long it lasted, and whether anything your machine held only meanwhile is missing from the backup.

Who may keep whose backup is decided in Plexus and nowhere else. A machine reaches another's store only over the organisation's WireGuard network, and only while a grant of the service `magi` allows it. The network proves which machine is calling and nothing more, so the user it acts for is the one the grant names, never one the calling machine claims.

## Letting another machine keep your backup

On an admin device of your organisation, grant the service `magi` to the machine that will keep the backup, naming your user there and your machine:

```
$ plexus grant magi-office eva-01 1000 magi eva-00 2592000
```

This lets uid 1000 on eva-01 keep a backup of uid 1000's store on eva-00 for thirty days. To restore from that backup, eva-00 needs the grant the other way as well, which is the same command with the machines swapped. Grant `magi` from one machine to another for one user only: a machine granted it for two users onto the same machine is refused, since nothing the network proves tells them apart. **Revoke access** (`plexus revoke ID`) takes a grant back, and a backup that is following ends within a second, keeping what it had.

## Keeping a backup

On the machine that will keep it:

1. Run `magi` and press `:`.
2. Choose **replica add**, type the machine's name as Plexus names it, and press `enter`.
3. Press `0` for **Replicas**. The new backup is listed, with what it is doing.

```tui magi-replicas
 MAGI   1 Overview   2 Log   3 Journal   4 Facts   5 Views   6 Find   7 Scan   8 Graph   0 Replicas
╭─ replicas ────────────────────────────────────────────────────────── Enter reads it · : replica add, replica remove ─╮
│   replica          from                   behind      holds  heard         state                                     │
│ ● this machine     its own store, which magid serves here                                                            │
│                                                                                                                      │
│ no replicas: the palette's replica add (:, ctrl+space or Ctrl-p) keeps one of a machine your organisation's Plexus   │
│ lets this one follow                                                                                                 │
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
│                                                                                                                      │
│                                                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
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

From a script:

```
$ magi replica add eva-00
keeping a replica eva-00; magi replicas says how it goes
```

The backup starts from your store on eva-00 as it is now, and then follows it as it is written. Your store on eva-00 is not touched by this. **replica remove** in the palette (`:`), or `magi replica remove eva-00`, stops following and deletes everything the backup held; it says how much that is and asks first, as every act that ends something does (`--yes` does not ask, `--dry-run` only says). Root's store, the machine's own, is backed up the same way with `doas magi`, under a grant for uid 0.

## How current a backup is

A backup holds a batch only once it is durable on its source, and tells the source when it has the batch on its own disk, so a write the source answered as `sync` is in the backup a few milliseconds later. [How fast MAGI is](how-fast-magi-is.md) has the measured figures.

`magi replicas`, and **Replicas** (`0`), show where each backup ends against its source, when the source was last heard from, what it is doing (`following`, `catching up`, `seeding`, or why it is waiting to connect again), and every gap in its link:

```
$ magi replicas
eva-00  from eva-00  following  at 9cc577 of 9cc577 (0 B behind)  9.8 MiB  heard 1 s ago
  link cut 2 min ago, for 151 s; caught up, nothing missing
```

**A link that is cut** is retried every few seconds at first, and then every thirty. When it comes back, the backup goes on from where it was, and the cut stays on record as a gap. The source keeps what the backup has not taken yet for up to seven days, and for up to 4 GiB of log behind its end. A backup away longer than that, or further behind, starts again from the store as it now is, and its gap says that what the source held only meanwhile is not in it.

**The backup's own record.** The machine keeping a backup writes, in a store of its own beside it, what it holds and what happened to its link: `replica/held` says that the backup was on its disk up to a point of its source's log, and `replica/link` each cut, return and new start:

```
$ magi --replica eva-00.ledger tail replica/link -n 2
3 12-24 14:02:11.473 cut from=1797986732 why=the source closed the connection
4 12-24 14:04:42.763 back at=1797986883 from=1797986732 gone=151
```

**On your machine,** `magi followers` lists every machine that keeps a backup of your store, how far it holds it, and whether your store still keeps its log for it:

```
$ magi followers
peer:eva-01  holds 9cc577 of 9cc577 (0 B behind)  heard 1 s ago  following
```

## Restoring your store

When your store is lost or damaged, bring it back from its backup into an empty store. A store that holds anything, a stream, one retired or a type, is never restored into; `magi restore` refuses it and says how to set it aside whole, which takes root because the store is magid's:

```
$ magi restore --from eva-01
magi: your store holds 3 streams and 1 type: a restore goes into an empty store only, never merging into a live one. To set it aside whole and keep it:
  doas mv /var/lib/magi/stores/1000 /var/lib/magi/stores/1000.before-restore
  doas systemctl restart magid
then magi restore again
```

1. Run `magi` and press `:`.
2. Choose **restore**, type the name of the machine that keeps the backup, and press `enter`.
3. The confirmation says what the restore will do. Choose **restore**, or press `y`; `No` is chosen until you do. The output panel says what came back.

From a script, `magi restore` asks the same on a terminal, `--yes` does not ask, `--dry-run` only says, and without a terminal to ask on it refuses unless given `--yes`.

```
$ magi restore --from eva-01 --yes
restored 2 streams, 300000 records, from the replica eva-01 keeps (eva-00)
  the store to 9d4d0e, batch 16, commit dbea2506ddb8c4d5
  eva-01 last heard from this machine 5 s ago; it was then 0 B behind
  proof/signed: signed through record 150000 of 150000
  proof/plain: 150000 records, unsigned: whole and in order, not proven to be this machine's
  the link was cut 3 min ago for 151 s; the backup caught up, nothing missing
```

Before any of it becomes your store, the backup is taken into a directory beside it and checked whole:

- **every piece continues your store's chain of commits**, as it arrives;
- **every record of every stream is checked against its chain**, from its first to its last;
- **every signature on a signed stream is checked** against the chain and against the stream's key, and the key must be one your machine holds. A backup whose signed stream is declared with any other key is refused, because the machine keeping it could have written that stream itself.

If anything does not check, nothing is restored, the copy is removed, and `magi restore` says what failed:

```
$ magi restore --from eva-01
magi: refused: the copy does not verify: corrupt: proof/plain: the chain breaks at record 56180
```

What comes back is your store as the backup held it: what you wrote after the backup last heard from your machine is not in it, and the report says how far behind that was and names every gap. A signed stream is proven yours up to its last signature, and the records after it by its chain; an unsigned stream is whole and in order, but nothing proves who wrote it.

**When your machine's keys were lost with its store**, nothing on the machine can vouch for the backup's signed streams. `magi restore --from eva-01 --trust-backup-keys` takes the backup's keys as they are, and the report names every stream whose authorship is then not proven.

## Reading a backup

Put `--replica NAME` in front of any verb that reads, and it is answered from the backup as its source answered it at that point:

```
$ magi --replica eva-00 status
```

On **Replicas** (`0`), select the backup and press `enter`: every screen reads it until you select **this machine** again.

## What a backup gives back

- **Retention:** the records a stream drops on its source are dropped on the backup, and their space is reclaimed.
- **Retirement:** a stream retired on its source is gone from the backup, with its files.
- **Redaction:** a record redacted on the source is removed from every file of the backup, shortly after the source has finished redacting it.

A backup is never larger than its source's store, apart from up to one stretch of log that is still in transit.

## What a backup refuses

A backup is only read. It refuses every write, whose one writer is its source; watching a view; and being followed in turn, since a third machine follows the source. A machine that keeps your backup may follow your store and nothing else on your machine, and your machine may ask it for your backup back and nothing else on it.

## Reference

| command | |
| --- | --- |
| `magi replica add NAME` | keep a backup of your store on the machine NAME |
| `magi replica remove NAME [--yes] [--dry-run]` | stop keeping it, and delete everything it held, after saying how much and asking |
| `magi replicas` | every backup kept here: where it ends, how far behind, when its source was last heard from, and every gap |
| `magi restore --from NAME [--trust-backup-keys] [--yes] [--dry-run]` | bring your store back, into an empty store, from the backup NAME keeps |
| `magi followers` | every machine that keeps a backup of your store, and how far it holds it |
| `magi --replica NAME VERB ...` | any reading verb, answered from the backup NAME keeps here |
| `magi --replica NAME.ledger tail replica/link` | the backup's own record of its link |
| `plexus grant ID MACHINE UID magi SOURCE TTL`, `plexus revoke ID` | let uid UID on MACHINE keep a backup of, or restore from, the same uid's store on SOURCE, and take it back |

Each that answers takes `--json` and `--jsonl`. On the dashboard, **Replicas** (`0`) lists backups and `enter` reads one; the palette (`:`) has **replica add**, **replica remove**, **restore** and **followers**.

The services involved are `magi-door.service`, which carries the connections between machines on TCP 18730 (the firewall opens this port only on the WireGuard interface), and `magid-peer.socket`. Both are enabled when MAGI is installed. A machine with no Plexus membership is not reachable by any other machine, and reaches none.
