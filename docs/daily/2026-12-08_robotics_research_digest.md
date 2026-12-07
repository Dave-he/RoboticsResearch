# 机器人研究每日摘要 · 2026-12-08

> 自动生成,共 114 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (5 篇)

### 1. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v1](https://arxiv.org/abs/2612.06252v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v1)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 2. Clutch: Reasoning by Consequence with Selective Chain-of-Thought for Driving VLAs

- **arXiv**: [2612.06901v1](https://arxiv.org/abs/2612.06901v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06901v1)
- **作者**: Jacob Yeung, Wenyuan Zhang, Nadine Chang et al.
- **发表**: 2026-12-04  ·  **类别**: cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Embodied agents must decide when explicit reasoning improves an action, and then carry out the action the reasoning states. Driving vision-language-action models (VLAs) write their reasoning as a chain of thought (CoT) before they output a trajectory, yet always using CoT yields small gains over never using it and can even degrade driving performance. Acros…

### 3. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

### 4. Denoising Predictive Coding: End-to-End Generative World Models

- **arXiv**: [2612.07941v1](https://arxiv.org/abs/2612.07941v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.07941v1)
- **作者**: Dongwon Kim, Yeho Gwon, Gawon Seo et al.
- **发表**: 2026-12-04  ·  **类别**: cs.CV, cs.AI, cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models pred…

### 5. From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies

- **arXiv**: [2612.07000v1](https://arxiv.org/abs/2612.07000v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.07000v1)
- **作者**: Linghan Chen, Yudong Gao, SiYuan Ma et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Mixture-of-experts (MoE) vision-language-action (VLA) policies use input-dependent expert routing to generate robot actions. However, high task success on clean inputs alone does not guarantee the integrity of expert routing and computation when visual triggers are present. We therefore investigate whether MoE expert routing can be exploited to implant a vi…

## 🌐 具身智能 / 机器人基础模型 (9 篇)

### 1. Praxis-1: From Video Pretraining to Robot Control

- **arXiv**: [2612.04352v1](https://arxiv.org/abs/2612.04352v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04352v1)
- **作者**: Aarush Gupta, Anastasis Germanidis, Andy Chen et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Praxis-1 is a visuomotor policy built on a 27B-parameter mixture-of-experts video foundation model. A small action expert reads the video backbone while both denoise the next chunk of video and actions, so the actions are conditioned on the future the model imagines. To locate the remaining error, we compare actions read off the true future with actions rea…

### 2. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 3. Recursive Self-Improvement in Embodied Agents: What the Robot Experiments Show

- **arXiv**: [2612.06775v1](https://arxiv.org/abs/2612.06775v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06775v1)
- **作者**: Zhaoqing He, Hang Li, Xian Pu et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: A robot can get better at a task while the procedure that teaches it remains fixed. Recursive self-improvement raises a further question. Can experience change how the robot conducts its next learning experiment, and does the change yield more learning for the same resources? This survey examines that question across robot policies, skill libraries, reward…

### 4. From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training

- **arXiv**: [2612.05163v1](https://arxiv.org/abs/2612.05163v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.05163v1)
- **作者**: Zhe Hu, Rui Jiang, Ying Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce EviPilot, a VLM trained through a unified code-based harnes…

### 5. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 6. World as Interface: Unlocking Frontier Agents for Embodied Navigation through Interactive 3D Worlds

- **arXiv**: [2612.05553v1](https://arxiv.org/abs/2612.05553v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.05553v1)
- **作者**: Haifei Liu, Peiyao Zhao, Shuhan Guo et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: What if an embodied agent could inspect the world it has explored, rather than reconstructing its layout mentally from scattered observations? We investigate this possibility through World as Interface: exposing a persistent, reconstructed 3D world as a space that pretrained frontier agents can actively inspect and act upon. This shifts part of the burden o…

### 7. Agentic Policies: A Tutorial

- **arXiv**: [2612.06301v1](https://arxiv.org/abs/2612.06301v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06301v1)
- **作者**: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision…

### 8. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 9. ProgressFlip: Learning Frame-Level Relative Progress for Long-Horizon Tasks from Human Interventions

- **arXiv**: [2611.38804v1](https://arxiv.org/abs/2611.38804v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.38804v1)
- **作者**: Qiuyi Gu, Zhipeng Hu, Jinyang Xiao et al.
- **发表**: 2026-11-28  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Post-training of robot foundation models increasingly relies on mixed-quality interaction data, which interleaves autonomous rollouts, failure-prone behaviors, and manual recoveries within single trajectories. Exploiting such data requires fine-grained credit assignment, yet accurately evaluating real failure states remains challenging, especially for long-…

## 🦵 人形 / 足式机器人 (32 篇)

### 1. QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains

- **arXiv**: [2612.04860v1](https://arxiv.org/abs/2612.04860v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04860v1)
- **作者**: Quancheng Qian, Peng Zhai, Zonghao Zhang et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 22  ·  **🔥 read_now**
- **摘要**: Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and…

### 2. Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors

- **arXiv**: [2612.05666v1](https://arxiv.org/abs/2612.05666v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.05666v1)
- **作者**: Gangyang Li, Weitao Zhang, Hongwu Wang et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 21  ·  **🔥 read_now**
- **摘要**: Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrad…

### 3. HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation

- **arXiv**: [2611.41337v1](https://arxiv.org/abs/2611.41337v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.41337v1)
- **作者**: Jiajun Fu, Shuanghao Bai, Youyi Kou et al.
- **发表**: 2026-11-30  ·  **类别**: cs.RO
- **相关性评分**: 18  ·  **🔥 read_now**
- **摘要**: Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a single model. However, existing benchmarks often focus on individual tasks or small task suites, making it difficult to systematically evaluate…

### 4. $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

- **arXiv**: [2612.06431v1](https://arxiv.org/abs/2612.06431v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06431v1)
- **作者**: Hongyi Jing, Jionghao Wang, Songlin Wei et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid f…

### 5. LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation

- **arXiv**: [2612.01678v2](https://arxiv.org/abs/2612.01678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.01678v2)
- **作者**: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang et al.
- **发表**: 2026-12-01  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of hu…

### 6. AM-TEC: Action-Relevant Multimodal Token Routing via Expert Choice in Vision-Language-Action Models

- **arXiv**: [2612.07450v1](https://arxiv.org/abs/2612.07450v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.07450v1)
- **作者**: Shichao Fan, Kun Wu, Zhuo Zhou et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models provide general-purpose capabilities for robotic manipulation. However, adapting them to downstream sensory configurations does not always benefit from richer inputs: single-view observations can outperform multi-view fusion, while introducing modalities scarce or absent during pretraining, such as tactile sensing, can re…

### 7. EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands

- **arXiv**: [2612.03948v1](https://arxiv.org/abs/2612.03948v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03948v1)
- **作者**: Zuxing Lu, Jinyi Sun, Han Zhou et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and p…

### 8. CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation

- **arXiv**: [2612.06923v1](https://arxiv.org/abs/2612.06923v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06923v1)
- **作者**: Zhixing Zhang, Yinhuai Wang, Zixuan Zhuang et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion comma…

### 9. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 10. AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments

- **arXiv**: [2612.06980v1](https://arxiv.org/abs/2612.06980v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06980v1)
- **作者**: Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it,…

## 🦾 操控 / 灵巧手 / 抓取 (40 篇)

### 1. DexNDF: Object-Aware Geometric Dexterous Hand Priors

- **arXiv**: [2612.06306v1](https://arxiv.org/abs/2612.06306v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06306v1)
- **作者**: Zuhao Liu, Tolga Birdal
- **发表**: 2026-12-03  ·  **类别**: cs.RO, cs.CV, stat.ML
- **相关性评分**: 21  ·  **🔥 read_now**
- **摘要**: Learning dexterous manipulation priors requires modeling object-dependent robot-hand configuration spaces from sparse demonstrations. We introduce DexNDF, a cross-embodiment, object-aware geometric neural distance field. We represent revolute joints on a product of circles via our TorusHand. Through embodiment-specific embeddings, object-aware grasp pooling…

### 2. WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning

- **arXiv**: [2612.03667v1](https://arxiv.org/abs/2612.03667v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03667v1)
- **作者**: Liyou Zhou, Omar Faris, Sebastian Pattinson et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Teleoperation of robot arms is the backbone of dataset collection for imitation learning methods. Existing human-to-robot teleoperation solutions typically rely on mapping the human hand pose to the robot end-effector, rendering them ineffective for whole-arm teleoperation of redundant robot arms where null-space control is necessary for task execution. In…

### 3. DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation

- **arXiv**: [2612.03165v1](https://arxiv.org/abs/2612.03165v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03165v1)
- **作者**: Zhongjin Luo, Haiyang Sun, Naiyu Fang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effor…

### 4. SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation

- **arXiv**: [2612.02556v1](https://arxiv.org/abs/2612.02556v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.02556v1)
- **作者**: Yangkun Zhu, Yifan Zhu, Chengyu Lin et al.
- **发表**: 2026-12-01  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with…

### 5. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 6. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 7. UA-WAM: Unified Action Representation For World Action Model

- **arXiv**: [2612.03374v1](https://arxiv.org/abs/2612.03374v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03374v1)
- **作者**: Dong Fang, Youjun Wu, Feixuan Huang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Learning dexterous manipulation with world action models (WAMs) is limited by the scarcity of dexterous-hand data and their fragmentation across hardware designs, which hinder joint training across embodiments. We present UA-WAM, a WAM framework with an explicit, unified action representation for heterogeneous dexterous hands. This representation accommodat…

### 8. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 9. UniKey: Keypoints as a Unified Interface for Scalable Data Generation and Policy Learning

- **arXiv**: [2612.05265v1](https://arxiv.org/abs/2612.05265v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.05265v1)
- **作者**: Yuan Fang, Yixuan Wang, Peng-Hao Hsu et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Imitation learning policies are prone to compounding errors during rollout. Improving robustness typically requires multiple iterations of policy evaluation and human corrective demonstrations around failure regions, which is costly and difficult to scale. In this work, we introduce UniKey that uses keypoints as a unified interface for policy monitoring and…

### 10. DexTacHIL-RL: Task-Constrained Human Intervention for Visuo-Tactile Dexterous Reinforcement Learning

- **arXiv**: [2612.05756v1](https://arxiv.org/abs/2612.05756v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.05756v1)
- **作者**: Ruiqiang Wang, Fucai Zhu, Yanhou Lai et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Human-in-the-loop (HIL) reinforcement learning is promising for robotic manipulation, but applying it to dexterous hands remains difficult due to high-dimensional hand control and limited contact-state observability. We propose DexTacHIL-RL, a real-world visuo-tactile HIL-RL framework that represents task-relevant dexterity as progress along a task-specific…

## 🎓 模仿学习 / 强化学习 (13 篇)

### 1. SynQBench: Hardware-Grounded Synthetic Benchmarks for Neural Quantum Error Correction Decoders

- **arXiv**: [2612.07034v1](https://arxiv.org/abs/2612.07034v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.07034v1)
- **作者**: Adrian Liu, Yifei Cui, Boyu Jin et al.
- **发表**: 2026-12-04  ·  **类别**: quant-ph, cs.LG
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Neural decoders for quantum error correction (QEC) rely heavily on synthetic data for both training and evaluation. However, the field currently lacks standardized, hardware-grounded benchmarks. Consequently, existing studies commonly depend on custom datasets with simplified noise assumptions, compromising the data quality and limiting the hardware relevan…

### 2. Bracketing Shows the Way: Adaptive Multi-Exposure Policy as Input for Robust Visual SLAM

- **arXiv**: [2610.33174v1](https://arxiv.org/abs/2610.33174v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.33174v1)
- **作者**: Olivier Gamache, Anthony Lavertu, David-Alexandre Duclos et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Rapid illumination transitions can disturb Visual SLAM (VSLAM) by saturating images before the Automatic Exposure (AE) policy adapts, removing the visual correspondences needed to maintain tracking. Our proposed methods mitigate this disturbance at two levels: B-Adapt acquires adaptive exposure brackets to cover the scene dynamic range while promoting photo…

### 3. Degeneracy-Orthogonal Geometric Constraints for LiDAR SLAM

- **arXiv**: [2609.36753v1](https://arxiv.org/abs/2609.36753v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.36753v1)
- **作者**: Minseo Kim, Yina Kim, Jinhwa Hwang et al.
- **发表**: 2026-09-29  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Autonomous robot navigation relies on simultaneous localization and mapping (SLAM) to estimate motion and maintain an accurate pose within an environment. However, in axially uniform corridors such as long tunnels and pipelines, LiDAR odometry is fundamentally limited by unconstrained drift along the feature-weak travel direction. This structural degeneracy…

### 4. Chain-SLAM: Globally Consistent Backend for Multi-Session LiDAR SLAM via Chained Loop Closure

- **arXiv**: [2609.12221v1](https://arxiv.org/abs/2609.12221v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.12221v1)
- **作者**: Zhiheng Li, Xinhao Liu, Juexiao Zhang et al.
- **发表**: 2026-09-10  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Maintaining consistency over long spatial and temporal horizons remains a fundamental challenge in large-scale LiDAR SLAM, particularly when integrating maps collected across multiple sessions. We present Chain-SLAM, a LiDAR SLAM backend enabling online multi-session map alignment and reuse with global consistency at large scale. We implement a chained loop…

### 5. Generative adversarial imitation learning for robot swarms: Learning from human demonstrations and trained policies

- **arXiv**: [2603.02783v1](https://arxiv.org/abs/2603.02783v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.02783v1)
- **作者**: Mattes Kraus, Jonas Kuckling
- **发表**: 2026-03-03  ·  **类别**: cs.RO, cs.LG, cs.MA
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, robots are supposed to learn from demonstrations of the desired behavior. Most of the work in imitation learning for swarm robotics provides the demonstrations as rollouts of an existing policy. In this work, we provide a framework based on generative adversarial imitation learning that aims to learn collective behaviors from human de…

### 6. End-to-End Deep Imitation Learning: Robot Soccer Case Study

- **arXiv**: [1807.09205v1](https://arxiv.org/abs/1807.09205v1)  ·  **PDF**: [link](https://arxiv.org/pdf/1807.09205v1)
- **作者**: Okan Aşık, Binnur Görer, H. Levent Akın
- **发表**: 2018-06-28  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, behavior learning is generally done using the features extracted from the demonstration data. Recent deep learning algorithms enable the development of machine learning methods that can get high dimensional data as an input. In this work, we use imitation learning to teach the robot to dribble the ball to the goal. We use B-Human robo…

### 7. DPGS-SLAM: Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM for Dynamic Visual Sensing

- **arXiv**: [2611.12038v2](https://arxiv.org/abs/2611.12038v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.12038v2)
- **作者**: Yifan Luo, Takafumi Matsumaru, Vibekananda Dutta et al.
- **发表**: 2026-11-09  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: This paper presents DPGS-SLAM (Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM) for dense mapping in environments containing dynamic objects. Objects in dynamic motion remain a significant challenge for dense visual SLAM since dynamic observations can contaminate camera tracking and scene reconstruction. Although 3DGS (3D Gaussian spl…

### 8. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

### 9. Unblur-SLAM: Dense Neural SLAM for Blurry Inputs

- **arXiv**: [2603.26810v1](https://arxiv.org/abs/2603.26810v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.26810v1)
- **作者**: Qi Zhang, Denis Rozumny, Francesco Girlanda et al.
- **发表**: 2026-03-26  ·  **类别**: cs.CV, eess.IV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: We propose Unblur-SLAM, a novel RGB SLAM pipeline for sharp 3D reconstruction from blurred image inputs. In contrast to previous work, our approach is able to handle different types of blur and demonstrates state-of-the-art performance in the presence of both motion blur and defocus blur. Moreover, we adjust the computation effort with the amount of blur in…

### 10. Query Quantized Neural SLAM

- **arXiv**: [2412.16476v1](https://arxiv.org/abs/2412.16476v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2412.16476v1)
- **作者**: Sijia Jiang, Jing Hua, Zhizhong Han
- **发表**: 2024-12-21  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural implicit representations have shown remarkable abilities in jointly modeling geometry, color, and camera poses in simultaneous localization and mapping (SLAM). Current methods use coordinates, positional encodings, or other geometry features as input to query neural implicit functions for signed distances and color which produce rendering errors to d…

## 🗺️ SLAM / 视觉里程计 / 3D 感知 (9 篇)

### 1. SKiD-SLAM: Resource-Aware Distributed Multi-Robot LiDAR SLAM for Planetary Missions with Field Deployments at Analog Sites

- **arXiv**: [2610.38141v1](https://arxiv.org/abs/2610.38141v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.38141v1)
- **作者**: Hogyun Kim, Juwon Kim, Dongjin Cho et al.
- **发表**: 2026-10-28  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: Future planetary exploration missions require teams of robots to collaboratively map unknown environments under severe communication limits, constrained onboard computation, and no central infrastructure. In this field report, we present SKiD-SLAM, a distributed multi-robot LiDAR simultaneous localization and mapping (SLAM) system for such environments, and…

### 2. WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning

- **arXiv**: [2612.03881v1](https://arxiv.org/abs/2612.03881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03881v1)
- **作者**: Namtae Kim, Haebeom Jung, Jaesik Park
- **发表**: 2026-12-02  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Most visual SLAM systems assume a static scene, which can limit tracking and reconstruction accuracy in dynamic environments. We present WildFlow, a monocular dynamic SLAM pipeline that learns per-pixel uncertainty online from optical flow. The predicted uncertainty reduces the influence of dynamic object on camera tracking. We robustly fit rigid flow to op…

### 3. Spade-SLAM: Sparse Correspondence Anchors for Dense Self-Supervised Visual SLAM

- **arXiv**: [2611.01937v1](https://arxiv.org/abs/2611.01937v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.01937v1)
- **作者**: Julian Philipp Schmitt, Weirong Chen, Ganlin Zhang et al.
- **发表**: 2026-11-01  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: We introduce Spade-SLAM, a self-supervised dense visual SLAM framework that substantially narrows the long-standing performance gap to supervised methods in a zero-shot setting. By demonstrating that high-fidelity tracking can be achieved without explicit ground-truth pose and depth labels, our approach offers a highly effective and label-efficient alternat…

### 4. LIN-SLAM: Lightweight LiDAR--Inertial Neural SLAM for Real-Time Onboard Navigation

- **arXiv**: [2610.21199v1](https://arxiv.org/abs/2610.21199v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.21199v1)
- **作者**: Shiqi Che, Yijie Liu, Shuo Wang et al.
- **发表**: 2026-10-15  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **✅ 已研读**
- **摘要**: Geometric light detection and ranging (LiDAR)--inertial simultaneous localization and mapping (SLAM) provides efficient state estimation but lacks the continuous map representation and global refinement capabilities of neural implicit SLAM, while neural implicit methods remain computationally expensive. We propose Lightweight LiDAR--Inertial Neural SLAM (LI…

### 5. SDF-BA: Geometric Bundle Adjustment in Signed Distance Fields for LiDAR SLAM

- **arXiv**: [2611.38137v1](https://arxiv.org/abs/2611.38137v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.38137v1)
- **作者**: Yingyu Wang, Tiancheng Li, Lan Wu et al.
- **发表**: 2026-11-27  ·  **类别**: cs.RO
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: Signed distance fields (SDFs) provide continuous representations for dense geometric mapping, but in conventional tracking and fusion pipelines, pose errors can become embedded in the reconstructed geometry when observations are integrated using imperfect pose estimates. We present SDF-BA, a geometric bundle adjustment formulation that jointly optimizes rob…

### 6. Smartphone Indoor Localization Enhanced by Hierarchical Multi-Sensor Context Recognition

- **arXiv**: [2610.39691v1](https://arxiv.org/abs/2610.39691v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.39691v1)
- **作者**: Wenhui Feng, Muhan Weng, Jianyu Liu et al.
- **发表**: 2026-10-29  ·  **类别**: cs.LG, cs.RO
- **相关性评分**: 4  ·  **📌 info**
- **摘要**: Smartphone indoor localization requires low-cost, robust positioning across scene transitions and phone-use variations. Pedestrian dead reckoning (PDR) enables infrastructure-free deployment but accumulates errors from heading drift, structural transitions, and carrying-mode changes. Existing methods often treat contextual cues as a single event stream or l…

### 7. RTISSLAM-3D: Full 6-DoF SLAM With an In-Air 3D Imaging Sonar

- **arXiv**: [2610.22552v1](https://arxiv.org/abs/2610.22552v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.22552v1)
- **作者**: Jan Steckel, Vincent Katter, Wouter Jansen
- **发表**: 2026-10-15  ·  **类别**: cs.RO
- **相关性评分**: 2  ·  **📌 info**
- **摘要**: Echolocating bats navigate dense forests using sonar alone, and in-air 3D imaging sonars now capture the entire frontal hemisphere with every pulse. Sonar SLAM, however, has so far been planar: current systems estimate a 2D trajectory and discard the elevation information in the sonar images, an assumption that does not hold on rough and sloped terrain such…

### 8. Parameter Sensitivity Analysis for Aerial LiDAR-Inertial Odometries in low-altitude flights

- **arXiv**: [2609.12837v1](https://arxiv.org/abs/2609.12837v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.12837v1)
- **作者**: Robert Milijas, Jose Ramiro Martinez-de Dios, Stjepan Bogdan
- **发表**: 2026-09-11  ·  **类别**: cs.RO
- **相关性评分**: 2  ·  **📌 info**
- **摘要**: LiDAR-based SLAM (Simultaneous Localization and Mapping) and LIO (LiDAR-inertial odometry) algorithms are often used for precise navigation of unmanned aerial vehicles, especially during interactions with the aerial robot's environment. However, the performance of these algorithms is greatly dependent on the scenario, LiDAR, and robot motion characteristics…

### 9. Geodesic Flow Matching for Denoising High-Dimensional Structured Representations

- **arXiv**: [2606.00248v1](https://arxiv.org/abs/2606.00248v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2606.00248v1)
- **作者**: Karim Habashy, Chris Eliasmith
- **发表**: 2026-05-29  ·  **类别**: cs.AI
- **相关性评分**: 2  ·  **📌 info**
- **摘要**: Vector Symbolic Algebras (VSAs) enable robust neurosymbolic reasoning by encoding symbolic information into high-dimensional distributed representations. For continuous domains, Spatial Semantic Pointers (SSPs) extend this framework by mapping variables onto continuous toroidal manifolds. However, standard approaches like Flow Matching assume a flat Euclide…

## 🧭 导航 / 路径规划 (1 篇)

### 1. Accuracy potential of visual localization exploiting high-end street-level imagery

- **arXiv**: [2607.24409v2](https://arxiv.org/abs/2607.24409v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2607.24409v2)
- **作者**: Jonas Meyer, Stephan Nebiker, Pascal Theiler et al.
- **发表**: 2026-07-27  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 4  ·  **📌 info**
- **摘要**: Many applications, such as surveying, autonomous navigation, robotics and augmented reality, require accurate pose information with respect to a reference frame. Visual localization can complement GNSS positioning, whose availability and accuracy are often limited. However, the accuracy potential of visual localization has not yet been systematically invest…

## 🤏 软体机器人 / 柔性控制 (4 篇)

### 1. A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot

- **arXiv**: [2612.03681v1](https://arxiv.org/abs/2612.03681v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03681v1)
- **作者**: Eyal Weiss, Yoav Harpaz, Lior Salem et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: The emergence of non-standard robotic platforms, such as the Multi-Stable Robot (MSR), presents a practical challenge: off-the-shelf motion planners are frequently inapplicable, yet the underlying computational bottlenecks often do not require entirely novel algorithmic paradigms. In this paper, we present a systematic methodology for constructing an effect…

### 2. Dynamic Soft Embodiment Grouping for Cross-Embodiment Offline Reinforcement Learning

- **arXiv**: [2611.40344v1](https://arxiv.org/abs/2611.40344v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.40344v1)
- **作者**: AmirAli Fakhari Zavareh, Jianming Ma, Zhenzhe Sun et al.
- **发表**: 2026-11-30  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations. However, these differences can lead to conflicting updates during shared actor training. Existing Embodiment Group…

### 3. Ferrofluid Shape Control with Deep Reinforcement Learning

- **arXiv**: [2611.25232v1](https://arxiv.org/abs/2611.25232v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.25232v1)
- **作者**: Anthony Czubarow, Antonio Terpin, Raffaello D'Andrea
- **发表**: 2026-11-18  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Ferrofluids are liquids containing magnetic nanoparticles, enabling shape control through external magnetic fields. This deformability supports their use as soft robotic bodies that can navigate confined spaces and manipulate objects. Their nonlinear continuum dynamics, however, make reliable control challenging. Existing work shows how spatial magnetic fie…

### 4. Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots

- **arXiv**: [2611.35846v1](https://arxiv.org/abs/2611.35846v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.35846v1)
- **作者**: Etienne Ménager, Fabian Schramm, Justin Carpentier
- **发表**: 2026-11-26  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Soft robots exhibit high-dimensional, nonlinear dynamics and frequent contact interactions, making trajectory optimization particularly challenging when costly deformable simulations restrict the available rollout budget. We present a comparative analysis of sampling-based control for these systems without requiring differentiable dynamics. Our study consid…

## 📦 其他机器人相关 (1 篇)

### 1. ReShoot: Generative Visual Domain Randomization of Recorded Robot Demonstrations for Visuomotor Policy Learning

- **arXiv**: [2609.19661v1](https://arxiv.org/abs/2609.19661v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.19661v1)
- **作者**: Chiyoung Kim, Min Sung Choi, Jinho Ju et al.
- **发表**: 2026-09-17  ·  **类别**: cs.RO
- **相关性评分**: 4  ·  **📌 info**
- **摘要**: Imitation-learned robot policies are frequently overfit to the visual conditions present in their training demonstrations. Consequently, variations in object color or background appearance often induce substantial performance degradation. A common mitigation strategy is to acquire additional demonstrations in each novel visual context; however, this approac…

---

## 📋 本日操作建议

**建议今日深读 (Top 3):**
1. [QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains](https://arxiv.org/abs/2612.04860v1) — score 22
2. [DexNDF: Object-Aware Geometric Dexterous Hand Priors](https://arxiv.org/abs/2612.06306v1) — score 21
3. [Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors](https://arxiv.org/abs/2612.05666v1) — score 21

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 3 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
