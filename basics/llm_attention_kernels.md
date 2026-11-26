# Fast Kernels: FlashAttention, Fusion, CUDA Graphs, Compilation

> **TL;DR** - The same math can run much faster if it **moves less data** and **asks the CPU less often**. FlashAttention keeps attention inside fast on-chip memory, fusion merges operations, CUDA graphs replay a whole step with one command.
> See [GPU architecture](llm_gpu_architecture.md), [Transformer](llm_transformer_internals.md).

A **kernel** is one function that runs on the GPU.

## 1. The problem with plain attention
- It builds an S x S table of scores for every head.
- 4,096 tokens: about **16.7 million** scores per head.
- Written to HBM, read back for softmax, written again, read again.

## 2. FlashAttention

![](../resources/basics/llm/flash_attention.svg)

- Cut the work into **tiles** that fit in SRAM.
- Compute scores, softmax and the weighted sum for one tile, keep a running result ("online softmax"), then take the next tile.
- The big score table is never stored. The answer is still **exact**.
- It does a bit *more* math and still finishes sooner, because memory traffic was the limit.

**Running softmax, in miniature:** to average numbers you cannot hold at once, keep a running total and a running count. Online softmax keeps the running maximum and running sum in the same spirit, and rescales when a new maximum shows up.

| Version | Main change |
|---|---|
| v1 | Tiling |
| v2 | Better loop order and GPU occupancy, about 2x v1 |
| v3 | Uses H100 features: some thread groups load while others compute; FP8 |
| v4 | Tuned for Blackwell |

**Decode is different:** one query token against a long cache leaves most SMs idle. **Flash-Decoding** splits the cached keys across SMs and combines the partial results (map, then reduce).

## 3. Kernel fusion
```
before:  [QKV x]--HBM-->[add bias]--HBM-->[rotate position]--HBM--> ...
after:   [QKV x + bias + rotate]  one kernel, data stays in registers/SRAM
```
Each removed round trip is saved in every one of 80 layers.

## 4. CUDA graphs
- Each kernel launch costs the CPU about 5-10 microseconds. A decode step launches hundreds.
- A **graph** records the sequence once, then replays it with one command.
- Limit: shapes must be fixed. Engines keep graphs for common batch sizes and **pad** to the next one.

```
batch of 13 running -> use the graph recorded for 16 -> 3 empty slots, still faster
```

## 5. Compilers
| Option | Speed | Flexibility | Notes |
|---|---|---|---|
| Eager Python | slowest | highest | Run op by op |
| `torch.compile` | middle | good | Traces and fuses automatically |
| TensorRT-LLM engine | fastest | lowest | Longer build, NVIDIA only |

## 6. What this changes for system design
- Better kernels lower **TTFT** and **TPOT**. They do not by themselves add KV memory.
- Compiled graphs make **variable shapes** expensive, which is one reason schedulers use fixed token budgets and size buckets.
- Compilation adds **start-up time**, which matters for autoscaling.

# References
* [FlashAttention](https://arxiv.org/abs/2205.14135), [FlashAttention-2](https://arxiv.org/abs/2307.08691)
* [LLM Inference Illustrated, ch. 6 (Ted Kyi)](https://tedkyi.github.io/llm-inference/)
