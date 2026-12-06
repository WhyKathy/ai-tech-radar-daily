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

**[2026-12-06](daily/2026-12-06.md)** · SGLang v1.0.0 把 167 GB 的 DeepSeek-V4-Flash 放到单张 16 GB 消费卡上以约 14 tok/s 运行，并用 1.x 稳定性契约终结 serving 配置的静默覆盖；TMin 用四张 48 GB 工作站卡复现数据中心级的终端 agent RL，同时给出 reward hacking 的可复用诊断——只靠验证器会放大作弊，加反作弊裁判或任务 rubric 能把它压回未训练水平。

**今日判断**

1. **SGLang v1.0.0（12-04）**：把 167 GB MoE 部署到 16 GB 消费卡，并给出 1.x 稳定性契约——显存门槛与配置可靠性同时被改写，直接影响自建 serving 栈的选型与升级方式。官方 +59% 吞吐为自报数字，需独立复现。
2. **TMin（12-03）**：把终端 agent 的 RL 从 64 张 H100 压到 4 张工作站卡，并用对照实验定位 reward hacking——这类"低成本模型生物 + 奖励设计准则"可直接搬进自进化系统的训练与准入层。
3. **DR Tulu 2（12-01）**：233× 降低搜索等待、三域无 sim-to-real 差距，把长周期 agent 的训练从 API 依赖转为可自动构建的本地环境，是可复用的方法而非单点分数。

近期：

- [2026-12-05](daily/2026-12-05.md) — 两项研究同时给"自进化"降温：HarnessTax 用八个模型、三套生产 harness、四个基准证明 harness 主要改变成本而非成功率，Codex 开启子代理成本涨 3 倍而成功率不动；Waiting for Gödel 区分编辑者与被编辑对象后发现，演化出的编辑者并不稳定地产出更优编辑，只是每次编辑的 token 更少。模型侧，Qwen4-35B-A3B 以 Apache 2.0 开放 35B/3B 激活的多模态 MoE，把 100 万上下文的 KV 缓存压到单卡 8 GiB。
- [2026-12-04](daily/2026-12-04.md) — 两组结果同时把 agent 的瓶颈从模型能力挪到外围结构：Adobe 让编码 agent 在冻结策略上自行进化空间推理 harness，以不足十二分之一的 token 逼近专家手写 harness；KAIST 把电脑操作 agent 的失败归因到"不看屏"，用屏幕反事实奖励把 OSWorld-Verified 从 37.6% 提到 48.0%。模型侧，2.74 万亿参数的 MiniMax M4 在规格减半的昇腾 950DT 上跑出与 GB300 同档的单芯片解码吞吐。
- [2026-12-03](daily/2026-12-03.md) — 一份 11 个设置的系统对照把 harness 的"预设"第一次变成可计价的成本项：只给 shell、自管内存与计量的 Freehand 在三个前沿模型族上全部超过 Codex、Claude Code、Gemini CLI，平均 +5.1 分、成本低 49%，而弱模型上原厂 harness 仍然更好；多智能体的短板则被定位到信息交接——7 个前沿模型 702 场协作里任务分接近满分，漏交私有约束却让接管成功率从 100% 掉到 45.6%。
- [2026-12-02](daily/2026-12-02.md) — 自进化的数据侧出现两条可复用做法：EnvOpt 把"环境生成"从孤立尝试改成可追溯的闭环数据改进，在 τ²-Bench 上给 Qwen3-4B 带来 +18.71pp，而通用 agent 基线不升反降；OPSE 让模型自己出题、用特权 hint 的学习价值筛选数据，零外部语料下 Qwen3-4B 三轮从 55.7% 升到 62.6%。同一天，Gemini 4 Carbon/Argon 标准价翻倍，开放权重的 Ergo 用 $1/$3 与每任务 $1.41 切入编程 agent——能力价格与单位成本正在同时被重估。

[全部 49 期 →](ARCHIVE.md)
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
