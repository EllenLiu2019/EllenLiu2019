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
**更新日期: 2026-12-22**

### 1. [推断了多少？测量数据集和模型中基于词汇的推断距离](http://arxiv.org/abs/2612.33079v1)
- **摘要**: 尽管以往涉及文本对之间文本蕴含关系的大量工作主要关注识别其是否存在，或生成满足该关系的文本，但很少有人关注度量蕴含文本与被蕴含文本之间的语义差距。在本工作中，我们引入了推断距离，这是一种离散的、以词汇为基础的度量指标，用于量化假设相对于其前提所引入的新推断内容的数量。基于对词汇上新颖的“原子”信息单元的量化，我们的框架还包括一种信息性类型学，将推断分类为释义、常识推理和专业知识。我们进一步提出了一种基于大语言模型的流程，用于自动计算推断距离并对推断类型进行分类，并对照人类判断验证了其可靠性。通过在自然语言推理和抽象摘要基准上的评估，我们表明推断距离是一种强大的诊断工具，能够捕捉数据集的内在难度。此外，在蕴含任务中，随着推断距离的增大，模型会漏掉更多有效的蕴含关系。在文本生成设置中，模型表现出的抽象程度低于黄金参考。

### 2. [GenEAES：一个使用强化学习的生成式可解释作文评分框架](http://arxiv.org/abs/2612.33064v1)
- **摘要**: 自动作文评分（AES）系统通常只提供数值分数，而不解释评分依据或学生如何改进。尽管大语言模型（LLM）能够生成反馈，但提示大型模型成本高昂，而监督蒸馏主要教会较小模型模仿固定的示范。我们提出GenEAES，这是一个用于跨提示特征评分的强化学习框架，训练一个小型LLM联合生成反馈并预测特征分数。该模型首先通过教师生成的示范进行监督微调以热启动，然后使用DAPO进行优化，奖励包括精确评分和分级评分的准确性，以及通过特定评分标准和通用特征检查表评估的反馈质量。我们在阿拉伯语AES的“发展”和“机制”特征上评估该框架，在“发展”特征上达到最先进性能，在“机制”特征上具有竞争力，同时生成基于评分标准的反馈。

### 3. [AgentForgetBench：智能体记忆删除粒度的基准测试](http://arxiv.org/abs/2612.33038v1)
- **摘要**: 智能体的记忆会随着世界变化而过时，而测试框架中的每次删除都以对象（单条事实）、事件（单条消息）或关联（文件或分组）为粒度执行。当某一粒度将过时事实与有效事实捆绑在一起时，删除该粒度也会一并抹去有效记忆，然而现有基准很少将粒度与策略区分开来。我们提出 AgentForgetBench，涵盖三个自然数据流（Lichess、带模拟压缩的 Open Food Facts、Pokemon Showdown）、合成世界，以及三项已部署存储审计（Graphiti 混合、MemMachine 派生删除、Mem0 编辑）。该基准在不同粒度下保持策略提案不变，并在 GLM-5.3 Flash、Muse Spark 1.3 和 Qwen 3.5 9B 上区分目标移除与附带损失。我们发现：(1) 摘要压缩会导致检索损失，即使无损重写也无法修复；(2) 当 LLM 编辑包含多条事实的 Mem0 条目时，默认提示在三次更新后失效，而追加一条仅更新已变更事实的显式规则可提升干净更新率，同时保留未触及的事实；(3) 在合成世界的四种策略中，粒度对结果的影响大于策略选择，会翻转排名首位，且不存在普适的最优方案。智能体记忆系统需要可追溯的摘要和自适应的删除范围，而遗忘基准应声明删除粒度，并同时报告目标、有效同级项和附带损失。GitHub 仓库：https://github.com/QCLyu/agentforgetbench。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

