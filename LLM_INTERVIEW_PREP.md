# LLM/ML Systems Interview Prep - Structured Learning Path

> **For:** Vinay Chandragiri — Staff Engineer @ AMD AI Architecture
> **Goal:** Deep, build-it-yourself understanding of LLM internals for top-tier ML/AI interviews
> **Approach:** One topic at a time. Build each from scratch. No skipping.

---

## How This Works

- **50 topics** organized into **7 phases**, ordered so each builds on the last
- Each topic = a "Build Your Own ___" mini-project
- You do the building. I assist, teach, unblock, and review
- Mark each `[ ]` to `[x]` as you complete it
- Estimated depth per topic: 2-6 hours depending on complexity

---

## Phase 1: Mathematical & Computational Foundations
> *You have strong optimization background (AMD, IIT, Trinity). This phase fills specific gaps for LLM work.*

| # | Topic | Why First | Your Edge |
|---|-------|-----------|-----------|
| 1 | `[ ]` **Build your own Autograd engine** (like Micrograd) | Everything in deep learning is backprop. You must own this. | You know C++/CUDA, optimization theory |
| 2 | `[ ]` **Build your own Matrix Multiplication kernel** | This IS the bottleneck. GEMMs are what your AMD NPUs accelerate. | You literally work on GEMM behavioral modeling |
| 3 | `[ ]` **Build your own Softmax kernel optimization** | Numerical stability, online softmax — feeds directly into attention | Your SIMD/kernel optimization experience |
| 4 | `[ ]` **Build your own Logit Processor** | Understand how sampling works: temperature, top-k, top-p, repetition penalties | Connects your NPU output to actual token generation |

**Phase 1 Deliverable:** You can explain backprop, write a GEMM kernel, and implement numerically stable softmax from memory.

---

## Phase 2: The Transformer — From Scratch
> *This is the core. No shortcuts. Every later topic depends on truly understanding this.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 5 | `[ ]` **Build your own Tokenizer** (BPE implementation) | Text → numbers. You can't build a transformer without this. | — |
| 6 | `[ ]` **Build your own Transformer from scratch** (Attention Is All You Need) | THE architecture. Multi-head attention, positional encoding, layer norms, the lot. | Your ONNX graph manipulation experience |
| 7 | `[ ]` **Build your own Embedding model** | Understand how tokens become vectors, how similarity works | Feeds into everything: RAG, search, retrieval |
| 8 | `[ ]` **Build your own Vision Transformer (ViT)** | Extends transformer to images. Patches = tokens. | Your strong CV background (Movidius, wafer inspection) |
| 9 | `[ ]` **Build your own Multi-modal projector** (CLIP implementation) | How vision and language spaces align. Contrastive learning. | Connects your CV + NLP experience |

**Phase 2 Deliverable:** You can implement a transformer encoder+decoder, train a small model on toy data, and explain every tensor shape.

---

## Phase 3: Training & Optimization Deep Dives
> *You know optimization theory. Now apply it specifically to LLM training.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 10 | `[ ]` **Build your own Small Language Model (SLM)** | Actually train a GPT-style model end-to-end. ~10M-50M params. | Ties together Phase 1+2 |
| 11 | `[ ]` **Build your own Distributed training loop** (FSDP/Tensor Parallelism) | How models actually train at scale. Sharding, communication, all-reduce. | Your multi-chip architecture knowledge at AMD |
| 12 | `[ ]` **Build your own LoRA** (Low-Rank Adaptation) trainer | The dominant fine-tuning method. Low-rank updates to frozen weights. | You understand matrix decomposition from optimization |
| 13 | `[ ]` **Build your own Parameter Efficient Fine-Tuning (PEFT) library** | LoRA + Adapters + Prefix Tuning under one roof | Builds on #12 |
| 14 | `[ ]` **Build your own RLHF pipeline** (PPO implementation) | How ChatGPT-style alignment works. Reward model → PPO → policy update. | Your RL knowledge from Trinity |
| 15 | `[ ]` **Build your own DPO** (Direct Preference Optimization) loss function | Simpler alternative to RLHF. Just a loss function on preference pairs. | Quick after understanding RLHF |

**Phase 3 Deliverable:** You can train a small LM, fine-tune it with LoRA, and align it with DPO. You understand distributed training.

