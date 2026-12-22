# A store on two machines

Keeping a replica of your MAGI store on another of your machines: what is written on one machine can be read on the other, and is answered there as it would be at its source. The replica gives back what its source gives back, and says how current it is. Another machine may follow a store only while your organisation's Plexus grants it.

## Synopsis

After reading this chapter, you will know:

- how to let one machine follow your store on another, and how to take that away;
- how to keep a replica, read it, and see how current it is;
- what a replica gives back as its source does, and what it does when the link is cut;
- what a replica refuses.

Before reading it, you should know:

- what a store, a stream and a view are, and reading them with `magi`: [The machine's record](what-the-machine-remembers.md);
- what redaction and retirement do: [Backup, redaction and retirement](backup-and-redaction.md);
- what an organisation's grants are, and granting one service: [Plexus](plexus.md).

## Why it works this way

Every stream in a store has one writer, on one machine. So keeping that store on a second machine needs no agreement between the two: one machine writes, and the other copies what it wrote, in the order it wrote it, and checks each piece as it arrives. The copy is the same store, file for file. It answers every read as its source does, because it is read by the same code from the same bytes.

Copying everything would make the replica only ever grow, so the replica also takes the source's decisions about what to let go. Records that retention drops, streams that are retired, and records that are redacted all leave the replica too, so it never holds more than its source does.

Who may follow whom is decided in Plexus and nowhere else. A machine reaches another's store only over the organisation's WireGuard network, and only while a grant of the service `magi` says that the user on the following machine may follow the store of the same user on the other. When the grant ends, so does the following.

## Letting another machine follow your store

On an admin device of your organisation, grant the service `magi` to the machine that will keep the replica. The grant names your user on that machine, and the machine whose store it follows:

```
$ plexus grant magi-office eva-01 1000 magi eva-00 2592000
```

This lets uid 1000 on eva-01 follow uid 1000's store on eva-00 for thirty days. A grant covers one direction: grant it the other way as well if each machine is to keep the other's store. **Revoke access** (`plexus revoke ID`) takes it back. A follow that is running ends within a second, and the replica keeps what it had.

## Keeping a replica

On the machine that will keep it:

1. Run `magi` and press `ctrl+space`.
2. Choose **replica add**, type the machine's name as Plexus names it, and press `enter`.
3. Press `0` for **Replicas**. The new replica is listed, with what it is doing.

```tui magi-replicas
 MAGI  1 Overview  2 Log  3 Journal  4 Facts  5 Views  6 Search  7 Scan  8 Graph  9 Claims  0 Replicas
╭─ replicas ──────────────────────────────────────────────── Enter reads it | ctrl+space: replica add, replica remove ─╮
│   replica          from                   behind      holds  heard         state                                     │
│ ● this machine     its own store, which magid serves here                                                            │
│   eva-00           eva-00                    0 B    7.8 MiB  2 s ago       following                                 │
│   zgx3             zgx3                      0 B       32 B  never         waiting to connect again: connecting to.. │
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
 1-9 0 screen · ↑↓ select · Enter open · Esc back · a ask · r region · / query · ctrl+space every verb · ? help · q quit
```

From a script:

```
$ magi replica add eva-00
keeping a replica eva-00; magi replicas says how it goes
```

The replica starts from your store on eva-00 as it is now, and then follows it as it is written. Your store on eva-00 is not touched by this, and goes on being written as before.

When it worked, **Replicas** and `magi replicas` name it, `following`, and its end is the end of its source:

```
$ magi replicas
eva-00  from eva-00  following  at 1229e53 of 1229e53 (0 B behind)  291.4 MiB  heard 2 s ago
```

**replica remove** in `ctrl+space`, or `magi replica remove eva-00`, stops following and deletes everything the replica held; the dashboard asks before it does. Root's store, the machine's own, is replicated the same way with `doas magi`, under a grant for uid 0.

## Reading a replica

On **Replicas** (`0`), select the replica and press `enter`. Every screen now reads the replica in place of your store, and the top line says `replica eva-00`; every command the dashboard runs is the same command with `--replica eva-00`. Select **this machine** and press `enter` to read your own store again.

From a script, put `--replica NAME` in front of any verb that reads:

```
$ magi --replica eva-00 status
$ magi --replica eva-00 tail journal/entries -n 20
$ magi --replica eva-00 facts journal/failed-units
```

Each answer is the store's as of where the replica has got to, and is the answer its source gave at that point. A program does the same with `Client::use_replica`, or the `Use` request of the wire protocol.

## How current a replica is

A replica holds a batch only once it is durable on its source. When the replica has written that batch to its own disk, it tells the source, so a write the source answered as `sync` is on the replica's disk a few milliseconds later. [How fast MAGI is](how-fast-magi-is.md) has the measured figures.

**Replicas** and `magi replicas` show, for each replica:

- **where it ends** and where its source said it had got to, and how far behind that is;
- **when the source was last heard from.** A source with nothing new still says so every five seconds, so a replica that has not heard from its source for longer has lost the link.
- **what it is doing:** `following`, `catching up`, `seeding` (taking the store from the start), `connecting`, or why it is waiting to connect again. If the grant is missing, it says so.

**A link that is cut** is retried every few seconds at first, and then every thirty. When it comes back, the replica goes on from where it was. The source keeps what the replica has not taken yet for up to seven days, and for up to 4 GiB of log behind its end. If the replica was away longer than that, or further behind, it starts again from the store as it now is, and `magi replicas` says so on a line of its own, `seeded again N times; the last:` and why. A gap is never left unreported.

## What a replica gives back

- **Retention:** the records a stream drops on its source are dropped on the replica, and their space is reclaimed.
- **Retirement:** a stream retired on its source is gone from the replica, with its files.
- **Redaction:** a record redacted on the source is removed from every file of the replica, as it is from the source's own. This happens shortly after the source has finished redacting it.
- **Backups and exports** taken *from* a replica hold what the replica held when they were taken, as they do on the source.

A replica is never larger than its source's store, apart from up to one stretch of log that is still in transit.

## What a replica refuses

A replica is only read. It refuses:

- every write, whose one writer is its source;
- watching a view, because nothing is ever committed on the replica that would move it;
- being followed in turn: a third machine follows the source.

On the source, a machine that follows the store may do that and nothing else. It cannot write, or read the store a piece at a time.

## Reference

| command | |
| --- | --- |
| `magi replica add NAME` | keep a replica of your store on the machine NAME |
| `magi replica remove NAME` | stop following it, and delete everything it held |
| `magi replicas` | every replica you keep here: where it ends, how far behind, when its source was last heard from, and each time it started again |
| `magi --replica NAME VERB ...` | any reading verb, answered from replica NAME |
| `plexus grant ID MACHINE UID magi SOURCE TTL`, `plexus revoke ID` | let uid UID on MACHINE follow the store of the same uid on SOURCE, and take it back |

On the dashboard, **Replicas** (`0`) lists them and `enter` reads one; `ctrl+space` has **replica add** and **replica remove**.

The services involved are `magi-door.service`, which carries the connections between machines on TCP 18730 (the firewall opens this port only on the WireGuard interface), and `magid-peer.socket`. Both are enabled when MAGI is installed. A machine with no Plexus membership is not reachable by any other machine, and reaches none.
