---
## 2026-12-27

### 1. DemenCare: Caregiver-Centric Metrics and Pilot Evaluation for Informal Dementia Caregiver Support
**Authors:** Tyler Morris, Carter Whitworth, Jennifer Martindale-Adams, Linda O. Nichols, Sharon Bowland, Yunhe Feng, Xiaopeng Zhao, Wenjun Zhou
**Link:** https://arxiv.org/abs/2612.41344v1
**Summary:** The paper addresses the need for better support for informal caregivers of individuals with dementia, emphasizing that existing evaluations of language models often overlook essential qualities like empathy and clarity. The authors introduce DemenCare, a new evaluation framework comprising ten caregiver-centric metrics and conduct pilot studies comparing responses from language models to those from peers. Results indicate that while AI-generated responses tend to score higher overall, there are nuanced aspects of caregiver support—like empathy and responsiveness—that still need attention, highlighting the framework's potential for improving AI tools without suggesting they are ready for independent clinical use.

### 2. CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps
**Authors:** Mingzhi Zhang, Weijian Luo, Tianyang Hu, Jun S. Liu
**Link:** https://arxiv.org/abs/2612.41338v1
**Summary:** The paper addresses the inefficiency of traditional sampling methods in continuous diffusion language models (CDLMs) for text generation, which can lead to incompatible token combinations. The authors introduce CDLM-Solver, a training-free sampler that enhances the generation process by improving the interaction between token predictions, allowing it to generate 1024-token passages in just 16 function evaluations. This approach is significantly faster than standard methods, reducing generative perplexity and receiving favorable evaluations in blind tests.

### 3. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale
**Authors:** Xinyuan Xie, Zheng Yu, Ruijie Zhang, Yibo Feng, Peizheng Yuan, Yexing Zhang, Xinfei Deng, Shuncai Wang, Liang Zhang, Tian Ding, Xiang Li, Bingyi Jing, Benyou Wang
**Link:** https://arxiv.org/abs/2612.41334v1
**Summary:** NumericBridge addresses the challenge of numerical discrepancies that arise when moving large language models between GPU and NPU computing environments, which can lead to inconsistent predictions and updates. It is an open-source framework that autonomously diagnoses these issues, implements fixes, and facilitates community-driven contributions to enhance model consistency across platforms. By December 2026, the community had compiled over a thousand cases and issues, and contributed numerous validated solutions to various projects.

### 4. CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows
**Authors:** Yuchi Wang, Xinyu Fang, Rongyao Fang, Tiancheng Gu, Weihao Yu, Xilin Wei, Yizhou Wang, Dayiheng Liu, Hongsheng Li, Shuai Bai
**Link:** https://arxiv.org/abs/2612.41332v1
**Summary:** The paper addresses the challenge of evaluating multimodal large language models (LLMs) as agents in completing complex professional CAD tasks, which require visual-spatial reasoning and coordination of interdependent operations. To tackle this, the authors introduce CADFlow, a benchmark comprising 130 professional CAD assignments across various domains, evaluating agents based on functionality, engineering quality, and visual quality. The key finding is that while some models can create basic designs, they generally struggle with coherence and fulfilling the requirements of comprehensive workflows, achieving a maximum score of only 71.93 out of 100.

### 5. eCREAM-medCorpus-v1.1, a freely accessible dataset of 9.3 million clinical notes from emergency departments of five Italian hospitals
**Authors:** Pietro Ferrazzi, Martina Calderaro, Pedro Gabriel Campana, Felice Catania, Lisa Fontana, David Frontini, Giulia Ghilardi, Tiziano Labruna, Alberto Lavelli, Giovanni Nattino, Fabiola Signorini, Manuela Speranza, Roberto Zanoli, Daniela Zatelli, Guido Bertolini, Bernardo Magnini
**Link:** https://arxiv.org/abs/2612.41323v1
**Summary:** The paper introduces the eCREAM-medCorpus-v1.1, a sizable dataset of 9.3 million de-identified clinical notes from emergency departments across five Italian hospitals, addressing the scarcity of large-scale clinical text data. It details the data collection, de-identification methods, and the dataset's release format. The dataset aims to facilitate advancements in clinical NLP, information extraction, and evaluation of language models, while also supporting research on generalization across different healthcare institutions.

### 6. Patch-Conditioned Regression Recovery from Partial Success in Coding Agents
**Authors:** Lang Hong Nguyet Anh, Ho Viet Duc Luong
**Link:** https://arxiv.org/abs/2612.41320v1
**Summary:** The paper addresses the challenge faced by autonomous coding agents when they generate incomplete solutions that both fix a software issue and introduce new regressions. The authors propose a method called Patch-Conditioned Regression Recovery (PCRR) to help agents repair these regressions without undoing the initial fix. Key findings show that recovery from these partial successes is difficult, with recovery rates between 11.9% and 23.9%, and that the effectiveness of recovery strategies varies depending on the models used and the specific states of the software issue.

### 7. A Progressively Compensated Linear Indexer for Sparse Attention
**Authors:** Gramsci Li, Heng Xu, Lele Yang, Zhu Meng, Fei Su, Zhicheng Zhao
**Link:** https://arxiv.org/abs/2612.41318v1
**Summary:** The paper addresses the challenge of efficiently selecting the most relevant keys in sparse attention mechanisms within transformer models. It introduces the Progressively Compensated Linear Indexer (PCLI), which effectively utilizes a small number of index heads to guide the scoring process and improve accuracy. The key result shows that PCLI can significantly reduce attention output error from 0.162% to 0.035% while maintaining the same scoring budget, demonstrating the efficacy of a few selected heads in enhancing attention quality.

### 8. When Can a Disconnected Agent Act? Budgeted Policy Leases and Safe Abstention Under Stale State
**Authors:** Muralidhar Kurni, Ramesh Krishnamaneni
**Link:** https://arxiv.org/abs/2612.41317v1
**Summary:** The paper addresses the challenge of having AI agents make decisions based on outdated information while ensuring safe operation through a system of time-bound policy leases that enforce authority commitments. By implementing budgeted policy leases, the authors maximize accurate decision-making on accepting or denying actions, achieving significant efficiency gains and preventing false authorizations. Key findings demonstrate that this approach reliably certifies decisions without errors, highlighting the distinction between certification and ongoing agent operation.

### 9. Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers
**Authors:** Hossein Sholehrasa, Xuan Xu, Shahzad Raza, Doina Caragea, Muhammad Talha Shaukat, Faiz Anwer, Majid Jaberi-Douraki
**Link:** https://arxiv.org/abs/2612.41316v1
**Summary:** The paper addresses the challenge of identifying reliable drug-event safety signals from the FDA's Adverse Event Reporting System (FAERS), which often produces overwhelming amounts of data. The authors developed a scalable framework that combines statistical methods and external scientific evidence to systematically evaluate potential safety signals in hematologic cancers. Their approach validated a high percentage of candidate associations and demonstrated that integrating evidence from diverse sources can enhance pharmacovigilance efforts.

### 10. cinnamon: A Python Library for Declaring, Checking, and Reusing Configuration Spaces in Machine Learning
**Authors:** Federico Ruggeri
**Link:** https://arxiv.org/abs/2612.41309v1
**Summary:** The paper introduces "cinnamon," a Python library designed to streamline the management of configuration spaces in machine learning experiments by allowing researchers to declare all possible parameter configurations upfront. This approach prevents invalid combinations from being executed by checking dependencies and conditions before any experiments run. The key contribution of cinnamon is its ability to improve reproducibility and efficiency in machine learning studies by enabling the reuse of configurations across different projects without manual redefinition.
