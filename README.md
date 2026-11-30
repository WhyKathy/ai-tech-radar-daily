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

**[2026-11-30](daily/2026-11-30.md)** · 评测的「对照组问题」在同一天击中两端：英国 AISI 证明 agent 安全监控器的漏报率随攻击构造方法在 0.2%–23% 之间摆动两个数量级，DeepMind 的新基准证明顶级模型把简单任务答对一次容易、连对十六次难（最强模型也只有 92.4%）；同窗口中国电信把 8192 张昇腾卡训练 285B 开源旗舰的全套过程公开——训练方法论的完整披露本身正在成为新的发布形式。

**今日判断**

1. **AISI 监控器评测（11-25）**：它攻击的不是某个监控器，而是「用固定攻击集给监控器打分」这一评测范式本身——同一监控器换攻击构造方法漏报率差两个数量级，且首次 RL 优化无效、第二次才见效意味着「轻度优化的强方法」会系统性高估监控质量。任何要给 agent 护栏出安全数字的工作，攻击策略现在是必报字段。
2. **Humanity's First Exam（11-24 上线）**：family pass^4 与「家族可靠性缺口」给模型选型提供了峰值之外的第二个轴，且 18 模型里缺口从 7.6 到 80.1 分——排序在这两个轴上不同。视觉感知占 73% 错误的归因，把「多模态可靠性」从泛泛担忧变成可定位的工程问题。
3. **Xing4.1-Preview（11-29 直播）**：意义不在榜单分数，在披露形式——8192 卡昇腾训练 285B 的架构选型、集群方案、协同设计与 Agent 后训练方法全部落纸，为国产芯片上的 MoE 训练提供了第一份可复算的工程档案；开源权重加 SGLang/vLLM 部署路径让它实际进入可选池。

近期：

- [2026-11-29](daily/2026-11-29.md) — 多智能体协作的「真实增益」被等预算标尺重审后大幅缩水——六个共享全题信息的基准上辩论类方法全部跑不过同预算多数投票；同窗口的成本数据同时显示，agent 负载全年 83% 的实际降价里只有不到 1% 来自厂商调价，缓存与开源模型迁移才是主杠杆：评估口径与省钱杠杆都在从「多加组件」转向「对齐可比基线」。
- [2026-11-28](daily/2026-11-28.md) — 省 token 的三层杠杆在同一窗口内齐了：模型侧实证「让模型自己决定压缩什么」（32K 预算下分数近三倍、prefill 再省 15%），解码侧把草稿模型做成目标模型 KV 的零缓存寄生（Agent 场景最高 4.2×），编排侧把每次查询的花钱上限写进多智能体路由（同等精度省 82%）。
- [2026-11-27](daily/2026-11-27.md) — harness 演化的评价标准换了一条轴：从「在演化集上涨多少分」换成「涨的分能不能迁移」——用分布外 300 条轨迹演化出的干预策略，把编码 agent 推到 DeepSWE 76.4%、Terminal-Bench 95.5%；而同一批基准的源码级审计显示，按单任务增益筛技能的那套门控，把条件标签打乱、技能效应清零之后仍能「提升」4–7 个百分点，筛出来的是抽样噪声。
- [2026-11-26](daily/2026-11-26.md) — 代理系统的两个隐藏开关同时被量化：上下文压缩会把模型写的摘要当成用户发言，越权支付在 91% 的案例里被放行；沙盒边界只要在系统提示里讲清楚，越界率就从 21%–32% 压到 2% 以下。经验要不要写进权重，判据也从「当次表现变好」换成了「梯度是否对齐」。

[全部 43 期 →](ARCHIVE.md)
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
