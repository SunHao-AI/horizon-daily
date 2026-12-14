---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

{% raw %}
> 从 90 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OnePlus Pad 2 Pro 原生 macOS 实验存疑](#item-tech-news-1) ⭐️ 6.0/10
2. [LLM 训练流程教程条目：从网页文本到推理模型，细节未证实](#item-tech-news-2) ⭐️ 5.0/10

**科技博客**
1. [Atlas 950 SuperPoD 上 vLLM Ascend 的 DeepSeek-V4.1-Flash 解码优化](#item-tech-blog-1) ⭐️ 8.0/10

**科普解读**
1. [AWS Greenlight：AI 智能体策略生成与验证](#item-science-popular-1) ⭐️ 8.0/10
2. [GitHub 迁移 CSS Modules 提升 SSR 性能](#item-science-popular-2) ⭐️ 8.0/10
3. [FAST-Evolve 用三权分立提升算法进化](#item-science-popular-3) ⭐️ 8.0/10
4. [端侧多模态模型如何实时理解视频](#item-science-popular-4) ⭐️ 7.5/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OnePlus Pad 2 Pro 原生 macOS 实验存疑](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 6.0/10

一个 GitHub 项目声称可在 OnePlus Pad 2 Pro 上原生运行 macOS，面向尝试非 Apple 硬件 macOS 移植的开发者。当前材料未提供驱动状态、安装步骤、基准测试或独立验证，因此该能力仍是未经证实的实验性声明。此类非 Apple 硬件 macOS 运行还可能受 Apple 许可限制。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**「背景」** macOS 通常只运行在 Apple 硬件上，而该项目声称把 Apple 的 XNU 内核和 macOS 用户空间移植到 OnePlus Pad 2 Pro（OPD2413，骁龙 8 Elite）。它描述为通过修改后的 XNU 内核和驱动直接运行 macOS，而不是在虚拟机中运行。

**「影响」** 对希望复现该项目的开发者而言，缺少可复现步骤和驱动清单意味着不能直接将其作为可用安装方案；在验证前，任何部署或兼容性判断都应视为高风险。

**「社区讨论」** 评论者主要讨论 AI 辅助 OS bring-up 的可行性，有人询问 agent 如何在目标硬件上自主测试，也有人指出 README 安装片段像 agent prompt 而非 shell 命令。另有用户质疑 OnePlus Pad 2 Pro 在美国的可购买性，并认为手动调试经历对技能积累很重要。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitnova.dev/en/r/yzddmr6/onepluspad-2pro-macos">yzddmr6/onepluspad-2pro-macos: Ports macOS to the OnePlus Pad ...</a></li>
<li><a href="https://hotrepo.ai/yzddmr6/onepluspad-2pro-macos">yzddmr6/onepluspad-2pro-macos: Run native macOS on OnePlus ...</a></li>

</ul>
</details>

**标签**: `#OS porting`, `#macOS`, `#AI-assisted development`, `#Hacker News`, `#experimental hardware`

---

<a id="item-tech-news-2"></a>
### [LLM 训练流程教程条目：从网页文本到推理模型，细节未证实](https://news.google.com/rss/articles/CBMibkFVX3lxTE5BVGhLczQ2RkNpMHVZTENpUmxNRG9NeGpQRmlhSHdHSFFqYkRWS0d6dG5LV0lyZWZZZGJlbnBXclh0V1lVejdBOW45WkxSRU5scUFjRlZUNy16RXRMMGc1TmpaSjBZTzktSTFYODdR0gFuQVVfeXFMTkFUaEtzNDZGQ2kwdVlMQ2lSbE1Eb014alBGaWFId0dIUWpiRFZLR3p0bktXSXJlZllkYmVucFdyWHRXWVV6N0E5bjlaTFJFTmxxQWNGVlQ3LXpFdEwwZzVOalpKMFlPOS1JMVg4N1E?oc=5) ⭐️ 5.0/10

该条目指向 MarkTechPost 的一篇教程，标题称将逐步解释大语言模型如何从原始网页文本训练到推理模型，面向希望理解训练管线的读者。当前抓取内容只包含标题和链接，没有正文、架构说明、数据管线细节、训练阶段参数或评测结果。因此，目前只能确认其主题是训练流程说明，无法核实具体方法、模型版本或可复现实现。

google\_news · MarkTechPost · 12月13日 11:27

**「背景」** 大语言模型通常先在大规模网络文本上预训练，再通过监督微调、偏好优化和强化学习等后训练阶段提升能力。相关摘要称，监督微调主要帮助模型学习输出格式，RLHF 或 DPO 用于学习偏好，而可验证奖励的强化学习（如 GRPO）则用于训练推理模型。

<details><summary>参考链接</summary>
<ul>
<li>How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models · SyncAI.news</li>
<li>How LLMs Are Trained: A Step-by-Step Guide From Raw Web Text to Reasoning Models | TolsAI</li>

</ul>
</details>

**标签**: `#LLM training`, `#reasoning models`, `#data pipelines`, `#model development`, `#engineering explainer`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Atlas 950 SuperPoD 上 vLLM Ascend 的 DeepSeek-V4.1-Flash 解码优化](https://vllm.ai/blog/2026-12-14-atlas-950-superpod-deepseek-v41-flash) ⭐️ 8.0/10

rss · vLLM Blog · 12月14日 00:00

**「背景」** 作者用 vLLM Ascend 在 64-NPU Atlas 950 SuperPoD 上评估 DeepSeek-V4.1-Flash 的 128K/1K 解码，检验 384 个路由专家在长上下文、高并发下如何兼顾吞吐、延迟和主机开销。

**「方案」** DEP64（DP64+EP64+TP1）把每 NPU 专家数降到 7，在 32 请求/NPU 时达到 6604.65 tok/s/NPU，较 DEP8 提升 93.7%，平均步长从 30.13 ms 降到 15.80 ms；MegaMoE 从 18.16 ms 降到 5.06 ms，贡献约 95% 的净下降。框架侧共享 KV 元数据、批量化 slot/window kernel、独立流准备 indexer 元数据，并把每 rank 绑定到本地 NUMA CPU 池，减少主机停顿和宽 EP 提交抖动。细粒度 TP 将 attention output projection 和 LM head 分片到 DP 子组，用集合通信返回完整结果，降低每 NPU 权重读写。MegaMoE W4A4 让 MegaMHC 直接写入 MXFP4 激活和 scale 到通信 buffer，GMM1/GMM2 在 Cube 核跑 FP4×FP4，Vector 核融合 SwiGLU、路由权重和重量化；Combine 用 URMA 直写 token owner 接收槽，并以 Data-as-Flag 哨兵值检测完成。作者也指出 EP64 相比 EP32 吞吐仅增 10.29%，MegaMoE 仍占步长 5.06/15.80 ms；DeepInfer 对比为近似读图，硬件峰值来自厂商规格。

**「启示」** 核心启示是：宽专家并行、W4A4 MegaMoE 与主机/通信协同优化能显著提升 MoE 解码，但继续扩大 EP 的边际收益下降，瓶颈转向剩余模型与通信。

**标签**: `#LLM serving`, `#MoE`, `#Ascend NPU`, `#vLLM`, `#inference optimization`

---

## 科普解读

<a id="item-science-popular-1"></a>
### [AWS Greenlight：AI 智能体策略生成与验证](https://www.infoq.cn/article/CUUoEbxcVXDQERH7Sewp?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

亚马逊云科技推出 Greenlight，用于为 AI 智能体的工具调用生成策略草案、进行形式化校验，并在智能体外部强制执行已批准策略。其核心流程是由大语言模型生成规则初稿，再借助与 IAM Access Analyzer 同源的自动化推理技术转换为形式化逻辑，由求解器检查同一会话内可能的调用序列；例如“拒绝金额超过 500 美元的退款”这类规则可不再依赖可能被模型忽略的系统提示词。文章同时强调其验证范围有限：分析器把工具输入视为对应类型的任意值，不读取 IAM 配置或企业目录信息，可能因超时返回“无法确定”，且 AgentCore 网关中金额会四舍五入到四位小数、时序策略默认只回溯同一会话最近 24 小时。

rss · InfoQ 中文 · 12月14日 15:00

**「背景」** AI 智能体常通过调用外部工具完成退款、查询、执行命令等动作，因此需要“策略”来规定哪些调用允许、哪些调用禁止。形式化验证则是把规则转换成可计算的逻辑模型，用求解器检查规则是否覆盖可能的调用序列，而不是只依赖提示词提醒模型。AWS Greenlight 的定位是在智能体外部生成、校验并强制执行这些工具调用策略。

**「关键概念」** Dogwood 是在 Cedar 基础上扩展的策略语言，新增了对同一会话内历史调用的时序条件支持。形式化验证指把策略规则转换为逻辑，并由求解器遍历同一会话内可能的调用序列，返回“已验证”“未验证”或“无法确定”。外部强制执行指策略在 AgentCore Gateway 或 Strands Box 本地运行，即使 Greenlight 服务不可用，智能体仍可继续工作。

**「要点」** Greenlight 把智能体安全策略从提示词层面移到可审批、可验证、可外部执行的层，但自然语言到形式化逻辑的转换仍不确定，且分析器覆盖范围有限。因此它更像带证据的护栏，而不是对智能体行为完全可靠的语义保证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/12/aws-greenlight-agents/">AWS Introduces Greenlight to Draft and Formally Verify Policies for...</a></li>
<li><a href="https://spectrum.ieee.org/aws-greenlight-formal-logic-agents">AWS Greenlight Uses Formal Logic to Constrain AI Agents</a></li>
<li><a href="https://ecommerce-shope.com/aws-greenlight-explained-how-aws-uses-math-to-keep-ai-agents-under-control/">AWS Greenlight Explained</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#formal verification`, `#policy enforcement`, `#LLM tool calling`, `#AWS`

---

<a id="item-science-popular-2"></a>
### [GitHub 迁移 CSS Modules 提升 SSR 性能](https://www.infoq.cn/article/WFvGdQEGyQCVc9GmjPAY?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

GitHub 发布报告称，github.com 历时三年从 styled-components 等 CSS-in-JS 方案迁移到 CSS Modules 后，服务器端渲染时间缩短 55%，组件初始化速度提升 25%。文章解释，这一收益来自把样式从每次请求时的运行时计算改为随 HTML 交付的静态样式表，从而减少客户端和服务器端开销。迁移还涉及 Primer 组件、约 7760 处 sx 属性、主题解耦、视觉回归测试和内部 codemod 工具。

rss · InfoQ 中文 · 12月14日 13:00

**「背景」** CSS-in-JS 是在 JavaScript 中定义样式并在运行时生成或注入 CSS 的方案，便于组件化但可能带来渲染和服务器端计算成本。CSS Modules 则把样式写在独立 CSS 文件中，由构建工具生成局部类名，使样式仍与组件就近维护，同时把成本前移到构建阶段。

**「关键概念」** sx 属性：Primer 中用于在组件上直接传入样式对象的旧样式接口，迁移中需要替换为 CSS Modules 类名。功能开关：迁移期间控制新旧样式变体启用的机制，便于逐步发布和回滚。视觉回归测试：通过比较界面截图或渲染结果，验证迁移前后组件外观保持一致的测试方式。

**「要点」** 对大型前端应用而言，样式方案的关键权衡不只是开发体验，还包括运行时成本；GitHub 的案例说明，把样式生成移到构建时可在高组件数量场景下显著改善 SSR。

**标签**: `#前端工程化`, `#CSS-in-JS`, `#CSS Modules`, `#服务器端渲染`, `#性能优化`

---

<a id="item-science-popular-3"></a>
### [FAST-Evolve 用三权分立提升算法进化](https://www.infoq.cn/article/My3VNkA7CfubpAhXgbKX?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

文章介绍 openJiuwen CoRSI 的 FAST-Evolve/EvoTrias，试图解决 coding agent 连续优化算法时搜索收窄、token 成本上升和拟合测试用例的问题。它把程序进化拆成 Govern、Propose、Judge 三类决策，分别交给控制器、coding agent 和隔离评测器，使搜索方向、候选生成和评分互不越界。文章称其在 Math、ADRS 和 Frontier-CS 上取得新 SOTA，并比 CORAL-4 低 64% token 成本；在鸿蒙图像接口和升腾 CV 融合算子案例中分别报告 1.92× 和 3.02× 加速。

rss · InfoQ 中文 · 12月13日 13:00

**「背景」** 程序进化（program evolution）通常指给定一个算法问题和一个评测器，让大模型或 coding agent 反复生成候选程序、提交评测，并基于高分候选继续改进；评测器负责判断候选是否有效并给出分数。coding agent 在这里不是只补全代码，而是能读写代码仓、运行命令并根据报错和评测结果修改程序。openJiuwen 的 FAST-Evolve 属于这类面向算法优化的智能体进化工具链，目标是让 coding agent 依据评测反馈持续迭代算法方案。

**「关键概念」** 三权分立：把 Govern、Propose、Judge 三类决策分别交给不同平面，避免一个 agent 同时规划搜索、生成代码和接触评测器。上下文胶囊：Governance 为每轮任务绑定的上下文包，写明 parent、inspirations 和相关经验，减少 agent 重读全部历史。运行时边界：在 agent 工具调用前检查权限，拒绝读取评测器源码或未授权任务目录，把边界建在 prompt 之外。软件流水：在升腾案例中，通过调整分块和启动间隔，让相邻轮次的计算与数据搬运重叠，以缩短总完工时间。

**「要点」** 读者应记住：当 coding agent 能力增强后，算法进化的关键不只是让它更自主，而是明确哪些决策必须留在 agent 之外。文章中的 SOTA、成本和业务提升主要来自项目自述，外部验证细节有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gitcode.com/openJiuwen/FAST-Evolve">openJiuwen / FAST - Evolve - AtomGit</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#program evolution`, `#LLM coding agents`, `#algorithm optimization`, `#evaluation isolation`

---

<a id="item-science-popular-4"></a>
### [端侧多模态模型如何实时理解视频](https://www.infoq.cn/article/WSolFmmYpsRoNhxjjFqw?utm_source=rss&amp;utm_medium=article) ⭐️ 7.5/10

文章解释格灵深瞳与 LMMs-Lab 发布 LLaVA-OneVision-2.5，如何在端侧不抽帧、不上云地实时理解视频。其核心是把视频码流中的运动向量和残差用于视觉编码前选块，并用流式协议 token 让模型边看边答；据文章披露，在 RK3588 与 RK1828 边缘盒子上，2B 和 4B 版本处理 1080p、30 fps 约 720 帧时，首个窗口后平均 0.70 秒和 0.82 秒给出判断。

rss · InfoQ 中文 · 12月14日 16:31

**「背景」** 端侧实时视频理解同时受带宽、时延、隐私和算力约束：持续上云会依赖网络，抽帧省算力却可能漏掉只持续几帧的异常。视频码流中的参考帧保留全局画面，运动向量和残差标注帧间变化，因此可在编码前判断哪些图像块值得优先处理。

**「关键概念」** 码流选块：利用视频压缩码流中的运动向量和残差，在视觉编码前优先处理变化明显的图像块。流式协议 token：加入词表的特殊标记，让模型在逐帧输入时决定沉默、回应或描述。全帧率输入：保留每秒 30 帧等原始帧率，而不是降为每秒 1 帧。

**「要点」** 端侧实时视频理解的关键不只是换小模型，而是把冗余筛选提前到编码前，并用流式协议让同一模型兼顾实时预警与离线回查。

**标签**: `#multimodal-large-models`, `#edge-inference`, `#video-understanding`, `#streaming-vision`, `#vision-token-compression`

---
{% endraw %}
