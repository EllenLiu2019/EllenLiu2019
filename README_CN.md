<div align="center">
  <h1>你好，我是 Ellen Liu 👋</h1>
  <p>
    <a href="README.md">English</a> | 
    <b>简体中文</b>
  </p>
</div>

## 🧠 技术栈与核心能力

智能化企业系统建设路线图，涵盖全栈人工智能工程、云基础设施架构及模型部署等核心技术领域。

```mermaid
graph TD
    %% Root Node
    Core[架构能力矩阵]:::root
    
    %% Level 1 Branches
    Arch[企业级架构]:::branch
    AI[AI 与大数据]:::branch
    Cloud[云原生与 DevOps]:::branch
    
    Core --> Arch
    Core --> AI
    Core --> Cloud

    %% Enterprise Architecture
    Arch --> Java[Java 生态与 Spring]
    Arch --> Dist[分布式系统 / Kafka]
    Arch --> Micro[高可用架构设计]

    %% AI & Data Engineering
    AI --> LLM[RAG 与大模型应用]
    AI --> Serving[模型部署与推理优化]
    AI --> DataPipe[数据流水线 / Spark]

    %% Cloud Native & DevOps
    Cloud --> K8s[Kubernetes / OpenShift]
    Cloud --> Obs[可观测性 / OpenTelemetry]
    Cloud --> CICD[CI/CD 流水线]

    %% Styling
    classDef root fill:#fff,stroke:#333,stroke-width:3px,font-size:15px;
    classDef branch fill:#f4f4f4,stroke:#666,stroke-width:1px,font-size:13px;
```

## 🚀 Highlighted 工作

- **开源 AI 项目**: [基于 BERT 的声明检测模型](https://huggingface.co/XiaojingEllen/bert-finetuned-claim-detection) (Apache-2.0)
  - *已被哥伦比亚大学 (UBC) 研究项目引用。*
  - *手写 Transformer 核心代码，以验证理论与工程的一致性。*
- **金融基础设施**: 从 0 到 1 构建数字银行支付中间件及智能保险理赔系统。

## 📑 每日论文速递 (ArXiv)
<!-- DAILY_ARXIV_SUMMARY_START -->
**更新日期: 2026-12-20**

### 1. [SAE特征的可执行注释](http://arxiv.org/abs/2612.29416v1)
- **摘要**: 稀疏自编码器（SAE）特征在实践中是通过其描述来使用的。虽然特征的激活 prevalence 为 $10^{-4}$，但 LLM 描述是在平衡准确率上进行评估的。在自然 prevalence 下重新评分时，描述的性能骤降至 0.01-0.05 $F_1$，并且所描述的概念比特征本身的 prevalence 高出 40-200$\times$。在本工作中，我们表明标注一个特征等价于在 token 及其上下文的独热编码上学习一个布尔函数。我们通过使用基于（偏移，token）文字的单调线性阈值函数（LTF）学习该函数，对三个 GemmaScope 字典中的每个特征进行标注，并在留出文本上直接将其作为逐 token 检测器进行评估。这些标注在该领域自身的基准上优于 LLM 描述，并且在自然 prevalence 下得分高出 $\sim$5-24$\times$。在这一尺度上评分时，字典分解为平衡评估无法区分的层次，并且 LTF 权重直接揭示了多语言概念、样板模板和叠加现象。未经修改地应用于蛋白质语言模型时，相同的方法从仅序列表示中恢复了已确立的结构基序，如锌指间距、Kelch 重复和 P-loop 基序。三个 Gemma 字典中的 147k 个特征在一个四卡 GH200 节点上于 7 小时内完成标注和评估，流程中不使用任何 LLM。代码和标注可在以下地址获取：https://github.com/ansingh1214/feature-dissection。

### 2. [DuplexKV：理解和学习全双工语音模型中的KV缓存淘汰](http://arxiv.org/abs/2612.29415v1)
- **摘要**: 全双工口语对话模型同时进行倾听和说话，两位说话者的每个音频帧都会向缓存追加键值状态，因此其内存随会话经过的时间而增长，即使在静默期间也是如此，而不仅仅随交换的语音量增长。我们首先分析了这种缓存在两个全双工模型 MiniCPM-o 4.5 和 Raon-SpeechChat 上保存的内容。丢失一个 token 的代价不仅取决于其新近程度和累积注意力，还取决于其内容以及该 token 属于用户还是智能体。在预算约束下进行驱逐还可能导致模型接过话轮，但回复却丢失了内容，而这种失败很难被下一 token 损失所追踪，因为该损失是逐个 token 地对给定回复进行评分，而不是对模型在驱逐条件下生成的回复进行评分。我们提出 DuplexKV，一种轻量级 $L_0$-Gate，它在固定缓存预算下与骨干模型联合训练，采用 $L_0$ 正则化目标，并在推理时与注意力和新近程度相结合；同时提出判定驱逐调优（JET），它根据 LLM 评判器对模型所生成回复的判定来调优该门控。在 Full-Duplex-Bench 的用户打断任务上，即使在小预算下，采用 JET 的 DuplexKV 在两个骨干模型上都取得了优于先前驱逐策略的最高评判分数，几乎对每一次打断都作出响应，并且其优势随着对话变长而增大。

### 3. [问两次：用于忠实度评估的双向交叉编码器评分](http://arxiv.org/abs/2612.29410v1)
- **摘要**: 当前基于大语言模型（LLM）的问答系统会为其主张提供引用证据。然而，判断生成回答中的每个主张是否得到其所引用证据的充分支持，仍是一个持续研究中的问题。评估归因质量（即对源文本的忠实性）这一任务，超越了早期问答任务中用于相关性的传统词汇匹配思路；基于语义距离或词重叠的词汇模型的使用已经减少，转而采用基于自然语言推理（NLI）的模型和大型微调模型。较大的微调模型在当前专用基准（如AttributionBench）上往往表现最佳，尽管在分布外（OOD）数据上仍存在困难。然而，为什么人类对忠实性的判断应当比基于词汇蕴含的判断更好地与LLM评估器保持一致，这一点从未得到充分解释。我们通过引入双向性并将这一思想编纂为一种新的评估建模方法来解决当前蕴含模型的问题。我们表明，这种方法既轻量又可扩展，同时与最先进的基于LLM的方法具有竞争力，避免了标准NLI方法和词重叠方法的缺陷。我们进一步表明，我们的模型架构源于对词汇距离与忠实主张归因之间差距的更深入理解，揭示了归因质量评估背后的概念机制。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

