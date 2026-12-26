---
## 2026-12-26

### 1. Learning to Trade Efficiently with Financial World Models
**Authors:** Humzah Merchant, Bradford Levy, Randall Balestriero
**Link:** https://arxiv.org/abs/2612.41421v1
**Summary:** The paper explores whether predicting financial market outcomes can lead to better trading performance than simply learning to act in the market directly. The authors propose a two-step approach using a financial world model, LeJEPA-WM, which first predicts market conditions and then trains a lightweight trading policy to enhance portfolio returns. Their results show that this method achieves higher out-of-sample performance in terms of Sharpe ratios while using significantly less computational resources compared to traditional approaches.

### 2. Optimal Last-Iterate Rates for Strongly Convex Stochastic Gradient Descent
**Authors:** Filippo de Feo
**Link:** https://arxiv.org/abs/2612.41420v1
**Summary:** The paper investigates the convergence rate of stochastic gradient descent (SGD) for optimizing nonsmooth strongly convex functions, focusing on the last iterate's performance. By analyzing predetermined step sizes, the authors establish that the optimal rate of convergence, independent of the problem's dimension, is $(\log t)/t$ for both deterministic and stochastic subgradients. This result offers a significant insight into the efficiency of SGD in practical applications.

### 3. Finite Groups have no Nontrivial Periodic Automorphism Towers
**Authors:** Hazel Mak
**Link:** https://arxiv.org/abs/2612.41408v1
**Summary:** The paper addresses the question of whether the automorphism tower of a finite group can be periodic without being constant. The authors prove that if any level of the iterated automorphism group is isomorphic to the original group, then the first level must also be, effectively ruling out nontrivial periodic towers. Their approach includes establishing inequalities for finite $p$-groups, leading to a deeper understanding of the structure of these groups and their automorphism groups, with the findings validated through AI-assisted proofs.

### 4. Memory in the Last Place: Stored Records for Coding Agents with a Bounded Net Loss
**Authors:** Mehmet Iscan
**Link:** https://arxiv.org/abs/2612.41406v1
**Summary:** The paper addresses the challenge of using memory in coding agents, specifically how incorrect records can lead to task failures. It introduces a "last-place memory rule," where the agent initially attempts to solve problems without memory, only using a recorded solution if all attempts fail. The approach demonstrated a significant improvement, with the larger language model solving 0.461 more functions per failure when utilizing an effective record, while maintaining low net losses against harmful incorrect records.

### 5. Distance based feature selection for microRNA-cancer classification
**Authors:** Aljosa Marjanovic, Annika Betken, Catharina Gerarda Maria Groothuis-Oudshoorn, Johan de Rooij, Katharina Proksch
**Link:** https://arxiv.org/abs/2612.41404v1
**Summary:** This paper addresses the challenge of selecting informative microRNA (miRNA) biomarkers for cancer classification due to the vast number of miRNAs available. The authors propose a geometry-based feature selection method that focuses on the distribution of distances between miRNA expressions in case/control studies to identify small, effective subsets of miRNAs. The key contribution is demonstrating that their approach can yield concise miRNA panels (often 4-20 miRNAs), achieving competitive classification performance compared to existing methods across various cancer datasets.

### 6. Improved Analysis of Stein Variational Gradient Descent
**Authors:** Zijian Liu, Soumyadip Ghosh, Yingdong Lu, Tomasz Nowicki
**Link:** https://arxiv.org/abs/2612.41400v1
**Summary:** This paper addresses the limitations of existing convergence analyses for Stein Variational Gradient Descent (SVGD), a method used for variational inference with particle systems. The authors propose an improved theoretical framework that provides stronger convergence guarantees for both infinite and finite particle settings, allowing for a wider range of target distributions to be effectively analyzed and applied. Their work enhances the theoretical understanding of SVGD and bridges the gap between its theoretical foundations and practical use.

### 7. Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses
**Authors:** Muchan Deng, Xiaoyu Zhang, Shuai Wang, Chao Shen
**Link:** https://arxiv.org/abs/2612.41397v1
**Summary:** The paper addresses a new security threat in pluggable LLM agent systems where components from different sources can interact in harmful ways, despite passing individual security checks. The authors developed an automated framework called CrossCraft to systematically identify and exploit these cross-carrier vulnerabilities. Their experiments showed that attacks leveraging this method succeeded over half the time while minimally disrupting the components' original functionalities, highlighting the need for improved defenses against such interactions.

### 8. Waterproof River: An AI Tutor for Waterproof
**Authors:** Dick Arends, Pim Otte, Mikołaj Pujanek, Jim Portegies
**Link:** https://arxiv.org/abs/2612.41392v1
**Summary:** The paper presents Waterproof River, an AI tutor designed to enhance the educational software Waterproof, which helps students write proofs in controlled natural language. By offering features like syntax assistance, hint generation, and translation of free-form proofs into the required format, Waterproof River aims to improve students' understanding and proficiency in proof writing. The authors discuss the implementation of this tool and its potential evolution based on real classroom experiences.

### 9. CoreCalc: A Core Sequent Calculus Tool
**Authors:** Jørgen Villadsen
**Link:** https://arxiv.org/abs/2612.41391v1
**Summary:** The paper introduces CoreCalc, a tool designed to teach classical propositional logic through sequent calculus within the Isabelle proof assistant framework. This formalization demonstrates the soundness and completeness of the proof system, offering students an effective introduction to propositional logic and automated reasoning. CoreCalc has been successfully used in computer science courses for several years, highlighting its practical educational value.

### 10. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents
**Authors:** Yingxin Li, Mingqiao Liu, Kaiyu Jiang, Yiyang Fan, Muxi Diao, Lele Yang, Chunyang Li, Xikai Liu, Xiaohui Chen, Bin Wen, Tingting Gao
**Link:** https://arxiv.org/abs/2612.41368v1
**Summary:** The paper addresses the challenge of reliably executing long-horizon large language model (LLM) agents in complex environments by proposing RSI-Galaxy, a framework that refines the agent harness through a three-stage process: evolution, scaling, and internalization. This approach optimizes various components of the agent's operation and combines numerous open-source tasks into a cohesive structure, leading to significant performance improvements. Key results show that the framework enhances task handling on multiple benchmarks, achieving notable gains in efficiency and coverage when compared to traditional static methods.
