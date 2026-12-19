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

**[2026-12-19](daily/2026-12-19.md)** · 两天里最值得看的是自进化与上下文管理两端的可审计化：Recurva 把递归自改进拆成可执行、可审计的嵌套循环，并测出两层 harness 改进只在有客观在线反馈的 CyberGym 上生效（28.47%→42.87%）；Self-Induced Livelock 在六个已发布 harness 里复现了压缩式上下文管理导致的死循环，单次空转送出 1.32 亿输入 token。模型侧，Google 以与 Gemini Hydrogen 相同的每百万输入 1.50 美元、输出 7.50 美元发布 Gemini Helium，最强制思考档把 AA 智能指数从 50 推到 55；实时语音侧，Meta Muse Realtime Voice 以 87 分、每小时输入音频 1.41 美元进入语音到语音 API，OpenAI GPT-Live-1.2 把全双工视频做进默认语音模型。

**今日判断**

1. **Gemini Helium（12-18）**：挂牌价与上一代相同、上下文同为 100 万，但默认档输出 token 少逾四成、最强制思考档 AA 指数从 50 升到 55，且在 Agent Arena 上把单任务中位耗时压掉 43%、成本压到 1.25 美元；它明确被 Google 定位为并行子代理和执行层模型，直…
2. **Recurva（12-17）**：递归自改进长期缺少能区分系统变强与改进机制变强的实验结构。Recurva 用嵌套循环、可见反馈与封存留出的隔离、分层资源计量和事件日志回答这个问题，同时给出 Harvey LAB 零增益、保留阈值落在噪声内两个负面结果；按作者说明将开源，适合作为自进化系统的评测基线。
3. **Self-Induced Livelock（12-17）**：上下文压缩是几乎所有长程 harness 的标配，这篇在六个已发布 harness 中把它复现成可预测的死循环（62 个结果命中 60 个），并给出只用未见工具调用新文本作判据的监控器，在留出设置上拦住全部脚本循环、少转发 86.8%–99.8% 的 t…

近期：

- [2026-12-18](daily/2026-12-18.md) — 窗口内最硬的两条落在"自进化 harness 怎么选方向"与"多智能体怎么训练"上：NavRSI 用动态 Pareto 前沿在效用、安全、token 与工具调用成本之间选优化方向，30 个设置中 23 个取得最高前沿超体积、中位改进 23%；Perplexity 开源 321B 的 Hydra 1 Flash，用异步多智能体强化学习训练共享权重的同伴团队，团队从 1 扩到 4 把 WANDR 均分从 65.5% 推到 80.6%、建模延迟从 97 分钟降到 69.3 分钟。推理侧，Reprise 在上下文压缩后复用工具响应缓存，SWE-Bench Pro 与 BrowseComp-Plus 上精度距全量重算 1.66% 以内，较最强复用基线最多把超时率降低 47.17%。
- [2026-12-17](daily/2026-12-17.md) — 窗口内最硬的两条都落在"自进化如何被训练与验收"上：Sage Evolve 用与训练解耦的动态题库做能力观测，开源双循环框架把 35B MoE 推到 RULER 128K 97.8；TraceGym 把 agent 的失败直接合成成可执行训练环境，把 Terminal-Bench 2.1 成功率从 48.8% 抬到 56.2%，高于同池强化学习的 50.3%。同期 RSI-Index 把 13 个基准的 104 个长周期任务压到统一加权尺，728 次运行显示 Opus 5.5 与 Sonnet 5.5 仅差 0.14 分，却掩盖最高 50 分的跨基准分歧。
- [2026-12-16](daily/2026-12-16.md) — 窗口内最硬的两条都落在"自进化如何被约束"上：Zevo 把自我改进从 harness 调到完整模型开发生命周期，在 14 组运行、3,224 GPU 小时后于留出集超过起始模型 11.79 个百分点、超过人类训练参考 4.57 个百分点并开源全部轨迹；Onus 给出无验证器场景下"证明更优才保留"的准入规则，把保留最高分候选所接受的纯噪声从 30% 压到 0.07%。同期 RSI-Drift 显示环境静默变更后专有模型同任务准确率由 91–100% 跌至 41–60%，且逾 83% 的错误结果被报为完成。
- [2026-12-15](daily/2026-12-15.md) — 窗口内最硬的进展集中在"把 harness 自改进做成可验证、可计价的工程"：HarnessWorld 用世界模型预测编辑效果，实测任务执行减少逾 60%、GPU 时降 44.2%；RedRSI-Serve 以无损校验加热替换把生产推理引擎的每次验证延迟最多压低 90%；Improving the Improver 给出反证——让 agent 改写"改写自身 harness 的那个 agent"，收益跨代波动而不复合。同期 DeepSeek V4.1-Flash-1214 以 MIT 权重开源，并把"给自己写算子、搭训练框架"设为训练目标，昇腾算子解决率由 1017 版的 50.0% 升至 65.3%。

[全部 62 期 →](ARCHIVE.md)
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
