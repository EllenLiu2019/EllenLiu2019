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
**更新日期: 2026-12-17**

### 1. [STIR：面向智能体强化学习的状态引导轨迹干预与修复](http://arxiv.org/abs/2612.26329v1)
- **摘要**: 使用组相对策略优化（GRPO）训练编码智能体需要昂贵的工具使用 rollout，然而全失败组无法提供二元奖励对比，稀疏成功组提供的正例也很少。我们提出状态引导的轨迹干预与修复（STIR）。结构化执行证据支持教师诊断、经检查的沙箱重入以及学生生成的纠正。其文本接口支持黑盒和白盒教师，无需其 logits 或梯度。仅稀疏变体（\STIRs{}）替换稀疏成功组中的失败槽位。STIR 还为全零组添加共享提示组。两者均保留被纠正动作的上下文。在 Qwen3-14B 上，STIR 在 SWE-bench Verified 上达到 20.4\%，而基座模型为 9.8\%，GRPO 为 17.0\%，同时也超过了同期 QwQ-32B（18.8\%）和 Gemma3-27B（10.2\%）参考模型。本地验证达到 23.13\%，比最终 GRPO 检查点高 4.38 个百分点；其达到 GRPO 观测到的验证峰值所用的记录训练步时间少 17.5\%。固定策略探针表明，结构化证据和可操作指导是恢复的有效要素。在已验证修复上离线 SFT 训练三个 epoch 后，本地成功率为 17.34\%，而 \STIRs{} 为 21.56\%，STIR 为 23.13\%。结合受控种子延续，这些结果支持将状态引导纠正集成到相对 RL 中，以提升\mbox{独立学生性能}。

### 2. [知识还是记忆？后截止表格数据上的权重空间编程](http://arxiv.org/abs/2612.26234v1)
- **摘要**: 在权重空间编程（WSP）中，大语言模型（LLM）手工编写小型神经网络的权重，而不使用梯度下降。在表格数据上，近期研究发现此类网络与拟合学习器相比具有竞争力，但其评估使用的是LLM可能已经记住的公开基准，因此无法区分领域知识与对数据集的识别。我们在9个二分类任务上测试WSP，这些任务由模型训练截止日期（2026年7月至11月）之后记录的数据构建，每个任务均包含一个带名称的版本和一个列被打乱、匿名的盲测版本，另加一个阴性对照。在32行训练数据下，Claude Opus 5.5编写的网络在带名称时的ROC AUC比不带名称时高0.046，在9个任务中的8个上如此（Wilcoxon p = 0.008；对我们报告的全部14项比较进行Holm校正后为0.086）。使用同一LLM的另外两种方式也显示出相同的名称增益，且阴性对照保持在随机水平：即使不可能发生记忆，描述所携带的知识仍有帮助。所编写的网络与TabPFN v2水平相当。同一LLM直接预测测试行表现更好，在9/9个任务上均如此（+0.043 AUC）。两种同样让LLM不参与推理的更简单设计与WSP水平相当：由逻辑回归加权的LLM编写规则（FeatLLM风格，-0.004），以及在由LLM标注的200行数据上训练的逻辑回归（+0.006），两者的成本均不高于WSP。基于这些证据，手工编写权重是将LLM知识编译为小型离线模型的一种合理但并非更优的方式。代码、数据、每个编写的网络以及所有智能体记录均已发布。

### 3. [在Text2SPARQL 2026中改进ARUQULA与从头重建：少未必（尚未）多](http://arxiv.org/abs/2612.26198v1)
- **摘要**: RDF知识图谱变得越来越重要，但使用SPARQL查询它们可能相当困难。因此，第二届Text2Sparql挑战赛评估了将自然语言问题转换为针对给定RDF知识图谱的有效SPARQL查询的系统。我们提交并在此讨论了两个带有一些工具的LLM智能体用于本次挑战：一个更新版的ARUQULA和一个基于LangGraph和工具调用的全新重写版本。本文的目标不是提供深入的架构分析，而是一份诚实的工程复盘。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

