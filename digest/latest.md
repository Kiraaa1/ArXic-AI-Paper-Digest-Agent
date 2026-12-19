---
## 2026-12-19

### 1. What Your Policy Cannot See: Robot Data Curation via Observability Estimation
**Authors:** Tian Gao, Zhengxu Yan, Anubha Mahajan, Rohan Tan Bhowmik, Joey Hejna, Dorsa Sadigh, Chelsea Finn
**Link:** https://arxiv.org/abs/2612.29411v1
**Summary:** The paper addresses the challenge of improving imitation learning in robots by enhancing the quality of demonstration data, which often lacks critical information for making informed actions. The authors propose an information-theoretic framework called FOCUS that quantifies the observability of demonstration data, allowing them to filter out less informative demonstrations based on their ability to provide relevant action information. Their method demonstrates a significant improvement in policy success rates—an average increase of 20.5 percentage points—while using only 60% of the original dataset.

### 2. Ask Twice: Bidirectional Cross-Encoder Scoring for Faithfulness Evaluation
**Authors:** Arnav Mantro, Leslie Barrett
**Link:** https://arxiv.org/abs/2612.29410v1
**Summary:** The paper addresses the challenge of evaluating the faithfulness of claims made by language models in question answering systems, particularly how well these claims are supported by cited evidence. The authors propose a new evaluation method based on a bidirectional cross-encoder model that improves upon current semantic distance and entailment models by integrating a deeper understanding of the relationship between lexical distance and claim attribution. Their approach proves to be lightweight, extensible, and competitive with state-of-the-art methods, filling a gap in the current evaluation landscape.

### 3. Minimal Front-Door Adjustment Sets: Fast Algorithms for a Generalized Complete Criterion
**Authors:** Benito van der Zander, Esfandiar Mohammadi, Maciej Liśkiewicz
**Link:** https://arxiv.org/abs/2612.29405v1
**Summary:** This paper addresses the problem of identifying causal effects from observational data using the front-door adjustment method, which is useful when there are unobserved confounders affecting both treatment and outcome. The authors introduce efficient linear-time algorithms based on a generalized front-door criterion that provides a broader range of adjustment sets compared to traditional approaches. Their key contribution is the development of these algorithms for various types of directed acyclic graphs, allowing for quick identification and enumeration of minimal adjustment sets essential for causal inference.

### 4. Curse of Corpus: Do Models Reason Beyond Counting and Composition?
**Authors:** Subrata Ashe, Thomas Rochman, Naren Nallapareddy, Adhithya Ravichandran
**Link:** https://arxiv.org/abs/2612.29403v1
**Summary:** The paper addresses the issue of evaluating process reward models, which often rely on AUROC metrics that can be misleading due to their dependence on step position and corpus knowledge rather than true reasoning ability. The authors propose a new evaluation metric, A[hazard], that focuses on comparing errors within the same corpus and position, revealing that traditional AUROC scores can be significantly inflated by these shortcuts. Their findings indicate that while established metrics might favor models that exploit these shortcuts, the new metric provides a more accurate reflection of reasoning capabilities, with the headline metric aligning better with performance in practical tests.

### 5. CRISP: Validity Criteria for Intervention-Based Chain-of-Thought Faithfulness
**Authors:** Soroosh Tayebi Arasteh, Andreas Maier, Daniel Truhn
**Link:** https://arxiv.org/abs/2612.29399v1
**Summary:** The paper addresses the need for reliable measures to assess the faithfulness of chain-of-thought reasoning in AI models, particularly how interventions can affect their answers. It introduces CRISP, a method that pairs control reasoning with targeted perturbations and tests the validity of these interventions. The key finding is that many models failed to meet the criteria for replay and intervention validity, indicating issues with the answer budgets used in evaluations and underscoring the importance of thorough testing to ensure interpretability of results.

### 6. Teaming Without Capitulation: Measuring How Human-AI Teams Co-Adapt
**Authors:** Matthew Gombolay
**Link:** https://arxiv.org/abs/2612.29398v1
**Summary:** The paper addresses the challenge of making human-AI teams perform better than their individual members, revealing that while these teams generally outperform humans alone, they often underperform compared to either member. The authors propose a mathematical framework to understand co-adaptation in teams, identifying how disagreement between partners’ mental models can hinder performance. A key contribution is the derivation of a correction method that allows robots to help teams stabilize their performance without altering their partners' models, emphasizing the importance of evaluating team adaptation alongside task performance.

### 7. EVidRL: Efficient Long-Video Reinforcement Learning through Cross-Stage Execution Orchestration
**Authors:** Fanzhe Yan, An Wang, Hankun Dai, Ming Hu, Jiaqi Yu, Xuanyu Zheng, Kaiyu Jiang, Bin Wen, Lin Wang, Chengru Song
**Link:** https://arxiv.org/abs/2612.29397v1
**Summary:** The paper introduces EVidRL, a novel framework designed to improve the efficiency of long-video reinforcement learning by reducing computational redundancy in processing video data. The approach integrates techniques for reusing visual features and optimizing training across multiple execution stages. The key contribution is that EVidRL achieves significant speedups—nearly three times faster—compared to existing systems while evaluating a large-scale vision model.

### 8. Measurement Is Not Enough: Causal Verification of Agentic AI Responsibility
**Authors:** Sebastian Benthall
**Link:** https://arxiv.org/abs/2612.29395v1
**Summary:** The paper addresses the challenge of verifying whether autonomous AI systems act with loyalty and care towards users, which is crucial for mitigating principal-agent problems. The authors use a structural causal model to define these properties and demonstrate that simply observing the AI's behavior isn't sufficient for verification; additional knowledge about the system and its environment is necessary. Key contributions include identifying the limitations of current verification methods and emphasizing the need for deeper causal understanding to ensure responsible AI deployment.

### 9. Benchmarking Embodied Fluid Intelligence
**Authors:** Boyang Deng, Carl Vondrick, Raja Giryes, Santhosh Kumar Ramakrishnan, Kevin Chen, Gordon Wetzstein, Philipp Krähenbühl, Vladlen Koltun
**Link:** https://arxiv.org/abs/2612.29393v1
**Summary:** The paper introduces Flint, a benchmark consisting of 283 immersive physical puzzles designed to evaluate "embodied fluid intelligence," which is the ability to understand and manipulate unfamiliar environments. The authors show a significant improvement in the performance of AI models on this benchmark, with success rates rising from 25.6% to 98.1% within six months, indicating rapid advancements in AI's capability to solve complex tasks based on visual inference and manipulation. This progress is compared to human testers who achieved an average success rate of 92.9%.

### 10. Training Thermodynamic Language Models for Code by Semantic Mutational Learning
**Authors:** Sai T. Reddy, Evangelos Stamkopoulos, Théo Schifferli, Thomas Bikias
**Link:** https://arxiv.org/abs/2612.29391v1
**Summary:** This paper addresses the limitation of current code language models in distinguishing between valid programs and fluent but incorrect ones. The authors introduce a new method called Thermodynamic Language Models (TLMs) that enhances training by incorporating semantic mutational learning, resulting in significant improvements in accuracy and efficiency for generating and verifying code solutions. The proposed model, codeTLM, achieves a notable increase in pass-versus-fail accuracy and demonstrates high performance in solution generation without requiring execution of the code.
