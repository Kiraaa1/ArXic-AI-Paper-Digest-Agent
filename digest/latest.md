---
## 2026-12-14

### 1. Combinatorial grammar without lexical conservation in the Voynich codex
**Authors:** Per E. Kummervold
**Link:** https://arxiv.org/abs/2612.17262v1
**Summary:** The paper investigates the Voynich manuscript, an undeciphered text from the early 15th century that resembles natural language but defies translation. By analyzing a portion of the manuscript, the authors found that its writing system is structured into 11 functional sign classes and governed by specific visual rules, rather than encoding a coherent linguistic text. This suggests that the manuscript's complexity arises from deliberate visual formatting rather than linguistic meaning.

### 2. PipeTempo: Stagewise Accumulation for Asynchronous Pipeline-Parallel Training
**Authors:** Artavazd Maranjyan, Philip Zmushko, Dan Alistarh, Volkan Cevher
**Link:** https://arxiv.org/abs/2612.17260v1
**Summary:** The paper addresses the challenge of optimizing GPU resource utilization during language model pretraining, where synchronous training can limit the number of optimizer updates. The authors propose PipeTempo, an asynchronous training method that allows smaller batch sizes and more frequent updates by adjusting accumulation intervals based on pipeline stage delays, thereby minimizing stale gradients. The key result is that PipeTempo achieves lower validation loss compared to existing methods while maintaining high efficiency in concurrent batch processing.

### 3. Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth
**Authors:** Tatiana Bielakova
**Link:** https://arxiv.org/abs/2612.17256v1
**Summary:** The paper addresses the challenge of evaluating large language models (LLMs) by balancing the number of tasks versus the number of responses generated for each task, which affects the reliability of the evaluation. The authors propose a method that adaptively selects the depth of response generation based on prior task performance, using a cost-aware approach to optimize evaluation. Key findings indicate that their adaptive policy yields rejection probabilities and budget costs that closely match traditional fixed methods, demonstrating its effectiveness.

### 4. Axiom@mReDDIT2026: A Cost-Sensitive Learning Approach to Multilingual Regret Detection and Domain Identification
**Authors:** Md. Ajwad Hossain
**Link:** https://arxiv.org/abs/2612.17253v1
**Summary:** The paper presents a system for detecting regret and identifying domains in multilingual contexts for the mReDDIT task at HASOC 2026, using language-specific models like XLM-RoBERTa for English and MuRIL for Tulu. The authors implemented a cost-sensitive learning method to handle class imbalance in the dataset and combined post titles with body texts for better context. Their approach achieved notable success, placing 3rd in English and 7th in Tulu tracks, with a Regret Macro F1 score of 0.8335 and 0.5591, respectively.

### 5. Which SDE Does Bridge Matching Learn from Time Series?
**Authors:** Onno Pfohl, Hanna Großmann, Tim Jahn
**Link:** https://arxiv.org/abs/2612.17252v1
**Summary:** The paper addresses the challenge of training neural stochastic differential equations (SDEs) on irregular time series without simulating dynamics, focusing on how the choice of a noise hyperparameter impacts the learned SDE's accuracy. The authors propose a maximum likelihood approach to learn this noise from observed data, ensuring consistency in the generated paths and improving the model's performance. Their experiments show that this method is competitive with existing generative models, even when using untuned noise levels.

### 6. Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection
**Authors:** Rahul Pemmaraju, Anshul Voleti, Aaron D Milstein
**Link:** https://arxiv.org/abs/2612.17247v1
**Summary:** This paper addresses the challenge of efficient and interpretable arrhythmia detection for continuous monitoring using deep learning. The authors propose a novel spiking neural network architecture, called the hierarchically-gated recurrent spiking neural network (HG-RSNN), which selectively controls information flow and highlights important ECG waveform features for interpretation. The key findings indicate that HG-RSNN enhances detection accuracy compared to traditional spiking networks while consuming significantly less energy and memory, making it suitable for on-device applications.

### 7. FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning
**Authors:** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder
**Link:** https://arxiv.org/abs/2612.17241v1
**Summary:** The paper presents FM-Pochi-32B, a fully open 32-billion-parameter language model designed to explore how mathematical reasoning emerges in AI. The authors achieved this by combining supervised fine-tuning, multi-agent distillation, and a proof-search procedure, allowing the model to score high on International Mathematical Olympiad problems, securing a verified Silver medal equivalent. This work sets a new standard for transparency and reproducibility in evaluating AI's mathematical capabilities, as it publicly shares all related materials and processes.

### 8. Finite Characterizability of $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ Ontologies
**Authors:** Maurice Funk, Simon Hosemann, Carsten Lutz
**Link:** https://arxiv.org/abs/2612.17234v1
**Summary:** The paper investigates how to finitely characterize ontologies expressed in the description logics $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ through positive and negative examples. The authors demonstrate that while concepts in $\mathcal{E\mkern-2mu LI}$ can always be finitely characterized using pointed examples, $\mathcal{E\mkern-2mu L}$ allows for this with non-pointed examples in certain cases. They also introduce the concept of left-atomic ontologies, showing that finite characterizations can be achieved under specific restrictions, and provide bounds on the size of the examples needed.

### 9. Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents
**Authors:** Akshat Pandey, Aryan Jain, Sarwari Mallela, Mohith Kotiya
**Link:** https://arxiv.org/abs/2612.17231v1
**Summary:** The paper addresses the inefficiencies and unpredictability of using large language model (LLM) reviewers in tool-calling agents by proposing a new architecture that employs a lightweight planning and verification system. This system utilizes a small planner to generate typed intermediate representations, coupled with a decision-only verifier that assesses the plans using fixed thresholds, significantly reducing the need for costly and error-prone reviews. Key results show that this approach achieves comparable performance to larger reviewer systems with substantial reductions in both resource usage and potential harm, thereby offering a more efficient solution for automating language model tasks.

### 10. Weight Space Misfolding
**Authors:** Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan, Tamas Foldi
**Link:** https://arxiv.org/abs/2612.17230v1
**Summary:** The paper addresses the security risks associated with manipulating the weights of neural networks, a process that can lead to unintended and harmful behaviors, termed "weight space misfolding." By developing a threat model and examining case studies of weight space manipulation, the authors highlight the vulnerabilities created by this practice and propose potential defensive strategies. They conclude that while the manipulation of weights can target misalignment, it also presents significant risks due to the potential for disruptive changes and the challenges of ensuring functional reliability.
