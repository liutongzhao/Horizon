---
layout: default
title: "Horizon Summary: 2026-11-29 (ZH)"
date: 2026-11-29
lang: zh
---

> 从 7 条内容中筛选出 1 条重要资讯。

---

**科技新闻**
1. [代码驱动插图比图像模型更实用](#item-tech-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [代码驱动插图比图像模型更实用](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison 在 2026 年 11 月 28 日的文章中提出，2026 年下半年发布的前沿文本 LLM 在视觉推理和设计上明显进步，用代码生成 SVG、3D 资产、HTML/CSS 或游戏素材，比让专用图像模型直接输出位图更实用，因为前者可以继续编辑。为验证这一判断，他用 Gemini 4 Neon 在 AI Studio 中反复迭代，生成一张新西兰鸮鹦鹉保护海报；由于 AI Studio 不渲染 SVG，他通过截图指出文字溢出和图形问题，最终产物既可直接修改文字，也可在 Inkscape、Adobe Illustrator 或 Boxy SVG 中编辑。文章承认专用图像模型在照片级真实感上仍有位置，但指出其位图输出会出现放大后才显现的细节故障，文字排版一致性较差，且缺少可单独操作的图层；文末更新还提到 Ideogram 4.0 宣称可通过结构化 JSON 提示实现边界框布局控制。Willison 还称 Claude 已能生成演示文稿和网站设计，Claude Design 是围绕代码驱动图像构建的设计系统平台。

rss · Simon Willison \(AI Engineering\) · 11月28日 17:45

**「背景」** 专用图像模型（如 Stable Diffusion、DALL·E、Midjourney，以及后来的 Nano Banana、ChatGPT Images）通常直接输出位图；而文本 LLM 在编码代理环境中可生成 SVG、HTML/CSS、Canvas 或 Blender 脚本等可编辑文件。这一差异是理解 Willison 论点——代码驱动的图像更易迭代和精修——的前提。

**「影响」** 对需要反复修改图表、海报、UI 组件或游戏素材的设计师和开发者，更实际的做法是让具备编码代理能力的模型产出 SVG、HTML 或脚本文件，再把文件放进编辑器精修；若使用 AI Studio 这类不渲染 SVG 的环境，则要自行渲染或提供截图反馈。照片级图像仍应优先考虑专用图像模型。

**标签**: `#LLM code generation`, `#AI illustrations`, `#SVG design`, `#design workflows`, `#Gemini`

---