---

## Phase 4: Inference & Serving Optimization
> *This is your AMD sweet spot. Hardware-software co-design for inference.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 16 | `[ ]` **Build your own Quantization library** (Int8/FP4 implementation) | Reduce model size & speed up inference. You do this at work. | GPTQ, quantization is your daily work |
| 17 | `[ ]` **Build your own Flash Attention kernel** (CUDA) | Memory-efficient attention. Tiling, online softmax. THE inference optimization. | Your CUDA/kernel optimization skills |
| 18 | `[ ]` **Build your own KV Cache paging system** (like vLLM) | How serving systems manage memory for concurrent requests | Connects to your NPU memory architecture work |
| 19 | `[ ]` **Build your own Speculative Decoding system** | Use a small model to draft, big model to verify. Speeds up inference. | You understand the hardware implications |
| 20 | `[ ]` **Build your own Inference Server** (in C++/Rust) | Tie it all together: batching, scheduling, memory management | Your C++ is strong. This is a capstone. |
| 21 | `[ ]` **Build your own Model Distillation pipeline** | Compress big model → small model. Teacher-student training. | Connects training + inference optimization |

**Phase 4 Deliverable:** You can explain and implement Flash Attention, KV cache paging, quantization, and speculative decoding. You are dangerous in inference interviews.

---

## Phase 5: Architecture Innovations
> *Newer architectures and mixture approaches. These come up in research-oriented interviews.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 22 | `[ ]` **Build your own Mixture of Experts (MoE) routing layer** | How Mixtral/GPT-4 scale: sparse activation, gating networks | You understand routing at the hardware level |
| 23 | `[ ]` **Build your own State Space Model** (Mamba implementation) | Alternative to attention: linear-time sequence modeling | Hot topic. Selective state spaces. |
| 24 | `[ ]` **Build your own Diffusion model** (UNet + Scheduler) | Image generation fundamentals. Noise scheduling, denoising. | Your CV background |
| 25 | `[ ]` **Build your own Whisper-style ASR model** | Audio → spectrogram → transformer. Speech recognition. | Extends your multi-modal understanding |
| 26 | `[ ]` **Build your own Text-to-Speech pipeline** | The reverse: text → mel spectrogram → audio | Completes the audio picture |
| 27 | `[ ]` **Build your own Audio Spectrogram transformer** | Vision transformer applied to audio spectrograms | Connects ViT + audio |
| 28 | `[ ]` **Build your own Neural Architecture Search** | Automated model design. Search spaces, controllers, evaluation. | Meta-level understanding |

**Phase 5 Deliverable:** You understand MoE, SSMs, diffusion, and multi-modal architectures beyond just text.

---

## Phase 6: LLM Applications & Systems
> *The "how LLMs are actually used" layer. Critical for applied ML interviews.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 29 | `[ ]` **Build your own Reasoner** (Chain of Thought implementation) | Prompting strategies, structured reasoning, thought chains | — |
| 30 | `[ ]` **Build your own Agent loop** (ReAct pattern) | Reasoning + Acting: tool use, observation loops | — |
| 31 | `[ ]` **Build your own Function Calling router** | How LLMs decide which tool/function to call | — |
| 32 | `[ ]` **Build your own Structured Output parser** (Context Free Grammars) | Constrained generation: JSON mode, grammar-guided decoding | Connects to logit processing from Phase 1 |
| 33 | `[ ]` **Build your own RAG pipeline** | Retrieval-Augmented Generation: embed → retrieve → generate | Your Intel UKP document search experience |
| 34 | `[ ]` **Build your own Vector Database** (HNSW index) | The retrieval engine behind RAG. Approximate nearest neighbors. | — |
| 35 | `[ ]` **Build your own Database driver** (for Vectors) | Low-level storage: how vectors are persisted and queried | — |
| 36 | `[ ]` **Build your own Graph RAG system** | RAG over knowledge graphs, not just flat documents | Extends #33 |
| 37 | `[ ]` **Build your own Semantic Router** | Route queries to the right model/pipeline based on intent | — |
| 38 | `[ ]` **Build your own Text-to-SQL engine** | Natural language → SQL query generation | — |
| 39 | `[ ]` **Build your own Knowledge Graph builder** | Extract entities and relations from text into a graph | — |
| 40 | `[ ]` **Build your own Code interpreter sandbox** | Safe execution environment for LLM-generated code | — |
| 41 | `[ ]` **Build your own Prompt caching mechanism** | Cache prompt prefixes to avoid redundant computation | Connects to KV cache from Phase 4 |

