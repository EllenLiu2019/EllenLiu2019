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
**更新日期: 2026-12-30**

### 1. [重新思考大语言模型中的评估意识：我们究竟在测量什么？](http://arxiv.org/abs/2612.47083v1)
- **摘要**: 大型语言模型往往能识别出自己正在被评估，并欺骗性地“隐藏”自身能力，从而削弱人类监督。近期研究使用标准可解释性工具来监测和引导这种评估意识（EA）。然而，此类工具只有在EA基准能够捕捉到一种表征时才有用，而这种表征需与提示语体等输入混杂因素相解耦、集中以便于控制、在各基准间共享以泛化到陌生环境，并且被模型因果性地使用。我们针对语体对照进行了检验，这些对照模拟了基准的表面差异，但不含评估词汇。在两个推理模型系列上，这些对照在监测、几何结构以及部分引导方面与基准相当，且基准与这些对照的对齐程度高于基准彼此之间的对齐程度。因此，当前的EA基准可能测量的是其自身的对比，而非一种共享现象。

### 2. [应进行机械加工：面向工业治理文档的可靠生成式人工智能框架](http://arxiv.org/abs/2612.47078v1)
- **摘要**: 对利用生成式人工智能日益增长的兴趣，使大语言模型（LLM）成为当前众多信息获取与认知卸载任务解决方案的核心。尽管这些模型在满足许多此类需求方面似乎展现出先进能力，但LLM的局限性仍维持着相当程度的研究关注。这些缺陷的影响延伸至某些应用领域，在这些领域中，LLM生成预测的严格质量对于规避风险的决策至关重要。在这一问题空间内，我们提出了一个即插即用的框架，用于研究LLM在采用丰富多样的提示策略处理自支持问答时的性能，旨在降低高度敏感决策中与次优回答相关风险的暴露。我们针对专门为本工作构建的能源领域工业治理文档中的现实案例测试集开展了严谨的实验。我们验证了LLM倾向于充分迎合说服性陈述的趋势，其中谄媚现象表现为一把双刃剑。虽然它能够将领域特定的外部知识融入LLM以补充其强大的生成能力，但也允许对生成回答进行非期望的操纵，无论是恶意的还是无意的。此外，我们利用LLM自报告的置信度来衡量问题答案的正确性，并在推理过程中对其预测进行处理。

### 3. [双焦点：面向长上下文推测解码的近私有与远共享KV解耦起草](http://arxiv.org/abs/2612.47059v1)
- **摘要**: 投机解码通过将轻量级草稿模型与并行目标验证相配对来加速大语言模型推理。在长上下文场景中，高接受率依赖于远距离上下文，这造成了内存与上下文之间的权衡：O(1) 滑动窗口草稿模型会丢弃长程证据，而全历史草稿模型则需维护 O(L) 的键值（KV）缓存，从而挤占并发的 GPU 请求或需要主机卸载。为解决这一权衡，我们提出 BIFOCAL，它为邻近 token 保留 O(1) 的私有环形缓存，并利用一个目标层作为无参数选择器，直接从目标缓存读取远距离 KV。对于多头潜在注意力（MLA）目标，MLA BIFOCAL 草稿模型在近端和远端状态之间共享一种压缩布局。然而，MLA 草稿在大批量尺寸下可能增加计算受限开销，且未对齐的近远端 KV 混合仅适用于 MLA 目标：在分组查询注意力（GQA）目标上，将独立的私有 KV 与目标 KV 合并在同一个 softmax 中会饿死最后一层的远距离注意力。为支持 GQA 草稿，我们引入 BIFOCAL-ANCHOR，它通过在目标 KV 基上学习局部残差来对齐近端和远端子空间。在 128K token 下，两种设计均将私有草稿 KV 削减超过 99.6%，且无需主机卸载。在 LongCat-Flash-Lite 上，BIFOCAL 在五个长上下文检索与智能体基准测试中取得最高接受率，并且服务 96 个并发 64K-128K 请求的速度快于主机卸载的 HiDraft。在 Qwen3-4B/8B 上，BIFOCAL-ANCHOR 在八个基准测试中提供强劲的长上下文接受率，并实现更高的并发 128K 推理效率。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

