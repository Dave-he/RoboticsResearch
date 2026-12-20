# 机器人研究每日摘要 · 2026-12-21

> 自动生成,共 114 篇命中论文。

> ⚠️ **本次抓取不完整** —— 以下内容缺失,引用前请注意:
> - GitHub 仓库: 1/8 个查询失败(robotics manipulation),仓库条目可能偏少

## 🧠 视觉-语言-动作模型 (VLA) (6 篇)

### 1. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- **arXiv**: [2612.13611v1](https://arxiv.org/abs/2612.13611v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13611v1)
- **作者**: Zijing Hu, Fengda Zhang, Kesen Zhao et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning…

### 2. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 3. DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising

- **arXiv**: [2612.29037v1](https://arxiv.org/abs/2612.29037v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29037v1)
- **作者**: Yuanhao Guo, Junhao Tan, Hejun Zhang et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Flow-matching action experts in world action models (WAMs) and vision-language-action models (VLAs) typically generate action chunks through iterative denoising. Can direct prediction reduce computation while preserving control performance? We introduce DirectAct, a deterministic approach that preserves the architecture of both the conditioning backbone and…

### 4. One Space, Dynamically Many Detectors: OOD and Few-Shot Detection of Adversarial Inputs to VLA Policies, Toward Self-Evolving Robot Defenses

- **arXiv**: [2612.28459v1](https://arxiv.org/abs/2612.28459v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28459v1)
- **作者**: Jonathan Brokman, Sindhu Padakandla, Roman Vainshtein
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Vision-language-action (VLA) policies are vulnerable to adversarial patches, pixel perturbations, malicious instructions, and backdoor triggers. Attacks arising mid-execution are particularly dangerous, as they can induce irreversible physical damage. Existing defences face a trade-off: out-of-distribution (OOD) detectors can identify unseen threats, while…

### 5. WindowWorld0: The Interface Between Video Prediction and Robot Control

- **arXiv**: [2612.22650v1](https://arxiv.org/abs/2612.22650v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22650v1)
- **作者**: Bingye Chen, Hao Dong, Hongfei Niu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its design is organized around three interface decisions: each camera is encoded by its own pass through a shared frozen autoencoder, so a missing view contributes no tokens instead of pad…

### 6. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

## 🌐 具身智能 / 机器人基础模型 (7 篇)

### 1. RAMP: Risk-Aware Memory-Guided Planning for Embodied Agents

- **arXiv**: [2612.25795v1](https://arxiv.org/abs/2612.25795v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25795v1)
- **作者**: Ziyang Sun, Rundong Jia, Yuhang Wang et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Embodied agents operating under partial observability must decide when to act, acquire information, or stop. Past experience can inform these decisions only when its applicability is established and its evidence is connected to execution constraints. We present RAMP, a risk-aware memory-guided planning framework for embodied navigation. RAMP organizes sourc…

### 2. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 3. BlueprintAgent v2: Relation-Level Agent Control for Constructing Structural Digital Assets from Technical Drawings

- **arXiv**: [2612.26617v1](https://arxiv.org/abs/2612.26617v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.26617v1)
- **作者**: Zhouyuan Xu, Chen Yang, Haoyang Zhao et al.
- **发表**: 2026-12-16  ·  **类别**: cs.AI
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Computable structural digital assets of existing buildings provide a physical substrate for embodied-agent environments, physics-grounded world modeling, and lifecycle digital twins. Constructing these assets from scanned drawings remains largely manual because structural relations are distributed across high-resolution, information-dense sheets and jointly…

### 4. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 5. Stop Going Back and Forth: Closed-Loop Global Spatial Memory for Lifelong Object Navigation

- **arXiv**: [2612.28129v1](https://arxiv.org/abs/2612.28129v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28129v1)
- **作者**: Yuanfeng Hu, Zeyi Liu, Zixuan Chen et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Lifelong object navigation requires embodied agents to solve successive tasks in persistent environments while retaining and reusing knowledge acquired from experience. Existing methods build semantic and geometric memories from egocentric observations, then use VLMs to retrieve targets or select unexplored frontiers. Yet these local memories are fragmented…

### 6. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 7. PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- **arXiv**: [2612.20216v1](https://arxiv.org/abs/2612.20216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20216v1)
- **作者**: Calvin Joyce, Vela Benedicto, Jake Honma et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training da…

## 🦵 人形 / 足式机器人 (29 篇)

### 1. Hierarchical Policy Learning for Dexterous Manipulation: Status and Future

- **arXiv**: [2612.24999v2](https://arxiv.org/abs/2612.24999v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.24999v2)
- **作者**: Yunsong Zhou, Kailin Li, Xiaosong Jia et al.
- **发表**: 2026-12-15  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 21  ·  **🔥 read_now**
- **摘要**: Modeled on the human hand, multi-fingered dexterous hands can directly reuse the tools and manipulation strategies designed for human hands, and are therefore regarded as the key end effector for general-purpose embodied manipulation, whether mounted on humanoid robots or on robot arms. In recent years, simulation-based reinforcement learning, learning from…

### 2. Metamorphysics: A GPU Physics Engine for Real2Sim2Real Robotics

- **arXiv**: [2612.29337v1](https://arxiv.org/abs/2612.29337v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29337v1)
- **作者**: Erwin Coumans, Eric Heiden, Stan Birchfield
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Metamorphysics (MMP) is a GPU physics engine for real-to-sim modeling, policy training in simulation and sim-to-real transfer. It combines Bullet 4, the next generation of Bullet Physics, with articulated dynamics from the Tiny Differentiable Simulator and supports analytical and neural solvers. MMP runs a calibrated digital twin alongside a real robot. The…

### 3. Narcissus: Any-Video, Any-Robot Real-to-Sim for Sim-to-Real Agent Evolution

- **arXiv**: [2612.26114v1](https://arxiv.org/abs/2612.26114v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.26114v1)
- **作者**: Jin Cao, Wenkun He, Shixun Huang et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: A visually convincing real-to-sim replay does not guarantee a controller will survive on physical hardware. For embodied agents, a digital twin pays off when it serves real-to-sim for sim-to-real--letting agents practice under realistic hardware quirks, deploy to the robot, and use real logs to refine the twin. We present Narcissus, an open-source framework…

### 4. Floating-Base Distillation: Accelerating RL Skill Training over Humanoid Whole-Body Controllers

- **arXiv**: [2612.19425v1](https://arxiv.org/abs/2612.19425v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19425v1)
- **作者**: Devin Crowley, Aayam Shrestha, Alan Fern
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid skills are often trained with reinforcement learning (RL) on top of a whole-body controller (WBC) that exposes a floating-base interface. Through this interface, a task-specific skill controller issues arm targets and root commands for torso velocity and posture, while the WBC abstracts away the legs and drives their motors. Yet every training step…

### 5. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 6. Extending Behavior Foundation Models for Interaction-Aware Humanoid Control

- **arXiv**: [2612.26057v1](https://arxiv.org/abs/2612.26057v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.26057v1)
- **作者**: Kangning Yin, Weishuai Zeng, Xiang Zhuo et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of gene…

### 7. 3D Value Maps from Human Demonstrations for Learning Scene-Aware Humanoid Locomotion

- **arXiv**: [2612.19342v1](https://arxiv.org/abs/2612.19342v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19342v1)
- **作者**: Beichen Wang, Chujiang Wu, Yuen-Hei Yeung et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Learning scene-aware humanoid locomotion from human demonstrations requires simultaneously preserving spatial relations and bridging morphological variations across diverse demonstrators and target humanoids. Existing methods, such as motion retargeting, attempt to transfer demonstrator intent by enforcing human-to-humanoid posture similarity, which often l…

### 8. Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation

- **arXiv**: [2611.30173v1](https://arxiv.org/abs/2611.30173v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.30173v1)
- **作者**: Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera
- **发表**: 2026-11-23  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views an…

### 9. Learning Motion Priors for Robust Human-Like Path-Conditioned Humanoid Whole-Body Control

- **arXiv**: [2612.24638v1](https://arxiv.org/abs/2612.24638v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.24638v1)
- **作者**: Hang Zhou, Zhenqi Wei, Peiwen Lin et al.
- **发表**: 2026-12-15  ·  **类别**: cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Human-like path-conditioned humanoid locomotion presents two challenges. Local path commands underspecify whole-body coordination, and closed-loop policy adaptation can degrade motion priors learned from human demonstrations. We propose a three-stage framework that transfers human locomotion priors to path-conditioned whole-body control. First, a state-cond…

### 10. SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning

- **arXiv**: [2612.22962v1](https://arxiv.org/abs/2612.22962v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22962v1)
- **作者**: Sangli Teng, Huixuan Cheng, Andy Yat Ho Liu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO, cs.LG, eess.SY
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: General and expressive humanoid whole-body control requires tracking diverse human motions while maintaining safety in the physical world. In this work, we present SuperSafe, a whole-body humanoid control framework that jointly synthesizes a safe tracking policy and its candidate forward invariant set as the safety certificate. SuperSafe formulates humanoid…

## 🦾 操控 / 灵巧手 / 抓取 (39 篇)

### 1. GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?

- **arXiv**: [2612.28344v1](https://arxiv.org/abs/2612.28344v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28344v1)
- **作者**: Wenhui Huang, Tianyu Li, Yuman Gao et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 23  ·  **🔥 read_now**
- **摘要**: Recent work has shown that robot-use agents (RUA) can develop policies for gripper-based manipulation through online exploration and recursive self-improvement (RSI). Yet it remains unclear how far RUA can reach in dexterous manipulation across embodiments. A central challenge is that coordinating multiple fingers for stable manipulation requires physical k…

### 2. DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation

- **arXiv**: [2612.25982v1](https://arxiv.org/abs/2612.25982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25982v1)
- **作者**: Xiangyu Chen, Chuhao Zhou, Jiaxiao Shi et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Diverse hardware, sensing modalities, and learning algorithms offer complementary capabilities for dexterous manipulation, but fragmented implementations hinder their systematic investigation and integration. We present DextraVerse, a unified and versatile research platform that addresses this fragmentation through shared control and data interfaces connect…

### 3. WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming

- **arXiv**: [2612.29333v1](https://arxiv.org/abs/2612.29333v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29333v1)
- **作者**: Ziqian Wang, Haoyang Wu, Fan Yang et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step? We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch. During each rollout, the network controls the hand using joint and tactile…

### 4. Graph2Act-VLA: Enhancing Long-Horizon Manipulation with Object-Centric Graph Representations of Stage Goals

- **arXiv**: [2612.28606v1](https://arxiv.org/abs/2612.28606v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28606v1)
- **作者**: Shuai Shao, Yao Li, Chenxi Li et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Recent Vision-Language-Action (VLA) models have explored intermediate subgoal representations to guide action generation in long-horizon manipulation. However, existing representations face a fundamental trade-off: semantic subtasks provide concise task descriptions but lack explicit object-state and spatial constraints at the subgoal stage, whereas subgoal…

### 5. Web-VLA: Pretraining Generalist Vision-Language-Action Models on In-the-Wild Internet Videos

- **arXiv**: [2612.25745v1](https://arxiv.org/abs/2612.25745v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25745v1)
- **作者**: Feng Jiang, YuAn Wang, Yuntian Wang et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO, cs.CV, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Generalist Vision-Language-Action (VLA) models remain bottlenecked by manipulation data scale and diversity: robot-aligned sources such as teleoperation, handheld interfaces, and curated egocentric recordings ease domain alignment but face high collection cost and limited scene coverage, whereas open Internet videos offer rich objects, scenes, and skills ye…

### 6. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 7. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 8. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 9. Native-RUA: Learning to Use Robots Beyond Action Policies

- **arXiv**: [2612.28879v1](https://arxiv.org/abs/2612.28879v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28879v1)
- **作者**: Zidong Wang, Bolun Wang, Zile Wang et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Robot manipulation requires precise motion and the ability to revise a plan when the scene changes or a motion fails. Vision-language-action (VLA) and world-action models (WAMs) learn short-horizon actions. Robot-use agents extend pretrained vision-language models (VLMs) to multi-turn control, often delegating perception and grasping to external modules or…

### 10. Think, SteerACT, and Verify: Orchestrating Intent-Driven Robot Systems in Real Time

- **arXiv**: [2612.24688v2](https://arxiv.org/abs/2612.24688v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.24688v2)
- **作者**: Qianpu Sun, Jiajun Li, Ying Li et al.
- **发表**: 2026-12-15  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: End-to-end robot foundation models, such as vision-language-action (VLA) and world action models (WAMs), face two bottlenecks in long-horizon manipulation. First, fine-tuning pretrained backbones on robot data causes catastrophic forgetting. Second, jointly training vision, language, and action in one model creates prohibitive data demands. Meanwhile, exist…

## 🎓 模仿学习 / 强化学习 (14 篇)

### 1. SurgForge: A Multi-Physics Simulation and Synthetic Data Platform for Surgical Robot Learning

- **arXiv**: [2612.23756v1](https://arxiv.org/abs/2612.23756v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.23756v1)
- **作者**: Yunxi Tang, Shutao Zhang, Zixing Jiang et al.
- **发表**: 2026-12-15  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Autonomous surgical robotics has made signifi- cant progress in both ex vivo and in vivo settings. However, real-world surgical interaction data, particularly synchronized robot states, actions, and visual observations, remain scarce. Simulation is therefore essential for scalable data generation, policy development, and systematic evaluation. Yet, existing…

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

### 8. Plann3r: Predicting Planning Costs Grounded in 3D

- **arXiv**: [2612.24826v1](https://arxiv.org/abs/2612.24826v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.24826v1)
- **作者**: Aditya Vadali, Krish Pandya, Vansh Garg et al.
- **发表**: 2026-12-15  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Planning paths or trajectories for robot navigation requires understanding scene geometry and traversability. Classic approaches rely on accurate 3D maps to define occupancy based planning costs. Learning-based alternatives predict planning costs either in terms of distance to goal or temporal distance between images. However, the former overfits to the sce…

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

### 1. Hearing the Vehicle's Shadow: Vehicle-Related Transfer Functions for Acoustic Digital Twins

- **arXiv**: [2612.26433v1](https://arxiv.org/abs/2612.26433v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.26433v1)
- **作者**: Marvin Seegert, Johannes Betz
- **发表**: 2026-12-16  ·  **类别**: cs.SD, cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Microphones on autonomous vehicles can detect sirens and occluded road users, and road-acoustics simulators increasingly supply training and test data for these functions. Yet these acoustic digital twins model microphones as points above ground, whereas sound from the far side reaches body-mounted microphones only around the vehicle, weaker and later. We i…

## 🤏 软体机器人 / 柔性控制 (7 篇)

### 1. SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation

- **arXiv**: [2612.28667v1](https://arxiv.org/abs/2612.28667v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28667v1)
- **作者**: Nilay Kushawaha, Carlo Alessi, Satvik Sharma et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vati…

### 2. Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling

- **arXiv**: [2612.15202v1](https://arxiv.org/abs/2612.15202v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15202v1)
- **作者**: Anup Teejo Mathew, Anees Peringal, Daniele Caradonna et al.
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.GR, physics.comp-ph
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Safe and adaptive physical interaction is one of the defining principles of soft robotics. These interactions often involve fast, highly dynamic motions with large deformations. While contact mechanics has matured for rigid-body dynamics, simulating such interactions accurately and efficiently for highly deformable and dynamic robots remains an open problem…

### 3. Highly Stretchable Additively Manufactured Capacitive Proximity and Tactile Sensors for Soft Robotic Systems

- **arXiv**: [2612.18760v1](https://arxiv.org/abs/2612.18760v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18760v1)
- **作者**: Mohammad Alshawabkeh, Hosam Alagi, Stefan Escaida Navarro et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Soft robotics are considered one of the most promising approaches towards fully collaborative robotic devices. Soft robotic systems are intrinsically safe due to their compliant nature. Using additive fabrication for the development of soft capacitive sensors, enables high flexibility and individualization capabilities in terms of design and material proper…

### 4. Analytic policy gradients for contact-rich loco-manipulation in soft robots

- **arXiv**: [2612.15864v1](https://arxiv.org/abs/2612.15864v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15864v1)
- **作者**: Luke Strgar, Sam Kriegman
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: Analytic policy gradients are widely considered impractical for contact-rich manipulation, where contact discontinuities induce bias and stiff or chaotic dynamics can produce high-variance estimates and exploding gradients over long horizons. Contrary to this view, we demonstrate contact-rich, soccer-inspired loco-manipulation in soft robots with up to 2,42…

### 5. Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli

- **arXiv**: [2612.25893v1](https://arxiv.org/abs/2612.25893v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25893v1)
- **作者**: Kawinna Nipatphonsakun, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Phase-change actuators provide a compact approach for untethered soft robotics by converting thermal energy into volumetric expansion of a working fluid. This study investigates a phase-change pouch actuator operating in a hybrid air-water environment, where thermal excitation and buoyancy jointly influence motion. A pouch filled with HFE-71DE was integrate…

### 6. Flat Tube Bending Actuator for Shape-Changing Wearable Technology

- **arXiv**: [2612.25878v1](https://arxiv.org/abs/2612.25878v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25878v1)
- **作者**: Kawinna Nipatphonsakun, Ikumi Hayashi, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Shape-changing garments have gained increasing attention in wearable technology due to their potential applications in adaptive wearables, assistive technology, and soft robotics. This paper presents the design, fabrication, and experimental evaluation of a flat tube bending actuator, focusing on air pressure, flat tube design, and resulting deformation. Th…

### 7. Division of labour in soft electrostatic muscles

- **arXiv**: [2612.13415v2](https://arxiv.org/abs/2612.13415v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13415v2)
- **作者**: Amirhossein Kazemipour, Misato Sonoda, Thomas J. K. Buchner et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Soft robots in contact must move, hold position and yield, but these functions often remain coupled within one actuator. For short-stroke artificial muscles, this coupling limits travel under load and ties holding and yielding to the same actuator response. Here we show that soft muscles can separate these functions when the element carrying the load betwee…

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
1. [GrimoDex: How Far Can Robot-Use Agents Reach in Cross-Embodiment Dexterous Manipulation?](https://arxiv.org/abs/2612.28344v1) — score 23
2. [Hierarchical Policy Learning for Dexterous Manipulation: Status and Future](https://arxiv.org/abs/2612.24999v2) — score 21
3. [DextraVerse: A Unified Platform for Tactile-Rich Bimanual Dexterous Manipulation](https://arxiv.org/abs/2612.25982v1) — score 19

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