**Phase 6 Deliverable:** You can build a full RAG system, agent loop, and function-calling pipeline. You understand the application stack.

---

## Phase 7: Production, Safety & Evaluation
> *The "ship it responsibly" layer. Differentiates senior/staff candidates.*

| # | Topic | Why Here | Your Edge |
|---|-------|----------|-----------|
| 42 | `[ ]` **Build your own LLM Eval harness** | How to measure model quality. Benchmarks, metrics, statistical tests. | Your scientific rigor (ICRA, IMEC) |
| 43 | `[ ]` **Build your own Guardrails system** (Input/Output filtering) | Safety: content filtering, prompt injection detection, output validation | Production experience at Intel/AMD |
| 44 | `[ ]` **Build your own Synthetic data generator** | Generate training data with LLMs. Quality filtering, diversity. | — |
| 45 | `[ ]` **Build your own Data curation pipeline** (MinHash/Deduplication) | Clean training data: dedup, quality filtering, toxicity removal | — |
| 46 | `[ ]` **Build your own Feature Store** | Serve features at training and inference time consistently | — |
| 47 | `[ ]` **Build your own AI Gateway** (Load Balancing/Failover) | Route requests across models/providers. Rate limiting, fallback. | — |
| 48 | `[ ]` **Build your own Adversarial attack generator** | Red-team your models. Jailbreaks, prompt injection, robustness testing. | — |
| 49 | `[ ]` **Build your own Recommendation system** (Two-tower architecture) | Classic ML system design. Embedding-based retrieval + ranking. | — |
| 50 | `[ ]` **Build your own Interpretability tool** (SAE - Sparse Autoencoders) | Understand what neurons do. Mechanistic interpretability. | — |
| 51 | `[ ]` **Build your own Model merger** (Model Soups/SLERP) | Merge fine-tuned models without retraining. Weight interpolation. | — |

**Phase 7 Deliverable:** You can evaluate, safeguard, and operate LLMs in production. You understand the full lifecycle.

---

## Recommended Pace

| Phase | Topics | Suggested Time | Priority for Interviews |
|-------|--------|----------------|------------------------|
| Phase 1 | #1-4 | 1 week | CRITICAL — asked in every interview |
| Phase 2 | #5-9 | 1.5 weeks | CRITICAL — the core |
| Phase 3 | #10-15 | 2 weeks | HIGH — training questions are common |
| Phase 4 | #16-21 | 2 weeks | CRITICAL for you — this is your differentiator |
| Phase 5 | #22-28 | 2 weeks | MEDIUM — research-heavy roles |
| Phase 6 | #29-41 | 2.5 weeks | HIGH — applied ML roles |
| Phase 7 | #42-51 | 2 weeks | HIGH — staff/principal level questions |

**Total: ~13 weeks if done full-time, ~20 weeks part-time**

---

## How We Work Together

1. **You say:** "Let's start #1" (or wherever you want to begin)
2. **I explain** the concept, the why, the math, the architecture
3. **You build it** — I guide, not write. I'll pseudocode, hint, review
4. **You get stuck** — I unblock with targeted explanations
5. **You finish** — I quiz you with interview-style questions on that topic
6. **Move on** — check the box, next topic

---

## Your Unfair Advantages (Use These in Interviews)

- **GEMM kernels** — You model these at AMD. Most candidates have never touched one.
- **Quantization** — You work with GPTQ, operator fusion, precision levels daily.
- **ONNX graphs** — You manipulate computation graphs. Most people just call `model.forward()`.
- **Hardware-software co-design** — You can explain WHY Flash Attention is fast at the memory hierarchy level.
- **Edge AI** — Movidius experience = you understand deployment constraints.
- **Published researcher** — ICRA, IMEC acceptance. You can talk about rigor.
- **1000+ students mentored** — You can EXPLAIN things. That matters in interviews.

---

*Ready when you are. Say "Let's start #1" and we begin with Autograd.*
