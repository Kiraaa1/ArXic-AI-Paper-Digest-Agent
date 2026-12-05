---
## 2026-12-05

### 1. What Extra Euler Steps Reveal About Residual Networks: Feature Dynamics in Weight-Tied and Untied Stages
**Authors:** Jaume Ivars Grimalt
**Link:** https://arxiv.org/abs/2612.06303v1
**Summary:** The paper investigates how trained residual networks function as integrators of ordinary differential equations (ODEs) by analyzing the feature dynamics in both weight-tied and untied states during inference. The authors introduce a method to incrementally refine the output of each residual block without retraining, revealing that a network stage behaves like a sequence of individual ODEs rather than a single smooth flow. Key findings include that refining the integration resolution has minimal impact on accuracy, while changes in the integration horizon significantly decrease performance, underscoring the importance of block-level feature propagation.

### 2. Self-Reinforcing Creativity in Diffusion Generative Models
**Authors:** Maya Vishnevsky, Shelly Golan, Guy Ohayon, Daniel Cohen-Or, Or Patashnik
**Link:** https://arxiv.org/abs/2612.06302v1
**Summary:** The paper addresses the limited creative capacity of diffusion generative models, which often produce outputs that don't extend beyond their training data. The authors propose a fine-tuning method that encourages the model to generate novel images by rewarding it for perceptual distance from its original outputs while maintaining its overall quality. Their approach demonstrates that existing reinforcement-learning techniques can enhance the model's creativity by leveraging its own novelty signals, resulting in outputs that are significantly more diverse while preserving coherent structures.

### 3. DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator
**Authors:** Jinbin Bai, Yuanzhi Zhu, Zheng Lu, Aosong Feng, Zijian Zhou, Jason Li, Ming-Hsuan Yang
**Link:** https://arxiv.org/abs/2612.06298v1
**Summary:** The paper addresses the challenge of generating high-quality videos quickly using discrete diffusion models, which typically require multiple refinement steps. The authors introduce DDMD-V, a one-step distillation framework that utilizes intermediate states and adversarial regularization to efficiently generate coherent videos in a single pass. Their model, distilled from a larger teacher model, achieves comparable video quality while significantly increasing generation speed to over 50 frames per second on a single GPU.

### 4. RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos
**Authors:** Mingfei Chen, Amrita Mazumdar, Elie Aljalbout, Alperen Degirmenci, Shengze Wang, Claudia D'Arpino, Christian Jacobsen, Yashraj Narang, Eli Shlizerman, Shalini De Mello, Koki Nagano
**Link:** https://arxiv.org/abs/2612.06297v1
**Summary:** The paper presents RoboLINE, a framework enabling robots to navigate safely and interact with people in dynamic environments by learning from human videos. It addresses challenges like simulating complex multi-person interactions and the differences between human and robot movements. The key result is that RoboLINE demonstrates superior performance in collision-free navigation and timely interaction with speakers while processing video data efficiently on a single GPU.

### 5. Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning
**Authors:** Saman Motamed, Minghao Chen, Luc Van Gool, Iro Laina
**Link:** https://arxiv.org/abs/2612.06293v1
**Summary:** The paper investigates how video language models (VLMs) can effectively reason about object interactions in videos, focusing on the importance of surrounding visual information (referred to as "background tokens") along with object tokens. The authors develop a method called HaloTok, which prunes unnecessary visual tokens while retaining those around significant objects, resulting in models that maintain performance without needing the full set of tokens. Their findings show that this approach can achieve comparable performance to models using all tokens, while requiring fewer tokens and improving training efficiency.

### 6. SuGA: Surgical Gradient Alignment for Multi-Task Robot Learning
**Authors:** Aditya Dutt, Rong Xue, Benjamin J Kolligs, Junjie Ye, Yuliang Guo
**Link:** https://arxiv.org/abs/2612.06289v1
**Summary:** The paper addresses the challenge of effectively training multi-task robotic models for contact-rich manipulation, which often leads to interference between tasks. The authors propose a framework called SuGA (Surgical Gradient Alignment) that optimizes task training by intelligently managing task probabilities and gradients during the learning process. The key contribution is that SuGA significantly improves the performance of these models—closing the gap with specialist models and enhancing success rates on physical robots—without adding extra parameters.

### 7. FireAnt: Efficient on-device agentic phone control
**Authors:** Amir Jalalirad, Tribhuvanesh Orekondy, Aleix Torres-Camps, Alex Batlle Casellas, Aleksandr Ermolov, Arnau Padres Masdemont, Motasem Alfarra, Dharmesh Tailor, Corrado Rainone, Davide Belli, Suparna S Nair, Christos Louizos, Jordi Ros-Giralt, Ork de Rooij, Arash Behboodi, Bence Major
**Link:** https://arxiv.org/abs/2612.06285v1
**Summary:** The paper presents FireAnt, an innovative framework for efficiently controlling smartphones using agents that focus on structured API interactions instead of resource-intensive GUI manipulation. By mocking target applications as lightweight servers and employing a Portable Action Layer to bridge the training and real environments, FireAnt achieves greater efficiency and success rates compared to traditional methods. The key contribution is demonstrating that this end-to-end design leads to superior performance in real-world use cases without retraining the policy.

### 8. A dynamical systems theory of reward-modulated learning in linear recurrent networks
**Authors:** Dimitra Maoutsa
**Link:** https://arxiv.org/abs/2612.06281v1
**Summary:** The paper addresses how recurrent connections in neural networks impact learning when rewards are infrequent. By analyzing linear recurrent networks through a linearised REINFORCE algorithm, the authors show that the timing of responses between teacher and student networks influences learning effectiveness, either facilitating or hindering the ability to escape reward plateaus. Their findings reveal that the interaction between network structure and sparse rewards can significantly affect learning dynamics and efficiency.

### 9. Not Every Token Deserves Softmax
**Authors:** Aviv Bick, Arshia Afzal, Roger Waleffe, Aakash Lahoti, Mostofa Patwary, Mohammad Shoeybi, Bryan Catanzaro, Eric P. Xing, Albert Gu
**Link:** https://arxiv.org/abs/2612.06276v1
**Summary:** The paper addresses the challenge of efficiently managing memory in attention mechanisms, particularly for long-context sequences, by introducing Attention Routing Kernels (Ark). This architecture dynamically selects the appropriate attention kernel for each token, balancing between softmax and linear methods to optimize memory usage. The key result shows that Ark achieves competitive performance with existing Transformer models while dramatically reducing memory consumption, leading to significantly faster decoding speeds for long contexts.

### 10. Language to Co-Design (L2D): Towards Self Evolving Robots
**Authors:** Kehlani Fay, Michael Tolley, Sha Yi, Xiaolong Wang
**Link:** https://arxiv.org/abs/2612.06259v1
**Summary:** The paper presents Language to Co-Design (L2D), a framework aimed at simplifying robot design by allowing users to specify desired functionalities through language prompts rather than requiring expert knowledge in mechanics and control. L2D combines linguistic input with physics-based simulations to generate optimized designs and controllers for various types of robots, facilitating a process that directly leads to manufacturing. The key contribution is the demonstration of L2D across 15 tasks involving different robot types, including two implementations on real hardware, showcasing its effectiveness in rapid design modifications.
