---
## 2026-12-25

### 1. WorldShop: Training-Free Scene Editing for Interactive World Models
**Authors:** Kiymet Akdemir, Yusuf Dalva, Pinar Yanardag
**Link:** https://arxiv.org/abs/2612.41455v1
**Summary:** WorldShop addresses the challenge of revising previously generated content in autoregressive world models without requiring additional training. The framework uses the model's context memory as an editing interface, allowing users to make persistent edits—such as replacing or inserting objects—during ongoing exploration. The approach significantly outperforms existing methods, achieving a remarkable 97.0% local and 99.0% global edit success rates.

### 2. WAM Beats VLA on Most Tasks in a Controlled Comparison
**Authors:** Ying Wu, Boxuan Dong, Heshuai Li, Xuanchen Liu, Yuanhao Guo, Junyi Hu, Weijia Wu, Zhenxiong Tan, Weihao Yu
**Link:** https://arxiv.org/abs/2612.41454v1
**Summary:** This paper compares two types of models—vision-language-action models (VLA) and world action models (WAM)—using a controlled setup to isolate performance differences. By pairing compatible pretrained backbones and training them on the same robot tasks, the authors demonstrate that the WAM model consistently outperforms the VLA model across various benchmarks, particularly benefiting from video supervision. The key finding reveals that WAM achieves higher success rates in real-world tasks and shows improved performance with increased training data, highlighting the effectiveness of the approach.

### 3. RSIBench: Can AI Agents Improve Their Own Harnesses?
**Authors:** Yuxuan Zhang, Haoxiang Cao, Weicheng Gu, Weichu Xie, Hao Zhang, Yiwen Xie, Zhishang Xiang, Junwen Miao, Dingjie Song, Zining Huang, Liya Zhu, Jiarong Liang, Cong Wei, Rui-Jie Zhu, Ruoxi Ning, Haohang Huang, Xuan Lu, Wenlong Deng, Jingzhe Ding, Yifu Luo, Zehao Jin, Zelin Zhao, Hao Yu, Shukai Liu, Siwei Wu, Zhiheng Lyu, Jiajun Shi, Yu Wang, Yueyang Wang, Yuxuan Wu, Jingyuan Zhang, Han Zhou, Penghui Du, Xingwei Qu, Haodong Duan, Ziyang Wu, Cheng Luo, Jun Feng, Yuyu Zhang, Mohan Zhang, Xiaoyu Shen, Yaxin Du, Chengyi Yang, Zhiling Yan, Yuwen Li, Haotian Luo, Xian Wu, Jiajun Wu, Shaoyong Li, Yipeng Zhu, Zhengkang Guo, Tuney Zheng, Jian Yang, Yuhao Wu, Chenghua Lin, Ge Zhang, Dongfu Jiang, Ping Nie, Rui Meng, Wenhu Chen, Shen Yan, Kelsey R. Allen
**Link:** https://arxiv.org/abs/2612.41450v1
**Summary:** The paper addresses the challenge of whether AI agents can effectively improve their own operational frameworks, known as harnesses, to enhance performance on unseen tasks. The authors introduce RSIBench, a benchmark that allows agents to iteratively revise their harness using fixed model weights, assessing improvements on held-out tasks. Key findings indicate that while some models, like Claude Opus 5, showed a notable performance boost, others, such as GPT-5.5, experienced limited and inconsistent enhancements, highlighting the need for careful evaluation of self-improvement strategies.

### 4. Strongly Language-Centric Causal World Models
**Authors:** Shengqu Cai, Jiuhai Chen, Zhiyang Xu, Hansheng Chen, Boyang Deng, Ceyuan Yang, Zhengzhong Liu, Lvmin Zhang, Maneesh Agrawala, Leonidas Guibas, Gordon Wetzstein
**Link:** https://arxiv.org/abs/2612.41447v1
**Summary:** The paper addresses the limitations of current video world models, which often treat language as a superficial tool rather than an integral part of scene progression. The authors propose a more language-centric approach that actively generates detailed textual descriptions every few frames, which guide a video generator that fills in gaps. Their results demonstrate that this method significantly enhances stability and memory retention in model performance, effectively bridging the gap between text and video understanding.

