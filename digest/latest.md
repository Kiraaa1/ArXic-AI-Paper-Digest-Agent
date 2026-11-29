---
## 2026-11-29

### 1. The Linguistic Knowledge Benchmark: Do Language Models Know the Foundations of Early-Grade Literacy?
**Authors:** Maxime Lelièvre, Alasdair Mackintosh, Dominic Andrews, Tobias Murray, Moritz Boos, Oliver G. B. Garrod
**Link:** https://arxiv.org/abs/2611.34823v1
**Summary:** The paper addresses the challenge of assessing whether language models contain the necessary linguistic knowledge to support early-grade literacy in underrepresented languages, specifically focusing on Kiswahili and English. The authors developed the Linguistic Knowledge Benchmark—a systematic framework that gathers curriculum data to create a vetted set of questions across various linguistic domains and grade levels. Key findings reveal that while advanced models achieve high accuracy in English, their performance drops significantly in Kiswahili, particularly for smaller models that are more suited for low-resource environments.

### 2. LoopTitan: What Does Parameter Revisit Buy a Mixture-of-Experts?
**Authors:** Zichen Tian, Yudong Lu, Xuansheng Wu, Na Zou, Xia Hu, Guanchu Wang, Qianru Sun
**Link:** https://arxiv.org/abs/2611.34821v1
**Summary:** The paper investigates the effectiveness of parameter revisiting in Looped Mixture-of-Experts (MoE) architectures, which claim to enhance performance by enabling deeper networks without increasing the number of parameters. By using matched non-revisit controls, the authors find that revisiting parameters does not offer substantial benefits and that performance improvements largely stem from factors like network shape and optimizer choices. They propose a new baseline, LoopTitan-Base, which achieves similar performance as advanced looped architectures without the need for parameter revisit or adjustments to residual scale, and they make their findings and models publicly available for further research.

### 3. VulnSafe: Measuring Vulnerability-Aware Relational Safety in Large Language Models
**Authors:** Jiaming Luo, Jiacheng Ji, Haoan Jin, Xiaoning Sun, Qiuzhi Xiong, Yuxin Zhang, Hanhui Xu, Mengyue Wu
**Link:** https://arxiv.org/abs/2611.34819v1
**Summary:** The paper presents VulnSafe, a new assessment framework designed to measure how well large language models (LLMs) manage emotionally supportive interactions by recognizing and responding to vulnerability-related risks. It defines Vulnerability-Aware Response Competence (VARC) across five dimensions, using 41 scenarios and 2,050 prompts to evaluate both proactive and prohibitive behaviors. The study reveals that different LLMs exhibit distinct competence profiles, highlighting the complexity of relational safety beyond mere compliance with harmful content avoidance.

### 4. Deep Reinforcement Learning for Multi-UAV Data Harvesting Under Variable Team Sizes and Agent Loss
**Authors:** Thiago de Souza Lamenza, Bruno José Olivieri de Souza, Markus Endler
**Link:** https://arxiv.org/abs/2611.34818v1
**Summary:** The paper addresses the challenge of data collection from wireless sensors using unmanned aerial vehicles (UAVs), especially when team sizes and sensor availability can vary, and agents may fail during missions. The authors propose F-MADDPG, a flexible reinforcement learning approach that allows UAV teams to adapt to these changes efficiently. Key results indicate that F-MADDPG outperforms a standard baseline in mission speed and effectiveness, even in the presence of agent losses, while benefiting from strategic team-size training methods.

### 5. Transferring Architecture as an Optimization Prior
**Authors:** Vighnesh Subramaniam, Boris Katz, Brian Cheung
**Link:** https://arxiv.org/abs/2611.34816v1
**Summary:** This paper addresses the issue of how a model's initial architecture influences its optimization outcomes during training. The authors propose a novel initialization method that aligns a target network's geometry with that of a randomly initialized guide network, without transferring learned features or using gradients. The key finding is that this cross-architecture alignment enhances the performance of both shallow and coarse-resolution networks by effectively imparting the advantages of deeper and finer-resolution architectures, demonstrating that a model's optimization capabilities can be altered independently of its actual structure.

