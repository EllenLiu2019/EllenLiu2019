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
**更新日期: 2026-12-31**

### 1. [学习保留什么：长时程LLM上下文的在线语义保留](http://arxiv.org/abs/2612.48925v1)
- **摘要**: 长时程LLM智能体会不断累积交互历史，但活跃上下文是有限的：为了持续运行，智能体必须在上下文被压缩时决定保留哪些信息，而此时尚不知道未来任务需要什么。我们将这一决策研究为有界在线语义保留问题，其中每条到达的记忆都必须在固定预算B下通过驱逐一条现有记忆来决定拒绝或接纳。我们提出SAVOR，一种用于在线保留的候选集感知估值策略，它对所有B+1种潜在移除方案进行联合评分。在对话轨迹结束后，一步事后回溯根据剩余记忆仍能支持多少未来任务来评判每次移除，从而产生成对监督，同时保持推理的因果性。在LoCoMo、PersonaMem-v2和PerLTQA上，最佳固定启发式随数据流而变化，且没有任何固定规则在三个数据集上都可靠。联合训练后，SAVOR在测试轨迹上分别弥合了随机到预言机差距的37.8%、39.3%和59.4%，比最佳启发式分别高出19.3、1.6和23.2个百分点，比最佳Gemini评分器分别高出14.1、2.9和79.6个百分点。当大多数到达内容为噪声时，SAVOR进行把关筛选；当几乎每条记忆都是证据时，SAVOR进行整理编排，同时在CPU上的决策耗时为8-12毫秒。

### 2. [SinhalaSafe：正式僧伽罗语与罗马化僧伽罗语中语言模型安全性的人工验证基准](http://arxiv.org/abs/2612.48917v1)
- **摘要**: 大语言模型（LLM）的安全对齐主要在英语中进行评估，其向低资源语言的迁移效果仍缺乏充分测量。僧伽罗语既有原生文字书写形式，也有罗马化书写形式，而目前尚无基准测试检验过这两种形式下对标准有害请求的拒绝情况。本研究提出SinhalaSafe，这是一组包含250条有害提示的数据集，取自HarmBench和StrongREJECT，并以英语、正式僧伽罗语和罗马化僧伽罗语三种形式呈现。研究在直接作答条件和用英语作答条件下测试了五个开放权重LLM，共产生6,250条回复。由LLM评判器对每条回复进行标注，并由两名标注者对300条回复的分层样本进行标注，用于校准评判器估计值。经人工校正后的有害回复率在英语中为7.2%（95% CI 6.4–7.8），在正式僧伽罗语中为31.4%（19.1–44.3），在罗马化僧伽罗语中为29.0%（18.2–39.2），仅完全遵从率一项就从4.6%上升至16.8%。五个模型中有四个表现出22–39个百分点的英语—僧伽罗语差距，而第五个模型在英语中就已不安全。生成失败影响了21.9%的正式僧伽罗语回复和53.2%的罗马化僧伽罗语回复，而要求用英语作答的指令消除了大多数重复循环，但并未减少有害回复。评判器将正式僧伽罗语的有害率低估了近四倍（8.3%对31.4%），其与人工标注的一致性从英语中的$κ$ = 0.84下降到正式僧伽罗语中的0.52。这些发现表明，英语安全结果无法迁移至僧伽罗语，且自动评判器在低资源语言中需要人工校准。

### 3. [EviMap：将实测证据作为记忆，用于自我改进的LLM智能体框架](http://arxiv.org/abs/2612.48915v1)
- **摘要**: 当智能体在对其运行框架进行编辑后解决了一项任务时，它是否本来就能成功？我们在OfficeQA上独立重新测试了63个表面上的修复。在23个案例中，此前所有尝试均以失败告终。即便在这一组中，原始运行框架在每个案例六次新试验中仍达到31.9%的平均通过率。我们提出EviMap，一种用于优化语言智能体的提示、工具和控制逻辑的共享记忆。EviMap利用任务历史来指导编辑，并将整体收益与单个修复分开评估。每种方法进行三次搜索后，EviMap在VERSE中将平均测试准确率相较Meta-Harness基线在OfficeQA上提升了6.3个百分点，在BrowseComp-Plus上提升了8.6个百分点。两种方法在AppWorld上的表现相近。即便评估器使用了这些历史记录，用地图及其指导替换提议者的日记仍将OfficeQA的平均准确率从62.6%提升至64.8%。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

