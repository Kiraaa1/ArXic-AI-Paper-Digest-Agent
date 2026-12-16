---
## 2026-12-16

### 1. TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection from Any PSG Montage
**Authors:** Haoyang Zeng, Qichen Li, Kimia Ramezan, Shenghan Wen, Nona Rajabi, Robert J. Thomas, M. Brandon Westover, Samaneh Nasiri
**Link:** https://arxiv.org/abs/2612.24876v1
**Summary:** The paper presents the Tri-level Neural Transformer (TNT), a novel model designed for automated sleep staging and arousal detection from polysomnography (PSG) data, which traditionally suffers from limitations such as fixed sensor setups and low temporal resolution. TNT utilizes a channel-agnostic, multimodal approach that processes raw EEG, EOG, and EMG signals to provide high-resolution sleep analysis every second. The model achieved impressive performance, outperforming existing methods and maintaining accuracy even with reduced sensor configurations, thus offering a flexible solution for scalable sleep assessments.

### 2. Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors
**Authors:** Carmen Wang, Xin Gao
**Link:** https://arxiv.org/abs/2612.24874v1
**Summary:** The paper addresses the challenge of rotational ambiguity in Joint-Embedding Predictive Architectures (JEPAs), which can entangle physical factors due to isotropic regularizers. The authors introduce an anisotropic predictor (AP-JEPA) that separates the latent space correctly without increasing complexity, and they propose a method called PairSIGReg to improve factor recovery across different timescales. The results show a significant improvement in mean correlation coefficient and predictive accuracy across various benchmarks, demonstrating the effectiveness of their approach.

### 3. Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science
**Authors:** Chen Jin, Kexin Xu, Hossein A. Rahmani, Mozhgan Saeidi, Colleen McGregor, Chloe Hyun-Jung Lee, David Fawkner-Corbett, Chaeeun Lee, Meng Zhou, Liqun Zhao, Jamie Albert Park, Yishu Malhotra, Amrutha Saseendran, Emine Yilmaz, Dino Oglic, Tom Diethe, Chris Rands, Sergio Arredondo, Greet De Baets, Daniel Muthas, Daniel J. B. Marks, Daniel C. Alexander, Mihaela van der Schaar, Agne Antanaviciute, Ryutaro Tanno, Philip Teare
**Link:** https://arxiv.org/abs/2612.24873v1
**Summary:** This paper addresses the challenge of AI agents in biomedical research, which typically lack the ability to build on prior knowledge and often start from scratch with each investigation. The authors introduce DiME (Distilled Memory Evolution) agents, which use an external memory system that evolves with experience, allowing them to improve without needing to retrain the model or rely on correct-answer labels. The results show that DiME agents significantly outperform existing benchmarks in bioinformatics tasks and offer valuable interpretations of biomedical data, demonstrating their potential for accumulating methodological insights over time.

### 4. Some Rude Prompts Beat Polite Ones After Retries in Multilingual Code Generation and Repair
**Authors:** Saman Sarker Joy, Cleo Sarker
**Link:** https://arxiv.org/abs/2612.24854v1
**Summary:** This study investigates how the tone of prompts affects the performance of code generation and repair tasks in multiple languages. The researchers tested various prompt styles on a set of Python problems and found that, after multiple attempts, ruder prompts often outperformed polite ones. Notably, in some instances, the rudest prompt led to better results than the politest, particularly in Hindi and Urdu contexts.

### 5. FIWARE-Based Internet of Robotic Things (IoRT) Platform for Secure, Scalable, and Remote Clinical Monitoring of Neurodegenerative Patients
**Authors:** Ivana Ragusa, Pasquale Vitale, Lorenzo Rettori, Laura Fiorini, Antonio Ferritto, Stefania D'Agostini, Manuele Bonaccorsi, Erika Rovini, Filippo Cavallo
**Link:** https://arxiv.org/abs/2612.24852v1
**Summary:** The paper addresses the challenge of continuous remote healthcare monitoring for patients with neurodegenerative diseases, which is increasingly necessary due to the aging population. It proposes a flexible FIWARE-based platform that combines wearable sensors, robotics, and advanced communication techniques to facilitate real-time patient monitoring while ensuring data security. The key finding indicates that while the system effectively supports low-latency monitoring under normal conditions, it faces reduced performance under heavy workloads, highlighting areas for future improvement.

