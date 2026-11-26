# Measuring LLM Inference: Metrics, Roofline, Back-of-Envelope

> **TL;DR** - Measure what users feel (**TTFT**, **TPOT**), what you sell (**goodput**), and what limits you (**compute** or **memory bandwidth**). The **roofline** tells you which limit applies, and that tells you which optimizations can possibly help.
> See [Inference basics](llm_inference_basics.md), [GPU architecture](llm_gpu_architecture.md), [Estimation](back_of_envelope_estimation.md).

## 1. Latency
```
request in           first token                                   last token
   |------- TTFT ------->|--TPOT--|--TPOT--|--TPOT--|--TPOT--|--TPOT-->|
   queue + prefill                    decode, one token per gap
```
**End to end = TTFT + (output tokens - 1) x TPOT**

Example: TTFT 600 ms, TPOT 40 ms, 500 tokens: 0.6 + 499 x 0.04 = **20.6 s**. Output length dominates.

## 2. Throughput, goodput, cost
| Metric | Meaning | Trap |
|---|---|---|
| Tokens per second | Total output rate | Can be high while users suffer |
| Requests per second / minute | Depends heavily on request size | Not comparable across workloads |
| **Goodput** | Requests that met the latency targets | The number to optimize |
| Cost per 1M tokens | GPU cost divided by tokens | Input and output cost different amounts |
| P99 TTFT / TPOT | Slow tail | A fine median can hide a very slow tail |

## 3. Capacity and health
- **Concurrency:** how many sequences fit; usually set by KV memory.
- **Preemption rate:** how often a request is paused because memory ran out.
- **KV cache hit rate:** share of prompt tokens you did not have to recompute.
- **Queue depth and oldest wait:** the earliest warning of overload.
- **MFU** (math rate achieved / peak) matters for prefill. **MBU** (memory bandwidth achieved / peak) matters for decode.

## 4. Workload shapes
| Input / output | Example | What hurts |
|---|---|---|
| short / short | Classification | Overhead per request |
| short / long | Writing an essay | Decode speed (TPOT) |
| long / short | RAG, summarizing | Prefill (TTFT) |
| long / long | Coding agent | Everything: compute and memory |

Also ask: **online** (latency targets) or **batch** (cheapest tokens)? Smooth or bursty arrivals?

## 5. The roofline
**Arithmetic intensity** = math operations / bytes read from memory.

![](../resources/basics/llm/roofline.svg)

- Low intensity: you wait for **memory**. Fix by moving fewer bytes, or by doing more work per byte read (batching).
- High intensity: you wait for **math**. Fix by doing less math, or using faster number formats.
- **Ridge point** = peak math / peak bandwidth. H100 FP16: 989 TFLOPS / 3.35 TB/s = about **295 FLOP per byte**.

Kitchen analogy: the cook is the compute, the pantry door is memory bandwidth. If each trip fetches one onion, the cook waits. Cook 32 dishes from the same trip and the cook is finally busy.

## 6. Back-of-envelope, step by step (70B, FP16, one H100 equivalent)

**Prefill of 4,096 tokens**
- Math: about 2 x parameters x tokens = 2 x 70e9 x 4096 = **573 TFLOP**
- At peak: 573 / 989 = **0.58 s**. At a realistic 50-70% of peak: **0.8 - 1.2 s**

**Decode, one request**
- Must read 140 GB of weights per token
- 140 GB / 3.35 TB/s = **42 ms**, so at most about 24 tokens/s

**Decode with batch 32**
- Same weight read serves 32 tokens: about 32 x 24 = **766 tokens/s** in total
- Step time stays near 42 ms while KV reads are small compared with weights

| Batch | FLOP per byte | Limit |
|---|---|---|
| 1 | ~1 | memory |
| 32 | ~32 | memory |
| 295 | ~295 | ridge |
| 512 | ~512 | compute |

**Can you reach the ridge?** Weights of 140 GB do not even fit one 80 GB card, so real setups use several GPUs, and KV memory usually caps the batch well before 295.

(A one-GPU number for a 140 GB model is a thought experiment that keeps the arithmetic simple.)

## 7. Which technique helps which phase
| Technique | Prefill | Decode |
|---|---|---|
| Less math (pruning, sliding window, MoE) | strong | some |
| Fewer bytes (quantized weights and KV) | some | strong |
| Batching | little | strong |
| Prefix caching | strong | none |
| Speculative decoding | none | strong at low load |
| More GPUs per request (TP) | strong | until communication dominates |

## 8. Benchmarking properly
- Use your real mix of input and output lengths; uniform 512 in / 128 out misleads.
- Use realistic arrival patterns (bursts), not one-at-a-time.
- Report percentiles, goodput and quality, not only tokens per second.
- Warm up first; say whether the prefix cache was cold or warm.

## Interview follow-ups
- *"Why does batching help decode but not prefill?"* Decode is starved for bytes; prefill is already starved for math.
- *"TPOT is too high. What first?"* Check for prefill interference, then batch size, then quantization.

# References
* [LLM Inference Illustrated, ch. 3 (Ted Kyi)](https://tedkyi.github.io/llm-inference/)
* [How to Scale Your Model: rooflines](https://jax-ml.github.io/scaling-book/roofline)
