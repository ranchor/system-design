# How the Model Works (Decoder-Only Transformer, for Engineers)

> **TL;DR** - An LLM takes token ids, turns each into a vector, pushes the vectors through a stack of identical-looking layers (each with **attention** and a **feed-forward network**), and outputs a score for every possible next token. Attention is where tokens read each other, and it is why the **KV cache** exists.
> See [Inference basics](llm_inference_basics.md), [KV cache](kv_cache_prefix_caching.md), [Kernels](llm_attention_kernels.md).

![](../resources/basics/llm/transformer_path.svg)

## 1. Words to know
| Word | Meaning |
|---|---|
| **Token** | A piece of text with an id, often part of a word |
| **Vector / embedding** | A list of numbers that stands for a token (8192 numbers in Llama 3 70B) |
| **Weights** | The learned numbers in the model. Fixed while serving |
| **Layer** | One block of computation; the 70B model has 80, each with its own weights |
| **Logits** | One raw score per vocabulary entry (128,000 here) |
| **S** | Number of tokens in the sequence |
| **D** | Size of each token vector |

## 2. Shapes along the way
```
token ids        (S)
embeddings       (S, D)        = (S, 8192)
after 80 layers  (S, D)        shape never changes inside the stack
logits           (S, 128000)   only the last row is needed to pick the next token
```

## 3. Attention with a tiny example
Each token makes three vectors by multiplying with three weight matrices:
- **Query (q)**: what am I looking for?
- **Key (k)**: what do I offer?
- **Value (v)**: what I pass on if you pick me.

Toy numbers with vectors of size 2. The current token is "sat":

```
q(sat) = [1, 0]
k(The) = [0.1, 0.9]   v(The) = [1, 1]
k(cat) = [0.9, 0.2]   v(cat) = [5, 0]
k(sat) = [0.3, 0.3]   v(sat) = [0, 2]

1. score = q . k          The 0.1    cat 0.9    sat 0.3
2. softmax (make them sum to 1, divide by sqrt(2) first)
                           The 0.26   cat 0.45   sat 0.29  (rounded)
3. output = weighted sum of v
   0.26*[1,1] + 0.45*[5,0] + 0.29*[0,2]  =  [2.51, 0.84]
```
"sat" mostly took information from "cat".

## 4. The causal mask
A token may look only backwards.

```
           looks at ->  The  cat  sat
   The                  yes  no   no
   cat                  yes  yes  no
   sat                  yes  yes  yes
```
This is why all prompt tokens can be processed **at the same time** during prefill: the text is already known and the mask stops any peeking.

## 5. Many heads
Instead of one big attention, the model runs several smaller ones in parallel (**heads**). Llama 3 70B: 64 query heads of size 128 (64 x 128 = 8192). Each head can track a different kind of relationship.

## 6. The feed-forward network (FFN)
- Works on **each token alone**: widen the vector, apply a non-linear function, narrow it again.
- Modern models use a gated form (**SwiGLU**).
- It holds about **two thirds of the weights** in a dense model.

**Mixture of Experts (MoE):** replace one FFN with many "experts" plus a small router. Each token uses only a few.

```
token -> router -> picks expert 2 and expert 5 -> combine their outputs
```
Memory stays that of the whole model, compute per token falls to that of the chosen experts. Example: Mixtral 8x7B has about 47B parameters but uses about 13B per token.

## 7. Position information
Attention alone does not know word order. Common fixes: sinusoidal or learned position vectors, **RoPE** (rotate q and k by an angle that depends on position; used by Llama), ALiBi.

## 8. Other parts
- **Residual connection:** add the layer's input to its output, so information is not lost across 80 layers.
- **Normalization (RMSNorm):** keeps numbers in a stable range.
- **LM head:** turns the final vector into 128,000 scores.
- **Sampling:** greedy (take the top), temperature (flatter or sharper), top-k, top-p. Cheap compared with the model pass.

## 9. Why a KV cache
To produce the next token, attention needs k and v of **all earlier tokens**.

```
without cache: step 4 recomputes k,v for tokens 1,2,3,4
with cache:    step 4 computes k,v for token 4 only, reads 1,2,3 from memory
```
Size per token = 2 (k and v) x layers x KV heads x head size x bytes.
Llama 3 70B in FP16: 2 x 80 x 8 x 128 x 2 = **327,680 bytes**. A 4,096-token request holds about 1.34 GB.

## 10. Where the numbers of a 70B model go
| Part | Per layer | Across 80 layers |
|---|---|---|
| Attention weights (textbook form, 4 x D x D) | ~268M | ~21.5B (less with grouped-query attention) |
| FFN weights (~8 x D x D) | ~537M | ~43B |

## Interview follow-ups
- *"What runs in parallel and what does not?"* Tokens within a layer: parallel. Layers: one after another. New tokens during decode: one after another.
- *"Why does long context cost so much?"* Attention compares tokens in pairs, so prefill work grows with the square of length, and KV memory grows linearly.
- *"Why is the query not cached?"* It is used once, by its own token.

# References
* [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
* [LLM Inference Illustrated, ch. 2 and appendix A (Ted Kyi)](https://tedkyi.github.io/llm-inference/)
* [DeepSeek-V3 Technical Report (MoE)](https://arxiv.org/abs/2412.19437)
