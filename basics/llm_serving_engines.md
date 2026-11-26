# Serving Engines and Production Operations

> **TL;DR** - An **engine** (vLLM, SGLang, TensorRT-LLM) runs the model on a group of GPUs: batching, KV memory, kernels, parallelism. A **platform** around it handles routing, limits and scaling ([Serving platform](llm_serving_platform.md)). Most production pain is memory pressure and tail latency.

```mermaid
flowchart TB
  API["HTTP API server"] --> SCH["Scheduler: who runs this step"]
  SCH <--> MEM["KV block manager"]
  SCH --> W["Workers, one per GPU"]
  W --> K["Kernels + collectives"]
  W --> OUT["Sampler, detokenizer, stream"]
  OUT --> API
```

## 1. The three main engines
| | vLLM | SGLang | TensorRT-LLM |
|---|---|---|---|
| Known for | PagedAttention, wide hardware support | RadixAttention prefix reuse, structured programs | Compiled, NVIDIA-tuned speed |
| Prefix caching | Block hashes, on by default | Radix tree, token-level matching | Block hashes, full blocks only |
| Chunked prefill | On by default; decodes get the budget first | Supported | Supported with paged KV |
| Preemption | Swap if room, else recompute | Recompute | Default reserves enough memory to never evict |
| Hardware | NVIDIA, AMD, TPU, Intel and more | Mainly GPUs | NVIDIA only |
| Pick when | General default | Heavy shared prefixes, agents | Squeezing a fixed NVIDIA fleet |

Others: Hugging Face TGI (in maintenance mode), LMDeploy, DeepSpeed-Inference; llama.cpp and Ollama for local use. NVIDIA **Dynamo** and **llm-d** orchestrate engines across many nodes.

These projects change quickly. Check current docs before quoting a default.

## 2. Multi-LoRA: many fine-tunes, one base model
A **LoRA adapter** is a small add-on (tens of MB) to a frozen base model (tens of GB).

```
GPU memory: [ base model, loaded once ] [ adapter A ] [ adapter B ] [ adapter C ]
one batch:  req1 uses A, req2 uses C, req3 uses A  -> share the base-model math
```
Needs: route each request to its adapter, evict least-recently-used adapters, batch across adapters.

## 3. Routing across replicas and models
- Round-robin fails because requests differ hugely in cost.
- Balance on estimated tokens, queue depth, KV occupancy and prefix overlap.
- Route easy requests to a small model, hard ones to a large one.
- Match GPU type to workload (newest for interactive, older for batch).

## 4. Failure modes to name in an interview
| Failure | How it unfolds | Defence |
|---|---|---|
| **OOM cascade** | Long request, then preemption, recompute, missed targets, client retries, more load | Max length limits, admission control, watch preemption rate |
| **Head-of-line blocking** | One long prefill delays everyone | Chunked prefill, priorities |
| **Thundering herd** | A burst floods memory allocation | Queues, rate limits, backpressure, gradual ramp-up |
| **Cold cache after deploy** | Prefix hits vanish, prefill load jumps | Gradual rollout, warm common prefixes |
| **One GPU dies** | Its whole parallel group stops | Health checks, spare replicas, retry elsewhere |

**Degrade on purpose, in order:** shed low-priority requests, shrink max length or batch, route to a smaller model, turn off speculative decoding when memory is tight.

## 5. What to monitor
| Signal | Why |
|---|---|
| P50 and P99 TTFT, TPOT | User experience |
| Goodput | What you actually deliver |
| Queue depth, oldest wait | Early overload |
| KV occupancy, preemptions | Memory pressure |
| Prefix cache hit rate | Cost and TTFT |
| MFU / MBU | Misconfiguration |
| Errors, GPU health, collective stalls | Hardware trouble |

Typical tools: Prometheus, Grafana, OpenTelemetry. Load-test with a realistic length mix.

## 6. Other production features
- **Structured output** (JSON schema, grammar): mask out illegal tokens at each step (xgrammar and similar).
- **Multimodal:** a vision or audio encoder runs before prefill; cache encoder output.
- **Cancellation:** stop generating when the client leaves.
- **Rollouts:** version model, tokenizer and engine together; canary by quality and latency.

# References
* [vLLM docs](https://docs.vllm.ai/), [SGLang docs](https://docs.sglang.ai/), [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)
* [LoRA](https://arxiv.org/abs/2106.09685), [S-LoRA](https://arxiv.org/abs/2311.03285)
* [LLM Inference Illustrated, ch. 8 (Ted Kyi)](https://tedkyi.github.io/llm-inference/)
