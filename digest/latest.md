---
## 2026-12-06

### 1. PLAIDEval: A Prompt-Level Axis-controlled Instruction Dataset for Instruction Following with Uniform Evaluation Verifiers
**Authors:** Sara Rosenthal, Siva Sankalp Patel, Kshitij Fadnis, Sadhana Kumaravel, Danish Contractor
**Link:** https://arxiv.org/abs/2612.06258v1
**Summary:** The paper addresses the challenge of evaluating large language models (LLMs) on instruction-following tasks, where existing benchmarks use different criteria and scoring systems, making comparisons difficult. The authors introduce PLAIDEval, a new dataset consisting of 1,450 standardized items that cover a wide range of instruction types and include methodology for generating and evaluating these instructions. Key findings highlight that current top models struggle more with PLAIDEval's difficult splits compared to existing benchmarks, underscoring the need for more robust evaluation frameworks in this area.

### 2. Rethinking Text Simplification Evaluation as Preference Learning
**Authors:** Michele Papucci, Felice Dell'Orletta, Giulia Venturi
**Link:** https://arxiv.org/abs/2612.06254v1
**Summary:** This paper addresses the challenge of evaluating text simplification methods, which traditionally focus on predicting fixed quality scores. The authors propose a new evaluation metric called SIMPLE Score that uses preference learning to assess the quality of text simplification by predicting a score alongside its uncertainty. Their experiments demonstrate that SIMPLE Score better aligns with human evaluations and effectively generalizes across different contexts compared to existing metrics.

### 3. GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations
**Authors:** Ijay Narang, Jia Deng
**Link:** https://arxiv.org/abs/2612.06251v1
**Summary:** The paper addresses the inefficiency of visual policies that process entire camera frames for control tasks, which typically only require small relevant regions. The authors introduce GlimpseBC, a learning algorithm that trains a model to focus on specific areas of interest while controlling a task, using a method that constrains the model's view to cropped images during inference. Their results show that GlimpseBC can achieve competitive performance with lower computational costs compared to traditional full-frame policies on several benchmarks.

### 4. Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs
**Authors:** Mohit Singh Chauhan, Dylan Bouchard
**Link:** https://arxiv.org/abs/2612.06243v1
**Summary:** The paper addresses the issue that watermarking in large language models (LLMs) negatively impacts the effectiveness of uncertainty quantification (UQ) methods used to detect hallucinations in generated text. The authors evaluate the performance drop in UQ due to watermarking and introduce a new technique called "echoed-salt generation," which prompts the model with a random string before generating responses to mitigate these effects. This approach successfully restores the reliability of UQ scores, bringing them close to levels achieved without watermarking.

### 5. Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development
**Authors:** Philipp Stark, Alexandros Sopasakis, Ola Hall, Markus Grillitsch
**Link:** https://arxiv.org/abs/2612.06239v1
**Summary:** The paper addresses how to identify regional opportunities for industrial development by analyzing various data sources that reflect local economic conditions. It introduces a multi-view representation-learning framework that integrates these heterogeneous data into a unified framework, which reveals connections among industries. The key finding is that a measure of "opportunity density" derived from this framework is strongly linked to increased probabilities of industry entry and startup formation, indicating its utility in understanding and fostering industrial growth in regions.

### 6. CADRoom3D: One Image, Shared Geometry, Structured Rooms
**Authors:** Can Gümeli, Weihang Li, Luca Collorone, Benjamin Busam
**Link:** https://arxiv.org/abs/2612.06233v1
**Summary:** The paper presents CADRoom3D, a system that extracts 3D room structures and CAD object information from a single image quickly and accurately. It utilizes a feed-forward geometry transformer along with shared geometric features to enhance object pose estimation and room alignment. Notably, CADRoom3D achieves significant improvements over existing models in terms of accuracy and efficiency, demonstrating state-of-the-art capabilities in retrieving and aligning CAD objects within scenes.

### 7. Path Grammars: Separating Surface Order from Structure in Incremental Syntax
**Authors:** Aarne Talman, Stergios Chatzikyriakidis
**Link:** https://arxiv.org/abs/2612.06231v1
**Summary:** The paper addresses the challenge of modeling human sentence processing, which is incremental and sensitive to the order of rule applications, a feature often overlooked in traditional phrase-structure grammars. It introduces Path Grammars, a formalism that uses stack-controlled paths through phrase-structure trees, allowing for immediate expansions and maintaining surface order while producing syntactic structures. The key contribution is demonstrating that Path Grammars can represent context-free languages and, with additional enhancements, can capture mildly context-sensitive phenomena, such as cross-serial dependencies found in languages like Swiss German.

### 8. HeadStart: Verifier-Guided Parallel Drafting for Speculative Decoding
**Authors:** Disha Maheshwari, Yong Liu, Yingyan Celine Lin
**Link:** https://arxiv.org/abs/2612.06227v1
**Summary:** The paper presents HEADSTART, a new framework that improves the efficiency of parallel token drafting by overlapping the drafting and verification processes in speculative decoding. By using a lightweight probing technique to predict verification outcomes and preparing potential continuations in a single pass, HEADSTART significantly speeds up the drafting process. The results show that it achieves up to 54% higher speedup compared to traditional sequential drafting methods when tested on various benchmark suites.

### 9. GLANCE: Global-Local Alignment of Neural and Contextual Embeddings for Brain-Language Sentence Retrieval
**Authors:** Mehrnaz Asadi, Parsa Razmara, Saba A. Farahani, S. Alireza Seyyed Mousavi, Hung Cao, Amir M. Rahmani, Terence D. Sanger
**Link:** https://arxiv.org/abs/2612.06225v1
**Summary:** The paper presents GLANCE, a new framework that aligns neural signals from the brain with spoken language to improve sentence retrieval during naturalistic movie viewing. By combining global and local matching techniques without needing precise word timing, GLANCE achieves a subject-averaged Recall@10 of over 15% in identifying correct sentences from neural data. This demonstrates the effectiveness of the global-local alignment approach for interpreting brain activity in relation to language.

### 10. Scaling Laws for End-to-End LeVJEPA Pretraining: Compute- and Data-Efficient Representation Learning
**Authors:** Andy Zeyi Liu, Haoran Sun, Yagiz Devre, Lukas Kuhn, Michael Li, Lucas Maes, Lucas Baker, Randall Balestriero, John Sous
**Link:** https://arxiv.org/abs/2612.06223v1
**Summary:** This paper investigates how to effectively scale the Joint-Embedding Predictive Architecture (JEPA), specifically its video variant LeVJEPA, for improved learning from large video datasets. By analyzing models with varying parameter sizes, the authors establish scaling laws that demonstrate how training strategies and data usage can enhance performance across different tasks such as image recognition and robotic manipulation. The key finding is that LeVJEPA is data efficient, particularly when using fresh data, and suggests that increasing model size is more beneficial than simply expanding the data volume.
