<h1 align="center">Infrafy</h1>

<p align="center">AI infrastructure in interview questions, with seven chapters on LLM inference.</p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

## Start with a question

> **Where does the first output token come from?**
> In a typical autoregressive language model, prefill produces logits at the last prompt position, and the sampler uses them to select the first output token.

Each question has a one-sentence answer. The chapters are written in Chinese. To follow a request through an inference engine, start at chapter 07 and work through KV caching, batching, multi-GPU execution, and latency diagnosis.

## Infrastructure and training

- [01 · Hardware & interconnects](01-hardware-and-interconnects.md)
- [02 · Operators & compilers](02-operators-and-compilers.md)
- [03 · Distributed computing](03-distributed-computing.md)
- [04 · Clusters & scheduling](04-clusters-and-scheduling.md)
- [05 · Data & storage](05-data-and-storage.md)
- [06 · Training systems](06-training-systems.md)

## LLM inference

- [07 · Inference execution](07-inference-execution.md)
- [08 · Attention & KV cache](08-attention-and-kv-cache.md)
- [09 · Quantization & inference acceleration](09-quantization-and-inference-acceleration.md)
- [10 · Request scheduling & batching](10-request-scheduling-and-batching.md)
- [11 · Distributed inference](11-distributed-inference.md)
- [12 · Inference framework internals](12-inference-frameworks.md)
- [13 · Inference benchmarking & profiling](13-inference-benchmarking-and-profiling.md)

## Model delivery and operations

- [14 · ML platforms & operations](14-ml-platforms-and-operations.md)

## Contribute a question

Open an issue with a question from an interview or a system you have worked on, or send a pull request to the relevant chapter. Focus on one mechanism and explain it in one sentence. For framework-specific answers, link to the source at the version you describe.

[Apache 2.0 license](LICENSE)
