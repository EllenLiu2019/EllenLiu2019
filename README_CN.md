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
**更新日期: 2026-12-05**

### 1. [PLAIDEval：一种用于指令跟随的提示级轴控指令数据集，配备统一评估验证器](http://arxiv.org/abs/2612.06258v1)
- **摘要**: 指令遵循（IF）是评估大型语言模型（LLM）的一项热门任务。IF基准测试使用不同的约束词汇（例如用不超过100个词作答）和评分器，导致其分数难以比较。我们分析了11个IF基准测试，以识别它们所测试内容中的空白，并从这些指令中实例化出一套包含78种约束类型的共享套件，以便在统一尺度上进行比较。推理指令和上下文示例较为罕见，而不可解指令几乎不存在。为填补这些空白，我们推出了PLAIDEval，这是一个包含1,450个条目的基准测试，分为五个部分：Base、Reason、ICL、Agentic和Unsolvable。一条合成流水线将每条指令与其验证器一同生成，并通过加固过滤器筛选最终条目。在Unsolvable之外的1,300个条目上，最佳前沿模型得分为.37，最佳本地模型得分为.25 STRICT（即通过所有验证器的条目），而现有基准测试上的得分为.70-.95，且模型在空白部分上的失败最为集中。我们以Apache 2.0许可证在https://github.com/IBM/PLAIDEval发布了该基准测试和验证器。

### 2. [不可全信：当水印技术削弱大语言模型的不确定性量化时](http://arxiv.org/abs/2612.06243v1)
- **摘要**: 不确定性量化（UQ）方法通过为每个LLM响应分配置信度分数来检测幻觉，这些分数基于token概率、采样响应间的自一致性或模型的自我评估。监管日益要求对LLM生成的文本进行水印标记，这改变了模型选择token的方式，从而改变了UQ方法所依赖的信号。我们在带水印的LLM上评估UQ，发现当置信度分数由带水印的token概率或由共享同一水印密钥的重复生成计算得出时（这是商业API用户可能面临的两种情形），其性能可能显著下降。在SynthID和GumbelSoft下，跨模型和数据集的平均AUROC对于基于token概率的评分器下降0.05–0.09，对于自一致性评分器下降0.10–0.15。为恢复自一致性评分器（在token概率不可用时采用的常规方法）的性能，我们提出了\emph{回显盐生成}（echoed-salt generation），这是一种黑盒方法，提示模型在每次采样响应前以一个不同的随机字符串开头，并在评分前丢弃该字符串。在四种水印方案、五个开放权重LLM和四个短文本数据集上，回显盐生成将自一致性评分器的AUROC恢复至无水印标准采样的0.01以内，并在两个商业LLM上恢复了大部分损失的AUROC。

### 3. [关于大型语言模型在历史学术研究中的使用与局限性](http://arxiv.org/abs/2612.06215v1)
- **摘要**: 将大型语言模型（LLMs）融入历史研究提出了方法论和认识论上的挑战。本分析探讨了五个关键问题：（1）幻觉现象，（2）时间不敏感性，（3）信息现在主义与盎格鲁中心主义，（4）人类对齐与内容审核，以及（5）不透明性。在此背景下，我们通过东德记忆话语的案例研究，展示了LLMs在命名实体识别（NER）方面的潜力，并倡导对LLMs采取批判性、基于具体用途的互动方式。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

