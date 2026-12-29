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
**更新日期: 2026-12-29**

### 1. [可行性先于最优性：面向端到端基于大语言模型的组合优化的可行性对齐策略优化](http://arxiv.org/abs/2612.43545v1)
- **摘要**: 在组合优化（CO）中，约束决定一个解是否有效，而目标函数则在有效解之间评估其质量。近期工作应用组相对策略优化（GRPO）对大型语言模型（LLM）进行微调，使其直接生成CO解。GRPO从每个采样组内归一化的奖励中推导优势值，而这些优势值在很大程度上决定了采样解在策略优化过程中是被强化还是被抑制。然而，将可行性与目标质量合并为单一奖励，并在可行样本与不可行样本上联合归一化，可能产生错位的更新：可行解可能获得负优势值，而不可行解可能获得正优势值。我们提出可行性对齐策略优化（FAPO），将可行样本与不可行样本分离为两个优势通道。FAPO为可行解分配正优势值，为不可行解分配负优势值，并由目标质量和约束违反严重程度分别控制其幅度。对于不含可行样本的组，FAPO进一步引入可行目标增强，将可解析的不可行输出修复为经评估器验证的可行目标，并根据其与源输出的结构重叠程度对其训练损失进行加权。使用70亿参数LLM在五个NP难CO问题上的实验表明，与匹配的GRPO基线相比，FAPO在所有问题上均提升了贪心解码的可行性，并在Best-of-8解码下于全部五个评估测试集上达到100\%的经验可行性，同时保持有竞争力的目标质量。代码见 https://github.com/yuzikang0/FAPO 。

### 2. [审计音频大语言模型语音情感解释中的韵律忠实性](http://arxiv.org/abs/2612.43503v1)
- **摘要**: 音频大语言模型（Audio-LLMs）越来越多地通过引用音调或音高等发声方式来解释其语音情感预测。然而，流畅的韵律理由并不能保证韵律驱动了预测。我们发现，在我们审计的模型中，听到情感表达、在其音高和能量被压平后作出响应以及报告这一情感表达是三件不同的事情。我们的匹配审计比较了纯文本输入、原始音频、保留韵律的重合成，以及音高和能量压平的重合成，并对重合成伪影和标签顺序进行了控制。第一，表面上的依赖取决于这些控制。在没有这些控制的情况下，在CREMA-D上测量的全部五个主审计模型似乎都依赖音高和能量。有了这些控制后，只有Kimi-Audio在IEMOCAP和CREMA-D上都显示出可靠效应。第二，识别语音中的情感并不意味着对其音高和能量作出响应。Qwen模型在RAVDESS上达到0.78-0.92的同文本准确率，却几乎不对压平作出响应。第三，解释与测得的敏感性在两个方向上出现分歧。在32-47%的话语上，Qwen模型引用了发声方式，而压平几乎不改变其答案；而Kimi-Audio对压平作出响应，却仅在其3%的解释中引用声音。Qwen2-Audio甚至为音高平坦的音频引用语调。在各模型（包括三个较新的模型）中，引用声音并不追踪压平的效果。这些发现涉及对音高和能量干预的敏感性，而非每一种韵律线索。解释是需要对照匹配干预加以验证的主张，而不是模型所使用线索的记录。

### 3. [转换亲和性：大语言模型与文本语料的统一几何概念](http://arxiv.org/abs/2612.43441v1)
- **摘要**: Transformer的下一词元预测会在嵌入空间中诱导出一个argmax划分，其中每个单元由使某个给定词汇词元具有最大logit的表示组成。我们首先论证这种表示是解释Transformer的一种有用方式。随后我们表明，该划分的几何结构受一个简单现象支配：两个单元之间接触区域的大小与这两个对应词元相继出现的概率高度相关。这产生了一种共同的几何表示，使我们能够计算两个大语言模型之间、两个语料库之间，或一个大语言模型与一个语料库之间的相关性。最后，我们开展了蒸馏检测实验，以确认我们称之为转移亲和性的相关性度量的有效性，并突出其潜在的未来应用。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

