---
## 2026-11-30

### 1. MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses
**Authors:** Sohee Yang, Selcuk Gun, Nora Kassner, Rafael Mosquera-Gómez, Minsuk Chang, Yennie Jun, Yuan Shangguan, Julie Liu, Idan Heimlich Shtacher, Michele Bevilacqua, Yang Song, Abhijit Rao, Sun Jae Lee, Eric Zhu, Chenmei Li, Palak Jain, Abhirut Gupta, Jifan Zhu, Shashi Narayan, Stephan Lee, Prateek Kolhar, Anirudha Rayasam, Xiaowei Li, Kurt Bollacker, Peter Mattson, Mor Geva, Max Bartolo, Sebastian Riedel
**Link:** https://arxiv.org/abs/2611.37957v1
**Summary:** The paper presents MultiVerse, a new benchmark designed to evaluate how well AI agents can handle complex tasks that involve using multiple services and tools, particularly when user requests are incomplete or require clarification. This benchmark simulates 35 real-world services and allows for multi-turn interactions, helping researchers assess models' abilities to follow instructions and seek necessary information. The key finding reveals that while no single harness consistently outperforms the others, the strongest model achieved a success rate of only 70%, highlighting significant challenges agents face in effectively communicating with users and fulfilling requests.

### 2. Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments
**Authors:** Anqi Li, Yijia Weng, Yang You, Yining Hong, Leonidas Guibas
**Link:** https://arxiv.org/abs/2611.37955v1
**Summary:** The paper addresses the challenge of task planning for robots in uncertain household environments, where factors like unknown object locations and unpredictable housemate behavior complicate decision-making. The authors propose BeliefAct, an LLM-based planning framework that uses flexible, belief-driven representations of unknowns and updates them based on new observations. Their key contribution is demonstrating that BeliefAct outperforms existing methods in terms of success rate, efficiency, and adaptability in dynamic tasks, as validated through a new benchmark called DUET-Bench.

### 3. Local Matters: Calibration Requirements in Online Conformal Forecasting
**Authors:** Manush Sanchela, Pritam Anand
**Link:** https://arxiv.org/abs/2611.37953v1
**Summary:** The paper addresses the challenge of ensuring that probabilistic forecasting models provide accurate predictions in real-time decision-making, particularly under sudden changes in data distribution. The authors introduce a method called Locally Adaptive Conformal Inference (LACI), which improves local calibration by adjusting the model based on recent performance data. They demonstrate that LACI outperforms existing approaches, like Adaptive Conformal Inference, leading to better prediction accuracy and reduced operational costs in energy forecasting applications.

### 4. Native Position Reindexing for Sparse Attention
**Authors:** Lei Zhu, Zexuan Qiu, Zhiwei Li, Zhongwei Wan, Tong Che, Huayang Li, Tian Liang, Hao Gu, Zhijiang Guo, Irwin King, Leo Liang
**Link:** https://arxiv.org/abs/2611.37952v1
**Summary:** The paper addresses the limitations of existing positional encodings in sparse attention mechanisms, which are designed for dense contexts and struggle to effectively represent long-range interactions. The authors propose a novel method called ReIndexing RoPE (RiRoPE), which reindexes positions based on the specific tokens selected by each query during training, allowing the model to adapt to these positions. Their approach significantly improves performance on long-context tasks, with RiRoPE showing notable gains over traditional sparse attention methods, particularly in long inputs.

### 5. CogACT2: Pretraining Simple Vision-Language-Action Models for Strong and Generalizable Robotic Manipulation
**Authors:** Yaobo Liang, Lin Luo, Chengtang Yao, Zhenhua Liu, Xi Chen, Sicheng Xu, Xingyuming Liu, Qingwen Yang, Huizhi Liang, Lingyu Kong, Zili Lin, Huanshuo Dong, Zhiyan Zhang, Qixiu Li, ZhiYuan Feng, Yuchen Lin, Yizhong Zhang, Hao Chen, Lijun Sun, Chenren Xu, Ziqing GU, Xin Jin, Baining Guo, Jiaolong Yang
**Link:** https://arxiv.org/abs/2611.37948v1
**Summary:** The paper presents CogACT2, a simple vision-language-action model designed to enhance robotic manipulation with just 2.4 billion parameters. By effectively curating robot demonstrations and introducing a method called ImageAct to translate images into motion targets, the model achieves superior performance on various simulation benchmarks and real-world tasks. Importantly, the study highlights that even straightforward VLA architectures can deliver strong manipulation capabilities through careful supervision and pretraining.

