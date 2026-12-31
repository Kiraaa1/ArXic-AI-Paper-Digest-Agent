---
## 2026-12-31

### 1. AnthroVLA: Towards Human-Like Whole-Body Intelligence
**Authors:** Xuchuan Chen, Zekun Qi, Yintianrun Zhang, Ruixi Yu, Dairu Liu, Luyang Niu, Yuxuan Wan, Weiheng Liu, Zekai Li, Chenghuai Lin, Yingsheng Zhang, Zhuo Cao, He Wang, Li Yi
**Link:** https://arxiv.org/abs/2612.49157v1
**Summary:** The paper presents AnthroVLA, a humanoid robot system designed to improve the smoothness and coordination of locomotion and manipulation, mimicking human-like whole-body intelligence. It uses a high-level policy to predict wrist and ankle movements based on human video data, and a tracker to generate natural motion for the rest of the body, allowing for continuous and fluid actions. The key result shows that AnthroVLA successfully completes loco-manipulation tasks with a high success rate of 82.5%, outperforming human teleoperation in terms of motion smoothness.

### 2. In-context calibration enables universal motor decoding across individuals, tasks and species
**Authors:** Mu Nan, Changmin Chen, Chenghan Xie, Yujie Sun, Yiheng Zhang, Chunfeng Song, Michael Häusser, Zhiguo Zhang, He Cui, Andrew F. Luo
**Link:** https://arxiv.org/abs/2612.49156v1
**Summary:** The paper addresses the challenge of adapting motor decoders to different individuals, tasks, and even species without the need for extensive fine-tuning. The authors introduce PANEA, a novel motor decoder that utilizes in-context estimation and population functional inversion to quickly adapt to new subjects using just a few calibration trials, achieving excellent generalization capabilities. Key results show that PANEA outperforms existing decoders in speed and accuracy, effectively predicting continuous movements across diverse scenarios, including novel macaques and human motor imagery.

### 3. Threat Protection Configuration for AI-Assisted Programming
**Authors:** Chao Zhang, Abe Davis
**Link:** https://arxiv.org/abs/2612.49152v1
**Summary:** The paper addresses the issue of programmers becoming overly reliant on AI coding assistants, which can diminish their understanding and judgment in software development. The authors developed a framework called Threat Protection Configurations (TPCs) that allows stakeholders to define threat models related to knowledge retention and implementation judgment, and connect these to protective measures. The research demonstrates that stakeholders can successfully use TPCs to articulate context-specific protections, although challenges related to circumventing safeguards and privacy remain.

### 4. Weight-Space 3D Object Localization on Real-World NeRFs
**Authors:** Azeez Abdikarim, Simon Matern, Olaf Hellwich
**Link:** https://arxiv.org/abs/2612.49149v1
**Summary:** The paper addresses the challenge of localizing 3D objects in real-world scenes using a fast and efficient method based on weight-space learning. By leveraging a triplane-based neural radiance field (Tri-MipRF), the authors developed a model that predicts 3D bounding boxes directly from the stored feature planes, achieving a mean 3D Intersection over Union (IoU) of 0.301 on test scenes with a significantly faster speed compared to traditional render-and-detect methods. This work demonstrates a tradeoff between rapid localization using feature planes and improved accuracy through rendered views.

### 5. Steering and certified editing with nearest prototypes
**Authors:** Akshay Balsubramani
**Link:** https://arxiv.org/abs/2612.49148v1
**Summary:** The paper addresses the challenge of editing specific facts in language models without inadvertently altering other related predictions. The authors propose a method using stored points, or prototypes, in the representation space to guide edits so that only relevant outputs are changed, while ensuring that others remain stable. Their approach demonstrates high effectiveness, with the Llama-3-8B-Instruct model favoring the new answers in 96% of rephrased questions, while maintaining most of the model's original performance.

### 6. Loocas: a skillful small looped neural network for global weather forecasting
**Authors:** Zhanxiang Hua, Chengqian Ma
**Link:** https://arxiv.org/abs/2612.49145v1
**Summary:** The paper presents Loocas, a compact neural network model designed for global weather forecasting that utilizes a looped architecture to enhance depth without significantly increasing parameters. By reusing a small number of transformer and convolutional blocks across multiple passes, Loocas achieves greater accuracy and efficiency, outperforming traditional operational forecasting models in accuracy metrics like CRPS and RMSE. It stands out as a high-performance solution that generates forecasts quickly while maintaining a small parameter count.

### 7. Evaluating Compression Techniques for 3D Gaussian Splatting-based Immersive Scene Streaming over 5G/B5G Networks
**Authors:** Jhojan Asdrubal Orozco Mompotes, Andres Felipe Muñoz Prado, Daniela Andrea Diaz Medina, Carlos Hernan Tobar Arteaga
**Link:** https://arxiv.org/abs/2612.49141v1
**Summary:** This paper addresses the challenge of efficiently streaming immersive 3D scenes over 5G/B5G networks, which often struggle with high data volumes and strict real-time requirements. The authors evaluate different compression-aware delivery strategies for Gaussian-based scene representations, comparing compact model delivery to expanded sequences of reconstructed data. They find that using compact representations significantly improves transmission efficiency, reducing delays and interruptions, highlighting the need for careful consideration of compression in scene streaming setups.

### 8. FocusBranch 2: Fast Few-Pixel Robustness Verification on GPUs
**Authors:** Renwei Deng, Yang He, Linyi Li
**Link:** https://arxiv.org/abs/2612.49125v1
**Summary:** FocusBranch 2 addresses the challenge of verifying the robustness of image classifiers against small pixel perturbations, which can drastically change their predictions. By re-engineering the verification process to leverage GPU acceleration and efficient algorithms, it significantly speeds up the verification compared to its predecessor, completing the task 8.2 times faster and resolving a majority of previously unresolved instances.

### 9. Optimizing Differentially Private Inference for Heterogeneous Data Partitions
**Authors:** M. Amin Rahimian, Marios Papachristou, Yuxin Liu
**Link:** https://arxiv.org/abs/2612.49124v1
**Summary:** This paper addresses the challenge of conducting hypothesis testing and mean estimation under differential privacy for data that is partitioned across multiple centers, where pooling of data is not allowed. The authors optimize local asymptotic power by determining the ideal transformations and weights for the privatized statistics, finding that the optimal approach involves clipping observations at threshold levels unique to each center. A significant contribution is the establishment of the minimax mean-squared error rate for various estimators, highlighting how even distribution of observations across centers maximizes privacy-preserving accuracy.

### 10. An Optimal Memory Lower Bound for Learning Parity with Noise
**Authors:** Alexander A. Sherstov, Andrey A. Storozhenko
**Link:** https://arxiv.org/abs/2612.49123v1
**Summary:** The paper addresses the problem of learning an unknown binary vector from noisy linear equations, improving upon previous memory lower bounds established for this task. The authors prove that any learner must use at least \(Ω(n^2/ε^2)\) bits of memory to recover the vector with high confidence, confirming a conjecture from prior work. Additionally, they extend their findings to a broader class of problems involving arbitrary matrices, yielding optimal bounds on memory requirements for learning under noise conditions.
