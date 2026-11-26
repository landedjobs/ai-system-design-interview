# Numbers to know for AI system design

[Back to README](README.md) · [Answer framework](framework.md) · [All designs](README.md#the-15-designs)

Last checked: 17 Nov 2026

Interviewers do not expect exact figures. They expect you to know the order of magnitude, show the arithmetic, and say which assumption would change your design. Everything on this page is either an estimate (labeled as one) or a published spec or price (linked to the page it came from, with the date we checked it). Hardware specs come from vendor spec pages. Prices move every quarter, and sometimes every month, so treat every dollar figure as a snapshot and check current pricing before you quote it in a real design doc.

## Contents

- [Tokens and text](#tokens-and-text)
- [Time and rate conversions](#time-and-rate-conversions)
- [GPU specs](#gpu-specs)
- [Model weight memory](#model-weight-memory)
- [KV cache memory](#kv-cache-memory)
- [Prefill and decode speed](#prefill-and-decode-speed)
- [Serving benchmarks](#serving-benchmarks)
- [Embedding and index storage](#embedding-and-index-storage)
- [Latency of common calls](#latency-of-common-calls)
- [Current model speed](#current-model-speed)
- [Cost per million tokens](#cost-per-million-tokens)
- [Current API prices and context windows (checked 17 Nov 2026)](#current-api-prices-and-context-windows-checked-17-nov-2026)
- [Self-hosted cost per token](#self-hosted-cost-per-token)
- [Training and fine-tuning memory](#training-and-fine-tuning-memory)
- [Worked mini-examples](#worked-mini-examples)

## Tokens and text

| Unit | Rough size | Note |
|---|---|---|
| 1 token (English) | ~4 characters, ~0.75 words | BPE tokenizers. Code and non-English text use more tokens per word |
| 1 page of prose | ~500 words, ~650 to 700 tokens | Dense PDFs with tables run higher |
| 1 short chat turn | 20 to 100 tokens | User message |
| Typical RAG prompt | 2K to 8K tokens | 5 to 10 chunks plus instructions |
| Agent step with tool results | 5K to 50K tokens | Grows every step unless you trim or summarize |
| 1 minute of speech | ~150 words, ~200 tokens | Useful for voice agents |

These are rules of thumb. Tokenizers differ by vendor and by model generation. Anthropic's [Sonnet 5.5 page](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) (checked 17 Nov 2026) says its current tokenizer fits roughly 555K words in 1M tokens, versus about 750K words for its older models. That is ~0.56 words per token, not 0.75. Count tokens with the provider's own tokenizer before you size a budget.

## Time and rate conversions

| Fact | Value |
|---|---|
| Seconds per day | 86,400 (round to 100K for quick math) |
| 1M requests/day | ~12 per second average |
| 100M requests/day | ~1,150 per second average |
| Peak to average | Plan for 2x to 5x depending on time zones (estimate) |
| 99.9% availability | ~43 minutes of downtime per month |
| 99.99% availability | ~4.3 minutes per month |
| Requests in flight (Little's law) | arrival rate × time in system. 100 requests/s × 4 s = 400 concurrent |

## GPU specs

NVIDIA lists Tensor Core FLOPS "with sparsity". Dense is half of that, and dense is what you get on normal model weights, so the table shows dense. Round these in the interview. All checked 17 Nov 2026.

| GPU | HBM | Memory bandwidth | BF16 dense | FP8 dense | NVLink per GPU | Source |
|---|---|---|---|---|---|---|
| A100 80GB SXM | 80 GB | ~2.0 TB/s (2,039 GB/s) | ~312 TFLOPS | not supported | 600 GB/s | [NVIDIA A100](https://www.nvidia.com/en-us/data-center/a100/) |
| H100 SXM | 80 GB | ~3.35 TB/s | ~990 TFLOPS | ~1,980 TFLOPS | 900 GB/s | [NVIDIA H100](https://www.nvidia.com/en-us/data-center/h100/) |
| H200 SXM | 141 GB | ~4.8 TB/s | ~990 TFLOPS | ~1,980 TFLOPS | 900 GB/s | [NVIDIA H200](https://www.nvidia.com/en-us/data-center/h200/) |
| B200 (per GPU, derived) | ~180 GB | ~8 TB/s | ~2,250 TFLOPS | ~4,500 TFLOPS | 1.8 TB/s | [DGX B200](https://www.nvidia.com/en-us/data-center/dgx-b200/), [HGX](https://www.nvidia.com/en-us/data-center/hgx/) |
| L4 | 24 GB | ~0.3 TB/s | ~121 TFLOPS | ~242 TFLOPS | none (PCIe Gen4 x16, 64 GB/s) | [NVIDIA L4](https://www.nvidia.com/en-us/data-center/l4/) |

NVIDIA publishes B200 numbers per 8-GPU system, so the B200 row is our division by 8: 1,440 GB total memory and 64 TB/s total bandwidth on DGX B200, and 36 PFLOPS sparse BF16 (18 dense) and 72 PFLOPS sparse FP8 (36 dense) on HGX B200.

NVLink is 900 GB/s per GPU on H100 and H200 and 1.8 TB/s on B200. PCIe is an order of magnitude slower. That is why tensor parallelism stays inside one 8-GPU NVLink node. Real kernels reach 40 to 60% of peak FLOPs in prefill and 60 to 80% of peak bandwidth in decode. Those are estimates from common practice, not vendor figures. Measure your own stack.

## Model weight memory

Weights = parameters × bytes per parameter.

| Model size | BF16 (2 B) | FP8 / INT8 (1 B) | INT4 (~0.5 B) |
|---|---|---|---|
| 8B | ~16 GB | ~8 GB | ~4 to 5 GB |
| 70B | ~140 GB | ~70 GB | ~35 to 40 GB |
| 405B | ~810 GB | ~405 GB | ~200 to 230 GB |

A 70B model in BF16 does not fit on one 80 GB GPU. It needs 2 GPUs for weights alone and more for KV cache, so 4 is the usual minimum for real batch sizes. In FP8 it fits on 1 H200 or 2 H100s with room for cache, or on 1 B200 (~180 GB) with ~110 GB left for cache and overhead.

## KV cache memory

The formula to memorize:

```
KV bytes per token = 2 (K and V) × layers × KV heads × head dim × bytes per value
```

| Model (published config) | Layers | KV heads | Head dim | Per token, BF16 | 8K context | 128K context |
|---|---|---|---|---|---|---|
| Llama 3 8B | 32 | 8 | 128 | 128 KiB | 1 GiB | 16 GiB |
| Llama 3 70B | 80 | 8 | 128 | 320 KiB | 2.5 GiB | 40 GiB |
| Same 70B without GQA (64 KV heads) | 80 | 64 | 128 | 2.5 MiB | 20 GiB | 320 GiB |

Layer and KV head counts are from Table 3 of [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783). Head dim is model dimension / attention heads (4,096 / 32 and 8,192 / 64, both 128). The last row is why grouped-query attention exists. An FP8 KV cache halves every number.

**How many concurrent sequences fit?** On 4 × H100 (320 GB) serving a 70B model in BF16: 320 minus 140 for weights minus ~20 GB of overhead ≈ 160 GB for KV. At 2.5 GiB per 8K sequence, that is ~60 full-length sequences. Most requests are shorter than the max, and PagedAttention allocates by block instead of by max length, so real concurrency is several times higher. Say this out loud. It is the reason paged KV caches matter.

## Prefill and decode speed

**Prefill** (reading the prompt) is compute-bound.

```
Prefill FLOPs ≈ 2 × parameters × prompt tokens
```

70B model, 2,000-token prompt: 2 × 70e9 × 2,000 = 2.8e14 FLOPs. One H100 at ~50% of 990 TFLOPS ≈ 0.57 s. Split over 4 GPUs with tensor parallelism ≈ 0.15 to 0.2 s. These are estimates, and attention cost adds more at long context.

**Decode** (one token at a time) is memory-bandwidth bound at small batch sizes. Each step reads all weights.

```
Max tokens/s per sequence at batch 1 ≈ memory bandwidth / weight bytes
```

| Setup | Weight bytes | Bandwidth | Upper bound |
|---|---|---|---|
| 8B BF16, 1 × H100 | 16 GB | 3.35 TB/s | ~200 tok/s |
| 70B FP8, 2 × H100 | 70 GB | 6.7 TB/s | ~95 tok/s |
| 70B BF16, 4 × H100 | 140 GB | 13.4 TB/s | ~95 tok/s |
| 70B FP8, 1 × B200 | 70 GB | ~8 TB/s | ~115 tok/s |

Real numbers land at 50 to 80% of these bounds (estimate). Batching many sequences into one step reuses the same weight read, so aggregate throughput per GPU rises close to linearly with batch size until KV memory or compute runs out. That is the whole economics of LLM serving. See [design 06](designs/06-llm-inference-serving.md).

## Serving benchmarks

Published benchmarks are useful only with their workload attached. Keep each one's own definitions and do not move a number to a different model, GPU count or prompt shape.

| Benchmark | Workload | Result | Source |
|---|---|---|---|
| Modal LLM Engineer's Almanac | Llama 3.1 70B, FP8, 8 × H100 per replica, 1,024 input and 128 output tokens | vLLM and SGLang both ~17 requests/s per replica, untuned | [Modal](https://modal.com/llm-almanac/summary), written mid-2025, checked 17 Nov 2026 |
| GKE Inference Gateway (independent test by Principled Technologies, reported by Google) | Llama 3.1 8B Instruct, 8 × A100 40GB, shared-prefix workload | Prefix-aware routing: 7,169.21 output tok/s, mean TTFT 188.36 ms, mean inter-token latency 30.20 ms. Round-robin load balancer: 6,042.05 tok/s, 2,624.73 ms, 81.03 ms | [Google Cloud blog](https://cloud.google.com/blog/products/containers-kubernetes/gke-inference-gateway-prefix-caching-accelerates-ai-inference), June 2026, checked 17 Nov 2026 |

Turn the Modal number into tokens so you can reuse the method. 17 requests/s × 128 output tokens ≈ 2,180 output tok/s per 8-GPU replica, or ~270 per GPU. Prefill is 17 × 1,024 ≈ 17,400 input tok/s. With 128-token answers, most of the work is prefill. A chat workload with 500-token answers would give a very different requests/s on the same hardware.

The GKE numbers are aggregate throughput and means, not per-user speed or p99. They show that routing requests to the replica that already holds the prefix can cut TTFT by an order of magnitude when many requests share a prefix.

## Embedding and index storage

| Format | Bytes per vector (1,024 dims) | 1M vectors | 1B vectors |
|---|---|---|---|
| float32 | 4 KB | 4 GB | 4 TB |
| float16 | 2 KB | 2 GB | 2 TB |
| int8 scalar quantized | 1 KB | 1 GB | 1 TB |
| Product quantization (64 subvectors) | 64 B | 64 MB | 64 GB |
| Binary | 128 B | 128 MB | 128 GB |

Other dimensions scale linearly: 768 dims is 3 KB in float32, 1,536 dims is 6 KB.

HNSW graph links add roughly `2 × M × 4 bytes` per vector on the base layer. At M = 16 that is ~128 B, at M = 32 ~256 B. Upper layers add a few percent.

Quantized indexes lose some recall. The standard fix is to search the compressed index for the top few hundred and rescore with full-precision vectors.

**What it costs** (list prices, checked 17 Nov 2026):

| Item | Price | Source |
|---|---|---|
| OpenAI `text-embedding-3-small` | $0.02 per 1M tokens | [OpenAI pricing](https://developers.openai.com/api/docs/pricing) |
| OpenAI `text-embedding-3-large` | $0.13 per 1M tokens | [OpenAI pricing](https://developers.openai.com/api/docs/pricing) |
| Pinecone Standard storage | $0.33 per GB-month | [Pinecone pricing](https://www.pinecone.io/pricing/) |
| Pinecone Standard reads | $16 to $18 per 1M read units, by cloud and region | [Pinecone pricing](https://www.pinecone.io/pricing/) |
| Pinecone Standard writes | $4 to $4.50 per 1M write units, by cloud and region | [Pinecone pricing](https://www.pinecone.io/pricing/) |
| Pinecone Standard minimum | $50 per month | [Pinecone pricing](https://www.pinecone.io/pricing/) |

Read and write units are not queries. One query can use several read units, so do not price queries as "1 query = 1 unit" without checking how your index is billed. For a small app, the plan minimum may be the whole bill.

## Latency of common calls

Typical ranges seen in practice. These are estimates. Every provider and load level differs, so measure your own.

| Operation | p50 | p99 |
|---|---|---|
| Same-region network round trip | ~0.5 ms | 1 to 2 ms |
| Cross-continent round trip | 70 to 150 ms | 200+ ms |
| Redis or in-memory KV get | < 1 ms | 1 to 5 ms |
| HNSW search, one in-memory shard | 1 to 5 ms | 10 to 20 ms |
| Embedding API call, one short query | 20 to 100 ms | 200 to 500 ms |
| Cross-encoder rerank, 100 candidates on GPU | 30 to 100 ms | 150 to 300 ms |
| Hosted LLM time to first token, short prompt, no or low reasoning | 0.2 to 1 s | 2 to 10 s |
| Hosted LLM output speed | 30 to 200 tokens/s | drops under load |
| Reasoning model time to first answer token | seconds at low effort | minutes at max effort |
| Streaming ASR final transcript after end of speech | 100 to 300 ms | 500 ms+ |
| TTS time to first audio byte | 75 to 300 ms | 500 ms+ |

Two rules follow. First, an LLM call costs more latency than everything else in a non-voice request put together, so count LLM calls on the critical path. Second, the p99 of a hosted LLM is wide. Design timeouts, hedged requests and fallbacks around the p99, not the p50 ([design 07](designs/07-llm-gateway.md)).

## Current model speed

Snapshot from [Artificial Analysis](https://artificialanalysis.ai/methodology), checked 17 Nov 2026. Its definitions differ from the ones you might assume, so keep them:

- **Output speed** is output tokens per second including reasoning tokens, measured over the whole request, so it includes the wait for the first token. It is not pure decode speed of visible text.
- **Time to first answer token** includes thinking time. **TTFT** for a reasoning model is the first reasoning token.
- Figures average each endpoint's runs over the past 5 days, and the benchmark runs every 6 hours (per each model page). Prompt length and concurrency are not stated on the methodology page.

| Model (provider's own API) | Effort | Output speed | Time to first answer token | Source |
|---|---|---|---|---|
| GPT-6 Astra | low | 45 tok/s | 3.74 s | [page](https://artificialanalysis.ai/models/releases/gpt-6-astra) |
| GPT-6 Astra | max | 43 tok/s | 196.61 s | [page](https://artificialanalysis.ai/models/releases/gpt-6-astra) |
| Claude Sonnet 5.5 | low | 134 tok/s | 2.51 s | [page](https://artificialanalysis.ai/models/releases/claude-sonnet-5-5) |
| Claude Sonnet 5.5 | max | 147 tok/s | 282.87 s | [page](https://artificialanalysis.ai/models/releases/claude-sonnet-5-5) |
| Gemini 4 Hydrogen | low | 162 tok/s | 6.13 s | [page](https://artificialanalysis.ai/models/gemini-4-hydrogen) |
| Gemini 4 Hydrogen | xhigh | 173 tok/s | 44.85 s | [page](https://artificialanalysis.ai/models/gemini-4-hydrogen) |

The lesson is not the exact numbers, which change every few days. It is that the effort setting moves time to first answer by 10x to 100x while output speed barely moves. A max-effort setting that wins on a benchmark can be wrong for inline completion, support chat or voice. Benchmark the exact effort, prompt length and concurrency your product will use.

## Cost per million tokens

Rough price bands from the list prices in the [next section](#current-api-prices-and-context-windows-checked-17-nov-2026), grouped by price, not by quality. Checked 17 Nov 2026. They change often.

| Tier | Input, per 1M tokens | Output, per 1M tokens | Examples |
|---|---|---|---|
| Small and fast models | $0.10 to $0.75 | $0.50 to $4.50 | Claude Haiku 5.5, Gemini 3.5 Flash-Lite, GPT-5.4 mini |
| Mid-tier models | $0.75 to $2 | $3.75 to $10 | Gemini 3.8 Flash, Gemini 4 Hydrogen, Claude Sonnet 5.5, GPT-6.1 Sol |
| Frontier models | $4 to $10 (up to $20 at long context) | $20 to $50 (up to $75) | Claude Opus 5.5, Claude Fable 5.2, GPT-6 Astra |
| Embedding models | $0.02 to $0.13 | n/a | OpenAI text-embedding-3 small and large |

Patterns that hold across OpenAI, Anthropic and Google today:
- Output tokens cost 5x input tokens on most OpenAI, Anthropic and Google models (5x to 8x across the table below). Open-weights hosts often charge less of a gap.
- Cached input (prompt caching) is discounted 90 to 95%. OpenAI's [prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) says "up to 95%", and caching needs an identical prefix of at least 1,024 tokens on GPT-5.6 and later. Anthropic also charges for cache writes ($2.50 per 1M for a 5-minute write on Sonnet 5.5).
- Batch APIs are 50% off on all three.
- Long prompts can cost more per token. OpenAI charges 2x input and 1.5x output above 272K input tokens on GPT-6 Astra and GPT-6.1 Sol. Claude Haiku 5.5 costs 5x above 100K prompt tokens. Claude Sonnet and Opus 5.5 charge the same rate across the full 1M window.
- Reasoning models bill thinking tokens as output tokens, so a short answer can cost like a long one. Google's pricing page says this outright for Gemini 4 Hydrogen.

## Current API prices and context windows (checked 17 Nov 2026)

**Warning:** these prices change often, sometimes with a few weeks' notice. Gemini 3.8 Flash, for example, is listed to double on 1 Jan 2027. A price without its date, model, endpoint, processing mode (standard, batch, priority) and context tier is incomplete. Check the linked page before you use any number in a real design doc.

USD per 1M tokens, standard (not batch) global pricing.

| Provider | Model | Input | Cached input | Output | Context window | Max output | Source |
|---|---|---|---|---|---|---|---|
| OpenAI | GPT-6 Astra | $10 ($20 above 272K) | $1 ($2) | $50 ($75) | 1.05M | 128K | [pricing](https://developers.openai.com/api/docs/pricing), [models](https://developers.openai.com/api/docs/models) |
| OpenAI | GPT-6.1 Sol | $2 ($4 above 272K) | $0.10 ($0.20) | $10 ($15) | 1.05M | 128K | [pricing](https://developers.openai.com/api/docs/pricing), [model page](https://developers.openai.com/api/docs/models/gpt-6.1-sol) |
| OpenAI | GPT-5.4 mini | $0.75 | $0.075 | $4.50 | 400K | 128K | [pricing](https://developers.openai.com/api/docs/pricing), [model page](https://developers.openai.com/api/docs/models/gpt-5.4-mini) |
| Anthropic | Claude Opus 5.5 | $4 | $0.20 | $20 | 1M | 128K | [pricing](https://platform.claude.com/docs/en/about-claude/pricing), [models](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) |
| Anthropic | Claude Sonnet 5.5 | $2 | $0.10 | $10 | 1M | 128K | [pricing](https://platform.claude.com/docs/en/about-claude/pricing), [model page](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) |
| Anthropic | Claude Haiku 5.5 | $0.10 ($0.50 above 100K) | $0.01 ($0.05) | $0.50 ($2.50) | 1M | 128K | [pricing](https://platform.claude.com/docs/en/about-claude/pricing), [models](https://platform.claude.com/docs/en/models/sonnet-5-5/overview) |
| Google | Gemini 4 Hydrogen | $1.50 | $0.075 | $7.50 | 1,048,576 (input and output share it) | 65,536 default, more with long decode | [pricing](https://aistudio.google.com/docs/pricing), [model page](https://aistudio.google.com/docs/models/gemini-4-hydrogen) |
| Google | Gemini 3.8 Flash | $0.75 | $0.075 | $3.75 | 1,048,576 | 65,536 | [pricing](https://aistudio.google.com/docs/pricing), [model page](https://aistudio.google.com/docs/models/gemini-3.8-flash) |
| Google | Gemini 3.5 Flash-Lite | $0.30 | $0.03 | $2.50 | 1,048,576 | 65,536 | [pricing](https://aistudio.google.com/docs/pricing), [model page](https://aistudio.google.com/docs/models/gemini-3.5-flash-lite) |
| Together AI (open weights) | gpt-oss-120B | $0.15 | not listed | $0.60 | not checked | not checked | [pricing](https://www.together.ai/pricing) |
| Together AI (open weights) | Qwen3.5 9B | $0.17 | not listed | $0.25 | not checked | not checked | [pricing](https://www.together.ai/pricing) |

Notes:
- Figures in brackets are the long-context rates, which apply to the whole request once the prompt crosses the threshold.
- Anthropic's Opus 5.5 and Haiku 5.5 context and output limits come from the comparison table on the Sonnet 5.5 model page.
- Data residency costs extra: OpenAI lists a 10% uplift for regional processing on newer models, and Anthropic a 1.1x multiplier for US-only inference.
- A big context window is a ceiling, not a recommendation. A 1M-token prompt at Sonnet 5.5 rates costs $2 in input alone on every call that misses the cache.

## Self-hosted cost per token

```
$ per 1M tokens = GPU $ per hour / (aggregate tokens per second × 3,600) × 1,000,000
```

Example: one H100 at Lambda's on-demand rate of $4.69 per GPU-hour (8-GPU instance, checked 17 Nov 2026) serving an 8B model at 3,000 aggregate output tokens/s (an estimate; measure your own) gives 4.69 / (3,000 × 3,600) × 1e6 = 4.69 / 10,800 × 1,000 ≈ **$0.43 per 1M tokens**. At 30% average utilization the effective price is 0.434 / 0.3 ≈ $1.45. Compare a hosted 9B open-weights model at $0.25 per 1M output tokens on Together AI. Utilization is the number that decides whether self-hosting beats an API.

GPU rental prices, checked 17 Nov 2026 (USD per GPU-hour, before tax):

| Provider and offer | H100 | H200 | B200 | Source |
|---|---|---|---|---|
| Lambda instances, 8-GPU, on demand | $4.69 (SXM) | not listed | $7.69 | [Lambda pricing](https://lambda.com/pricing) |
| Lambda instances, 1-GPU, on demand | $4.89 (SXM), $3.79 (PCIe) | not listed | $7.99 | [Lambda pricing](https://lambda.com/pricing) |
| Together AI GPU clusters, on demand | $3.99 | $5.99 | $9.29 | [Together AI pricing](https://www.together.ai/pricing) |
| Together AI GPU clusters, preemptible | $1.99 | $2.99 | $4.65 | [Together AI pricing](https://www.together.ai/pricing) |

So the honest range for an H100-hour is about $2 (preemptible) to $5 (on demand), and the GPU variant (SXM or PCIe) and commitment length change it. A B200 runs about 1.7x to 2.3x an H100 on these lists. For a monthly figure, multiply by ~730 hours: one B200 at $7.69 is 7.69 × 730 ≈ $5,600 per month.

## Training and fine-tuning memory

| Method | Memory per parameter (rough) | 8B model | 70B model |
|---|---|---|---|
| Full fine-tune, mixed precision Adam | ~16 bytes (weights, grads, fp32 master, 2 Adam states) | ~128 GB | ~1.1 TB |
| LoRA on BF16 base | ~2 bytes + small adapter states | ~16 to 20 GB | ~140 to 160 GB |
| QLoRA on 4-bit base | ~0.5 to 0.6 bytes + adapter states | ~6 to 10 GB | ~40 to 48 GB |

Activations come on top and depend on sequence length and batch size. Gradient checkpointing trades ~30% more compute for much less activation memory (estimate). LoRA adapters are small: rank 16 on the attention projections of an 8B model is tens of MB. That is why one GPU can serve hundreds of them ([design 15](designs/15-fine-tuning-platform-and-lora-serving.md)).

## Worked mini-examples

Practice these until you can do them in under a minute each.

**1. Chat app, 5M requests/day, 1,500 tokens in, 300 out, mid-tier model at $2 in, $0.10 cached and $10 out per 1M (Claude Sonnet 5.5 or GPT-6.1 Sol list prices, checked 17 Nov 2026).**
Input: 5M × 1,500 = 7.5B tokens × $2 = $15,000/day. Output: 5M × 300 = 1.5B × $10 = $15,000/day. About $30K/day, or 30 × $30K = $900K/month. Now cache a 1,000-token shared system prompt. 5M × 1,000 = 5B input tokens move from $2 to $0.10, saving 5,000 × ($2 − $0.10) = $9,500/day. New input bill: 2.5B × $2 + 5B × $0.10 = $5,000 + $500 = $5,500/day, so the total drops to ~$20.5K/day. Cache writes add a little on providers that charge for them. Output is now the larger half of the bill, and caching cannot touch it.

**2. Can one H100 serve Llama 3 8B for 200 concurrent 4K-token chats?**
Weights 16 GB. KV at 128 KiB × 4,096 = 512 MiB per chat. 200 × 0.5 GiB = 100 GiB. Total ~116 GB. No. Use FP8 KV (50 GiB, total ~66 GB, fits with tight headroom) or two GPUs.

**3. How big is the index for 50M support articles' chunks, and what does it cost?**
50M articles × 4 chunks = 200M vectors. 768 dims float32 = 3 KB. 600 GB raw, 150 GB int8, plus ~50 GB of HNSW links at M = 32. Fits in RAM across 4 to 6 machines. At Pinecone Standard's $0.33 per GB-month, 600 GB of raw vectors is 600 × 0.33 ≈ $200/month of storage before metadata, replicas and read units. Embedding the corpus once, assuming 500 tokens per chunk: 200M × 500 = 100B tokens. At $0.02 per 1M that is 100,000 × $0.02 = $2,000, or $13,000 at $0.13 per 1M. Storage and embedding are cheap next to the LLM bill in example 1.

**4. Voice agent budget.**
Endpointing 200 ms + ASR final 150 ms + LLM first token 350 ms + TTS first byte 150 ms + network 100 ms ≈ 950 ms. Over an 800 ms target, so cut endpointing with a turn-detection model and start TTS on the first sentence. Use a low-effort or non-reasoning model here: the speed table above shows time to first answer token in seconds even at the lowest effort. See [design 13](designs/13-voice-agent.md).

## Sources for the specs

All checked 17 Nov 2026.

- NVIDIA spec pages: [A100](https://www.nvidia.com/en-us/data-center/a100/), [H100](https://www.nvidia.com/en-us/data-center/h100/), [H200](https://www.nvidia.com/en-us/data-center/h200/), [DGX B200](https://www.nvidia.com/en-us/data-center/dgx-b200/), [HGX](https://www.nvidia.com/en-us/data-center/hgx/), [L4](https://www.nvidia.com/en-us/data-center/l4/).
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783) (Table 3) for layer and head counts. The [Llama 3 model card](https://github.com/meta-llama/llama3/blob/main/MODEL_CARD.md) confirms all sizes use GQA.
- API pricing: [OpenAI](https://developers.openai.com/api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [Google Gemini API](https://aistudio.google.com/docs/pricing), [Together AI](https://www.together.ai/pricing).
- GPU rental: [Lambda](https://lambda.com/pricing), [Together AI](https://www.together.ai/pricing).
- Vector search: [Pinecone pricing](https://www.pinecone.io/pricing/).
- Speed: [Artificial Analysis methodology](https://artificialanalysis.ai/methodology).
- Serving: [Modal LLM Engineer's Almanac](https://modal.com/llm-almanac/summary), [GKE Inference Gateway report](https://cloud.google.com/blog/products/containers-kubernetes/gke-inference-gateway-prefix-caching-accelerates-ai-inference).
- [Efficient Memory Management for LLM Serving with PagedAttention](https://arxiv.org/abs/2309.06180) (Kwon et al.) for KV cache waste and paging.
- [Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/) (kipply) for the FLOPs and bandwidth reasoning used above.

[Back to top](#numbers-to-know-for-ai-system-design)

---

<!-- landed-apply-cta -->
<table><tr><td>
<b>⚡ <a href="https://app.landed.jobs/signup?from=github&amp;cta=github-guide-apply&amp;item=ai-system-design-interview&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=github-ai-system-design-interview&amp;utm_content=guide-apply-file">Auto-apply to AI engineer jobs that match you →</a></b><br>
Upload your resume once. <a href="https://www.landed.jobs">landed</a> finds the roles that fit you and applies within hours of them going live, so you actually hear back.
</td></tr></table>
