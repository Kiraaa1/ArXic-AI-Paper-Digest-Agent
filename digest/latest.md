---
## 2026-12-04

### 1. Agentic Geometric Perception
**Authors:** Seokju Cho, Chan Hee Song, Abhishek Badki, Hang Su, Bowen Wen, Ryo Hachiuma, Byung-Kwan Lee, Siyi Chen, Valts Blukis, Chiao-An Yang, Sifei Liu, Stan Birchfield, Jan Kautz, Seungryong Kim, Yu-Chiang Frank Wang, Min-Hung Chen
**Link:** https://arxiv.org/abs/2612.06322v1
**Summary:** The paper addresses the challenge of geometric perception, which involves accurately recovering 3D structure and motion from visual data. The authors introduce a novel approach called Agentic Geometric Perception, where an AI agent dynamically generates and executes tailored programs during inference, using a natural language task description and existing methods as tools. This approach significantly enhances accuracy, outperforming leading existing methods in most benchmark tasks, and provides insights into effective combinations of information for future developments in geometric perception.

### 2. Linear? Representation? Hypothesis?
**Authors:** Benjamin Heinzerling, Kentaro Inui
**Link:** https://arxiv.org/abs/2612.06321v1
**Summary:** The paper addresses ambiguities in the linear representation hypothesis (LRH) by organizing its various claims into seven distinct categories and establishing criteria for evaluating each. By examining number representations through experiments, the authors clarify when studies support similar conclusions or differ, finding that while linear decodability is generally backed by evidence, results on geometry and transfer are more mixed. Their framework aims to better contextualize existing findings and inform future experiments, suggesting broader applicability beyond just linearity.

### 3. Learning to Learn Experiential Knowledge
**Authors:** Tong Chen, Teng Xiao, Mohan Cao, Chuanyang Jin, Faeze Brahman, Akari Asai, Hannaneh Hajishirzi, Luke Zettlemoyer
**Link:** https://arxiv.org/abs/2612.06319v1
**Summary:** The paper addresses the challenge of enabling language models to improve their performance over time by effectively accumulating and reusing knowledge from previous tasks. The authors propose a novel method called NoteTaker, which uses a minimal memory update policy that allows models to determine what information to retain, training it through supervised fine-tuning followed by reinforcement learning. The key finding is that this approach significantly enhances performance on a series of tasks, achieving an average success rate increase from 33.6% to 53.8%, and demonstrates effective transferability to different tasks and settings.

### 4. LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration
**Authors:** Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang, Cheng-Kuan Lin, Yu-Chee Tseng, Yu-Lun Liu
**Link:** https://arxiv.org/abs/2612.06318v1
**Summary:** The paper presents LiteCa, a memory-efficient feature caching framework designed to accelerate Diffusion Transformers by reusing past intermediate features while minimizing cache memory usage. By leveraging the low-rank structure of Adaptive Layer Normalization parameters, LiteCa creates a compact cache that reduces memory requirements by 90-99% compared to traditional methods. This approach not only enhances inference speed but also improves generation quality, achieving state-of-the-art results in the process.

### 5. Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours
**Authors:** Jerry Xiong, Ying Shen, Ismini Lourentzou
**Link:** https://arxiv.org/abs/2612.06312v1
**Summary:** The paper addresses the high computational costs associated with training video diffusion models, which can limit research flexibility. The authors present WDDQ, an efficient training method for a world model in Minecraft, utilizing a compact latent autoencoder and a diffusion model that generates latent frames based on a masked predictor. Their approach significantly outperforms existing open-source models while training from scratch in under 50 GPU hours, without relying on pre-existing visual encoders or specific scene overfitting.

### 6. Sphere Encoders for One-Step Text-to-Image Generation
**Authors:** Ruchit Rawal, Menglin Jia, Kaiyu Yue, Tom Goldstein
**Link:** https://arxiv.org/abs/2612.06311v1
**Summary:** This paper addresses the challenge of generating high-quality images from text prompts in a fast, single-step process, without relying on complex multi-step diffusion models. The authors introduce sphere encoders that utilize a novel self-compression loss to improve single-pass image generation, achieving competitive results with a GenEval score of 0.82. Additionally, the model enables versatile zero-shot editing and manipulation of images, displaying robustness in various tasks like inpainting and spatial control.

### 7. Introspective Features for Failure Prediction in Vision-Language-Action Models
**Authors:** Ziyao Shangguan, Ann Song, Tesca Fitzgerald
**Link:** https://arxiv.org/abs/2612.06308v1
**Summary:** The paper addresses the challenge of predicting failures in vision-language-action models by focusing on internal signals during execution, which have been overlooked in previous methods. The authors introduce a new set of introspective features, called WAIT features, that capture critical relationships among attention weights and hidden states. Their approach demonstrates improved early and accurate failure prediction across various tasks compared to existing techniques.

### 8. Low-entanglement tensor-network reservoir computing with memory provided by width
**Authors:** Ryo Sakai, Kohei Suzuki
**Link:** https://arxiv.org/abs/2612.06309v1
**Summary:** The paper addresses the challenge of improving memory capacity in quantum reservoir computing by introducing a novel framework called the tensor-network reservoir computer (TNRC). It modifies how singular values are truncated during simulation to ensure the system retains information over time, thereby exhibiting the desired echo-state property. The key finding is that increasing the number of qubits in the TNRC enhances its memory capacity without requiring high levels of entanglement, outperforming traditional echo state networks in specific scenarios.

### 9. Multi-circuit learning of a differentiable noise model and its identifiability from Fisher information
**Authors:** Ryo Sakai, Yu Yamashiro
**Link:** https://arxiv.org/abs/2612.06305v1
**Summary:** This paper addresses the challenge of accurately modeling noise in quantum circuits, which is typically underdetermined when analyzing single circuits. The authors propose a multi-circuit learning approach that utilizes a differentiable noise model to simultaneously derive a generic Markovian noise description from multiple circuit configurations. The key finding is that this multi-circuit model outperforms single-circuit models in predicting outcomes, demonstrating significantly improved accuracy in characterizing noise, particularly in larger circuits.

### 10. MINDI: The Missing Instance Dimension in Visual Foundation Models
**Authors:** Florent Chiaroni, Ola Ahmad
**Link:** https://arxiv.org/abs/2612.06304v1
**Summary:** The paper addresses the challenge of distinguishing individual objects in visual foundation models, which struggle with instance-level discrimination, especially among similar categories. The authors propose MINDI, a framework that integrates category-agnostic instance discrimination directly into the model's architecture while maintaining its semantic representation capabilities. Key results show that MINDI significantly enhances instance separability, enabling effective instance segmentation without the need for additional decoders, demonstrating a substantial improvement in performance on several benchmarks, particularly with unseen categories.
