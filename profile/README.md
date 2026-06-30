<div align="center">

<img src="https://raw.githubusercontent.com/Open-Galapagos/.github/main/profile/assets/galapagos-mark.png" width="140" alt="Open Galapagos"/>

# Open Galapagos 🐢

### Teaching open models to *discover*.

**LLM-driven evolutionary search for scientific discovery and optimization.**

<p align="center">
  <a href="https://open-galapagos.github.io/evolution_finetuning/"><img src="https://img.shields.io/badge/Website-Project%20Page-1f9e92.svg?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="https://github.com/Open-Galapagos/evolution-fine-tuning"><img src="https://img.shields.io/badge/GitHub-Code-181717.svg?style=flat-square&logo=github" alt="Code"/></a>
  <a href="https://huggingface.co/minnesotanlp"><img src="https://img.shields.io/badge/Hugging%20Face-Models%20%26%20Data-FFD21E.svg?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face"/></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-1c6b4d.svg?style=flat-square" alt="Apache 2.0"/></a>
</p>

</div>

---

We build **open models, datasets, and tools** that turn large language models into engines of *discovery* — searching, mutating, and evolving solutions to hard scientific and optimization problems.

State-of-the-art discovery systems wrap an LLM inside an evolutionary-search **scaffold**, but the discovery know-how lives in the scaffold — every new task starts from zero. Our mission is to move that know-how **into open models themselves**, and to make the whole loop reproducible and shareable.

## 🔬 What we work on

- **🧬 Evolution Fine-Tuning (EFT)** — turning evolutionary-search *trajectories* into supervision, so small open models learn *how to evolve* solutions.
- **🐤 The Finch model family** — open LLMs trained to act as stronger **mutation operators** inside evolutionary search.
- **🗺️ Open benchmarks & datasets** — reproducible discovery tasks across math, code, and scientific optimization.

## ⭐ Featured

<table>
<tr>
<td width="50%" valign="top">

### 🧬 Evolution Fine-Tuning
*Learning to Discover Across 371 Optimization Tasks*

A mid-training "practice phase" that teaches small open-source LLMs **how to evolve solutions** — which part to mutate, what to keep, when to backtrack — and reuse that skill across tasks.

[**Project page**](https://open-galapagos.github.io/evolution_finetuning/) · [**Code**](https://github.com/Open-Galapagos/evolution-fine-tuning) · [**Dataset**](https://huggingface.co/datasets/minnesotanlp/Finch-Collection)

</td>
<td width="50%" valign="top">

### 🐤 The Finch Family
*Open mutation-operator LLMs*

| Model | Params | Training |
|---|---:|---|
| [`Finch-2B`](https://huggingface.co/minnesotanlp/Finch-2B) | 2B | EFT |
| [`Finch-4B`](https://huggingface.co/minnesotanlp/Finch-4B) | 4B | EFT |
| [`Finch-8B`](https://huggingface.co/minnesotanlp/Finch-8B) | 8B | EFT |
| [`Finch-9B`](https://huggingface.co/minnesotanlp/Finch-9B) | 9B | EFT |
| [`Finch-4B-KTO`](https://huggingface.co/minnesotanlp/Finch-4B-KTO) | 4B | EFT + KTO |
| [`Finch-8B-KTO`](https://huggingface.co/minnesotanlp/Finch-8B-KTO) | 8B | EFT + KTO |

</td>
</tr>
</table>

## 📈 Why it matters

- Finch outperforms its same-size base model by **+10.2%** on 22 held-out tasks across 5 domains — with gains of up to **+290%** on individual tasks.
- On competitive programming (FrontierCS), **Finch-9B** averages **46.0** vs. base **32.5**.
- With preference learning (KTO), **Finch-8B** surpasses the best human score on multiple discovery tasks.

## 🤝 Get involved

- ⭐ **Star** [evolution-fine-tuning](https://github.com/Open-Galapagos/evolution-fine-tuning) to follow along.
- 🤗 Explore our **[models & datasets on Hugging Face](https://huggingface.co/minnesotanlp)**.
- 💬 Open an **issue** or **discussion** — we welcome new tasks, scaffolds, and collaborators.

<div align="center">

---

<sub>An open research effort on LLM-driven evolutionary discovery · built with the community 🌱</sub>

</div>
