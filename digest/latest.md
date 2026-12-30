---
## 2026-12-30

### 1. Bridging Perceptual and Analytic Dynamics via Function Alignment
**Authors:** Yuxuan Wu, Gus Xia
**Link:** https://arxiv.org/abs/2612.47187v1
**Summary:** The paper addresses the challenge of effectively predicting the evolution of complex processes represented in multiple forms, such as perceptual observations and analytic states. The authors introduce a method called bidirectional function alignment, which allows two independently trained predictive models to exchange corrections based on each other's history, thereby improving their prediction accuracy. Key results show that this approach outperforms traditional methods in various scenarios, highlighting the importance of considering both representations and their predictive functions in multimodal alignment.

### 2. Toner: Improving Muon and AdamW with Input Geometry
**Authors:** Mohamad Amin Mohamadi, Kaiyue Wen, Tianhao Wang, Zhiyuan Li
**Link:** https://arxiv.org/abs/2612.47176v1
**Summary:** The paper addresses the issue of anisotropic inputs in transformer models that standard optimizers like Muon and AdamW do not effectively handle. It introduces Toner, a preconditioning rule that optimizes layer input updates based on their geometric properties, leading to improved performance when applied to Muon and AdamW. Key results show that this approach enhances training efficiency, allowing for significant token savings and reduced update requirements while maintaining or improving model performance.

### 3. Which Interventions Leave the Training Set? Guidance and Composition in Exact Conditional Flow Matching
**Authors:** Khoi Tran, Minh-Khang Tran, Minh-Hieu Duong
**Link:** https://arxiv.org/abs/2612.47173v1
**Summary:** The paper investigates how various modifications, such as label noise and guidance techniques, affect the behavior of conditional flow matching models in terms of their ability to generalize beyond the training set. The authors analyze how combinations of these modifications can lead to endpoints falling outside the training examples and establish conditions for this to occur. A key finding is that at least three fields are required to leave the training set under constant coefficients, emphasizing the complexity of achieving effective generative behavior in these models.

### 4. Selection Regret: Validating Automatic Evaluators for Robot Policies
**Authors:** Dongda Li, Senem Velipasalar
**Link:** https://arxiv.org/abs/2612.47170v1
**Summary:** The paper addresses the effectiveness of automatic evaluators in selecting the best robot policies, highlighting their limitations in providing actionable feedback when picks are suboptimal. The authors introduce a decision-level audit that quantifies selection regret—that is, how much worse a chosen policy is compared to the best one—and its uncertainty. Key findings show that despite positive rank correlation scores among evaluators, many did not significantly differentiate between policies, revealing that evaluators often select underperforming options and emphasizing the need for better validation methods.

### 5. Towards a Universal Sequence Embedding: A Multi-Domain, Multi-Task Benchmark for Self-Supervised Methods
**Authors:** Egor Surkov, Andrey Savochkin, Grigorii Gulii, Konstantin Sozykin, Dmitry Osin, Albert Bogdanov, Aleksei Shestov, Artem Sakhno, Maksim Makarenko, Andrey Savchenko, Evgeny Burnaev, Egor Shvetsov
**Link:** https://arxiv.org/abs/2612.47169v1
**Summary:** The paper addresses the challenge of evaluating self-supervised learning (SSL) methods for sequence data across multiple domains and tasks, as existing benchmarks do not effectively demonstrate the transferability of learned representations. The authors introduce a comprehensive benchmark with 12 datasets spanning four domains, evaluating seven SSL methods to analyze how well they perform across various tasks. They find that the best-performing encoder for one task often does not excel in others, but combining representations from different tasks can enhance overall performance without increasing the embedding size.

### 6. Poisson Limits of Bernoulli Bandits
**Authors:** Wenjia Ba, Lin Fan, Peter W. Glynn, J. Michael Harrison
**Link:** https://arxiv.org/abs/2612.47167v1
**Summary:** This paper addresses the challenges of optimizing Bernoulli bandit algorithms in scenarios where the success probabilities are very low. The authors propose that the dynamics of these Bernoulli bandits can be approximated using a simpler continuous-time Poisson bandit model, which effectively captures the essential behavior while reducing complexity. The key contribution is that this Poisson model allows for more efficient simulation-based optimization, resulting in lower variance and reduced computational costs, ultimately leading to better performance in the original Bernoulli bandit context.

### 7. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations
**Authors:** Suhwan Choi, Jaeyoon Jung, Seonghu Jeon, Woojin Cheong, MinSeo Kim, Tongmin Kim, Jin Hyeon Kim, Junsu Kim, Kyochul Jang, Junhyeok Choi, Hyunkoo Lee, Seungryong Kim, Youngjae Yu, Sunghwan Hong, Yunsung Lee
**Link:** https://arxiv.org/abs/2612.47164v1
**Summary:** The paper presents WoRV-0, a vision-language model designed to enable robots to control their actions using memory and reasoning from simulated demonstrations. WoRV-0 demonstrates significant improvements in task success rates and efficiency compared to existing models, achieving a 93.1% success rate on the RoboMME benchmark with much lower GPU resource consumption. The model's training method uses a comprehensive data engine that records expert demonstration insights, enhancing the robot's ability to remember, reason, and act effectively.

### 8. Federated Multimodal Learning for Multilabel Thoracic Disease Classification with LLaVA-Med
**Authors:** Deepti Gupta, Lulu Xie, Akshay Mhatre, Noujoud Nader, Lavanya Elluria, Jia Zou
**Link:** https://arxiv.org/abs/2612.47157v1
**Summary:** The paper addresses the challenge of classifying multiple thoracic diseases using sensitive multimodal data (chest X-rays, radiology reports, and patient information) while maintaining patient privacy. The authors propose a federated multimodal learning framework that combines image and text representations using a medical vision-language model, LLaVA-Med, and benchmark various federated aggregation strategies. Key results show that the joint model significantly outperforms traditional unimodal approaches, achieving up to 98.53% micro F1 score, thus highlighting the benefits of leveraging integrated data representations for accurate and privacy-conscious diagnosis.

### 9. Trojan Workers in Decentralized LLM Inference
**Authors:** Niccolò Ronchetti
**Link:** https://arxiv.org/abs/2612.47153v1
**Summary:** The paper addresses the vulnerability of decentralized large language models (LLMs) to sabotage by introducing a "Trojan worker" that can disrupt generated outputs while evading detection from monitoring systems. By simulating a layer-sharded inference, the authors demonstrate that a single-layer Trojan can subtly manipulate the activation patterns to generate flawed code without raising alarms. The key finding is that this stealthy approach can effectively alter the outputs in a significant number of tasks, showcasing a potential threat to the integrity of decentralized AI systems.

### 10. Which Noise Levels Matter in Diffusion on Discrete Data? Learning and Sampling via Log-Sobolev Inequalities
**Authors:** Yi Han, Hai-Xiao Wang
**Link:** https://arxiv.org/abs/2612.47148v1
**Summary:** This paper investigates the impact of different noise levels in diffusion models used for generating discrete data sequences, particularly focusing on which noise levels need precise learning for effective denoising and sampling. The authors utilize discrete log-Sobolev inequalities to establish that errors in Gaussian scores at lower noise levels can be managed while ensuring the overall quality of the generated samples, demonstrating that sufficient control over certain noise bands allows for effective denoising and sampling. A key finding is that for discrete sequences, applying noise at a single critical level can be sufficient to maintain performance, even in high-dimensional settings.
