---
## 2026-12-15

### 1. FedPDS: Dual-Path Personalized Federated Learning Under Dynamic Class-Proportion Shift
**Authors:** Junhao Xu, Zhengwei Ni, Zhengguo Sheng, Victor C. M. Leung
**Link:** https://arxiv.org/abs/2612.22223v1
**Summary:** The paper addresses the challenge of personalized federated learning when client participation is intermittent and class proportions shift dynamically, affecting predictions. The authors propose FedPDS, a method that utilizes shared semantic prototypes and local class-frequency guidance to improve classification performance despite these changes. Their experimental results demonstrate that FedPDS effectively enhances personalized accuracy across various datasets and scenarios of class-proportion drift.

### 2. Endless-Harness: Parallel Context Management and On-Demand Skill Routing for Long-Horizon Agents
**Authors:** Yan Wang, Guo Chen, Yijun Lu, Yichen Xiong, Ziyue Wang, Yifu Xu, Linfeng Zhang, Siheng Chen
**Link:** https://arxiv.org/abs/2612.22220v1
**Summary:** The paper addresses the challenge of managing information and skills efficiently in long-horizon tasks, where important observations may be overlooked after they are no longer in context. The authors introduce the Endless-Context-Manager, which uses a long-lived subagent to handle memory and flag reasoning errors while summarizing important findings. The combination of this Context Manager and a Skill Router leads to significant performance improvements, achieving mean relative gains of over 11% in various complex benchmarks compared to standard approaches.

### 3. When Can Patient Models Support Virtual Control Arms? A World Model and a Clinical Language Model on 72 Oncology Trials
**Authors:** Yunlong Wang, David Ka-Wai Yung, Jay Nanavati, Xinyan Li, Raja Shankar, Arpit Rajauria, Habib Latifizadeh, Qiuling Yang
**Link:** https://arxiv.org/abs/2612.22219v1
**Summary:** This paper addresses the challenge of estimating treatment effects in oncology trials when few control patients are available. The authors developed a patient world model that simulates patient outcomes and combines it with a few actual controls to improve accuracy. The key findings indicate that their approach provides more reliable estimates of treatment effects than traditional methods, achieving better hazard ratios and narrower confidence intervals, even without fine-tuning a large clinical language model for the task.

### 4. The Round Complexity of Exact Sampling with Interval Weights
**Authors:** Jinyuan Zhang
**Link:** https://arxiv.org/abs/2612.22215v1
**Summary:** The paper addresses the problem of efficiently sampling from a distribution defined by interval weights, where each weight must be sampled independently while minimizing the costs associated with querying distinct items. The authors developed an algorithm that optimally balances round complexity and caching strategies in a setting with limited sampling rounds, revealing that a shift in sampling schedules significantly enhances performance. Their findings indicate that using a randomly shifted schedule can achieve the best possible efficiency, particularly when compared to fixed sampling strategies, demonstrating considerable cost savings in practice.

### 5. Wasserstein Error Bounds for Gaussian Moment Closure in Finite Stochastic Neural Networks
**Authors:** Mohammed El-Amine Azz, Emilio Porcu, Antonello Maruotti, Marcos López de Prado
**Link:** https://arxiv.org/abs/2612.22212v1
**Summary:** The paper addresses the issue of accurately representing uncertainty in finite stochastic neural networks using Gaussian moment closure (GMC). The authors develop finite-network Wasserstein error bounds that improve the reliability of GMC by accounting for within-layer correlations and using a novel projection method to analyze errors. Key findings indicate that GMC significantly outperforms traditional methods in both computational efficiency and accuracy across various classification tasks, demonstrating its utility for better uncertainty propagation in neural networks.

### 6. STREAM: Sentiment-Enhanced Dynamic Policy Optimization for Multimodal Early Depression Detection in Social Media Streams
**Authors:** Yixin Sun, Bichen Wang, Yufei Hou, Weixiang Zhao, Yu Zhang, Yanyan Zhao
**Link:** https://arxiv.org/abs/2612.22203v1
**Summary:** The paper addresses the challenge of early detection of depression in users posting on social media by analyzing their videos over time. It introduces STREAM, a novel framework that combines advanced techniques such as cross-attention and reinforcement learning to create a dynamic decision-making process for issuing alerts about users' mental health. The key contribution is that STREAM significantly outperforms existing methods in achieving a better balance between detection accuracy and the timeliness of alerts, while also highlighting important early behavioral indicators of depression.

### 7. Kirchhoff-inspired Graph Neural Network for Building Energy Modeling
**Authors:** Leandro Von Krannichfeldt, Vinay Sharma, Ján Drgoňa, Kristina Orehounig, Olga Fink
**Link:** https://arxiv.org/abs/2612.22185v1
**Summary:** The paper addresses the challenge of accurately predicting indoor temperatures in multi-zone buildings to enhance energy efficiency by capturing complex thermal interactions. The authors introduce the Kirchhoff-inspired Graph Neural Network (KGNN), which models building components as a graph while learning heat exchange behaviors from data, thus maintaining essential structural relationships. Key results indicate that KGNN achieves accurate temperature predictions without compromising physical realism, suggesting that maintaining the building's topology and interaction types can significantly improve modeling while avoiding overly restrictive assumptions.

### 8. Preserving Data Sovereignty in Federated Chatbot Architectures Using Solid
**Authors:** Vanessa Frohn, Florian Hölken, André Pomp
**Link:** https://arxiv.org/abs/2612.22184v1
**Summary:** The paper addresses the challenge of maintaining data sovereignty in federated chatbot architectures that often rely on centralized data storage, which can conflict with organizational governance requirements. It introduces a decentralized chatbot infrastructure based on Solid, where each organizational unit retains control over its data through Solid Pods, while allowing the chatbot to retrieve resources based on user permissions. The prototype demonstrates that this approach effectively preserves data sovereignty and aligns with organizational access rights without requiring centralized data management.

### 9. Evaluation of Transformer Empowered Channel Prediction for 5G and Beyond Communication
**Authors:** Qiuheng Zhou, Sergiy Melnyk, Donglin Wang, Hans D. Schotten
**Link:** https://arxiv.org/abs/2612.22179v1
**Summary:** The paper addresses the challenge of accurately predicting rapidly changing communication channels in mobile networks, which is essential for improving performance, especially in UAV communications. It evaluates a channel prediction model based on Transformers against traditional methods like GRUs and Kalman filters. The results demonstrate that the Transformer model outperforms these conventional approaches, particularly in long-term predictions, thanks to its effective handling of sequential data and reduced error accumulation.

### 10. Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls
**Authors:** Xinhua Xiao
**Link:** https://arxiv.org/abs/2612.22175v1
**Summary:** The paper addresses the challenge of ensuring the execution integrity of AI coding agents by measuring how effectively security controls, called "guards," can mitigate unauthorized tool calls after changes are made. The authors developed the Agent Enforcement Integrity Framework (AEIF) and an observer tool called aeif_tracer to evaluate guard functionality across multiple ecosystems. Key results include the discovery of hook-time injection vulnerabilities in numerous scripts and an improvement in security outcomes when using unmodified guards, significantly reducing unauthorized tool interactions in live testing scenarios.