### 6. Samanvaya: A Common Grammatical Tagset for Indian Languages
**Authors:** Chaitali Dangarikar, Arnab Bhattacharya, Hrishikesh Terdalkar, Karthika N J, Pramit Bhattacharyya, Ganesh Ramakrishnan, Shubhangi Agarwal, Ramamurthy S, Chethana K L, Annarao Kulkarni, Srinidhi Balasubramanian, Krishnapriya P S, Pallabi Chowdhury
**Link:** https://arxiv.org/abs/2612.24850v1
**Summary:** The paper presents Samanvaya, a comprehensive grammatical tagset designed to standardize the tagging of Indian languages by integrating sentence-level and word-level linguistic features. It includes a detailed framework with specific categories for sentence structure, token types, morphology, and dependency relations, facilitating improved linguistic analysis across multiple languages. The key contribution is the creation of a unified tagging scheme that addresses the challenges of diverse grammatical structures in Indian languages.

### 7. The Shape of Sample Complexity in Bayesian Best-Arm Identification
**Authors:** Alessio Russo, Aldo Pacchiano
**Link:** https://arxiv.org/abs/2612.24843v1
**Summary:** This paper addresses the problem of efficiently identifying the best arm in a Bayesian bandit setting with fixed confidence, where the goal is to minimize the number of samples needed while maintaining a low error rate. The authors analyze how the probability density of the prior affects sample complexity and demonstrate that their proposed elimination algorithm adapts its confidence as more samples are collected, achieving specific sample complexity rates based on the shape of the prior. A key contribution is the identification of three distinct phases of sample complexity that depend on the smoothness of the prior density near the best arm's location.

### 8. Forgetting Is Affordable When Information Is Recoverable: Unbounded-Context Hybrid LLMs with $O(1)$ GPU Memory
**Authors:** Yingming Mao, Siyuan Feng
**Link:** https://arxiv.org/abs/2612.24831v1
**Summary:** The paper addresses the challenge of managing GPU memory for large language models (LLMs) as context length increases, which typically leads to higher memory usage. The authors propose SpillKV, a novel memory architecture that efficiently balances memory use by allowing the model to forget information while still being able to recover it later using a hierarchical caching system. Key results show that SpillKV maintains model performance while allowing for significant memory savings, demonstrating effective recoverable forgetting and enhanced long-term memory capabilities.

### 9. HROD: Hazard-Relevant Out-of-Distribution Detection via Semantic Variable Selection
**Authors:** Ryota Ozaki, Shreyas Kousik
**Link:** https://arxiv.org/abs/2612.24829v1
**Summary:** The paper addresses the challenge of out-of-distribution (OOD) detection in robotics, focusing on identifying states that could lead to safety hazards without relying on dangerous demonstrations. The authors propose a method that uses a vision-language model to pinpoint task-specific hazards and selectively monitor relevant variables, leading to the development of a tailored OOD detection system that minimizes unnecessary alerts. Their approach showed effectiveness in various simulated tasks by accurately detecting hazard-related deviations while reducing false alarms linked to unrelated changes in observation data.

### 10. Plann3r: Predicting Planning Costs Grounded in 3D
**Authors:** Aditya Vadali, Krish Pandya, Vansh Garg, Nishant Chandna, Dustin Craggs, Feras Dayoub, Madhava Krishna, Sourav Garg
**Link:** https://arxiv.org/abs/2612.24826v1
**Summary:** The paper introduces Plann3r, a method for predicting detailed planning costs for robot navigation based on 3D scene geometry, addressing limitations of traditional and learning-based approaches that either lack geometric insight or overfit to specific layouts. Plann3r predicts pixel-level geodesic distances from images to guide navigation, and is integrated into a navigation pipeline, VGGT-Nav, which significantly outperforms existing methods in planning and navigation tasks. The authors also demonstrate the practical applicability of their approach through real-world experiments.
