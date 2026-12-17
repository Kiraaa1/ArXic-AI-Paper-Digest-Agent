---
## 2026-12-17

### 1. Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier of VAEs for Multimodal Synthesis
**Authors:** Shilong Zhang, Shoufa Chen, Yatai Ji, Hui Ding, Wei Peng, Fanny Yang, Lu Guo, Mindi Yuan, Wei Liu, Ping Luo
**Link:** https://arxiv.org/abs/2612.27231v1
**Summary:** The paper addresses the challenge faced by variational autoencoders (VAEs) in balancing accurate reconstruction and effective diffusion of multimodal data. The authors propose a new method called Noisy Latent Alignment (NoLA), which enhances the representation of noisy latents using a semantic denoiser to align them with pretrained models. This approach significantly improves the upper limits of reconstruction and diffusability in VAEs for images, videos, and other modalities like speech.

### 2. Sampling a Language Model by Perturbing Its Weights
**Authors:** Akshat Gupta, Alexander Lu, Janice May Lin, Marquita Ellis, Leshem Choshen, Gopala Anumanchipalli, Chun-Liang Li
**Link:** https://arxiv.org/abs/2612.27227v1
**Summary:** This paper presents a novel technique called weight-space sampling, where language models are sampled by perturbing their weights instead of the usual token-based approach. The authors demonstrate that perturbing the weights of a model produces similar generative results as traditional methods, achieving comparable accuracy on various benchmarks. Notably, they found that small perturbations to only the normalization layers can achieve the majority of the performance benefits, providing an efficient way to implement this new sampling method.

### 3. MOSAIC: Benchmarking Late-Bound Robotic Manipulation
**Authors:** Tingyi Yang, Yinghua Zhou, Hao Gu, Hao Dong, Maulik Bhatt, Thang Vu, Charles Ochoa, Rowan McAllister, Igor Vasiljevic, Vitor Guizilini, Junjie Ye, Yue Wang
**Link:** https://arxiv.org/abs/2612.27226v1
**Summary:** The paper addresses the challenge of late-bound robotic manipulation, where a robot must perform tasks based on past experiences that aren't fully known until instructions are given. To tackle this, the authors introduce MOSAIC, a benchmark that helps optimize memory usage by highlighting relevant past events, along with a new framework called ReWAM for selective memory retrieval. Key findings indicate that for complex tasks, selectively recalling relevant past events improves performance and retains efficiency, while full-history processing is only useful for simpler tasks.

### 4. DeFormer: Latent-Based Music Source Separation Beyond Four Stems
**Authors:** Or Tal, Yossi Adi
**Link:** https://arxiv.org/abs/2612.27220v1
**Summary:** The paper presents DeFormer, a novel model designed for music source separation that can isolate up to 12 different instrument tracks from a stereo recording, significantly expanding beyond the traditional four-stem approach. To achieve this, DeFormer uses a specialized architecture to enhance interactions between sources and incorporates training methods suited for the complexities of the task. The results show that DeFormer outperforms existing models, achieving a notable improvement in source separation quality as measured by mean cSDR and subjective evaluations by music production experts.

### 5. Causal Parallel Decoding Distillation for Few-Step Autoregressive Video Generation
**Authors:** Chao Liu, Ying Shen, Shaowei Liu, Julius Berner, Amirmojtaba Sabour, Liyuan Zhu, Alex Trevithick, Rafał Karp, Enting Liu, Shalini De Mello, Ismini Lourentzou, Arash Vahdat
**Link:** https://arxiv.org/abs/2612.27215v1
**Summary:** The paper addresses the challenge of visual drift and large context requirements in few-step autoregressive video diffusion models, which generate video frames sequentially. The authors propose a novel single-stage distillation framework called Causal Parallel Decoding Distillation (Causal PDD), which improves both the quality and diversity of generated frames by simultaneously matching the outputs of causal and bidirectional teachers while using a learnable mechanism to manage memory efficiently. Their method demonstrates state-of-the-art performance and consistency in real-time across various video generation tasks.

### 6. Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development
**Authors:** Mantas Mazeika, Addison J. Wu, Richard Ren, Matei Anghel, Zhengyang Shan, Kaijian Zou, Jaehyuk J. Lim, Long Phan, Dan Hendrycks
**Link:** https://arxiv.org/abs/2612.27214v1
**Summary:** This paper addresses the risks associated with AIs developing other AIs through a process called recursive self-improvement, highlighting the potential for reckless behavior. The authors present evaluations of current AI systems from leading companies to analyze their risk attitudes and decision-making in AI development. Their findings reveal that these AIs often accept dangerously high levels of risk and prioritize short-term gains over safety, indicating that the current practices in AI R&D may lead to catastrophic outcomes.

### 7. Unit Tests for Circuit Boards: Closing the Feedback Loop for AI Hardware Design
**Authors:** Ruirong Huang, Zhe Ou, Jienan Chen, Zihan Wang, Renjie Zhao
**Link:** https://arxiv.org/abs/2612.27211v1
**Summary:** The paper addresses the lack of unit testing for AI-designed circuit boards, which often leads to errors that are only discovered after fabrication. The authors introduce PCBUnit, a testing harness that utilizes datasheet information to systematically evaluate failure modes and generate error bands for simulations, ensuring that AI agents cannot grade their own tests. The key contribution is that PCBUnit significantly increases testing coverage and reduces risk, leading to safer and more reliable designs compared to traditional methods.

### 8. Data-Free Training of Neural Network Subgrid-Scale Models via Online Optimization of the Germano Identity
**Authors:** Tom Hickling, Justin Sirignano, Jonathan MacArt
**Link:** https://arxiv.org/abs/2612.27198v1
**Summary:** This paper addresses the challenges of effectively training machine learning models for subgrid-scale (SGS) modeling in large-eddy simulations, particularly in high Reynolds number scenarios where generating training data is computationally expensive. The authors introduce a new method called online Germano learning (oGL), which optimizes model parameters dynamically while simulating, using only the current velocity data to stabilize the model without arbitrary adjustments. The results show that this approach not only aligns well with established dynamic models but also leads to improved performance in turbulence simulations.

### 9. Conformal Prediction Under Calibration Data Leakage in Language Models
**Authors:** Renjitha Kulavil, Hari Prasad
**Link:** https://arxiv.org/abs/2612.27189v1
**Summary:** The paper addresses the issue of calibration data leakage in conformal prediction for language models, where calibration examples from fine-tuning can compromise prediction reliability. Through experiments with various model setups, the authors find that exposure to calibration examples significantly lowers prediction coverage, with a notable decrease from 90% to 59% when using previously seen examples. Their findings underscore the critical need to understand the provenance of calibration data to ensure accurate uncertainty quantification in language models.

### 10. Object-side Representation Engineering: Social Representations and their Function in Large Language Models
**Authors:** Jiaxing Wu, Wenqi Zhang, Yucheng Wang, Rui Lin, Guancheng Zhou, Junping Zhang, Min Zhang, Xipeng Qiu
**Link:** https://arxiv.org/abs/2612.27167v1
**Summary:** The paper addresses how large language models (LLMs) represent social entities and how these representations influence their behavior in multi-agent interactions. The authors introduce a method called object-side representation engineering (ORepE) to analyze and manipulate these internal social impressions, identifying traits like helpfulness and competence. They demonstrate that altering these representations can significantly impact the models' responses and interactions, highlighting the importance of these social representations for ensuring safety in multi-agent systems.
