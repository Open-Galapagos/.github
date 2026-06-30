<div align="center">

<img src="https://raw.githubusercontent.com/Open-Galapagos/.github/main/profile/assets/galapagos-mark.png" width="140" alt="Galapagos"/>

# Galapagos 🐢

**LLM-driven evolutionary search. One loop. Swappable slots.**

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-1c6b4d?style=flat-square)](https://www.python.org/)
[![License Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-1c6b4d?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version 0.3.0](https://img.shields.io/badge/version-0.3.0-1c6b4d?style=flat-square)](https://galapagos.dev)
[![Scaffolds 8](https://img.shields.io/badge/scaffolds-8-1c6b4d?style=flat-square)](https://galapagos.dev)
[![Tasks 230+](https://img.shields.io/badge/tasks-230%2B-1c6b4d?style=flat-square)](https://galapagos.dev)
[![Docs](https://img.shields.io/badge/docs-galapagos.dev-1f9e92?style=flat-square)](https://galapagos.dev)

[Docs](https://galapagos.dev) · [Quickstart](https://galapagos.dev) · [Concepts](https://galapagos.dev) · [The Hub](https://galapagos.dev) · [Hugging Face](https://huggingface.co/minnesotanlp)

</div>

---

Any LLM × **8 scaffolds** × **230+ tasks**. One component vocabulary. One leaderboard.

Galapagos is a user-friendly, open-source platform for **LLM-driven evolutionary search** on scientific-discovery and optimization tasks. Load an evolutionary-search **scaffold** and an evaluation **task** in a few lines, point them at *any* LLM, and let the loop evolve solutions that maximize a metric — circle packings, function minimizers, GPU kernels, algorithms, prompts, and more.

```python
import galapagos as gx

model    = gx.GalapagosModel.from_card(name="openai/gpt-5.5", host="openrouter")  # or name="mock" (offline)
scaffold = gx.GalapagosScaffold.from_card(name="openevolve", model=model)
task     = gx.GalapagosTask.from_card(name="circle_packing")
result   = scaffold.run(task=task)

print(result.best_score, result.summary)
```

That's the whole loop: pick a method, pick a task, point at a model, run.

`name="mock"` swaps in a zero-cost **offline** model that still performs real perturbations — a run *improves* with no API key and no setup.

## Cards: the protocol

After AlphaEvolve, LLM-evolution methods exploded — OpenEvolve, ShinkaEvolve, GEPA, AdaEvolve, EvoX, Meta-Harness, and more. Each is structurally the **same loop** (select → prompt → propose → evaluate → repeat), but each shipped as an incompatible codebase with a bespoke harness, so published numbers were never apples-to-apples. Galapagos unifies them behind **one component vocabulary** and **one leaderboard**.

What makes that work is the **card**: a versioned YAML, modeled on the model & dataset cards of the Hugging Face Hub. A card is the single source of truth shared by the local library *and* the live Hub — the same YAML loads a method on your laptop and lists it in the registry. There are four kinds:

| Card kind | Describes | Publish it to… |
| --- | --- | --- |
| **Scaffold card** | an evolutionary-search method (its six components) | share your method |
| **Task card** | an evaluation task + its scorer | share your benchmark |
| **Model card** | an LLM backend + host | share a model config |
| **Verification card** | a discovery — best solution + trajectory | submit a result |

## The six components

Every method in Galapagos — yours included — is a composition of **six components** over the unit of evolution, the **Genome** (`content`, `scores`, `metadata`, `artifacts`).

| # | Component | Role | Built-ins |
| --- | --- | --- | --- |
| 1 | `Population` | the store of evolved genomes (add / query / best) | `InMemoryPopulation`, `IslandPopulation` |
| 2 | `SelectionPolicy` | picks the parent + inspirations each step | `ExploreExploitPolicy`, `UCBBanditPolicy`, `IdentityPolicy` |
| 3 | `PromptBuilder` | renders the prompt — pure formatting, no selection | `DefaultPromptBuilder` |
| 4 | `Proposer` | the variation operator that produces a new genome | `DiffProposer`, `CrossoverProposer` |
| 5 | `Evaluator` | the pure scorer (supplied by the task) | `SubprocessEvaluator` |
| 6 | `Memory` | optional free-form knowledge (read / write) | `NullMemory`, `ScratchpadMemory` |

**The loop, in one sentence:** select parents from the **Population** → build a prompt from them and **Memory** → **propose** a new candidate → **evaluate** it → add the scored **Genome** back to the Population → observe; repeat until the budget (`max_iterations` / `target_score` / `max_usd` / `patience` / `wallclock_s`) is hit.

Swap any slot. Keep the rest. That's a new method.

## Runnable now

**8 bundled scaffolds, all runnable:**

```
adaevolve   beam_search   best_of_n   best_of_n_attempts   evox   meta_harness   openevolve   topk
```

**230+ bundled tasks.** Quickstart-ready examples: `circle_packing`, `function_minimization`, `playground_sphere`.

```python
gx.available_scaffolds()    # every scaffold card
gx.available_tasks()        # every task card
gx.registered_scaffolds()   # the runnable subset (all 8)
```

## The Hub

The Hub turns cards into a community platform. Three pieces:

- **Registry** — browse and load scaffold cards, task cards, and model cards.
- **Leaderboard** — per-task rankings of *scaffold × model* runs, so every published number is apples-to-apples.
- **Verification** — submit a discovery as a `VerificationCard` (best solution + trajectory) for expert review. Status flows `unverified → under_review → verified`.

## 🧬 Research: Evolution Fine-Tuning

Beyond the platform, we research how to move discovery know-how *into* open models. **[Evolution Fine-Tuning (EFT)](https://github.com/Open-Galapagos/evolution-fine-tuning)** turns evolutionary-search trajectories into supervision, training the open **[Finch model family](https://huggingface.co/minnesotanlp)** to act as stronger mutation operators inside the loop.

[Project page](https://open-galapagos.github.io/evolution_finetuning/) · [Code](https://github.com/Open-Galapagos/evolution-fine-tuning) · [Dataset](https://huggingface.co/datasets/minnesotanlp/Finch-Collection)

## 🤝 Get involved

Contributions are first-class: a new method is a scaffold card, a new benchmark is a task card, a new result is a verification card.

- ⭐ **Star** our repositories to follow along.
- 🤗 Explore our **[models & datasets on Hugging Face](https://huggingface.co/minnesotanlp)**.
- 💬 Open an **issue** or **discussion** — new scaffolds, tasks, and collaborators welcome.

<div align="center">

---

<sub>Galapagos is released under the Apache-2.0 license · built with the community 🌱</sub>

</div>
