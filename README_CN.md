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
**更新日期: 2026-12-28**

### 1. [RSIBench：AI智能体能否改进自身的测试框架？](http://arxiv.org/abs/2612.41450v1)
- **摘要**: 递归自我改进（RSI）建立在一个简单的循环之上：AI系统改进自身，每个更新版本重复这一过程。随着智能体框架日益塑造语言模型使用上下文、工具和反馈的方式，演化这些框架为实现这一循环提供了一条可行的近期路径。但当今的智能体能否改进自身的框架？这些增益能否泛化到未见过的任务？哪些框架改动有帮助？为回答这些问题，我们推出了RSIBench，一个测试智能体能否改进自身框架的基准。在每一轮中，智能体利用任务轨迹来修订其开源Pi框架，而模型权重保持不变。如果框架修订提升了训练任务上的性能，它就会替换当前框架。随后，智能体使用修订后的框架来求解任务并提出下一次修订。与大多数先前工作不同，我们在留出任务上评估最终框架。我们在Terminal、Environment Learning、Software Engineering和Science四个领域的100个任务上评估了七个模型。我们将RSI提升定义为最终框架的留出分数减去初始框架的留出分数。Claude Opus 5在所有留出任务上实现了+8.33个百分点（pp）的RSI提升。然而，对于GPT-5.5，总体增益很小（+0.55 pp）且不均衡：它在Science训练任务上有所提升，但在留出任务上损失了8.33 pp，并且跨领域迁移因源-目标对而异，这凸显了在留出任务上评估RSI的重要性。总体而言，RSIBench为迈向RSI的具体一步提供了实证测试平台：模型能否在继承的循环下修订自身框架，并将这些增益泛化到未见过的任务。代码和数据可在项目页面获取：https://rsigym.org/

### 2. [循环权重空间编程：用于长算法推理的LLM编写Transformer](http://arxiv.org/abs/2612.41432v1)
- **摘要**: 大型语言模型（LLM）在解释算法方面远胜于其自身以文本形式执行算法的能力。相反，我们让LLM将算法的单个步骤写入一个块的权重中，然后由循环Transformer根据输入需要重复该块任意多次。我们将这种方法称为循环权重空间编程。在Maze-Hard上，一个拥有2万个权重的写入式Transformer能解决100%的测试迷宫，而在相同架构上进行梯度下降则解决率为0%。即使采用宽度扩大16倍的变体，并用比最强训练基线更多的计算量进行训练，其解决率仍为0%。由于循环重复的是单个确定性步骤，写入的权重能够远远泛化到超出其检验规模的尺寸，最高可达100,000×100,000的迷宫。同样的方法还适用于另外八个基准测试，写入式Transformer在每个基准上仅需1至37美元的token费用即可达到100%的解决率。我们希望这项工作能鼓励将写入式Transformer用作测试优化和可解释性方法的已知解。代码和权重可在https://github.com/mbzuai-oryx/LoopedWSP获取。

### 3. [审计决策模型中作为评判者的大语言模型偏见](http://arxiv.org/abs/2612.41429v1)
- **摘要**: 近期决策模型，即System One模型，是经过训练以进行判断的LLM，它们直接返回每个选项的概率。系统在概率越过阈值时采取行动，因此改变概率的线索会改变结果。生成式LLM评判者会因答案的位置、多数意见、权威性或自我创作而偏向某个答案；决策模型正是从这些LLM（即其骨干模型）训练而来。它们是否携带这些偏见，训练又如何改变它们？我们审计了20个决策模型的七种偏见，将19个开放权重模型与其骨干模型进行比较。对于其中六种偏见，我们在一个细节改变前后读取选项的概率；对于骨干偏好，模型对其骨干模型和一个无关模型的盲配对进行评判。测试、请求和判断以DECIBEL形式提供。总体而言，决策模型偏好第一个开放式答案、遵循权威陈述，并偏好其骨干模型的答案；在金融问题上，权威支持错误选项会使准确率从79%降至53%。训练缩小了每种线索的影响，其中开放式答案顺序和权威性保留的份额最大；骨干模型越偏好自己的答案，其决策模型也越偏好。来自同一骨干模型的模型差异很大，因此在其概率驱动决策之前，每个模型都需要单独审计，尤其是针对答案顺序和权威性。

<!-- DAILY_ARXIV_SUMMARY_END -->

## 🌐 保持联系

<div align="center">
  <p><i>期待与您探讨 AI 基础设施的未来！</i></p>
</div>

