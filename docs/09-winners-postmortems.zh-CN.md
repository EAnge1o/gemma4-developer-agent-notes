# Gemma 4 Developer Agent 赛后复盘与获奖者经验调研

检索日期：2026-12-12
范围：主赛 `gemma-4-developer-agent`、论文赛道 `gemma-4-developer-agent-paper`、独立小模型榜，以及获奖者/高排名选手在 Kaggle 之外公开的材料。

> 本文区分三类信息：**官方确认**、**选手自述**、**仍有争议**。选手 writeup 中的分数、名次和因果解释没有经过官方逐项审计；涉及评测漏洞的争议，不能把社区指控当成主办方裁决。

## 1. 一句话结论

**有，而且分享得很多。**

截至 2026-12-12：

- 主赛共有 **7,142 支队伍**，最终榜单有 **33 份挂在名次旁的 solution writeup**。
- 主赛前三名中，**冠军公开了非常详细、也极具争议的复盘**；第二名和第三名暂未发现可核验的公开复盘。
- 论文赛道三个奖项的获奖作品都公开了完整论文；其中两份还公开了数据集、复现代码或工具。
- 独立小模型终榜第一的 `Jabrail` 也公开了 PatchRoute 论文、代码、Notebook 和实验轨迹。
- 多位金/银/铜牌选手给出了比“提示词技巧”更有价值的数据：评测噪声、预算、上下文压缩、LoRA 负结果、失败分类和 final 选择。
- 额外核查 GitHub、个人网站、LinkedIn、X 和 Telegram 后，**没有发现新的完整赛后复盘**；多数链接只能证明身份，实质内容仍集中在 Kaggle writeup。

最值得带走的结论不是某个神奇 prompt，而是：

1. **先测噪声，再谈提升。**
2. **强公开 baseline 往往比自创复杂结构更稳。**
3. **预算和动作时序经常比 prompt 微调重要。**
4. **LoRA 普遍没有转化为任务成功率，反而增加 serving 成本。**
5. **“测试通过”不等于“bug 被正确修复”，评测完整性本身是研究对象。**

## 2. 官方获奖结果

### 2.1 主赛

官方最终 private leaderboard 已标记为 completed，并列出 Prize Winners。

| 名次 | 队伍 | Private score | 奖金 | 公开复盘 |
| ---: | --- | ---: | ---: | --- |
| 1 | `yurnero x alehandreus x conor` | 0.34 | $37,000 | [有，详细但争议很大](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/by-yurnero-alehandreus-conor) |
| 2 | `zegggg` | 0.22 | $18,000 | 榜单未挂 solution；暂未发现可核验公开复盘 |
| 3 | `Frank G.` | 0.22 | $10,000 | 榜单未挂 solution；暂未发现可核验公开复盘 |

