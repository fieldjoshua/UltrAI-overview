# UltrAI — Multi-LLM Orchestration Platform

**Patent Pending**

UltrAI orchestrates multiple large language models to produce higher-quality AI outputs than any single model alone.

**[Live Demo](https://ultrai-jff-frontend.onrender.com)**

## How It Works

```
User Prompt
    |
    v
┌─────────────────────────────────┐
│  Router — selects models based  │
│  on task type and complexity    │
└────────────┬────────────────────┘
             |
    ┌────────┼────────┐
    v        v        v
 Claude    GPT-4   Gemini    ...
    |        |        |
    v        v        v
┌─────────────────────────────────┐
│  Round 1: Independent responses │
└────────────┬────────────────────┘
             |
┌─────────────────────────────────┐
│  Round 2: Models review each    │
│  other's work and refine        │
│  (Meta Response)                │
└────────────┬────────────────────┘
             |
┌─────────────────────────────────┐
│  Round 3: Final refinement      │
│  (Hyper Response)               │
└────────────┬────────────────────┘
             |
┌─────────────────────────────────┐
│  Synthesis: Best elements       │
│  combined into UltrAI Response  │
└─────────────────────────────────┘
```

## Core Architecture

| Component | Purpose |
|-----------|---------|
| **Router** | Intelligent prompt routing based on task type, complexity, and model strengths |
| **Orchestrator** | Manages multi-round refinement cycles across selected models |
| **Consensus Engine** | Multi-model voting for high-stakes decisions |
| **Synthesizer** | Combines the strongest elements of all model outputs into a single response |
| **Feather Mode** | Lightweight single-model path for cost optimization on simple tasks |

## Tech Stack

- **Language:** Python
- **API Framework:** FastAPI
- **Frontend:** React
- **LLM Providers:** Anthropic (Claude), OpenAI (GPT-4), Google (Gemini), Meta (Llama), and others
- **Async Processing:** asyncio for concurrent model calls
- **Data Models:** Pydantic

## Key Design Decisions

**Why multi-round refinement?** Single-model responses have blind spots. When models review each other's work, they catch errors, fill gaps, and produce more balanced outputs — without assuming any single model is authoritative.

**Why provider-agnostic?** The LLM landscape changes fast. UltrAI's plugin architecture means new models can be added without changing orchestration logic.

**Why patent it?** The specific combination of iterative cross-model refinement with configurable consensus mechanisms is novel. Provisional patent filed February 2025.

## Status

| | |
|---|---|
| **Stage** | Production (live demo available) |
| **Patent** | Provisional filed, pending |
| **Code** | Private repository (available on request for interviews) |
| **Demo** | [ultrai-jff-frontend.onrender.com](https://ultrai-jff-frontend.onrender.com) |

## Author

**Joshua Field** — CA Bar Attorney & AI Builder
- [GitHub](https://github.com/fieldjoshua)
- [LinkedIn](https://linkedin.com/in/joshuafield)
- [forresterfield.com](https://forresterfield.com)
