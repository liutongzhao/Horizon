---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 21 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [llama.cpp v1.1.1 发布：新增模型支持并重构批处理 API](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B 上线：AA 智能指数 25，可本地量化运行](#item-tech-news-3) ⭐️ 8.0/10
4. [Transformers v5.26.0 新增 Qwen4 与多模态支持](#item-tech-news-4) ⭐️ 7.0/10
5. [eMudhra d=4 ECDSA 私钥险些被恢复](#item-tech-news-5) ⭐️ 7.0/10
6. [机械工程师用 AI 智能体独建物理引擎：89 步管线缩至 15 步](#item-tech-news-6) ⭐️ 7.0/10
7. [Noema 刊文谈生成式 AI 的“智力债务”，引发 HN 关于委派编码的讨论](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [亚马逊开始外售 Annapurna 芯片](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [llama.cpp v1.1.1 发布：新增模型支持并重构批处理 API](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) ⭐️ 8.0/10

llama.cpp 发布 v1.1.1，新增对 Qwen4-35B-A3B、Amazon-FMR/Ergo（1.1T MoE）、Apertus v1.5 8B/70B 文本、MiniCPM5 MoE 和 clef-omni 等模型的支持，并将底层 ggml 更新至 v1.2.0。该版本把决策模型的批处理接口从 decision order 与 group 字段改为 pool spans 和 attention scopes：llama-ext.h 中的 llama\_batch\_ext\_set\_decision\_order\(\) 被重命名，同时新增了 pool span 与 attention scope 的设置及读取函数。llama-server 为内置 shell 工具加入后台任务，配套 X-Conversation-Id 请求头和 /tools/tasks 路由；此外还修复了共享 SWA cell 复用、KV cache 轮转节点预算、温度为 0 时的 checkpoint 重放以及多来源 CORS 等问题。

github · github-actions\[bot\] · 12月4日 08:21

**「背景」** llama.cpp 是一个基于 ggml 张量库的开源本地 LLM 推理引擎，其发版通常同步更新 ggml，本次即将 ggml 升至 v1.2.0。此版本在 llama-ext.h 中把决策模型的批处理接口从按 decision order/group 字段表达，改为由 pool span 与 attention scope 表达，并重命名了相应函数，这属于对既有扩展接口的不兼容改动。

**「对集成方的影响」** 使用决策模型批处理 API 的开发者需要迁移现有调用：llama\_batch\_ext\_set\_decision\_order\(\) 已被重命名，并需改用新增的 pool span 与 attention scope 接口；否则旧代码会因函数名和接口模型变化而编译失败。

**标签**: `#llama.cpp`, `#local LLM inference`, `#model support`, `#API changes`, `#ggml`

---

<a id="item-tech-news-2"></a>
### [Chrome 计划 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 安全博客表示，Chrome 计划从 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）的 CA 密钥，并同时讨论后量子密码迁移。该时间表针对证书颁发机构密钥，属于已公布的计划而非已经生效的变更。从现有摘要与评论看，受影响 CA 的完整名单及替代算法要求尚不明确。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** ECDSA P-256（secp256r1）是 NIST 标准化的椭圆曲线签名算法，大量证书颁发机构用它签署证书，浏览器对 HTTPS 信任链的校验正依赖这类 CA 签名密钥。在抗量子迁移方面，Chrome、Edge 和 Firefox 目前默认启用的混合密钥交换是 X25519MLKEM768，业界普遍将其视为过渡方案；基于 NIST 曲线的 SecP384r1MLKEM1024 则对应 ML-KEM-1024（NIST 第 5 级），NSA 的 CNSA 2.0 时间表要求到 2033 年全面采用这一级别。

**「对 CA 与站点运维的影响」** 按评论中引述的博文时间表，使用 ECDSA P-256（secp256r1）密钥的证书颁发机构需在 2027 年 3 月 15 日前更换签名密钥并重签相关根/中间证书，否则其签发的站点证书将在 Chrome 中失去信任；站点运维方应提前排查证书链中是否存在 P-256 的 CA 密钥并准备换发。Chrome 同时推进基于 X25519MLKEM768 的混合密钥交换，服务端与客户端需确认各自 TLS 库支持该协商组，否则连接会退回非抗量子的密钥交换方式。

**「社区讨论」** 评论者最关注 P-256 信任变更与“P-256 已被攻破”传闻之间的关系：有评论引用 Bruce Schneier 的未证实说法，但未给出技术细节，因此不能当作已确认事实。另有读者追问为何浏览器统一选择混合 X25519MLKEM768 而非 SecP384r1MLKEM1024，并询问 secp256k1 是否同样受影响；讨论中还引用了 Firefox 的后量子过渡文章作对照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome</a></li>
<li><a href="https://h2security.io/post-quantum.html">ML - KEM - 1024 Post-Quantum TLS, NIST Level 5 | H2 Security</a></li>
<li><a href="https://netguardia.com/privacy/encryption/hybrid-key-exchange-today-why-x25519-ml-kem-is-the-interim-default/">Hybrid Key Exchange Today: Why X 25519 + ML - KEM Is the Interim...</a></li>
<li><a href="https://www.encryptionconsulting.com/education-center/what-is-ecdsa/">What is ECDSA Encryption ? How Does It Work?</a></li>

</ul>
</details>

**标签**: `#HTTPS/TLS`, `#post-quantum cryptography`, `#Chrome`, `#certificate authorities`, `#ECDSA P-256`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B 上线：AA 智能指数 25，可本地量化运行](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen4-35B-A3B 的模型仓库已在 Hugging Face 上线，并在 Hacker News 引发集中讨论（788 分、178 条评论），内容涵盖基准分数、本地推理实测与输出质量对比。据 Artificial Analysis 页面，该模型在 AA Intelligence Index v5.0.2 上得分 25，低于 Mistral Large 4 的 26 和 Qwen3.8-Flash-Next 的 28。Unsloth 已放出 GGUF 量化权重并附量化分析图表；有评论者报告在 RTX 6000 MaxQ 96GB 上以 NVFP4 + DFlash2 达到 438 t/s、1M 上下文、4 路并发（FP8 为 359 t/s），并称 NVFP4 的精度损失在测量误差范围内。需要说明的是，上述吞吐与精度说法均来自社区评论，官方模型卡与详细发布说明并未包含在现有素材中。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** “35B-A3B”是 Qwen 的 MoE 命名方式：35B 指总参数规模，A3B 指每个 token 仅激活约 3B 参数。同一档位此前有 Qwen3.6-35B-A3B，提供 33K 上下文并支持函数调用、视觉和推理，因此 Qwen4-35B-A3B 是在该尺寸与部署成本区间内的后续型号。

**「影响」** 对本地部署者来说，直接变化是可以通过 Unsloth 的 GGUF 量化版本在工作站显卡上运行该模型，并按配套的量化分析图表在体积与精度之间取舍。一位评论者的图像转 HTML 对比测试显示，它还原出了此前本地模型未能做到的页面曲线布局，但同一测试中工具调用表现不佳，因此依赖函数调用的流程需要单独验证。

**「社区讨论」** 评论者对其定位看法不一：vopi 指出 25 分与 35B-A3B 的规模组合，可能像 Qwen3.8-27B 那样催生围绕它的微调生态，并好奇是否会有更小的稠密版 Qwen4；gmerc 则认为它在复杂任务的提示遵循上远不如自己日常使用的 Qwen3.8-Flash-Next。jjcm 对本地模型在图像转 HTML 上的表现表示惊喜，但同时指出工具使用不理想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://haimaker.ai/models/qwen/qwen3.6-35b-a3b">qwen/qwen3.6- 35 b - a 3 b — 33K context , $0.15/1M | haimaker.ai</a></li>
<li><a href="https://www.youtube.com/watch?v=iVrWgGR-taA">Alibaba&#x27;s Qwen 4 35 B - A 3 B IS HERE! (7x Faster, 18GB...) - YouTube</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#LLM release`, `#local inference`, `#model benchmarks`, `#open-weight models`

---

<a id="item-tech-news-4"></a>
### [Transformers v5.26.0 新增 Qwen4 与多模态支持](https://github.com/huggingface/transformers/releases/tag/v5.26.0) ⭐️ 7.0/10

Hugging Face Transformers 发布 v5.26.0，新增 Qwen4 和 Qwen4 MoE 模型支持：Qwen4ForCausalLM 和 Qwen4MoeForCausalLM 用于文本生成，Qwen4ForConditionalGeneration 和 Qwen4MoeForConditionalGeneration 接受图像与视频输入。Qwen4 结合 Gated DeltaNet、Qwen Sparse Attention、GatedResidual 连接和稠密 SwiGLU 前馈网络，文档示例使用 Qwen/Qwen4-27B 检查点；Qwen4 MoE 则采用混合专家和逐层嵌入架构。该版本还加入 Ai2 的 Molmo3、Google DeepMind 与 Google Research 的 WeatherNext 2 以及 Liquid AI 的 Liquid Codec，并包含 RotaryEmbedding 重命名和 Indexer 重构两项破坏性变更。发布说明未提供基准测试结果或独立性能数据。

github · LysandreJik · 12月4日 02:09

**「背景」** 在 Transformers 中，新增模型支持通常以新增模型类的形式实现：文本生成由 \`ForCausalLM\` 类负责，图像与视频输入由 \`ForConditionalGeneration\` 类负责，每个模型还各自配有文档页和示例 checkpoint。v5.26.0 同时带来两项破坏性变更：RotaryEmbedding 的规范化父类及重命名（\#50537）与 \`Indexer\` 重构（\#51202），并调整了 Hub kernel 兼容性，包括改用 mamba-ssm v6 和 flash-attn4 v2。发布说明还提到，Qwen4 MoE 沿用 Qwen4-Exp 所描述的混合专家与逐层嵌入架构，但未给出模型规模、训练方式或能力评测细节。

**「升级影响」** 升级到 v5.26.0 的团队应先处理两项破坏性变更：\`RotaryEmbedding\` 的 canonical parent/重命名以及 \`Indexer\` 重构都可能要求自定义模型代码跟着调整；同时使用 Hub 内核的环境需切到 mamba-ssm v6 和 flash-attn4 v2（不再需要 pip 安装 einops）。若要试用 Qwen4，文本生成应选 \`Qwen4ForCausalLM\`/\`Qwen4MoeForCausalLM\`，图像和视频输入则用 \`Qwen4ForConditionalGeneration\`/\`Qwen4MoeForConditionalGeneration\`。

**标签**: `#Hugging Face Transformers`, `#Qwen4`, `#Mixture-of-Experts`, `#Model release`, `#Open source`

---

<a id="item-tech-news-5"></a>
### [eMudhra d=4 ECDSA 私钥险些被恢复](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) ⭐️ 7.0/10

一篇密码学安全博客记录了作者如何接近恢复 eMudhra 使用 d=4 的 ECDSA 私钥，但并未真正取得该私钥。文章把问题指向密钥生成异常，并引发了对低值私钥能否被暴力破解、以及这类密钥为何会出现的讨论。现有材料未说明受影响证书的具体范围或实际利用条件。

hackernews · hannob · 12月4日 09:15 · [社区讨论](https://news.ycombinator.com/item?id=50758376)

**「背景：ECDSA 私钥为何不能太小」** 在 ECDSA 中，私钥本质上是一个整数 d，公钥则是曲线基点 G 的 d 倍（Q = dG）；正常实现会从一个接近曲线阶的极大空间中随机选取 d，使穷举不可行。若 d 小到 4 这样的值，公钥就是基点的 4 倍，攻击者从 1 开始逐个尝试小整数，几步之内即可还原私钥——这正是该事件中“弱私钥”值得警惕的原因。

**「影响」** 如果证书私钥确实取到 d=4 这类极小值，攻击者可用远低于正常 ECDSA 密钥的搜索成本推算出私钥；依赖该证书的加密连接和签名验证因此面临私钥泄露风险，相关方需要审计密钥生成时的随机源，而不能只检查算法配置。

**「社区讨论」** 评论者主要追问为何会生成 d=4 这样的低值私钥——是操作失误还是性能考虑——并讨论能否用全网爬虫或浏览器分布式尝试在短时间预算内暴力破解。也有人询问 Baby-step giant-step 是否是破解公钥时从易到难的最佳算法。

**标签**: `#cryptography`, `#security`, `#ECDSA`, `#vulnerability research`, `#web PKI`

---

<a id="item-tech-news-6"></a>
### [机械工程师用 AI 智能体独建物理引擎：89 步管线缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验的机械/产品设计工程师离开大型科技公司后，独自用编程智能体构建第一性原理工程物理引擎：由 LLM 建立符号残差方程 R\(x\)=0，独立的确定性求解器负责全部数学与目标求解。经过 1000 多次会话，代码量约 30 万行，测试套件规模约为产品的 75%；而更新后的前沿模型能用一个自由形式的智能体步骤完成多步管线，使他把原来 5 个月、89 步的无状态管线重构为 15 步，并删除约 10 万行代码。作者称重构后引擎在新领域反而更强。这是一份单一作者的第一手经验报告，并非独立验证的基准或正式分析。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 这类智能体编程把“提出方程和实现步骤”与“可靠计算”分开：LLM 负责生成符号残差方程等高层表述，确定性求解器负责数值计算和目标求解，以避免把数学正确性交给概率模型。作者原先用多步无状态管线来约束 LLM 完成复杂流程，但模型能力提升后，许多原本必要的中间步骤变得多余。

**「影响」** 对构建 LLM 管线的开发者而言，这一案例的具体教训是：模型升级可能迅速让大量脚手架过时，因此应把 LLM 生成层与确定性求解层隔离，并保留足够测试覆盖，以便在模型换代后安全删减步骤和代码。

**「社区讨论」** 有评论者认同这种工作方式会显著增加决策负担，认为智能体接管例行任务后，人面对的是连续的高难度取舍；也有人反驳“脚手架白做了”的感受，指出原有工作为后续智能体提供了必要上下文。另有评论者提醒，许多简单业务流和胶水代码岗位可能更容易受到冲击。

**标签**: `#agentic coding`, `#LLM code generation`, `#software architecture`, `#engineering design`, `#AI-assisted development`

---

<a id="item-tech-news-7"></a>
### [Noema 刊文谈生成式 AI 的“智力债务”，引发 HN 关于委派编码的讨论](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 发表文章，探讨对生成式 AI 的依赖如何积累成“智力债务”，即把理解与判断交给模型后留下的隐性成本；这属于概念性分析，而非新的实证研究或产品发布。Hacker News 的讨论集中在一条分界线上：编码工作可以交给 AI，但技术决策和对代码的理解不能一起外包。有评论者表示自己近日拒绝了一个由 AI 撰写的 PR，理由不是工具本身，而是作者必须能解释并长期维护这段代码。讨论还延伸到更普遍的担忧：让模型代替思考过程，可能反过来削弱使用者自身的能力。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「概念背景」** “智识债务”（intellectual debt）是借软件工程中 Ward Cunningham 的“技术债务”隐喻而来：依赖生成式 AI 给出流畅答案而不再追问其依据，代价会像利息一样在日后累积。据对这篇 Noema 文章的梳理，作者 James O&\#x27;Sullivan 的论述将这一概念从 Cunningham 追溯到 Jonathan Zittrain，并援引 MIT 关于“认知债务”的脑电研究以及 METR 发现的开发者使用 AI 后变慢的结果，来说明这种债务如何形成。文章于 2026 年 12 月 3 日发表。

**「评审环节的实际约束」** 对使用生成式 AI 编写代码的开发者而言，实际约束会落在代码评审环节：代码可以由工具生成，但提交者仍需理解并能概括改动，因为维护责任仍由团队承担。HN 评论中有人称已据此拒绝首个 AI 生成的 PR，理由是相关代码可能成为后续功能的基础。

**「社区讨论」** 评论者 Overdrivr 主张可以把编码委派出去，但不应委派技术决策，并称即便在 LLM 出现之前，想清楚一个功能该做什么也常要花数周，而实现只需数天。pif 说自己拒绝了第一个由 AI 写的 PR，因为团队和作者必须能维护它；dot42 则形容使用 agentic coding 时能“实时感到大脑在萎缩”，vanelsas 也认为不应把思考外包给模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.noemamag.com/intellectual-debt-after-generative-ai/">Intellectual Debt After Generative AI | NOEMA - noemamag.com</a></li>
<li><a href="https://explainx.ai/blog/intellectual-debt-generative-ai-noema-zittrain-december-2026">Intellectual Debt and AI: Cognitive Debt ChatGPT MIT Study ...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI-assisted coding`, `#developer judgment`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [亚马逊开始外售 Annapurna 芯片](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

rss · Semianalysis · 12月4日 04:01

**「背景」** 在 Re:Invent 2026 前后，亚马逊把 Annapurna 芯片团队从 AWS 体系中独立出来，直接向 CEO Andy Jassy 汇报并拥有独立损益；Jassy 也在 2026 年 Q3 财报会上确认，Trainium3 将于次年对外销售。作者由此追问：亚马逊能否把原本只在 AWS 出租的自研芯片，做成有竞争力的外售生意。

**「方案」** 作者的核心判断是，亚马逊已具备芯片、系统与软件协同设计的外售基础。Trainium3 在 InferenceX 上相对 GB300 表现出更优的每美元推理性能；新亮相的 Trainium3SR 则是面向低延迟解码的 SRAM 芯片，进入 Cerebras 和 Nvidia Groq 所在的赛道，作者称其每芯片/每机架 SRAM 更大，并能用 DRAM 池承接 KVCache，从而降低对 Cerebras 的依赖。成本上，AWS 内部只支付 BOM，而 Nvidia 客户要为 LPX 承担 70% 以上的毛利率，这给亚马逊留下明显的定价空间。Trainium4 仍处早期、尚未流片，仅披露最高 1,152 的 scale-up world size。Graviton5 的 X9gdz 通过每插槽关闭一半核心将频率提至 3.75 GHz（+14%），每核心内存带宽翻倍；亚马逊称其在 EDA 负载上比 5 GHz 的 EPYC Turin-HF 快 29%（逻辑仿真）、17%（STA）、5%（P&amp;R）和逾 2%（signoff），但作者提醒对手是 2024 年的 Zen 5，尚未面对 Zen 6 Venice，后者可能重新夺回领先。

**「启示」** 作者认为，亚马逊真正的机会不只是卖几颗芯片，而是用自研硅片和成本结构撬动由高毛利厂商主导的 merchant silicon 市场；但 Graviton5 的相对优势能否持续，仍取决于下一代 x86 的回应。

**标签**: `#AI hardware`, `#custom silicon`, `#Amazon Trainium`, `#Graviton`, `#merchant silicon`

---