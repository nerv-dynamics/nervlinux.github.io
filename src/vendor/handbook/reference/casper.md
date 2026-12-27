# Casper

Casper is the part of MAGI that asks a model: it reads your documents and proposes what they state, in words you declare, about things your machine already records. Everything else in MAGI works without it, and removing it changes nothing else. This page is how to use it; [What the machine remembers](../machine/what-the-machine-remembers.md) is where MAGI starts.

## What it promises

- **A model's answer is kept as it was given.** Each answer is a record in `casper/raw`, with the question it answers, and a question that has an answer is never asked again. Run Casper over the same documents a second time and it asks nothing.
- **What Casper makes, it makes from those answers alone.** Facts, proposed claims and proposed identities are made by a program that asks no model, so a better version of that program, or a new vocabulary's reading of answers already kept, costs no model time.
- **Nothing it writes is the machine's own word.** Every stream it writes is marked *inferred*. A proposed claim waits for you to adopt it with `balthasar claim --from`; a proposed identity waits for your `magi graph same … yes`. Casper cannot write either.
- **Only words you declared.** A model is held to your vocabulary while it answers, and every fact must name things a program on your machine already records: a function or a file of a tree `magi-code` read. Anything else is refused, and counted.
- **Only a model that keeps to the vocabulary while it answers.** Casper checks this itself when you add a model, and again on every answer.
- **Removing it changes nothing else.** `doas dnf remove nerv-casper` leaves `magi-code`, the journal, `magi find` and `magi graph reach` as they were, and what Casper made stays readable. `doas dnf install nerv-casper` brings it back with nothing asked or made again.

## Installing it

No profile installs Casper; a machine has it when you ask for it:

```
$ doas dnf install nerv-casper
```

## Adding a model

A model is the files it is made of. Give Casper the `sha256sum` of every file in its directory, wherever the model is served from, and the endpoint that serves it:

```
$ ssh models 'cd ~/models/Qwen3.8-27B && sha256sum *' > qwen.manifest
$ casper model add qwen --endpoint http://192.168.7.25:18020/v1 --served qwen3.8-27b --manifest qwen.manifest
qwen is model 2d69666c0a6b, 17 files at http://192.168.7.25:18020/v1; its endpoint constrains decoding to a schema: the probe answered {"predicate": "requires"}
```

The endpoint is any server that speaks OpenAI's API and holds its answers to a JSON schema (`response_format`); vLLM does. A key the endpoint needs goes in `~/.config/casper/keys/HOST:PORT`, readable by you alone. S2 does not yet hold its answers to a schema, and Casper does not ask a model served by it.

## Declaring a vocabulary

A vocabulary says what kinds of thing a fact may be about and how they relate. Each kind is found among what a program on the machine records: `code-name` is a name a tree defines, `code-file` a file it holds, in the trees `magi-code` read, tried in the order given. A predicate may name a check, which `casper check` holds its facts to:

```
kind function code-name code/nerv-linux/ code/axon/ -- a function, method or type, as the code names it
kind file code-file code/nerv-linux/ code/axon/ -- a source file, by its name or path
predicate defined-in function file check=defines -- the passage says the function is defined in the file
predicate calls function function check=calls -- the passage says the first function calls the second
```

```
$ casper vocab add code code.vocab
vocabulary code 734409385522: 2 kinds, 2 predicates (declared; the next extract asks its questions)
```

## Reading documents

`casper extract` reads the Markdown under each path, cuts it into passages, and asks the model about each passage it has not asked about before. `--jobs N` keeps N questions in flight:

```
$ casper extract --jobs 4 ~/notes ~/Code/nerv-linux/handbook
57 documents, 1397 passages, 1594 questions (1 effects to propose claims about); model qwen 2d69666c0a6b, vocabulary code 734409385522
```

It then prints what it asked, how long the model took, and what the answers made, and `casper check` holds each fact to what the code says. Run it again after editing a document and it asks only about the passages that changed; a document removed takes its facts with it.

## Proposed claims and identities

Where [Experiments](../machine/experiments.md) has effects recorded, Casper also asks of each passage that names a setting which effect it says the setting is required for. A proposal is not a claim until you adopt it:

```
$ magi range casper/live/proposals
$ balthasar claim --from casper/live/proposals 'setting-required-for(kernelcore=16G, context-creation-under-load)'
```

balthasar shows the claim and the passages it was read from, and asks before recording it as yours, unverified.

`casper same` asks, for each rule of `magi graph same code.same/`, which definition in one tree a name the other uses and defines nowhere is. A match goes among the proposals that `magi graph same code.same/ ask` shows, marked `candidate:casper:MODEL`, and joins nothing until you answer `yes`.

## A new model, or a new vocabulary

What Casper makes is kept in two copies, and readers see one, `casper/live/`. A run with another model or another vocabulary makes the other copy beside it. `casper diff` shows what would change, and `casper promote` makes it the one readers see, all at once; `casper promote` again switches back. A new vocabulary asks its questions again; a new version of Casper reads the answers already kept, with no model.

## Reference

| command | |
| --- | --- |
| `casper model add NAME --endpoint URL --served ID --manifest FILE\|-` | a model, by its files, and whether its endpoint holds answers to a schema |
| `casper model list` | the models |
| `casper vocab add NAME FILE` | a vocabulary; the newest of a name is used |
| `casper extract [--jobs N] [--max N] PATH...` | ask about every passage of the Markdown under PATH |
| `casper same` | ask which definition a name used and defined nowhere is |
| `casper check` | each fact held to what the code says |
| `casper status` | the models, the answers kept, the two copies |
| `casper diff`, `casper promote` | compare the copy beside the live one, and switch to it |
| `magi range casper/live/facts` | the facts, each with the answers and passages it was read from |
| `balthasar claim --from casper/live/proposals CLAIM` | adopt a proposed claim |

`--model` and `--vocab` choose another than the one added last. `tldr casper` has the commands you use most.
