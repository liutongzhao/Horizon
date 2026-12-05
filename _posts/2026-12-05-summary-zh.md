---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 21 条内容中筛选出 2 条重要资讯。

---

**科技新闻**
1. [OpenAI 与 Anthropic 称发现互联网加密数学弱点](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 默认生成密钥改为 ECDSA NISTP384](#item-tech-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 与 Anthropic 称发现互联网加密数学弱点](https://www.anthropic.com/news/joint-statement-cryptography) ⭐️ 8.0/10

OpenAI 与 Anthropic 在联合声明中称，两家机构的研究人员在测试未发布模型时，分别发现了保护互联网的部分密码学算法存在弱点；这些弱点位于底层数学中，且一直存在。声明强调，相关发现不影响 NIST 的后量子密码标准，也不构成对公众的即时威胁；两家公司已向美国政府报告，并正就披露范围与时机进行磋商。两家公司表示支持加快向后量子密码迁移，并把自身系统的迁移时间从数年后提前到 2027 年上半年，关键系统会更早完成。它们还称已限制相关发现的访问、收紧最强模型的安全措施，并且不会公布方法或确切发现时间线。

hackernews · aghuang · 12月5日 17:22 · [社区讨论](https://news.ycombinator.com/item?id=50775641)

**「背景」** 椭圆曲线密码（ECC）与 RSA 是当前保护互联网通信的主要公钥算法，其安全性依赖特定数学难题的求解难度；而 NIST 的后量子密码标准建立在不同的数学原理之上，旨在抵御量子计算机攻击，因此不与前者共享同类弱点。美国政府已在 12 月 2 日的公告中提及相关发现，并呼吁加快向后量子密码迁移，NSA 也列出了具体迁移步骤，这构成了两家公司此次联合表态的直接背景。

**「影响」** 两家公司把自身系统向后量子密码迁移的时间表从原定的数年后提前到 2027 年上半年，关键系统会更早完成切换；这意味着依赖其服务的开发者和企业客户需要按更紧的期限排查仍在使用受影响公钥算法的接口、证书与数据存储，并安排兼容性测试。两家公司还表示已收紧对商业和内部模型的防护，防止其协助开发针对广泛使用密码的新攻击，这可能限制开发者借助这些模型进行密码分析与安全测试的范围。

**「社区讨论」** 评论区的核心分歧在于保密是否合理：有评论者认为，既然两家公司能独立发现，且攻击并非低门槛级别，公开足够信息才便于防御者做风险管理；也有人引用密码学家 djb 的说法指出，某些椭圆曲线攻击可在不公开攻击方法的情况下被证明。另有评论者转述未经证实的猜测，称弱点可能涉及椭圆曲线密钥强度从 N/2 位降到 N/3 位、RSA 未受影响，并批评声明没有回答普通用户该如何应对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances in...</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security`, `#responsible disclosure`, `#elliptic-curve cryptography`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 默认生成密钥改为 ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) ⭐️ 7.0/10

OpenSSH 的一个代码提交将其默认生成的密钥类型改为 ECDSA NISTP384。提交页面没有给出改动理由、受影响版本或正式发布时间，因此目前只能确认代码层面的默认值发生了变化，尚不能判断各发行版何时跟进。对使用 OpenSSH 生成新密钥的用户和运维者来说，默认算法选择将随之改变；这项改动针对新生成密钥，不涉及已有密钥的自动迁移。

hackernews · throw0101d · 12月5日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50772977)

**「背景」** 理解这条改动的关键是 \`ssh-keygen\` 的 \`-t\` 参数：用户不指定类型时，工具会按内置默认值生成新密钥。此次提交把该默认值改为 ECDSA NISTP384，因此影响的是未显式指定算法的新密钥生成流程，而不是已有密钥。社区讨论还提到，相邻提交为 OpenSSH 加入 composite ML-DSA 87 / ECDSA P-384 支持，显示 P-384 与后量子复合签名方案存在配套关系。

**「影响」** 对于直接运行 ssh-keygen 并依赖默认算法的用户和自动化脚本，新生成的密钥类型将变为 ECDSA NISTP384；凡是在脚本、配置管理或 authorized\_keys 策略中固定了密钥类型的地方，都应显式传入 -t 指定类型，而不是假定默认值不变。评论中提到的复合 ML-DSA/ECDSA 支持仍对应 IETF 草案（如 draft-ietf-sshm-composite-sigs-01），尚未成为正式标准，因此不能把它视为当前默认密钥迁移的稳定兼容承诺。

**「社区讨论」** 评论者 throw0101d 指出，紧接的提交为 OpenSSH 增加 composite ML-DSA 87 / ECDSA p384 支持，并链接到相关 IETF 草案；cvlhc 则询问 FIDO2 密钥是否计划支持 NISTP384，称目前仅见 sk-ssh-ed25519 与 sk-ecdsa-sha2-nistp256。另有评论者认为，与其采用可能仍有漏洞的 PQC，不如直接使用更长密钥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/">draft-ietf-sshm-composite-sigs-01 - Post-Quantum Composite ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#security`, `#ECDSA`, `#post-quantum`

---