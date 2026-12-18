---
## 2026-12-18

### 1. On Post-Hoc Dimensionality Reduction of Text Embeddings
**Authors:** Konstantinos Kalyfommatos, Andrianos Michail, Marius Huber, Bill Psomas, Simon Clematide, Juri Opitz
**Link:** https://arxiv.org/abs/2612.29450v1
**Summary:** The paper addresses the issue of high dimensionality in text embeddings, which poses challenges for storage and efficiency in various natural language processing tasks. It presents a systematic analysis of different post-hoc dimensionality reduction methods, introducing a new approach called GeoPres that effectively preserves spatial relationships. The key finding is that GeoPres significantly outperforms existing methods, providing practical recommendations for selecting efficient techniques for compressing text embeddings.

### 2. Self-Sparsifying Representations in Joint-Embedding Predictive Architectures
**Authors:** Shravan Venkatraman, Abdelrahman Shaker, Rao Muhammad Anwer, Salman Khan, Fahad Khan
**Link:** https://arxiv.org/abs/2612.29447v1
**Summary:** The paper addresses the challenge of optimizing representation sparsity in joint-embedding predictive architectures (JEPA), which often suffer performance degradation at high sparsity levels. The authors introduce S$^2$-JEPA, a self-sparsifying approach that dynamically adjusts sparsity and optimization throughout training without requiring labels, resulting in significant accuracy improvements compared to fixed-sparse training. Key results demonstrate that S$^2$-JEPA achieves better performance on several benchmark datasets while using minimal storage and enabling faster searches.

### 3. Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring
**Authors:** Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan
**Link:** https://arxiv.org/abs/2612.29444v1
**Summary:** The paper addresses the challenge of reducing the computational expense of video world models that require lengthy neural evaluations. It presents the Defect-Adaptive Reanchoring Controller (DARC), which optimally reuses outputs from previous evaluations to predict future results without incurring additional computations when skipping evaluations. The key contribution is that DARC achieves significant speed and energy efficiency improvements—up to 3.0 times faster and 70% lower energy consumption—compared to existing caching methods, while maintaining high output quality across various benchmarks.

### 4. Joint Discrete Diffusion
**Authors:** Andreas Bjerregaard, Ole Winther
**Link:** https://arxiv.org/abs/2612.29437v1
**Summary:** The paper addresses the challenge of generating high-quality tokens in parallel using discrete diffusion language models, which often suffer from poor quality at low sampling steps. The authors propose a method called joint discrete diffusion (JoDD), which combines a conditional random field with a diffusion model to better capture token dependencies and optimize sampling efficiency. Their approach yields significant improvements, achieving faster processing times and better performance in generating coherent text compared to existing models, especially in complex tasks like math and code generation.

### 5. Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes
**Authors:** Zehao Chen, Guojun Liu
**Link:** https://arxiv.org/abs/2612.29435v1
**Summary:** The paper addresses the challenge of accurately modeling visual tokens by estimating bit dependencies among them. The authors propose the WalshDeg2 model, which enhances a learned product distribution using squared Walsh amplitudes and enables efficient sampling for bit autoregression across multiple channels. Key results show that this model recovers significantly more information than independent bit modeling and achieves faster image generation compared to standard diffusion methods, while maintaining competitive quality.

### 6. Hybrid Analytic Differentiability for Physics Simulation
**Authors:** Eliot Xing, Eric Heiden, Miles Macklin
**Link:** https://arxiv.org/abs/2612.29429v1
**Summary:** The paper addresses the challenge of obtaining stable gradients for differentiable physics simulations, particularly using MuJoCo, which struggles with memory costs and modifications when differentiating its solver's output. The authors propose a novel method called hybrid analytic differentiability, which combines implicit differentiation, auto-differentiation, and custom analytic derivatives to compute gradients efficiently without altering the forward dynamics. Their results show significant improvements in gradient stability and memory efficiency when applied to various tasks in physics simulation, including trajectory optimization and system identification.

### 7. FrontierCutBench: Benchmarking AI Agents for Professional Video Editing and Creation
**Authors:** Qingle Liu, Chunyu Liu, Wenyi Li, Deyao Hong, Yong Yan, Kaicheng Yang, Kaituo Feng, Mingju Gao, Zheng Jiang, Yizhe Chi, Youjie Zheng, Zhikai Wang, Jinxi Li, Cheng Qian, Shulin Tian, Bingxiang He, Xiangyang Wang, Lang Feng, Siqi Zhong, Qiran Liu, Calvin Xiao, Kaisen Yang, Huan-ang Gao
**Link:** https://arxiv.org/abs/2612.29424v1
**Summary:** The paper presents FrontierCutBench, a comprehensive benchmark designed to evaluate AI agents in professional video editing by encompassing a wide range of real-world tasks. It categorizes tasks into three tiers based on determinacy, allowing for a nuanced assessment of agent performance across various editing demands. Key findings reveal that while current AI systems like Manus 2.0 and GPT-6.3-astra excel in specific areas, none achieve high overall scores, with challenges in precise editing and narrative control identified as major hurdles.

### 8. Tokens Where it Matters: Surprise-Driven Adaptive Tokenization for 3D Masked Autoencoding
**Authors:** Tommaso Galliena, Austin T. Wang, Angel X. Chang
**Link:** https://arxiv.org/abs/2612.29421v1
**Summary:** The paper addresses the issue of fixed tokenization methods in 3D point cloud encoders that do not adapt to the complexity of the scene content. It introduces ATOM (Adaptive TOkens for Masked autoencoders), a method that learns to create tokens based on the scene's details, allowing for efficient representation by focusing token placement where it's most needed. The key result shows that ATOM achieves competitive performance on tasks like segmentation and visual grounding while using significantly fewer tokens and computational resources compared to previous methods.

### 9. Executable annotations of SAE features
**Authors:** Aditya N. Singh
**Link:** https://arxiv.org/abs/2612.29416v1
**Summary:** This paper addresses the challenge of accurately annotating sparse autoencoder (SAE) features, which are often misrepresented by large language models (LLMs). The authors propose a method that utilizes monotone linear threshold functions to learn Boolean functions over the features' context, achieving higher accuracy in identifying these features. The key contribution is that their approach significantly outperforms LLM descriptions in annotation quality, with annotations for 147,000 features completed efficiently on standard computational resources.

### 10. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models
**Authors:** Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
**Link:** https://arxiv.org/abs/2612.29415v1
**Summary:** The paper addresses the challenge of cache management in full-duplex speech models, which continuously accumulate memory even during silence. The authors introduce DuplexKV, a lightweight gating mechanism that optimally manages key-value cache eviction while considering the importance of tokens based on their content and source. The key result is that DuplexKV, enhanced with Judged Eviction Tuning, significantly improves the model's ability to respond to user interruptions, achieving the highest performance among existing eviction methods, especially in longer conversations.
