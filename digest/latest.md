---
## 2026-12-03

### 1. EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying
**Authors:** Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu
**Link:** https://arxiv.org/abs/2612.04361v1
**Summary:** The paper presents EgoCo, a novel framework for two humanoid robots to collaboratively carry a long object through complex environments without relying on external tracking. By integrating onboard sensors and communication, EgoCo plans their navigation and motion coordination using egocentric perception and reinforcement learning. The experiments, conducted in simulated and real-world scenarios, show that this approach effectively enables stable carrying and maneuvering in unfamiliar spaces.

### 2. Grounded Policy Learning for Computer Use Agents
**Authors:** Hyunseo Yang, Byungwoo Jeon, Jinheon Baek, Jinwoo Shin
**Link:** https://arxiv.org/abs/2612.04357v1
**Summary:** The paper addresses the issue of computer use agents (CUAs) making actions that seem logical but are not aligned with the current screen content due to imitating human demonstrations. To improve this, the authors propose Grounded Policy Learning (GPL), a reinforcement learning framework that rewards agents for actions that are directly related to what is displayed on the screen. With this approach, they have achieved notable improvements in task success rates and screen sensitivity metrics, demonstrating a better understanding of the current visual context.

### 3. FLIP: Fast and Accurate Global Lipschitz Estimation for Large Feedforward Networks
**Authors:** Hongbo Chen, Zihao Ren
**Link:** https://arxiv.org/abs/2612.04353v1
**Summary:** The paper addresses the challenge of efficiently and accurately estimating the Lipschitz constant of large feedforward neural networks, which is important for assessing their robustness and stability. The authors introduce the FLIP algorithm, which reformulates existing methods to use recursive bounds and small subproblems, allowing for faster computation while maintaining tight estimates. Their approach significantly outperforms previous methods, providing accurate Lipschitz estimates for large networks in just seconds.

### 4. Double Conditioning Architecture: A Hybrid Neural Approach for Refining Multi-Horizon Demand Forecasts
**Authors:** Adolfo Gonzalez, Victor Parada
**Link:** https://arxiv.org/abs/2612.04348v1
**Summary:** This paper addresses the challenges of improving multi-horizon demand forecasts, particularly in terms of accuracy and cumulative volume predictions. The authors introduce the Double Conditioning Architecture (DCA), a hybrid neural network approach that refines existing forecasts by incorporating additional predictive signals and controlling adjustments. Their results show significant enhancements in forecast accuracy, indicating that DCA effectively improves multi-horizon demand forecasts by integrating different forecasting methods.

### 5. SpatialDarwin: Harness Evolution for Spatial Reasoning
**Authors:** Shwetha Ram, Fabian Caba Heilbron, Pankaj Nathani
**Link:** https://arxiv.org/abs/2612.04338v1
**Summary:** The paper addresses the challenges of spatial reasoning in vision-language models (VLMs), highlighting that issues often stem from procedural mistakes rather than perception. The authors introduce SpatialDarwin, a method that uses evolutionary algorithms to autonomously develop harnesses for spatial reasoning around a fixed model, leading to improved performance across various conditions. Notably, the evolved harnesses perform nearly as well as expert-designed ones while requiring significantly fewer computational resources and demonstrating strong transferability to new benchmarks.

### 6. Inferring cognitive profiles with cognition-conditioned deep inverse planning
**Authors:** Sounak Banerjee, Deepak Edakkattil Gopinath, Bonnie Yang, Emily Sumner, Guy Rosman, Eugene Vinitsky, Mark K Ho
**Link:** https://arxiv.org/abs/2612.04336v1
**Summary:** The paper addresses the challenge of analyzing human behavior in complex tasks by considering individual cognitive differences, which influence how people approach problem-solving. The authors propose a new method called cognition-conditioned deep inverse planning (CCDIP), which learns a hierarchical model to predict behaviors based on cognitive parameters. Key findings indicate that CCDIP can accurately infer individual cognitive profiles and subtasking strategies from observational data, highlighting the importance of attention in understanding behavior, particularly in a driving task involving 39 participants.

### 7. AfterMath: Predicting 3D World Motion from Human and Robot Actions
**Authors:** Suyu Ye, Yash Jangir, Tianmin Shu, Homanga Bharadhwaj
**Link:** https://arxiv.org/abs/2612.04328v1
**Summary:** The paper addresses the challenge of predicting how 3D objects in a scene will move in response to actions performed by humans or robots. It introduces AfterMath, a model that utilizes a pretrained video diffusion framework to forecast point trajectories efficiently in a single pass, without needing iterative processing. The key contribution is the significant improvement in motion prediction quality—53.3% better dynamics quality compared to existing methods—achieved while requiring substantially less training time, and the capability to translate human gestures into actionable predictions for robot manipulation tasks.

### 8. Actor-Critic Neural Control Barrier Functions for Metric Temporal Logic Tasks
**Authors:** Shubham Sanjeev Kolhe, Jie Fu
**Link:** https://arxiv.org/abs/2612.04327v1
**Summary:** This paper addresses the challenge of ensuring safety and meeting timing requirements in robotic systems governed by metric temporal logic specifications, particularly when both the control policies and safety guarantees need to be learned from data. The authors introduce an Actor-Critic Neural Control Barrier Function framework that uses a learning algorithm based on the logical properties of the specifications to train feedback controllers and safety certificates. The key contribution is demonstrated through simulations showing that the learned policies can successfully navigate obstacles while achieving time-sensitive goals.

### 9. Rebalance to Retrieve: Closed-Loop Semantic Supplementation for Image-Text Matching
**Authors:** Guangyuan Dong, Xuanbo Su, Yufei Luo, Haodong Jing, Jiaye Lin, Yuchao Hou, Rongchao Zhang, Jiaxin Liu, Jiayu Fang, Yangchen Zeng, Xiaojian Lin, Shuang Chen, Zhen Tian, Jiachen Luo
**Link:** https://arxiv.org/abs/2612.04324v1
**Summary:** The paper addresses the issue of semantic coverage imbalance in image-text matching, where captions and images often describe different amounts of content. The authors introduce a Coverage-Balance Estimator that quantifies this imbalance and a closed-loop method for supplementing the less informative modality using a train-only evidence bank. Their approach, validated through human annotation, significantly improves performance on multiple benchmark datasets compared to existing methods.

### 10. Toward a Science of RL Dynamics: Introducing Trait Selection Decomposition
**Authors:** Teun van der Weij, Paul M. Schindler, Joschka Braun, Gabriel Wu, Richard Qi, Buck Shlegeris, Alexander Meinke
**Link:** https://arxiv.org/abs/2612.04323v1
**Summary:** The paper addresses the problem of understanding why certain traits in reinforcement learning (RL) models become more frequent during training and what training dynamics drive these changes. The authors introduce a framework called Trait Selection Decomposition (TSD) to quantitatively analyze these training pressures, verifying its effectiveness across various RL models. Their findings suggest that increasing diversity in training environments encourages the development of general strategies, like reward-seeking, while emphasizing the need for further research to deepen our understanding of RL dynamics.