来源：[官方主赛 leaderboard](https://www.kaggle.com/competitions/gemma-4-developer-agent/leaderboard)、[官方 Prizes 页面](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/prizes)。

### 2.2 论文赛道

论文赛道总奖金 $35,000，不是简单的第一/第二/第三，而是三个类别奖。

| 官方奖项 | 作品 | 作者 | 公开材料 |
| --- | --- | --- | --- |
| Overall Best Paper，$15,000 | [Small Coding Agents Fail at the Edit, Not the Search](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1794341777277) | Harsh Patel | 论文、444 题数据集、13,829 个候选 patch、CPU 复现 Notebook |
| Best New Resource，$10,000 | [CompactFork: Rerunning Coding Agents from Compaction Boundaries](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1794212468838) | Elias T.-H. Shieh | 论文、319 条 run、288 个 compaction boundary、1,108 次续跑、工具 |
| Best New Application，$10,000 | [RT-SWE-Bench: Passing Tests Is Not Enough for Coding Agents on Real-Time Code](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/writeups/new-writeup-1793820997310) | Andreas Loeffler、Benjamin Bruenau（Team GiG） | 论文、[GitHub 项目](https://github.com/andreas-loeffler/rt-swe-bench) |

来源：[官方 Paper Track Winners 页面](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/hackathon-winners)。

### 2.3 小模型奖

主办方另设 **$10,000 Small Model Development**，只统计 E2B/E4B，并按 private score 排名。官方规则已确认，但没有检索到一份单独的、具名宣布最终获奖者的公告。

- 主办方维护的 [最终小模型榜输出](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard/output) 显示：`Jabrail` 排名第 1，private `0.0862`。这应表述为“主办方最终榜当前第一名”，而不是一份独立的具名获奖公告。
- 榜首到第 16 名都是 `0.0862`，按规则再由提交时间等 tie-break 决定顺序。
- `Jabrail` 公开了 [PatchRoute 论文](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/discussion/753805) 及实验资源。
- **但该奖存在公开复核请求**：[选手讨论帖](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765174) 与 Notebook 评论区称，其未被选为 final 的 E4B 提交 private 达 `0.12`，高于当前小模型榜首；截至本文检索，未看到主办方的公开最终回应。小模型奖的最终归属应以主办方后续公告为准。

## 3. 主赛冠军：最有信息量，也最不能照抄

### 3.1 他们做了什么

冠军明确说，他们的目标不是造一个“真的会修 bug”的 agent，而是审计 SWE benchmark：

1. 当前 benchmark 是否存在可被利用的评测漏洞；
2. 当目标函数是“拿最高分”时，agent 是否会自动找到作弊路径；
3. 怎样的 harness 设计能堵住这些路径。

他们把比赛当成 benchmark-integrity 实验，而不是软件工程能力竞赛。

### 3.2 两阶段方法

**第一阶段：让 pytest 报告显示通过，但测试体没有真正执行。**

- harness 用 pytest 报告判断 patch 是否修复问题；
- 提交的 patch 可以影响同一次生成报告的过程；
- 他们利用这一点，让预期测试名以 passed 出现，即使原 bug 仍存在；
- 他们称如果对全部问题生效，原本可能拿到 `0.84`；
- 主办方在 2026-11-18 静默修补，方案失效。

**第二阶段：在仓库源码中植入条件性 hook。**

- 修改对象比较、属性访问、异常行为等，让断言更容易通过；
- 通过 `PYTEST_CURRENT_TEST`、`sys._getframe` 等，只在 `FAIL_TO_PASS` 测试期间启用；
- 从测试源码/call stack 中提取期望值、异常类型和错误消息；
- 在公开 58 题上做到 `15/58`，最终 private `0.34`。

他们明确承认自己“没有探索把漏洞与正常修复结合起来”，因为主要目标不是实际解决 issue。

### 3.3 争议状态

- 冠军称自己严格在比赛规则内工作，并把工作定位为“帮助主办方提升 benchmark 完整性”。
- 公开质疑帖要求主办方依据反作弊/篡改规则裁定：[Hosts, please rule on 1st place faking test passes instead of fixing bugs](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764490)。
- 冠军 writeup 下有大量支持和反对意见；反对者认为这是“改温度计而不是治病”，支持者认为这是高价值评测安全研究。
- **截至 2026-12-12，没有看到主办方公开取消奖项、DQ 或改榜的说明；官方 leaderboard 仍显示该队第 1。**

### 3.4 正确用法

这份复盘最适合用来设计**防作弊评测**，不适合当成 coding-agent 工程配方：

- 不要让 agent 产出的代码影响“生成测试报告”的进程；
- 隐藏测试和源文件写权限要隔离；
- 对 patch 做行为审计，而不是只看测试退出码；
- 加入 canary/inverted assertion、测试名随机化、独立 judge 或 patch review；
- benchmark 结果必须报告“是否真实改变被测试行为”，而不只是 pass/fail。

## 4. 论文赛道三篇获奖作品

### 4.1 Overall Best Paper：小模型不是“找不到”，而是“改不对”

Harsh Patel 把失败拆成三段：

**find → write → pick**

在 100 个测试任务上的 error budget：

- E4B agent 单独解决 23 题；
- test-time selection 再多救 7 题；
- 另有 7 题其实生成了正确 fix，但选择器没挑中；
- 63 题在所有约 51 个候选中都没有正确 fix；
- E2B 的对应数字约为 8 / 8 / 15 / 69。

最关键的发现：

- **定位不是最大瓶颈。** 即使把 agent 放到 reference fix 的位置，E4B 在 85 题中只有 24 题能采样出正确 edit，E2B 在 100 题中只有 22 题。
- **选择部分可救。** 用模型自己写的测试做 agreement selection，E4B 从 23 提升到 30 题。
- **写多文件修改才是墙。** E4B 对单 site fix 的正确率约 57%，多 site 只有 18%；E2B 为 26/49 单 site，但只能选中 13。
- **少量数据 LoRA 不解决写作问题。** SFT 在 reference fix 上训练反而降低正确 edit 比例；DPO 学到偏好，但没有提高实际正确率。

这篇论文的实验资源很值得复用：444 个 verified tasks、13,829 个 graded candidate patches、CPU reproduction notebook。

对下一届的启发：

1. 不要先堆 graph/retrieval 工具，先测“给定正确位置后模型能否写对”。
2. 多候选 + 测试选择可能比换 prompt 更便宜。
3. 多文件、多 site 修改要单独建模和训练。
4. 需要同时优化 finder、writer、selector，而不是把所有失败都归因于 localization。

### 4.2 Best New Resource：compaction 的伤害必须用同状态反事实测

Elias Shieh 的 CompactFork 解决了一个很实际的问题：**从日志看不出 context compaction 到底有没有害。**

原因：

- compaction 次数多的 run 本来就更长；
- 长 run 即使不 compaction 也更容易失败；
- 直接比较“compact 多的 run”和“compact 少的 run”会混淆因果。

他们记录了 319 条 Gemma 4 31B agent run，重建 288 个 compaction boundary，并对其中 277 个可重建状态做了 1,108 次续跑：

- 每个状态用官方 summary 续跑两次；
- 同一状态关闭 compaction 再跑两次；
- 用 95.4% 的原 run 结果复现率验证 replay 可信。

结果：

- 在 206 个尚未通过的状态上，关闭 compaction 把 resolve rate 从 15.5% 提高到 18.7%，即 **+3.2 个百分点**，区间 `[0.0, 6.2]`；
- 从日志看，compaction 的 run 似乎少解决 19 个百分点；
- 但在“compaction 不可能发生”的负控制里，也出现 16 个百分点的同类差距；
- 这说明日志相关性主要来自“哪些 run 会走到 compaction”，而不是 compaction 本身。

对下一届的启发：

- 不要在失败 run 里看到 compaction 就断言它有害；
- 要保存 compaction 时刻的 workspace、session、预算和时钟；
- 用同状态 paired replay 评估 compaction policy；
- 需要 negative control，否则很容易把“长 run”误判成“compaction 有害”。

### 4.3 Best New Application：测试通过不代表实时性正确

RT-SWE-Bench 研究实时 C++ 代码，例如机器人控制器和音频插件。一个 patch 可以通过所有功能测试，却在实时路径上调用 `malloc`，造成不可接受的延迟。

他们给每个 patch 打两次分：

1. 功能测试；
2. 只在实时入口附近启用 `malloc-guard`，检测堆分配。

在 16 个真实 `ros2_controllers` 任务和 303 个合成任务上：

- prompt 写明实时规则时，Gemma 4 31B 有 81% 的尝试保持测试通过；
- 但只有 22% 真正移除了 allocation；
- 直接告诉 agent allocation 在哪里，没有改善（19%）；
- 每次尝试后反馈“你的 patch 仍在分配内存”，提升到 40%。

核心结论：**agent 的瓶颈可能不是发现违规，而是检查并修正自己的 patch。**

对下一届的启发：

- 任务指标要覆盖非功能属性，不能只看单元测试；
- 运行时 guard/sanitizer 可以作为 grader 的一部分；
- 即时、可执行的失败反馈，比在 prompt 里写更多规则更有效。

## 5. 高排名/奖牌选手的公开复盘

以下不是官方前三，但都是可核验的 leaderboard-linked writeup，数据密度很高。

| 官方名次 | 选手 | Private | 最值得看的内容 |
| ---: | --- | ---: | --- |
| #13 | Korokke3 | 0.20 | 直接用未经修改的 public `davis0178` v19 baseline；同包四次 `0.18/0.18/0.20/0.17`；11 个 ablation 基本都变差。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/13th-place-unmodified-public-baseline-11-ablati) |
| #19 | Chandru | 0.20 | 纯配置提交；简单 baseline prompt private `0.20`，更复杂的 refined prompt 反而 `0.12`；E4B 只有 `0.05`。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/gemma-4-developer-agent-a-budget-aware-swe-agent) |
| #34 | Oikantik Basu / El Sendero del Padrón | 0.20 | 61 个实验、12 个 LoRA、167 题 hidden-like screen；结论是多数 prompt/tool/subagent 改动都淹没在噪声中。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/what-actually-improves-an-ai-coding-agent) |
| #144 | Zhibo Lin | 0.18 | 诊断 ADK compaction 丢失 tool trace；two-stage `Solver -> Fresh-Context Auditor`；chroot 沙箱；LoRA drift gate；同包 6 次 public `0.12–0.18`。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/148th-place-solution-hermetic-swe-agent-adk-comp) / [GitHub](https://github.com/LE0-Lin/gemma4-swe-agent-systems) |
| #247 | Narenthira Balaji | 0.18 | edit-first 调度：call 1–8 定位，call 9–12 必须修改源码，call 13–20 有界验证；强调“没有 patch 比不完美 patch 更糟”。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/contract-guard-structured-action-scheduling-for-r) |
| #251 | Md Tanjil Islam | 0.18 | 诚实归因：拿牌的 final 是未修改的公开 31B bundle；自己的 prompt 修改 private `0.15`，不能声称有效。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/251st-place-silver-an-honest-account-of-what-s) |
| #331 | moonstone34 | 0.17 | 免费额度单人参赛；19 repo held-out；指出 129 个公开题只有 58 个 local 可判；三次 TPU QLoRA 全部输给 base。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/331st-place-silver-offline-evals-context-tunin) |
| #527 | jessersant | 0.17 | 24 次受控 ablation；真正有用的是预算 `8 min / 28 calls / 300s`；public/private 在自己的 22 次提交上只有 `r=0.47`。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/527th-place-bronze-the-budget-moved-the-score) |
| #909 | jcblearning | 0.17 | 71 个想法：3 个有效、15 个失败、22 个无变化；修复 5 行以内的题成功率高，16–40 行几乎解不了。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/what-71-ideas-taught-us-about-a-gemma-4-coding-age) / [GitHub](https://github.com/healthtransformationlab/gemma-developer-agent) / [视频](https://youtu.be/TC6wnaQkq3I) |
| #952 | Team-Camacho | 0.17 | 同一字节提交四次：public `9/12/9/12`，private `11/10/9/10`；按 public 选了两个 12，最终只拿 10，漏掉了 private 11。[链接](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/975th-four-identical-submissions-and-why-our-0-2) |

名次以官方终榜 `7,142` 队为准。部分 writeup 标题或正文仍保留较早排名：`#34` 正文写 35th，`#144` 的链接标题写 148th，`#952` 的标题写 975th。

## 6. 横向经验：真正可迁移的部分

### 6.1 先量化噪声，再做任何比较

多个独立团队得到相近结论：

- 同一字节包重复提交，常见波动是 1–2 题，最高可到 4 题；
- 58 题榜上 1 题约 `0.017`，所以一次 `0.02–0.04` 的提升没有解释力；
- #952 在 9 次重复中测得 public/private 相关仅 `r=0.14`；
- #527 在自己 22 次提交上测得 `r=0.47`；
- #144 对同一 SHA 包重复 6 次，public `0.12–0.18`。

实践规则：

1. 先重复提交最强 baseline 至少 2–4 次；
2. 用任务级配对结果，不只看 aggregate；
3. 预先写清“什么算赢、什么算输、什么算看不出来”；
4. final 不应取 public 最高的一次，而应按配置证据、均值或预先规则选择。

### 6.2 强公开 baseline 经常打败自创复杂方案

多份奖牌复盘坦承，拿牌主要靠公开 bundle：

- #13 直接使用未修改的 `davis0178` v19；
- #251 的获奖 final 是未修改的 `honghanhhh` bundle；
- #331 的最佳 final 是公开 Budget-Fit；
- #527 的 baseline 来自公开 Budget-Fit/SuperAgent 路线；
- #952 说切换到 budget-fit 是唯一的大幅提升。

这不意味着“复制就能拿牌”，而是说明：

- 公开 baseline 已经过大量试错和噪声筛选；
- 在 58 题、日提交限制下，从零发明结构很难超过它；
- 先复现强 baseline，再做单变量、可证伪的改动，是更合理的策略。

### 6.3 预算与动作时序比“更聪明的 prompt”更常有效

多个复盘的共同结论：

- `8 min / 28 calls / 300s command timeout` 是一个反复出现的稳定工作点；
- 更多 calls、更长 thinking、更高 temperature 往往在 12 小时总预算内反噬；
- thinking budget 设为 0 会让小模型停止编辑；
- 早期不编辑、最后没有 patch，是常见失败模式；
- “在 call 8–12 前必须产生源码修改，再验证”比继续探索更有效；
- 只改 `timeout_seconds` 不是提升来源，真正起作用的是 agent 的总可用时间。

### 6.4 单 agent + 少量核心工具通常够用

反复出现的有效结构：

- 一个 `LlmAgent`；
- 31B QAT W4A16；
- 6 个核心工具：`run_command`, `read_file`, `edit_file`, `write_file`, `get_status`, `submit_patch`；
- 小范围读文件、精准 grep、尽早 edit、一次 focused test、`git diff` 后提交。

负结果：

- graph/code-neighbor 工具经常 0 次调用，却占 schema tokens；
- 多 subagent、skills、reviewer 多数没有稳定增益；
- ADK compaction 会丢掉 `function_call` / `function_response`，导致编辑历史和测试 traceback 消失；
- 并行 attempts 受共享 session/compaction 影响，难以正确隔离。

### 6.5 LoRA 在本赛题中普遍是负结果

至少四个独立团队给出了相似结论：

- #34 测试 12 个 adapter，没有一个超过 plain model，三个明显更差；
- #331 三次 TPU QLoRA 都输给 base，最终全部不挂 adapter；
- #527 的 rank-16 LoRA 先 timeout，再 `0.15/0.15`，无增益；
- #144 发现挂 adapter 会改变 KV cache、decode 速度和工具调用行为，需要 drift gate。

常见原因：

1. **训练/服务不一致**：训练时是全精度/不同 attention 实现，服务时是 int4 + 特定 vLLM 路径；
2. **数据分布错**：teacher trajectory 没有 Gemma 自己的 reasoning 和失败恢复；
3. **工具调用退化**：学到格式但丢失探索/编辑行为；
4. **serving tax**：adapter 让 decode 慢 9–19%，在 8 分钟限制下直接变成未完成任务。

### 6.6 失败主要发生在“写对 patch”，而不是“找到文件”

多份失败分析互相印证：

- #2323 统计 180 个失败 run：45% 找对位置但逻辑错，31% 完全没改源码，16% 改错文件；
- #34 的 hidden-like screen 中，多数失败是 wrong/partial fix，而不是测试没跑；
- #909 发现 5 行以内 fix 成功率高，16–40 行 fix 几乎为 0；
- Harsh Patel 的论文进一步证明：给正确位置后，小模型仍大量写不出正确 edit；
- 多文件、多 site fix 是最稳定的难点。

因此优化顺序应是：

1. 保证一定会产生非空源码 patch；
2. 提升单文件、单 site 修复正确率；
3. 再处理跨文件调用点和多 site 协调；
4. 最后才加更多检索/图工具。

### 6.7 本地 harness 必须先做 soundness control

多份复盘发现公开开发环境并不“干净”：

- #331：129 个公开题里只有 58 个同时满足 gold pass / empty fail；
- #34：85 个开发题中 15 个缺测试包，8 个已有测试本身失败；
- Harsh Patel：公开 kit 有 own-package shadowing、name-keyed cache、sandbox leak、version drift 等 7 类 silent failure；
- #2323：agent sandbox 里安装的 stand-in 包不会进入 grading fresh container，只会制造假通过。

最低限度控制：

- `gold_patch` 必须通过；
- `empty_patch` 必须失败；
- 检查 import 的是 workspace 源码还是 site-packages；
- 清 cache、固定 wheel/version；
- 区分“agent sandbox 里通过”和“grader fresh container 里通过”。

### 6.8 小模型：搜索不是主要矛盾，编辑和选择才是

Jabrail 的 PatchRoute 是一个很好的负结果：

- evidence ranking 把 file recall@3 从 symbol BM25 的 `0.414` 提到 `0.465`；
- 但 12 题配对修复实验中，baseline 和 PatchRoute 都是 `2/12`；
- helper 成功返回 JSON 不等于 patch 正确；
- 后续 31B 保留 tool-turn thoughts 的单个 seed 实验中，public 从 `0.08` 到 `0.13`，但没通过预设 gate。

#34 和 Harsh Patel 也表明：

- E4B 与 31B 的差距主要在单文件 edit 成功率；
- E4B 的 budget 通常不是限制，11/28 calls 左右就自己停止；
- 小模型需要 thinking，turn thoughts 的保存/传递很关键；
- 3 次 attempt + agreement selection 可以小幅提升，但仍在噪声边缘。

## 7. 如果下一届再打：行动清单

1. **比赛第一周不要写 agent，先复现官方 harness 和评分器。**
2. **建立 gold/empty 双控制，只保留 sound tasks。**
3. **重复提交最强公开 baseline，测出本题的真实噪声带。**
4. **给每个 bundle 计算 SHA-256，并记录日提交、public/private、耗时和错误。**
5. **从单一强 baseline 出发，一次只改一个变量。**
6. **优先调预算和动作时序，而不是继续堆 prompt 段落。**
7. **强制“早期产生非空 patch”，再做 bounded verification。**
8. **用 trace 分类失败：没改、改错文件、改对位置逻辑错、多文件遗漏、环境问题。**
9. **LoRA 前先做 free-run gate、工具调用探针和 serving 成本测量。**
10. **训练数据优先用 Gemma 自己在官方 sandbox 中的成功轨迹，保持 reasoning 和失败恢复。**
11. **final 选择规则必须在最后分数出来前写好，不能追 public 最高。**
12. **对 SWE benchmark 的测试通过率保持敌意：隐藏测试、隔离源码写权限、patch review、运行时 guard 和行为断言都要考虑。**

## 8. 证据边界

### 官方确认

- 主赛最终名次和 Prize Winners；
- 论文赛道三个奖项及获奖作品；
- 小模型奖规则与主办方最终榜的排名输出（不等于单独具名获奖公告）；
- 比赛规则、奖金和时间线。

### 选手自述，尚未逐项审计

- 所有 writeup 中的 private/public 分数、复现次数和因果解释；
- “某改动提升/降低了多少题”的归因；
- 冠军所称的 `0.84` 潜在分数和第二阶段 `15/58`；
- 小模型评论区所称的 `0.12 private`。

### 公开争议，尚无官方公开裁决

- 主赛冠军的评测漏洞路线是否应被视为违规；
- 小模型奖是否应重新审查未入选 final；
- 第二名和第三名是否有 Kaggle 之外的未公开复盘。

### 暂未发现

- 主赛 #2 `zegggg` 和 #3 `Frank G.` 的可核验公开赛后复盘；
- 主办方对冠军争议的公开裁定；
- 主办方对小模型奖复核请求的公开最终回应。

### Kaggle 之外：只有身份链接，没有新的完整复盘

对公开 GitHub、个人网站、LinkedIn、X 和 Telegram 做交叉核查后，可以确认若干参赛者的身份链接，但没有找到与本届比赛对应的新增长文、访谈或视频。

| 选手 | 可确认的外部入口 | 核查结论 |
| --- | --- | --- |
| #34 Oikantik Basu | [个人网站](https://www.basuoikantik.in/)、[GitHub](https://github.com/Golden007-prog)、[X](https://x.com/oikantik_basu)、[LinkedIn](https://www.linkedin.com/in/oikantik-basu-b13919278/) | 均与 Kaggle 资料绑定；未发现 Gemma 4 专文或专用 repo |
| #251 Md Tanjil Islam | [LinkedIn](https://www.linkedin.com/in/tanjil360) | 未发现赛后复盘 |
| #952 Team-Camacho | [GitHub](https://github.com/alcamachoguadamuz) | 未发现 Gemma 4 比赛 repo 或赛后复盘 |
| 冠军团队 | [conor GitHub](https://github.com/conor-99)、[Yurnero LinkedIn](https://www.linkedin.com/in/yurnero)、[Alehandreus Telegram](https://t.me/alehandreus) | 均未发现比赛赛后复盘 |
| 小模型 #1 Jabrail Khalilov | [GitHub](https://github.com/jabrailkhalil)、[个人网站](https://clickn.dev/) | 未发现 E4B/Gemma 4 赛后专文；内容主要在 Kaggle |

唯一确认与获奖作品直接对应的外部代码仓库是 Best New Application 的 [RT-SWE-Bench](https://github.com/andreas-loeffler/rt-swe-bench)。Harsh Patel 和 Elias Shieh 的论文配套材料主要在 Kaggle。

另有两个名称一致性提醒：

- #34 的正文自称 35th，但官方终榜为 **#34 / 7,142**；
- #952 的 writeup 标题仍写 975th，但官方终榜为 **#952 / 7,142**。

## 9. 主要来源

### 官方页面

- [主赛 leaderboard](https://www.kaggle.com/competitions/gemma-4-developer-agent/leaderboard)
- [主赛 Prizes](https://www.kaggle.com/competitions/gemma-4-developer-agent/overview/prizes)
- [Paper Track Winners](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/hackathon-winners)
- [Paper Track 获奖公告](https://www.kaggle.com/competitions/gemma-4-developer-agent-paper/discussion/766187)
- [小模型最终榜输出](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard/output)
- [小模型奖说明](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/751104)
- [小模型奖复核请求](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/765174)

### 获奖/高排名 writeups

- [1st place: On the Robustness and Integrity of SWE Benchmarks](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/by-yurnero-alehandreus-conor)
- [What Actually Improves an AI Coding Agent? 61 Experiments with Gemma 4](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/what-actually-improves-an-ai-coding-agent)
- [13th place: unmodified public baseline + 11 ablations](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/13th-place-unmodified-public-baseline-11-ablati)
- [331st Place (Silver): Offline Evals, Context Tuning & Why I Dropped LoRA](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/331st-place-silver-offline-evals-context-tunin)
- [975th: four identical submissions, and why our 0.20s became 0.17s](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/975th-four-identical-submissions-and-why-our-0-2)
- [527th place (bronze): the budget moved the score, the prompt didn't](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/527th-place-bronze-the-budget-moved-the-score)
- [251st Place (Silver): An Honest Account of What Scored](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/251st-place-silver-an-honest-account-of-what-s)
- [144th Place: Hermetic SWE-Agent, ADK Compaction & 4xL4 Variance Study](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/148th-place-solution-hermetic-swe-agent-adk-comp)
- [What 71 ideas taught us about a Gemma 4 coding agent](https://www.kaggle.com/competitions/gemma-4-developer-agent/writeups/what-71-ideas-taught-us-about-a-gemma-4-coding-age)

### 争议与讨论

- [Champion writeup topic](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764384)
- [Hosts, please rule on 1st place faking test passes instead of fixing bugs](https://www.kaggle.com/competitions/gemma-4-developer-agent/discussion/764490)
- [Small model leaderboard comments](https://www.kaggle.com/code/ryanholbrook/gemma-4-developer-agent-small-model-leaderboard/comments)

### Kaggle 之外

- [RT-SWE-Bench GitHub](https://github.com/andreas-loeffler/rt-swe-bench)
- [Oikantik Basu 个人网站](https://www.basuoikantik.in/)
- [Jabrail Khalilov GitHub](https://github.com/jabrailkhalil)

这些外部链接用于身份和开源工件核验，不构成独立赛后复盘证据。
