# magi-code

Everything `magi-code` does: reading a source tree into a MAGI store, asking where a name is defined and called, reading the tree again with new rules beside the facts you are reading, withdrawing a file's facts, and following calls across trees. [What the machine remembers](../machine/what-the-machine-remembers.md) is the chapter on MAGI itself.

## Reading a tree

`magi-code` reads a source tree into your store: every function, type and module it defines, every call and import, and the function each one is in. It reads Rust and shell scripts by tree-sitter grammars and rule files, so the answers are what the code says, and nothing is guessed.

```
$ cd ~/Code/nerv-linux
$ magi-code index
3743 files in 4.4s: 2174 read (2171 indexed, 3 partial, 0 failed), 0 unchanged, 1569 not parsed, 0 gone
319492 facts written, 0 retracted, in code/nerv-linux/facts
not parsed, no grammar: 420 spec, 318 patch, 108 none, 107 c, 91 toml, 69 md, 53 conf, 48 cfg, ...
$ magi facts code/nerv-linux/names base_cmdline
v160641 path="src/cage/src/cmdline.rs" start=1272 rule="definition.function" name="base_cmdline" end=1377 line=22 scope="" blob=0x7a34… projector=0xda4e… lang="rust"
v172636 path="src/cage/src/seal.rs" start=24461 rule="reference.call-in-macro" name="base_cmdline" end=24473 line=493 scope="cmd_seal" blob=0xd0f2… projector=0xda4e… lang="rust"
…
```

Each line is one fact: the file and line, the byte range it was read from, the rule that found it, and in `scope` the function it is in. `base_cmdline,reference.call` asks for the calls alone. `blob` is the hash of the file's bytes when they were read, and `magi-code show PATH START END BLOB` prints that range and says whether the file still holds those bytes. A name is matched as it is written, so two functions of one name in different modules are both answered.

## Reading it again

Run `magi-code index` again after a change: it reads only the files that changed, and a file's facts follow it, so an edited or deleted file leaves nothing stale behind. `magi facts code/NAME/uncovered` lists every file whose facts are not all in, and why: a language with no grammar, a syntax error the parse recovered from, or a file the parser could not read. A tree in git is read as `git ls-files` lists it.

## New rules beside the old

New rules, or a new grammar from an update, never rewrite the facts you are reading: `magi-code index` reads the tree into a second copy beside them, and `code/NAME/` answers from the first. `magi-code diff` shows what changes: facts added and gone by rule, files that read worse, names no fact mentions any more. `magi-code promote` switches `code/NAME/` to the new copy, every stream at once; `magi-code rollback` switches back, until newer rules are read over the old copy. `magi-code status` shows both.

```
$ magi-code index --rules ~/my-rules
3763 files in 2.4s: 2192 read (2189 indexed, 3 partial, 0 failed), 0 unchanged, 1571 not parsed, 0 gone
297398 facts written, 0 retracted, in code.b/nerv-linux/facts: 297398 facts there
built beside the partition readers see, by other projectors: compare them with magi-code diff, and make it the one readers see with magi-code promote
$ magi-code diff
code.a/nerv-linux/ (live, version 50f187c7aaff) against code.b/nerv-linux/ (complete, version c65ce09734bd)
  files: 2572 read alike, 1191 read again, 0 only in code.a/nerv-linux, 0 only in code.b/nerv-linux
  facts: +0 added, -26378 gone, ~0 changed
    reference.call-in-macro      +0 -26378 ~0
  names no fact mentions any more: 243 PushKeyboardEnhancementFlags, a_flipped_bit_never_returns_wrong_data, …
$ magi-code promote
code/nerv-linux/ is code.b/nerv-linux/ now: version c65ce09734bd, 297398 facts, read from the same tree; code.a/nerv-linux/ stays as it was, for magi-code rollback
```

## Withdrawing a file

`magi-code retract BLOB`, the blob as a fact shows it, withdraws the facts of every file holding those bytes, and later runs leave them out while the file holds them. A name stays while another file still mentions it: retracting the file that defines a function keeps the function wherever it is called. `--undo` lets the next run read the file again.

## Following calls

`code/NAME/calls` is the tree as a graph, from each function to what it calls, and `magi graph reach` follows it through any depth: `--in` for what calls a function, `--depth N` to stop. Two trees are two islands: a call into a library read as another tree stops at the call. One rule joins them, `magi graph same code.same/ rule NAME code/A/ code/B/ BY`, and `magi-code link` writes a pair for each name the rule joins, without reading either tree again. A pair it cannot settle is asked, `magi graph same code.same/ ask`, and `yes` or `no` answers it.

```
$ magi graph same code.same/ rule magid-axon code/magi/ code/axon/ imported
$ magi-code link
  linked: 32 pairs
proposed: 7 (7 normalised-name); 7 wait for an answer: magi graph same code.same/ ask
$ magi graph reach code/magi/calls,code/axon/calls alloc --depth 1 --same code.same/identity
alloc: 13 reached, in 2 of 2 graphs
    0  code/magi/calls           alloc
    1  code/magi/calls           mem_alloc
    1  code/axon/calls           mem_alloc
…
```

The rules, and what each joins, are in [What MAGI promises](magi-contract.md#identity).
