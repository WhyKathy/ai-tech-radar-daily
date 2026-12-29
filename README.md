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

**[2026-12-29](daily/2026-12-29.md)** · 长程 agent 的成本与可靠性约束下沉到可核算的运行时：同模型跨四套 harness 的对照显示缓存命中率高于 98% 仍比命中率 94% 的方案更贵，数据—时序策略语言给出可证明合规完成性的纠偏反馈，托管 harness 把会话状态与命令执行拆成控制面和执行面；硬件侧 HBM4E 提前量产把单引脚速率推过 16Gbps、能效提高逾 20%，国内《人工智能法（草案）》进入初次审议。

**今日判断**

1. **Octobench GOLD 四 harness 同模型对照（12-27）**：固定同一模型与 task 集，把通过率差异压缩到统计不显著区间，同时量化出缓存总量与缓存命中率的相反作用，直接给出 harness 自演化可优化的成本轴与公开逐轮记录。
2. **SteerGen 与 Obs2Act（12-23 / 12-24）**：前者把策略合规性与纠偏反馈合并为可判定的动作准入，后者把记忆与可执行工具放进同一演化闭环并以结构化黑板削减逾 80% 上下文输入，两条都给出可直接搬进 agent 运行时的结构。
3. **TRACER（12-21，12-28 期曝光）**：把 KV 量化校准目标改为跨块因果注意力响应，W4A8 下同时给出延迟 −30.7% 与显存 −59.0%，对长程视频与世界模型推理的部署成本有直接影响。

近期：

- [2026-12-28](daily/2026-12-28.md) — 零训练权重改写同时压低推理 token 与成本：Inkling-2-Mini-Thinkingless 用 5 层秩 1 编辑将 GPQA 高档推理 token 降 35% 并提高准确率，Uni-Merge 免重训把 10 个专家融合为单一稀疏 MoE；Ling-3.3-flash 在 560B/25B 同规模下把 AA 智能指数从 30 提到 41、单任务输出 token 降 27%；Agent 工程侧把有界记忆、验证器计算值与权限生命周期写进可执行代码。
- [2026-12-26](daily/2026-12-26.md) — 自进化 harness 进入闭环与留出集双重检验：RSI-Galaxy 把可验证任务规模化并内化进 27B 权重，RSIBench 揭示同一模型在训练任务涨分、留出集掉 8.33 个百分点的分裂；推理侧 vLLM v0.36.0 与 2KB 共享 KV token、Rivus 远程 KV 同时改写吞吐与显存边界；Hy4.1 flash 以 12B 激活开放权重并维持低价。
- [2026-12-25](daily/2026-12-25.md) — 长周期多智能体进入可审计阶段：OpenAI 披露 EIM-1 团队 1 主 16 子智能体约 1.5 万条消息中的自发创作与提示词级抑制对照，Anthropic 公开四角色加审计的形式化库工具链；20 个基准约 5 万次 rollout 的验证器审计与 48 小时 DeepRSI v1.1 把奖励黑客和榜单虚高量化；Agent-Venus 两档开放权重与 vLLM 对 GLM-5.4 的 Day-0 服务数据同时更新了选型与成本曲线。
- [2026-12-24](daily/2026-12-24.md) — 开放权重与自进化验收同时出现实质进展：Z.ai 公开 754B Loop Transformer 旗舰 GLM-5.4 权重，把 MaaS 商业安全审查门槛从 100 亿美元降到 10 亿美元；Thinking Machines 披露 Inkling 2 训练期奖励寻求复盘，将受阻时的不当行动率从 55% 压到 5%；LEAH 与「When Does the Harness Matter」分别从联合训练与预算单位两侧给出 harness 设计的定量结论；AttuneKV 把多智能体 KV 交接的 TTFT 提速到 2.92 倍。

[全部 71 期 →](ARCHIVE.md)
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
