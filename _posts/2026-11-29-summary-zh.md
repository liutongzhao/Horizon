---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 12 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [TrojanMaxxing：声称一次性在 VLM 权重中植入后门](#item-tech-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [TrojanMaxxing：声称一次性在 VLM 权重中植入后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇编号为 arXiv 2611.27425 的论文提出 TrojanMaxxing，声称可通过权重空间编辑，一次性把后门植入视觉语言模型（VLM）。其做法不是改动训练数据或推理接口，而是直接编辑模型权重，使模型在特定触发条件下产生攻击者选定的输出。当前条目没有提供论文正文、所测试的模型清单、成功率或独立复现结果，因此这仍是待验证的预印本主张。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** 所谓权重空间编程（weight-space programming, WSP）此前已被用于直接编辑模型权重，以提升模型在数学推理、医学问答等基准上的表现。TrojanMaxxing 的做法是把视觉语言模型的后门植入重新表述为一项 WSP 任务，即通过智能体检查和定向修改权重，并配合设计一个肉眼难以察觉的视觉触发条件。

**「影响」** 对依赖第三方权重的团队而言，这一主张若成立，风险就落在权重供应链而非仅是输入过滤：下载到的权重可能在未重新训练的情况下已被植入触发行为，因此需要更强的来源与完整性核验，而不能只依赖模型卡或基准分数。

**「社区讨论」** 评论区的核心争议是这算不算传统意义上的后门：jameshart 认为，对攻击者可控输入的错误处理本就不该被信任，因而把它称为后门会模糊概念；meindnoch 则主张把模型视作程序二进制，不应运行来源不可信的模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425">[2611.27425] TrojanMaxxing: One-shotting VLM Backdoors with ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoors`, `#model weights`, `#arXiv`

---