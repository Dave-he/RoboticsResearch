# 机器人研究每日摘要 · 2026-12-15

> 自动生成,共 121 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (9 篇)

### 1. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- **arXiv**: [2612.13611v1](https://arxiv.org/abs/2612.13611v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13611v1)
- **作者**: Zijing Hu, Fengda Zhang, Kesen Zhao et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning…

### 2. Man in the Middle of the Robot: Action-in-Transit Attacks on Chunked Remote Vision-Language-Action Inference

- **arXiv**: [2612.17963v1](https://arxiv.org/abs/2612.17963v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.17963v1)
- **作者**: Yichiet Aun, Yu Liang Lai, Juan Meng et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.CR
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Remote vision-language-action (VLA) inference transmits action chunks that robots execute before receiving further policy feedback, exposing control to interference between prediction and execution. Whereas prior VLA attacks target model inputs, weights or training data, we evaluate five action-in-transit attacks -- delay, selective holding, replay, bounded…

### 3. Brain-VPA: A Unified Eight-Part Cortico-Cerebellar Architecture for Multi-Rate Embodied Control

- **arXiv**: [2612.16461v1](https://arxiv.org/abs/2612.16461v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16461v1)
- **作者**: Yeonseok Lee
- **发表**: 2026-12-10  ·  **类别**: cs.RO, cs.AI, cs.LO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Monolithic vision-language-action (VLA) models keep a multi-billion-parameter decoder inside the control loop, where batch-one DRAM bandwidth bounds the decision rate: a 3B-parameter FP16 autoregressive decoder on a 68 GB/s edge module needs at least 353 ms for one four-token command. Vision-Predictor-Action (VPA) and Aero-VPA remove language decoding from…

### 4. Beyond Task Success in Language-Conditioned Robotics

- **arXiv**: [2612.18169v1](https://arxiv.org/abs/2612.18169v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18169v1)
- **作者**: Margareta A. Kulcsar, Ege Gursoy, Raffaella Bernardi et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Natural language offers a way to connect human intentions with robot actions. Understanding this connection requires examining how instructions are represented and translated into behavior. We bring together two empirical studies that examine this process in learned policies and language-guided control. The first investigates language grounding after finetu…

### 5. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 6. SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models

- **arXiv**: [2612.09158v1](https://arxiv.org/abs/2612.09158v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09158v1)
- **作者**: Jiaqian Zhu, Yang Zhang
- **发表**: 2026-12-05  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training. Building upon these models, hierarchical systems decompose a long-horizon instruction into subgoals with the planner and execute each subgoal with the policy. However, these systems query the plan…

### 7. From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

- **arXiv**: [2612.17072v2](https://arxiv.org/abs/2612.17072v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.17072v2)
- **作者**: Peiyan Li, Tianyi Xia, Yunfan Lou et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agen…

### 8. Residual Velocity Steering: Adapting Frozen Flow VLAs Beyond Demonstrations

- **arXiv**: [2612.18383v1](https://arxiv.org/abs/2612.18383v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18383v1)
- **作者**: Xinghua Guo, Tianxiao Bao, Xinrong Zheng et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: A few demonstrations often cover only a small part of the workspace in which a robot must act. We study whether a frozen vision-language-action (VLA) policy can use these demonstrations to correct its actions while continuing to respond to the current scene. We introduce Residual Velocity Steering (RVS), a training-free, inversion-free adaptation method for…

### 9. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

## 🌐 具身智能 / 机器人基础模型 (9 篇)

### 1. VENOM: A Persistent Embodied Agent with Continuous Presence, Multi-Horizon Tasks, and Evidence-Preserving Memory

- **arXiv**: [2612.18131v1](https://arxiv.org/abs/2612.18131v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18131v1)
- **作者**: Yeyi Guan, Jihong Wang, Jiawei Tian et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Embodied agents that run over extended periods face overlapping perception, live user interruptions, ongoing physical actions, and delayed commitments on one timeline. Keeping a process alive is not enough in this setting. Mid-route corrections should replace only the affected step without dropping the broader goal. Late hardware callbacks must not overwrit…

### 2. ObsOcc: Observation-Structured Gaussian Occupancy for Embodied Scenes

- **arXiv**: [2612.18211v1](https://arxiv.org/abs/2612.18211v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18211v1)
- **作者**: Yanheng Wen, Jing Yang, Yuehai Chen et al.
- **发表**: 2026-12-11  ·  **类别**: cs.CV, cs.AI, cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Semantic occupancy prediction enables embodied agents to build 3D scene representations by integrating single-frame predictions into a streaming map. Existing ray-based Gaussian methods use rays for candidate sampling before independent regression, overlooking the relationships among candidates originating from the same pixel. For streaming mapping, dense G…

### 3. Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors

- **arXiv**: [2612.16873v1](https://arxiv.org/abs/2612.16873v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16873v1)
- **作者**: Baichen Fan, Chongxi Meng, Zhipeng Wang et al.
- **发表**: 2026-12-10  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Open-vocabulary object detection (OVOD) recognizes objects beyond a fixed training vocabulary, a capability valuable for embodied agents, mobile robots, and other edge perception systems, where computational resources are often limited. Binary quantization can reduce arithmetic cost. In dense prediction, the head still processes every feature location, and…

### 4. Spatially-Grounded Lifelong Memory for Safe Task Planning of Embodied Agents

- **arXiv**: [2612.16165v1](https://arxiv.org/abs/2612.16165v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16165v1)
- **作者**: Siyuan Li, Zhiyong Lu, Taiyan Lang et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Embodied agents operating in open-world environments require lifelong learning capabilities to accumulate knowledge and accomplish a stream of diverse tasks continuously. Recent advances in large Vision-Language Models (VLMs) have revolutionized high-level task planning for embodied agents through rich semantic priors and zero-shot reasoning, but ensuring p…

### 5. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 6. Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning

- **arXiv**: [2612.14359v1](https://arxiv.org/abs/2612.14359v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.14359v1)
- **作者**: Sehyeok Kang, Se-Young Yun
- **发表**: 2026-12-09  ·  **类别**: cs.LG, cs.MA, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions…

### 7. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 8. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 9. Agentic Policies: A Tutorial

- **arXiv**: [2612.06301v1](https://arxiv.org/abs/2612.06301v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06301v1)
- **作者**: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision…

## 🦵 人形 / 足式机器人 (34 篇)

### 1. Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

- **arXiv**: [2612.11498v1](https://arxiv.org/abs/2612.11498v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11498v1)
- **作者**: Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 20  ·  **🔥 read_now**
- **摘要**: Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and…

### 2. $Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

- **arXiv**: [2612.18396v1](https://arxiv.org/abs/2612.18396v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18396v1)
- **作者**: Sheng Yin, Rui Li, Jiabao Tang et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.CV, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper…

### 3. OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation

- **arXiv**: [2612.16075v2](https://arxiv.org/abs/2612.16075v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16075v2)
- **作者**: Keqi Zhu, Zhengyao Wang, Zixuan Li et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Whole-body controllers keep humanoids balanced, but adapting them to precision manipulation typically requires retraining. Retraining lower bodies or learning task-specific residuals is costly and range-limited, whereas directly overriding arm joints alters encoder feedback to the base policy and triggers arm-body conflict. We present OnCue, a deployment-ti…

### 4. Motion2Force: Motion-Conditioned Interaction-Force Augmentation for Humanoid Whole-Body Control

- **arXiv**: [2612.12764v1](https://arxiv.org/abs/2612.12764v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.12764v1)
- **作者**: Dixuan Jiang, Weitao Zhang, Gangyang Li et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid robots can imitate complex whole-body motions from kinematic demonstrations, but these demonstrations typically lack interaction-force information, making it difficult to construct diverse training loads compatible with a given motion. Random-force augmentation may introduce loads inconsistent with motion dynamics, whereas explicit-object training…

### 5. AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing

- **arXiv**: [2612.12289v1](https://arxiv.org/abs/2612.12289v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.12289v1)
- **作者**: Jason Chen, Toan Nguyen, Yue Wang et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, withou…

### 6. HumanoidDojo: A Comprehensive Humanoid Loco-Manipulation Benchmark for Whole-Body Coordination and Long-Horizon Tasks

- **arXiv**: [2612.11989v1](https://arxiv.org/abs/2612.11989v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.11989v1)
- **作者**: Erxin Guo, Jiaxu Kang, Yucheng Huang et al.
- **发表**: 2026-12-07  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Despite significant advances in humanoid locomotion and manipulation, existing benchmarks primarily evaluate individual skills or their sequential compositions, overlooking the demands of whole-body coordination over long horizons. Hand dexterity and tactile perception, both central to human manipulation, also remain underrepresented. To address this gap, w…

### 7. Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

- **arXiv**: [2612.18668v1](https://arxiv.org/abs/2612.18668v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18668v1)
- **作者**: Thinker Team, Peng Gao, Jichao Jiao et al.
- **发表**: 2026-12-11  ·  **类别**: cs.AI, cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation. {Thin…

### 8. EmbodiChain: Generative Simulation and Model Learning for Physical AI

- **arXiv**: [2612.18550v1](https://arxiv.org/abs/2612.18550v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18550v1)
- **作者**: Yueci Deng, Junhui Chen, Yulong Wu et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Physical AI requires learning both how the physical world evolves and how embodied agents can act within it. Scaling these capabilities calls for diverse, physically grounded experience and computational models that support prediction, interaction, and decision-making. We present EmbodiChain, a unified platform that connects Generative Simulation with neura…

### 9. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 10. SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation

- **arXiv**: [2612.14607v3](https://arxiv.org/abs/2612.14607v3)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.14607v3)
- **作者**: Xukun Qin, Pingrui Zhang, Haotian Wang et al.
- **发表**: 2026-12-09  ·  **类别**: cs.LG, cs.AI
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Training generalist embodied agents requires massive closed-loop interaction across manipulation, legged locomotion, indoor navigation, and 3D flight in one physical world. Yet existing simulators lock physics to heavy graphics pipelines, creating a visual concurrency wall: opening photorealistic cameras collapses single-GPU concurrency to ~1,000 worlds and…

## 🦾 操控 / 灵巧手 / 抓取 (38 篇)

### 1. REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation

- **arXiv**: [2612.16579v1](https://arxiv.org/abs/2612.16579v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16579v1)
- **作者**: Wolin Liang, Yirui Yuan, Chenxu Zhang et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: A dexterous hand can change how it holds a tool after picking it up, and tool use often requires it: a claw hammer picked for striking must be rotated in the hand before it can pry, closed scissors must be opened before cutting, and a pencil held eraser-end forward must be flipped before writing. Task-oriented grasping chooses a grasp once, before the pick;…

### 2. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 3. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 4. Dataset as Policy: Generalizing Dexterity through Agentic Composition

- **arXiv**: [2612.14378v1](https://arxiv.org/abs/2612.14378v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.14378v1)
- **作者**: Jingliang Li, Daoyuan Zhu, Jindou Jia et al.
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Imitation learning has brought fine manipulation to multi-fingered robot hands, but every new object, scene, or task still calls for new teleoperated demonstrations and further training. Coding agents built on large language models follow new instructions without robot data, yet they struggle to produce the contact-rich finger motion that dexterous manipula…

### 5. Bridging the Near-Field Blind Spot: Phase-Selective Geometric Guidance for Dexterous VLAs

- **arXiv**: [2612.12606v1](https://arxiv.org/abs/2612.12606v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.12606v1)
- **作者**: Bihui Yin, Jiayun Li, Kai Miao et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Fine-grained dexterous manipulation with Vision-Language-Action (VLA) policies requires precise near-field perception, but wrist RGB is scale-ambiguous and suffers end-effector occlusion. We hypothesize that wrist-mounted direct Time-of-Flight (dToF) sensing can bridge this near-field geometric gap via metric depth, and that its control utility is not unifo…

### 6. DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training

- **arXiv**: [2612.18062v1](https://arxiv.org/abs/2612.18062v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18062v1)
- **作者**: Fuqiang Zhao, Wenjun Zhu, Qian Liu
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Dynamic multi-fingered grasping is limited by scarce sequence data and costly planning in high-DoF hand-arm spaces. Synthesizing such data via forward-chaining reinforcement learning often exploits simulation loopholes, yielding unnatural and physically unexecutable hand configurations. To circumvent these limitations, we introduce the Reverse Trajectory St…

### 7. PLAMI: Efficient Robot Agents for Long-Horizon Manipulation

- **arXiv**: [2612.19034v1](https://arxiv.org/abs/2612.19034v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19034v1)
- **作者**: Sara Pieri, Paul Pacaud, Josef Sivic et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Vision-language-action models (VLAs) provide efficient action execution but remain limited in long-horizon reasoning and failure recovery. General-purpose agents offer complementary reasoning and adaptation capabilities, yet direct robot control incurs substantial inference overhead. Combining these approaches requires an effective interface for coordinatin…

### 8. Visual Thought Action Model: Grounding Video Foundation Models for Generalizable Robot Manipulation

- **arXiv**: [2612.19032v1](https://arxiv.org/abs/2612.19032v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19032v1)
- **作者**: Juncheng Mu, Chengyu Bai, Longfei Li et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Powerful general-purpose video foundation models offer a promising source of transferable manipulation knowledge beyond costly robot demonstrations. Yet visual instruction following does not directly translate into effective closed-loop robot control. We introduce Visual Thought Action (VTA), an agentic framework that grounds pretrained video priors in robo…

### 9. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 10. Rethinking Exploration in Online RL with Diffusion-Based Robot Policies

- **arXiv**: [2612.17766v1](https://arxiv.org/abs/2612.17766v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.17766v1)
- **作者**: Zeeshan Khan, Javier Alejandro Lopetegui Gonzalez, Paul Pacaud et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover. Guided by an inference-time study of pretrained polici…

## 🎓 模仿学习 / 强化学习 (14 篇)

### 1. Monocular-Inertial Multi-Gate State Estimation for Real-Time Autonomous Drone Racing

- **arXiv**: [2612.19001v1](https://arxiv.org/abs/2612.19001v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19001v1)
- **作者**: Rodrigo Da-Silva-Gomez, Javier Melero-Deza, Rafael Perez-Segui et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Autonomous drone racing requires traversing a known sequence of gates at high speed while localizing onboard without GPS, where small errors rapidly lead to failure. Visual-inertial odometry (VIO), the standard solution, accumulates drift and degrades under motion blur in aggressive flight. Gates at known positions can remove this drift, as each detection p…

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
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: This paper presents DPGS-SLAM (Diffusion-Prior and Provenance-Aware Monocular Gaussian Splatting SLAM) for dense mapping in environments containing dynamic objects. Objects in dynamic motion remain a significant challenge for dense visual SLAM since dynamic observations can contaminate camera tracking and scene reconstruction. Although 3DGS (3D Gaussian spl…

### 7. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

### 8. Loom: Leveraging In-situ Smart Speakers for Scalable Neural Floorplan Inference

- **arXiv**: [2612.14390v1](https://arxiv.org/abs/2612.14390v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.14390v1)
- **作者**: Sheng Lyu, Yuemin Yu, Chenshu Wu
- **发表**: 2026-12-09  ·  **类别**: cs.SD, cs.AI, cs.MM
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Accurate indoor floorplans are foundational for emerging smart home applications. Yet, acquiring this geometry typically relies on intrusive dedicated hardware or active crowdsourced scanning, rendering widespread adoption impractical. In this paper, we present Loom, the first neural floorplan inference system that recovers room geometry using in-situ, comm…

### 9. C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots

- **arXiv**: [2612.13812v1](https://arxiv.org/abs/2612.13812v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13812v1)
- **作者**: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Predicti…

### 10. Unblur-SLAM: Dense Neural SLAM for Blurry Inputs

- **arXiv**: [2603.26810v1](https://arxiv.org/abs/2603.26810v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.26810v1)
- **作者**: Qi Zhang, Denis Rozumny, Francesco Girlanda et al.
- **发表**: 2026-03-26  ·  **类别**: cs.CV, eess.IV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: We propose Unblur-SLAM, a novel RGB SLAM pipeline for sharp 3D reconstruction from blurred image inputs. In contrast to previous work, our approach is able to handle different types of blur and demonstrates state-of-the-art performance in the presence of both motion blur and defocus blur. Moreover, we adjust the computation effort with the amount of blur in…

## 🗺️ SLAM / 视觉里程计 / 3D 感知 (9 篇)

### 1. SKiD-SLAM: Resource-Aware Distributed Multi-Robot LiDAR SLAM for Planetary Missions with Field Deployments at Analog Sites

- **arXiv**: [2610.38141v1](https://arxiv.org/abs/2610.38141v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.38141v1)
- **作者**: Hogyun Kim, Juwon Kim, Dongjin Cho et al.
- **发表**: 2026-10-28  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: Future planetary exploration missions require teams of robots to collaboratively map unknown environments under severe communication limits, constrained onboard computation, and no central infrastructure. In this field report, we present SKiD-SLAM, a distributed multi-robot LiDAR simultaneous localization and mapping (SLAM) system for such environments, and…

### 2. Spade-SLAM: Sparse Correspondence Anchors for Dense Self-Supervised Visual SLAM

- **arXiv**: [2611.01937v1](https://arxiv.org/abs/2611.01937v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.01937v1)
- **作者**: Julian Philipp Schmitt, Weirong Chen, Ganlin Zhang et al.
- **发表**: 2026-11-01  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: We introduce Spade-SLAM, a self-supervised dense visual SLAM framework that substantially narrows the long-standing performance gap to supervised methods in a zero-shot setting. By demonstrating that high-fidelity tracking can be achieved without explicit ground-truth pose and depth labels, our approach offers a highly effective and label-efficient alternat…

### 3. LIN-SLAM: Lightweight LiDAR--Inertial Neural SLAM for Real-Time Onboard Navigation

- **arXiv**: [2610.21199v1](https://arxiv.org/abs/2610.21199v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.21199v1)
- **作者**: Shiqi Che, Yijie Liu, Shuo Wang et al.
- **发表**: 2026-10-15  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **✅ 已研读**
- **摘要**: Geometric light detection and ranging (LiDAR)--inertial simultaneous localization and mapping (SLAM) provides efficient state estimation but lacks the continuous map representation and global refinement capabilities of neural implicit SLAM, while neural implicit methods remain computationally expensive. We propose Lightweight LiDAR--Inertial Neural SLAM (LI…

### 4. WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning

- **arXiv**: [2612.03881v1](https://arxiv.org/abs/2612.03881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03881v1)
- **作者**: Namtae Kim, Haebeom Jung, Jaesik Park
- **发表**: 2026-12-02  ·  **类别**: cs.CV
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Most visual SLAM systems assume a static scene, which can limit tracking and reconstruction accuracy in dynamic environments. We present WildFlow, a monocular dynamic SLAM pipeline that learns per-pixel uncertainty online from optical flow. The predicted uncertainty reduces the influence of dynamic object on camera tracking. We robustly fit rigid flow to op…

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

## 🧪 仿真 / Sim2Real (1 篇)

### 1. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice

- **arXiv**: [2612.18043v1](https://arxiv.org/abs/2612.18043v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18043v1)
- **作者**: Zhiling Chen, Jingzhan Ge, Guanxiang Jing et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Precision assembly can leave parts tilted or partially seated even when visual observations suggest success. Learning to recover requires practice that captures these physical failures and adapts to the robot's changing capabilities. We present RePract, a real-to-sim-to-real framework that couples recovery skill learning with adaptive practice generation. S…

## 🤏 软体机器人 / 柔性控制 (5 篇)

### 1. Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling

- **arXiv**: [2612.15202v1](https://arxiv.org/abs/2612.15202v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15202v1)
- **作者**: Anup Teejo Mathew, Anees Peringal, Daniele Caradonna et al.
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.GR, physics.comp-ph
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Safe and adaptive physical interaction is one of the defining principles of soft robotics. These interactions often involve fast, highly dynamic motions with large deformations. While contact mechanics has matured for rigid-body dynamics, simulating such interactions accurately and efficiently for highly deformable and dynamic robots remains an open problem…

### 2. Highly Stretchable Additively Manufactured Capacitive Proximity and Tactile Sensors for Soft Robotic Systems

- **arXiv**: [2612.18760v1](https://arxiv.org/abs/2612.18760v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18760v1)
- **作者**: Mohammad Alshawabkeh, Hosam Alagi, Stefan Escaida Navarro et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Soft robotics are considered one of the most promising approaches towards fully collaborative robotic devices. Soft robotic systems are intrinsically safe due to their compliant nature. Using additive fabrication for the development of soft capacitive sensors, enables high flexibility and individualization capabilities in terms of design and material proper…

### 3. Analytic policy gradients for contact-rich loco-manipulation in soft robots

- **arXiv**: [2612.15864v1](https://arxiv.org/abs/2612.15864v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15864v1)
- **作者**: Luke Strgar, Sam Kriegman
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Analytic policy gradients are widely considered impractical for contact-rich manipulation, where contact discontinuities induce bias and stiff or chaotic dynamics can produce high-variance estimates and exploding gradients over long horizons. Contrary to this view, we demonstrate contact-rich, soccer-inspired loco-manipulation in soft robots with up to 2,42…

### 4. Division of labour in soft electrostatic muscles

- **arXiv**: [2612.13415v2](https://arxiv.org/abs/2612.13415v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13415v2)
- **作者**: Amirhossein Kazemipour, Misato Sonoda, Thomas J. K. Buchner et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Soft robots in contact must move, hold position and yield, but these functions often remain coupled within one actuator. For short-stroke artificial muscles, this coupling limits travel under load and ties holding and yielding to the same actuator response. Here we show that soft muscles can separate these functions when the element carrying the load betwee…

### 5. Nonlinear Model Order Reduction for Soft Robots: A Kernel-based Approach

- **arXiv**: [2612.12780v1](https://arxiv.org/abs/2612.12780v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.12780v1)
- **作者**: Sizhe Tian, Etienne M{é}nager, Yinoussa Adagolodjo et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: The finite element method can accurately simulate soft robot deformation, but its computational cost limits real-time applications. Model order reduction (MOR) lowers this cost by projecting the dynamics onto a low-dimensional space, usually via a linear basis from proper orthogonal decomposition (POD). This basis cannot adapt as the robot deforms, which co…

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
1. [Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World](https://arxiv.org/abs/2612.11498v1) — score 20
2. [REUSE: REgrasping for USE in Task-Conditioned In-Hand Manipulation](https://arxiv.org/abs/2612.16579v1) — score 17
3. [VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models](https://arxiv.org/abs/2612.13611v1) — score 16

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 2 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
