---
repository: "snap-stanford/memorilla"
github_id: 1277594775
url: "https://github.com/snap-stanford/memorilla"
description: "🦍 Memorilla: Latent Semantic Memory for LLMs"
starred_at: "2026-11-16T10:04:13Z"
language: "Python"
topics: ["context-compression", "continual-learning", "llm", "long-context", "memory", "personalization", "reinforcement-learning", "retrieval-augmented-generation"]
homepage: "https://memory.stanford.edu"
license: "Apache-2.0"
archived: false
---

# snap-stanford/memorilla

🦍 Memorilla: Latent Semantic Memory for LLMs

**GitHub:** https://github.com/snap-stanford/memorilla

## README excerpt

> &nbsp;Memorilla: Latent Semantic Memory for LLMs
>
>
>
>
>
>
>
>
> This repository provides code for training and evaluating Memorilla, a memory system that gathers information from an
> entire document collection into a fixed number of query-dependent memory tokens for a frozen LLM. The code is based on
> our paper *[Memorilla: Latent Semantic Memory for LLMs](https://arxiv.org/abs/2610.21375)*.
> A frozen LLM can only use what fits in its context window, so Memorilla reads an entire document collection, such as a
> user's past chats or a long book, and hands the LLM just 16 memory tokens that carry what each question needs. With this
> small budget, it achieves the best average performance against methods such as Mem0 and MemoRAG, and on FactKG it is
> even more accurate than giving the LLM every document (84.33% vs. 80.43%) while using 108× fewer tokens. Furthermore, Memorilla can also help an agent keep learning from its own history, raising its average
> success rate on TextWorld games from 18.6% to 24.2%.
>
>
> ## Contents
> - [Installation](#installation)
> - [Getting started](#getting-started)
> - [Efficiency](#efficiency)
> - [Training and Evaluation](#training-and-evaluation)
> - [Checkpoints](#checkpoints)
> - [Using your own data](#using-your-own-data)
> - [PersonalizationV4](#personalizationv4)
> - [Reinforcement learning on TextWorld](#reinforcement-learning-on-textworld)
> - [Documentation](#documentation)
> - [Development](#development)
> - [Security notes](#security-notes)
> - [Citation](#citation)
> - [License](#license)
> ## Installation
> Memorilla needs Linux with CUDA GPUs and Python 3.11; the recipes were run on NVIDIA H100 80GB GPUs. Install it with
> [uv](https://docs.astral.sh/uv/):
> $ git clone https://github.com/snap-stanford/memorilla.git && cd memorilla
> $ uv venv --python 3.11 && source .venv/bin/activate
> $ uv pip install -e .
> $ uv pip install --no-build-isolation flash-attn==2.7.4.post1
>
> FlashAttention-2 and optional extras
> The last command installs FlashAttention-2, which training uses by default. Evaluation does not need it, and training
> can use PyTorch's attention instead:
> $ scripts/train.sh configs/stage1_enwiki.yaml --attn_implementation sdpa
> Optional extras:
> $ uv pip install -e ".[dev]"                 # tests, linters and pre-commit
> $ uv pip install -e ".[wandb]"               # Weights & Biases logging
> $ uv pip install -e ".[personalizationv4]"   # OpenAI client for the PersonalizationV4 pipeline
> $ uv pip install -e ".[rl]"                  # TextWorld, for the RL data tools

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

Code for training and evaluating Memorilla, a memory system that compresses a document collection into a fixed number of query-dependent memory tokens for a frozen LLM. It is based on the authors' paper and includes PersonalizationV4 and TextWorld RL tooling. Installation requires Linux, CUDA GPUs, and Python 3.11.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "ff2c1f1e5a24be50f723317d69de36cdf6a126a9d80e810d6b67e2b1cc08848f"
  },
  "primary_domain": "ai-ml",
  "secondary_domains": [
    "research-learning"
  ],
  "repository_type": "research",
  "capabilities": [
    "model-training",
    "model-evaluation",
    "knowledge-management"
  ],
  "technologies": [
    "Python",
    "CUDA",
    "FlashAttention-2",
    "uv",
    "OpenAI client",
    "TextWorld",
    "Weights & Biases"
  ],
  "summary": "Code for training and evaluating Memorilla, a memory system that compresses a document collection into a fixed number of query-dependent memory tokens for a frozen LLM. It is based on the authors' paper and includes PersonalizationV4 and TextWorld RL tooling. Installation requires Linux, CUDA GPUs, and Python 3.11.",
  "use_cases": [
    "Research on compressing long user histories or documents into memory tokens for LLMs",
    "Reproducing training and evaluation experiments from the Memorilla paper",
    "Evaluating LLM memory approaches on personalization and long-context tasks"
  ],
  "limitations": [
    "Requires Linux with CUDA GPUs and Python 3.11; recipes were run on NVIDIA H100 80GB GPUs",
    "Training uses FlashAttention-2 by default, though PyTorch attention can be substituted",
    "Some features need optional extras such as OpenAI client or TextWorld"
  ],
  "suggested_terms": [
    "latent semantic memory LLM",
    "memory tokens frozen LLM",
    "personalization LLM memory",
    "continual learning LLM",
    "long-context memory"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
