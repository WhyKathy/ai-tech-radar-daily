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

**[2026-12-01](daily/2026-12-01.md)** · 同一天两组实验把 harness 的收益拆成两半：BaseRSI 用 45.5 GPU 小时把 harness 的行为写进 0.23% 的权重，之后单次调用在 10 个基准上都高于把同一 harness 放进请求的版本；MultiVerse 在 12 个模型 × 5 种 harness 上测出，端到端 harness 平均只与裸循环持平，个别组合却大幅波动——harness 的价值不在包装层，而在能否被内化、以及是否被单独度量。

**今日判断**

1. **BaseRSI（11-18 提交，11-30 日榜）**：它给「harness 收益」标了价——45.5 GPU 小时、0.23% 权重、分布内 +11.7、分布外 +6.1，且编辑后单次调用就高于把 harness 放进请求的版本。此前自进化只有「改提示/工具」与「改权重」两条路，前者收益留在模型外、后者要求完整…
2. **MultiVerse（11-27）**：它提供了 harness 市场缺少的负对照——12 个模型 × 5 种 harness，端到端 harness 平均与裸循环几乎相同，但个别组合大幅波动，且 29.5% 的多轮尝试根本没向用户要信息。任何按 harness 报增益的结论，从此需要同模型配对测量；「会不会问」也…
3. **SkillACE（11-27）**：它把「经验怎么组织」变成有对照答案的选择——按错误类别分区比全局单一 Skill、按场景切分、混合失败样本高 4–7 分，每任务 Skill 开销 2.5K token 仍低于基线。这比「多存经验」更接近可复用的方法。

近期：

- [2026-11-30](daily/2026-11-30.md) — 评测的「对照组问题」在同一天击中两端：英国 AISI 证明 agent 安全监控器的漏报率随攻击构造方法在 0.2%–23% 之间摆动两个数量级，DeepMind 的新基准证明顶级模型把简单任务答对一次容易、连对十六次难（最强模型也只有 92.4%）；同窗口中国电信把 8192 张昇腾卡训练 285B 开源旗舰的全套过程公开——训练方法论的完整披露本身正在成为新的发布形式。
- [2026-11-29](daily/2026-11-29.md) — 多智能体协作的「真实增益」被等预算标尺重审后大幅缩水——六个共享全题信息的基准上辩论类方法全部跑不过同预算多数投票；同窗口的成本数据同时显示，agent 负载全年 83% 的实际降价里只有不到 1% 来自厂商调价，缓存与开源模型迁移才是主杠杆：评估口径与省钱杠杆都在从「多加组件」转向「对齐可比基线」。
- [2026-11-28](daily/2026-11-28.md) — 省 token 的三层杠杆在同一窗口内齐了：模型侧实证「让模型自己决定压缩什么」（32K 预算下分数近三倍、prefill 再省 15%），解码侧把草稿模型做成目标模型 KV 的零缓存寄生（Agent 场景最高 4.2×），编排侧把每次查询的花钱上限写进多智能体路由（同等精度省 82%）。
- [2026-11-27](daily/2026-11-27.md) — harness 演化的评价标准换了一条轴：从「在演化集上涨多少分」换成「涨的分能不能迁移」——用分布外 300 条轨迹演化出的干预策略，把编码 agent 推到 DeepSWE 76.4%、Terminal-Bench 95.5%；而同一批基准的源码级审计显示，按单任务增益筛技能的那套门控，把条件标签打乱、技能效应清零之后仍能「提升」4–7 个百分点，筛出来的是抽样噪声。

[全部 44 期 →](ARCHIVE.md)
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
