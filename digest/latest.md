---
## 2026-12-21

### 1. CaRP: Confidence and Reliability in Parsing
**Authors:** Morgan Fung, Mohammed Wazir Adain, Ritvik Pandey
**Link:** https://arxiv.org/abs/2612.31361v1
**Summary:** The paper addresses the issue of inaccurate predictions in document parsing, where high overall accuracy can mask individual errors. The authors introduce a benchmark called CaRP to evaluate how well confidence scores reflect the reliability of parsing predictions at both word and block levels. Their analysis of different parsing systems revealed significant discrepancies in error detection, highlighting that current confidence thresholds often fail to identify a substantial number of actual errors.

### 2. WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion
**Authors:** Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou
**Link:** https://arxiv.org/abs/2612.31360v1
**Summary:** The paper addresses the challenge of completing missing content in images using reference views of the same scene, which typically require specific optimization for each scene. The authors propose WEAVE, a flexible framework that utilizes predicted camera poses and depths to create multiple warps of reference images, enabling efficient synthesis of missing content without needing scene-specific fine-tuning. WEAVE outperforms existing methods, achieving state-of-the-art results in image reconstruction on notable datasets.

### 3. Optimal Sequential Calibration
**Authors:** Georgy Noarov
**Link:** https://arxiv.org/abs/2612.31356v1
**Summary:** The paper addresses the challenge of sequential binary calibration, aiming to optimize the forecasting error in the presence of adversarial conditions. The authors introduce an efficient forecasting method that achieves a minimax exponent characterizing the calibration error, which remains effective even without knowing the exponent's exact value. They establish that this approach significantly narrows down the possible values of the minimax exponent between 0.58008 and 0.60791, demonstrating that adversarial adaptivity does not affect the calibration performance.

### 4. Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts
**Authors:** Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli, Alexandre Lanau, Philippe Martin, Christopher R. Myers, Itai Cohen, Joshua J. Waterfall, James P. Sethna
**Link:** https://arxiv.org/abs/2612.31348v1
**Summary:** The paper addresses the challenge of accurately predicting gene expression in new conditions using high-dimensional data, which often leads to distortions that complicate interpretation and model performance. The authors introduce a novel technique called Structural Curvature Decomposition (SCD) to better capture the underlying structures and relationships in the data while minimizing these distortions. The key finding is that SCD significantly improves predictions of gene expression profiles in unseen scenarios compared to existing methods, while also providing consistent and interpretable results.

### 5. AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning
**Authors:** Rui Li, Zexin He, Chengkai Jin, Zhi Hou, Xingang Pan
**Link:** https://arxiv.org/abs/2612.31345v1
**Summary:** The paper introduces AuroRUA, an open-source robot-use agent designed to enhance robot manipulation capabilities by training with an effective self-training method called reflective fine-tuning (ReF²T). This approach allows the agent to learn from its mistakes by focusing exploration on error recovery paths and leveraging insights from an audit agent for better solution discovery. AuroRUA demonstrates impressive performance, achieving an 80.9% success rate on various LIBERO-PRO tasks and significantly faster execution times compared to existing methods.

### 6. One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall
**Authors:** Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski
**Link:** https://arxiv.org/abs/2612.31335v1
**Summary:** The paper addresses the challenge of accurately determining molecular structures from mass spectrometry data, particularly when training samples share similarities with test samples. The authors introduced a large dataset, AURIC, designed to maintain structural separation while enhancing the variety of training samples. A key finding reveals that while expanding the dataset improved some predictions, it did not enhance the overall structure recovery, highlighting that challenges remain in translating spectrum data into accurate molecular structures.

### 7. FrameSig-MMD: an SE(3) signature kernel distributional metric for protein backbones
**Authors:** Barbora Barancikova, Cristopher Salvi
**Link:** https://arxiv.org/abs/2612.31333v1
**Summary:** The paper addresses the need for better metrics to evaluate generative models for protein backbones by introducing FrameSig-MMD, a distributional metric that compares protein backbones as paths in SE(3) and uses a signature kernel through the maximum mean discrepancy. This method is invariant to rigid motions, does not require a trained network, and is significantly faster than existing alternatives. The results demonstrate that FrameSig-MMD effectively identifies changes in backbone geometry and model performance, highlighting its importance in the evaluation of generative models.

### 8. SOLO: Self-Supervised On-Policy RL from Offline Agent Interactions
**Authors:** Ethan Mendes, Syrine Belakaria, Alan Ritter, Jennifer Neville, Jihoon Tack
**Link:** https://arxiv.org/abs/2612.31328v1
**Summary:** The paper introduces SOLO, a framework that enables online reinforcement learning by leveraging recorded interactions instead of creating new simulation environments. By transforming offline trajectories into self-supervised tasks, SOLO trains agents to better understand environment dynamics, leading to improved performance on more challenging tasks and better generalization to new tasks. The key contribution is that SOLO outperforms traditional methods like behavior cloning while retaining adaptability in learning sequentially across different domains.

### 9. A Multi-Compartment Pickup and Delivery Problem: Parallel and Reinforcement Learning-Guided ALNS Approach
**Authors:** Mikele Gajda, Bissan Ghaddar, Olivier Gallay
**Link:** https://arxiv.org/abs/2612.31324v1
**Summary:** The paper addresses the Multi-Compartment Pickup and Delivery Problem with Time Windows and Alternative Destinations, which involves optimizing the delivery of orders using a fleet of vehicles with compartmentalized capacity. The authors developed a hybrid approach that combines a parallel Adaptive Large Neighborhood Search algorithm with Deep Reinforcement Learning to enhance solution quality and computational efficiency. Their key contribution is the DRL-pALNS framework, which significantly improves objective results by 2.32% overall and achieves a 3.30x speedup compared to traditional methods on complex instances.

### 10. FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires
**Authors:** Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede, Enrico Ronchi, Wojtek Pałubicki, S{ö}ren Pirk
**Link:** https://arxiv.org/abs/2612.31316v1
**Summary:** The paper presents FireWatch, a model designed to improve wildfire preparedness by predicting the likelihood of fire occurrences in specific areas over time. It employs a spatiotemporal transformer architecture, incorporating weather forecasts and survival analysis techniques to assess fire risks at the pixel level. FireWatch significantly outperforms existing methods on the Canadian FireMPC benchmark, achieving a higher precision-recall score, and it provides cumulative fire-risk maps for various forecast horizons.
