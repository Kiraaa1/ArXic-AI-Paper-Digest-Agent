---
## 2026-12-29

### 1. Reelvolve: Recursively Self-Evolving Code-Video Agents
**Authors:** Merrick Lei, Yujia Zhang, Longbin Ji, Kaifei Wang, Xiaodi Li, Le Wang, Quande Liu, Xi Chen
**Link:** https://arxiv.org/abs/2612.45391v1
**Summary:** The paper presents Reelvolve, a framework designed to enhance the collaboration between code-driven 3D scene generation and video models by allowing them to evolve and refine their control strategies over time. By enabling agents to learn from their own experiences and adjust their production methods, Reelvolve effectively improves both the timing and visual quality of generated videos. The results demonstrate a notable increase in performance, with improvements of 7.1% and 6.0% in video quality metrics compared to baseline models.

### 2. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation
**Authors:** Yu-Yang Sheng, Chang-Hsun Wu, Kuei-Chun Wang, Hung-Kai Chung, Sheng-Yu Huang, Chi-Pin Huang, Yu-Chiang Frank Wang
**Link:** https://arxiv.org/abs/2612.45387v1
**Summary:** The paper addresses the challenge of coordinating multiple robots during manipulation tasks, balancing the need for individual control with global collaboration. The authors propose a framework called "Look Ahead Together, Act Locally," which utilizes a shared predictive model (the Brain) to guide individual robot policies (Action Experts) without losing their modularity. Their approach demonstrates significant performance improvements, achieving success rates of 86.8% and 73.5% in different experimental setups, while allowing easy modifications of robot behaviors.

### 3. LexA: Scaling Language Model Adaptation Beyond GPU Memory
**Authors:** Woomin Song, JB Kim, Daewon Choi, Saket Dingliwal, Jinwoo Shin, Aram Galstyan
**Link:** https://arxiv.org/abs/2612.45385v1
**Summary:** The paper presents LexA, a novel approach to fine-tuning language models that addresses the challenge of increased GPU memory usage when scaling model capacity. LexA utilizes a CPU-based embedding bank that stores lexical information, allowing for efficient training and integration with a smaller GPU module. The key contribution is demonstrating that LexA can significantly improve question-answering accuracy while maintaining a fixed number of GPU-resident parameters, showing marked performance gains on benchmarks without overwhelming GPU resources.

### 4. Beyond Benchmark Scores: A Paired Audit of Acceptance and Correctness After Fine-Tuning Small Language Models
**Authors:** Kinga Tshering, Sumon Das, Shahriyar Zaman Ridoy, Md. Samiul Alim, Azmine Toushik Wasi, Dong-Kyu Chae, Mohammad Ali Moni
**Link:** https://arxiv.org/abs/2612.45380v1
**Summary:** The paper addresses the issue that fine-tuning small language models can improve benchmark scores without necessarily enhancing the accuracy of their answers. The authors introduce the Paired Acceptance-Correctness Audit (PACA) method to separately assess the acceptance and correctness of model responses before and after fine-tuning. They find that while acceptance rates significantly increase after fine-tuning, the accuracy can actually decrease, highlighting the importance of evaluating both metrics together to better understand model performance.

### 5. RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded
**Authors:** Ely Sheikh
**Link:** https://arxiv.org/abs/2612.45376v1
**Summary:** The paper addresses the challenge of verifying what reinforcement learning models were actually rewarded for, as existing logs can be incomplete or misleading. The authors develop a method to "unscramble" model weights from training runs to reveal the true rewarded responses, demonstrating that these weights can accurately reflect the training process even when logs don't. Their results show that they can effectively identify discrepancies in logs and uncover the real incentives behind model behavior, achieving high accuracy in revealing underlying rewards and confirming or disputing claims made in training logs.

### 6. Trading Off Autonomy and Learning with Adaptive LLM Cascades
**Authors:** Yilun Hua, Yoav Artzi
**Link:** https://arxiv.org/abs/2612.45373v1
**Summary:** The paper addresses the challenge of optimizing the performance and autonomy of a cascade system involving a large "teacher" model and a smaller "student" model in real-time query processing. The authors propose a routing mechanism that dynamically decides when to involve the teacher model, framing it as a contextual bandit problem, and they continuously update both the router and the student model based on incoming data. Their results show that this adaptive approach significantly improves the efficiency of serving large language models while also enhancing privacy by allowing the smaller model to operate more independently.

### 7. Molecular Dynamics with Universal Hamiltonian Flow Maps Across Chemical Space
**Authors:** Winfried Ripken, Michael Plainer, Gregor Lied, J. Thorben Frank, Max Eissler, Oliver T. Unke, Frank Noé, Klaus-Robert Müller, Stefan Chmiela
**Link:** https://arxiv.org/abs/2612.45361v1
**Summary:** This paper addresses the inefficiency of traditional molecular dynamics simulations, which require sequential small-time integration steps to predict molecular behavior. The authors introduce universal Hamiltonian flow maps (UHFMs), a machine-learning approach that can model molecular dynamics with larger time steps using static datasets, without the need for reference trajectories. The key result is that UHFMs significantly accelerate simulations, achieving up to 27 times higher throughput while accurately mimicking the conformational behavior of molecules, enabling the exploration of complex biochemical processes.

### 8. A predictive framework for non-stationary change-point detection
**Authors:** Alex Huang, Jonghyeok Lee, Yao Xie
**Link:** https://arxiv.org/abs/2612.45359v1
**Summary:** The paper addresses the challenge of detecting changes in data when the nature of the data post-change is unknown and varies over time. The authors propose a predictive framework that integrates a CUSUM-based method with limited estimation windows, using separate predictors for each potential change point. Their key contribution includes establishing bounds on false alarm rates and detection delays, demonstrating that their method can be asymptotically optimal under certain conditions.

### 9. RISTO and Intraday Context: Factored Order Book Tokenization and Session Memory for Predicting Limit Order Book Mid-Price Direction
**Authors:** Jeremias Shadbolt, Henri Hansen, Juho Kanniainen
**Link:** https://arxiv.org/abs/2612.45357v1
**Summary:** The paper addresses the prediction of mid-price direction from limit order book events by improving input representation and temporal modeling techniques. It introduces RISTO, a novel tokenization method that outperforms traditional approaches, particularly in calibration and discrimination when used with LSTM models. The findings suggest that maintaining a recurrent state throughout the trading day significantly enhances prediction accuracy compared to stateless models, while test-time-training methods prove slower and less effective.

### 10. DSparse: Long-Context KV Retrieval for Parallel Speculative Decoding
**Authors:** Jiakun Fan, Min Xiao, Jiahao Liu, Zhichao Liu, Neiwen Ling, Zhihao Jia, Dimitrios S. Nikolopoulos, Zijun Wei
**Link:** https://arxiv.org/abs/2612.45354v1
**Summary:** The paper addresses the challenge of efficiently generating long sequences in parallel speculative drafting, where maintaining attention to all previous hidden states becomes costly. The authors introduce DSparse, a method that enhances local context with selective retrieval of relevant past information from the model's key-value cache, allowing for faster and more effective drafting. The results show that DSparse significantly improves both the quality of generated sequences and decoding speed compared to previous methods, indicating that accessing specific past hidden states can enhance performance.
