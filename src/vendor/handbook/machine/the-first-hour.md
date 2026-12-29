# The first hour

What you have once you log in: the console and the shell, the tools that replace the ones you know, where the defaults live and how to change one so an update keeps your change, plus becoming root, swap, printing, mail, memory, and checking the machine is well.

## Synopsis

After reading this chapter, you will know:

- what the `core` and `workstation` profiles give you, and where help on the machine comes from
- how the console, the shell, tmux and the editor are set up, and the modern tools that answer to the classic names
- where every default lives, and how to change one so that no update undoes it
- how to become root, size swap, print, and send mail
- how much memory the machine keeps back for itself, how to give risky work a limit of its own, and how to check the machine is well

Before reading it, you should know:

- how to log in to the machine you installed: [Install](install.md)

## Why it works this way

A new machine usually asks you to choose between keeping it standard and making it pleasant. Nerv does both, and keeps them apart. Underneath sit the standard tools, under their standard names, where scripts, `doas` and services find them. At an interactive prompt, a modern tool answers to the classic name, and only when it is installed, so one configuration serves a bare `core` machine and a full `workstation` alike.

Everything Nerv sets up is a file you can read, in the place a unix user would look for it, and every one of them is yours to change. An update never overwrites a file you have edited: it keeps yours and puts its new default beside it. So the machine stays the way you made it, and an update shows you what changed instead of undoing it.

The machine also looks after itself without asking. It keeps memory back so you can always log in, it keeps a swap reserve for when something goes wrong, and every package carries a check that proves it still works. The first hour is about learning where all of that is, so that the rest of the handbook can assume it.

## What you got

That depends on the profile you installed.

**`core`** is the machine and nothing else: `fish` as the login shell, the coreutils, `ssh`, `doas`, `ip`, `ping`, and busybox for the rest of POSIX — `sed`, `grep`, `awk`, `tar`, `gzip`, `vi`, `less`. It is a complete, usable Unix, and it is deliberately austere: no `neovim`, no `tmux`, no prompt beyond fish's own.

**`workstation`** is core plus the things a person uses every day: `neovim`, `tmux`, `git`, a prompt, and modern replacements for the classic tools. Everything below that names a tool describes workstation.

Check which you have:

```
$ rpm -q nerv-workstation
nerv-workstation-1.0.0-8.nerv.noarch       # installed
package nerv-workstation is not installed  # core only
```

## Help on the machine

Nerv ships no man pages. Every Nerv tool documents itself instead: `<tool> --help` lists every command and flag, and `tldr <tool>` shows the commands you use most. `tldr` covers the classic tools too, once its page cache has been downloaded with `tldr --update`.

```
$ cage --help
$ tldr cage
```

## The console

You log in on `kmscon`, on **tty1**. It is the only console: there is no getty behind it, so a boot lands on the login prompt rather than on a VT you have to switch to. It draws through DRM rather than the kernel's text console, in Nerv's own typeface, Ashinoko Sans Mono, and colour scheme, Myelin.

Switch virtual terminals with **Ctrl+Alt+F1** through **Ctrl+Alt+F12**. Plain Alt+F*n* does nothing here, because kmscon reads the keyboard itself. Ctrl+Alt is also what a Wayland compositor uses, so the chord is the same whatever is in front of you.

For a second shell you do not need another VT: `tmux` is installed on workstation.

## The shell

The shell is `fish`, configured system-wide in `/etc/fish/conf.d/`. The files load in name order:

```
$ ls /etc/fish/conf.d/
05-nerv-path.fish     15-nerv-theme.fish   30-nerv-aliases.fish     50-nerv-prompt.fish             nerv-editor.fish
10-nerv-options.fish  20-nerv-colors.fish  40-nerv-navigation.fish  70-nerv-terminal-modes.fish
```

| file | what it does |
| --- | --- |
| `05-nerv-path.fish` | sets `PATH`, including `/usr/sbin` |
| `10-nerv-options.fish` | shell options |
| `15-nerv-theme.fish` | the Myelin colour environment for tools that read their colours from a variable |
| `20-nerv-colors.fish` | fish's syntax colours and `LS_COLORS` |
| `30-nerv-aliases.fish` | the aliases below |
| `40-nerv-navigation.fish` | zoxide and fzf |
| `50-nerv-prompt.fish` | the starship prompt |
| `70-nerv-terminal-modes.fish` | resets the terminal after a remote session dies, so the mouse stops typing into your shell |
| `nerv-editor.fish` | `EDITOR`, `VISUAL` and `PAGER`, unless you have set them |

