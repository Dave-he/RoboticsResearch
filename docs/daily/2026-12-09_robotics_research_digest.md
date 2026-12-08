# 机器人研究每日摘要 · 2026-12-09

> 自动生成,共 112 篇命中论文。

> ⚠️ **本次抓取不完整** —— 以下内容缺失,引用前请注意:
> - GitHub 仓库: 3/8 个查询失败(robotics manipulation、humanoid robot、dexterous hand),仓库条目可能偏少

## 🧠 视觉-语言-动作模型 (VLA) (8 篇)

### 1. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 2. SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models

- **arXiv**: [2612.09158v1](https://arxiv.org/abs/2612.09158v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09158v1)
- **作者**: Jiaqian Zhu, Yang Zhang
- **发表**: 2026-12-05  ·  **类别**: cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training. Building upon these models, hierarchical systems decompose a long-horizon instruction into subgoals with the planner and execute each subgoal with the policy. However, these systems query the plan…

### 3. GEAR-Nav: Geometric Energy-Guided Aggregation and Refinement for Vision-Language Navigation

- **arXiv**: [2612.11564v1](https://arxiv.org/abs/2612.11564v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11564v1)
- **作者**: Yohan Abeysinghe, Gershom Seneviratne, Jianyu An et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Vision-Language-Action (VLA) models for goal-conditioned navigation rely heavily on robot demonstrations, which are costly to collect and provide limited coverage of dense clutter. In-the-wild egocentric videos offer a scalable source of diverse navigation data, but lack action annotations and goal-conditioned trajectory labels. We introduce GEAR-Nav (GEAR)…

### 4. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

### 5. AnyContrast: Representing Anything with General-Purpose Contrastive Supervision

- **arXiv**: [2612.11604v1](https://arxiv.org/abs/2612.11604v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11604v1)
- **作者**: Xuanming Cui, Shlok Kumar Mishra, Wentao Bao et al.
- **发表**: 2026-12-07  ·  **类别**: cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Recent Universal Multimodal Embedding (UME) models have extended representation learning to diverse, instruction-following retrieval tasks. However, existing models still behave like specialists: they rely on a fixed instruction per task and perform well on certain benchmarks and instructions while lagging on others. We introduce AnyContrast, a general-purp…

### 6. From Hesitation to Decision: Guiding Robotic Actions through Introspective Attention Dynamics

- **arXiv**: [2612.11385v1](https://arxiv.org/abs/2612.11385v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11385v1)
- **作者**: Yanzhuo Fu, Yilin Gao, Xinyi Liu et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Pre-trained vision-language-action (VLA) models contain rich deliberative signals, yet standard inference overlooks the dynamic attention patterns that reflect their internal cross-modal reasoning process. We propose Introspective Attention Guidance (IAG), a training-free inference-time approach that unlocks these latent signals by transforming attention un…

### 7. ActionTTT: Geometry-Grounded Test-Time Training for Driving Action Models

- **arXiv**: [2612.11112v1](https://arxiv.org/abs/2612.11112v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11112v1)
- **作者**: YiZhan Qu, Ziming Liu, Di Yang et al.
- **发表**: 2026-12-07  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Pretrained driving models, including end-to-end planners, vision-language-action models, and world action models, can generate ego trajectories that appear plausible yet conflict with the estimated obstacle geometry in a test scene. While trajectory-obstacle conflicts can be measured before execution without labels, obstacle penalties alone do not specify r…

### 8. NavRelay: Knowing When to Switch Skills in Compositional Navigation

- **arXiv**: [2612.10984v1](https://arxiv.org/abs/2612.10984v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10984v1)
- **作者**: Liang Zhou, Zhihao Ding, Jinming Li et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Despite advances in human following, route navigation, and object search, reliably composing these skills remains challenging. The key challenge is not merely selecting appropriate navigation skills, but determining when to switch between them and how to preserve task state across handoffs. Low-level execution feedback alone cannot establish whether languag…

## 🌐 具身智能 / 机器人基础模型 (10 篇)

### 1. TCSC: Time-Consistent Synchronization and Completion for Bridging the Temporal Sim-to-Real Gap in Embodied Intelligence

- **arXiv**: [2612.10438v1](https://arxiv.org/abs/2612.10438v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10438v1)
- **作者**: Yizhe Chen, Zhibo Pang, Jia Wang et al.
- **发表**: 2026-12-07  ·  **类别**: cs.AI
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Temporal misalignment arising from heterogeneous hardware sampling rates and network jitter poses a critical challenge in embodied intelligence, especially for consumer-grade domestic robots, creating a fundamental mismatch between the policy's perceived state and the physical world. Standard approaches typically rely on implicit alignment or rigid synchron…

### 2. CityLoop: Sandbox for Tool-Grounded Urban Navigation

- **arXiv**: [2612.09755v1](https://arxiv.org/abs/2612.09755v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09755v1)
- **作者**: Gang Yang, Zhiqi Ge, Ziyang Pan et al.
- **发表**: 2026-12-06  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Urban navigation requires an embodied agent to connect a user request with global navigation guidance, local visual perception, continuous action, and eventual arrival. Existing research, however, typically studies these components in isolation, making it difficult to evaluate how they work together over complete routes. We introduce CityLoop, a unified req…

### 3. Praxis-1: From Video Pretraining to Robot Control

- **arXiv**: [2612.04352v1](https://arxiv.org/abs/2612.04352v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04352v1)
- **作者**: Aarush Gupta, Anastasis Germanidis, Andy Chen et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Praxis-1 is a visuomotor policy built on a 27B-parameter mixture-of-experts video foundation model. A small action expert reads the video backbone while both denoise the next chunk of video and actions, so the actions are conditioned on the future the model imagines. To locate the remaining error, we compare actions read off the true future with actions rea…

### 4. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 5. What Carries Forward After Failure? Budgeted Recursive Self-Improvement in Embodied Agents

- **arXiv**: [2612.08379v1](https://arxiv.org/abs/2612.08379v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.08379v1)
- **作者**: Hanbo Ma, Xuanlu Zhao, Zezhi Tang et al.
- **发表**: 2026-12-04  ·  **类别**: cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: An embodied agent can repair its current plan, revise how it acts, or revise how it proposes future repairs. We introduce EmbRSI-Bench, a paired benchmark for transfer and skill retention in recursive self-improvement (RSI), and a process evaluation that traces the cost, timing, and use of revisions. We develop shared Precondition-and-Goal Repair (PGR) and…

### 6. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 7. CrossSeg3D: Segment 3D Instances Online across Embodiments via Nonlinear Spatiotemporal State Estimation

- **arXiv**: [2612.10305v1](https://arxiv.org/abs/2612.10305v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10305v1)
- **作者**: Enze Zhu, Kan Wei, Yongkang Zou et al.
- **发表**: 2026-12-07  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Online 3D instance segmentation equips embodied agents with incremental object-level understanding of 3D scenes, yet existing methods remain tailored to indoor scenarios. Across diverse embodiments deployed in confined indoor and open outdoor environments, sensing heterogeneity induces spatial scale variation in current instance measurements, while object m…

### 8. Agentic Policies: A Tutorial

- **arXiv**: [2612.06301v1](https://arxiv.org/abs/2612.06301v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06301v1)
- **作者**: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision…

### 9. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 10. ProgressFlip: Learning Frame-Level Relative Progress for Long-Horizon Tasks from Human Interventions

- **arXiv**: [2611.38804v1](https://arxiv.org/abs/2611.38804v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.38804v1)
- **作者**: Qiuyi Gu, Zhipeng Hu, Jinyang Xiao et al.
- **发表**: 2026-11-28  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Post-training of robot foundation models increasingly relies on mixed-quality interaction data, which interleaves autonomous rollouts, failure-prone behaviors, and manual recoveries within single trajectories. Exploiting such data requires fine-grained credit assignment, yet accurately evaluating real failure states remains challenging, especially for long-…

## 🦵 人形 / 足式机器人 (29 篇)

### 1. Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

- **arXiv**: [2612.11498v1](https://arxiv.org/abs/2612.11498v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11498v1)
- **作者**: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 24  ·  **🔥 read_now**
- **摘要**: Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and…

### 2. PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations

- **arXiv**: [2612.09076v1](https://arxiv.org/abs/2612.09076v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09076v1)
- **作者**: Guowei Wang, Congjia Su, Ran Zhao et al.
- **发表**: 2026-12-05  ·  **类别**: cs.RO
- **相关性评分**: 21  ·  **🔥 read_now**
- **摘要**: Live working and switching operations in power distribution networks require precise manipulation and reliable execution under strict grid safety codes and procedural constraints. Existing Vision-Language-Action (VLA) models lack explicit modeling of arm-hand coordination and task progress in complex electrical maintenance scenarios. Moreover, conventional…

### 3. $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation

- **arXiv**: [2612.06431v1](https://arxiv.org/abs/2612.06431v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06431v1)
- **作者**: Hongyi Jing, Jionghao Wang, Songlin Wei et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid f…

### 4. MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects

- **arXiv**: [2612.10181v1](https://arxiv.org/abs/2612.10181v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10181v1)
- **作者**: Haoyang He, Jay Karhade, Karan Khanna et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut dow…

### 5. SParseToBody: Automated Loco-Manipulation Generation via Agentic Sparse Whole-Body Control

- **arXiv**: [2612.09664v1](https://arxiv.org/abs/2612.09664v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09664v1)
- **作者**: Chongyang Xu, Zipeng Ye, Yuchen Xie et al.
- **发表**: 2026-12-06  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Generating humanoid loco-manipulation traditionally requires high-dimensional control, demonstrations, video priors, or contact-breaking shortcuts like arm inverse kinematics (IK) and sticky grasps. Yet most tasks depend little on internal joint posture and succeed whenever six semantic keypoints (two hands, pelvis, torso orientation, and two feet) follow f…

### 6. OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination

- **arXiv**: [2612.10940v1](https://arxiv.org/abs/2612.10940v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10940v1)
- **作者**: Xuhang Chen, Yinghao Li, Zhizhao Liang et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-…

### 7. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 8. AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments

- **arXiv**: [2612.06980v1](https://arxiv.org/abs/2612.06980v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06980v1)
- **作者**: Andrew Ting Yan Li, Zhelin Yang, Quentin Rouxel et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it,…

### 9. Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation

- **arXiv**: [2611.30173v1](https://arxiv.org/abs/2611.30173v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.30173v1)
- **作者**: Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera
- **发表**: 2026-11-23  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views an…

### 10. The Blind Skateboarder: Unlocking Dexterous Robotic Skateboarding via Interactive Perception

- **arXiv**: [2612.11084v1](https://arxiv.org/abs/2612.11084v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11084v1)
- **作者**: Aditya Bhatt, Ansh Prakash, João Carvalho et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Skateboarding combines dynamic whole-body control with manipulation of an underactuated object. We present, to our knowledge, the first humanoid system to execute skateboard tricks, with a diverse skill library comprising mounting, pushing, dismounting, manuals, ollies, shove-its, kickflips, and walk-the-dog. Crucially, these skills are \textit{blind}: they…

## 🦾 操控 / 灵巧手 / 抓取 (38 篇)

### 1. Dex-DAgger: Correcting Dexterous Hand Policies with a Compliant Active Leader Glove

- **arXiv**: [2612.10550v1](https://arxiv.org/abs/2612.10550v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10550v1)
- **作者**: Alvin Zhu, Mengda Xu, Yifan Hou et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Human-in-the-loop DAgger improves a robot policy by training on human corrections of its failures. Correcting a dexterous hand requires feedback of the policy's intended action and of the hand's contact with the object. A takeover replaces the policy's command with the human's and conveys nothing about the policy's intention. The command can then jump and d…

### 2. Feasibility Over Force: A Friction-Cone Wrench Representation for Tactile Dexterous Manipulation

- **arXiv**: [2612.10615v1](https://arxiv.org/abs/2612.10615v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10615v1)
- **作者**: Yihang Li, Tianyu Sun, Zhicheng Song et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Dexterous manipulation requires tactile feedback to perceive and regulate physical contact. However, tactile sim-to-real reinforcement learning (RL) faces a clear trade-off: binary contact signals transfer easily yet discard directional force capability and slip boundaries, whereas high-fidelity force simulations preserve richer physics yet are costly to co…

### 3. Game Agents Are Zero-Shot Robot Agents: Gamified Embodiment Alignment for Contact-Rich Manipulation

- **arXiv**: [2612.10228v1](https://arxiv.org/abs/2612.10228v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10228v1)
- **作者**: Zhiyuan Xu, Yaosheng Liu
- **发表**: 2026-12-07  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Prevailing Vision-Language-Action (VLA) paradigms assume dexterous manipulation requires thousands of in-domain robot teleoperation trajectories or policy fine-tuning. Meanwhile, generalist 3D video game foundation agents -- pretrained purely on thousands of hours of commercial PC gameplay via keyboard-and-mouse controls -- already master closed-loop 3D spa…

### 4. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 5. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 6. AgentDexSpan: Spanning Dexterous Manipulation via Agent-Explored Skill Bases

- **arXiv**: [2612.10606v1](https://arxiv.org/abs/2612.10606v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10606v1)
- **作者**: Yijie Liao, Tianrun Huang, Siheng Wang et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: This paper hypothesizes that a compact basis of reusable physical skills can span semantically diverse dexterous manipulation tasks through zero-shot composition. \textbf{AgentDexSpan} tests this hypothesis by autonomously discovering and compiling recurring physical transitions into white-box skills for rigid and articulated object manipulation. Object-cen…

### 7. DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove

- **arXiv**: [2612.10136v1](https://arxiv.org/abs/2612.10136v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10136v1)
- **作者**: Jaesung Lee, Sungwoo Park, Donghyun Hwang
- **发表**: 2026-12-07  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Acquiring high-quality demonstration data for dexterous robotic hand manipulation remains challenging because conventional methods either lose critical force information during collection or require complex, error-prone retargeting processes. In this paper, we propose DexFIT (Dexterous Force-Informed Transfer), a system designed to transfer human contact fo…

### 8. AffordArt: Generating Interaction-Ready Articulated 3D Assets for Robotic Manipulation

- **arXiv**: [2612.10836v1](https://arxiv.org/abs/2612.10836v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.10836v1)
- **作者**: Yuhan Gao, Shuhan Jiang, Zhi Jing et al.
- **发表**: 2026-12-07  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Interaction-ready articulated 3D assets require accurate geometry, kinematic structures, and localized affordances for robotic manipulation. Existing articulated asset generation methods primarily focus on geometry and kinematics, with only a few providing part-level affordances that offer limited guidance for identifying local contact regions. To address t…

### 9. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 10. W-MoE: Predictive World-Model-Grounded Routing for Residual Flow Skill Experts

- **arXiv**: [2612.11015v1](https://arxiv.org/abs/2612.11015v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11015v1)
- **作者**: Xintao Chao, Yushan Liu, Yanrui Xu et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Action chunking amortizes inference in vision-language-action policies, but during long-horizon manipulation a single chunk can span several skills. A policy must therefore decide which positions within a chunk need correction and how much of the chunk to execute before replanning. We introduce W-MoE (World-Model-Grounded Mixture of Experts), which makes bo…

## 🎓 模仿学习 / 强化学习 (12 篇)

### 1. Bracketing Shows the Way: Adaptive Multi-Exposure Policy as Input for Robust Visual SLAM

- **arXiv**: [2610.33174v1](https://arxiv.org/abs/2610.33174v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.33174v1)
- **作者**: Olivier Gamache, Anthony Lavertu, David-Alexandre Duclos et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Rapid illumination transitions can disturb Visual SLAM (VSLAM) by saturating images before the Automatic Exposure (AE) policy adapts, removing the visual correspondences needed to maintain tracking. Our proposed methods mitigate this disturbance at two levels: B-Adapt acquires adaptive exposure brackets to cover the scene dynamic range while promoting photo…

### 2. Degeneracy-Orthogonal Geometric Constraints for LiDAR SLAM

- **arXiv**: [2609.36753v1](https://arxiv.org/abs/2609.36753v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.36753v1)
- **作者**: Minseo Kim, Yina Kim, Jinhwa Hwang et al.
- **发表**: 2026-09-29  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Autonomous robot navigation relies on simultaneous localization and mapping (SLAM) to estimate motion and maintain an accurate pose within an environment. However, in axially uniform corridors such as long tunnels and pipelines, LiDAR odometry is fundamentally limited by unconstrained drift along the feature-weak travel direction. This structural degeneracy…

### 3. Chain-SLAM: Globally Consistent Backend for Multi-Session LiDAR SLAM via Chained Loop Closure

- **arXiv**: [2609.12221v1](https://arxiv.org/abs/2609.12221v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.12221v1)
- **作者**: Zhiheng Li, Xinhao Liu, Juexiao Zhang et al.
- **发表**: 2026-09-10  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Maintaining consistency over long spatial and temporal horizons remains a fundamental challenge in large-scale LiDAR SLAM, particularly when integrating maps collected across multiple sessions. We present Chain-SLAM, a LiDAR SLAM backend enabling online multi-session map alignment and reuse with global consistency at large scale. We implement a chained loop…

### 4. Generative adversarial imitation learning for robot swarms: Learning from human demonstrations and trained policies

- **arXiv**: [2603.02783v1](https://arxiv.org/abs/2603.02783v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.02783v1)
- **作者**: Mattes Kraus, Jonas Kuckling
- **发表**: 2026-03-03  ·  **类别**: cs.RO, cs.LG, cs.MA
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, robots are supposed to learn from demonstrations of the desired behavior. Most of the work in imitation learning for swarm robotics provides the demonstrations as rollouts of an existing policy. In this work, we provide a framework based on generative adversarial imitation learning that aims to learn collective behaviors from human de…

### 5. End-to-End Deep Imitation Learning: Robot Soccer Case Study

- **arXiv**: [1807.09205v1](https://arxiv.org/abs/1807.09205v1)  ·  **PDF**: [link](https://arxiv.org/pdf/1807.09205v1)
- **作者**: Okan Aşık, Binnur Görer, H. Levent Akın
- **发表**: 2018-06-28  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, behavior learning is generally done using the features extracted from the demonstration data. Recent deep learning algorithms enable the development of machine learning methods that can get high dimensional data as an input. In this work, we use imitation learning to teach the robot to dribble the ball to the goal. We use B-Human robo…

### 6. DPGS-SLAM: Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM for Dynamic Visual Sensing

- **arXiv**: [2611.12038v2](https://arxiv.org/abs/2611.12038v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.12038v2)
- **作者**: Yifan Luo, Takafumi Matsumaru, Vibekananda Dutta et al.
- **发表**: 2026-11-09  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: This paper presents DPGS-SLAM (Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM) for dense mapping in environments containing dynamic objects. Objects in dynamic motion remain a significant challenge for dense visual SLAM since dynamic observations can contaminate camera tracking and scene reconstruction. Although 3DGS (3D Gaussian spl…

### 7. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

### 8. Unblur-SLAM: Dense Neural SLAM for Blurry Inputs

- **arXiv**: [2603.26810v1](https://arxiv.org/abs/2603.26810v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.26810v1)
- **作者**: Qi Zhang, Denis Rozumny, Francesco Girlanda et al.
- **发表**: 2026-03-26  ·  **类别**: cs.CV, eess.IV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: We propose Unblur-SLAM, a novel RGB SLAM pipeline for sharp 3D reconstruction from blurred image inputs. In contrast to previous work, our approach is able to handle different types of blur and demonstrates state-of-the-art performance in the presence of both motion blur and defocus blur. Moreover, we adjust the computation effort with the amount of blur in…

### 9. Query Quantized Neural SLAM

- **arXiv**: [2412.16476v1](https://arxiv.org/abs/2412.16476v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2412.16476v1)
- **作者**: Sijia Jiang, Jing Hua, Zhizhong Han
- **发表**: 2024-12-21  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural implicit representations have shown remarkable abilities in jointly modeling geometry, color, and camera poses in simultaneous localization and mapping (SLAM). Current methods use coordinates, positional encodings, or other geometry features as input to query neural implicit functions for signed distances and color which produce rendering errors to d…

### 10. GEMOR-GS: Global Extrinsic-calibration-refined Mapping and Online Relocalization for 3D Gaussian-Splatting SLAM

- **arXiv**: [2611.13528v2](https://arxiv.org/abs/2611.13528v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.13528v2)
- **作者**: Ming Ding, Yuchen Yang, Xinyu Wu et al.
- **发表**: 2026-11-10  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Photorealistic and metrically consistent world representations are a primary requirement for LiDAR--inertial--visual SLAM systems that serve robots over continuous operation. 3D Gaussian splatting makes such representations attainable by supplying an explicit, renderable, and queryable scene model. We present GEMOR-GS (Global Extrinsic-calibration-refined M…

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

## 🧭 导航 / 路径规划 (2 篇)

### 1. Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation

- **arXiv**: [2612.09771v1](https://arxiv.org/abs/2612.09771v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09771v1)
- **作者**: Lihao Wang, Jienan Chen, Yunze Xiao et al.
- **发表**: 2026-12-06  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Robots that search for an object with a camera can explore where it is likely to be, but they find the target only once it comes into view and cannot tell it from other objects of its kind. Many target devices already emit wireless signals (such as Wi-Fi and BLE), which pass through walls and could tell the robot where to search and which object is the targ…

### 2. Accuracy potential of visual localization exploiting high-end street-level imagery

- **arXiv**: [2607.24409v2](https://arxiv.org/abs/2607.24409v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2607.24409v2)
- **作者**: Jonas Meyer, Stephan Nebiker, Pascal Theiler et al.
- **发表**: 2026-07-27  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 4  ·  **📌 info**
- **摘要**: Many applications, such as surveying, autonomous navigation, robotics and augmented reality, require accurate pose information with respect to a reference frame. Visual localization can complement GNSS positioning, whose availability and accuracy are often limited. However, the accuracy potential of visual localization has not yet been systematically invest…

## 🤏 软体机器人 / 柔性控制 (3 篇)

### 1. Efficient Task-Space Control of Bellows-Actuated Soft Robotic Arms via Configuration-Aware Prediction

- **arXiv**: [2612.09247v1](https://arxiv.org/abs/2612.09247v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09247v1)
- **作者**: Yu Mei, Shangyuan Yuan, Xiaobo Tan
- **发表**: 2026-12-05  ·  **类别**: cs.RO, eess.SY
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Soft robotic arms offer safe and compliant manipulation across diverse applications. However, most offer limited axial deformation and payload, restricting their workspace and applications. In this article, we introduce a modular soft robotic arm constructed from 3D-printed pneumatic bellows, whose segments achieve a 3.2 length ratio, a 92.9-degree bending…

### 2. Expanded Capabilities of Isoperimetric Robots through Eulerian Routing

- **arXiv**: [2612.08352v1](https://arxiv.org/abs/2612.08352v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.08352v1)
- **作者**: Jacob Ledesma, Mihai Stanciu, Spencer Stowell et al.
- **发表**: 2026-12-04  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Isoperimetric truss robots are soft robots that change shape by redistributing edge length using roller actuators located on their nodes while conserving perimeter. Current construction methods route structural members into triangles, limiting material transfer to individual planar faces, and restricting designs to graphs composed of triangles sharing no ed…

### 3. A Principled Methodology for Motion Planning of Novel Robots: A Case Study on the Multi-Stable Robot

- **arXiv**: [2612.03681v1](https://arxiv.org/abs/2612.03681v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03681v1)
- **作者**: Eyal Weiss, Yoav Harpaz, Lior Salem et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: The emergence of non-standard robotic platforms, such as the Multi-Stable Robot (MSR), presents a practical challenge: off-the-shelf motion planners are frequently inapplicable, yet the underlying computational bottlenecks often do not require entirely novel algorithmic paradigms. In this paper, we present a systematic methodology for constructing an effect…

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
1. [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1) — score 24
2. [PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations](https://arxiv.org/abs/2612.09076v1) — score 21
3. [Dex-DAgger: Correcting Dexterous Hand Policies with a Compliant Active Leader Glove](https://arxiv.org/abs/2612.10550v1) — score 17

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 2 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
