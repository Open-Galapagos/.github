<div align="center">

<img src="https://raw.githubusercontent.com/Open-Galapagos/.github/main/profile/assets/galapagos-mark.png" width="140" alt="Open Galapagos"/>

# Open Galapagos 🐢

### An open ecosystem for **LLM-driven evolutionary discovery**.

*From the search loop, to the models that drive it, to the benchmarks that measure it — all in the open.*

<p align="center">
  <a href="https://galapagos.dev"><img src="https://img.shields.io/badge/Docs-galapagos.dev-1f9e92.svg?style=flat-square&logo=googlechrome&logoColor=white" alt="Docs"/></a>
  <a href="https://open-galapagos.github.io/evolution_finetuning/"><img src="https://img.shields.io/badge/Research-EFT-1c6b4d.svg?style=flat-square" alt="Research"/></a>
  <a href="https://huggingface.co/minnesotanlp"><img src="https://img.shields.io/badge/Hugging%20Face-Models%20%26%20Data-FFD21E.svg?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-1c6b4d.svg?style=flat-square" alt="Apache 2.0"/></a>
</p>

</div>

---

After AlphaEvolve, LLM-driven evolutionary search exploded into a zoo of incompatible codebases — and the discovery know-how stayed locked inside bespoke scaffolds, never shared and never measured apples-to-apples.

**Open Galapagos** is building the open ecosystem to fix that. We treat discovery as a single problem with three layers — **a platform to run it, models that learn to do it, and benchmarks to measure it** — and we release every layer in the open.

## 🌱 The ecosystem

> One loop, expressed as swappable components — surrounded by the models, data, and benchmarks that make it reproducible.

### 🐢 Galapagos — the platform
A user-friendly, open-source platform for **LLM-driven evolutionary search** on scientific-discovery and optimization tasks. Any LLM × **8 scaffolds** × **230+ tasks**, unified behind **one component vocabulary** (`Population · Selection · PromptBuilder · Proposer · Evaluator · Memory`) and **one leaderboard**. Methods, tasks, models, and discoveries are all shared as versioned **cards** — modeled on the Hugging Face Hub.
→ [galapagos.dev](https://galapagos.dev)

### 🧬 Evolution Fine-Tuning — the research
Today the discovery know-how lives in the *scaffold*, so every new task starts from zero. **Evolution Fine-Tuning (EFT)** moves that behavior *into the model* by turning evolutionary-search **trajectories** into supervision — teaching small open models *how* to evolve solutions and reuse the skill across tasks.
→ [Project page](https://open-galapagos.github.io/evolution_finetuning/) · [Code](https://github.com/Open-Galapagos/evolution-fine-tuning)

### 🐤 The Finch family — the models
Open LLMs (**2B → 9B**, plus KTO variants) trained with EFT to act as stronger **mutation operators** inside the loop — outperforming their base models by up to **+290%** on individual discovery tasks.
→ [Models & datasets on Hugging Face](https://huggingface.co/minnesotanlp)

### 🗺️ Open benchmarks & the Hub
A growing registry of reproducible discovery tasks across math, code, GPU kernels, and scientific optimization — with a **leaderboard** and **verification** flow so every published result is comparable and auditable.

## 💡 What we believe

- **Discovery should be open.** Methods, models, tasks, and results — not just papers.
- **One loop, many methods.** A shared vocabulary makes published numbers apples-to-apples.
- **Put the know-how in the model.** The search shouldn't have to restart from zero every time.

## 🤝 Get involved

A new method is a scaffold card. A new benchmark is a task card. A new result is a verification card. A new model is a checkpoint.

- ⭐ **Star** our repositories to follow along.
- 🤗 Explore our **[models & datasets on Hugging Face](https://huggingface.co/minnesotanlp)**.
- 💬 Open an **issue** or **discussion** — new scaffolds, tasks, models, and collaborators are all welcome.

<div align="center">

---

<sub>Open Galapagos · open-source LLM-driven evolutionary discovery · Apache-2.0 · built with the community 🌱</sub>

</div>
