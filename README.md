<div align="center">
  <img src="assets/header.svg" alt="AI Tech Radar" width="100%">

  <p>
    <a href="https://whykathy.github.io/ai-tech-radar-daily/"><img src="https://img.shields.io/badge/在线浏览-GitHub_Pages-0969da?style=for-the-badge&logo=githubpages&logoColor=white" alt="在线浏览"></a>
    <a href="feed.xml"><img src="https://img.shields.io/badge/RSS-订阅-f97316?style=for-the-badge&logo=rss&logoColor=white" alt="RSS"></a>
    <img src="https://img.shields.io/badge/节奏-每日_09%3A00_CST-2ea44f?style=for-the-badge" alt="节奏">
    <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="License"></a>
  </p>

  <p>
    <a href="ARCHIVE.md"><img src="https://img.shields.io/badge/归档-ARCHIVE-334155?style=flat-square" alt="归档"></a>
    <a href="https://github.com/WhyKathy/ai-tech-radar-daily/commits/main"><img src="https://img.shields.io/github/commit-activity/m/WhyKathy/ai-tech-radar-daily?label=commits%2Fmonth&style=flat-square&color=0ea5e9" alt="commits"></a>
    <a href="https://github.com/WhyKathy/ai-tech-radar-daily/issues/new/choose"><img src="https://img.shields.io/badge/反馈-开_Issue-8b5cf6?style=flat-square&logo=github" alt="反馈"></a>
    <img src="https://img.shields.io/badge/待核实-全文≤2_条-eab308?style=flat-square" alt="待核实">
  </p>
</div>

每天一份中文技术日报，聚焦 **Agent 架构与自进化、训练与推理方法、推理成本、模型与评测**的真实进展。只收改变了能力边界、单位成本或做法的信息；行业动态作为背景放在开篇，不单独成章。

