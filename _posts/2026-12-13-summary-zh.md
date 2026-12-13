---
layout: default
title: "Horizon 每日速递 - 2026-12-13"
date: 2026-12-13
lang: zh
updated: "19:00"
---

<h2 class="batch-heading">🕐 19:00 雷达更新</h2>

> 从 3 条内容中筛选出 1 条重要资讯。

---

**科技博客**
1. [为索尼 Vaio P 迷你笔记本定制 SSD 主板](#b1900-item-tech-blog-1) ⭐️ 5.0/10

---

## 科技博客

<a id="b1900-item-tech-blog-1"></a>
### [为索尼 Vaio P 迷你笔记本定制 SSD 主板](https://hackaday.com/2026/12/13/reviving-a-mini-laptop-with-a-custom-ssd/) ⭐️ 5.0/10

rss · Hackaday · 12月13日 09:00

**「背景」** 索尼 Vaio P 系列迷你笔记本以口袋级尺寸和高分辨率屏幕著称，代价是采用了非标准的 64 GB IDE SSD（ZIF 接口）。当该 SSD 损坏后，dosdude1 发现他已有的 SSD 设计以及市面上任何现成产品都无法适配这块极小的板型。

**「方案」** 他决定将已有设计缩小到 Vaio 的板型上，同时把容量从 64 GB 扩展到 128 GB。电路本身几乎未变，但极小的板面使布线成为主要挑战，最终需要六层 PCB。由于接口走线没有空间放置端接电阻，他改用等长匹配来保证时序。板子一次装上了，但原设计的引脚配置是反的，导致必须倒装才能工作。SM2236 控制器也出了问题——他试了两颗控制器，都只能检测到四颗 NAND 芯片中的三颗，最终仅有一颗能正常工作，以 128 GB 容量（实际只使用两颗芯片）成功运行了 Windows 7。文章对为何需要六层、等长匹配的具体实现方式以及控制器检测失败的原因均未展开，整体停留在项目日志层面而非可复现的技术参考。

**「启示」** 这是一个真实但浅尝辄止的硬件修复案例，展示了在极端尺寸约束下定制 SSD 主板时端接策略与控制器兼容性的工程取舍，但缺乏足够的细节供他人复现或深入学习。

**标签**: `#custom PCB design`, `#SSD repair`, `#hardware hacking`, `#signal integrity`, `#retro computing`

---

---

<h2 class="batch-heading">🕐 09:00 雷达更新</h2>

> 从 6 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [OpenAI 扩展黎曼猜想证明通过 Lean 形式化验证](#b0900-item-tech-news-1) ⭐️ 8.0/10

**科技博客**
1. [软件缺陷是社会建构的](#b0900-item-tech-blog-1) ⭐️ 6.0/10

**AI 创作者雷达**
1. [OpenAI 11 月营收目标大面积未达成（待核实）](#b0900-item-ai-creator-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="b0900-item-tech-news-1"></a>
### [OpenAI 扩展黎曼猜想证明通过 Lean 形式化验证](https://math.mit.edu/~drew/erh/) ⭐️ 8.0/10

OpenAI 声称完成了 Dedekind zeta 函数上扩展黎曼猜想（ERH）的证明，相关论文「The extended Riemann hypothesis for Dedekind zeta functions」已发布，且该证明据称通过了 Lean 定理证明器的形式化验证检查。ERH 蕴含经典黎曼猜想（RH）和广义黎曼猜想（GRH），若成立将是数学史上里程碑式成果；该证明与 Alpoge 于 11 月发表的 GRH 证明相互独立。然而，通过 Lean 验证是形式化正确性的必要条件而非充分条件，更广泛的数学社区尚未完成独立审验，当前讨论仍处于早期阶段，社区评论中也存在对证明质量与完整性的质疑。

hackernews · pelican0 · 12月12日 22:48 · [社区讨论](https://news.ycombinator.com/item?id=50870672)

**「背景」** 2026 年 11 月，Levent Alpöge 宣布借助 Anthropic 的 Claude 找到了 Dirichlet L-函数广义黎曼猜想（GRH）的证明。扩展黎曼猜想（ERH）是比 GRH 更强的命题，蕴含经典黎曼猜想和 GRH；OpenAI 此次提交的 ERH 证明与 Alpöge 的 GRH 证明相互独立，意味着 AI 辅助数学证明在一个月内从 GRH 推进到了更强的 ERH。

**「对形式化验证与数学社区的影响」** 对形式化验证生态而言，该证明通过 Lean 检查是数学接受的必要条件但非充分条件；据 Wikipedia 记录，截至 2026 年 10 月该证明仍未获得独立验证。相关报道指出该证明涉及超过 175,000 个 Lean 4 文件，这对 mathlib 等公共数学库的可维护性和可扩展性构成前所未有的压力。社区评论中有人以「vibe-mathing」类比「vibe coding」，担忧 AI 生成的证明虽能通过机器检查但可能缺乏人类可读性，这一担忧目前尚无定论，但提示数学社区需要建立新的审查流程来评估大规模 AI 辅助证明。

**「社区讨论」** 评论者 nomilk 提出「vibe-mathing」类比，认为 AI 生成的数学证明可能经历类似「vibe coding」的演进路径——初期形式上正确但结构混乱、对人类读者不友好，随后逐步改善；这一观点属于个人推测而非已确立的事实。ks2048 则从工程协作角度提出疑问：各实验室是否应共建共享的 mathlib 知识库，还是各自独立推进，并指出公众认知中不同实验室的数学成果已趋于模糊为「AI 做到了」这一笼统印象。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://news.quantosei.com/2026/11/20/riemann-hypothesis-proof/">Riemann Hypothesis Proof Claimed: AI-Human... - QuantoSei News</a></li>

</ul>
</details>

**标签**: `#AI-for-mathematics`, `#formal-verification`, `#Lean-prover`, `#OpenAI`, `#Riemann-hypothesis`

---

## 科技博客

<a id="b0900-item-tech-blog-1"></a>
### [软件缺陷是社会建构的](https://seangoedecke.com/software-bugs-are-socially-constructed/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月13日 00:00

**「背景」** 软件缺陷并非代码的内在属性，而是程序与相关人类之间关系的产物。作者 Sean Goedecke 用具体工程案例论证这一看似哲学化的观点，并指出其实际意义在于帮助工程师管理预期。

**「方案」** 作者通过多个层次展开论证。在现象层面，某些精心设计的「功能」本身就是 bug（如精简引导流程后用户困惑），某些「缺失」也是 bug（用户不关心你是否尝试过实现，只关心它是否可用），而专业软件如 Linux 中「你用法不对」的 bug 则只有足够熟练的用户才有资格判定。对于崩溃、500 错误等「显然的 bug」，作者承认其存在，但指出其「显然」恰恰源于所有人的共识，而非客观性。核心框架在于「谁有权定义 bug」随项目规模转移：小项目中开发者即用户，bug 是意图与实现的差距；中等项目中用户期望成为判定标准，开发者说「这不是 bug 是 feature」几乎不会让用户满意；大型公司中管理者和商业利益决定什么算 bug，企业客户的声音压过免费用户。由此推出「无 bug 代码」在概念上不可能——它要求开发者、管理者和用户完美对齐，而这本质上是人类协调的不可约难度。作者同时承认消除「显然 bug」仍然值得努力，并指出近两年 AI agent 已不再犯 off-by-one 等低级错误，但社会性 bug 不会因此消失。

**「启示」** 理解 bug 的社会建构性并非否定消除 bug 的努力，而是帮助工程师建立合理预期——包括对 AI agent 能否「消灭 bug」这一问题的判断：技术能力可以压缩「显然 bug」区间，但无法消除人类协调的固有难度。

**标签**: `#software-engineering-philosophy`, `#requirements-vs-implementation`, `#stakeholder-management`, `#AI-agents`, `#perspective-essay`

---

## AI 创作者雷达

<a id="b0900-item-ai-creator-1"></a>
### [OpenAI 11 月营收目标大面积未达成（待核实）](https://aihot.news/daily/2026-12-13) ⭐️ 6.0/10

AIHOT 日报援引《华尔街日报》称，OpenAI 11 月多数营收目标未达成：企业产品销售额差 42%，企业客户销售环比仅增 1%，消费者业务增 6%，年化营收约 500 亿美元。报道将放缓归因于年内降价及 GPT 6.2 反响平平，并称公司希望刚发布的 6.3 Astra 能扭转局面。需注意，本条为 AIHOT 对 WSJ 报道的二次聚合，未附原始链接，上述数字无法独立核实；「反响平平」「扭转局面」等表述带有推测色彩。同日还汇总了 PostHog 披露 329 个第三方 AI 提供商密钥泄露的安全事件，以及 Anthropic 工程师演示 Claude Code 新增「Learn by Doing」输出风格。

rss · AIHOT 日报 · 12月13日 00:00

**「为何值得关注」** 若 WSJ 数据属实，OpenAI 企业端销售差 42% 是迄今公开报道中少见的营收目标缺口信号，可能影响市场对 AI 商业化节奏的判断。但目前仅有二次转述，数据口径（「目标」指内部 KPI 还是对外承诺、环比基线如何定义）尚不明确，在回溯原文前不宜将数字当作已确认事实。

**「内容切入」** 可做角度：以「营收目标缺口」与「6.3 Astra 能否扭转」之间的张力为线索，梳理 OpenAI 从 GPT 6.2 到 6.3 的产品节奏变化，同时明确标注数据尚未独立核实，引导读者关注 WSJ 原文而非仅凭聚合摘要下结论。

**标签**: `#OpenAI营收`, `#AI商业动态`, `#安全事件`, `#日报聚合`, `#待核实`

---

---

<h2 class="batch-heading">🕐 07:00 雷达更新</h2>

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
