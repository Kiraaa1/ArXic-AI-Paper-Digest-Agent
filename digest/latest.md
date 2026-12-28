---
## 2026-12-28

### 1. Fisher-Informed Neural Operators for PDE-Constrained Inversion
**Authors:** Jeongjin Park, Grant Bruer, Huseyin Tuna Erdinc, Richard Rex Arockiasamy, Nisha Chandramoorthy, Felix Herrmann
**Link:** https://arxiv.org/abs/2612.41307v1
**Summary:** The paper addresses the challenge of accurately estimating parameters in scientific inverse problems, where traditional numerical solvers can be computationally expensive. The authors introduce the Fisher-informed Neural Operator (FINO), which trains neural surrogates using key information from the Fisher information matrix to optimize predictions more effectively. Their approach significantly improves parameter estimation accuracy, achieving a 42.8% reduction in error relative to conventional methods on complex fluid dynamics problems, demonstrating the advantages of incorporating derivative information into neural modeling.

### 2. MurdokuBench: Interactive Multimodal Reasoning with Verifiable Solutions
**Authors:** Kefei Yan, Ziyi Yang, Hanlong Liu
**Link:** https://arxiv.org/abs/2612.41301v1
**Summary:** The paper introduces MurdokuBench, a benchmark designed to assess an agent's ability to solve logic puzzles from both visual and textual descriptions. By analyzing the performance of different models, the study found that integrating accurate descriptions significantly improved solving rates for more complex puzzles. Notably, the models showed varying performance based on their ability to transcribe the puzzle accurately, highlighting the importance of verifiable solutions in multimodal reasoning tasks.

### 3. Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline Reinforcement Learning
**Authors:** Jiaqi Wen, Xi Chen, Laixi Shi, Jianyi Yang
**Link:** https://arxiv.org/abs/2612.41298v1
**Summary:** The paper addresses the issue of distribution shifts in offline reinforcement learning, which can lead to overly conservative policies that do not generalize well in real-world environments. To tackle this, the authors introduce a generative uncertainty modeling approach that uses flow models to create a flexible and realistic uncertainty set for environment dynamics. Their method, GURO-RL, shows significant improvements in policy robustness across various applications by effectively managing diverse distribution shifts while leveraging existing offline data.

### 4. A Polynomial-Time Proportional and Committee-Monotone Rule for Ranked Ballots with Ties and General Constraints
**Authors:** Stanisław Kaźmierowski, Grzegorz Kwacz, Georgios Papasotiropoulos, Piotr Skowron
**Link:** https://arxiv.org/abs/2612.41297v1
**Summary:** This paper addresses the challenge of achieving proportional representation in elections where voters rank candidates (including ties) while adhering to specific constraints on candidate selection. The authors introduce a novel rule called PACT that effectively balances inclusion proportionality and committee monotonicity for ranked ballots and approval votes, ensuring fair representation within polynomial time. This is significant as it is the first approach that meets these criteria under such flexible conditions, also aligning with established methods for approval ballots.

### 5. Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents
**Authors:** Suyang Xi, Songtao Hu, Shansong Wang, Mojtaba Safari, Mingzhe Hu, Qiyi Xie, Chenxi Yang, Luke del Balzo, Zhaolin Chen, Xiaofeng Yang
**Link:** https://arxiv.org/abs/2612.41292v1
**Summary:** The paper addresses the challenge of ensuring that AI agents used in clinical decision-making can safely and effectively improve their decision-making processes without introducing new errors. The authors introduce ClinEvolve, a meta-agent that autonomously repairs and rewrites clinical decision programs while adhering to safety checks on patient outcomes. Key results show that ClinEvolve significantly reduced treatment guideline errors while maintaining a low rate of newly incorrect decisions, demonstrating the importance of assessing AI improvements not just by score increases, but by the safety and reliability of the editing process.