[在线浏览](https://whykathy.github.io/ai-tech-radar-daily/) · [浏览全部归档](ARCHIVE.md) · [RSS 订阅](feed.xml) · [收录口径](#-收录口径) · [反馈与纠错](https://github.com/WhyKathy/ai-tech-radar-daily/issues/new/choose)

<!-- latest:start -->
## 📡 最新一期

**[2026-12-18](daily/2026-12-18.md)** · 窗口内最硬的两条落在"自进化 harness 怎么选方向"与"多智能体怎么训练"上：NavRSI 用动态 Pareto 前沿在效用、安全、token 与工具调用成本之间选优化方向，30 个设置中 23 个取得最高前沿超体积、中位改进 23%；Perplexity 开源 321B 的 Hydra 1 Flash，用异步多智能体强化学习训练共享权重的同伴团队，团队从 1 扩到 4 把 WANDR 均分从 65.5% 推到 80.6%、建模延迟从 97 分钟降到 69.3 分钟。推理侧，Reprise 在上下文压缩后复用工具响应缓存，SWE-Bench Pro 与 BrowseComp-Plus 上精度距全量重算 1.66% 以内，较最强复用基线最多把超时率降低 47.17%。

**今日判断**

1. **Hydra 1 Flash（12-16）**：把"多智能体协作"变成可以用结果奖励训练的能力，不对同伴间消息做强监督，同伴共享权重、共享留言板、各自在沙箱执行；K=1 到 K=4 同时提升均分并降低建模延迟，还给出了 MIT 权重与 Apache-2.0 harness。这是开放权重模型少见的把"模型加同伴团队"作…
2. **NavRSI（12-16）**：直接回应 harness 自进化里最难的两件事——多目标下该改什么、改动能有多大把握命中。Pareto 前沿做方向选择、NavSkill 做按目标的经验复用，并给出了"既有方法 41% 的定向修改根本没提升目标"这一诊断，适合作为多目标自进化系统的评测与搜索基线。
3. **Reprise（12-16）**：长程 agent 的 token 大头是工具响应，压缩之后重放又贵又易超时。Reprise 用投影引导重建 KV 与循环状态，精度距全量重算 1.66% 以内、较最强复用基线最多降超时率 47.17%，在特定设置下超时率从 15.33% 降到 0.67%，是能直接落到长程 agen…

近期：

- [2026-12-17](daily/2026-12-17.md) — 窗口内最硬的两条都落在"自进化如何被训练与验收"上：Sage Evolve 用与训练解耦的动态题库做能力观测，开源双循环框架把 35B MoE 推到 RULER 128K 97.8；TraceGym 把 agent 的失败直接合成成可执行训练环境，把 Terminal-Bench 2.1 成功率从 48.8% 抬到 56.2%，高于同池强化学习的 50.3%。同期 RSI-Index 把 13 个基准的 104 个长周期任务压到统一加权尺，728 次运行显示 Opus 5.5 与 Sonnet 5.5 仅差 0.14 分，却掩盖最高 50 分的跨基准分歧。
- [2026-12-16](daily/2026-12-16.md) — 窗口内最硬的两条都落在"自进化如何被约束"上：Zevo 把自我改进从 harness 调到完整模型开发生命周期，在 14 组运行、3,224 GPU 小时后于留出集超过起始模型 11.79 个百分点、超过人类训练参考 4.57 个百分点并开源全部轨迹；Onus 给出无验证器场景下"证明更优才保留"的准入规则，把保留最高分候选所接受的纯噪声从 30% 压到 0.07%。同期 RSI-Drift 显示环境静默变更后专有模型同任务准确率由 91–100% 跌至 41–60%，且逾 83% 的错误结果被报为完成。
- [2026-12-15](daily/2026-12-15.md) — 窗口内最硬的进展集中在"把 harness 自改进做成可验证、可计价的工程"：HarnessWorld 用世界模型预测编辑效果，实测任务执行减少逾 60%、GPU 时降 44.2%；RedRSI-Serve 以无损校验加热替换把生产推理引擎的每次验证延迟最多压低 90%；Improving the Improver 给出反证——让 agent 改写"改写自身 harness 的那个 agent"，收益跨代波动而不复合。同期 DeepSeek V4.1-Flash-1214 以 MIT 权重开源，并把"给自己写算子、搭训练框架"设为训练目标，昇腾算子解决率由 1017 版的 50.0% 升至 65.3%。
- [2026-12-14](daily/2026-12-14.md) — 窗口内最硬的进展是把"自进化是否真实发生"做成可独立裁决的工程：Hypervolve 用解耦的双循环与开放基准 RSI-Compass，在换题、清空权重与缓存后仍拿到 +13.38 个百分点并反超两款闭源旗舰；SearchEvo 把搜索智能体的 harness 拆成锁定评测层与可演进执行层，成本降 57%；Nanolize 用不可见测试的防火墙让代码重写减 45–59% 且下游读取 token 降 36.5%。它们共同指向一条线——把"验证器不可被优化者触碰、增益须在换题后仍成立"从原则写成架构约束。

[全部 61 期 →](ARCHIVE.md)
<!-- latest:end -->

## 🎯 收录口径

一条技术信息要进雷达，必须至少满足一条：

| | 判据 | 意味着什么 |
|:--:|------|-----------|
| 🚀 | **改变能力边界** | 之前做不到的，现在能做到了 |
| 💰 | **改变单位成本** | 同样效果，钱或时间降一个档 |
| 🔧 | **改变做法** | 工程上该换个方式干了 |

> [!WARNING]
> **明确不收**：纯榜单刷分、纯增量调参、无代码无细节的厂商博客、应用层产品发布、与技术路线无关的融资。

行业信息（融资与估值、数据中心与电力、诉讼与监管、平台对 agent 的准入）不单独成章，放在开篇「行业动态」，只陈述发生了什么以及它改变了什么，最多 4 条。

## 🧱 每期结构

每份 `daily/YYYY-MM-DD.md` 包含：今日一句话、行业动态、Agent 架构与工程、论文与方法、模型与开源、推理成本与基础设施、评测与基准、今日判断、覆盖与不确定，以及附录 · 今日索引（arXiv 新投稿 / Hugging Face trending / GitHub trending 的原始列表）。

> [!NOTE]
> 正文中某节当天没有达标内容就**整节省略**，不写占位、不凑数。**附录不受此限**——它是原始流，只列标题与链接，不做筛选与判断，用来扫读定位；判断只发生在正文。

## ✅ 事实标准

- 📅 每条信息都带发布日期与来源链接。
- ⚠️ 无法从检索结果确认的关键事实标注「待核实」，全文最多 2 条。
- 📄 只读标题、未读摘要的论文标注「仅标题，方法待核实」，不描述其方法。
- 🔁 同一事件无实质新进展不重复收录；有进展写「更新：」并保留原日期。

## ⚙️ 更新机制

- 每天 09:00（CST）由定时任务检索过去 48 小时的进展，按内部生成规范 `PROMPT.md` 生成 `daily/YYYY-MM-DD.md`（该文件不随仓库发布）。
- 发布前 [`scripts/build_index.py`](scripts/build_index.py) 从全部日报派生 `ARCHIVE.md`、`feed.xml`、本页的「最新一期」与 `index.html`；[`scripts/check_report.py`](scripts/check_report.py) 检查章节、来源链接、待核实数量与公开文风。
- 在线浏览页首屏直接内嵌**最新一期全文**与「今日速览」，无需点开 md；左侧选日期可切换往期。
- 手动重建门面：`python3 scripts/build_index.py`；手动质检：`python3 scripts/check_report.py 2026-11-28`。

## 💬 反馈

发现事实错误、失效链接，或想推荐值得收录的源，请[开一个 Issue](https://github.com/WhyKathy/ai-tech-radar-daily/issues/new/choose)。日报由 AI 辅助检索整理，关键结论请结合原文阅读。

## 📄 License

[MIT](LICENSE)

<div align="center">
  <sub>每日扫描 · 只报改变边界、成本或做法的信号</sub>
</div>
