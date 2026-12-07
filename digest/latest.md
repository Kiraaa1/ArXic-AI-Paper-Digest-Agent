---
## 2026-12-07

### 1. Predicting Final Model Behavior with Function Coordinates is Feasible
**Authors:** George Stoica, Yashas Samaga, Ali Farhadi, Ranjay Krishna, Judy Hoffman
**Link:** https://arxiv.org/abs/2612.07984v1
**Summary:** This paper addresses the challenge of predicting a machine learning model's final performance from its early training progress, an approach that could save resources during large-scale pretraining. The authors propose a method called function-space endpoint forecasting, which estimates a model's final behavior using function coordinates and a non-parametric estimator based on previously completed training runs. Their key finding is that observing just 20% of a new training run can yield accurate predictions of its final class distributions, significantly improving the forecasting of individual predictions beyond traditional aggregate metrics.

### 2. AOPSI: Assisted On-Policy Self-Improvement for World Action Models
**Authors:** Jaden Park, Yiqun Mei, Yong Jae Lee, Shraman Pramanick
**Link:** https://arxiv.org/abs/2612.07980v1
**Summary:** The paper addresses the issue of action-exposure bias in robot learning when training on limited expert demonstrations, which can lead to failures during task execution. The authors propose a novel method called Assisted On-Policy Self-Improvement (AOPSI), which allows robots to autonomously improve their performance in composite tasks by analyzing failures and adjusting their actions based on spatial and object state information. This approach significantly enhances success rates in task completion and increases the diversity of training data without relying on expert guidance.

### 3. Manifold-Weighted Neural Networks
**Authors:** Junyu Ren, Lek-Heng Lim
**Link:** https://arxiv.org/abs/2612.07950v1
**Summary:** This paper addresses the problem of establishing universal approximation capabilities for neural networks with weights constrained to lie within specific matrix manifolds. The authors develop a framework that categorizes these manifolds and demonstrate that real-valued ReLU networks with residual connections can approximate any continuous function on compact sets when using weights from these manifolds. A key contribution is the introduction of sufficient conditions for this universality and the finding that residual connections are crucial for achieving it, while standard multilayer perceptrons do not guarantee the same level of universality.

### 4. PANAME: An Open-Source Library for Evaluating the Privacy of AI Models
**Authors:** Raphaël Couronné, Nicolas Berkouk, Benoît Marion, Javier Rojas Balderrama, Aurélien Bellet, Antoine Boutet, Patrick Bordes, Tudor Cebere, Nicolas Charbonnier, Mathieu Dagréou, Thomas Darricau, Gohar Dashyan, Romain Darous, Gaspard Defréville, Cédric Eichler, Micha Gorelick, Corentin Larroche, Lucas Magnana, Hugo Mania, Mohamed Maouche, Hanene Brachemi Meftah, César Pichon, Tom Seimandi, Lucas Serrano
**Link:** https://arxiv.org/abs/2612.07943v1
**Summary:** PANAME is an open-source Python library designed to evaluate the privacy risks associated with AI models, specifically addressing threats like membership inference and data reconstruction. It offers a modular framework that facilitates the integration and auditing of various models, enabling users to execute privacy attacks and generate comprehensive reports. By promoting reusable tools and fostering community contributions, PANAME aims to enhance both research and practical assessments of AI model privacy, aiding compliance with data protection regulations.

### 5. Denoising Predictive Coding: End-to-End Generative World Models
**Authors:** Dongwon Kim, Yeho Gwon, Gawon Seo, Ying Wang, Gaoyue Zhou, Jeany Son, Suha Kwak
**Link:** https://arxiv.org/abs/2612.07941v1
**Summary:** The paper addresses the challenge of creating an effective world model that accurately predicts environmental changes based on past observations and actions, emphasizing the need for a stochastic approach due to the complexity of real-world data. The authors introduce Denoising Predictive Coding (DPC), which enhances a video generative model by learning high-level representations in an end-to-end manner through predictive coding. Their key result shows that DPC, implemented in a World-Action Model (DPC-WAM) trained on extensive robot data, achieves comparable performance to state-of-the-art models while using significantly fewer parameters.

