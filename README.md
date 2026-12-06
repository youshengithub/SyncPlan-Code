# SyncPlan-Code

**[English](README.md) · [中文](README.zh-CN.md)**

Code release for **SyncPlan: Long-Horizon LLM Coordination with Explicit Synchronization and Adaptive Correction**
(AAAI 2027).

**Paper:** [arXiv:2608.01652](https://arxiv.org/abs/2608.01652) ·
**Project page:** [`docs/index.html`](docs/index.html) ·
**Explainers:** [中文 4K](docs/media/syncplan-zh.mp4) · [English 4K](docs/media/syncplan-en.mp4)

![SyncPlan architecture](docs/figures/acd_architecture.png)

## Overview

A multi-agent pipeline built from LLM calls usually works for a few steps and then falls apart. Each agent
conditions on its own local context, small deviations accumulate, and by the time the plan is visibly wrong it is
too late to repair it.

SyncPlan makes the shared state explicit — agents agree on it before acting, each keeps a synchronisation point it
can return to, and the remaining plan is revised when a subtask drifts. Three pieces carry this:

| Piece | What it does |
| --- | --- |
| Single-call planning | The coordinator emits every agent's action chain in one planning call, so the agents start from one consistent view instead of negotiating step by step. |
| Explicit synchronisation | Chains are executed against shared wait primitives (`wait_agents`, `wait_entity`). Inter-agent and agent–environment dependencies are enforced by the executor rather than assumed, and conflicting waits are caught by the deadlock detector instead of burning the horizon. |
| Adaptive correction | When an agent's subtask can no longer proceed as written, the remaining plan is revised instead of restarted; correction types (`normal` / `replan` / `terminate`) and replan counters are recorded per episode. |

The coordinator is trained in two stages: supervised fine-tuning on validated planning trajectories, then
planning-oriented RL (GRPO) with dense task progress and outcome-level execution feedback.

## Repository layout

| Path | Contents |
| --- | --- |
| [`code/syncplan/`](code/syncplan/) | The coordinator: execution loop, chain parser, wait evaluator, deadlock detector, Overcooked adapter, prompt templates, EIA (entity interaction) pipeline, and `run_distill.py`, the SFT data collection entry. |
| [`code/rl/`](code/rl/) | `llm_chain_rl`: the GRPO pipeline — vLLM inference with LoRA hot-swap, rollout/reward/train orchestrator, reward interfaces (stub plus the six-component implementation), Gradio dashboard. |
| [`code/training/`](code/training/) | LLaMA-Factory LoRA SFT scripts, training config, the 4.9 K-sample SFT set, and adapter evaluation. |
| [`code/launcher/`](code/launcher/) | Distributed launcher that drives LLaMA-Factory across machines sharing one filesystem. |
| [`docs/`](docs/) | Project page and both 4K explainers. |
| [`figures/`](figures/) | Paper figures (PDF). |

Details, requirements and per-step instructions live in **[`code/README.md`](code/README.md)**.

## Quick start

```bash
# 1. configure the LLM endpoint (api_key ships empty)
$EDITOR code/syncplan/configs/overcooked.yaml

# 2. collect SFT data (needs the Overcooked simulator, see code/README.md)
cd code/syncplan && python run_distill.py --layout symmetric_room --num_episodes 3000 --output_dir ../../runs/sft

# 3. LoRA SFT
cd ../training && ./install.sh && ./train.sh

# 4. planning-oriented RL
cd ../rl && pip install -r requirements.txt
python -m llm_chain_rl.orchestrator.main --run-id rl_v1 --total-iters 10
```

The SFT set ships with the repository, so step 3 works without running step 2 first. `python
code/syncplan/test_handcrafted.py --layout simple` checks the full execution path without any LLM call.

## Citation

```bibtex
@inproceedings{you2027syncplan,
  title     = {SyncPlan: Long-Horizon LLM Coordination with Explicit Synchronization and Adaptive Correction},
  author    = {You, Shen and Zhu, Xiaoming and Weng, Weining and Mei, Hefei and Wang, Weixuan and Li, Zhongshen
               and Li, Zeji and Wang, Ye-Wen and Liao, Zijun and Zhuo, Juchao and Wei, Yang and Qiu, Fuhao
               and Li, Siqin and Lian, Zhenjie and Gong, Danei and Ji, Junkai and Li, Xiangtao and Lin, Qiuzhen
               and Wang, Liang and Wong, Ka-Chun},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## License

MIT — see [LICENSE](code/LICENSE).