After them fish reads `magi-shell.fish`, from the history package: it keeps your history in MAGI and binds `Ctrl-R` ([Your shell's history](shell-history.md)).

None of it affects scripts: each file applies only to interactive shells.

**Every alias depends on the tool being installed**, which is why one configuration serves both profiles:

```
command -q eza; and alias ls 'eza --icons=never'
command -q bat; and alias cat 'bat --style=plain --paging=never'
```

On `core` there is no `eza`, so `ls` is the real `ls`; on `workstation` it is `eza`. The binaries are never replaced: `command ls`, and any script that calls `ls`, gets the original.

## The tools that replace the ones you know

On workstation, these take the classic names:

| you type | you get | |
| --- | --- | --- |
| `ls`, `ll`, `la` | `eza` | listing, with git status |
| `cat` | `bat` | syntax highlighting, no pager |
| `vi`, `vim` | `nvim` | |
| `grep` | `rg` | searches file contents |
| `find` | `fd` | finds files by name |
| `sed` | `sd` | substitution, with ordinary regular expressions |
| `du` | `dust` | what is using the disk |
| `df` | `duf` | what is mounted and how full |
| `ps` | `procs` | processes |
| `top` | `btop` | the system monitor |
| `sudo` | `doas` | |

And these are installed under their own names:

| | |
| --- | --- |
| `jq` | query JSON |
| `delta` | how `git` shows you a diff |
| `xh` | HTTP requests |
| `hyperfine` | time a command properly, over many runs |
| `tldr` | short, example-first help pages |

`nvidia-smi` is not aliased: it is the real command and prints the vendor's own table.

## The prompt, history and jumping about

These are wired into the shell rather than run by you:

- **starship** draws the prompt, from `/etc/xdg/starship.toml`
- **your history** is kept in MAGI: `↑` steps back through it, `Ctrl-R` searches all of it, and `history` lists it ([Your shell's history](shell-history.md))
- **zoxide** learns the directories you visit; `z <part-of-the-name>` jumps to one
- **fzf** provides the fuzzy pickers those use

## tmux

On workstation, `tmux` starts a session, and `tmux attach` returns to one. A login, at the machine or over SSH, is a plain shell.

Its keys follow the grammar the desktop and nvim share, with Alt for tmux; [Keys](keys.md) has them all. The ones to start with:

| | |
| --- | --- |
| `Alt+h` / `Alt+l` | previous / next window, no prefix |
| `Alt+j` / `Alt+k` | next / previous session, no prefix |
| `Alt+Space` | the prefix; `Ctrl+b` works too |
| prefix, `s` / `v` | split into panes below / beside |
| prefix, `h`/`j`/`k`/`l` | move between panes |
| prefix, `Space` | a menu of everything else |

The arrows do what hjkl do. The mouse works: click a pane to focus it, drag a border to resize it.

There are two status bars.

The **upper** one starts with `Nerv` in red. That block turns yellow while tmux waits for a command after the prefix, and pink in copy mode, where keys scroll the pane instead of reaching the program in it. Then come the windows, and at the right edge the machine's uptime and temperature, followed by an alert when a kernel or driver update is waiting (see [Generations](generations.md#when-an-update-is-waiting)). There is no clock; every screen already has one.

The **lower** one starts with who you are and which machine this is, `user ∵ host` in blue, so on a desk with several of these you always know where a terminal is. Then come the sessions, which you can click: the one you are in sits on a grey block. At the right are `CPU`, `GPU` and memory. So the prompt itself is just the directory and `❯`. It adds the user when you are root or someone else, and the user and host when you are logged in over `ssh`, which is when the bar, showing where tmux runs, would be wrong about the shell in front of you.

Both right-hand groups come from `axon --format=tmux --fields=…`, which you can also ask for other fields:

```
$ axon --format=tmux --fields=cpu,gpu,mem
$ axon --help              # the field list
```

`axon` on its own opens the full picture: every machine in the compute fabric, each GPU's load, memory, power and temperature as they change, and what is using them. `?` inside it lists the keys; `q` leaves.

On a GB10:

- **The temperature is one figure.** The CPU and GPU are one superchip, and their sensors read the same die.
- **The memory is one pool.** The CPU and the GPU share the same 121.6 GiB, so the used figure is for the whole machine.
- **GPU figures appear for members of the `video` group**, the group that may use the GPU at all. The account the installer creates is one; add another with `doas usermod -aG video <user>` and a fresh login.

## The editor

`nvim`, with a kickstart-based Lua configuration copied into your home when your account is created:

```
$ ls ~/.config/nvim/
colors  doc  init.lua  lsp  lua  plugin
```

`lsp/` holds one file per language server, and `plugin/keys.lua` the split keys that follow the grammar the desktop and tmux share ([Keys](keys.md#moving-around-nvim)). The configuration is **yours**: it was copied, not linked, so edit it freely and nothing will overwrite it.

Its plugins come with the system, already built, in `/usr/share/nvim/site/pack/nerv/opt/`, so the editor works offline from the first start and the plugins update with the rest of the machine. Plugins of your own can be added with `vim.pack.add()` in your `init.lua`.

## Nerv's own full-screen programs

yui, cage's dashboard, the installer's and MAGI's draw in Myelin on Myelin's own background, whatever your terminal's colours are, so each looks the same in any terminal and on the console. They are Myelin dark; `NERV_THEME=light` in the environment makes them Myelin light. What opens, changes or asks for you moves briefly as it does; `NERV_MOTION=off` stops that. A paste arrives whole, and a crash gives the terminal back as it found it.

## Where the defaults live, and how to change one

| what | where |
| --- | --- |
| your editor config | `~/.config/nvim/` |
| your shell additions | `~/.config/fish/config.fish` |
| the system shell config | `/etc/fish/conf.d/*.fish` |
| the system tmux config | `/etc/tmux.conf` |
| the prompt | `/etc/xdg/starship.toml` |
| kernel and module hardening | `/etc/sysctl.d/`, `/etc/modprobe.d/` |
| how much swap the machine gets | `/etc/nerv/swap.conf` — see [Swap](#swap) |

**Edit any of them.** Every system file above is shipped `%config(noreplace)`: when an update brings a new default for a file you have changed, rpm keeps your version and writes the new one beside it as `.rpmnew`.

```
$ rpm -qf --qf '%{FILEFLAGS:fflags}\n' /etc/tmux.conf
cn
```

`c` is config, `n` is noreplace. After an update, look for what arrived:

```
$ find /etc -name '*.rpmnew'
```

Two files are always replaced by updates: `/etc/os-release`, which says what the machine is, and the CA bundle in `/etc/pki`, which has to track upstream to stay safe.

To **add** to the shell, put it in `~/.config/fish/config.fish`.

To **replace** one of the system files, put a file with the **same name** in `~/.config/fish/conf.d/`. fish loads `conf.d` by name and finds yours first:

```
$ echo "alias ls 'ls --color=auto'" > ~/.config/fish/conf.d/30-nerv-aliases.fish
```

That replaces the whole aliases file with yours, and no update touches it.

For tmux, `~/.config/tmux/tmux.conf` is read after the system file, so it adds to and overrides it.

## Becoming root

`doas`, not `sudo`:

```
$ doas systemctl restart sshd
$
```

**No password.** Your account is in `wheel`, and `/etc/doas.conf` is:

```
permit nopass keepenv :wheel
```

Only the people who run the machine are in `wheel`, and the disk is encrypted, so a password prompt on every privileged command would only stop someone already logged in as you. To require one, remove `nopass` in your own copy of the file, since this one belongs to its package; a [security key](accounts-and-keys.md#security-keys) can then answer it with a touch.

## Swap

The machine has 16 GiB of swap, on by the time you log in:

```
$ swapon --show
NAME               TYPE SIZE USED PRIO
/var/swap/swapfile file  16G   0B   -1
```

It lives in its own btrfs subvolume, `@swap`, shared by every version of the system on the disk. Updates snapshot the running system, and btrfs cannot snapshot a subvolume holding an active swapfile, so **never create a swapfile anywhere else**.

`swappiness` is 10. Swap is a reserve for when something has gone wrong, not a tier the machine pages into routinely.

**To change the size**, put it in a file of your own:

```
$ printf 'NERV_SWAP_SIZE=32g\n' | doas tee /etc/nerv/swap.conf
$ doas swapoff /var/swap/swapfile && doas rm /var/swap/swapfile
$ doas nerv-swap
nerv-swap: creating a 32g swapfile at /var/swap/swapfile
nerv-swap: /var/swap/swapfile is on
```

No package ships `/etc/nerv/swap.conf`, so no update replaces it. The board's default lives in `/etc/nerv/platform`, which updates do replace, because it describes the hardware; a change made there is lost.

## Printing

`lp` prints on a network printer directly. There is no print server and no driver: any printer that does driverless printing (IPP Everywhere or AirPrint) takes the job as it is. Name your printers in `/etc/printers`, one per line, and the first is the default:

```
office  ipp://10.0.0.20/ipp/print
```

```
$ lp report.pdf
request id is office-14 (1 file)
$ lp -n 2 -o sides=two-sided-long-edge notes.txt
request id is office-15 (1 file)
```

Text prints as text, or typeset in Courier when the printer takes no text. Any other file prints when the printer accepts its format; otherwise `lp` refuses and lists the formats the printer does accept. `lp -w` writes to your terminal once the job has printed. Addresses are `ipp://`, since IPP over TLS is not supported.

`/etc/printers` arrives as a commented template, and an update keeps your edits to it.

## Sending mail

`mailx` sends mail itself, over SMTP, to the mail server you name. The machine runs no mail server of its own. Name yours in `~/.mailrc`, writing an `@` in the login as `%40`:

```
set v15-compat
set mta=smtps://you%40example.org@smtp.example.org
set from="You <you@example.org>"
set netrc-lookup
```

`netrc-lookup` takes the password from `~/.netrc`, which only you may read (`chmod 600`):

```
machine smtp.example.org login you@example.org password …
```

```
$ echo "The build finished." | mailx -s "build" you@example.org
```

Without it, `mailx` asks for the password at the terminal. With the password in `~/.netrc`, scripts can send mail too, and `lp -m` mails you once a job has printed. `mailx` also reads mailboxes, Maildir folders and IMAP.

## The machine keeps its last memory

Everything you run shares one memory limit: your programs, and the GPU memory they use, whoever asked for it. On a GB10 the limit is 90% of the machine, so about 12 GiB is always left for the system itself — the kernel, logins, `ssh`, the journal. Past the limit, a GPU allocation fails with an ordinary out-of-memory error, which is what a full GPU says, and a program growing its own memory past it is stopped. You can always still log in and stop whatever asked.

```
$ systemctl show user.slice -p MemoryMax
MemoryMax=117517119488
```

That is the only memory reserve on the machine. Services you add to the system yourself run in the system's share, not under the limit.

## Running something risky on the GPU

Give work you do not trust yet — a benchmark, a probe, anything whose memory appetite you are still finding out — a limit of its own:

```
$ doas systemd-run --scope --slice=user-test -p MemoryMax=20G ./my-experiment
```

The limit holds the program's own memory and, separately, the GPU memory it uses: past 20 GiB of either, the allocation is refused with an ordinary out-of-memory error, and nothing else on the machine is disturbed. Choose the number per run.

Set the limit through `doas systemd-run`, not `systemd-run --user`. A scope your own user manager makes is private to you, so its limit cannot reach the GPU memory the program uses: `journalctl -u axon` says so, and only the machine's limit applies there.

## Checking the machine is well

Every package that ships a program also ships a check that exercises it, and `cage check` runs them all. It needs no privileges:

```
$ cage check
  n/a   nerv-bandwhich         n/a: capture needs CAP_NET_RAW; only argument parsing checked
  n/a   nerv-gping             n/a: pinging needs the network; only argument parsing checked

:: 76 ok, 0 failed, 2 n/a  (78 package checks in /usr/libexec/nerv/check)
```

It lists only what did not pass; `cage check --verbose` lists every check. A `FAIL` line names the package and says why. Run it first when something feels wrong, and last after changing anything.

## Reference

| command | what it does |
| --- | --- |
| `tldr <tool>` | the commands you use most, with examples |
| `<tool> --help` | every command and flag of a Nerv tool |
| `doas <command>` | runs a command as root |
| `z <part-of-a-name>` | jumps to a directory you have visited |
| `find /etc -name '*.rpmnew'` | lists the new defaults an update put beside files you changed |
| `doas nerv-swap` | creates the swapfile at the size in `/etc/nerv/swap.conf` |
| `lp <file>` | prints on the default printer in `/etc/printers` |
| `mailx -s <subject> <address>` | sends mail through the server in `~/.mailrc` |
| `doas systemd-run --scope --slice=user-test -p MemoryMax=<size> <program>` | runs a program under its own memory limit |
| `cage check` | runs every package's check and lists what did not pass |
