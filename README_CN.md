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
**更新日期: 2026-12-11**

### 1. [ATLAS：面向研究劳动力扩展的智能体ASR调优](http://arxiv.org/abs/2612.17287v1)
- **摘要**: 多语言自动语音识别（ASR）模型现已覆盖广泛的语言，但将其适配到特定的低资源语言仍需大量研究工作。这种工作难以规模化，因为对每种新语言的适配仍依赖于人工试错。我们通过引入\textit{面向研究人力规模化的智能体化ASR调优}（\textit{ATLAS}）来突破这一瓶颈，这是一个基于ESPnet3构建的开源智能体工作流，可自动化迭代实验。给定自然语言目标和初始配方，ATLAS执行实验并积累经验知识以指导后续决策。我们在两个互补的设置中评估ATLAS：七种语言上的低资源ASR任务，用于评估智能体自主适配系统的能力；以及LibriSpeech的100小时子集，作为分析计算和研究人力效率的受控设置。我们在ASR性能方面与Optuna（标准超参数优化框架）、零样本多语言ASR基线和专家人工调优进行比较。结果表明，自主智能体可以减少低资源ASR中的人工试错，在大多数语言上接近强非智能体性能，同时所需人力显著减少。

### 2. [多轮智能体轨迹修复的介入式部分重放](http://arxiv.org/abs/2612.17271v1)
- **摘要**: AI代理在现实世界应用中的日益普及与其在任务执行中非常有限的可 靠性形成对比，导致代理失败本质上依赖于上下文，且逐案修复费时费力。多轮交互中的失败往往发生在任务开始时难以预见的长时程上。为了理解和缓解这些失败，我们将多轮交互中的代理可靠性测量视为寿命测试，并通过代理-代理交互构建局部插入修复。受对话和程序中修复机制的启发，我们提出了一种离线重放方法，利用最佳N采样生成高质量的指令干预，从而诱导代理轨迹中的行为变化以实现修复。我们基于重放的方法将轨迹干预委托给一个单独的代理，从而消除了自我发起修复所需的认知能力。通过在代理轨迹中失败起始点附近使用单一的局部反馈，我们降低了推理成本，并在现有的长时程代理任务上展示了显著的性能提升，而无需任何模型能力增强，这通过成功率和轮次索引生存指标进行了量化。这些结果为设计言语化控制提供了见解，以塑造支撑许多现有AI代理操作的多代理交互。

### 3. [随时有效的LLM评估与成本感知的自适应生成深度](http://arxiv.org/abs/2612.17256v1)
- **摘要**: 评估大语言模型通常涉及对同一任务采样多个回复。由于同一任务生成的回复往往呈现聚集性，它们不应被视为独立的实验单元。更多生成可降低任务内不确定性，而更多任务则提供跨任务信息。我们研究了序贯配对模型比较中的这种广度—深度权衡，采用有界任务级aGRAPA e-process，并从已完成任务中可预测地选择生成深度。我们将经典的成本最优分配规则与局部e值增长联系起来，并在二次aGRAPA近似下推导出考虑效应量的深度。在各成本情景中，对六项经发现筛选的HumanEval比较取平均后，数据驱动策略与验证集最优固定深度相比，在拒绝概率上最多相差1.1个百分点，在受限决策成本下的预算上最多相差1.5个百分点。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

