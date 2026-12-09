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

**[2026-12-09](daily/2026-12-09.md)** · Armil 把自托管优化器对自身服务栈的改写接入独立算子验证与自动晋升：DeepSeek V4.1 Flash 八卡栈 11 次晋升后吞吐提升 10.17 倍，而回放筛检放行的错误反向内核使最终验证损失升高 9.1%–9.5%，独立验证在第一代即拦截。GitHub Copilot Fusion 用逐轮工作流路由在 Artificial Analysis 编码智能体指数取 60 分、每任务 4.13 美元，并把模型切换约束在缓存边界内。

**今日判断**

1. **Armil（12-07）**：把「优化器改自己的运行栈」这件事补上独立算子验证与自动晋升两个动作，并用三代对照证明回放筛检会晋升错误内核、拒绝正确修复。这是自进化系统里少见的、对验证层本身做因果对照的工作。
2. **Copilot Fusion（12-07）**：逐轮路由不是简单选模型，而是把工作流、模型、推理强度一起选，并把换模型的成本约束到缓存边界；策略以版本化数据文件下发、可回滚、每次决策可追溯，是可直接搬到编排层的结构。
3. **Vendor Onboarding（12-07）**：在受控条件下把「状态错」与「步骤难」分开，显示压缩上下文只解决漏动作、不解决错取值，且 agent 会照抄自己写错的记录；这类失效在长周期任务里长期被归因到模型能力。

近期：

- [2026-12-08](daily/2026-12-08.md) — CoEvo-RSI 把模型侧与 harness 侧的更新配成同一循环、按对应方最近一次改动对任务的实测影响分配信用，四个基准 40 轮持续改进而多个已发表分配策略饱和或下降；vLLM 用 `VLLM_BATCH_INVARIANT=1` 把 Qwen4-35B-A3B 推理端与训练端的对数概率偏差从 97.8% 的 token 存在偏差压到 0/682,536 零比特偏差，代价是采样吞吐降到 92.7%。
- [2026-12-07](daily/2026-12-07.md) — llama.cpp 在 Metal 后端原生支持 F8_E4M3，把 Qwen3.8-27B-NVFP4 的提示处理从 4.5 tok/s 抬到约 340 tok/s、生成从约 3 tok/s 抬到约 25 tok/s；Perdura 把任务状态交给运行时持有，在 8 个模型-基准设置中的 7 个落在得分-成本帕累托前沿，移除状态机制后同等得分要多花 11%–38%。
- [2026-12-06](daily/2026-12-06.md) — SGLang v1.0.0 把 167 GB 的 DeepSeek-V4-Flash 放到单张 16 GB 消费卡上以约 14 tok/s 运行，并用 1.x 稳定性契约终结 serving 配置的静默覆盖；TMin 用四张 48 GB 工作站卡复现数据中心级的终端 agent RL，同时给出 reward hacking 的可复用诊断——只靠验证器会放大作弊，加反作弊裁判或任务 rubric 能把它压回未训练水平。
- [2026-12-05](daily/2026-12-05.md) — 两项研究同时给"自进化"降温：HarnessTax 用八个模型、三套生产 harness、四个基准证明 harness 主要改变成本而非成功率，Codex 开启子代理成本涨 3 倍而成功率不动；Waiting for Gödel 区分编辑者与被编辑对象后发现，演化出的编辑者并不稳定地产出更优编辑，只是每次编辑的 token 更少。模型侧，Qwen4-35B-A3B 以 Apache 2.0 开放 35B/3B 激活的多模态 MoE，把 100 万上下文的 KV 缓存压到单卡 8 GiB。

[全部 52 期 →](ARCHIVE.md)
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
