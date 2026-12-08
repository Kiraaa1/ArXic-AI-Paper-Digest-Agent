---
## 2026-12-08

### 1. EVATalk: Accurate and Diverse Speech-driven 3D Facial Animation Synthesis with Empirical Variational Autoencoders
**Authors:** Ananta R. Bhattarai, Helge Rhodin, Vladislav Golyanik, Kaede Shiohara
**Link:** https://arxiv.org/abs/2612.11716v1
**Summary:** The paper introduces EVATalk, a method for generating 3D facial animations from speech that effectively addresses the challenge of one-to-many mappings in facial expressions. By using an Empirical Variational Autoencoder to sample motion latents based on audio input, EVATalk achieves a significant reduction in lip syncing errors while enhancing the diversity of facial expressions and head poses. The results demonstrate a 20% improvement in lip accuracy compared to existing methods, along with notably increased expression and head-pose variation, making it a promising approach for real-time applications.

### 2. PointSplatV2: Query-Based Feed-Forward 4D Gaussian Reconstruction
**Authors:** Yujie Guo, Lingteng Qiu, Yihui Yang, Yudong Jin, Rui Peng, Zilong Dong, Xiaowei Zhou
**Link:** https://arxiv.org/abs/2612.11717v1
**Summary:** PointSplatV2 addresses the challenge of dynamically reconstructing 4D Gaussian representations for real-time applications by integrating multi-view and temporal data into a unified framework. It employs a query-based feed-forward method that leverages a latent field and cross-attention to consolidate features, allowing for stable rendering while avoiding inconsistencies and redundancies. The method demonstrates improved quality and compactness over existing feed-forward approaches, particularly in low-latency scenarios.

### 3. Action Decision Models for Computer Use
**Authors:** Zixian Ma, Piotr Teterwak, David An, Jiayuan Yan, Qijia He, Xunmei Liu, Arijit Ray, Shaoxuan Li, Linxin Song, Bryan A. Plummer, Kate Saenko, Zihan Wang, Jason Ren, Ranjay Krishna
**Link:** https://arxiv.org/abs/2612.11711v1
**Summary:** The paper addresses the challenge of effectively choosing actions during computer use tasks, which can lead to better performance outcomes. The authors introduce Action Decision Models (ADMs) that leverage a teacher-student framework where a teacher uses future action insights to guide a student's learning based solely on past interactions. Key results show that decisions made using ADMs improve task success rates by over 5% to 10% across various benchmarks and that a more compact model can achieve similar effectiveness with significantly fewer computational resources.

### 4. How Should We Scale Visual Generation at Test Time? Depth, Breadth, and Hybrid Strategies
**Authors:** Shantanu Jaiswal, Mihir Prabhudesai, Nikash Bhardwaj, Zheyang Qin, Amir Zadeh, Chuan Li, Katerina Fragkiadaki, Deepak Pathak
**Link:** https://arxiv.org/abs/2612.11710v1
**Summary:** The paper addresses the challenge of effectively scaling visual generation at test time, where various strategies can impact accuracy, speed, and cost. The authors systematically evaluate different scaling methods—like sampling depth and breadth, iterative refinement, and hybrid policies—finding that the best approach depends on the complexity of the task. Their key contribution is demonstrating that hybrid strategies often yield the best trade-offs between accuracy and cost, outperforming existing models while also offering practical guidelines for implementation.

### 5. Data-Aware Inductive Miner (Extended Version)
**Authors:** Margarida Ferreira, Inês Lynce, Ruben Martins, Alessandro Gianola
**Link:** https://arxiv.org/abs/2612.11704v1
**Summary:** The paper addresses the challenge of process discovery in dynamic systems by introducing the Data-Aware Inductive Miner (DAIM), which enhances existing algorithms to incorporate data dependencies into the modeling of process flows. DAIM utilizes data-aware process trees with execution and control-flow guards to improve the accuracy and relevance of discovered models from event logs. The results demonstrate that DAIM can outperform expert-built models in fitness and significantly reduce decision ambiguity in process execution.

### 6. Imitation Imports a Teacher's Mistakes; Selection Entrenches the Student's Own
**Authors:** Liang Yue, Lekai Chen, Alvaro Velasquez, Eric A. Vance, Ashutosh Trivedi
**Link:** https://arxiv.org/abs/2612.11691v1
**Summary:** This paper investigates how a student model learns from a teacher model, focusing on the transfer of mistakes. It examines three methods of learning from a teacher's errors and finds that distillation can introduce errors the student has never made, while selection reinforces existing mistakes by blocking potential corrections from other data. The key finding is that careful auditing of student labels can significantly reduce incorrect labels while improving performance on new tasks, highlighting the differential impact of imitation versus selection in model training.

### 7. Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL
**Authors:** Arjun Rao, Nishant Gopinath
**Link:** https://arxiv.org/abs/2612.11688v1
**Summary:** The paper addresses the issue of overestimating execution accuracy in retrieval-augmented text-to-SQL systems when public benchmarks are used, particularly in cases with opaque table names and incomplete retrievals. The authors introduce a new metric called grounded execution match (GEX), which more accurately reflects query performance by considering only the tables provided in the retrieval and accounting for identifier scrambling. The key finding is that GEX aligns closely with a revised benchmark, significantly improving the accuracy of execution match assessments compared to traditional methods, demonstrating a more reliable performance evaluation for these models.

### 8. MedNav: Navigating Guideline Graphs for Evidence-Grounded Surgical Procedure Coding
**Authors:** Amir Aghdam, Shawn Bonk, Mahdi Alizadeh
**Link:** https://arxiv.org/abs/2612.11687v1
**Summary:** MedNav addresses the challenge of accurately coding surgical procedures from operative notes, ensuring compliance with shifting billing rules. By integrating a large language model with an executable knowledge graph based on coding guidelines, MedNav enables coders to navigate relevant information effectively and interact with surgeons for necessary clarifications. The system significantly enhances coding accuracy, achieving a micro-F1 score of 74.6 on real data, and can compile comprehensive billing information for a substantial portion of surgical notes.

### 9. BadGNN: Multi-Class, Adaptive, and Learnable Graph Backdoor Attack
**Authors:** Md Nabi Newaz Khan, Yu Bi
**Link:** https://arxiv.org/abs/2612.11681v1
**Summary:** The paper introduces BadGNN, a novel framework for executing backdoor attacks on graph neural networks (GNNs) that improves upon previous methods by exclusively modifying node features rather than altering the graph structure. Utilizing a multi-class conditional trigger generator, BadGNN creates stealthy and adaptable backdoor triggers tailored to specific targets and their context within variable-sized graphs. The results show that BadGNN achieves superior attack effectiveness across multiple datasets and GNN models compared to existing approaches.

### 10. The AI Efficient Market Hypothesis: Ensemble Arbitrage and Model Monoculture
**Authors:** Surbhi Goel, Meena Jagadeesan, Michael Kearns, Sophia Pi, Aaron Roth
**Link:** https://arxiv.org/abs/2612.11677v1
**Summary:** The paper explores whether it is possible to outperform individual AI models by combining multiple cheaper models in a manner analogous to the efficient market hypothesis in finance, proposing the AI Efficient Market Hypothesis (AIEMH). Through analysis of ensemble methods such as voting, routing, and selection, the authors find that competitive market dynamics lead to a concentration of errors across models, resulting in systemic failures where models share common weaknesses and limited specialization. The findings are supported by empirical data from language models, revealing small arbitrage gaps and confirming the predicted structural issues in model performance.
