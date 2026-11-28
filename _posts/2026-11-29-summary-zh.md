---
layout: default
title: "Horizon 每日速递 - 2026-11-29"
date: 2026-11-29
lang: zh
updated: "07:00"
---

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
