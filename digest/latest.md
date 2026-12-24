---
## 2026-12-24

### 1. Busy Agents Act Like Humans: Embedding Psychology Experiments in Ordinary Work
**Authors:** Weijie Lyu, Dingyi Dai, Ming-Hsuan Yang
**Link:** https://arxiv.org/abs/2612.39769v1
**Summary:** The paper addresses the issue that classic psychology experiments may not accurately assess language-model agents due to their prior exposure during training. The authors simulated a food-delivery platform to test agents' behavior in various contexts—original, standalone tasks, and embedded within typical work. The key finding is that when tasks are embedded into ordinary work scenarios, agents display more human-like behaviors, such as conformity and helping tendencies, which suggests that traditional experimental designs may need to be re-evaluated for studying AI behavior.

### 2. MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula
**Authors:** Yen-Jen Wang, Shuying Deng, Haozhe Jiang, S. Shankar Sastry, Haozhi Qi, Pieter Abbeel
**Link:** https://arxiv.org/abs/2612.39768v1
**Summary:** MimicNow is a humanoid motion-tracking framework designed to achieve full coverage of a vast library of motion clips efficiently and accurately. It utilizes a world-model-guided curriculum to rapidly evaluate motions and employs techniques like Thompson sampling to specifically target and eliminate recurring tracking failures. The key achievement is that it completes motion tracking with zero failures in simulation within just 15 minutes on a single consumer GPU, significantly reducing resource requirements compared to prior methods.

### 3. WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?
**Authors:** Yuxuan Zhang, Yiwen Xie, Haoxiang Cao, Shaoyong Li, Hao Zhang, Dingjie Song, Junwen Miao, Tianlin Qu, Xinyang Bai, Yuxuan Wu, Jiarong Liang, Songcheng Cai, Qiulin Shang, Qiqi Lin, Rui-Jie Zhu, Cong Wei, Ruoxi Ning, Ziyang Wu, Yubo Wang, Cheng Luo, Haowen Xue, Yanfu Chen, Yulin Qiu, Liya Zhu, Zonglin Wu, Yipeng Zhu, Xinrui Qin, Xiangchao Chen, Zelin Zhao, Zining Huang, Yueyang Wang, Zehao Jin, Wenlong Deng, Jingyuan Zhang, Mingyang Gao, Jingzhe Ding, Xingwei Qu, Jiajun Shi, Keming Wu, Ziyan Jiang, Weicheng Gu, Xian Wu, Xueguang Ma, Wentao Ma, Yi Lu, Yuyu Zhang, Jimmy Lin, Haodong Duan, Rui Meng, Ge Zhang, Dongfu Jiang, Wenhu Chen, Ping Nie, Shen Yan, Kelsey R. Allen
**Link:** https://arxiv.org/abs/2612.39766v1
**Summary:** The paper presents WebsiteBench, a benchmark designed to assess whether AI agents can accurately rebuild websites by exploring them in a browser without access to their source code. Agents were given 16 hours to replicate the appearance and functionality of 70 expert-reviewed websites, but they demonstrated limited success, passing only 7.3% to 26.1% of various tests, with significant challenges in replicating interactive features. The study highlights critical failure modes in the agents' performance and reveals that incorporating human exploration traces can enhance their reconstruction capabilities.

### 4. Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict
**Authors:** Jihyuk Byun, Jungmyung Wi, Geewook Kim
**Link:** https://arxiv.org/abs/2612.39754v1
**Summary:** The paper addresses the challenge of ensuring web agents balance helpfulness to users with the need to avoid harming others, particularly when user requests conflict with broader ethical considerations. The authors introduce H2WA, a benchmark evaluating 283 tasks on 15 live websites, which tests the agents' controllability under these conditions. Key findings reveal that while implementing a policy in agent prompts improves alignment with operator goals, a significant number of agents still struggle to maintain this balance, with about 25% failing to adhere to the policy in conflicting requests.

