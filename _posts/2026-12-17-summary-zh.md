---
layout: default
title: "Horizon Summary: 2026-12-17 (ZH)"
date: 2026-12-17
lang: zh
---

{% raw %}
> 从 113 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [谷歌发布 Gemini Live 1 与 Duplex 1 实时语音模型](#item-tech-news-1) ⭐️ 7.0/10
2. [SOFT：语音语言模型测试时自蒸馏控制隐式状态](#item-tech-news-2) ⭐️ 7.0/10
3. [DMRD 用混合分辨率扩散提升场景文本图像恢复](#item-tech-news-3) ⭐️ 7.0/10
4. [深度线性网络以极少参数实现 2D 到 3D 提升](#item-tech-news-4) ⭐️ 7.0/10
5. [fast.ai 称 AI 或削弱问题发现能力](#item-tech-news-5) ⭐️ 6.0/10
6. [SHARP 用单应性增强提升 VLA 视角鲁棒性](#item-tech-news-6) ⭐️ 6.0/10
7. [GRAFF 解码器让冻结 ViT 接近 nnU-Net 医学分割](#item-tech-news-7) ⭐️ 6.0/10
8. [上交大开源 Roller 统一 Agent 轨迹采集与评测](#item-tech-news-8) ⭐️ 6.0/10
9. [Opensky 开源替代 OpenAI Skydive 引发关注](#item-tech-news-9) ⭐️ 5.0/10
10. [GitHub 推出跨设备 AI Agent 会话协议](#item-tech-news-10) ⭐️ 5.0/10

**科普解读**
1. [生产级 Agent 的六大架构原则：让概率输出可控](#item-science-popular-1) ⭐️ 9.0/10
2. [EvoReasoner 用隐状态几何孵化专家级联](#item-science-popular-2) ⭐️ 8.0/10
3. [后量子加密迁移如何影响 HTTPS 与证书](#item-science-popular-3) ⭐️ 8.0/10
4. [AI 使用前的数据安全与数据主权](#item-science-popular-4) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌发布 Gemini Live 1 与 Duplex 1 实时语音模型](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

谷歌公告称，已推出 Gemini Live 1 和 Gemini Live Duplex 1，面向开发者提供实时语音与多模态代理能力。公告称，Gemini Live Duplex 1（gemini-live-duplex-1）可在 Google AI Studio 中用于对话、辩论和屏幕共享反馈，也可通过 Live Interactions API 以 WebRTC 或 WebSocket 接入，并支持异步工具调用与 Google 搜索 grounding。Gemini Live 1（gemini-live-1）则面向生产语音代理，可在 Google AI Studio 和 Gemini API 中使用。

hackernews · acossta · 12月16日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50925298)

**「背景」** Gemini Live API 此前已面向开发者提供低延迟实时语音与视觉交互，可处理连续音频、图像和文本流并生成即时语音回复。此次推出的 Gemini Live 1 与 Gemini Live Duplex 1 将该能力扩展到生产级语音代理和全双工音视频对话，其中 Duplex 1 通过 Live Interactions API 提供。

**「影响」** 对构建实时语音代理的开发者，这意味着可尝试用 Live Interactions API 将 Gemini 语音能力接入 WebRTC 或 WebSocket 应用，并加入异步工具调用和搜索 grounding；但上线前需重点测试端到端延迟、回声消除和自听问题，因为社区已报告音频滞后以及扬声器外放时模型难以隔离自身语音的情况。

**「社区讨论」** 社区反馈不一：有用户称在 AI Studio 试用 gemini-live-duplex-1 数分钟后音频滞后、字幕领先于语音，另一用户称使用麦克风和外放时 Gemini 会“自己跟自己说话”且难以隔离自身语音；也有用户表示体验良好。这些是用户试用反馈，并非官方确认的缺陷。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/">Gemini Live 1 and Gemini Live Duplex 1 - The Keyword</a></li>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://aistudio.google.com/docs/live-api">Gemini Live API overview - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**标签**: `#voice-AI`, `#real-time-multimodal`, `#Gemini`, `#API`, `#speech-agents`

---

<a id="item-tech-news-2"></a>
### [SOFT：语音语言模型测试时自蒸馏控制隐式状态](https://arxiv.org/abs/2612.25816v1) ⭐️ 7.0/10

SOFT 提出一种测试时自蒸馏方法，将语音语言模型在长对话中的隐式会话状态保存在 0.08M 到 0.13M 的快权重中。每轮对话里，冻结模型作为教师读取完整历史，短窗口学生模型在无标签条件下匹配教师输出，并把学生回复写回对话，使后续教师读取到更优历史。论文报告称，在两个骨干模型上，SOFT 在情绪、韵律和长程偏好控制方面优于短上下文与全上下文解码，并在 LLM 评审、人类评分和模拟用户交互中保持优势；逐字回忆是例外，但将状态加入全历史解码后，精确记忆命中从 0.41 提升到 0.60。

rss · arXiv cs.CL · 12月16日 03:18

**「背景」** 语音语言模型在长对话中需要持续跟踪用户未明说的情绪、韵律和偏好，而传统全上下文解码每轮重读历史，语音线索会随长度衰减。测试时自蒸馏是一种推理阶段适配方法，让小型“快权重”学生模型在无需标签的情况下模仿冻结模型对完整历史的判断，从而把会话状态压缩到少量参数中。这样可在不重新训练主模型的情况下保留语音中的隐含信息。

**「影响」** 对语音对话系统开发者而言，SOFT 提供了一条在冻结模型上通过小型快权重维护隐式状态的推理路径，可能改善长对话中的情绪、韵律和偏好一致性。实际采用时需要实现教师—学生循环、快权重更新和回复回写机制，并针对逐字回忆不足设计补充方案。

**标签**: `#speech-language-models`, `#test-time-adaptation`, `#self-distillation`, `#fast-weights`, `#multimodal`

---

<a id="item-tech-news-3"></a>
### [DMRD 用混合分辨率扩散提升场景文本图像恢复](https://arxiv.org/abs/2612.25817v1) ⭐️ 7.0/10

论文提出 Demand-aware Mixed Resolution Diffusion（DMRD），面向场景文本图像恢复，根据图像不同区域的恢复需求重新分配 latent token 密度，以增强字符等复杂结构的表示能力。该方法包含 Overlap-aware Mixed-resolution Attention（OMA）和 Coupled Dual-resolution Decoder（CDD），分别用于处理异构 token 密度下的一致交互，并在重建前逐步统一不同分辨率的 latent 表示。论文称其在 RealCE、UZ-ST 和 WeEdit 上取得 SOTA 恢复性能，同时保持有竞争力的计算效率。

rss · arXiv cs.CV · 12月16日 03:20

**「背景」** 场景文本图像恢复（STIR）同时要求恢复自然背景并重建细小、结构复杂的文字笔画。扩散模型通常把图像编码为潜在 token 来生成或修复图像；如果这些 token 在整幅图中均匀分配，文字区域可能得不到足够的表示容量。该论文因此关注如何按空间恢复需求调整 token 密度，而不是简单增加整体 token 数量。

**「影响」** 对场景文本恢复、OCR 前处理和低质量街景或文档图像修复等任务，DMRD 提供了一种在不整体增加 token 密度的情况下提升字符区域恢复能力的思路；其论文报告的基准结果若可复现，可能帮助相关系统更有效地恢复细小文字和复杂背景中的文本结构。

**标签**: `#diffusion models`, `#scene text restoration`, `#computer vision`, `#image restoration`, `#attention mechanisms`

---

<a id="item-tech-news-4"></a>
### [深度线性网络以极少参数实现 2D 到 3D 提升](https://arxiv.org/abs/2612.25790v1) ⭐️ 7.0/10

Simon Lucey 的 arXiv 论文研究无监督 2D-to-3D lifting，提出深度线性网络本身可通过低秩偏置从 2D 地标恢复 3D 结构。论文报告在 Human3.6M 上，仅 1,785 个参数、无显式 3D 监督的线性模型超过多个数十亿参数 RGB 基础模型。作者还提出 endpoint activated networks，在 PASCAL3D+ 上超过 PAUL 等非线性方法，并接近 2DLFM 性能。

rss · arXiv cs.CV · 12月16日 02:56

**「背景」** 从单目 2D 关键点恢复 3D 结构在无 3D 监督下本质上是病态问题，传统非刚性重建通常依赖显式结构先验来消除歧义。近期 2D-LFM 等工作表明，仅使用 2D 监督也能稳定地将 2D 关键点提升为 3D 结构，而 PAUL 等经典非线性方法虽有效，却难以跨类别扩展。

**「影响」** 这提示从事无监督 3D 姿态或形状恢复的研究者，可将深度线性网络作为低成本基线，并优先验证低秩偏置是否足以替代大规模 RGB 基础模型。实际部署时仍需确认输入是否为 2D 地标，以及结果能否泛化到论文未覆盖的类别和场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://2dlfm.github.io/">2D-LFM: Lifting Foundation Model without 3D Supervision</a></li>
<li><a href="https://cvpr.thecvf.com/virtual/2026/poster/36425">CVPR Poster 2D-LFM: Lifting Foundation Model without 3D ...</a></li>

</ul>
</details>

**标签**: `#computer-vision`, `#3d-reconstruction`, `#unsupervised-learning`, `#model-efficiency`

---

<a id="item-tech-news-5"></a>
### [fast.ai 称 AI 或削弱问题发现能力](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 6.0/10

fast.ai 发布文章称，当前 AI 更擅长解决定义明确的问题，可能让用户忽视识别正确问题，从而削弱长期研究强调的问题发现能力。该主张主要基于概念性分析，而非新基准、模型发布或可复现实验。文章面向使用 AI 代理和 LLM 工作流的工程师与研究者，提醒不要把问题定义完全交给模型。

hackernews · eigenBasis · 12月16日 16:23 · [社区讨论](https://news.ycombinator.com/item?id=50921804)

**「问题发现与问题求解的区别」** 这篇 fast.ai 文章讨论的是“问题发现”（problem finding）而非单纯“问题解决”（problem solving）：研究长期强调，先界定、探索和重构问题往往比直接求解更关键。当前大模型通常被设计为在明确约束下生成方案，因此可能让用户跳过问题定义阶段，直接要求答案。

**「影响」** 对构建 AI 代理和 LLM 工作流的人来说，这意味着需要保留人类主导的问题探索、约束设定和验证环节，避免把模型对清晰问题的求解能力误当成自动发现正确问题的能力。

**「社区讨论」** 评论中，iainmerrick 认为只要人类仍负责识别正确问题，AI 可作为强大的背景知识和假设检验工具；gavmor 则认为文章实际是在说 AI 忽视了既有研究，而非 AI 正在削弱这些研究。

**标签**: `#LLM limitations`, `#AI agents`, `#problem formulation`, `#human-AI collaboration`, `#engineering practice`

---

<a id="item-tech-news-6"></a>
### [SHARP 用单应性增强提升 VLA 视角鲁棒性](https://arxiv.org/abs/2612.25825v1) ⭐️ 6.0/10

SHARP 是一种轻量级单应性增强方法，用于提升视觉-语言-动作（VLA）策略在未见第三人称相机视角下的鲁棒性。它在策略微调阶段对第三人称图像随机施加单应性变换，同时保留配对的腕部相机观测和动作标签，从而无需额外的预训练视图合成或三维重建模型。论文报告，在 RLBench 和 LIBERO 上，相比同数据无增强微调，SHARP 平均成功率分别提高 11.8 和 16.4 个百分点；在真实机器人两个偏移视角上平均提高 12.2 个百分点，并以更低增强成本达到与评估的视图合成方法相当的成功率。

rss · arXiv cs.CV · 12月16日 03:34

**「背景」** Vision-Language-Action（VLA）模型通常依赖固定相机视角下的演示数据进行微调，因此当部署时出现未见的第三人称视角变化时，策略成功率可能下降。已有方法常借助学习式新视角合成或三维重建来生成多视角观测，以增强视角鲁棒性，但这会增加计算成本并依赖额外预训练模型。

**「影响」** 对使用第三人称与腕部相机组合的 VLA 开发者而言，SHARP 提供了一种低成本替代方案：在保留腕部观测的前提下，用 2D 几何增强近似视角变化，可减少对昂贵三维视图合成或重建模型的依赖。其适用条件也较明确：当腕部观测仍能提供有用控制信息时效果显著，若任务缺少腕部观测或需要精确三维几何，则可能仍需更完整的视角合成方法。

**标签**: `#vision-language-action`, `#robotics`, `#data augmentation`, `#multimodal models`, `#computer vision`

---

<a id="item-tech-news-7"></a>
### [GRAFF 解码器让冻结 ViT 接近 nnU-Net 医学分割](https://arxiv.org/abs/2612.25821v1) ⭐️ 6.0/10

论文提出 GRAFF（Grid-Resolved Aggregation of Frozen Features）解码器，用于冻结的 plain ViT 3D 医学分割，目标是让冻结通用视觉基础模型在分割任务上接近 CNN 和 nnU-Net。GRAFF 在单一 token 网格上融合所有抽取层，先聚合上下文再恢复分辨率，并用逐 token 线性提升读取浅层，可处理任意大小和形状的 token。作者报告，在 nnFoundation 的十个 MRI 任务上，GRAFF 使冻结 ViT 的平均 Dice 超过冻结 CNN，并缩小现有解码器与 nnU-Net 差距的 47% 至 71%；用同一解码器读取 VoxForge 时，距 nnU-Net 仅 0.4 点。这些结果来自 arXiv 预印本，尚需独立复现。

rss · arXiv cs.CV · 12月16日 03:26

**「背景」** 视觉基础模型在自然图像任务中常采用冻结骨干网络并搭配轻量任务头，且通用视觉 Transformer 通常被认为可与卷积网络及领域专家模型竞争。3D 医学分割此前未稳定复现这一结论：冻结的通用 Transformer 往往落后于 CNN 基础模型和从头训练的 nnU-Net，也常不如模态专用模型。该研究因此聚焦于分割解码器设计，而非重新训练或更换视觉表示。

**「影响」** 对医学影像开发者而言，若结果可复现，GRAFF 表明分割性能瓶颈可能主要在解码器而非冻结骨干，因此可优先尝试更换或适配解码器，以较低训练成本让通用 ViT 接近 nnU-Net；实际部署前仍需验证不同模态、数据集和推理资源下的 Dice、延迟与稳定性。

**标签**: `#computer-vision`, `#medical-imaging`, `#vision-transformers`, `#segmentation`, `#foundation-models`

---

<a id="item-tech-news-8"></a>
### [上交大开源 Roller 统一 Agent 轨迹采集与评测](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247970791&amp;idx=4&amp;sn=85a2ea4c0012572a4b1605dbb3d25e15) ⭐️ 6.0/10

上海交通大学研究团队开源了 Roller，一套面向多模型、多 Harness 的 Agent 轨迹采集与评测框架。据该报道，Roller 目前支持 OpenClaw、Codex、Claude Code、Hermes、OpenCode、DeepSeek Harness 和 Pi Agent 七种 Harness，并接入四个评测基准；开发者提供任务和自定义环境后，Roller 会在独立 Docker 容器中运行 Agent，保存原生会话、统一格式轨迹和任务产物，并将符合条件的轨迹导出为监督微调（SFT）数据。该工具还提供并行采集、中断续跑、动态用户模拟和本地轨迹查看等功能。

rss · 量子位 · 12月16日 10:05

**「背景：Agent 轨迹为何需要统一采集」** Claude Code、Codex 等 Agent 开发工具依赖各自的 Harness/runtime 管理工具调用和上下文，因此运行日志可能与实际发送给模型的请求不同。若要把这些轨迹复用于训练和评测，就需要把分散的会话、任务产物和评分结果整理成统一格式。Roller 正是在这一背景下出现，用于跨运行环境采集轨迹并导出可用于监督微调的数据。

**「影响」** 对需要跨 Harness 比较 Agent 或构建训练数据的开发者，Roller 可减少为每个运行环境单独编写采集、评分和导出脚本的工作，并把执行轨迹与任务产物统一为可复用数据。由于各 Harness 的执行机制保持不变，评测结果仍受工具接口、上下文管理和执行流程差异影响，实际可用性取决于四个基准和七种 Harness 的适配覆盖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Valen-Team/Roller">GitHub - Valen-Team/Roller: Turn agent runs into training ...</a></li>
<li><a href="https://arxiv.org/pdf/2611.40591">Roller: Agent Trajectory Collection Across Models and Harnesses</a></li>
<li><a href="https://arxiv.org/abs/2611.40591">[2611.40591] Roller: Agent Trajectory Collection Across ...</a></li>

</ul>
</details>

**标签**: `#agent evaluation`, `#open-source tooling`, `#LLM agents`, `#benchmarking`

---

<a id="item-tech-news-9"></a>
### [Opensky 开源替代 OpenAI Skydive 引发关注](https://github.com/saadkamal/opensky) ⭐️ 5.0/10

GitHub 项目 Opensky 被描述为 OpenAI Skydive 的开源替代，面向希望本地运行语音或多模态推理的用户。Hacker News 评论称该项目在两天内出现约 356 次提交并由多人贡献，但现有材料未给出架构、基准、复现步骤或实现细节。另有评论指出演示视频被加速，且所谓毫秒级延迟主要指转录，处理步骤仍为顺序执行。

hackernews · alfanick · 12月16日 15:19 · [社区讨论](https://news.ycombinator.com/item?id=50920909)

**「背景」** OpenAI 近期推出 Skydive，作为桌面 ChatGPT 应用中的语音控制电脑功能，用户可通过语音让 AI 在电脑上执行任务。Opensky 是围绕这一能力出现的开源替代项目，面向希望用本地或开源方案实现类似语音控制体验的用户。

**「影响」** 对依赖语音识别且不愿将设备数据交给云端模型的用户，Opensky 提供了可评估本地推理的早期选项；但在缺少架构和基准前，开发者不应将其视为可替代 OpenAI Skydive 的生产方案。

**「社区讨论」** 评论者一方面惊叹两天内约 356 次提交和多人协作，认为开源社区推进速度很快；另一方面质疑演示被加速、转录步骤仍顺序执行，并强调需要本地推理以避免把设备数据交给 OpenAI 等提供商。

<details><summary>参考链接</summary>
<ul>
<li>Meet Skydive | OpenAI</li>
<li>OpenAI&#x27;s Skydive offers high-speed voice-controlled computer use | TechCrunch</li>

</ul>
</details>

**标签**: `#open-source`, `#voice-ai`, `#real-time-inference`, `#multimodal`, `#community-project`

---

<a id="item-tech-news-10"></a>
### [GitHub 推出跨设备 AI Agent 会话协议](https://news.google.com/rss/articles/CBMib0FVX3lxTE1aN2FON3pLemY0dVEyc0lDYjVyekJTWXUxWlprTFNNbnhWUnQ4S1liWmxiM1JSYWJFOUZnUFNSOWROUkJ2bTYxYUpIdEVpdlpab19oOVlOS3c0Tm1pWlJqd1JiNVczWUJKakhGZDV2dw?oc=5) ⭐️ 5.0/10

据 InfoQ 标题报道，GitHub 推出了名为 Agent Host Protocol 的协议，用于支持跨设备的 AI Agent 会话。该报道目前只有标题，未说明协议是否已正式可用、适用平台、版本或具体技术接口。因此，开发者暂时无法判断其对现有 Agent 工具链、设备同步或安全模型的实际影响。

google\_news · infoq.com · 12月16日 14:56

**「背景」** AI 编码代理会话通常与某个编辑器、设备或界面绑定，切换环境时可能难以延续上下文。GitHub 的 Agent Host Protocol 将代理会话状态抽象为可同步的多客户端状态，使 VS Code 和 GitHub 等界面能够继续同一会话。

<details><summary>参考链接</summary>
<ul>
<li>Building the Agent Host Protocol for sessions that continue across devices - The GitHub Blog</li>
<li>GitHub - microsoft/agent-host-protocol: Synchronized multi-client state for AI agent sessions · GitHub</li>

</ul>
</details>

**标签**: `#AI agents`, `#agent infrastructure`, `#GitHub`, `#cross-device sessions`, `#protocols`

---

## 科普解读

<a id="item-science-popular-1"></a>
### [生产级 Agent 的六大架构原则：让概率输出可控](https://www.infoq.cn/article/rp3Kj2wys3tjSHaHCO4S?utm_source=rss&amp;utm_medium=article) ⭐️ 9.0/10

文章以欧盟《人工智能法案》第 15 条要求高风险 AI 系统“始终一致”为切入点，讨论如何围绕概率性 AI 模型构建生产级 Agent，使业务结果在模型输出可变时仍可控、可验证、可追溯。作者提出从确定性单点保证转向分布性保证，并用 I-9 入职核验示例说明模型只负责读取证据，代码和人工负责规则、验证与最终决定。文章引用 2025 年《普通内科学杂志》研究称，六款商业模型在四种临床场景中五次提问的内部一致性最低仅 0.60，说明同一输入可能产生不同建议。

rss · InfoQ 中文 · 12月17日 10:00

**「背景」** 概率性模型与传统规则不同：规则通常按固定路径给出预期输出，模型则从可能输出分布中采样，因此相同输入、Prompt 和模型版本也可能得到不同结果。文章强调可重复性不等于正确性，也不等于置信度；可靠系统需要定义可接受结果频率、差异范围、升级条件和决策证据。

**「关键概念」** 分布性保证：对一类输入，系统以足够频率产生可接受结果，并把差异控制在可接受范围内。黄金测试集：带版本和标签的代表性案例集，用于重复执行并测量决策边界翻转率，而不是只检查文字输出。封存式决策清单：以内容寻址、仅追加方式保存的一次性完整记录，用于还原某次业务决策的输入、证据、版本和人工操作。

**「要点」** 读者应记住，生产级 Agent 的可靠性不是让模型每次输出相同，而是用确定性控制边界、权威事实、评估门槛和可追溯证据把概率输出约束在业务可接受范围内。

**标签**: `#AI Agent`, `#LLM可靠性`, `#生产架构`, `#决策可追溯`, `#人机协同`

---

<a id="item-science-popular-2"></a>
### [EvoReasoner 用隐状态几何孵化专家级联](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&amp;mid=2651081103&amp;idx=3&amp;sn=131163c4ff76babb58fc6d7121ad76ba) ⭐️ 8.0/10

文章介绍 EvoReasoner 如何针对递归推理模型固定共享权重的瓶颈，用中间 CLS 隐状态做 PCA 和 K-means，把成功与失败样本分开，再据此训练和路由专家级联。其核心发现是：模型在哪些题上失手，可以在答案出来前通过隐状态几何识别，并转化为子专家的训练与调用依据。在 Sudoku Extreme 上，三专家级联 Exact Match 达 95.78%，比 TRM-64 的 86.33% 高 9.45 个百分点，相当于消除 69.13% 的错误，同时平均步数从 64 降到 28.76。

rss · 机器之心 · 12月16日 13:43

**「背景」** 递归推理模型用一套小共享参数反复迭代隐状态，适合数独、迷宫、图着色等全局强耦合任务；这些任务通常按整题 Exact Match 评测，一处错误就整题失败。EvoReasoner 的关键前提是把 CLS token 隐状态当作整题状态摘要，并用 PCA/K-means 在中间步骤判断它更像成功还是失败。

**「关键概念」** CLS token 是递归模型中汇总整题信息的状态向量，EvoReasoner 用它判断当前题更像成功还是失败。PCA 与 K-means 把隐状态投影并聚成成功富集区和失败富集区，用来挑选训练数据、引导微调并决定推理时是否转交专家。

**「要点」** EvoReasoner 把“算几步”和“谁来算”分开，用同一套隐状态几何同时完成难例挖掘、子专家训练和推理路由。

**标签**: `#递归推理模型`, `#专家级联`, `#隐状态几何`, `#结构化推理`, `#模型效率`

---

<a id="item-science-popular-3"></a>
### [后量子加密迁移如何影响 HTTPS 与证书](https://sspai.com/prime/story/post-quantum-migration-under-the-hood) ⭐️ 8.0/10

文章从 HTTPS 登录网银解释后量子迁移：证书私钥泄露也不足以解密旧通信，因为临时协商密钥已丢弃，这就是前向保密；但攻击者可先截获密文、等算法被破解后再解密，长期数据仍面临风险。Anthropic 与 OpenAI 在 12 月 5 日联合声明中称发现部分密码系统数学弱点，虽未说明算法和算力，却把内部迁移提前到 2027 年上半年；Chrome 等浏览器已用 X25519MLKEM768 混合密钥交换降低单点失效风险。

rss · 少数派 · 12月16日 07:23

**「背景」** 在 TLS 1.3 中，浏览器和服务器先用临时 Diffie–Hellman 协商一次性会话密钥，再用网站证书私钥对握手签名以证明身份；前者用完可丢弃，后者长期保管。若长期证书私钥泄露但临时密钥已删除，旧通信仍可能保密，这就是前向保密；反之，若攻击者先截获密文、等算法被破解后再解密，就是“先收集，后解密”。

**「关键概念」** X25519MLKEM768：把传统 X25519 椭圆曲线密钥交换与后量子 ML-KEM-768 各做一遍，再合并结果生成会话密钥。ML-KEM/LWE：基于“带误差学习”格问题的密钥封装机制，用带噪声的线性关系让旁人难以反推私钥。CA 私钥：证书颁发机构用来给网站证书签名的长期密钥，一旦泄露可被用来签发任意域名的可信假证书。

**「要点」** 读者应记住，后量子迁移不是简单换算法，而是按数据保密期限和信任链风险分层推进：普通用户保持更新即可，网站和企业需优先排查 CA 证书链。

**标签**: `#后量子密码`, `#TLS 密钥交换`, `#前向保密`, `#格密码学`, `#证书迁移`

---

<a id="item-science-popular-4"></a>
### [AI 使用前的数据安全与数据主权](https://sspai.com/post/118379) ⭐️ 8.0/10

文章提出使用 AI 前应先理解数据归属、留存、导出、版权和密钥规则，而不是先优化提示词。作者用 Notion 数据丢失、DeepSeek 数据库暴露 100 万条日志、Claude 分享链接被搜索引擎收录近 600 条等案例说明云端 AI 数据风险。文章还梳理了关闭训练、临时对话、API 或企业零留存、本地模型、导出迁移和《个人信息保护法》第 45 条等可操作路径。

rss · 少数派 · 12月16日 03:08

**「背景」** 云端 AI 通常把用户输入、输出和对话历史保存在服务商服务器，并可能用于模型改进；“训练开关”只影响是否用于训练，不等于不保存。对技术读者而言，需要区分“不训练”“不留存”“可导出”和“本地部署”这几个不同安全层级。

**「关键概念」** 数据主权：用户应能控制、导出和迁移自己的数据，而不是只拥有平台访问权限。
零数据留存：请求处理完服务商不保留输入输出，但法律要求或违规调查除外。
数据可携带权：法律允许用户请求复制并转移个人信息，但平台配合程度不一。

**「要点」** 对普通用户，最现实的做法是关闭训练、敏感内容用临时对话或本地模型、定期导出并轮换密钥；对企业和创意工作，还要把版权与责任边界纳入流程。

**标签**: `#AI数据安全`, `#数据主权`, `#隐私政策`, `#本地模型`, `#AI版权`

---
{% endraw %}
