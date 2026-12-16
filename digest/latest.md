---
## 2026-12-16

### 1. ReSight: Agentic Tracking for Referring Video Object Segmentation
**Authors:** Ardalan Aryashad, Parsa Razmara, Tina Khezresmaeilzadeh, Sajjad Ghiasvand, Seyedarmin Azizi
**Link:** https://arxiv.org/abs/2612.25148v1
**Summary:** The paper addresses the challenge of referring video object segmentation, which involves tracking an object based on a verbal description throughout a video, despite potential distractions and changes. The authors propose a novel agentic framework that leverages a multimodal large language model to adaptively track and reconsider the target object as the video progresses, using both current observations and a memory system to inform its decisions. The framework achieves notable performance improvements on several benchmarks, highlighting the importance of dynamic reassessment in tracking accuracy.

### 2. PokeBot: Physics-Ready Digital Twins from a Phone and a Poke
**Authors:** Yuze Cai, Zehao Wen, Justin Ely, Tuhin Basu, Yash Jangir, Homanga Bharadhwaj
**Link:** https://arxiv.org/abs/2612.25144v1
**Summary:** PokeBot addresses the challenge of accurately capturing the physical properties of objects for simulations, which traditional visual reconstruction methods fail to do. It combines human-driven pushes using a simple force probe and a smartphone's LiDAR capabilities to gather both geometric and interaction data. The key result is that PokeBot significantly improves the accuracy of motion predictions for object interactions and successfully transfers these insights to real robotic applications, achieving a notable reduction in prediction error.

### 3. SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards
**Authors:** Viet Nguyen, Chi Tran, Anh Nguyen, Vishal M. Patel
**Link:** https://arxiv.org/abs/2612.25141v1
**Summary:** The paper addresses the challenge of enhancing safety in unified multimodal models (UMMs) that combine understanding and image generation without sacrificing utility. The authors propose SafeUMM, a framework that employs learned prompt refinement and carefully designed rewards to ensure harmful requests are rewritten into safer alternatives, while maintaining the quality of benign prompts. Experimental results demonstrate that SafeUMM effectively improves safety in both understanding and generation while preserving overall model performance.

### 4. BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget
**Authors:** Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo, Gertjan J. Burghouts, Cees G. M. Snoek
**Link:** https://arxiv.org/abs/2612.25139v1
**Summary:** The paper addresses the high computation costs associated with Diffusion Transformers (DiTs) during sampling by proposing BanDiT, a method that enables adaptive pruning of a frozen DiT without needing to retrain the entire network for different sparsity levels. BanDiT evaluates and removes the least impactful components of the network, allowing it to operate efficiently at various sparsity levels while maintaining high-quality outputs. The results show that this approach significantly improves performance, achieving near-dense quality with a 40% reduction in computation, outperforming traditional pruning methods.

### 5. The Case for Machine Cognition
**Authors:** Adrian de Wynter, Mervat Abassy, Dominika Agnieszka Długosz, Xiangjue Dong, Karolina Drożdż, Anubhav Jangra, Jiseon Kim, Wei Li, Afra Mashhadi, Trung V. Phan, Kunal Samanta, Sunayana Samavedam, Tangming Yuan
**Link:** https://arxiv.org/abs/2612.25135v1
**Summary:** The paper argues for the establishment of "machine cognition" as a distinct branch of cognitive science that studies the cognitive processes behind the behaviors of learned artificial systems. It highlights the need for standardized methods and frameworks, suggesting a unified approach that incorporates both machine characteristics and insights from various fields, to facilitate clearer comparisons and interpretations of research findings. The authors propose a set of guiding principles and an agenda for future research to better understand how these systems think and act.

### 6. Training for Track & Field: A Benchmark of Machine-Learning-Based Track Finders in High-Luminosity LHC Conditions
**Authors:** Benjamin Huth, Daniel Murnane
**Link:** https://arxiv.org/abs/2612.25133v1
**Summary:** This paper addresses the challenge of accurately reconstructing particle tracks in high-luminosity conditions of the Large Hadron Collider (LHC) using machine learning techniques. The authors compare the performance of graph neural networks (GNNs) and transformers against traditional combinatorial Kalman filter tracks, evaluating multiple configurations. They find that a specific configuration of MaskFormers achieves the highest efficiency of 93.31% in track reconstruction, outpacing both GNN and CKF methods, and they have made the code and models available for further research.

### 7. Hearing Notes, Missing Melodies: Why Frontier Audio Models Need Relational Pitch Geometry
**Authors:** Haochen Luo Qi Liu
**Link:** https://arxiv.org/abs/2612.25128v1
**Summary:** The paper addresses the limitation of audio language models in understanding relative pitch, which is crucial for identifying melodies and harmonies, by introducing a method called Pitch-RoPE. This approach applies rotary position embeddings to pitch, improving the model's ability to recognize musical intervals and chords while making it invariant to pitch transposition. The key result shows significant performance improvements, with the model achieving a relative-pitch score increase from 36.3% to 51.9%, demonstrating enhanced understanding of music compared to previous models.

### 8. RoboRSIBench: Benchmarking Recursive Self-Improvement in Embodied Agents
**Authors:** Weiye Hu, Baijun Chen, Zhangzheng Tu, Chen Jing, Zeming Yang, Zihuan Peng, Zanxin Chen, Yuhao Wang, Shengfang Zhai, Zihan Yang, Jiaheng Zhang, Mingyu Ding, Weinan Zhang, Xiaokang Yang, Yao Mu
**Link:** https://arxiv.org/abs/2612.25122v1
**Summary:** The paper introduces RoboRSIBench, a benchmarking framework designed to evaluate recursive self-improvement (RSI) in embodied agents, addressing the challenge of distinguishing between genuine skill development and task-specific overfitting. It features a set of 30 dynamic tasks organized by complexity and incorporates a structured protocol for practice and evaluation. The findings demonstrate how different practice strategies can lead to either reusable skills or limited expertise, helping researchers understand the conditions under which agents truly improve.

### 9. NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks
**Authors:** Borun Shi, Alfred Clemedtson
**Link:** https://arxiv.org/abs/2612.25112v1
**Summary:** The paper presents NeoGFM, a transformer-based model designed to effectively address predictive tasks on nodes and edges within graph structures, which often face limitations with traditional methods. By utilizing a novel graph prior generating scheme to train the model on diverse synthetic graphs, NeoGFM achieves superior performance across 41 real-world datasets compared to classical algorithms and existing graph neural networks, while also ensuring faster inference times and reduced memory usage. The authors have made their code and model weights publicly available.

### 10. Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking
**Authors:** Yuxin Wu, Hongteng Xu
**Link:** https://arxiv.org/abs/2612.25108v1
**Summary:** The paper addresses the problem of task oblivion in continual model merging, where the performance on earlier tasks deteriorates as new task-specific models are added. The authors propose a method called Streaming Subspace Tracking (SST), which maintains a shared representation of task information and updates it efficiently as new models are merged. Their approach demonstrates a significant improvement in preserving early task performance compared to existing methods.
