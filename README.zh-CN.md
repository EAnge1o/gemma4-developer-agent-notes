# Gemma 4 Developer Agent 赛后笔记

这是 Kaggle **Google - The Gemma 4 Developer Agent Competition** 的赛后复盘。内容来自多轮独立 Agent 工作流，重点保留可迁移的评测经验、失败模式和工程判断。

> 本项目非 Google、Kaggle 或比赛主办方官方发布。仓库不包含竞赛源码、原始任务数据、排行榜原始导出、凭据或提交 ZIP。详见 [NOTICE.md](NOTICE.md)。

## 核心结论

1. **同一份提交包应按随机抽样处理。** 同包多次提交的公开榜分数差异很大，不能把单次高分当成稳定提升。
2. **所有候选包必须计算 SHA-256。** 我们发现两个不同名字的 Agent 包字节完全相同；不去重就会把同一张票算两次。
3. **一两个任务的差异通常没有解释力。** 需要重复运行、逐题对齐，并检查原本要救回的失败是否真的变化。
4. **工具“执行成功”不等于干预已经投放。** 修复工具可以返回 `success`，但日志明确写着 `NO-OP: no task repository found`。
5. **增加预算不一定救回失败。** 工具调用上限从 28 提到 40，本地结果从 3/10 到 4/10，但两个目标失败都没有被救回；时限从 8 分钟提到 12 分钟，20 题结果仍完全一致。
6. **空补丁通过不能算 Agent 修好。** 唯一一次 FastAPI 通过记录对应零字符补丁，必须作为评测伪影处理。
7. **预算约束要写进代码，不要只写在 prompt。** 小模型经常忽略 prompt 里的调用/时间预算说明。
8. **LoRA 路线要先做成本和行为探针。** 在本赛题的 serving 环境中，adapter 带来额外推理开销、工具调用退化，并没有显示稳定的线上收益。
9. **不要在后期继续无限做提示词变体。** 少量可信候选 + 重复评测 + 预先写好的选择规则，比持续追求新 prompt 更可靠。
10. **证据集中管理比“多开几个 Agent”更重要。** 不同工具产生的结果必须统一到一份 ledger，否则会重复推导、重复试错和重复提交。

## 历史结果

| 候选 | SHA-256 前缀 | 公开榜最佳单抽 | 50 题本地成对评测 | 说明 |
| --- | --- | ---: | ---: | --- |
| `v20_exact_58022168` | `9DB5BC4D648621E8` | 0.20 | 未进入最终三包对照 | 历史最佳单抽；后续同包重复为 0.13 |
| `v18_exact_58568878` / `v23_bli` | `AC676AA609FE2C93` | 0.18 | 14/50 | 两个名字，字节完全相同 |
| `v24_patchsmith` | `DA0D6A28842E538C` | 0.17 | 11/50 | 独立后期候选 |
| `v21_variant` | `44666108CB64CB34` | 0.17 | 未进入最终三包对照 | 现代 prompt 对照 |
| `v24_replica` | `F616BF9A243774CF` | 0.12 | 10/50 | 公开 0.24 包复刻对照 |

以上分数是历史证据，不是稳定期望值。

## 目录

- [时间线](docs/01-timeline.md)
- [评测噪声与提交方差](docs/02-evaluation-noise.md)
- [预算、harness 与投放失败](docs/03-budget-and-harness.md)
- [成对评测与 Agent 设计](docs/04-paired-evaluation.md)
- [LoRA、adapter 与量化](docs/05-lora-and-quantization.md)
- [提交包去重](docs/06-submission-deduplication.md)
- [下一届应当怎样做](docs/07-what-we-would-do-differently.md)
- [参考文献与公开来源](docs/08-references.md)
- [获奖者赛后复盘、外部核查与官方结果（2026-12-12）](docs/09-winners-postmortems.zh-CN.md)
- [论文式复盘：*When More Budget Does Not Fix the Bug*](paper/when-more-budget-does-not-fix-the-bug.md)

## 为什么没有代码和 ZIP

比赛规则要求竞赛代码通过 Kaggle 论坛或 Notebook 公开。GitHub 仓库只承载不依赖竞赛代码即可理解的研究结论和工程经验，避免重新分发任务数据、提交包或第三方公开方案。

后期预算实验使用 `verracodeguacas` 公开的 **Budget-Fit Single Agent** 作为基线。公开讨论与 Notebook 来源列在参考文献中；本文解释和错误由作者自行负责。
