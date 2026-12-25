---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 132 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [ADSH 提升 LLM 智能体提示注入攻击成功率](#item-tech-news-1) ⭐️ 7.0/10
2. [TraceCraft：合成并验证可执行智能体轨迹](#item-tech-news-2) ⭐️ 7.0/10
3. [MoE 投机解码运行时补偿降低量化损失](#item-tech-news-3) ⭐️ 7.0/10
4. [InteractionGym 提供实时全双工代理闭环模拟](#item-tech-news-4) ⭐️ 7.0/10
5. [AAC-Bench 显示语音代理难将环境音频转为行动](#item-tech-news-5) ⭐️ 7.0/10
6. [ACE 用代码执行锚定自进化数学推理](#item-tech-news-6) ⭐️ 7.0/10
7. [Hessian 旋转揭示 LLM 大步优化二次直觉局限](#item-tech-news-7) ⭐️ 7.0/10
8. [Astra-Attn 自适应稀疏注意力提升视频扩散保真度](#item-tech-news-8) ⭐️ 7.0/10
9. [语言模型遗忘技能时内部机制差异](#item-tech-news-9) ⭐️ 7.0/10
10. [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](#item-tech-news-10) ⭐️ 7.0/10

**科普解读**
1. [清华开源 Accordion：让大模型按档伸缩计算深度](#item-science-popular-1) ⭐️ 8.0/10
2. [2026 年 AI 大模型改变了什么](#item-science-popular-2) ⭐️ 8.0/10
3. [面壁智能：AI 从模型能力转向可验证系统](#item-science-popular-3) ⭐️ 8.0/10
4. [换电机更要重建厂房的 AI 组织转型](#item-science-popular-4) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ADSH 提升 LLM 智能体提示注入攻击成功率](https://arxiv.org/abs/2612.40277v1) ⭐️ 7.0/10

论文提出 Adversarial Decision Support Harness（ADSH），为 LLM 智能体提供可复用、可学习的提示注入攻击构造框架，并将攻击过程约束为在固定工具集上的一系列决策。论文称，在 AgentDojo 和 MCPTox 环境中，ADSH 使 GPT-4o 对 GPT-6-Luna、Gemini-2.5-Pro 等前沿推理模型的攻击成功率从低于 30% 提升到超过 95%。作者还称，训练 ADSH critics 后，该框架可迁移到其他攻击模型和新目标智能体。

rss · arXiv cs.AI · 12月24日 04:10

**「背景」** 提示注入是一种将恶意指令藏入模型会读取的数据中的攻击方式，使智能体可能把这些指令当作用户命令执行。AgentDojo 等动态基准通过真实任务和工具返回数据，评估智能体在对抗环境中能否安全完成任务。

**「影响」** 对智能体安全团队和模型评测者而言，这意味着仅依赖开放式生成或启发式搜索的提示注入红队测试可能低估攻击面；评估应纳入工具约束型决策攻击和跨模型迁移测试，以检验防御在可复用攻击框架下的稳健性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Prompt_injection">Prompt injection - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2406.13352">[2406.13352] AgentDojo: A Dynamic Environment to Evaluate ... AgentDojo: A Dynamic Environment to EvaluatePrompt Injection ... Prompt injection - Wikipedia Prompt Injection Evals for AI Agents | AI Evals MCPTox: A Benchmark for Tool Poisoning on Real-World MCP Servers AgentDojo: A Dynamic Environment to Evaluate Prompt Injection ... AgentDojo: A Dynamic Environment to Evaluate Prompt Injection ...</a></li>
<li><a href="https://arxiv.org/html/2406.13352v3">AgentDojo: A Dynamic Environment to EvaluatePrompt Injection ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#prompt injection`, `#adversarial evaluation`, `#LLM security`, `#red teaming`

---

<a id="item-tech-news-2"></a>
### [TraceCraft：合成并验证可执行智能体轨迹](https://arxiv.org/abs/2612.40269v1) ⭐️ 7.0/10

TraceCraft 提出一个模块化框架，用于在可执行环境中合成并验证多轮工具调用智能体轨迹。它根据可用能力、用户画像和环境画像组合场景，并基于初始状态联合生成任务与成功标准；自适应用户模拟器与可替换智能体主干在环境中交互，质量检查结合规则、模型评估以及策略和观测不变量。论文称，在四个环境来源中，经过质量控制后保留超过 8k 条轨迹和超过 90k 个可训练助手轮次；对 Qwen3-4B 和 Qwen3-8B 进行监督微调后，四个代表性基准的平均分提升，并与现有数据集结果相当，代码已公开。

rss · arXiv cs.AI · 12月24日 03:58

**「背景」** 在训练可执行工具调用的智能体时，静态对话数据往往不足以证明中间动作是否正确，因为任务可行性取决于环境状态、用户行为和领域策略。近期已有工作尝试自动合成可执行环境与可验证任务，例如 EnvCraft 从自然语言描述生成沙箱环境和 RL 训练任务，Grafting 则从技能生成环境并产出经验证的多轮轨迹。TraceCraft 关注的是在此类可执行交互基础上，进一步把任务生成、用户模拟和分层质量校验组合成可复用的轨迹合成管线。

**「影响」** 对智能体后训练和评测工程而言，TraceCraft 提供了一条可复用的数据生成路径：用可执行交互、自适应用户模拟和分层验证来产生更可靠的监督信号，并可直接用于 Qwen3 系列模型的监督微调。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2609.05576">EnvCraft: Synthesizing Executable Environments in Agentic RL ...</a></li>
<li><a href="https://aclanthology.org/2026.emnlp-main.305/">From Agent Skills to Executable Environments: Frontier ...</a></li>

</ul>
</details>

**标签**: `#agents`, `#synthetic data`, `#tool use`, `#evaluation`, `#LLM systems`

---

<a id="item-tech-news-3"></a>
### [MoE 投机解码运行时补偿降低量化损失](https://arxiv.org/abs/2612.40254v1) ⭐️ 7.0/10

一篇论文提出面向 MoE 自投机解码的免校准运行时误差补偿与动态精度方法，用于缓解低比特量化造成的平均接受长度下降。作者在 Granite-3.1-3B-A800M-Instruct 上诊断称，共享目标 KV 缓存后约 90% 的剩余接受差距来自专家输出数值误差而非路由不匹配。其 VECD-MoE 和动态分层精度在 γ=6 无损验证下将 draft-target KL 散度降低 48%-50%，并在盲测中把 T=0.6 时的 E\[τ\] 提升 0.51-0.53；配套 Triton 验证内核以 0.987× 标准 BF16 延迟输出 BF16 结果和量化残差。

rss · arXiv cs.AI · 12月24日 03:45

**「背景」** MoE 自投机解码通常用低比特路由专家生成草稿，再由全精度权重并行验证，以加速推理；其收益取决于草稿被接受的平均长度 E\[τ\]。量化虽能降低计算和显存开销，但会引入专家输出误差，可能缩短接受长度并削弱加速效果。

**「影响」** 对 LLM 推理服务开发者，论文称其方法可叠加 ProQuant 和 Hadamard-Clip，使 4-bit 超过统一 5-bit、3-bit 超过统一 4-bit，且不增加永久权重位宽；但需在自己的模型、硬件和验证温度下复现，因为实验主要基于 Granite-3.1-3B-A800M-Instruct 和 γ=6 设置。

**标签**: `#MoE`, `#speculative decoding`, `#quantization`, `#LLM inference`, `#model compression`

---

<a id="item-tech-news-4"></a>
### [InteractionGym 提供实时全双工代理闭环模拟](https://arxiv.org/abs/2612.40251v1) ⭐️ 7.0/10

论文提出 InteractionGym（IG），一个面向实时全双工代理的闭环模拟器，将用户、代理、工具和环境的观察与动作放在共享虚拟时钟上。它通过小型内核向插件化参与者分发带时间戳的观察，并区分模型计算动作所需时间和动作在交互中发生所需时间。该设计可让离线模型生成包含打断、请求修改和待处理操作的全双工演示，并保留每个决策点可观察到的时序信息。

rss · arXiv cs.AI · 12月24日 03:44

**「全双工代理的闭环环境」** 全双工语音代理需要同时听和说，而传统回合制或离线评测环境难以表达打断、延迟以及动作改变后续观察等实时交互。相关 GitHub 项目与演示将 InteractionGym 描述为用于训练和评估这类代理的闭环环境，强调代理可在同一交互中持续感知并行动。

**「影响」** 对需要训练或评估语音、视觉和动作混合的实时代理的研究者，IG 提供了可构造全双工训练示例的轨迹格式，尤其适合处理用户打断和异步操作。实际可用性取决于插件生态、复现程度以及与现有代理训练流程的集成。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - williamLyh/InteractionGym · GitHub</li>
<li>GitHub - williamLyh/interaction-gym-demo: Interactive demo of DuplexInteractionGym, a closed-loop simulation environment for full-duplex spoken agents · GitHub</li>

</ul>
</details>

**标签**: `#agents`, `#multimodal`, `#simulation`, `#real-time`, `#training-data`

---

<a id="item-tech-news-5"></a>
### [AAC-Bench 显示语音代理难将环境音频转为行动](https://arxiv.org/abs/2612.40235v1) ⭐️ 7.0/10

AAC-Bench 提出一种评估语音代理是否能把环境音频作为行为上下文的基准，重点不是识别或转录音频，而是判断代理是否根据周围声音调整行动。论文报告前沿模型在必须“听到”上下文时明显退化：MiMo-V2.6-Flash 的 AAC-F1 从 79.7 降至 55.6，Gemini 3.8 Live 从 82.9 降至 45.8。作者还识别出两类失败：用户同时说话时模型更难识别关键声学事件；即使识别出事件，模型也常常不会据此行动，而同一场景以文本提供时却能正确选择。

rss · arXiv cs.AI · 12月24日 03:17

**「背景」** 现有语音代理评测多把音频当作需要识别、转录或回答的内容，较少考察环境声音是否应改变代理行为。AAC-Bench 将音频作为上下文，测试模型能否在听到环境声时调整行动，从而区分识别能力与基于上下文采取行动的能力。

**「影响」** 对语音代理和大型音频语言模型开发者而言，这项结果提示仅测试音频识别、转录或问答不足以评估主动式代理；部署前需要专门测试“环境声音到行为决策”的链路，尤其是用户正在说话、背景声与语音重叠的场景。

**标签**: `#voice-agents`, `#multimodal`, `#benchmark`, `#audio-understanding`, `#evaluation`

---

<a id="item-tech-news-6"></a>
### [ACE 用代码执行锚定自进化数学推理](https://arxiv.org/abs/2612.40227v1) ⭐️ 7.0/10

论文提出 Anchored Co-Evolution（ACE），面向自进化数学推理训练，用确定性代码执行替代 Solver 多数投票来生成伪标签。ACE 让冻结的 Coder 为每个生成问题编写程序，并通过执行共识建立已验证标签、用特权步骤重加权引导中间推理、用代码嵌入提升课程多样性，且无需额外查询成本。论文报告在四个 backbone 上，ACE 在七个数学基准和三个通用推理基准上取得最高平均准确率，并出现多轮稳定提升且无训练崩溃。

rss · arXiv cs.AI · 12月24日 03:07

**「背景」** 自演化推理通常让模型自己生成训练题，但缺少标准答案；R-Zero 等 zero-data 方法依赖模型自身投票产生伪标签。另一条线如 ReTool 已把代码执行纳入推理过程，说明可执行信号可用于数学推理。ACE 将代码执行进一步用于自演化标签、步骤和课程。

**「影响」** 对构建自进化推理或数学强化学习管道的开发者，ACE 提供了减少共享错误伪标签的具体路径：将可执行代码作为监督锚点，可缓解多数投票在边界难题上的失效；但该方法依赖问题能被可靠编码为程序，因此更适用于可计算、可验证的推理任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2508.05004">[2508.05004] R-Zero: Self - Evolving Reasoning LLM from Zero Data</a></li>
<li><a href="https://www.readingplus.ai/arxiv/2601.12538">Agentic Reasoning for Large Language Models: Foundations...</a></li>

</ul>
</details>

**标签**: `#LLM reasoning`, `#reinforcement learning`, `#code execution`, `#self-evolving agents`, `#benchmarks`

---

<a id="item-tech-news-7"></a>
### [Hessian 旋转揭示 LLM 大步优化二次直觉局限](https://arxiv.org/abs/2612.40275v1) ⭐️ 7.0/10

Jun Zhu 在 arXiv 论文中报告，基于二次模型的优化直觉在 LLM 大步预训练中可能失效，并给出四个现象：学习率乘以最大 Hessian 特征值可远高于经典稳定阈值 2，而方向性指标仍在 2 附近振荡；投影掉主 Hessian 特征向量会引发严重损失尖峰或无法加速；沿主特征向量移动损失下降很少；模型合并不能替代学习率衰减。作者用仅含两个训练样本的 logistic regression 证明，梯度下降可在任意长训练窗口内维持任意大的超临界 sharpness 同时使损失减半以上，原因是主导局部曲率的样本每步变化导致 Hessian 旋转。论文还发现，在 LLM 预训练的全批量梯度下降中，最尖锐 Hessian 特征方向在小学习率下几乎固定，在大学习率下每步可旋转 79.2°，并猜想这会阻碍二阶优化器超越大步一阶方法。

rss · arXiv cs.LG · 12月24日 04:09

**「背景」** 经典二次优化分析常把学习率乘以最大 Hessian 特征值是否超过 2 作为稳定阈值，并据此设计抑制振荡、投影曲率方向或二阶更新等干预。该论文讨论的是大步 LLM 预训练，其中损失面并非固定二次曲面，因此局部曲率方向和主导样本可能随步数快速变化。

**「影响」** 对训练系统工程师而言，直接套用 Hessian 特征向量干预或模型合并来替代学习率衰减可能带来损失尖峰或无效加速；在大步预训练中，应优先验证特征方向旋转、方向性稳定指标和实际损失曲线，而不是只依赖最大特征值阈值。

**标签**: `#LLM optimization`, `#Hessian analysis`, `#training dynamics`, `#learning rate`, `#model merging`

---

<a id="item-tech-news-8"></a>
### [Astra-Attn 自适应稀疏注意力提升视频扩散保真度](https://arxiv.org/abs/2612.40216v1) ⭐️ 7.0/10

Astra-Attn 是论文提出的一种训练无关自适应稀疏注意力方法，面向视频扩散 Transformer 的推理加速。它利用最后一次 dense warm-up step 估计每个注意力头误差随精确块分配的变化，并按 pooled attention mass 和 key variation 对块排序，在当前请求上分配预算而无需离线 head table。在约 85% 参考稀疏度下，论文报告其在 Wan2.1-14B、HunyuanVideo-13B 和 LTX-2.3-22B 上相比 Sol-Attn 将 PSNR 提升 0.30–2.48 dB，并得到最低 LPIPS；代码已在 GitHub 提供。

rss · arXiv cs.LG · 12月24日 02:54

**「背景」** 视频扩散 Transformer 的注意力计算开销很大，稀疏注意力通过只精确计算部分注意力块来降低推理成本，但相同的精确块比例在不同注意力头和不同生成请求中可能产生差异很大的误差。此前出现的 Sol-Attn 是一种训练无关的在线注意力稀疏化方法，通过动态块路由和稀疏计算加速视频生成推理；Astra-Attn 正是在这一路线上进一步按每个注意力头的误差变化动态分配精确块预算。

**「影响」** 对视频扩散推理用户而言，Astra-Attn 提供了一条无需重新训练即可在相同稀疏度下更接近 dense 输出的路径，并可能在选定工作点通过更高稀疏度降低延迟；实际效果仍取决于目标模型、硬件和代码集成。

<details><summary>参考链接</summary>
<ul>
<li>[2607.24027] Sol-Attn: Accelerating Video Generation Inference via On-the-Fly Attention Sparsification</li>
<li>Paper page - Sol-Attn: Accelerating Video Generation Inference via On-the-Fly Attention Sparsification</li>

</ul>
</details>

**标签**: `#video diffusion`, `#sparse attention`, `#inference optimization`, `#transformers`, `#benchmarking`

---

<a id="item-tech-news-9"></a>
### [语言模型遗忘技能时内部机制差异](https://arxiv.org/abs/2612.40214v1) ⭐️ 7.0/10

该 arXiv 论文比较了 OpenMath-Nemotron 1.5B 和 7B 在八种合成算术与查找表算子上的遗忘方法，发现不同方法抑制的机制不同。梯度上升方法会同时抑制算子名称和计算，并损害其他技能；IdkDPO、PDU 和 RMU 主要只抑制规则名称。在强制解码下，IdkDPO 和 NPO 模型仍强烈偏向被抑制的值；当两个模型共享十位数线索时，接近随机的模型可恢复各自个位数，说明模型可能仍保留本应遗忘的信息。

rss · arXiv cs.CL · 12月24日 02:53

**「背景」** 机器遗忘旨在移除大语言模型中特定已学知识、能力或行为，同时尽量保留模型整体效用，常见方法包括梯度上升、IdkDPO、PDU 和 RMU 等。已有研究还发现，一些遗忘方法可能只是抑制目标知识而非真正删除，轻量再训练就可能恢复被遗忘内容。因此，判断模型是否真的失去某项技能，需要区分名称抑制、计算抑制和输出抑制等机制。

**「影响」** 对模型编辑和安全评估而言，仅靠自由生成或强制解码测试可能误判遗忘效果；需要加入共享线索恢复、oracle 对照或内部计算探针，以检测被抑制但保留的信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2611.11902">Spectral Unlearning : Transformer Structure-Preserving Updates for...</a></li>
<li><a href="https://www.chapterpal.com/s/ph84czaq/unlearning-or-obfuscating-jogging-the-memory-of-unlearned-llms-via-benign-relearning">Unlearning or Obfuscating? Jogging the Memory of Unlearned LLMs...</a></li>

</ul>
</details>

**标签**: `#LLMs`, `#unlearning`, `#mechanistic interpretability`, `#model editing`, `#evaluation`

---

<a id="item-tech-news-10"></a>
### [腾讯混元开源 Hy4.1 flash：220B 总参数、12B 激活、1M 上下文](https://aihot.news/daily/2026-12-25) ⭐️ 7.0/10

腾讯混元团队发布开源模型 Hy4.1 flash 及其 INT4 量化版，权重已上线 Hugging Face、ModelScope 和 AtomGit，供开发者下载和部署。该模型总参数为 220B（含 63.5B Engram 参数），每 token 激活约 12B，支持文本与图像输入、文本输出，上下文窗口达 1M tokens。

rss · AIHOT 日报 · 12月25日 00:00

**「背景」** Hy4.1 flash 是腾讯混元以开源权重形式发布的模型，其关键背景在于采用大总参数、小激活参数的稀疏架构：总参数 220B，但每个 token 仅激活约 12B，说明推理时实际参与计算的参数规模远小于总参数规模。该模型支持文本与图像输入、文本输出，并提供 1M token 上下文窗口和 INT4 量化版本，面向长上下文与部署成本敏感的场景。

**「影响」** 对需要私有化部署或长上下文多模态应用的团队，Hy4.1 flash 的 12B 激活参数和 INT4 量化版本可能降低推理资源门槛，但实际效果仍取决于量化后的精度、长上下文稳定性和部署工具链兼容性。

**标签**: `#open-source LLM`, `#MoE`, `#multimodal models`, `#long-context`, `#AI news digest`

---

## 科普解读

<a id="item-science-popular-1"></a>
### [清华开源 Accordion：让大模型按档伸缩计算深度](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&amp;mid=2651082804&amp;idx=3&amp;sn=b514c8d251fa76c02a6065a60e4fc2e5) ⭐️ 8.0/10

文章介绍清华大学团队开源的 Accordion 弹性深度循环语言模型：它采用 MoE 架构，包含 24 个 Transformer 层，总参数约 6B，非循环模式每 token 激活约 0.54B 主干参数，并通过第 7–18 层的固定前缀循环实现五档计算深度，且弹性深度贯穿预训练、SFT 和 RL。其核心发现是同一套权重可在不切换模型的情况下调节推理算力：从最低档到最高档，37 项任务中有 34 项得分提升，综合得分从 54.89 升至 57.45，High 档用一半额外层计算获得最高档约 87% 的性能增益。

rss · 机器之心 · 12月24日 08:00

**「背景」** Loop Transformer 通过重复执行部分网络层来增加有效计算深度，而不是直接增加模型参数。MoE 让每个 token 只激活部分专家，因此总参数量可以大于每 token 实际计算的主干激活量。

**「关键概念」** 固定前缀层循环从第 7 层开始连续选取前 k 层，并让每层执行两遍后再进入下一层。MoE 专家重选指第二遍计算根据更新后的隐藏表示重新选择专家，而非简单复用第一遍结果。

**「要点」** Accordion 表明，大模型推理算力分配除了延长思考链，还可以在同一套权重内按任务复杂度伸缩计算深度。当前限制是计算深度需在每次请求开始前选定，自适应选择档位仍是后续方向。

**标签**: `#循环Transformer`, `#弹性计算深度`, `#大语言模型`, `#MoE`, `#推理效率`

---

<a id="item-science-popular-2"></a>
### [2026 年 AI 大模型改变了什么](https://www.ifanr.com/1704211?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 8.0/10

文章认为，2026 年 AI 大模型的核心变化是从“能写代码”扩展到“用代码生成视频、3D、插件和渲染器”，并进一步从聊天工具变成能调用设备、服务和关系的个人代理。它用 GPT-Ada 设计可启动 Linux 的 RISC-V 核心、OpenRouter 上 Agent Token 占比到 11 月升至 79%、DeepSeek V4.1 每百万 Token 0.02 美元等数据，说明能力跃迁与价格竞争同时发生。

rss · 爱范儿 · 12月24日 05:37

**「背景」** 这里的“大模型”指能根据文本、图像等输入生成代码、视频、3D 内容或执行任务的基础模型；“Agent”指能连续调用工具、记住上下文并替人完成多步任务的 AI 程序。文章讨论的不是单一模型参数，而是模型能力、API 价格、硬件入口和内容生产方式之间的连锁变化。

**「关键概念」** Coding 一切：模型不只写程序，还临时生成插件、渲染器、3D 场景或视频工具来完成创作。开放权重模型：权重可下载或部署的模型，文章称其 Token 用量在 OpenRouter 上到 11 月下旬达 78%。个人代理：能跨手表、耳机、眼镜等设备调用权限和记忆的个人 AI 入口。

**「要点」** 读者应记住：2026 年的关键不只是 AI 更聪明，而是智能变得便宜、代理化并嵌入设备与内容生产，真正的问题转向多出来的生产力归谁。

**标签**: `#AI agents`, `#large language models`, `#open-source models`, `#AI coding`, `#AI industry trends`

---

<a id="item-science-popular-3"></a>
### [面壁智能：AI 从模型能力转向可验证系统](https://www.infoq.cn/article/rWkOEexC2tmBTze1BQKB?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

面壁智能联合创始人刘知远将公司愿景从“AGI for Lives”调整为“AI for Lives”，并提出 2027 年 AI 将从模型能力转向系统生命力、真实世界智能和事实验证。其新发布的 MiniCPM-o 5.5 采用 35B-A3B MoE 架构，已在 iPad 上实现本地全双工全模态实时交互，但端侧实时工具调用尚未实现。公司还披露 AI 自研 Infra 进展，其中 AI 从零编写的训练框架 ForgeTrain 在 7 组配置上达到专家优化实现的 1.05 至 1.33 倍，并已用于实际预训练；李宇轩预测，若云端能力向端侧迁移延续，2028 年端侧或出现递归自我改进。

rss · InfoQ 中文 · 12月24日 18:13

**「背景」** 面壁智能在首届技术开放日发布 MiniCPM-o 5.5，该模型采用总参数 35B、每生成一个 token 激活约 3B 的混合专家（MoE）架构，被定位为可在端侧进行实时交互的原生全双工全模态智能体。全双工全模态指模型在持续交互中同时处理视觉、语音、思考和工具调用，而不是传统的一问一答轮次式交互。公司还披露 AI 已参与 GPU 算子生成和训练框架 ForgeTrain 等基础设施研发，并提出若云端能力持续向端侧迁移，2028 年端侧可能出现递归自我改进（RSI），即 AI 用改进后的能力继续优化自身底层架构、算法和数据。

**「关键概念」** 端侧全双工全模态：模型在手机、平板等本地设备上同时感知、思考、说话和调用工具，而不是等用户说完再轮流回复。
35B-A3B MoE：MiniCPM-o 5.5 采用的混合专家架构，通过稀疏激活在端侧平衡模型能力与算力压力。
ForgeTrain：由 AI 从零编写的大模型训练框架，先做比特级一致对齐，再用真实训练任务验证每次修改。
递归自我改进（RSI）：AI 用自身能力改进底层架构、算法和数据，再进入下一轮改进，形成复利循环。

**「要点」** 这篇文章的核心不是某个模型分数，而是 AI 基础设施和验证闭环：当 AI 能生成代码、训练框架和科学计算优化时，可重复验证与端侧部署决定它能否真正落地。2028 年端侧 RSI 只是公司预测，当前更可靠的是 AI 已在算子、训练、推理和科学计算中承担可验证的优化工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261224A04T8L00">面壁智能发布 MiniCPM-o 5.5：总参数 35B，称端侧算力可达云端 10 倍</a></li>
<li><a href="https://radar.suversal.com/event/efa9d3187bba7">面壁智能发布MiniCPM-o 5.5，宣布愿景转向AI for Lives · AI·RADAR</a></li>
<li><a href="https://hub.baai.ac.cn/view/61001">面壁智能在首届 TechDay 亮相 MiniCPM-o 5.5：35B 总参、约 3B 激活，...</a></li>

</ul>
</details>

**标签**: `#大模型`, `#端侧AI`, `#AI基础设施`, `#多模态智能体`, `#递归自我改进`

---

<a id="item-science-popular-4"></a>
### [换电机更要重建厂房的 AI 组织转型](https://www.infoq.cn/article/IDzMqHJ6hRcAu0Bs9v8Y?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

文章解释企业 AI 为何常停在个人提效：麦肯锡 2026 年调查显示 80%受访者称 AI 提升个人效率，但仅 6%达到将至少 5%息税前利润归因于 AI 的“高绩效”标准。文章认为答案不是继续换工具，而是像电气化时代重建厂房一样，重建任务编队、组织记忆和结果闭环，并用 Stripe 每周超 1300 个智能体生成 PR 经人工审核合入等案例说明新组织形态。

rss · InfoQ 中文 · 12月24日 18:00

**「背景」** 文章借经济史学家保罗·戴维的“电机与厂房”类比说明，通用目的技术要兑现生产率，必须等待厂房布局、分工和制度等互补性组织投资完成。旧厂房的三根梁按岗位分工、经验留在个人脑中、用使用率考核，都是为“人”这种生产要素设计的旧结构。

**「关键概念」** 智能组织：围绕结果配置人和智能体，让最小交付单元从多岗位接力变成一个人带着一组智能体。组织记忆：把个人隐性经验、纠正记录和可复用方法沉淀成人与智能体都能调用的系统资产。结果闭环：从业务结果出发设计流程，用任务质量、处理周期等指标持续迭代，而不是只看开通率或 Token 消耗。

**「要点」** 读者应记住，AI 转型的分水岭不是模型或工具采购，而是是否重画流程、让经验回流、并把考核从“用了没有”转向“改变了什么”。

**标签**: `#AI组织转型`, `#智能体`, `#企业AI落地`, `#组织记忆`, `#人机协作`

---
{% endraw %}
