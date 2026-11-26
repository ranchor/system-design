# Making the Model Cheaper: Quantization, Distillation, Pruning, Efficient Attention

> **TL;DR** - Every decode step reads the weights, and every request holds KV cache. So shrink the **bytes per weight** (quantization), the **number of weights** (distillation, pruning), or the **KV per token** (attention design). Each can cost some quality, so test on your own tasks.
> See [Metrics and roofline](llm_metrics_roofline.md), [Quantization and speculation](speculative_decoding_quantization.md), [KV cache](kv_cache_prefix_caching.md).

## 1. Quantization: fewer bits per number

![](../resources/basics/llm/quantization_bytes.svg)

A number is stored as bits. FP = floating point, with a sign, an exponent (range) and a mantissa (precision).

| Type | Bits (sign + exponent + mantissa) | Note |
|---|---|---|
| FP32 | 1 + 8 + 23 | Training baseline |
| FP16 | 1 + 5 + 10 | Largest value about 65,504 |
| BF16 | 1 + 8 + 7 | Range of FP32, less precision |
| FP8 | E4M3 or E5M2 | E4M3 used for the forward pass |
| INT8 | integers -128..127 | Needs a scale factor |
| INT4 | integers -8..7 | Needs careful algorithms |
| FP4 | 1 + 2 + 1 | Newest GPUs |

**How integer quantization works**
```
real weights:  [-0.62, 0.10, 0.45, 1.27]
scale = 1.27 / 127 = 0.01
stored INT8:   [ -62,   10,   45,  127 ]
used again:    stored x scale
```
**The outlier problem:** add a weight of 12.7 and the scale becomes 0.1, so 0.10 is stored as 1 and fine detail is lost.
**Fix: finer groups.** One scale per channel or per block of 32 values. More scales to store, less error.

### What gets quantized
| Kind | Meaning | Mainly improves |
|---|---|---|
| Weight-only (W8, W4) | Stored small, expanded to FP16 for the math | Decode (fewer bytes) |
| Weight and activation (W8A8) | Math itself runs in 8 bits | Prefill too (faster tensor cores) |
| KV cache (FP8, INT8) | Cache entries stored small | Concurrency |

### When and how
- **PTQ** (after training): common. Uses a small calibration set.
- **QAT** (during training): better quality, more work.
- **GPTQ:** quantize layer by layer and correct the remaining weights to compensate.
- **AWQ:** find the weights that matter most (those hit by large activations) and protect their precision.
- **SmoothQuant:** move outlier difficulty from activations into weights.

**Caution:** halving bytes does not halve latency unless those bytes were the whole cost. A faster result can show *lower* MFU or MBU; latency is what counts.

## 2. Distillation: train a small student
```
big teacher --produces answers / probabilities--> small student learns to imitate
```
The serving system does not change at all. You get fewer bytes per step and often smaller KV. The cost is training effort.

## 3. Pruning: remove weights
| Kind | What is removed | On GPUs |
|---|---|---|
| Unstructured | Single weights set to zero | Little speedup: GPUs like dense blocks |
| 2:4 structured | 2 of every 4 values | Needs hardware support; limited use |
| Structured | Whole heads, layers, neurons | Real speedup: result is a smaller dense model |

## 4. Efficient attention: smaller KV
KV bytes grow with the number of **KV heads**.

```
MHA  (full)       q1 q2 q3 q4        each query head has its own k,v
                  kv1 kv2 kv3 kv4
GQA  (grouped)    q1 q2 | q3 q4      groups share
                   kv1  |  kv2       -> half the cache here
MQA  (one)        q1 q2 q3 q4        all share
                       kv            -> smallest, some quality loss
```
| Method | Idea |
|---|---|
| **GQA** | Used by Llama 3, Mistral, Gemma. 70B: 64 query heads, 8 KV heads = 8x smaller cache |
| **MLA** (DeepSeek) | Store a compressed latent, rebuild k and v when needed |
| **Cross-layer** | Neighbouring layers share k and v |
| **Sliding window** | Each token looks only at the last w tokens: cost S x w, not S x S |
| **Linear / state-space (Mamba)** | Fixed-size state instead of a growing cache; mainstream models still rely mostly on standard attention |

**Parallel attention and FFN blocks** (PaLM style): same total math, shorter chain of dependencies per layer.

## 5. Tokenizer and vocabulary
- Fewer tokens for the same text means **fewer decode steps**.
- A bigger vocabulary (32K to 128K) can cut token counts by roughly 10-20%.
- Cost: bigger embedding table and output layer.

## 6. Decision guide
| Need | Try |
|---|---|
| Cheaper decode quickly | FP8 or INT8 weights |
| More users per GPU | Quantized KV, or a model with GQA / MLA |
| Faster prefill | Weight and activation quantization |
| Much cheaper for easy traffic | Distilled small model plus routing |

## Interview follow-ups
- *"Which model change helps concurrency most?"* Anything that shrinks KV per token.
- *"How do you validate quantization?"* Task evaluations (code, math, tool calls, long context) with the unquantized model as baseline.

# References
* [GPTQ](https://arxiv.org/abs/2210.17323), [AWQ](https://arxiv.org/abs/2306.00978), [SmoothQuant](https://arxiv.org/abs/2211.10438)
* [GQA](https://arxiv.org/abs/2305.13245), [DeepSeek-V2 (MLA)](https://arxiv.org/abs/2405.04434)
* [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
* [LLM Inference Illustrated, ch. 4 (Ted Kyi)](https://tedkyi.github.io/llm-inference/)
