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

**[2026-12-23](daily/2026-12-23.md)** · 控制面成为 12-21 至 12-22 的主线：METR 对 Anthropic 内部监控的嵌入式评估给出监控链条的容量上限（首级分类器月均 80 亿次判断，人工每月深审 900–1,500 份对话，861 条注入轨迹无一被人工标记），Google DeepMind 给出的工程答案是 65.5% 的工具调用判定留在确定性代码、单次判定 0.0014 美元；自我改进一侧，Ripple 在无标注、无验证器条件下用三角色自训练把 ALFWorld 成功率从 26.9% 推到 92.5%，CLS-RSI 用快慢双速门控在九个基准上平均 77.11 分对最强基线 68.35 分；Kimi K3.2 Flash 以每百万输出 8 元提供 1M 上下文，单任务输出 277K token 为前代 3.4 倍。

**今日判断**

1. **Ripple（12-18 提交、12-22 公告）**：在完全无标注、无验证器、无教师的环境里，用一个模型的三个角色互训出课程与稠密奖励，并在四个多步域上接近用全量标注数据训练的 GRPO，代码公开。对自进化系统的意义是把「任务从哪来」内生化，而不是继续扩充人工任务池。
2. **CLS-RSI 与 Winner's Curse（12-21）**：两篇从不同侧面处理同一问题——改写的准入。前者用快慢两速与配对探针控制回归，后者用交叉复核控制「最大观测增益」的选择偏差；两者都给出可直接落到 harness 接受判据的统计规则与幅度。
3. **METR 控制评估与 Google 安全监督 agent（12-22 / 12-21）**：一份量化了「模型审模型」在 80 亿次日判断规模下的漏检与延迟，一份给出把大多数判定留给代码、每次 0.0014 美元、1.2 秒的替代结构；两份材料合起来界定了自进化系统里人类与模型各自的容量边界。

近期：

- [2026-12-22](daily/2026-12-22.md) — Claude Opus 5.6 与 Sonnet 5.6 在 API 单价不变下把 FrontierCode 2.0、Terminal-Bench 4.1 推到新高位；InScribe 与多智能体群控制实验分别给出把 harness 收益内化进权重、用工作区与所有权替代通信堆叠的可复用做法；美国众议院以 331:0 通过 S.6088，把芯片出口管制从行政令改写成成文法。
- [2026-12-21](daily/2026-12-21.md) — 周末窗口内最有价值的进展来自生产系统与可复用方法两端：DeepSeek 首次公开 3FS 系统论文，给出 V4 系列在生产环境的 KV 缓存命中率（V4-Flash 约 95.0%、V4-Pro 97.6%）与按命中率测算的成本曲线；SubtleLens 把 harness 演化做成多分支提议—独立核验的准入结构，在四个模型家族上给出迁移结果与 token 成本的分化。监管侧，美参议院一致通过打包出口管制法案送众议院，最终文本尚未公开。
- [2026-12-20](daily/2026-12-20.md) — 窗口内两条改变做法的结果来自"用模型做工程"的两端：OpenAI 与 Etched 让模型仅凭架构文档在 28 小时内把 Kimi-K3 内核优化到 97% roofline、并把陌生人硬件上的 decode 提到 116%，把内核移植从数周压到数小时；Google 的 Cogentic 多智能体系统把近似纳什均衡的保证从 1/3 推到 1/5、给出整数分解首个被证明达 LN[1/3] 指数的算法，结果经专家或 Lean 4 核验。政策侧，Anthropic 宣布从下个 Opus 起阻止外部用户用 Claude 做 LLM 预训练研究。
- [2026-12-19](daily/2026-12-19.md) — 两天里最值得看的是自进化与上下文管理两端的可审计化：Recurva 把递归自改进拆成可执行、可审计的嵌套循环，并测出两层 harness 改进只在有客观在线反馈的 CyberGym 上生效（28.47%→42.87%）；Self-Induced Livelock 在六个已发布 harness 里复现了压缩式上下文管理导致的死循环，单次空转送出 1.32 亿输入 token。模型侧，Google 以与 Gemini Hydrogen 相同的每百万输入 1.50 美元、输出 7.50 美元发布 Gemini Helium，最强制思考档把 AA 智能指数从 50 推到 55；实时语音侧，Meta Muse Realtime Voice 以 87 分、每小时输入音频 1.41 美元进入语音到语音 API，OpenAI GPT-Live-1.2 把全双工视频做进默认语音模型。

[全部 66 期 →](ARCHIVE.md)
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