### 6. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements
**Authors:** Yuanhang Xiao, Weijia Zhang, Qiyi Wang, Dongming Zhang, Zetao Lian, Ruiqi Chen, Yuhang Tian, Haozhe Wang, Haotian Ren, Honglin Lin, Huanxuan Liao, Zichen Xu, Xiatao Sun, Shuo Lu, Yunyi Yang, Juanxi Tian, Runkun Chen, Liyang Li, Jianyong Xia, Guangyue Peng, Cheng Yang, Fanjunduo Wei, Shijie Guo, Ellis Xu, Qiuhe Hong, Yanjie Liang, Chenxin Li, Ming Xu, Shubo Li, Zequn Xie, Haoyang Zhang, Guanyu Jiang, Qiliang Liang, Shuwen Xu, Haodong Li, Zhenheng Tang, Yanjun Zhao, Hao Wang, Xianpan Zhou, Dubing Chen, Zihan Wang, Weijie Wang, Pyuyi Chufeng Huang, Yifan Zhou, Hongbo Wang, Tianfu Wang, Hongshan Lin, Junwei He, Jianye Pang, Junyi Zhu, Yunhao Zhuang, Zenghao Guan, Wei Feng, Chunji Lv, Songhan Zuo, Xinyi Huang, Yuchen Li, Xiuyuan Zhu, Zihao Ji, Muzhen Cai, Siyuan Liang, Yuan Liu, Hao Wang, Haoning Xu, Xuanyi Liu, Junlong Li, Wenkui Yang, Yuzhe Zhang, Liyang Gao, Quan He, Siyuan Qiu, Juntao Li, Yupu Wang, Meng Liu, Ziyi Guo, Dehan Li, Jun Feng, Xiao Cui, Chenyue Wang, Junhao Shi, Bizhe Bai, Dongyang Chen, Jialin Zhang, Yuzheng Xu, Yifan Jiang, Jiehang Zhong, Diandian Zhang, Donghao Zhou, Yanzhe Liang, Chen Huang, Yucong Sun, Haojie Hu, Youxin Jiang
**Link:** https://arxiv.org/abs/2612.41291v1
**Summary:** The paper addresses the challenge of evaluating coding agents that create 3D games based on evolving user requirements, which can lead to failures in previously functioning features. The authors introduce 3DGameAgentBench, a benchmark that tracks changes across 65 games and 529 user requests, allowing for targeted testing of agent performance over time. They found that while some agents excelled under final requests, many failed to meet earlier requirements, highlighting the importance of ongoing validation to ensure consistent functionality throughout the game's development.

### 7. HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models
**Authors:** Xuerui Qiu, FangZhi Zhong, Shaowei Gu, Jianing Liu, JiaKui Hu, Jiabo Tong, Anjie Hu, Yitong Duan, Bo XU, Guoqi Li
**Link:** https://arxiv.org/abs/2612.41283v1
**Summary:** The paper addresses the inefficiencies in long-context vision-language models caused by the quadratic complexity of traditional softmax attention. It introduces HyLin, a Hybrid Linear architecture that employs a modality-aware hybrid attention module to optimize attention mechanisms by compressing global context and enabling precise token-level retrieval. The key contribution is that HyLin significantly enhances processing speed and memory efficiency, achieving up to 3.6 times faster decode speeds and substantial memory reductions while maintaining competitive performance on various benchmarks.

### 8. RL4BEM: a Reinforcement Learning Framework for Building Energy Management
**Authors:** Tiziano Tezze, Alessandro Farinelli, Alberto Castellini
**Link:** https://arxiv.org/abs/2612.41278v1
**Summary:** The paper presents RL4BEM, a reinforcement learning framework designed to improve energy management in buildings by adapting to variable conditions like weather and occupant comfort. This framework allows for the development and assessment of RL-based control strategies in HVAC systems, using a modular approach that integrates with existing tools like EnergyPlus. The results show that RL4BEM can effectively generate thermal loads and optimize resource usage, outperforming traditional rule-based systems in managing energy resources under complex scenarios.

### 9. Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects Violation Types, and What Fixes It
**Authors:** Aymen Fakhreddine
**Link:** https://arxiv.org/abs/2612.41276v1
**Summary:** The paper addresses the issue of budget-constrained oversight in large language model (LLM) agents, where human audits may neglect certain types of instruction violations due to limited resources. The authors propose using a likelihood-ratio ranking method to optimize auditing, demonstrating that it improves the detection of overlooked violation types compared to random auditing. Key findings reveal that complementary monitoring strategies can help balance oversight, but a careful multi-objective approach is needed to address the trade-off between overall and specific violation recall.

### 10. Self-Evolving Agentic Verification of Driving VLAs via Action-Level Prior Corrections
**Authors:** Jiho Choi, Vijay Kumar BG, Sparsh Garg, Hyunjung Shim, Manmohan Chandraker, Abhishek Aich
**Link:** https://arxiv.org/abs/2612.41273v1
**Summary:** The paper addresses the challenge of verifying driving policies in various traffic conditions, which typically requires expensive simulations. The authors developed TestDrive, a self-evolving agent that learns to adjust prior estimates of driving outcomes based on observed results, allowing it to select informative experiments and improve predictions over time. Notably, TestDrive outperformed existing baseline methods in both single and continual verification scenarios, showing significant enhancements in accuracy for untested conditions.
