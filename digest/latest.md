---
## 2026-12-23

### 1. Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE
**Authors:** Chongjun Tu, Wei Cheng, Peng Ye, Yicheng Rong, Gang Yu, Difan Zou, Tao Chen
**Link:** https://arxiv.org/abs/2612.37744v1
**Summary:** The paper addresses the challenge of adapting a single pretrained Mixture-of-Experts (MoE) model to function efficiently across various memory budgets without compromising accuracy. The authors propose Nested-MoE, a two-stage framework that recalibrates expert usage and employs joint distillation to create a nested family of sub-models. Key results indicate that Nested-MoE outperforms static pruning and other approaches, achieving high accuracy while significantly reducing memory requirements across multiple multimodal models and benchmarks.

### 2. Demographic Bias in Text-to-Image Generation: A Cross-Model Assessment of Occupational Stereotypes and Mitigation Strategies
**Authors:** Adnan Faisal, Shiti Chowdhury, Ajwad Abrar
**Link:** https://arxiv.org/abs/2612.37735v1
**Summary:** This study addresses the issue of demographic bias in text-to-image generative models, which often perpetuate occupational stereotypes by misrepresenting genders, ages, and races. By analyzing 84,000 images generated from diverse occupational prompts across four models, the researchers evaluated both the problem and potential mitigation strategies. They found that while applying specific mitigation techniques significantly improved female representation, it did not fully eliminate disparities rooted in occupational contexts, underscoring the need for culturally aware evaluations of these models.

### 3. FARM: Cost-Effective Compiler Bug Detection via Agentic Reasoning and CPU Co-Allocation
**Authors:** Zhiyang Chen, Fan Long, Zhendong Su
**Link:** https://arxiv.org/abs/2612.37731v1
**Summary:** The paper addresses the inefficiency of using large language models (LLMs) for detecting compiler bugs, where increased CPU offloading leads to lower bug validity despite higher candidate generation. The authors propose FARM, a decoupled framework that optimizes bug detection through advanced sampling and scheduling techniques. Key results show that FARM significantly reduces costs by 42%-47% per run and outperforms standalone LLMs in both yield and cost per valid bug, yielding numerous confirmed bug reports across various compilers.

### 4. Is Holm Correction the New "Delve"? Tracing AI Influence on Research Design in ICLR Submissions
**Authors:** Mona Schirmer, Edward Eichhorn, Metod Jazbec, Eric Nalisnick, Michael Muthukrishna
**Link:** https://arxiv.org/abs/2612.37726v1
**Summary:** This study investigates how large language models (LLMs) are influencing research design in AI, particularly by analyzing submissions to the ICLR conference over a ten-year period. By examining the tools and techniques used in these papers, the authors found that while older statistical methods like Holm correction gained unexpected popularity in 2027, many newly adopted tools cannot be directly linked to recent research, suggesting that LLMs are actively recommending these methods. The results indicate a significant impact of LLMs on research practices and the evolution of evaluation methods in the field.

### 5. DReg: Distributional Registration for Dynamic Risk Prediction with an Unknown Time Origin
**Authors:** Mehrdad Mohammadi, Douglas G. Simpson
**Link:** https://arxiv.org/abs/2612.37718v1
**Summary:** The paper addresses the problem of inaccurate risk predictions in longitudinal studies due to misalignment of timing caused by using estimated origins based on age or disease duration. The authors propose a method called distributional registration (DReg), which calibrates the timing of biomarker histories by aligning them with population benchmarks, allowing for a more accurate assessment of risk. Their results show that DReg significantly enhances prediction accuracy compared to existing methods, particularly when the timing error is substantial and when the biomarker data provides insights into disease progression.

### 6. FuseSpec: Draft and Verify in Parallel with a Unified Model for Efficient Self-Speculative Decoding
**Authors:** Marianne Arriola, Yonggan Fu, Nicolai Oswald, Jindong Jiang, Nima Fathi, Shih-Yang Liu, Qi Cheng, Ali Taghibakhshi, Rui Pan, Xin Li, Volodymyr Kuleshov, Pavlo Molchanov
**Link:** https://arxiv.org/abs/2612.37709v1
**Summary:** FuseSpec addresses the limitations of traditional speculative decoding methods that rely on separate, lightweight auxiliary drafters to generate proposals, which can diminish proposal quality. By using the target model itself for both verification and drafting in a single forward pass through a novel LoRA adapter, FuseSpec allows for more efficient and accurate token selection. The key contribution is a significant speedup in decoding performance—30-51% faster on average compared to previous methods—while requiring fewer additional parameters in the model.

### 7. VoxWM: A Self-Evolving Voxel World Model
**Authors:** Xingjian Tian, Zhehan Tan, Hongyi Chen, Guohuan Xie, Haoqin Zhang, Xinhao Huang
**Link:** https://arxiv.org/abs/2612.37697v1
**Summary:** The paper addresses the challenge of creating interactive world models that can persistently store and edit 3D environments while autonomously evolving without losing information or accuracy. The authors propose VoxWM, a novel framework that utilizes a Global Voxel Map for spatial data management, allowing modular neural components to handle tasks such as generating and evolving the environment independently. Key results show that VoxWM significantly improves the retention of structural edits and enhances the accuracy of dynamic environment evolution compared to existing methods.

### 8. Learning Conditional and Joint Transmitter Placement from City Maps
**Authors:** Çağkan Yapar
**Link:** https://arxiv.org/abs/2612.37681v1
**Summary:** The paper addresses the challenge of optimal transmitter placement in urban areas, which traditionally involves extensive search methods that can be time-consuming. The authors propose a novel approach that trains neural networks to directly determine ideal placements based on city maps, significantly reducing the need for multiple evaluations of propagation models. Their key findings show that this method can achieve nearly optimal placements for both conditional and joint transmitter positioning, with much fewer evaluations compared to traditional search methods.

### 9. Source-Relative Conditioning for Learning Solution Operators in Heterogeneous Media
**Authors:** Junheng Gao, Qi Xie, Jiangjun Peng
**Link:** https://arxiv.org/abs/2612.37678v1
**Summary:** The paper addresses the challenge of predicting how a solution field changes in heterogeneous media when a localized source moves. The authors develop a method for conveying the source's position to a convolutional network by using signed displacement mappings, comparing this to a traditional broadcasting approach in an equivariant architecture. Key results show that their method significantly reduces errors in predicting traveltimes and improves accuracy in heat conduction scenarios.

### 10. Arguing about Responsibility: Defeasible Responsibility Attribution in Probabilistic Multiagent Systems with Imperfect Information
**Authors:** Chunyan Mu, Muhammad Najib, Nir Oren
**Link:** https://arxiv.org/abs/2612.37674v1
**Summary:** This paper addresses the challenge of fairly attributing responsibility in multi-agent systems where agents have imperfect information and may contribute to an undesirable outcome. The authors propose a framework that distinguishes between causal contributions and blameworthiness, evaluated by an external adjudicator who uses agents' perception records and the observed outcomes to determine responsibility verdicts. A key finding is that under certain conditions, the adjudicator's decisions are sound, optimize for responsible behavior, and motivate agents to maintain accurate records, with the responsibility determination process being computationally complex.
