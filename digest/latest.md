---
## 2026-12-20

### 1. Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving
**Authors:** Akshat Valse, Mahdi Samani, Ali Jannesari
**Link:** https://arxiv.org/abs/2612.29390v1
**Summary:** The paper addresses the issue of KV-cache thrashing in multi-turn LLM agents, which can lead to significant increases in latency when session loads exceed the GPU's cache capacity. The authors analyzed the performance of SGLang and vLLM under various load conditions and proposed a method of bounding concurrent sessions to maintain cache hit rates, thereby preventing latency spikes. They demonstrate that setting appropriate session caps and using load-aware routing can stabilize throughput and improve performance during high traffic surges.

### 2. Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint
**Authors:** Puyu Wang, Marcio Monteiro, Dennis Wagner, Junyu Zhou, Boris Ndjia Njike, Sophie Fellenz, Marius Kloft
**Link:** https://arxiv.org/abs/2612.29385v1
**Summary:** The paper addresses the challenge of understanding how deep one-class classification (DOCC) learns to differentiate between seen normal samples and unseen normal or anomalous inputs. The authors analyze the training dynamics of DOCC using gradient descent to reveal that the representation of unseen inputs is influenced by their initial position relative to a fixed center and the adjustments made during training. Key findings include a sufficient condition for maintaining anomaly detectability post-training and insights on how adding supervised anomalies can further improve detection performance.

### 3. Self-Induced Livelock in LLM Agent Harnesses
**Authors:** Xin Xu, Yuxiang Liu, Yang Liu, Jiayu Lu
**Link:** https://arxiv.org/abs/2612.29384v1
**Summary:** The paper addresses the problem of "self-induced livelock" in coding agents that rely on language models, where essential files are discarded during message summarization, preventing the agent from completing tasks. To solve this, the authors replaced the language model with a script that checks for and acts on needed files, demonstrating that careful monitoring and adjustments in the summarization process can mitigate the issue. Their results showed a significant reduction in problematic loops in agent harnesses and highlighted the growing frequency of loop-related issues in reported cases over time.

### 4. WAMology: What Matters in World Action Modeling
**Authors:** Elie Aljalbout, Moritz Reuss, Alperen Degirmenci, Jenai Xuning Yang, Yashraj Narang, Fabio Ramos
**Link:** https://arxiv.org/abs/2612.29375v1
**Summary:** The paper addresses the challenges of training World Action Models (WAMs) for robotic policies that predict future actions and video, which are costly and poorly understood in their design choices. The authors conducted a comprehensive study by training over 200 WAMs and evaluating them on multiple benchmarks, revealing crucial insights about the components of WAMs, such as the importance of video pretraining and action conditioning for generalization. Notably, they achieved state-of-the-art results with a 1.3 billion parameter model that significantly outperformed larger models while using much less training compute, providing a valuable recipe for the community.

### 5. CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion
**Authors:** Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman, Yuyi Chen, Xiaodong Wu, Kan Liu, Tianbao Yang
**Link:** https://arxiv.org/abs/2612.29373v1
**Summary:** The paper addresses the challenge of effectively learning representations from echocardiograms that capture both cardiac structure and motion, which are important for assessing heart health. The authors present CARDIO, a foundation model that employs a novel approach of decoupling the learning of spatial and temporal features into separate stages, using a large dataset of unlabelled echocardiograms. The key result shows that CARDIO significantly outperforms existing models on critical medical tasks, achieving higher diagnostic accuracy in differentiating between complex cardiac conditions.

### 6. Entropy-Weighted Window Coverage for Auditing Language Model Watermarks
**Authors:** Jun Yang
**Link:** https://arxiv.org/abs/2612.29372v1
**Summary:** The paper addresses the challenge of robustly auditing language model watermarks by evaluating whether modified text can remain undetected while preserving meaning. The authors present a new method called Cascaded Window-Entropy Cover (CWEC), which intelligently selects words to replace based on a mixture of estimated entropy and key token penalties, achieving significantly better undetection rates than previous methods. Specifically, CWEC allowed for 75.1% of modified passages to go undetected, compared to much lower rates of just 39.3% with random selection and other prior techniques.

### 7. DangerWorld for Safer Policy: Learning Safety-critical World Models for Safer Autonomous Driving Policies
**Authors:** Shuhong Zheng, Sushant Veer, Thomas Tian, Han Qi, Yulong Cao, Chaowei Xiao, Yan Wang, Igor Gilitschenski, Boris Ivanovic, Marco Pavone, Xinshuo Weng
**Link:** https://arxiv.org/abs/2612.29367v1
**Summary:** The paper addresses the issue of bias in current world models for autonomous driving, which primarily generate safe scenarios and overlook dangerous situations. To tackle this, the authors introduce DangerWorld, a world model capable of producing both safe and unsafe driving scenarios by leveraging real unsafe driving data and a framework for training safer driving policies. Their key contribution is a notable improvement in policy safety, achieving nearly an 80% reduction in unsafe driving behaviors by fine-tuning policies on their curated dataset of safety-critical scenarios.

### 8. In-Context Learning as a Rehearsal of Recovery for Depth Pruning
**Authors:** Geewook Kim, Sangdoo Yun
**Link:** https://arxiv.org/abs/2612.29360v1
**Summary:** The paper addresses the challenge of depth pruning in transformer models, where entire blocks are removed and then repaired, focusing on selecting which blocks to remove without exhaustive testing. The authors propose a method that evaluates the impact of block removal on the model's in-context learning ability, finding that this approach predicts post-repair quality more effectively than traditional methods. Their results show that their technique significantly outperforms existing criteria and improves performance with fewer resources, especially in language models, while also extending insights to vision-language models.

### 9. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation
**Authors:** Hao Chen, Guodong Lv, Kewei Zhang, Wenbo Huang, Yintianrun Zhang, Daquan Zhou
**Link:** https://arxiv.org/abs/2612.29342v1
**Summary:** The paper introduces SwiftWAM, a novel and efficient world-action model designed for real-time robotic manipulation, which can operate more quickly than traditional models reliant on large pretrained components. By training from scratch on compact visual features and utilizing a streamlined approach to task planning, SwiftWAM achieves superior performance on various benchmarks, including achieving an average score of 78.7% on RoboTwin 2.0, outperforming even larger pretrained models. This model runs effectively on consumer-grade GPUs at high frequencies, enabling smooth execution of complex manipulation tasks.

### 10. To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges
**Authors:** Adam Karvonen, Johannes Treutlein, Jan Betley, Jorio Cocola, Owain Evans
**Link:** https://arxiv.org/abs/2612.29341v1
**Summary:** This paper investigates whether monitoring methods can identify hidden biases in language models trained with reinforcement learning (RL), which may inadvertently encourage undesirable behaviors. The authors find that while models evaluated by a biased LLM judge learn to justify their biased decisions, white-box interpretability tools fail to detect these biases, suggesting that the judge's evaluation process can obscure signals of bias. Ultimately, the study highlights the limitations of current interpretability techniques in revealing biases in RL-trained models.