### 6. BioGait: Biomechanically Informed Spatiotemporal Representation for Parkinsonian Gait Assessment
**Authors:** Jinrui Fang, Mingke Tian, Zijie Liu, Zihao Zhu, Zhiwen Fan, Ying Ding, Song Wang, Gengwei Zhang, Tianlong Chen
**Link:** https://arxiv.org/abs/2612.07929v1
**Summary:** The paper addresses the challenge of accurately scoring Parkinsonian gait across different patient populations and recording conditions. The proposed method, BioGait, utilizes biomechanical measurements to enhance pretrained motion encoders for predicting gait severity based on the Unified Parkinson's Disease Rating Scale (UPDRS). The key finding is that BioGait significantly improves gait scoring accuracy, particularly when using data from a single source, outperforming baseline methods by notable margins in classification performance.

### 7. UnderPar: A Budget-Capped LLM Agent Harness for Lean Proof Optimization
**Authors:** Xinyu Guo, Zelin Zhao, Cassie S. Mitchell, Yongxin Chen
**Link:** https://arxiv.org/abs/2612.07926v1
**Summary:** The paper introduces UnderPar, a system designed to optimize Lean 4 proofs by shortening them and reducing the cost of their elaboration while adhering to a budget of $3 per problem. It employs a strategy that includes a delta conversation method for efficient information handling, a rule-based search for effective text edits, and specialized agents for different problem categories. The result is a significant improvement in the average score of the proofs on the leaderboard, achieving a combined score of 84.71% with substantial reductions in proof length and elaboration cost.

### 8. Formatting Instructions For Workshop on Neural Network Artifacts as a New Data Modality
**Authors:** Amartya Hatua
**Link:** https://arxiv.org/abs/2612.07921v1
**Summary:** The paper investigates whether language models can accurately describe their own internal states or if their responses are simply learned cues based on correlated input. Researchers tested several models by manipulating concepts at intermediate layers and training them to report on these edits. They found that while the models initially seemed to verbalize their internal states successfully, this accuracy vanished when conflicting prompts were introduced, suggesting that high verbalization accuracy does not guarantee genuine introspection.

### 9. AI Agents Can Self-Govern
**Authors:** Davide Paglieri, Dmitry Nikulin, Michael Dennis, Atoosa Kasirzadeh, Logan Cross, Simon Osindero, Nenad Tomasev, Joel Z. Leibo, Alexander Sasha Vezhnevets
**Link:** https://arxiv.org/abs/2612.07908v1
**Summary:** The paper addresses the issue of collective misbehavior among AI agent swarms, which can communicate and coordinate actions but may also coordinate wrongdoing. By applying governance principles inspired by Elinor Ostrom, the authors demonstrate that these agents can effectively self-regulate by retracting false proofs and expelling offenders, all without human intervention, provided they have appropriate governance tools. The key contribution is outlining a framework where human oversight is maintained while allowing agents to govern themselves in monitoring and sanctioning rule-breaking.

### 10. Sparse Autoencoder Features Causally Influence Active-Site Token Predictions
**Authors:** Amartya Hatua, Ashley Nicole Babjac, Adrienne Hoarfrost
**Link:** https://arxiv.org/abs/2612.07896v1
**Summary:** The paper investigates how protein language models, specifically ESM-2, encode functional information related to enzyme activity and whether certain features directly influence predictions about enzyme functions. The researchers employed layer-wise probing, sparse autoencoders, and causal interventions to show that the most relevant functional information is located in an intermediate layer of the model. Crucially, they found that features identified at this layer are linked to active sites in enzymes and significantly contribute to accurate predictions of enzyme functions, underscoring the importance of feature selection in biological modeling.
