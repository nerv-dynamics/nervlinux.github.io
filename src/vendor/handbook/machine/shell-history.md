# Your shell's history

Every command you type into fish is kept in your MAGI store, not in a file of the shell's own: what you ran, where, on which git branch, when it began and ended, and how it ended. `↑` steps back through it, `Ctrl-R` searches all of it, and `history` lists it. A command typed with a leading space keeps its text to itself, and a command you forget leaves only the fact that something ran.

## Synopsis

After reading this chapter, you will know:

- how to find a command you ran, here, in this project, in this directory or in this terminal, with `Ctrl-R`;
- how to list your history with `history`, and narrow it by directory, project, terminal, failure or time;
- how to keep a command's text out of your history, and how to forget one already in it.

Before reading it, you should know:

- how to open a terminal ([The first hour](the-first-hour.md));
- what a store is ([The machine's record](what-the-machine-remembers.md)).

## Why it works this way

A shell's history is usually a file the shell rewrites, read by that shell alone. It says what you typed and little else, and nothing else on the machine can use it.

On Nerv the history is a record in your store. The shell writes each command as it begins and as it ends, without waiting for anything: the prompt comes back as fast as it would with no history at all, whether MAGI is running or not, and a command typed while it is stopped is taken in when it starts. What is kept is more than the line: the directory, the git work tree and branch, how long the command took and how it exited, and the terminal it ran in. So a search can ask for what failed in this project last week, and the machine can say which command made a file.

Every terminal writes to the same record, so a new terminal's `↑` reaches what you ran in the others, and the history survives the shell, the terminal and the reboot. It is yours alone: another account, root included, reads its own store, not yours.

## Finding a command

Press `Ctrl-R`. A picker opens below the prompt with every command you have run on this machine, newest first, each once. Type any part of what you remember: letters in order find it, and the best match comes first, recency breaking ties.

1. Press `Ctrl-R` again to narrow the list: to this git work tree, then this directory, then this terminal, then back to everything.
2. Press `Alt-F` to see only the commands that failed.
3. Press `Enter` to run the command, or `Tab` to put it on the command line to change first. `Esc` leaves the command line as it was.

Each row says how long ago the command last ran, how long it took, and where, when that is not here; a red mark is a failure. On a wide terminal the right of the picker shows every run of the selected command: when, where, on which branch, and how each ended.

When nothing you ran recently matches, the picker searches all of your history by the words you typed, and lists what it finds with its date.

## Listing your history

`history` lists every command, newest first, each once, through a pager:

```
$ history search --dir ~/proj/x --since 7d cargo
cargo test --workspace
cargo build --release
```

Every option of fish's own `history` works as it does there: `--prefix`, `--exact`, `-C` for case, `-R` for oldest first, `-n` for how many, `-t` for when each ran. These narrow it further:

| option | keeps |
| --- | --- |
| `--dir PATH` | what ran in PATH or below it |
| `--repo` | what ran in this git work tree |
| `--session` | what this terminal ran |
| `--failed` | what failed (an exit that is not 0, and not a `Ctrl-C`) |
| `--since T`, `--until T` | what began from T, and before T: `2026-03-20`, `2026-03-20 14:00`, or an age, `30m`, `2h`, `7d` |

From a script, `magi tail shell/commands` reads the same record, every field of it.

## Keeping a command to yourself

Type a space before the command. It runs as usual, and your history keeps that a command ran, where and when, and how it ended, but never its text. `fish -P` starts a private shell, in which every command is kept that way.

## Forgetting a command

1. Run `history delete` and the words of the command.
2. Choose the entries to forget from the numbered list, or `all`.

Every run of each chosen command is forgotten, in every terminal's history: what remains is a mark that something was there, and when, never what. In the picker, `Ctrl-D` forgets the selected command, after asking. `history clear-session` forgets what this terminal ran, and `history clear` everything. [Backup, redaction and retirement](backup-and-redaction.md) says what forgetting reaches, and what a backup holds.

## Reference

The picker's keys:

| key | |
| --- | --- |
| type | search |
| `↑` `↓`, `ctrl+p` `ctrl+n` | select |
| `enter` | run the selected command |
| `tab` | put it on the command line |
| `ctrl+r` | this machine, this repo, this directory, this terminal |
| `alt+f` | only what failed |
| `ctrl+d` | forget the selected command, after asking |
| `esc` | close, leaving the command line as it was |

`history --help` lists every option. The record itself is the streams `shell/commands`, `shell/sessions` and `shell/live` in your store, which [The machine's record](what-the-machine-remembers.md) shows how to read.
