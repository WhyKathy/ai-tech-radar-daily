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

**[2026-12-05](daily/2026-12-05.md)** · 两项研究同时给"自进化"降温：HarnessTax 用八个模型、三套生产 harness、四个基准证明 harness 主要改变成本而非成功率，Codex 开启子代理成本涨 3 倍而成功率不动；Waiting for Gödel 区分编辑者与被编辑对象后发现，演化出的编辑者并不稳定地产出更优编辑，只是每次编辑的 token 更少。模型侧，Qwen4-35B-A3B 以 Apache 2.0 开放 35B/3B 激活的多模态 MoE，把 100 万上下文的 KV 缓存压到单卡 8 GiB。

**今日判断**

1. **HarnessTax（12-03）**：第一次把生产 harness 按组件拆开量化，结论反直觉——八个模型上成功率几乎不随 harness 变化，成本相差 2.1 至 5.1 倍，子代理带来 3 至 14 倍成本却没有统计显著的成功率增益。这直接给出可执行的默认配置：最小工具集、关闭子代理、按单位任务成本选型。
2. **Waiting for Gödel（12-03）**：把自进化拆成编辑者与被编辑对象，发现"改得动"与"更会改"是两件事，且一个提示词变化就能抹平此前报告的编辑者优势。这是自进化评估范式层面的修正，与 12-04 期 SpatialDarwin 的 harness 演化结果构成需要并置检验的一对证据。
3. **Qwen4-35B-A3B（12-04）**：100 万上下文的 KV 缓存从 80 GiB 降到 8 GiB，且 rollout 与训练在 68 万个 logprob 上做到零位不匹配。前者改变长上下文服务的成本结构，后者把开源模型接入自进化 RL 的工程障碍从数值一致性降为算力预算。

近期：

- [2026-12-04](daily/2026-12-04.md) — 两组结果同时把 agent 的瓶颈从模型能力挪到外围结构：Adobe 让编码 agent 在冻结策略上自行进化空间推理 harness，以不足十二分之一的 token 逼近专家手写 harness；KAIST 把电脑操作 agent 的失败归因到"不看屏"，用屏幕反事实奖励把 OSWorld-Verified 从 37.6% 提到 48.0%。模型侧，2.74 万亿参数的 MiniMax M4 在规格减半的昇腾 950DT 上跑出与 GB300 同档的单芯片解码吞吐。
- [2026-12-03](daily/2026-12-03.md) — 一份 11 个设置的系统对照把 harness 的"预设"第一次变成可计价的成本项：只给 shell、自管内存与计量的 Freehand 在三个前沿模型族上全部超过 Codex、Claude Code、Gemini CLI，平均 +5.1 分、成本低 49%，而弱模型上原厂 harness 仍然更好；多智能体的短板则被定位到信息交接——7 个前沿模型 702 场协作里任务分接近满分，漏交私有约束却让接管成功率从 100% 掉到 45.6%。
- [2026-12-02](daily/2026-12-02.md) — 自进化的数据侧出现两条可复用做法：EnvOpt 把"环境生成"从孤立尝试改成可追溯的闭环数据改进，在 τ²-Bench 上给 Qwen3-4B 带来 +18.71pp，而通用 agent 基线不升反降；OPSE 让模型自己出题、用特权 hint 的学习价值筛选数据，零外部语料下 Qwen3-4B 三轮从 55.7% 升到 62.6%。同一天，Gemini 4 Carbon/Argon 标准价翻倍，开放权重的 Ergo 用 $1/$3 与每任务 $1.41 切入编程 agent——能力价格与单位成本正在同时被重估。
- [2026-12-01](daily/2026-12-01.md) — 同一天两组实验把 harness 的收益拆成两半：BaseRSI 用 45.5 GPU 小时把 harness 的行为写进 0.23% 的权重，之后单次调用在 10 个基准上都高于把同一 harness 放进请求的版本；MultiVerse 在 12 个模型 × 5 种 harness 上测出，端到端 harness 平均只与裸循环持平，个别组合却大幅波动——harness 的价值不在包装层，而在能否被内化、以及是否被单独度量。

[全部 48 期 →](ARCHIVE.md)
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