### 6. Agnostic Online Learning with Reliable Abstention
**Authors:** Omar Montasser
**Link:** https://arxiv.org/abs/2611.37947v1
**Summary:** The paper addresses the challenge of online learning in scenarios where some instances may be adversarial, allowing the learner to abstain from making predictions on these instances without penalty. The authors propose a novel algorithm that operates in an agnostic setting—accepting arbitrary labels—ensuring low rates of both misclassifications and abstentions even when facing both oblivious and adaptive adversaries. Key contributions include new learning guarantees for various function classes, including linear classifiers and certain neural networks, without requiring knowledge of the underlying data distribution.

### 7. PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090
**Authors:** Stephen Chung, Wenyu Du
**Link:** https://arxiv.org/abs/2611.37942v1
**Summary:** PocketRL addresses the high costs and memory requirements associated with training large language models using reinforcement learning with verifiable rewards. The authors developed a memory-efficient training framework that employs advanced techniques, including efficient gradient projections and a novel weight representation, allowing a 7B model to be trained in under 8 hours for just $4.71 on a single RTX 5090. This approach significantly reduces memory usage by 84% and training costs compared to existing methods, making it easier to train large models with limited resources.

### 8. COMPASS: Bridging Agentic Reasoning and Dexterous Policies via Compiled Task Fields
**Authors:** Xiaoshen Han, Jiahang Cao, Xinghang Li, Tao Kong, Hang Lai, Weinan Zhang
**Link:** https://arxiv.org/abs/2611.37941v1
**Summary:** The paper introduces COMPASS, a method that combines reasoning and dexterous control for robotic manipulation tasks. By creating a compiled potential field that guides a standard visuomotor policy, COMPASS allows robots to effectively interpret vague instructions and perform precise actions simultaneously. The approach significantly increased the success rate of real-world bimanual manipulation tasks from 6.7% to 76.7%, demonstrating the effective synergy between reasoning and motor skills.

### 9. What Can a Time Series of Loss, Weight Norm, or Neuron Activation Reveal About a Neural Network?
**Authors:** Nickolay Karlov, Alexey Kravatskiy
**Link:** https://arxiv.org/abs/2611.37938v1
**Summary:** The paper investigates whether time series data from aspects of neural networks, like loss or weight norms, can provide insights into their internal changes during training. The authors introduce a method to estimate the local intrinsic dimension of these time series using the MacKay-Ghahramani estimator, finding that certain patterns—like low intrinsic dimensions—correlate with specific network behaviors, such as periodic learning in a recurrent network. Key findings include that a higher intrinsic dimension of the gradient norm late in training is associated with better classifier performance, indicating this method can be useful for encoder selection in representation learning tasks.

### 10. Bench the Weights: Can AI Agents Debug Neural Networks?
**Authors:** Robin Faro, Antonio Lopardo, Andrea Miele, Aurelien Lucchi, Ilija Bogunovic
**Link:** https://arxiv.org/abs/2611.37936v1
**Summary:** The paper introduces "Bench the Weights," a benchmark designed to evaluate AI agents’ ability to debug neural networks by directly manipulating their weights. Using a set of pretrained networks with targeted bugs injected, the study demonstrates the performance of various AI agents, with GPT-6.2 Astra achieving an average recovery of 80% on performance loss across the problems. The results indicate that while agents can often locate issues, they sometimes reverse beneficial adjustments, suggesting that further improvements in debugging strategies are needed.
