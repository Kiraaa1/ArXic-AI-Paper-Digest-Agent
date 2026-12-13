---
## 2026-12-13

### 1. Scaling Backward-Differentiable Beam Dynamics Simulations with the Adjoint Method: Reversibility Is All You Need
**Authors:** Axel Huebl, Chad E. Mitchell
**Link:** https://arxiv.org/abs/2612.17314v1
**Summary:** The paper addresses the challenge of memory limitations in beam dynamics simulations used for optimizing particle accelerators by introducing a tape-free adjoint method. This innovative approach allows the simulation to track and recover states in reverse without storing all intermediate data, significantly reducing memory usage while maintaining the accuracy of simulations. As a result, the method enables efficient gradient evaluations for many parameters, demonstrating a substantial memory reduction—allowing for complex simulations on large systems without the typical constraints.

### 2. Learning Without Looking Back: Spherical Prototype Routing and Chebyshev Adaptation for Domain-Incremental Learning
**Authors:** Soham Lahiri, Bikash Santra
**Link:** https://arxiv.org/abs/2612.17312v1
**Summary:** The paper addresses the challenge of domain-incremental learning, which involves adapting to new data domains without forgetting previous knowledge and without using past data for rehearsal. The authors propose a novel framework called ScePA that features spherical prototypes for domain routing and a specialized adaptation method for minimizing interference between different domains. Their experiments show that this approach significantly improves routing and classification performance, achieving higher accuracy than existing methods across multiple benchmarks.

### 3. Smoke on the AI Waters: Benevolent Intentions, Unintended Consequences. A Perspective on AI Alignment through Representational Shifts
**Authors:** Augusto Camargo
**Link:** https://arxiv.org/abs/2612.17306v1
**Summary:** The paper addresses the challenge of ensuring that AI systems align with intended human values and objectives, emphasizing that technical control alone is insufficient for legitimacy and accountability in AI governance. It proposes a Dual Alignment Framework that analyzes both system behavior and the accountability of institutions setting AI objectives, drawing on insights from various fields to highlight the need for independent scrutiny and a clearer understanding of decision-making processes. The key contribution is an analytical tool for evaluating AI safety and governance, rather than a definitive solution.

### 4. Random Splits Overstate Knowledge Tracing
**Authors:** Haiwei Yu
**Link:** https://arxiv.org/abs/2612.17303v1
**Summary:** This paper identifies a significant flaw in current knowledge tracing benchmarks, where learners are randomly assigned to training and test sets, potentially inflating accuracy by allowing models to train on data from future interactions. The authors introduce the KT-Timeline protocol, which compares model performance using a fixed cut-off time for training and testing, revealing that standard practices can overstate model effectiveness by up to 11.9 points in accuracy. They recommend that future benchmarks include a global-timeline evaluation to provide a more accurate measure of model performance, and they have made their code publicly available for reproducibility.

### 5. ATLAS: Agentic ASR Tuning for Research Labor Scaling
**Authors:** Masao Someki, Samuele Cornell, Kuang-Da Wang, Shinji Watanabe
**Link:** https://arxiv.org/abs/2612.17287v1
**Summary:** The paper introduces ATLAS, an automated workflow designed to reduce the significant manual effort required to adapt multilingual automatic speech recognition (ASR) systems for low-resource languages. By utilizing an agent-based approach to systematically execute experiments and gather knowledge, ATLAS demonstrates the ability to efficiently tune ASR models with reduced reliance on human intervention. The results show that ATLAS can achieve ASR performance comparable to expert human tuning while requiring much less research labor.

### 6. Do Generators Think in Pixels? Locating Reasoning in Image and Video Generators
**Authors:** Qianqi Yan, Jinru Han, Kaizhi Zheng, Yuhang Gan, Xin Eric Wang
**Link:** https://arxiv.org/abs/2612.17285v1
**Summary:** The paper investigates whether image and video generators actually reason visually or rely on text when solving visual tasks, using a suite called PixelProbe that includes 1,800 problem instances from various benchmarks. The analysis reveals that most models struggle with reasoning visually and primarily succeed by rewriting tasks in text, resorting to drawing only when given explicit answers. Ultimately, it concludes that current generators predominantly think in words rather than pixels, often failing to translate textual reasoning into visual outputs.

### 7. Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead
**Authors:** Jessica Bader, Mateusz Pach, Serge Belongie, Bartosz Zieliński, Dawid Rymarczyk
**Link:** https://arxiv.org/abs/2612.17284v1
**Summary:** The paper addresses the problem of how video and world models understand the Arrow of Time (AoT) by revealing that they can exploit video compression artifacts to incorrectly determine if a video is playing forward or backward. To assess reliance on these artifacts, the authors developed two methods: COCOCHAOS, which measures sensitivity to codec information, and AoT Codec-Free, which evaluates performance without codec cues. The findings indicate that previous claims of semantic AoT understanding may be misleading, as they are often influenced by these video codec shortcuts.

### 8. DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection
**Authors:** Qianqi Yan, Richard Y. Chen, Chi Zhang, Daniel Cociorva, Xin Eric Wang
**Link:** https://arxiv.org/abs/2612.17277v1
**Summary:** The paper introduces DocTwin, a unique dataset designed to improve the detection of generative document forgeries by providing paired examples of genuine and altered documents that only differ by specific edits. By training models on this dataset, the authors demonstrate significant improvements in detection performance, with a compact vision model achieving a higher area under the curve (AUC) score compared to existing zero-shot models and demonstrating better transferability to other datasets. This framework sets a new standard for evaluating and enhancing document forgery detection in the era of generative AI.

### 9. Intervened partial replay for multi-turn agent trajectory repair
**Authors:** Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
**Link:** https://arxiv.org/abs/2612.17271v1
**Summary:** This paper addresses the issue of AI agents failing in long multi-turn interactions and the difficulty of fixing these failures. The authors propose an offline replay method using agent-agent interactions to create targeted interventions that help repair the agent's trajectory without requiring self-initiated repairs. Their approach significantly improves the agents' performance in long-horizon tasks while minimizing computational costs, demonstrating that structured verbal controls can enhance multiagent interactions in AI systems.

### 10. Learning Acoustic Scene Decomposition
**Authors:** Yiduo Hao, Zitong Lan, Mingmin Zhao
**Link:** https://arxiv.org/abs/2612.17263v1
**Summary:** The paper addresses the challenge of separating audio recordings into individual sound sources and the influence of the environment, known as the room impulse response (RIR). The authors introduce ASCEND, a diffusion-based framework that jointly estimates these components by ensuring that the recreated audio matches the original, utilizing a transformer model for effective attention on the different sound sources. Their approach significantly outperforms existing methods on both simulated and real-world audio recordings, showing strong performance in RIR estimation and source extraction.
