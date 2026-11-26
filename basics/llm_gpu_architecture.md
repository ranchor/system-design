# GPU Architecture, Seen as a Distributed System

> **TL;DR** - A GPU is a small cluster on one chip: many compute units (**SMs**), a little very fast local memory (**SRAM**) on each, and one large, slower shared memory (**HBM**). LLM serving is mostly about moving bytes between these. Outside the chip the same picture repeats: **NVLink** inside a server, then a slower **network** between servers.
> See [Inference basics](llm_inference_basics.md), [Metrics and roofline](llm_metrics_roofline.md), [Parallelism](llm_parallelism.md).

## 1. Why a GPU at all
- An LLM is mostly **matrix multiplication**: millions of small, independent multiply-and-add operations.
- A **CPU** has a few clever cores. Good at branching logic.
- A **GPU** has thousands of simple arithmetic lanes. Good at doing the same operation on a lot of data.
- In serving, the CPU is the manager (tokenize, schedule, stream) and the GPU is the factory.

## 2. Inside one chip

![](../resources/basics/llm/gpu_chip.svg)

| Part | Plain words | Closest distributed-systems idea |
|---|---|---|
| **SM** (streaming multiprocessor) | One compute unit; an H100 SXM has about 132 | Worker node |
| **Tensor core** | Special circuit in each SM that multiplies small matrices very fast | A hardware accelerator inside the worker |
| **SRAM** (shared memory, L1) | Tiny, very fast scratch space private to one SM | Worker's local RAM |
| **L2 cache** (50 MB) | Shared, managed by hardware | Shared read-through cache |
| **HBM** (80 GB) | GPU's main memory; holds weights and KV cache | Shared database |
| **Command processor** | Receives work from the CPU | Job dispatcher |
| **Kernel** | One function launched on the GPU | A job split into many tasks |
| **Thread block** | A group of threads that runs on one SM | A task pinned to one worker |

**What happens on one kernel launch**
1. The CPU sends "run this function" (about 5-10 microseconds of overhead each).
2. The GPU splits it into thread blocks and spreads them over SMs.
3. Each SM loads a **tile** (a small piece of the matrices) from HBM into SRAM.
4. Tensor cores multiply the tile.
5. Results go back to HBM.

This is map-reduce in miniature: partition, compute locally, write back.

## 3. The memory ladder

![](../resources/basics/llm/gpu_memory_ladder.svg)

- Going down the ladder, memory gets **bigger and slower**.
- Math can be very fast while data arrives slowly. Then the SMs sit **idle**, waiting.
- Example: reading all weights of a 70B FP16 model (140 GB) at 3.35 TB/s takes about **42 ms**. That is the floor for one decode step on one such memory system, however fast the math is.

## 4. One server, then many

![](../resources/basics/llm/gpu_cluster.svg)

| Link | Bandwidth (about) | Latency (about) | Used for |
|---|---|---|---|
| HBM inside a GPU | 3.35 TB/s | - | Weights, KV cache |
| NVLink (H100) | 900 GB/s per GPU, both directions together | ~100 ns | Tensor and expert parallelism |
| PCIe Gen5 x16 | 128 GB/s, both directions together | ~1 us | CPU to GPU, KV offload |
| InfiniBand NDR | 50 GB/s per port | 1-2 us | Between servers |
| RoCE v2 (Ethernet) | 25-50 GB/s per port | 2-5 us | Between servers |

**Rule:** the more often two parts must talk, the closer they must be.

## 5. The collectives (group messages between GPUs)

| Operation | What it does | Where you see it |
|---|---|---|
| **All-reduce** | Everyone adds their partial results; everyone gets the total | Tensor parallelism, twice per layer |
| **All-gather** | Everyone gets everyone's piece | Combining shards |
| **All-to-all** | Everyone sends a different piece to everyone (a shuffle) | Mixture-of-experts routing |
| **Point-to-point** | A sends to B | Pipeline stages, KV transfer |

```
all-reduce:   GPU0: 1   GPU1: 2   GPU2: 3   GPU3: 4
              after: every GPU holds 10
all-to-all:   GPU0 holds [a0 a1], GPU1 holds [b0 b1]
              after: GPU0 holds [a0 b0], GPU1 holds [a1 b1]
```

## 6. Distributed-systems view in one table

| Concern | On GPUs |
|---|---|
| **Data locality** | Keep data in SRAM; fuse operations so results do not round-trip to HBM ([Kernels](llm_attention_kernels.md)) |
| **Partitioning** | Split matrices (TP), layers (PP), experts (EP), sequence (CP) |
| **Replication** | Whole model copies behind a router (DP) |
| **Failure domain** | A parallel group fails together; one dead GPU stops its group |
| **Stragglers** | A collective is only as fast as the slowest GPU |
| **Capacity** | HBM size caps weights plus concurrent KV |
| **Backpressure** | Admission control when KV memory is nearly full |
| **Scheduling** | All GPUs of a group are scheduled together (gang scheduling) |
| **Cold start** | Loading 140 GB from a 7 GB/s SSD takes about 20 seconds before any other warm-up |

## 7. Generations and other chips

| System | Memory per GPU or system | Notes |
|---|---|---|
| H100 SXM | 80 GB, ~3.35 TB/s | The reference chip in these notes; ~989 TFLOPS FP16, ~1,979 FP8 |
| H200 | 141 GB, ~4.8 TB/s | Same compute die as H100, more and faster memory, so decode benefits |
| GB200 NVL72 (Blackwell) | 72 GPUs, up to 13.4 TB HBM3e in one NVLink domain | A rack acts like one big scale-up system; adds FP4 |
| AMD MI300X | 192 GB | Infinity Fabric between GPUs |
| Google TPU | Large pods | Chips connected in a torus network |
| AWS Trainium / Inferentia | - | NeuronLink between chips |

Figures come from vendor pages and change by product variant. Check the current datasheet before sizing real hardware.

## 8. Sizing example
70B model, FP16, 8 x H100:
- Total HBM: 640 GB. Weights: 140 GB, so about 17.5 GB per GPU with TP=8.
- Left per GPU: about 62 GB for KV cache and activations.
- KV per token for the whole model: about 328 KB. Roughly 500 GB / 328 KB is about **1.5 million tokens** cached across the server, before activations and safety margin.

## Interview follow-ups
- *"Why is a GPU often idle although it shows 100% utilization?"* That counter says a kernel is running, not that tensor cores are busy. In decode, they mostly wait for memory.
- *"Why keep tensor parallelism inside one server?"* It communicates twice in every layer, and the network is far slower than NVLink.
- *"What limits how many users fit?"* HBM left after weights, because each user needs KV cache.

# References
* [LLM Inference Illustrated, ch. 3 and 7 (Ted Kyi, CC BY-NC-SA 4.0)](https://tedkyi.github.io/llm-inference/)
* [NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
* [NVIDIA GB200 NVL72](https://www.nvidia.com/en-us/data-center/gb200-nvl72/)
* [How to Scale Your Model (Google DeepMind)](https://jax-ml.github.io/scaling-book)
* [Inference Engineering, ch. 3 Hardware (Philip Kiely)](https://www.baseten.co/inference-engineering/llms.txt)
