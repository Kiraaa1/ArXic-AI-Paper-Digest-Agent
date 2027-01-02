---
## 2027-01-02

### 1. Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot Coding Agents
**Authors:** Qingxiang Zhu, Junjie Lu, Chuheng Zhang, Yaowei Zheng, Chonghan Liu, Ge Zhang
**Link:** https://arxiv.org/abs/2612.51095v1
**Summary:** This study investigates how well robot coding agents, based on GPT models, can handle inaccurate spatial information during manipulation tasks. The researchers tested these agents under various simulated conditions with faulty visual inputs and found that they maintained strong performance, especially through strategies that involve making smaller, more frequent movements. The results highlight the robustness of these agents to sensor errors, suggesting that they effectively use visual feedback to adjust their actions.

### 2. Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across Contexts
**Authors:** Haozheng Du, Emily Lu, Hangfeng He
**Link:** https://arxiv.org/abs/2612.51092v1
**Summary:** The paper addresses the challenge of adapting AI agents to work effectively within different organizational contexts, where established procedures may need local modifications. The authors introduce a correction mechanism called the Scoped Error Repair Graph (SERG), which utilizes knowledge graphs to make context-specific adjustments without altering the agent's underlying model. SERG demonstrated significant improvements in task performance across various benchmarks, showcasing its ability to enhance compliance and generalization while facilitating continual learning.

### 3. Understanding the Principles and Techniques of Efficient LLM Inference
**Authors:** Zhenyu Wang, Shahriar Nirjon
**Link:** https://arxiv.org/abs/2612.51084v1
**Summary:** The paper investigates how to optimize the inference speed of large language models (LLMs) by analyzing the performance trade-offs between GPUs and CPUs. By establishing a "handoff threshold," the researchers identify the optimal conditions for switching between processors during the processing of prompts to minimize latency. Their analysis reveals that most model-device configurations benefit from this switching strategy, highlighting the influence of various inference techniques and design choices on overall performance.

### 4. When Does Scheduling Help? Rules, Fixed Periods and a Learning Agent for Delta-CRDT Synchronization on Battery-Constrained Replicas
**Authors:** Y. Santhosh Ashish, Ireddi Rakshitha, Yashwanth Devavarapu
**Link:** https://arxiv.org/abs/2612.51079v1
**Summary:** The paper addresses the challenge of synchronizing data among battery-powered devices that operate without a stable network by exploring different scheduling methods for sending updates in Delta-state CRDTs. The authors compare immediate synchronization, fixed periods, a rule-based controller, and a learning agent that adapts its sending period. Key results indicate that while fixed periods can efficiently minimize energy use, the learning agent improved performance in less frequent contact scenarios, suggesting that adaptive approaches should be evaluated against simpler methods.

### 5. PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer Environments
**Authors:** Zheng Jiang, Fang Niu, Deyao Hong, Yong Yan, Houde Qian, Bo Peng, Huan-ang Gao, Lifeng Sun
**Link:** https://arxiv.org/abs/2612.51073v1
**Summary:** The paper introduces PersonalOSWorld, a benchmark designed to evaluate AI agents as persistent personal assistants in realistic computing environments, moving beyond simplistic single-session tasks. It features 46 persistent scenarios with multi-session tasks across diverse applications and uses a user simulator that accounts for real-world complexities like user availability and social pressures. The findings reveal that even advanced models struggle significantly in executing tasks safely and effectively, highlighting challenges in developing reliable personal AI stewards.

### 6. Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory Access
**Authors:** Achira Lin, Chao Zhang
**Link:** https://arxiv.org/abs/2612.51072v1
**Summary:** The paper addresses the inefficiencies in long-term memory systems, which typically rely on a single retrieval mechanism, by proposing a modular framework called RED that separates memory access into three components: Retrieve, Expand, and Decide. This approach allows for independent design and evaluation of each component, leading to significant improvements in question-answering accuracy and a dramatic reduction in operational costs. Key results show that systems built using RED outperform existing models, particularly in multi-hop query scenarios, enhancing both efficiency and accuracy in memory retrieval tasks.

### 7. Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms
**Authors:** Lunjun Zhang, Jimmy Ba
**Link:** https://arxiv.org/abs/2612.51061v1
**Summary:** The paper addresses the challenge of evolving physics simulators that can learn from real-world data while maintaining interpretable, law-based mechanics. The authors propose a method where agent swarms minimize next-frame prediction error on robot videos, allowing the simulators to reconstruct 3D environments and improve their physics via source code modifications. The key outcome is that their evolved simulator outperforms existing methods, showcasing better performance in various tasks and paving the way for more scientifically verifiable models that can be effectively used in robotics.

### 8. ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks
**Authors:** Eyüpcan Çelik, Mehmet Kemal Güllü
**Link:** https://arxiv.org/abs/2612.51060v1
**Summary:** This paper addresses the vulnerabilities of Federated Learning (FL) systems to adversarial attacks by introducing a new defense mechanism called ARM-FAT, which leverages an adaptive vertex mixup strategy. By combining clean and robustness representation losses with an adaptive scaling factor, ARM-FAT enhances the training process against such attacks. The results indicate that ARM-FAT outperforms or remains competitive with existing defense methods across multiple datasets and configurations, highlighting its effectiveness and scalability in improving the security of FL systems.

### 9. Fighting Goodhart's Law: Measuring Generalization Surprise in AI
**Authors:** Lexin Zhou, Michel Liao, Ruiyu Wang, Kaiqu Liang, Boyi Wei, Zeyu Shen, Wenhao Chai, James Zhang, Luxi He, Hayoung Jung, Siji Chen, Bo Peng, Narutatsu Ri, Chenyue Li, Kylie Zhang, Zirui Cheng, Joie Zhang, Zhuofu Chen, Zhifei Li, Jiashi Yin, Ethan Kim, Chengyue Zhang, Kincaid MacDonald, Nimra Nadeem, Patty Liu, Naicheng He, Sunny Yu, Kei Yasoda, Kai Yamagami, Blossom Metevier, Chung Peng Lee, Dominik Stammbach, Thomas L. Griffiths, Peter Henderson
**Link:** https://arxiv.org/abs/2612.51058v1
**Summary:** The paper addresses the challenge of accurately evaluating AI systems' generalization abilities, which are often difficult to predict based on standard metrics. The authors introduce "generalization surprise," a new metric that predicts how surprised people would be by an AI's performance on unseen problems, using a model of human expectations. Key contributions include identifying poorly generalizing AI systems, creating a benchmark (SurpriseBench) that highlights critical failure patterns, and offering insights to improve AI evaluations to better align with human expectations.

### 10. Circular Topological Transforms: Geometric Chirality with Completeness
**Authors:** Jorge Luiz Franco, Mattie Ji, Indradyumna Roy, Vikas Garg
**Link:** https://arxiv.org/abs/2612.51048v1
**Summary:** The paper addresses the challenge of representing geometric structures (like point clouds and 3D shapes) in a way that differentiates between shapes and their mirror images while also being invariant to translation and rotation. The authors introduce a new methodology called Circular Topological Transforms (CIRCUiT) that enhances existing injective transforms, specifically persistent homology, to be both chirality-aware and $\operatorname{SE}(n)$-complete. The key result is that their approach, demonstrated through the Circ-PHT, successfully retrieves molecular structures with perfect chirality sensitivity without compromising performance or increasing graph complexity.
