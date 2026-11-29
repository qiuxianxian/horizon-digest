---
layout: default
title: "Horizon 每日速递 - 2026-11-29"
date: 2026-11-29
lang: zh
updated: "13:00"
---

<h2 class="batch-heading">🕐 13:00 雷达更新</h2>

> 从 5 条内容中筛选出 1 条重要资讯。

---

**AI 创作者雷达**
1. [谷歌要求 AI 代理经 MCP 而非 REST API 接入 Workspace](#b1300-item-ai-creator-1) ⭐️ 7.0/10

---

## AI 创作者雷达

<a id="b1300-item-ai-creator-1"></a>
### [谷歌要求 AI 代理经 MCP 而非 REST API 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

据 The Information 报道（经 Telegram 频道转述），谷歌宣布自 2027 年 2 月起，AI 代理须通过 MCP 服务器接入 Gmail 等 Workspace 应用，不再允许直接调用 REST API。新规覆盖整个 Workspace 系列，意味着 AI 代理读取用户邮件、文档的入口将统一改到谷歌的 MCP 服务器上。消息传出后，开发者中出现明显反对声音，但当前材料未提供反对的具体原因或开发者原话。

telegram · zaihuapd · 11月29日 03:00

**「为何值得注意」** 这是一项有明确时间线的平台级政策变更，直接影响所有构建 Gmail、Docs 等 Workspace 代理的开发者，需在 2027 年 2 月前完成接入方式迁移。谷歌作为平台方强制统一接入协议，涉及对开发者生态的控制权问题；同时，谷歌采纳 MCP 协议本身也值得观察其在 AI 代理基础设施中的战略意图。不过，当前信息仅来自电报频道转述，缺少官方公告原文和技术细节，实际影响范围仍有待确认。

**「内容切入」** 可做角度：从「平台方强制统一 AI 代理接入协议」这一事件出发，讨论谷歌此举对开发者自主权的影响——当平台方决定 AI 代理必须经过自己的 MCP 服务器而非直接调用 REST API 时，开发者在数据访问路径、延迟、可定制性上会失去哪些能力，以及这与 MCP 协议作为开放标准的定位之间是否存在张力。

**标签**: `#MCP协议`, `#Google Workspace`, `#AI代理接入`, `#开发者生态`, `#平台政策`

---

---

<h2 class="batch-heading">🕐 09:00 雷达更新</h2>

> 从 6 条内容中筛选出 1 条重要资讯。

---

**科技博客**
1. [默认选择最强大的模型](#b0900-item-tech-blog-1) ⭐️ 5.0/10

---

## 科技博客

<a id="b0900-item-tech-blog-1"></a>
### [默认选择最强大的模型](https://seangoedecke.com/just-pick-the-smarter-model/) ⭐️ 5.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 每当新模型发布，总有人主张「现有模型已经够用了」，将选择最小可用模型视为一种核心 AI 技能。Sean Goedecke 认为这种思路是错误的，在几乎所有场景中都应默认选择自己负担得起的最强模型。

**「方案」** 作者从四个角度展开论证。第一，按 token 计费意味着更贵的模型若能用更少的 token 解决问题，总成本反而更低——但作者在此处标注了「待补充研究证据」，所引 arxiv 链接疑似不存在。第二，真实问题远比表面复杂：你以为要修的是一个注册 bug，背后可能藏着数据库欠配、代码偶然可用、静默丢弃请求等一整套问题；「刚好够用」的模型只能触及表层，更强的模型才能处理隐藏的问题栈。第三，几乎所有问题在足够智能面前都可解，正如智能团队能维护远超任何个人理解力的软件系统。第四，智能是质量差异而非数量差异，类比科技公司选择雇佣最聪明的少数工程师而非大量平庸工程师，小团队拥有巨大比较优势。作者承认批量数据处理等纯机械任务是小模型更优的例外，但未深入讨论延迟敏感、隐私受限或高吞吐场景下小模型的明确优势。整体而言，文章更像一份战略宣言而非技术分析：缺乏具体基准、案例或成本交叉点的量化讨论。

**「启示」** 作者的核心论点是：在大多数工程场景中，应将尽可能多的智能投入问题本身，选择最强大的模型往往比选择「够用」的模型更经济、更能揭示真实问题。这一观点正在成为行业共识，但缺乏对反例的严肃讨论使其说服力有限。

**标签**: `#LLM strategy`, `#model selection`, `#AI economics`, `#engineering philosophy`, `#opinion piece`

---

---

<h2 class="batch-heading">🕐 07:00 雷达更新</h2>

> 从 13 条内容中筛选出 2 条重要资讯。

---

**科技博客**
1. [代码驱动的 AI 图像生成优于专用位图模型](#b0700-item-tech-blog-1) ⭐️ 7.0/10
2. [FART：在 70cm 业余频段上跑 TCP/IP](#b0700-item-tech-blog-2) ⭐️ 5.0/10

---

## 科技博客

<a id="b0700-item-tech-blog-1"></a>
### [代码驱动的 AI 图像生成优于专用位图模型](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

rss · Simon Willison · 11月28日 17:45

**「背景」** 2026 年下半年，前沿 LLM 在视觉推理与创意设计能力上出现显著跃升。Simon Willison 观察到这一趋势后提出了一个反直觉判断：用代码生成图像在大多数设计场景中比专用位图模型更有用。

**「方案」** 作者以 Gemini 4 Neon 生成一张卡卡波鸟保护海报为例，展示了完整迭代流程：模型先联网搜索真实数据（种群从 51 只增长至 325 只），再生成 SVG，随后通过多轮对话修正文字溢出、调整鸟的面部细节。核心优势在于代码生成的图像（SVG、HTML/CSS、Blender 脚本、WebGPU 着色器等）天然可编辑、可分层操控、文字使用真实字体保证一致性；而位图模型（Stable Diffusion、DALL-E、Midjourney 等）输出扁平像素，放大后出现瑕疵，文字缺乏字体系统的一致性，且无法直接操控单个图层。作者将此归为「苦涩教训」的又一变体：他曾认为 Anthropic 缺乏图像生成模型是严重产品缺陷，但通用文本 LLM 通过持续增强代码生成能力已能胜任视觉设计，Claude Design 等平台正是围绕代码驱动图像构建。作者也坦承局限：照片级写实图像仍需专用模型，且 Ideogram 4.0 已通过结构化 JSON 提示实现了边界框布局控制，部分弥补了位图模型的可控性不足。

**「启示」** 对于解释性图表、可编辑海报、UI 组件、游戏素材等大多数设计场景，代码驱动生成在可编辑性、一致性和可控性上全面优于位图模型；通用 LLM 正以「苦涩教训」的方式逐步蚕食专用图像模型的设计市场。

**标签**: `#AI illustration`, `#SVG generation`, `#LLM design capabilities`, `#code-driven vs. bitmap`, `#bitter lesson`

---

<a id="b0700-item-tech-blog-2"></a>
### [FART：在 70cm 业余频段上跑 TCP/IP](https://hackaday.com/2026/11/28/farting-packets-over-the-mountains-with-linht-sdr/) ⭐️ 5.0/10

rss · Hackaday · 11月28日 21:00

**「背景」** Vlastimil Slinták 想用手持 Linux 软件定义无线电 LinHT 玩 Quake，但该设备并不支持 WiFi。他于是自行编写了一个基于 TCP/IP 的分组网络协议 FART（Fast Amateur Radio Transport），让业余无线电承载标准网络流量。

**「方案」** FART 利用 LinHT 内置的 SX1255 收发器，在软件层面将无线电链路模拟为 USB 网络适配器，使上层网络软件无需任何修改即可使用。速率方面，25 kHz 窄带信道可达 14–88 kbit/s，110 kHz 宽带信道可达 142–400 kbit/s。Slinták 与 Andreas 在捷克与奥地利山区以 2 W 发射功率配合 Yagi 天线完成了 161.7 km 的链路测试，但初始延迟过大，Quake III 仅能充当聊天客户端；随后通过多包发送和交互优先级机制改善了实时性。作者还提到正在开发 2 Mbps 粗速率（约 1 Mbps 可用）的链路。FART 计划开源，并支持树莓派搭配 SX1255 HAT 使用。文章本身对协议设计、丢包重传等关键问题未作深入分析，且存在将 9600 baud 等同于 96 kbit/s 的笔误（评论区已指出），技术深度有限。

**「启示」** FART 的核心思路是将成熟的 TCP/IP 栈直接映射到业余无线电物理层，证明「包就是包」这一抽象在极窄带宽下依然成立；其价值主要在于展示了 SDR 与网络协议栈结合的可能性，而非提供可迁移的协议设计经验。

**标签**: `#software-defined-radio`, `#amateur-radio`, `#networking-protocols`, `#maker-project`, `#SX1255`

---
