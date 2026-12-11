---
## 2026-12-11

### 1. Generative Clustering of Irregularly Sampled Time Series with Latent ODEs
**Authors:** Chao Han, Stefanos Ioannou, Felix Breach, Zoe Kourtzi, Eleni Vasilaki
**Link:** https://arxiv.org/abs/2612.16129v1
**Summary:** The paper addresses the challenge of clustering irregularly sampled time series data, which often suffers from noise and variable lengths. The authors introduce a generative model called Latent Ordinary Differential Equation with Gaussian Mixture (L-ODE-GM) that combines continuous-time dynamics with a clustering framework. Their experiments show that L-ODE-GM significantly outperforms traditional methods in both clustering accuracy and data reconstruction, even with sparse sampling and noise, and also provides a reliable method for selecting the number of clusters in an unsupervised manner.

### 2. Nearly Optimal Regret for Decentralized Online Riemannian Optimization
**Authors:** Ruixu Hu, Hao Qiu, Wenying Xu
**Link:** https://arxiv.org/abs/2612.16122v1
**Summary:** The paper addresses the challenge of decentralized online optimization on Hadamard manifolds, focusing on improving regret bounds for learning problems with non-Euclidean structures. The authors introduce a new algorithm, Decentralized Manifold Implicit Online Gradient Descent (DMI-OGD), which achieves significantly better regret bounds that are independent of curvature for geodesically convex losses. Furthermore, they present an accelerated version, ADM-FTRL, which enhances network efficiency and matches known lower bounds for Euclidean scenarios, thus demonstrating that better performance can be achieved without relying on curvature or heavy dependence on network parameters.

### 3. Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective
**Authors:** Anran Xu, Lindsey J. Heagy, Kamran Karimi, Doug Schouten
**Link:** https://arxiv.org/abs/2612.16121v1
**Summary:** The paper addresses the challenge of improving geophysical inversion using neural network reparameterization methods, which enhance implicit regularization during optimization. By analyzing how learning rates and positional encoding affect the learning process, the authors show that higher learning rates can lead to flatter optimization minima and sharper recovered boundaries in models. Their findings highlight the significance of two-phase learning in effectively escaping sharp loss regions, thus improving the convergence and quality of geophysical models.

### 4. EpiParamAgent: Automating Systematic Reviews of Epidemiological Parameters
**Authors:** Haoyang Yan, Zengyang Shao, Yuan Bai, Dong Li, Guanhua Chen, Eric HY Lau, Petter Holme, Zhen Wang, Yanqing Hu, Benjamin J. Cowling, Jay Pan, Shuyue Hu, Zhanwei Du
**Link:** https://arxiv.org/abs/2612.16120v1
**Summary:** The paper presents EpiParamAgent, an automated system that streamlines the labor-intensive process of conducting systematic reviews of epidemiological parameters, which are crucial for public health decision-making during outbreaks. By using a large language model, EpiParamAgent quickly processes and synthesizes data from research articles, producing estimates that closely match those from traditional reviews, significantly reducing the time and effort involved. The results demonstrate its potential to improve the efficiency and accuracy of evidence synthesis in epidemiology.

### 5. BRAVER: Animating RGB References into Reusable RGBA Videos
**Authors:** Mingwei Li, Shuning Chang, Yi Yang
**Link:** https://arxiv.org/abs/2612.16112v1
**Summary:** The paper presents BRAVER, a novel framework for generating reusable RGBA animations from RGB references without needing separate input mattes. It achieves this by integrating advanced techniques for alpha transparency and preserving foreground details, resulting in significant improvements in output quality compared to existing methods. Notably, BRAVER reduces edge defects and background leakage, demonstrating superior performance in text- and image-conditioned tasks.

### 6. Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution
**Authors:** Meiling Li, Pietro Bongini, Kai Zeng, Zhenxing Qian, Xinpeng Zhang, Benedetta Tondi, Mauro Barni
**Link:** https://arxiv.org/abs/2612.16110v1
**Summary:** The paper addresses the challenge of identifying the source of synthetic images while accounting for hierarchical relationships among generators, particularly when unseen instances or families are involved. It introduces a new benchmark, HieraSIA-Bench, which allows for a nuanced evaluation of source attribution by distinguishing between known instances, unseen instances within known families, and unseen families within known paradigms. Key findings indicate that high accuracy in identifying known sources does not translate to reliable attribution of unseen sources, highlighting the limitations of existing metrics in assessing hierarchical attribution effectiveness.

### 7. Language Denoising Objectives Extend the Value of Limited Data
**Authors:** Justin Lovelace, Christian Belardi, Srivatsa Kundurthy, Shriya Sudhakar, Kilian Q. Weinberger
**Link:** https://arxiv.org/abs/2612.16107v1
**Summary:** This paper addresses the issue of overfitting in causal language modeling when training data is limited and often repeated. The authors propose adding denoising objectives, like span masking, to the pretraining process, which helps mitigate overfitting significantly. They demonstrate that this approach allows models to train for more epochs on the same data and achieve better performance, ultimately enhancing their usefulness even in data-scarce scenarios.

### 8. Don't Waste Tokens: Relaxed Resampling Speculative Decoding (RRSD) for Autoregressive Image Generation
**Authors:** Juhyung Ha, Yu Wang, Frangil M Ramirez, David J Crandall
**Link:** https://arxiv.org/abs/2612.16102v1
**Summary:** The paper addresses the inefficiencies in autoregressive image generation, where existing speculative decoding methods stop too early after rejecting a token. The authors propose Relaxed Resampling Speculative Decoding (RRSD), which allows verification to continue by selecting visually similar replacement tokens from the target distribution without requiring exact sampling. Their approach significantly speeds up the generation process, achieving over six times faster decoding while maintaining or improving image quality on benchmark datasets.

### 9. ReTRY: Reusable Tree Representations Yielding Explanations across Interaction Orders and Indices
**Authors:** Ungsik Kim, Wooseung Kang, Sangmin Choi, Suwon Lee
**Link:** https://arxiv.org/abs/2612.16101v1
**Summary:** The paper addresses the inefficiency of existing methods for explaining tree ensembles, which often require redundant recalculations for different interaction indices and orders. The authors introduce ReTRY, a new approach that compiles computations into a reusable state to streamline the explanation process. The key contribution is that ReTRY not only reduces the need for repeated calculations but also allows for rapid responses to subsequent queries, achieving very fast query times after an initial setup.

### 10. CUPA: Direct Uplift Learning with LLM Counterfactual Profiles for Advertiser Rebate Allocation
**Authors:** Ke Chen, Kai Wang, Boning Xu, Yi Mao, Xin Zhu, Jie He, Zhangang Lin, Ching Law, Xiaosong Han
**Link:** https://arxiv.org/abs/2612.16098v1
**Summary:** The paper addresses the challenge of identifying advertisers whose behavior can be significantly influenced by budget-increase incentives, a less-studied area compared to consumer promotions. The authors introduce CUPA, a framework that leverages large language models (LLMs) to enhance uplift learning by predicting the likelihood of adoption and the effect of the incentive simultaneously. Key results show that CUPA outperforms traditional methods in prioritizing uplift and accurately estimating treatment effects, demonstrating its effectiveness with real-world advertiser data and a semi-synthetic benchmark.
