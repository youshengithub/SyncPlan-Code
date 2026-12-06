# SyncPlan-Code

**[English](README.md) · [中文](README.zh-CN.md)**

**SyncPlan: Long-Horizon LLM Coordination with Explicit Synchronization and Adaptive Correction**（AAAI 2027）的代码发布。

**论文：** [arXiv:2608.01652](https://arxiv.org/abs/2608.01652) ·
**项目主页：** [`docs/zh.html`](docs/zh.html) ·
**讲解视频：** [中文 4K](docs/media/syncplan-zh.mp4) · [English 4K](docs/media/syncplan-en.mp4)

![SyncPlan 架构](docs/figures/acd_architecture.png)

## 简介

用 LLM 调用搭起来的多智能体流水线，通常能顺畅跑几步然后崩掉：每个 agent 只依据自己的局部上下文做条件，小偏差不断
累积，等到计划明显错了的时候已经来不及修。

SyncPlan 把共享状态显式化 —— agent 在行动前先就共享状态达成一致，每个都保留一个可以回到的同步点，当子任务偏离时
修改剩余计划而不是推倒重来。三件事支撑了这一点：

| 组成 | 作用 |
| --- | --- |
| 单次规划 | 协调器在**一次**规划调用里产出所有 agent 的动作链，让它们从同一个一致视图出发，而不是逐步协商。 |
| 显式同步 | 动作链在共享等待原语（`wait_agents`、`wait_entity`）上执行。agent 之间、agent 与环境之间的依赖由执行器强制，而不是假定成立；冲突的等待会被死锁检测捕获，不至于白耗 horizon。 |
| 自适应纠偏 | 当某个 agent 的子任务按原计划无法继续时，修改剩余计划而非重启；每次对局记录纠偏类型（`normal` / `replan` / `terminate`）与重规划计数。 |

协调器分两阶段训练：先在通过校验的规划轨迹上做监督微调，再用带有密集任务进度与结果级执行反馈的规划导向 RL（GRPO）训练。

## 仓库结构

| 路径 | 内容 |
| --- | --- |
| [`code/syncplan/`](code/syncplan/) | 协调器本体：执行循环、动作链解析、等待评估、死锁检测、Overcooked 适配层、提示词模板、EIA（实体交互）管线，以及 SFT 数据采集入口 `run_distill.py`。 |
| [`code/rl/`](code/rl/) | `llm_chain_rl`：GRPO 管线 —— 带 LoRA 热切换的 vLLM 推理、rollout/reward/train 编排器、reward 接口（桩实现 + 六分量实现）、Gradio 看板。 |
| [`code/training/`](code/training/) | LLaMA-Factory 的 LoRA SFT 脚本、训练配置、论文所用 4939 条 SFT 样本，以及适配器评测。 |
| [`code/launcher/`](code/launcher/) | 面向"多机共享同一文件系统"的 LLaMA-Factory 分布式训练启动器。 |
| [`docs/`](docs/) | 项目主页与两支 4K 讲解视频。 |
| [`figures/`](figures/) | 论文插图（PDF）。 |

环境要求、逐步说明与排错见 **[`code/README.zh-CN.md`](code/README.zh-CN.md)**。

## 快速开始

```bash
# 1. 配置 LLM 服务（api_key 默认为空）
vim code/syncplan/configs/overcooked.yaml

# 2. 采集 SFT 数据（需要 Overcooked 模拟器，见 code/README.zh-CN.md）
cd code/syncplan && python run_distill.py --layout symmetric_room --num_episodes 3000 --output_dir ../../runs/sft

# 3. LoRA 监督微调
cd ../training && ./install.sh && ./train.sh

# 4. 规划导向的强化学习
cd ../rl && pip install -r requirements.txt
python -m llm_chain_rl.orchestrator.main --run-id rl_v1 --total-iters 10
```

SFT 数据已随仓库提供，第 3 步不依赖第 2 步。想在不调用 LLM 的情况下检查整条执行链路，可运行
`python code/syncplan/test_handcrafted.py --layout simple`。

## 引用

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

## 许可证

MIT，见 [LICENSE](code/LICENSE)。
