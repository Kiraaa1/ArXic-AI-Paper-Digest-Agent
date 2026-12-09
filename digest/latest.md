---
## 2026-12-09

### 1. AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent
**Authors:** Jiaqi Li, Yutong Bian, Yanglin Zhang, Zihao Wang, Wancheng Niu, Luoyuan Zhang, Junjie Ma, Yingda Shen, Yuxiang Wang, Zhizheng Wu
**Link:** https://arxiv.org/abs/2612.13684v1
**Summary:** AmphionLive addresses the challenge of creating a responsive and interactive voice assistant capable of handling ongoing conversations while allowing user inputs, including speech and text corrections. The approach combines a real-time spoken interface with an asynchronous backend model, enabling seamless turn-taking while performing tasks like tool calls. Key contributions include the release of a unique multilingual dialogue dataset and a suite of models that outperform existing systems in latency and usability, all provided as open-source resources.

### 2. Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation
**Authors:** Niladri Shekhar Dutt, Hyeonho Jeong, Niloy J. Mitra, Jakub Fiser
**Link:** https://arxiv.org/abs/2612.13678v1
**Summary:** Program2Video addresses the challenge of achieving precise control over video generation, which traditional text and image prompts fail to specify adequately. The authors propose a domain-specific language to create compact visual programs that define various aspects of video, such as motion and timing, allowing for easy editing and predictable outcomes. The resulting model shows significant improvements in geometric and temporal accuracy over previous methods, especially in the context of motion graphics, as confirmed by user studies.

### 3. OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents
**Authors:** Yaoyin Zhang, Chongjun Tu, Zhibo Wang, Wei Cheng, Shuang Li, Difan Zou, Gang Yu
**Link:** https://arxiv.org/abs/2612.13675v1
**Summary:** The paper addresses the challenge of optimizing reinforcement learning (RL) for agents built on foundation models by improving supervision from limited environment interactions. The proposed method, OSCP (Ordered State-Change Prediction), enhances model training by predicting meaningful state changes across successful trajectories, allowing the agent to learn from multiple future steps simultaneously. Key results show that OSCP significantly improves task success rates compared to existing methods, requiring fewer rollouts to achieve competitive performance.

### 4. Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue
**Authors:** Laurentiu-Georgian Vasilescu, Ritvik Gupta, Pavlos Andreadis
**Link:** https://arxiv.org/abs/2612.13673v1
**Summary:** The paper addresses the challenge of effectively measuring how AI systems influence human decision-making during persuasion and negotiation scenarios. Researchers developed a theory-grounded rubric for evaluating AI behaviors, which was shown to significantly improve the prediction of decision outcomes compared to generic measures. The key finding is that this rubric not only enhances understanding of how AI behavior correlates with human decisions but also provides actionable feedback for developers on optimizing AI interactions.

### 5. Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?
**Authors:** Mina Mikhael
**Link:** https://arxiv.org/abs/2612.13667v1
**Summary:** The paper investigates whether language models encode correct answers to causal questions in their hidden states, even when they do not provide those answers in their outputs. By using linear probes trained on hidden states from two instruction-tuned models, the authors found that these models had high accuracy in predicting correct answers from their hidden states, despite poor performance in their actual responses. This demonstrates a disconnect between the models' internal representations and their external behavior, highlighting that useful information is often present in the hidden states that is not reflected in the output.

### 6. Why Does Deep Learning Generalize? Coherent Fitting
**Authors:** Takuo Hamaguchi
**Link:** https://arxiv.org/abs/2612.13660v1
**Summary:** This paper addresses the question of why deep learning models can effectively generalize from structured data while still memorizing random labels. The authors introduce a concept called "coherent fitting," which describes how models transition from learning simple, shared features to more complex ones due to a mechanism they term Cancellation Tension. Their findings provide a practical understanding of deep learning generalization without relying on theoretical assumptions, with all key results verified in a formal machine-checked environment.

### 7. A standardized schema for automated meta-analysis of white-matter tracts literature
**Authors:** Stephen Kiilu, Kimberly L. Ray, Austin J. Leigh, Franco Pestilli
**Link:** https://arxiv.org/abs/2612.13658v1
**Summary:** The paper addresses the challenge of automated information extraction from rapidly growing literature on white matter tracts, which is vital for understanding brain connectivity in various contexts. The authors developed a schema-driven framework that leverages a standardized vocabulary and large language models (LLMs) to improve the accuracy of extracting relevant data. Their approach showed a significant increase in extraction performance, with F1 scores improving by up to 18%, highlighting its potential for enhancing large-scale meta-analysis in white matter research.

### 8. Multitask, Every Region, All at Once: Region-Conditioned Simulation-Based Inference with Signal Detection and Region Evaluation at Colliders
**Authors:** Yong Sheng Koay, Thorsten Glüsenkamp, Stefano Moretti, Prashant Singh
**Link:** https://arxiv.org/abs/2612.13657v1
**Summary:** The paper addresses the inefficient separation of tasks in collider simulations, where signal detection, parameter estimation, and region optimization are typically handled independently. The authors propose a unified framework that conditions a single model on the signal region definition to perform all three tasks simultaneously, enabling the model to adapt to new regions with minimal retraining. Their approach demonstrates improved performance in both a theoretical benchmark and a practical application to dark matter searches at the Large Hadron Collider, suggesting a promising step towards integrated analysis in collider physics.

### 9. When Early Offline Evaluation Rejects Better Conversion Models
**Authors:** Zhe Dong
**Link:** https://arxiv.org/abs/2612.13650v1
**Summary:** The paper addresses the issue that early offline evaluations of conversion-rate models often favor those with lower average predicted scores due to delays in receiving conversion data. The authors propose using a more informed decision-making rule that only declares a winner when two correction methods agree beyond a certain margin. This approach significantly reduces misclassifications in model comparisons and demonstrates faster and more accurate evaluation decisions in real-world e-commerce scenarios, highlighting the need to adapt evaluation methods to account for delayed feedback.

### 10. Controlling Robot Behavior at Inference Time: Weights-based SAE Steering in Vision Language Action Models
**Authors:** Sweta Jena, Shruthi Muthukumar, Adithya Casichetty Addepalli, Likhit Bhogadi, Ronit Jalihal, Hemang Jain, Ponnurangam Kumaraguru
**Link:** https://arxiv.org/abs/2612.13645v1
**Summary:** The paper addresses the challenge of making robot actions driven by Vision Language Action (VLA) models more interpretable and controllable at inference time, especially in light of limited robotics data. The authors introduce a Sparse Autoencoder (SAE) based steering method that modifies weight vectors to enhance specific actions without needing additional training data. Their approach not only speeds up execution times but also improves task success for certain actions, highlighting the potential of SAE-based steering for safer and more interpretable robot operations.