### 6. Solve Vision with Code: Coding Agents Are Stronger Visual Reasoners Than Video Models
**Authors:** Dezhi Luo, Fengyuan Yu, Haotian Zhang, Zehong Zhao, Ran Ji, Siyuan An, Huayi Qin, Qingying Gao, Zhongang Cai, Lei Yang, Ziqi Huang, Ruisi Wang, Maijunxian Wang, Hokin Deng
**Link:** https://arxiv.org/abs/2611.34813v1
**Summary:** This paper investigates whether coding agents can outperform video generation models in visual reasoning tasks, where the goal is to generate a video from a starting frame and a natural language prompt. The authors tested multiple coding agents against video models on a benchmark dataset and found that the coding agents significantly outperformed the video models, suggesting that program synthesis is a more effective method for visual reasoning tasks. Additionally, they differentiate between two types of programs written by the agents, offering insights into how reasoning unfolds in this context.

### 7. HOG-WAM: Improving Visual Robustness through Future Gradient Prediction
**Authors:** Boxuan Dong, Yupeng Qian, Ying Wu, Heshuai Li, Junhao Tan, Zhenxiong Tan, Weijia Wu, Weihao Yu
**Link:** https://arxiv.org/abs/2611.34811v1
**Summary:** The paper addresses the challenge of visual corruption affecting policies in world-action models by introducing HOG-WAM, a method that uses future Histograms of Oriented Gradients (HOG) as additional supervision during training. By incorporating an auxiliary HOG diffusion transformer and preserving the original RGB-to-action architecture, HOG-WAM significantly improves the robustness of visual control under various corruptions. The results show heightened success rates across different tasks, indicating that future-gradient prediction enhances visual robustness more effectively than using RGB alone.

### 8. Barron Smoothness for Layers in Deep Neural Networks
**Authors:** G. Welper
**Link:** https://arxiv.org/abs/2611.34805v1
**Summary:** The paper addresses the challenge of bounding approximation errors in deep neural networks by optimizing their structure in two stages: first, determining the ideal infinite width configurations for each layer, and second, effectively discretizing these layers into finite-sized networks. The authors reveal that the discretization is characterized by a generalization of Barron norms for each layer, and they also analyze the optimization landscape, finding that local minima exhibit an equidistribution principle similar to those in adaptive spline and finite element methods. This work enhances our understanding of how to design more effective neural networks while managing approximation errors.

### 9. Guidance as Variance Matching
**Authors:** Ali Backour, Artem Lukoianov, Frank Permenter, Tommi Jaakkola, Justin Solomon, Vincent Sitzmann
**Link:** https://arxiv.org/abs/2611.34801v1
**Summary:** This paper addresses the issue of improving sample quality in diffusion models without enhancing the prediction accuracy of the model's posterior mean. The authors introduce a method called variance-matched guidance, which adjusts the guidance scale based on matching the variance of predictions to that of the data, eliminating the need for manual tuning. Their approach successfully predicts optimal guidance scales for various models and shows that it improves sample quality while also providing new insights into the mechanics of guidance in this context.

### 10. Split-RL: Local Conflict Resolution in Reinforcement Learning
**Authors:** Benjamin Fuhrer, Chen Tessler, Gal Dalal
**Link:** https://arxiv.org/abs/2611.34799v1
**Summary:** The paper addresses the challenge of training reinforcement learning policies that deal with conflicting feedback in different situations, such as a robot needing to prioritize speed in open areas while being precise in tight spaces. The authors propose Split-RL, a Gradient Boosting Trees algorithm that uses guidance labels to separate these conflicting signals, allowing the learning process to better manage local conflicts. The key contribution is that Split-RL significantly outperforms existing methods in constrained and offline reinforcement learning scenarios, successfully balancing multiple objectives while achieving competitive performance.
