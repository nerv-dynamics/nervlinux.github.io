# AI development

Running a language model on the machine with S2 and talking to it through OpenAI's API from any program, and PyTorch and CUDA in a container.

## Synopsis

After reading this chapter, you will know:

- what S2 is, and which models are published for it
- how to fetch a model, prepare it for this GPU, and watch the engine on its dashboard
- how to serve a model through OpenAI's API to any program, and across several GPUs
- where PyTorch and CUDA programs run

Before reading it, you should know:

- how the GPU is shared and reached: [The GPU](compute-fabric.md)
- how to run a container: [Containers](containers.md)

## Why it works this way

A language model is usually run by a server that brings its own copy of the GPU's runtime and takes the whole device for itself. S2 is a program on the GPU like any other, reached through the operating system, so it shares the GPU with everything else, shows up in `axon` beside it, and can reach a GPU in another machine as easily as this one.

It is built for the machine it runs on. A model is published already converted for the GB10, checked byte for byte when it arrives, and laid out once for this GPU before it first runs, so every run after starts from a plan rather than from guesses.

And it speaks the API programs already know. Anything written for OpenAI's API talks to S2 on this machine instead, with nothing changed but the address.

## S2

S2 is Nerv's inference engine. It runs a model on the GPU, reached through the compute fabric like any other program, and serves it to any number of programs at once: batched prefill and decode, speculative decoding with a drafter, a prefix cache that resumes a conversation where its last turn left off, and sampling on the device. It ships as one package:

```
$ doas dnf install nerv-s2
```

`s2 --help` lists every command, and `tldr s2` shows the ones you use most.

## The published models

Two models are published for S2, on Hugging Face, each converted for the GB10 and paired with a drafter. `s2 pull` lists them, and which are already here:

```
$ s2 pull
qwen3.8-27b                18.3 GB  Qwen3.8-27B in NVFP4, with the Inco DFlash2 drafter
qwen3.8-flash-next         72.3 GB  Qwen3.8-Flash-Next (125B MoE) in NVFP4, with PixelML's DFlash drafter
```

`qwen3.8-27b` is the dense model and the quicker download. `qwen3.8-flash-next` is a mixture of experts with 125 billion parameters, which fits on one GB10 because NVFP4 stores each weight in four bits.

## Fetching a model

```
$ s2 pull qwen3.8-27b
```

The files go into the model store, `~/.local/share/s2/models`. Each is checked against the SHA-256 that the `nerv-s2` package records for it, so a file is kept only if it is exactly the one published, whichever mirror it came from. An interrupted pull resumes where it stopped.

## Preparing a model for this GPU

```
$ s2 plan --model ~/.local/share/s2/models/Qwen3.8-27B-s2v9dp.s2w
```

A plan is the model laid out for this machine's GPU: every kernel launch, in order, at the shapes this model needs. Making one takes a few minutes of CPU, once per model, and it is kept in `~/.local/share/s2/plans` for every run after.

## The dashboard

`s2` on a terminal opens the dashboard: what the engine is running and how fast, its memory and its sessions, the models on disk, and a form that runs one. The form starts a model with OpenAI's API on this machine, ready for a client.

`s2 tcp:HOST:PORT` watches an engine running somewhere else.

## Serving a model

`s2 serve` runs the engine without the dashboard, and `--openai` serves OpenAI's chat completions API from inside it:

```
$ s2 serve --model ~/.local/share/s2/models/Qwen3.8-27B-s2v9dp.s2w \
    --draft ~/.local/share/s2/models/Qwen3.8-27B-dflash2-inco.s2w \
    --openai 127.0.0.1:8000
```

Any program that speaks OpenAI's API can use it, pointed at `http://127.0.0.1:8000/v1`:

```
$ curl -s http://127.0.0.1:8000/v1/chat/completions \
    -H 'Content-Type: application/json' \
    -d '{"messages": [{"role": "user", "content": "Name three Unix signals."}]}'
```

An answer without `max_tokens` ends at the model's end of turn or where its context does, as OpenAI's own API behaves.

`--positions N` bounds the context the engine will hold, and `--sessions N` how many conversations it serves at once. The drafter is optional; with it, the engine drafts several tokens ahead and the model checks them in one step, which makes decoding faster without changing the answer.

### One model across several GPUs

A model too slow on one GPU, or too large for it, can run across this machine's GPU and other machines' in the fleet. The model is cut into parts by heads and columns, one part per GPU, and the parts are joined after every layer through the compute fabric's NCCL; the drafter is cut the same way. It samples exactly as the whole model does. Make a plan for that many parts, then name the other machines as `axon run --on` names them:

```
$ s2 plan --model ~/.local/share/s2/models/Qwen3.8-27B-s2v9dp.s2w \
    --draft ~/.local/share/s2/models/Qwen3.8-27B-dflash2-inco.s2w --ranks 2
$ s2 serve --model ~/.local/share/s2/models/Qwen3.8-27B-s2v9dp.s2w \
    --draft ~/.local/share/s2/models/Qwen3.8-27B-dflash2-inco.s2w \
    --peers gpu2 --openai 127.0.0.1:8000
```

A plan for several parts is kept beside the one-GPU plan, and `serve` takes the one for itself and its peers.

A dense model splits this way today; a mixture of experts, split by its experts, is on the roadmap.

Every step crosses between the machines twice per layer, so this pays only over a direct link between them. Two GB10s joined by their ConnectX ports decode Qwen3.8-27B with its drafter at 77.7 tokens a second, against 45.9 on one of them.

`s2 catalog` prints, as JSON, the models, drafters and plans this machine has and the GPUs it can reach, for scripts.

## PyTorch and CUDA

PyTorch, and anything else built on the CUDA runtime, runs in a container with the machine's GPU. [The GPU in a container](containers.md#the-gpu-in-a-container) shows PyTorch's own CUDA build training on it.

## Reference

| command | what it does |
| --- | --- |
| `s2` | opens the dashboard |
| `s2 tcp:HOST:PORT` | watches an engine running somewhere else |
| `s2 pull`, `s2 pull MODEL` | lists the published models, or fetches one |
| `s2 plan --model FILE` | prepares a model for this GPU; `--ranks N` for N GPUs |
| `s2 serve --model FILE --openai ADDRESS` | serves a model through OpenAI's API |
| `s2 serve … --draft FILE` | adds a drafter, for faster decoding |
| `s2 serve … --peers MACHINE…` | runs the model across this GPU and those machines' |
| `s2 serve … --positions N`, `--sessions N` | bounds the context, and the conversations served at once |
| `s2 catalog` | the models, drafters, plans and reachable GPUs, as JSON |

`s2 --help` lists every command, and `tldr s2` shows the ones you use most.
