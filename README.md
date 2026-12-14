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

**[2026-12-14](daily/2026-12-14.md)** · 窗口内最硬的进展是把"自进化是否真实发生"做成可独立裁决的工程：Hypervolve 用解耦的双循环与开放基准 RSI-Compass，在换题、清空权重与缓存后仍拿到 +13.38 个百分点并反超两款闭源旗舰；SearchEvo 把搜索智能体的 harness 拆成锁定评测层与可演进执行层，成本降 57%；Nanolize 用不可见测试的防火墙让代码重写减 45–59% 且下游读取 token 降 36.5%。它们共同指向一条线——把"验证器不可被优化者触碰、增益须在换题后仍成立"从原则写成架构约束。

**今日判断**

1. **Hypervolve / M-RSI + RSI-Compass（12-13）**：第一次把"进化机制自身"也纳入可编辑空间，并用换题 + 清空权重与缓存 + 同预算的迁移测试去判定增益是否来自研究方法本身（+13.38 点、反超两款闭源旗舰）。它把自进化系统最难的归因问题变成可复现的实验协议，直接对应 harne…
2. **SearchEvo（12-09，窗口内曝光）**：把 harness 切成锁定评测层与可演进执行层，用与裁判无关的执行信号做失败归因，成本降 57%、调用减 6.9×，且练习集上进化的 harness 零样本迁移 +15.9 分。它给出"改哪一层、用什么信号验证"的可操作切分，且避开了噪声裁判这一常见失效源。
3. **Nanolize + ASRI（12-13 曝光）**：两者从两端加固自进化的反投机面——Nanolize 用测试不可见与代码评测器把"讨好评分器"从提示词约束升级为架构约束；ASRI 用重评证明 150 个初看有效的编辑仅 22% 仍显著优于父代，把"胜者诅咒"量化成必须重评的理由。

近期：

- [2026-12-13](daily/2026-12-13.md) — 窗口内的进展集中在"如何验证自进化是否真的发生"：HarnessWeaver 把模型与 harness 的联合修订做成可准入的适应单元，首次遇到任务成功率提高 25.3 个百分点、在线 token 减少 65.5%；acemd-engine 用不可修改的验证器两次拦下"测试太弱才通过"的更快版本；RSIGames-PlayBench 把自我学习收益拆成规则与换执行器两部分，+3.94 分中 +3.08 来自后者；Anthropic 首次书面给出 AI 加速自身研发跨过内部阈值的拟合数字（AECI 斜率 2.17 倍），并把下一代预训练推迟至少六周。
- [2026-12-12](daily/2026-12-12.md) — 同一天出现两项针对自进化系统的"验证闸门"工作：StackEvolve 用四个冻结闸门拦住基准作弊型补丁，在 verl 上取得 2.32 倍整步加速且同一验证核心迁移到 vLLM/Slime；ASSAY 把每次 harness 编辑当作假设，在失败分叉点做配对反事实运行并在留出状态复测，八个设置全部领先、平均高出最强基线 5.6 分。GPT-6.3 Astra 引入最长 24 小时的持续模式，把高难度数学开放题从 67.3% 提到 78.5%，同时长视频单次问答成本从 5.11 美元降到 0.26 美元。
- [2026-12-11](daily/2026-12-11.md) — Anthropic 用 50 个 Claude 智能体的受控实验把多智能体协作失败拆成五类，并给出对照数据：规定性指令把 8 小时共享限额下的紧急修复完成率从 20% 拉到 100%，而收费、同伴制裁等激励手段基本无效、群体还会不断增殖规则；RSI-Exam 1.0 用隐藏输入测"研究方法改进是否泛化"，19 个模型-框架系统里最强的 GPT-6.2 Astra + Codex 只得 48.7 分，全部系统隐藏集都低于可见集。
- [2026-12-10](daily/2026-12-10.md) — Anthropic 与 Okta、OpenAI 的工程师把智能体身份写成 OAuth 扩展并提交 IETF：每个部署签发写明 agent 与所属组织的短期凭证、按范围授权、可单独撤销；SGLang 让流式会话把每一轮 KV 发布到共享前缀缓存，分支请求的 prefill 从 375 降到 63 token、吞吐从 2723 升到 3005 token/s，代价是无分支时损失 1–12%。

[全部 57 期 →](ARCHIVE.md)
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
