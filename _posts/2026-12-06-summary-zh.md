---
layout: default
title: "Horizon Summary: 2026-12-06 (ZH)"
date: 2026-12-06
lang: zh
---

> 从 15 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [腾讯开源 Hy4 搭配 HyProver 称解决 65/140 道开放数学题](#item-tech-news-1) ⭐️ 8.0/10
2. [llama.cpp b13030 为 Metal 后端加入原生 F8\_E4M3 支持](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [腾讯开源 Hy4 搭配 HyProver 称解决 65/140 道开放数学题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究团队称，其开源的 Hy4 模型在配套 HyProver 系统辅助下，于一个含 140 道开放数学问题的基准中解决了 65 道。腾讯将这套组合定位为面向数学家的研究助手，但这是厂商报告的结果，材料未说明独立复现。讨论焦点是系统借助 Lean 的试错反馈循环和可投入的计算预算，而非模型单靠推理。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景：Lean 为何是这类系统的核心」** Lean 是一个交互式定理证明器：它要求把每一步推理写成形式化代码，并由内核逐步校验，因此一条候选证明是否成立可以被机器自动判定，而不必依赖人工审阅。这种“机器可判定”的特性让模型可以反复生成、报错、修正，把证明搜索变成可自动迭代的循环。腾讯的 HyProver 正是把 Lean 的校验结果当作反馈信号来驱动多智能体搜索。

**「影响」** 对使用开源模型做数学研究的团队而言，这一报告意味着评测应把 Lean 形式化检查、搜索预算和模型本身分开记录；否则 65/140 很容易被误读为模型单靠推理的成绩。

**「社区讨论」** 评论区的核心分歧是功劳归属：有评论者认为关键是 Lean 提供的试错反馈循环和可投入的 token/时间，而非模型智能；也有评论者强调 Hy4 为 800B 总参数、50B 激活，在 Artificial Analysis 智能指数上仅 35，认为在合适 harness 下本地 Qwen 也可能复现。另有评论引用页面说明 65 是解题总数（52 道由 Hy4 独立完成、13 道需 HyProver），并有人追问这些题目的难度与知名度。

**标签**: `#AI for mathematics`, `#theorem proving`, `#Lean`, `#open-source models`, `#benchmarking`

---

<a id="item-tech-news-2"></a>
### [llama.cpp b13030 为 Metal 后端加入原生 F8\_E4M3 支持](https://github.com/ggml-org/llama.cpp/releases/tag/b13030) ⭐️ 7.0/10

llama.cpp 发布构建 b13030，在 Metal 后端加入原生 F8\_E4M3（FP8）支持：新增反量化以及 MUL\_MAT、MUL\_MAT\_ID、GET\_ROWS、CPY、ADD、SET\_ROWS 和 FLASH\_ATTN\_EXT 的对应 kernel，并为 MUL\_MAT 与 MUL\_MAT\_ID 补上 tensor 路径和小批量 MMA 路径。据提交说明，这让 Qwen3.8-27B-NVFP4 模型完全跑在 Metal 上，图切分从 290 段降到 2 段，prompt 处理从 4.5 t/s 升至约 340 t/s，生成从约 3 t/s 升至约 25 t/s（测试机为 M5 Ultra、256GB 的 Mac Studio）。提交者还报告，M2 Ultra 上 F8 传统 mat-mat 路径从 13.65 升至 17.85 TFLOPS，与 Q8\_0 的 17.80 持平；M5 Max 的 tensor 路径从 35.09 升至 36.90 TFLOPS，约为 Q8\_0（38.10）的 97%。这些速度数字均来自 PR 作者自测而非独立复现，测试层面则是 test-backend-ops 各项全部通过，例如 F8\_E4M3 556/556、MUL\_MAT 2952/2952、FLASH\_ATTN\_EXT 5604/5604。

github · github-actions\[bot\] · 12月6日 13:51

**「背景」** NVFP4 是 4 位浮点权重量化格式，llama.cpp 在运行这类模型时依赖 F8\_E4M3 张量的反量化与相应算子。在此次改动前，Metal 后端缺少 F8\_E4M3 的原生 MUL\_MAT、GET\_ROWS、CPY、ADD、FLASH\_ATTN\_EXT 等内核，这些计算只能回退处理，导致计算图被切分为大量碎片——发布说明记录的分片数为 290。本次发布把这些反量化和内核补入 Metal 后端，分片数因此降到 2。

**「影响」** 在 Apple Silicon 上部署 NVFP4 等含 FP8 权重量化模型的用户，可因此避免因算子不支持而产生的图切分和回退，但需满足对齐条件：提交把 K 维度非 32 倍数的 F8 MUL\_MAT 与 MUL\_MAT\_ID 在 supports\_op 中直接拒绝（此前的非对齐情况会回退到 mat-vec 路径），FLASH\_ATTN\_EXT 的 F8 支持也只覆盖 32 对齐 K/V 的 F16 FA head-size 列表，其余形状仍需回退。实际收益因此取决于具体模型的维度与结构是否符合这些约束。

**标签**: `#llama.cpp`, `#Metal`, `#FP8`, `#LLM inference`, `#quantization`

---