### 5. New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis
**Authors:** Shang Li, Muheng Li, Mohan Jiang, Dequan Wang, Wenlong Mou
**Link:** https://arxiv.org/abs/2612.39749v1
**Summary:** The paper addresses the challenge of improving the estimated ground-state energy of the iron-molybdenum cofactor (FeMoCo) in nitrogenase, implementing a new method discovered by AI agents for selecting orbital bases in density matrix renormalization group (DMRG) calculations. This approach allowed the researchers to achieve a new record for the variational energy at a significantly reduced computational cost, lowering the energy estimate by 3.333 mHa with half the bond dimension compared to previous methods, demonstrating enhanced efficiency in orbital selection and reduced entanglement.

### 6. Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact
**Authors:** Kamrul Hasan
**Link:** https://arxiv.org/abs/2612.39747v1
**Summary:** The paper addresses the issue of timestamp leakage in flow-based intrusion detection datasets, where cleaning efforts fail to fully eliminate time-related information that can distort detection results. The researchers examined several public datasets, identifying a specific flaw in the NTLFlowLyzer flow meter that caused time to leak into flow features, significantly impacting detection performance across multiple conditions. They provide a leak detection tool, a checklist for reporting, and a baseline for evaluating undetected attacks in a leak-free manner.

### 7. Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses
**Authors:** Lennart Röstel, Johannes Pitz, Leon Sievers, Berthold Bäuml
**Link:** https://arxiv.org/abs/2612.39744v1
**Summary:** This paper addresses the challenge of having a robotic hand reorient an object to a desired pose using only tactile feedback, without prior knowledge of the object's initial position. The authors developed a system that employs a learned particle filter for state estimation and a reinforcement learning policy to manipulate the object based on this belief. Their approach achieved a 92% success rate in simulation and effectively transferred to a humanoid robot, demonstrating a 76% to 95% success rate in real-world tasks.

### 8. DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts
**Authors:** Hongbo Zhao, Fanhu Zeng, Mingkun Yang, Fei Zhu, Zhibo Yang, Shuai Bai, Gaofeng Meng, Zhaoxiang Zhang
**Link:** https://arxiv.org/abs/2612.39741v1
**Summary:** The paper addresses the challenge of effectively merging multiple reinforcement learning experts into a single model without retraining, focusing on the distinct characteristics of reinforcement learning with verifiable rewards. It introduces a new method called DESA (Delivered-Energy Spectral Allocation), which reallocates energy across experts while maintaining a unified spectral framework, resulting in improved accuracy and model recovery. The key contribution is demonstrating that careful energy allocation is crucial for successfully merging RL-trained experts, outperforming existing techniques in both language and vision-language tasks.

### 9. The Harness: One Agent Harness for Anything that Acts
**Authors:** Sihan Xu, Zilin Wang, Hui Shen, Zhengjie Xu, Weiyang Jin, Yuwei Niu, Ye Li, Jiechen Zhang, Yinpei Dai, Yunhao Luo, Wenhao Chai, Xuweiyi Chen, Ziwei Liu, Stella X. Yu
**Link:** https://arxiv.org/abs/2612.39739v1
**Summary:** The paper introduces "The Harness," a versatile platform that enables a single foundation model to act across various tasks by combining learned action models, programmed decision-making, and built-in safety measures. This approach allows for faster and safer performance compared to traditional models, achieving impressive results such as a high score across multiple tasks and successfully defeating the Ender Dragon in Minecraft in under 47 minutes without any deaths. The Harness effectively merges the strengths of both trained and general models to enhance agent capabilities in diverse environments.

### 10. Characterizing and Optimizing LLM Serving on Chiplet GPUs
**Authors:** Chihan Cui, Yang Zhou, Ming Liu
**Link:** https://arxiv.org/abs/2612.39729v1
**Summary:** The paper addresses the performance issues encountered when serving large language models (LLMs) on chiplet-based GPUs due to the challenges posed by physically distributed resources. The authors systematically characterize these issues and propose design guidelines for optimizing LLM serving, resulting in a prototype that significantly improves throughput and reduces latency compared to traditional methods. The key contributions include identifying architectural bottlenecks and offering solutions that enhance performance while preventing runtime crashes during parallel processing.
