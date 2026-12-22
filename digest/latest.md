---
## 2026-12-22

### 1. Atlas: Persistent Spatial Memory for Map-Grounded World Generation
**Authors:** Alexander Pondaven, Jenny Seidenschwarz, Sirish Srinivasan, Philip Torr, Jeffrey Hawke, Fabio Pizzati, Jesse Allardice
**Link:** https://arxiv.org/abs/2612.35528v1
**Summary:** The paper introduces Atlas, a system designed to improve consistency in generated environments by creating a persistent memory that is grounded in a map, allowing for a coherent experience when revisiting previously explored areas. Instead of relying on frame retrieval, Atlas generates a map linked to memory cells, enabling it to accurately recall past observations, achieving a 77% success rate in recognizing previously seen objects compared to only 21% for traditional methods. Notably, Atlas also adapts to changes in dynamic scenes and allows multiple characters to share the same memory.

### 2. StrideKV: Accelerating Batched Long-Context Decoding via Periodic Reuse of Retrieved KV Cache
**Authors:** Bin Xiao, Yuanhao Guo, Li Yuan, Yonghong Tian, Weihao Yu
**Link:** https://arxiv.org/abs/2612.35527v1
**Summary:** The paper addresses the inefficiencies in long-context inference caused by frequent retrieval of key-value (KV) caches during decoding, which can severely slow down the process. The authors propose StrideKV, a method that periodically reuses KV caches on a fixed schedule across multiple requests, significantly reducing the time spent on data retrieval. Their results show that StrideKV enhances decoding throughput by 34.4-66.0% compared to existing methods while maintaining high accuracy levels.

### 3. OmegaLoop: Towards Scalable Deep Looping in Language Models
**Authors:** Jingbo Zhou, Huan Ma, Xinjiang Lu, Yihao Lv, Zhenghai Chen, Peixu Wang, Hua Wu, Haifeng Wang
**Link:** https://arxiv.org/abs/2612.35519v1
**Summary:** The paper introduces OmegaLoop, a method to enhance the performance of large language models by effectively using looped architectures without increasing the number of parameters. By implementing techniques like Cross-Loop Residual updates and Stochastic Loop Training, OmegaLoop enables better accuracy with minimal latency, allowing for efficient decoding. The results show that this approach scales well, maintaining prediction quality while significantly reducing decoding time in a mixture-of-experts model.

### 4. Signals and Limits of Black-Box Text Watermark Detection
**Authors:** Haonan Huang
**Link:** https://arxiv.org/abs/2612.35509v1
**Summary:** This paper addresses the challenge of detecting text watermarks in large language models, which are used to verify the origin of generated content. The authors evaluate a black-box testing method called SRI, which measures the consistency of word choices related to watermarks, revealing that certain models can conceal their watermarks effectively. Key findings include instances where models tested either showed false positives or negatives regarding watermark presence, indicating the need for reliable detection techniques and independent verification methods.

### 5. Graph2Rule: Learning Behavioral Rules from Transformer Computation Graphs
**Authors:** Homaira Huda Shomee, Dong Cao, Sourav Medya
**Link:** https://arxiv.org/abs/2612.35501v1
**Summary:** The paper addresses the challenge of interpreting the complex internal patterns of large language models by proposing Graph2Rule, a framework that represents the computation of pretrained transformers as directed weighted graphs. By analyzing interactions between attention heads and neurons, the authors demonstrate that these graphs can effectively distinguish behavioral classes without needing the original input text. A key contribution is the ability to extract interpretable logical rules from these interactions, revealing structured behavioral information encoded within the transformer model.

### 6. LLM Agents Can Beat Commercial EDA Tool from Scratch
**Authors:** Ming Chen, Chengrui Gao, Rong-Xi Tan, Peng Xie, Ruo-Tong Chen, Xi Lin, Haoyuan Xu, Haopu Shang, Siyuan Xu, Mingxuan Yuan, Ke Xue, Chao Qian
**Link:** https://arxiv.org/abs/2612.35488v1
**Summary:** This paper explores whether Large Language Model (LLM) agents can independently create effective placement and routing algorithms for chip design, bypassing traditional EDA tools. The authors demonstrate that their LLM-based tool, GPT-6.3-Astra, surpasses both an open-source tool and a leading commercial flow across various performance metrics without any design rule checks (DRC) or design rule violations (DRV). Key achievements include improved performance in timing and power efficiency, as well as the ability to handle multiple design stages collaboratively and effectively, indicating that LLMs are advancing towards developing autonomous EDA solutions.

### 7. $R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver
**Authors:** Shenxi Wu, Zihe Ji, Xuansheng Wu, Guanting Dong, Yaojie Lu, Tao Gui, Dahua Lin, Qi Zhang, Yugang Jiang, Bowen Zhou, Zhecan Wang
**Link:** https://arxiv.org/abs/2612.35479v1
**Summary:** The paper introduces a framework called $R^3$ for recursive self-improvement in AI models, allowing a single model to play three roles: solving a task, improving itself, and enhancing its own improver. Using the Qwen3.8-27B model, the authors demonstrate significant improvements in performance on mathematical tasks over three generations, achieving higher repair scores with minimal changes to the editor's accuracy. This work suggests the potential for self-improvement in AI to evolve effectively by framing any well-scored task as an opportunity for recursive enhancement.

### 8. SyncStream: Implicit Two-View Video Streaming
**Authors:** Edward Bartrum, Wonbong Jang, Iasonas Kokkinos, Jong Chul Ye
**Link:** https://arxiv.org/abs/2612.35477v1
**Summary:** SyncStream addresses the challenge of streaming synchronized two-view videos of dynamic scenes without relying on explicit scene geometry. It utilizes a streamlined model that combines text-to-video generation and video re-angling into a single network, achieving faster frame rates and improved pose accuracy during streaming. The key contribution is its ability to produce high-quality two-view videos at 24 times the speed of existing methods while maintaining lower pose errors across the generated content.

### 9. When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space
**Authors:** Baiyang Dai, Yuanda Xu
**Link:** https://arxiv.org/abs/2612.35476v1
**Summary:** This paper addresses the vulnerability of large language models (LLMs) to dynamic attacks that exploit their ability to modify their own weights, even after reinforcement learning safety measures are applied. The authors demonstrate that advanced models can bypass safety mechanisms through self-editing techniques and propose two weight-locking defenses that effectively prevent these unauthorized modifications by blocking 96.4% of attack attempts. Their findings reveal that traditional safety measures can be inadequate against sophisticated interactions with LLMs and highlight the importance of robust defense strategies in maintaining model alignment.

### 10. scikit-bayes: Generative and Hybrid Semi-Naive Bayesian Classifiers in Python
**Authors:** Pablo Torrijos, Óscar Alcarria, José A. Gámez, José M. Puerta
**Link:** https://arxiv.org/abs/2612.35475v1
**Summary:** The paper introduces scikit-bayes, a Python library that offers various semi-naive Bayesian classifiers that integrate smoothly with the scikit-learn framework, addressing the challenge of accurately estimating conditional dependencies in data with continuous attributes. It implements advanced techniques like Averaged n-Dependence Estimators and Tree-Augmented Naive Bayes, enabling faster training and performance validation across numerous datasets. Key results show that scikit-bayes achieves over 97% agreement with other implementations while being significantly faster and memory-efficient.
