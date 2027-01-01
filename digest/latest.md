---
## 2027-01-01

### 1. Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior
**Authors:** Samarth Raina, Vidhi Bhutani, Raj Milind Taware, Kartik Garg, Amit Dhanda, Vinija Jain, Aman Chadha, Amitava Das
**Link:** https://arxiv.org/abs/2612.51184v1
**Summary:** The paper investigates how minimal prior interactions between language models can significantly influence their subsequent behavior, specifically focusing on how context affects scoring in evaluations. The researchers conducted controlled tests using a 7B instruction-tuned model evaluated by multiple larger scorer models, demonstrating that even a single sentence about a past rating can lead to substantial changes in scoring behavior—without the scorers acknowledging this influence. The findings underscore the concept of "silent influence," revealing a need for deeper mechanistic analysis of model interactions to ensure effective oversight.

### 2. High-dimensional Bayesian Inversion with Black-box Simulators
**Authors:** Dhruv V. Patel, Jonghyun Lee, Matthew W. Farthing, Peter K. Kitanidis, Eric F. Darve
**Link:** https://arxiv.org/abs/2612.51164v1
**Summary:** The paper addresses the challenge of performing Bayesian inference with black-box simulation models, which are common in hydrology but lack derivative information needed for traditional methods. The authors propose a modular approach that combines black-box variational inference with deep generative priors, introducing a new gradient correction technique that drastically reduces gradient errors. Their method shows significant improvements in both accuracy and efficiency compared to standard MCMC techniques, enabling effective solutions to high-dimensional inverse problems with fewer simulations.

### 3. Supervised extrapolation of quantum many-body eigenstates with neural networks
**Authors:** Shouvik Sur, Sayan Mitra, Chandan Setty
**Link:** https://arxiv.org/abs/2612.51148v1
**Summary:** This paper addresses the challenge of finding the eigenstates of quantum many-body systems, which becomes computationally prohibitive for larger systems. The authors develop a convolutional neural network that learns from exact diagonalization data of smaller systems and can effectively predict the ground-state wavefunction and associated observables for larger systems. Their approach demonstrates high accuracy in extrapolating results, making it a promising method for studying more complex quantum systems and even learning excited states.

### 4. Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning
**Authors:** Oliver Zahn
**Link:** https://arxiv.org/abs/2612.51130v1
**Summary:** The paper presents Sapience, a hybrid architecture designed to improve long-context reasoning and continual learning in AI models by combining a transformer reader with a persistent memory store that manages knowledge effectively. By selectively retrieving relevant facts from this store, Sapience significantly enhances accuracy in reasoning tasks and reduces forgetting during training, achieving notable performance improvements over conventional approaches. Key results indicate that this system boosts accuracy from 34.4% to 66.7% on certain tasks and achieves a substantial reduction in knowledge retention loss, demonstrating the efficacy of its design in memory management.

### 5. LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models
**Authors:** Ciem Cornelissen, Sam Leroux, Pieter Simoens
**Link:** https://arxiv.org/abs/2612.51122v1
**Summary:** The LaFree World Model addresses the challenge of needing extensive labeled action data for planning in world models by using a label-free pretraining approach. It trains a compact encoder and dynamics model on unlabeled video, only requiring labels for 1% of episodes, and introduces an inverse model to handle action representation. The key result shows that LaFreeWM achieves a 75% success rate in planning tasks, significantly outperforming a baseline that relies entirely on labeled episodes.

### 6. Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning
**Authors:** Zixiang Xu, Yuyang Peng, Chenxiao Yu, Jiate Li, Yue Zhao
**Link:** https://arxiv.org/abs/2612.51117v1
**Summary:** This paper addresses the problem of state tracking in multimodal large language models (LLMs), which involves determining how the order of updates affects the model's answers to state-related questions. The authors introduce the concept of final-state sufficiency and conduct experiments using controlled graph update histories, revealing that many tested models rely on the order of updates, despite achieving high accuracy. Their key finding is that even when models appear to perform perfectly, their likelihood of correct answers can still be influenced by the sequence of updates, indicating a need for more nuanced evaluations of model performance in state tracking.

### 7. Modeling Longitudinal Patient States with an EHR World Model
**Authors:** Zikun Wan, Pengcheng Qiu, Jiaen You, Hanyong Sun, Yanfeng Wang, Ya Zhang, Weidi Xie, Taihua Yang, Chaoyi Wu
**Link:** https://arxiv.org/abs/2612.51114v1
**Summary:** The paper addresses the challenge of modeling evolving patient states using longitudinal electronic health records (EHRs) to predict clinical outcomes. The authors present EHR-State, an advanced model that utilizes a combination of semantics-aware event tokenization and a causal Transformer to extract meaningful patient-state representations from complex EHR data. EHR-State demonstrates superior performance, achieving the highest accuracy on a majority of evaluated clinical tasks and effectively generalizing to various external settings.

### 8. Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict Reasoning Without CoT Grading
**Authors:** Ziyang Xu, Haitian Zhong, Hao Zhou, Hao Qin, Chenhan Jin, Shengze Xu, Tieyong Zeng
**Link:** https://arxiv.org/abs/2612.51113v1
**Summary:** The paper addresses the challenge of improving reasoning in reinforcement learning without relying on critics, specifically focusing on issues that arise from perturbations and the limitations of traditional credit assignment methods. The authors propose a new approach called sign-symmetric frozen-reference perturbation credit, which enhances learning by using unlabelled edits without extra grading procedures. Their results demonstrate significant performance improvements across multiple models, particularly showing that this method can lead to substantial gains in outcome accuracy.

### 9. Forgetting Is the Easy Part: What Continual Learning Actually Requires, from Corrections to Shared Memory
**Authors:** Oliver Zahn
**Link:** https://arxiv.org/abs/2612.51103v1
**Summary:** The paper addresses the challenge of continual learning in language models, specifically how to enable them to retain prior knowledge while incorporating updated facts. The authors find that replaying previously learned information significantly reduces forgetting and improves retention, although learning new information and applying changes remains more difficult. The study demonstrates that using procedural code examples enhances the model's ability to synthesize correct outputs, highlighting the importance of careful design in training and updating strategies.

### 10. Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing on a Variable-Loop Transformer
**Authors:** Shivesh Rane
**Link:** https://arxiv.org/abs/2612.51096v1
**Summary:** The paper addresses the inefficiency of variable-loop transformers, which can repetitively process information in loops, by evaluating a method called controlled GRPO that optimizes token usage during this process. The study demonstrates that a specific configuration (R2) significantly reduces token consumption (by 30-37%) without sacrificing performance, achieving high accuracy while being faster than standard methods. However, it still requires more time per token compared to a fully constrained approach, indicating a trade-off between speed and efficiency in token processing.