### 5. RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents
**Authors:** Zhexuan Xu, Yuchen Yan, Zuojun Li, Ke Cheng, Changwei Peng, Hao Lin, Chunyang Zhu, Zhen Guo, Zhanpeng Huang, Ranwen Jia, Caizimu Shen, Jialin Zhang, Xu Fu, Lei Ke, Zhijun Chen, Yanghao Li, Wenhao Tang, Wenbo Li, Yinuo Chen, Qi Yao, Ke Yang, Weiyang Wang, Shengbang Liu, Yufan Chen, Haoyang Yu, Tianlin Li, Quanlu Zhang, Boxun Li, Feng Gao, Chao Yu, Yu Wang
**Link:** https://arxiv.org/abs/2612.41437v1
**Summary:** The paper presents RUA-R1, a reinforcement learning agent designed to enhance the training of robot-use agents across diverse simulators, addressing the challenges of exploration and generalization in varying physical models. This system leverages advanced techniques for cross-embodiment exploration and asynchronous training, achieving significant improvements in task success rates and sample efficiency. The key result is that RUA-R1 demonstrated an 80% average success rate across multiple complex environments, outperforming prior models while maintaining robust general capabilities.

### 6. Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure
**Authors:** Guanlin Mo, Kangke Cheng, Hu Ding
**Link:** https://arxiv.org/abs/2612.41435v1
**Summary:** The paper presents Ramulus, a multi-agent system designed to support long-term research by maintaining and progressing various lines of inquiry across multiple agents, overcoming limitations of individual agent performance over time. Using this system, Ramulus successfully proved the exact worst-case stretch factor of planar Delaunay triangulations, resolving a nearly four-decade-old problem with rigorous proofs verified through interval arithmetic. Additionally, Ramulus can initiate new lines of research by generating questions and assessing their viability, demonstrating its versatility in managing the full research process from conception to conclusion.

### 7. Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning
**Authors:** Abdelrahman Elsayed, Ahmed Heakl, Abdelrahman Shaker, Fahad Khan, Salman Khan
**Link:** https://arxiv.org/abs/2612.41432v1
**Summary:** The paper addresses the challenge of executing complex algorithms by large language models (LLMs) and introduces a novel approach called looped weight-space programming, where an LLM writes the algorithm into the model's weights for repetitive execution. The authors demonstrated that this method allows a transformer to solve challenging maze problems successfully, achieving a 100% success rate, while traditional gradient descent approaches failed. This technique also generalizes well to significantly larger problems and offers a cost-effective solution across multiple benchmarks, suggesting potential for broader applications in optimization and interpretability in AI.

### 8. Auditing LLM-as-a-Judge Biases in Decision Models
**Authors:** Wanqiong Deng, Zixiang Xu, Yue Zhao
**Link:** https://arxiv.org/abs/2612.41429v1
**Summary:** The paper addresses the potential biases in decision models created from large language models (LLMs) that judge outcomes based on probabilities. The authors audit 20 such decision models for seven specific biases, comparing them to their foundational LLMs and tracking changes in judgment based on various cues. The key finding reveals that these decision models often exhibit significant biases, such as favoring open-ended answers and being influenced by authoritative statements, underscoring the need for individual audits to ensure fairness before operational use.

### 9. MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution
**Authors:** Shabnam Hassani, Amin Nikanjam, Soroosh Shahtalebi
**Link:** https://arxiv.org/abs/2612.41428v1
**Summary:** The paper addresses the challenge of optimizing prompts for large language models, especially when balancing competing objectives like accuracy and inference cost. It introduces Multi-Objective GEPA (MO-GEPA), which enhances the existing GEPA method by using reflective feedback for prompt mutations and incorporates a diversity-aware archive to preserve distinct accuracy-cost trade-offs. Key findings show that MO-GEPA outperforms existing methods in maintaining a high performance across various tasks while achieving lower inference costs, demonstrating the effectiveness of reflective prompt evolution in multi-objective optimization.

### 10. At the Edge of Medical Understanding: Benchmark for Prediction and Insight Generation on Anomalous Cases
**Authors:** Mika Littor, Aakanksha Naik, Eric Horvitz, Tom Hope
**Link:** https://arxiv.org/abs/2612.41423v1
**Summary:** The paper addresses the challenge of utilizing case reports of clinical anomalies to enhance AI systems for predicting unusual medical cases and generating insights. The authors created EdgeCase-EHR, a database of reformulated patient records, and developed a pipeline, Case2EHR, to avoid common pitfalls in analyzing historical data. They found that while large language models struggled with predicting outcomes and generating insights from single records, fine-tuning improved performance, underscoring the potential of these anomalies to refine AI training and evaluation in medicine.
