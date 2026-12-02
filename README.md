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

**[2026-12-02](daily/2026-12-02.md)** · 自进化的数据侧出现两条可复用做法：EnvOpt 把"环境生成"从孤立尝试改成可追溯的闭环数据改进，在 τ²-Bench 上给 Qwen3-4B 带来 +18.71pp，而通用 agent 基线不升反降；OPSE 让模型自己出题、用特权 hint 的学习价值筛选数据，零外部语料下 Qwen3-4B 三轮从 55.7% 升到 62.6%。同一天，Gemini 4 Carbon/Argon 标准价翻倍，开放权重的 Ergo 用 $1/$3 与每任务 $1.41 切入编程 agent——能力价格与单位成本正在同时被重估。

**今日判断**

1. **EnvOpt（11-30）**：它对自进化的数据侧给出了负面证据与正面结构——让通用 agent 自由造环境，三个模型上平均 −1.16 到 −7.03pp；把环境生成绑到可追溯训练目标并闭环回写反馈，则 +6.36 到 +16.22pp。这是本月少见的"同一变量对照"结论，直接影响经验与环境如何入库的 harne…
2. **OPSE（11-30）**：零数据自进化把数据来源问题彻底移除，并给出可计算的 hint 判据（保持多数答案、提高完成占比、分歧缩放）。Qwen3-4B 三轮 +7pp 的斜率若能在非数学任务复现，会成为自进化循环的默认数据引擎。
3. **Gemini 涨价 + Ergo（12-01）**：一边标准价翻倍、每任务 $7.76，一边 1.1T 开放权重模型以 $1/$3 与每任务 $1.41 进入同一编程场景。选型口径从"每百万 token"转向"每任务成本"，这是可直接改变 agent 循环选型决策的价格事件。

近期：

- [2026-12-01](daily/2026-12-01.md) — 同一天两组实验把 harness 的收益拆成两半：BaseRSI 用 45.5 GPU 小时把 harness 的行为写进 0.23% 的权重，之后单次调用在 10 个基准上都高于把同一 harness 放进请求的版本；MultiVerse 在 12 个模型 × 5 种 harness 上测出，端到端 harness 平均只与裸循环持平，个别组合却大幅波动——harness 的价值不在包装层，而在能否被内化、以及是否被单独度量。
- [2026-11-30](daily/2026-11-30.md) — 评测的「对照组问题」在同一天击中两端：英国 AISI 证明 agent 安全监控器的漏报率随攻击构造方法在 0.2%–23% 之间摆动两个数量级，DeepMind 的新基准证明顶级模型把简单任务答对一次容易、连对十六次难（最强模型也只有 92.4%）；同窗口中国电信把 8192 张昇腾卡训练 285B 开源旗舰的全套过程公开——训练方法论的完整披露本身正在成为新的发布形式。
- [2026-11-29](daily/2026-11-29.md) — 多智能体协作的「真实增益」被等预算标尺重审后大幅缩水——六个共享全题信息的基准上辩论类方法全部跑不过同预算多数投票；同窗口的成本数据同时显示，agent 负载全年 83% 的实际降价里只有不到 1% 来自厂商调价，缓存与开源模型迁移才是主杠杆：评估口径与省钱杠杆都在从「多加组件」转向「对齐可比基线」。
- [2026-11-28](daily/2026-11-28.md) — 省 token 的三层杠杆在同一窗口内齐了：模型侧实证「让模型自己决定压缩什么」（32K 预算下分数近三倍、prefill 再省 15%），解码侧把草稿模型做成目标模型 KV 的零缓存寄生（Agent 场景最高 4.2×），编排侧把每次查询的花钱上限写进多智能体路由（同等精度省 82%）。

[全部 45 期 →](ARCHIVE.md)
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
