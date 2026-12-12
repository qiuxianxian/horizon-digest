---
layout: default
title: "Horizon 每日速递 - 2026-12-13"
date: 2026-12-13
lang: zh
updated: "07:00"
---

> 从 16 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [OpenAI 声称以 Lean 形式化证明 abc 猜想与扩展黎曼假设](#b0700-item-tech-news-1) ⭐️ 9.0/10
2. [OpenAI 声称证明 Schanuel 猜想](#b0700-item-tech-news-2) ⭐️ 9.0/10
3. [MediaTek AP 驱动 WPA2/WPA3 认证绕过等漏洞公开披露](#b0700-item-tech-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="b0700-item-tech-news-1"></a>
### [OpenAI 声称以 Lean 形式化证明 abc 猜想与扩展黎曼假设](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 于 2026 年 12 月发布预印本论文，声称证明了 abc 猜想、Vojta 猜想、Schanuel 猜想及扩展黎曼假设等多个数论核心问题，并将证明以约 10 万行 Lean 代码形式化（abc 部分约 2.7 万行，超越性部分约 7 万行，不含 mathlib）。论文强调其方法揭示了数论与张量欧几里得几何之间的关联。12 月 7 日，数学家 Levent Alpöge 已宣布其团队借助 Claude 在相关问题族（383 与 384）上取得进展，OpenAI 论文称其扩展黎曼假设证明与 Alpöge 的广义黎曼假设证明相互独立。由于该论文尚未经过独立同行评审，且当前信息主要来自 Hacker News 讨论而非论文全文，其结论的真实性仍待确认。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中的核心未解决问题，由 Masser 和 Oesterlé 于 1985 年提出，与费马大定理密切相关，其证明长期被视为现代数论的重大挑战。2026 年 12 月 8 日，Anthropic 数学家 Levent Alpöge 宣布他与一位同事借助 Claude 在 Lean 中获得了 abc 猜想及一系列相关问题的结果，但其 41 个 Lean 文件当时仅包含形式化陈述而非完整证明。OpenAI 此次发布则声称提供了约 10 万行 Lean 代码的完整形式化证明，涵盖 abc 猜想、扩展黎曼假设、Vojta 猜想等多个问题，与 Alpöge 的声明形成直接竞争。

**「对数论与形式化验证的影响」** 若该证明经独立验证成立，abc 猜想的证明将为 Roth 定理和 Faltings 定理提供新证明，并解决一系列相关开放问题。社区讨论指出，OpenAI 与 Alpöge 团队在两周内分别借助不同 AI 系统（OpenAI 系统与 Claude）完成独立证明，表明 AI 辅助形式化证明已触及数论核心难题；约 10 万行 Lean 代码的形式化证明使结果可被机器检验，对形式化验证社区具有直接意义。但截至目前尚无独立验证完成，结论仍待确认。

**「社区讨论」** 讨论集中在两个焦点：一是三周内出现两个独立的黎曼假设证明（OpenAI 与 Alpöge 团队），有评论者视之为「有生之年」级别的数学事件；二是对 Alpöge 提前宣布结果却未公开完整证明的质疑，有评论者认为这种预公告策略客观上促使竞争实验室加速发布，但也有人指出 Alpöge 团队确实已使用 Claude 获得部分结果，并非完全空手。

<details><summary>参考链接</summary>
<ul>
<li>abc Conjecture Proof Claim: What Alpöge Posted vs Verified | explainx.ai Blog</li>
<li>Alpöge Claims Claude-Aided abc Conjecture Proof</li>
<li>Titans of Mathematics Clash Over Epic Proof of ABC Conjecture | Quanta Magazine</li>

</ul>
</details>

**标签**: `#number theory`, `#AI research`, `#formal verification`, `#OpenAI`, `#mathematics`

---

<a id="b0700-item-tech-news-2"></a>
### [OpenAI 声称证明 Schanuel 猜想](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 于 2026 年 12 月 11 日在其 GitHub 仓库发布了一篇论文，声称给出了 Schanuel 猜想的证明，该猜想是超越数论中最深刻的未解决问题之一，蕴含 Gelfond-Schneider 定理和 Lindemann-Weierstrass 定理。论文称 MIT 正在使用 Lean 进行形式化验证，初步结果「看起来不错」，但证明尚未完成完整验证。论文日期存在不一致（有评论者指出正文标注为 12 月 9 日），且该结果目前仅为 OpenAI 的单方面声明，尚未经过独立同行评审。

hackernews · ColinWright · 12月12日 21:35 · [社区讨论](https://news.ycombinator.com/item?id=50869920)

**「Schanuel 猜想简介」** Schanuel 猜想是超越数论中最核心的未解决问题之一，若被证明，将统一并推广该领域几乎所有已知结果，包括 Gelfond-Schneider 定理和 Lindemann-Weierstrass 定理等经典结论，并推导出大量尚未被证明的新定理。该猜想自 1960 年代提出以来长期悬而未决，是数学家公认的最困难问题之一。

**「对数学与验证流程的影响」** 若该证明最终通过验证，Schanuel 猜想将直接蕴含 Gelfond-Schneider 定理、Lindemann-Weierstrass 定理并解决超越数论中大量未决问题（tool-3-1），对数论及相关领域产生级联效应。然而，截至 2026 年 12 月 12 日，MIT 的 Lean 形式化验证仍处于初步阶段（社区评论称「目前看起来不错」），证明尚未获得独立确认；同期 Anthropic 的 Claude 也发布了关于 ABC 猜想和 Vojta 猜想的证明声明，同样未经验证（tool-3-3），OpenAI 与 Anthropic 还在 12 月提出了光滑四维 Poincaré 猜想的反例（tool-3-2）。这意味着当前数学界面临的核心问题已从「能否证明」转向「如何高效验证 AI 产出的证明」，数学家和形式化验证社区需要建立新的审查与信任机制。

**「社区讨论」** 评论者对这一事件态度分化：peterlk 认为这是数学进步的「黄金时代」，AI 工具能帮助解决长期停滞的问题并催生新方向；pantulis 则预测数学领域将比编程更快被 AI 主导，人类将逐渐失去对底层数学的理解。另有评论者（vb-8448）提出务实问题：该方法能否推广到其他问题、对日常生活有何可预见影响。minimaxir 指出论文日期与发布日期存在矛盾，提示读者注意信息可靠性。

<details><summary>参考链接</summary>
<ul>
<li>Schanuel&#x27;s conjecture - Wikipedia</li>
<li>Schanuel&#x27;s conjecture in nLab</li>
<li><a href="https://en.wikipedia.org/wiki/Schanuel&#x27;s_conjecture">Schanuel &#x27;s conjecture - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=Iw2u3qGX9v0">OpenAI and Anthropic AI Discovered a Shape... - YouTube</a></li>
<li><a href="https://www.datacamp.com/blog/abc-and-vojta-conjectures-claudes-new-proof-claims">ABC and Vojta Conjectures : Claude&#x27;s New Proof Claims | DataCamp</a></li>

</ul>
</details>

**标签**: `#AI research`, `#mathematics`, `#OpenAI`, `#formal verification`, `#transcendental number theory`

---

<a id="b0700-item-tech-news-3"></a>
### [MediaTek AP 驱动 WPA2/WPA3 认证绕过等漏洞公开披露](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 7.0/10

安全研究员在 oss-security 邮件列表公开披露了 MediaTek AP 驱动中的多个严重漏洞，包括 WPA2/WPA3 认证绕过、SAE 密钥恢复和预认证拒绝服务。这些漏洞影响 MediaTek 芯片组，该芯片组被全球大量消费级和准专业级无线接入点采用，OpenWRT 社区也广泛使用其平台。研究员明确跳过了协调披露流程，在 2026 年 12 月 12 日直接公开发布了全部技术细节，未给予厂商修复窗口。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** 联发科（MediaTek）是全球消费级和准专业级无线接入点芯片的主要供应商，其 SoC 被大量路由器和 AP 采用，OpenWRT 社区也广泛支持其平台。WPA2/WPA3 及 SAE（同时认证等式）是当前 Wi-Fi 网络的主流认证协议，本次披露的漏洞属于驱动层实现缺陷而非协议本身的根本性设计问题。社区评论还提到，约 15 年前曾出现过类似情况：某 WPS 认证绕过漏洞在 WPS 被「禁用」后仍可生效，说明固件实现层面的缺陷可能比配置选项更隐蔽。

**「即时暴露风险」** 由于研究者跳过了负责任披露流程、直接公开全部漏洞细节，各厂商尚未获得准备补丁的时间窗口，所有运行受影响 MediaTek AP 驱动版本的接入点即刻面临被利用的风险。用户应尽快确认其 AP 固件是否包含相关 MediaTek 驱动，并在厂商发布更新后第一时间升级；对于无法确认驱动版本的设备，建议暂时禁用 WPA2/WPA3 认证或限制网络访问范围。

**「社区讨论」** 社区对未经协调的即时披露存在明显分歧：有评论者批评作者「我发现了所以别人也能发现」的论据会消耗安全研究人员，建议至少等到周末结束再发布；也有用户指出 WPS 类驱动级漏洞历史上存在「关闭后仍可被利用」的先例，暗示修复可能不彻底。另有用户询问漏洞是否影响 Unifi、TP-Link Omada、Mikrotik、Firewalla 等准专业级设备，目前尚无明确答案。

**标签**: `#network-security`, `#wireless-security`, `#vulnerability-research`, `#embedded-systems`, `#open-source`

---
