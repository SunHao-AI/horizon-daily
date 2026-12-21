---
layout: default
title: "Horizon Summary: 2026-12-21 (ZH)"
date: 2026-12-21
lang: zh
---

{% raw %}
> 从 70 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [Sharpa TacBPM：触觉先验提升灵巧手姿态调整](#item-tech-news-1) ⭐️ 6.0/10
2. [华为盘古开源升腾三大核心算子](#item-tech-news-2) ⭐️ 6.0/10
3. [Nature Medicine 随机试验评估推理 LLM 辅助罕见病诊断](#item-tech-news-3) ⭐️ 6.0/10

**科普解读**
1. [OpenAI 发布 BSD 秩猜想候选证明](#item-science-popular-1) ⭐️ 8.0/10
2. [三体问题被证明计算困难](#item-science-popular-2) ⭐️ 7.0/10
3. [AICon 2026：Agent 落地卡在记忆、知识与工程环境](#item-science-popular-3) ⭐️ 7.0/10
4. [Uber 用三层架构与隔离集群重构广告市场](#item-science-popular-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Sharpa TacBPM：触觉先验提升灵巧手姿态调整](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247971343&amp;idx=3&amp;sn=f81a97325850b3d2705190cef1db7eec) ⭐️ 6.0/10

Sharpa Robotics 团队提出 TacBPM，一种以触觉和本体感知为条件的灵巧手行为先验，用于手内物体姿态调整。它从八个球体尺度专家策略中蒸馏出重定向、重抓取和稳定抓握等技能，并让下游策略只预测潜空间残差动作，而不是直接输出 22 维关节指令。报道标题称，该方法在五种几何形状上的姿态调整成功率从 1% 提升到 70%；但当前材料未给出完整基准、复现细节或第三方验证。

rss · 量子位 · 12月20日 06:25

**「背景」** 灵巧手在调整物体姿态时，需要持续维持指尖接触；当物体重定向、滑动或支撑关系变化时，仅靠关节目标指令难以稳定控制。TacBPM 因此将触觉与本体感知结合，从简单球体任务的专家策略中蒸馏出可复用的接触行为先验，为下游策略提供潜空间残差动作接口。

**「影响」** 对灵巧手策略开发者而言，TacBPM 的价值在于把接触技能压缩成可复用潜空间接口，减少每个任务从零学习手指步态的成本；但它依赖可靠触觉接触强度、三维接触位置和多教师专家策略，实际迁移到不同手型或无触觉硬件时可能受限。

**标签**: `#embodied-ai`, `#robot-learning`, `#tactile-sensing`, `#dexterous-manipulation`

---

<a id="item-tech-news-2"></a>
### [华为盘古开源升腾三大核心算子](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247971343&amp;idx=1&amp;sn=a1ee34fea266470c783d2cbe838fe04c) ⭐️ 6.0/10

华为盘古团队开源升级后的盘古算子库，将 Indexer、SFA 和 mHC 三个大模型核心算子在升腾生态上重写，面向使用 Atlas A3 和升腾 950 的模型训练与推理用户。报道中称，在 Atlas A3 上相较原有实现，三个算子获得 2 到 3.5 倍加速；在升腾 950 上，mHC 相比三段式 FP32 方案达到 3.34 倍加速。这些加速数字来自厂商披露，摘录未提供完整基准、方法或复现细节。

rss · 量子位 · 12月20日 06:25

**「背景」** 华为盘古是华为开发的大模型系列，2023 年正式推出。该报道中的“盘古算子库”是面向升腾硬件重写大模型核心算子的开源实现。报道还提到，DeepSeek 提出的 DSA 与 mHC 路线已被多家国产大模型采用，因此升腾上的高效算子实现会影响模型迁移与推理部署。

**「影响」** 对采用 Indexer、SFA、mHC 的国产模型，升腾用户可把该开源库作为硬件感知优化参考；实际收益仍需按模型形状、精度和硬件配置复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Huawei_PanGu">Huawei PanGu - Wikipedia</a></li>

</ul>
</details>

**标签**: `#operator optimization`, `#Ascend`, `#inference engineering`, `#training engineering`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Nature Medicine 随机试验评估推理 LLM 辅助罕见病诊断](https://news.google.com/rss/articles/CBMirAFBVV95cUxQcjVYRmRBQ3pnVzM5eWptT1laVXhiMndmZFVrLXc1V1NmTjk0ZzE4TGNoNGdtZmhrVVE0UEljTk9jdk9ManN6V0NvREZqNDBQZ25aR3o0UXpTQUVLNW55eGNraXpxdGwtMU5mck1pMnNIRTFpRTNwanIydmg5T1ZYcmFyOGRnWVE4OHNKVEpJal9salVCT19POXpkTHdTMG44b2hUYlg1SEtHeFYx?oc=5) ⭐️ 6.0/10

Nature Medicine 报道的一项随机 AI 医生辅助试验评估了推理型大语言模型在罕见病诊断中辅助医生的作用。报道未说明模型名称、版本、架构、训练数据、基准、试验规模、随机化细节或结果数值。因此，目前只能确认该研究将推理 LLM 用于临床罕见病诊断辅助场景，不能判断其诊断性能、适用范围或监管状态。

google\_news · AI Weekly · 12月20日 09:12

**「研究背景」** 该研究采用随机医生辅助试验，将医生分配到不同辅助条件下，以评估 AI 对罕见病诊断的实际帮助。发表于 Nature Medicine 的论文评估了名为 RaDaR 的推理大语言模型，并报告其辅助使医生罕见病诊断准确率较仅使用互联网搜索提高 21.44 个百分点。

**「影响」** 对临床 AI 研究者和医疗系统而言，随机试验设计比单纯回顾性评估更能支持因果推断，可能影响推理 LLM 在诊断辅助工具中的评估方式。但在缺少具体结果指标前，不能据此推荐部署或改变罕见病诊断流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dexscience.eu/health/randomized-trial-tests-a-reasoning-ai-model-as-a-rare-disease-diagnosis/">Randomized trial tests a reasoning AI model as a rare - disease ...</a></li>
<li><a href="https://arxiv.org/abs/2606.24510">[2606.24510] A specialized reasoning large language model for...</a></li>
<li><a href="https://techorcoffee.com/blog/radar-ai-lifts-rare-disease-diagnosis-accuracy-by-21-points">RaDaR AI Lifts Rare - Disease Diagnosis Accuracy by 21 Points</a></li>

</ul>
</details>

**标签**: `#LLM reasoning`, `#clinical AI`, `#evaluation`, `#medical diagnosis`, `#NLP`

---

## 科普解读

<a id="item-science-popular-1"></a>
### [OpenAI 发布 BSD 秩猜想候选证明](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&amp;mid=2651081732&amp;idx=2&amp;sn=5ec79274e05212e4d42b572a1318f83d) ⭐️ 8.0/10

机器之心报道，OpenAI 于 2026 年 12 月 19 日在 GitHub 发布四篇预印本，称一款未具名内部 AI 模型给出 896 页候选证明，声称解决千禧年难题 BSD 猜想。主论文首页结论为：对有理数域上的每一条椭圆曲线，代数秩都等于解析秩；团队还公开了核心结论的 Lean 形式化证明。文章强调这是候选证明而非已完全验证的定理，且论文首页说明未一般确定精细 BSD 猜想中首个非零系数的值。

rss · 机器之心 · 12月20日 03:05

**「背景」** BSD 猜想把椭圆曲线有理点群的代数秩与相应 L 函数在 s=1 处零点阶数（解析秩）联系起来；怀尔斯为克雷研究所写的题面要求证明第一个非零项次数等于代数秩。此前格罗斯、扎吉尔、科利瓦金等已解决解析秩为 0 或 1 的情形，难点在更高秩。

**「关键概念」** 椭圆曲线：由 y² = x³ + ax + b 等方程定义、带特殊点加法的一类曲线。代数秩与解析秩：前者是有理点群去掉有限阶点后的独立方向数，后者是 L 函数在 s=1 处泰勒展开第一个非零项的次数。Tunnell 判据：通过有限组整数解计数判断同余数问题的准则，其充分性原本依赖 BSD 猜想。

**「要点」** 如果该候选证明经数学界验证成立，BSD 秩猜想将被解决，并使 Tunnell 同余数判据的充分性不再依赖未证明猜想。

**标签**: `#AI mathematics`, `#formal proof`, `#BSD conjecture`, `#elliptic curves`, `#OpenAI`

---

<a id="item-science-popular-2"></a>
### [三体问题被证明计算困难](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&amp;mid=2651081732&amp;idx=1&amp;sn=89d35c58c8618f7fce1a1e0770f1a84c) ⭐️ 7.0/10

文章介绍 MIT 研究者把 TQBF 逻辑题编码进三个天体的质量、初始位置和速度，让引力在约定时刻通过两颗天体的距离读出答案，从而证明即使在精确输入、平面运动且不相撞的宽松条件下，预测距离也属于 PSPACE-hard。构造中观测时刻可固定在 10 亿年后，任意两天体距离小于 1 个天文单位、速度低于每秒 0.67 公里，但最重与最轻天体质量比需随题目长度指数增长。研究者称 GPT-6.2 Astra 在多轮提示后帮助得到主定理，并用 Lean 完成形式化证明。

rss · 机器之心 · 12月20日 03:05

**「背景」** 三体问题给定三个天体的质量、初始位置和速度，在万有引力下预测未来位置；两体可用开普勒定律高效计算，三体则因相互牵引和混沌而难以闭式求解。计算复杂性中的 PSPACE 指可用多项式内存解决的判定问题，TQBF 是其中典型难题，任何 PSPACE 问题都可多项式时间改写为 TQBF。

**「关键概念」** PSPACE-hard：问题至少和 PSPACE 中最难问题一样难，若它能高效解决，则 PSPACE 内问题都可高效解决。TQBF：判断由“任意”“存在”量词约束的布尔公式是否为真的问题。引力偏转：两颗小天体近距离交会时，彼此引力改变后续轨道，使轨道状态保留上一步运算结果。

**「要点」** 这项结果把三体问题的困难从“数值误差和混沌”推进到“计算复杂性”层面，并提醒评估 AI 物理模拟器时要看测试集参数，固定质量相等、初速度为零等条件会排除这类难例。

**标签**: `#计算复杂性`, `#三体问题`, `#AI辅助证明`, `#物理模拟`, `#PSPACE`

---

<a id="item-science-popular-3"></a>
### [AICon 2026：Agent 落地卡在记忆、知识与工程环境](https://www.infoq.cn/article/KXiE4f3RDyxdaekZcblZ?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

AICon 2026 北京站讨论 AI Agent 从能回答走向能执行后，企业交付为何没有同步变快，核心答案是落地瓶颈在记忆、领域知识、工程环境与责任机制，而不只是模型能力。淘宝实践显示，补齐工程环境和私域知识后，AI 需求覆盖度达 62%，交付周期从 21 天缩到 5.97 天，人均介入 24 次。

rss · InfoQ 中文 · 12月20日 15:33

**「背景」** 对技术读者而言，需要区分模型能力与生产系统能力：前者决定单次回答质量，后者决定长任务能否被验收、复用和追责。

**「关键概念」** 端侧记忆：把个人历史数据留在本地并压缩成可检索索引，供 Agent 按需调用。领域知识：企业代码、配置、日志和隐性规则中可核验的业务事实与约束。工程环境：让 Agent 能理解、修改、验证改动的仿真、门禁与协作平台。责任机制：权限边界、成本控制、异常接管和任务恢复等可追责控制。

**「要点」** 读者应记住：Agent 规模化不是换更强模型，而是把知识、上下文、验收和追责做成可度量系统。

**标签**: `#AI Agent`, `#LLM工程化`, `#企业级AI落地`, `#领域知识`, `#AI研发交付`

---

<a id="item-science-popular-4"></a>
### [Uber 用三层架构与隔离集群重构广告市场](https://www.infoq.cn/article/7QwoNFONhuBDGP4amrPW?utm_source=rss&amp;utm_medium=article) ⭐️ 6.0/10

Uber 将广告市场拆成供应端、市场协调层和需求方，以支持外卖、打车和站外广告中的多种格式、供应来源和购买模式。核心组件 AdSpec 描述广告格式、符合条件供应商、定价和竞价配置，使首页信息流可用 CPC 和第二价格竞价，而打车行程场景可优先直购、竞价备用。市场控制器还能隔离需求方故障，使某个提供方超时或返回无效响应时请求继续由其余提供方处理。

rss · InfoQ 中文 · 12月20日 11:00

**「背景」** 广告市场通常要把广告位供给、交易策略和广告主出价连接起来；Uber 的改造重点是把产品差异从核心交易逻辑中移出。与 OpenRTB 标准化外部交易平台和竞价者通信不同，Uber 的平台主要协调内部供需组件，因此可以携带更丰富的内部上下文。

**「关键概念」** AdSpec 是描述广告格式、符合条件供应商、定价和竞价配置的规范。请求扩展用于承载搜索候选项、行程信号或店铺元数据等产品上下文。隔离式集群为外卖、打车和站外广告提供独立部署、上线、告警和仪表盘，但运行同一市场代码库。

**「要点」** 对技术读者而言，关键不是单一算法，而是用规范、上下文扩展和故障隔离把多产品广告需求从核心市场逻辑中解耦。

**标签**: `#广告技术`, `#分布式架构`, `#市场协调`, `#服务隔离`, `#OpenRTB`

---
{% endraw %}
