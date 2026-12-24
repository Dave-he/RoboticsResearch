# 机器人研究每日摘要 · 2026-12-25

> 自动生成,共 116 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (8 篇)

### 1. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- **arXiv**: [2612.13611v1](https://arxiv.org/abs/2612.13611v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13611v1)
- **作者**: Zijing Hu, Fengda Zhang, Kesen Zhao et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning…

### 2. Grounding Visual Evidence for Long-Range Language-Conditioned Navigation

- **arXiv**: [2612.36646v1](https://arxiv.org/abs/2612.36646v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36646v1)
- **作者**: Yufei Zhang, Zeyu Jiang, Kunpeng Tu et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Long-range language-conditioned visual navigation (LCVN) requires embodied agents to follow natural-language instructions across environments spanning hundreds of meters. Topology-based LCVN relies on visual appearance for target retrieval, map construction, and navigation, but appearance becomes an unreliable proxy for task relevance at long range: similar…

### 3. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 4. NUDGE: Efficient Structured Action Correction for Vision-Language-Action Models under Latency

- **arXiv**: [2612.38437v1](https://arxiv.org/abs/2612.38437v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38437v1)
- **作者**: Youngjin Hong, Tian Xie, Mingen Li et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Vision-language-action models bring about inference delays that can leave commands based on earlier observations, which leads to a temporal mismatch with the current robot state. We present NUDGE, an efficient per-step action corrector that adjusts delayed VLA commands using current robot state, visual feedback, and recent action history, without any langua…

### 5. Minecraft-CoT: Rethinking Reasoning Supervision for Embodied Agents

- **arXiv**: [2612.36183v1](https://arxiv.org/abs/2612.36183v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36183v1)
- **作者**: Hongbo Jin, Junfu Pu, Zixiang Liu et al.
- **发表**: 2026-12-22  ·  **类别**: cs.AI
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Supervising decision-time reasoning in embodied agents faces a fundamental information asymmetry: an offline annotator of a recorded demonstration observes the executed action and its outcome, whereas the acting policy must decide from pre-action context alone. In Minecraft, where agents coordinate first-person visual observations, interface cues, and inter…

### 6. Ordered Action Transport for Generative Robot Policies

- **arXiv**: [2612.37738v1](https://arxiv.org/abs/2612.37738v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.37738v1)
- **作者**: Guanting Ye, Wenhao Yu, Fangchuan Wang et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Generative robot policies, including vision-language-action models (VLAs) and world-action models (WAMs), generate an action chunk by jointly refining a sequence of action tokens, one per future action. These tokens inherit rotary position encoding (RoPE), which relates two tokens by how many steps apart they are. However, existing positional encodings repr…

### 7. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

### 8. WindowWorld0: The Interface Between Video Prediction and Robot Control

- **arXiv**: [2612.22650v2](https://arxiv.org/abs/2612.22650v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22650v2)
- **作者**: Bingye Chen, Hao Dong, Hongfei Niu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its design is organized around three interface decisions: each camera is encoded by its own pass through a shared frozen autoencoder, so a missing view contributes no tokens instead of pad…

## 🌐 具身智能 / 机器人基础模型 (6 篇)

### 1. EvolveSPI: A Self-Recursive Multi-Agent Framework for Social Proactive Intelligence in Embodied Agents

- **arXiv**: [2612.36417v1](https://arxiv.org/abs/2612.36417v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36417v1)
- **作者**: Kuofei Fang, Xinyi Che, Zheng Lian
- **发表**: 2026-12-22  ·  **类别**: cs.AI, cs.HC
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Social Proactive Intelligence (SPI) is the capacity of embodied agents to transcend mere task completion, enabling them to perceive nuanced social contexts and act in accordance with social conventions. However, most existing embodied agents fall short of truly understanding or proactively applying the social norms demanded by SPI. Drawing on Social Learnin…

### 2. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 3. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 4. Learning Embodied Spatial Hearing in Physically Faithful Acoustic Worlds

- **arXiv**: [2612.38003v1](https://arxiv.org/abs/2612.38003v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38003v1)
- **作者**: Zhiqi Ai, Han Cheng, Xi Xuan et al.
- **发表**: 2026-12-22  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Spatial hearing enables embodied agents to recognize what is sounding, localize where sounds come from, and associate sources across viewpoints. However, acquiring realistic, spatially synchronized audio--visual data at scale remains challenging. Real-world collection is costly, while acoustic simulators face a fidelity--speed trade-off: geometric methods n…

### 5. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 6. PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- **arXiv**: [2612.20216v1](https://arxiv.org/abs/2612.20216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20216v1)
- **作者**: Calvin Joyce, Vela Benedicto, Jake Honma et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training da…

## 🦵 人形 / 足式机器人 (30 篇)

### 1. LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control

- **arXiv**: [2612.39159v1](https://arxiv.org/abs/2612.39159v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39159v1)
- **作者**: Zeru Zhao, Junhao Li, Yujun Liang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control. We…

### 2. FOVI-Dex: Foveation enables efficient perceptive learning of dexterous manipulation in simulation

- **arXiv**: [2612.35975v1](https://arxiv.org/abs/2612.35975v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35975v1)
- **作者**: Nicholas M. Blauch, Nicolas Moenne-Loccoz, Jayjun Lee et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Simulation promises to support the next-generation of robot learning, yet training perception-native policies remains challenging and resource-intensive. Here, we combine foveated ray tracing with active perception to achieve large efficiency gains: compared to a uniform resolution baseline, our approach uses 8.8x less rays and 8.9x less vision tokens, supp…

### 3. Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives

- **arXiv**: [2612.39146v1](https://arxiv.org/abs/2612.39146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39146v1)
- **作者**: Irfan Tito Kurniawan, Guanda Li, Wei Zhu et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP),…

### 4. Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video

- **arXiv**: [2612.37691v1](https://arxiv.org/abs/2612.37691v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.37691v1)
- **作者**: Hojune Kim, Vishal Subbiah, Kota Kondo et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which…

### 5. Whole-Body Coordination in Mobile Manipulation: When, How, and to What End?

- **arXiv**: [2612.37522v1](https://arxiv.org/abs/2612.37522v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.37522v1)
- **作者**: Douyu Wu, Yinghua Hong, Gengxiong Zhuang et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We focus on whole-body coordination, a central problem in mobile manipulation. Body motion shapes what the hands can reach and exert, while physical interaction constrains how the body can move. For example, a good position for reaching a door handle may leave little room to pull it open, so the robot must start off to one side or move back as it pulls. Pri…

### 6. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots

- **arXiv**: [2612.35514v1](https://arxiv.org/abs/2612.35514v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35514v1)
- **作者**: Runpei Dong, Xialin He, Saurabh Gupta et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3…

### 7. ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation

- **arXiv**: [2612.34907v1](https://arxiv.org/abs/2612.34907v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34907v1)
- **作者**: Aocheng Luo, Shaoan Wang, Shihan Kong et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Online reinforcement learning (RL) has emerged as an effective approach to improving vision-and-language navigation beyond imitation learning. However, extending RL to multiple navigation tasks can undermine the performance of individual tasks. Empirically, a policy trained jointly on instruction following, object goal navigation and embodied visual trackin…

### 8. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 9. Beyond Incremental Trajectory: Diffusion Policy for Visual Navigation Centered on Absolute Trajectory Representations

- **arXiv**: [2612.36216v1](https://arxiv.org/abs/2612.36216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36216v1)
- **作者**: Yuan Ding, Bingxu Zhu, Nan Luo et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Visual navigation seeks continuous closed-loop generation of safe, coherent, executable trajectories from onboard visual observations. Diffusion-based navigation policies commonly generate sequences of motion increments, causing inference errors to accumulate and impair executability and geometric quality of generated trajectories. We propose ArcDP, an abso…

### 10. Generalizable Hip Exoskeleton Control for Community Ambulation via Sim-to-real Reinforcement Learning and Online Optimization

- **arXiv**: [2612.36710v1](https://arxiv.org/abs/2612.36710v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36710v1)
- **作者**: Zenian Liang, Zhimin Hou, Bin Li et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Providing effective exoskeleton assistance during community ambulation remains challenging due to diverse mechanical energy demands across locomotion modes and frequent mode transitions. This paper proposes a framework that integrates sim-to-real reinforcement learning~(RL) and efficient online optimization to achieve generalizable hip exoskeleton control.…

## 🦾 操控 / 灵巧手 / 抓取 (39 篇)

### 1. DexGauge: Benchmarking Dexterous Manipulation Beyond Task Success

- **arXiv**: [2612.38303v1](https://arxiv.org/abs/2612.38303v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38303v1)
- **作者**: Langyong Shi, Pengfei Wang, Runru Zhang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: A robot can prevent an object from falling either by gripping it tightly from the start or by tightening its grip when tactile sensors detect slippage. Task success alone cannot distinguish between these strategies. We introduce DexGauge, a simulation benchmark for evaluating vision-tactile-language-action policies in dexterous manipulation. Seven tasks cov…

### 2. TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation

- **arXiv**: [2612.39639v1](https://arxiv.org/abs/2612.39639v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39639v1)
- **作者**: Xingting Li, Yifan Han, Yue Yuan et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Contact-rich dexterous manipulation requires accurate geometric alignment and fine-grained multi-finger force regulation, yet single-view 3D policies suffer from hand self-occlusion and lack direct contact feedback. Existing visual-tactile methods often omit full 3D hand morphology or pool visual and tactile features globally, failing to link fingertip forc…

### 3. DexDual: Coordination-Aware and Contact-Guided Action Generation for High-DoF Bimanual Dexterous Manipulation

- **arXiv**: [2612.36161v1](https://arxiv.org/abs/2612.36161v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36161v1)
- **作者**: Di Wu, Hongqing Liu, Jiahao Zhu et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Existing methods typically treat both hands' multi-joint actions as a unified whole, without explicitly modeling dynamic inter-hand coordination or intra-hand finger-object contact, limiting adaptation to changing global coordination and local physical-interaction demands. To address this issue, we propose DexDual, an action-generation framework for high-Do…

### 4. DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

- **arXiv**: [2612.35449v1](https://arxiv.org/abs/2612.35449v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35449v1)
- **作者**: Sharpa, :, Shuai Chen et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for ag…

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

### 7. ShiftBack: Coordinated Spatial and Visual Correction for Imitation-Learned Robot Manipulation

- **arXiv**: [2612.32225v1](https://arxiv.org/abs/2612.32225v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32225v1)
- **作者**: Xinjian Deng, Zhixiang Wang, Yifeng Zhang et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: In robotic manipulation, imitation-learned policies typically perform well in in-distribution (ID) layouts but struggle with out-of-distribution (OOD) object configurations. Adapting these policies to new layouts often requires substantial additional data collection and policy retraining, even when the manipulation task remains unchanged. We propose ShiftBa…

### 8. Scaling Embodiments for Robot Manipulation

- **arXiv**: [2612.31577v1](https://arxiv.org/abs/2612.31577v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.31577v1)
- **作者**: Bo Ai, Shresth Grover, Darin Djapri et al.
- **发表**: 2026-12-18  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Robot foundation models underpin the vision of controlling any robot to perform any task, but existing robot datasets cover only a sparse set of embodiments, fundamentally limiting the breadth of cross-embodiment transfer. We introduce a training recipe that enables a single policy to control robots that differ in sensing, kinematics, dynamics, actuation, a…

### 9. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 10. Ego2Dex: Learning Dexterous Manipulation through Shared Human-Robot Hand Latents

- **arXiv**: [2612.39252v1](https://arxiv.org/abs/2612.39252v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39252v1)
- **作者**: Qingyu Fan, Yong Wang, Lei Zhou et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Collecting robot demonstrations for dexterous manipulation at scale is costly. Egocentric human demonstrations capture diverse hand-object interactions and provide scalable supervision for policy pretraining. However, transferring human hand-motion supervision to multiple robot hands requires an action interface that connects human poses with robot-specific…

## 🎓 模仿学习 / 强化学习 (15 篇)

### 1. LATCH: Sim-to-Real Visual-Force Learning to Assemble a Terminal into a Connector Housing with Recovery

- **arXiv**: [2612.38887v1](https://arxiv.org/abs/2612.38887v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38887v1)
- **作者**: Jaehyeok Oh, Yongmyeong Kwon, Joonhee Ryoo et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Inserting a crimped terminal into a connector housing is challenging because the flexible cable deforms and the housing occludes the terminal. A blocked terminal can bend the cable under further pushing. Real-world recovery demonstrations are costly. We present LATCH, a sim-to-real visual-force imitation learning framework for insertion and recovery. We inc…

### 2. Generalizable Racing at the Limit Directly from Hardware Interaction via Reinforcement Learning

- **arXiv**: [2612.38754v1](https://arxiv.org/abs/2612.38754v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38754v1)
- **作者**: Devdutt Subhasish, Henrik Hose, Bernd Frauenknecht et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Reinforcement learning (RL) is a popular method for pushing agile robots to their performance limits. Most RL approaches train policies in randomized simulation and deploy them on hardware. However, doing so requires substantial engineering to design accurate simulators and domain randomization strategies that capture complex near-limit dynamics. In this wo…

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

### 7. Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References

- **arXiv**: [2612.32457v1](https://arxiv.org/abs/2612.32457v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32457v1)
- **作者**: Jiahe Cui, Shuyao Shi, Yuze He et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Visual SLAM is a promising approach for localization and mapping in autonomous driving using cost-effective visual sensors. However, existing visual SLAM frameworks suffer from substantial cumulative drift in real-world driving scenarios. In this paper, we propose VI-SLAM, a system that leverages distributed intelligent roadside infrastructure to achieve hi…

### 8. Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation

- **arXiv**: [2612.29779v1](https://arxiv.org/abs/2612.29779v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29779v1)
- **作者**: Shri Harish Manoharan, Wei-Yu Chiu, Chao-Tsung Huang
- **发表**: 2026-12-17  ·  **类别**: cs.RO, eess.SY
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: The objective of PointGoal navigation is to guide mobile robot to their destination in the shortest distance possible without a prioir map. However, due to the environment uncertainty, finding a solution is complicated. To address this issue, we propose a conscious frontier analysis model based on a partially observable Markov decision process. Our model us…

### 9. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

### 10. Driving-LRM: 4D Large Reconstruction Model for Driving Scenes

- **arXiv**: [2612.35513v1](https://arxiv.org/abs/2612.35513v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35513v1)
- **作者**: Junge Zhang, Yanqi Jia, Runze Liao et al.
- **发表**: 2026-12-21  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: High-fidelity driving simulation is essential for advancing autonomous driving systems in perception, planning, and policy learning. As simulation becomes a scalable alternative to real-world data collection, photorealistic and spatio-temporally consistent rendering is critical for bridging the sim-to-real gap. However, achieving such realism is challenging…

## 🗺️ SLAM / 视觉里程计 / 3D 感知 (9 篇)

### 1. SKiD-SLAM: Resource-Aware Distributed Multi-Robot LiDAR SLAM for Planetary Missions with Field Deployments at Analog Sites

- **arXiv**: [2610.38141v1](https://arxiv.org/abs/2610.38141v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.38141v1)
- **作者**: Hogyun Kim, Juwon Kim, Dongjin Cho et al.
- **发表**: 2026-10-28  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: Future planetary exploration missions require teams of robots to collaboratively map unknown environments under severe communication limits, constrained onboard computation, and no central infrastructure. In this field report, we present SKiD-SLAM, a distributed multi-robot LiDAR simultaneous localization and mapping (SLAM) system for such environments, and…

### 2. MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM

- **arXiv**: [2612.30703v1](https://arxiv.org/abs/2612.30703v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.30703v1)
- **作者**: Luca Crupi, Lorenzo Lamberti, Alessandro Giusti et al.
- **发表**: 2026-12-18  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches. Neural SLAM algorithms track camera poses and learn a signed distance function to encode the map implicitly in the network parameters, requ…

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

### 1. Hydrodynamics-Aware Sim-to-Real Direct-Thruster Control for Underwater Robots under Coupled Motion and Flow Disturbances

- **arXiv**: [2612.36147v1](https://arxiv.org/abs/2612.36147v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.36147v1)
- **作者**: Jining Yang, Likang Song, Haodong Lu et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Direct-thruster policies map feedback directly to actuator commands, making physical deployment sensitive to hydrodynamic mismatch, actuator dynamics, and partially observed flow disturbances. We present a sim-to-real direct-thruster policy for six-degree-of-freedom (6-DoF) underwater trajectory tracking. The policy conditions on recent state--action histor…

## 🤏 软体机器人 / 柔性控制 (6 篇)

### 1. RF-DROPO: Data-Efficient Adaptive Domain Randomization for Zero-Shot Sim-to-Real Transfer of Soft Robot Control Policies

- **arXiv**: [2612.34831v1](https://arxiv.org/abs/2612.34831v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34831v1)
- **作者**: Andrea Protopapa, Gabriele Tiboni, Julien Vandaele et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Soft robots offer many advantages over their rigid counterparts, including safer interaction, better adaptability to the environment, and greater resilience to deformation. However, a major challenge limiting their wide applicability is the difficulty of providing accurate modeling of their infinite-DoFs dynamics. This is a problem not only for purely model…

### 2. SOFT-VLA: Vision-Language-Action Policy for Proprioception-free Soft Robot Control and Continual Manipulation

- **arXiv**: [2612.28667v1](https://arxiv.org/abs/2612.28667v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.28667v1)
- **作者**: Nilay Kushawaha, Carlo Alessi, Satvik Sharma et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vati…

### 3. Generative Co-Design for Soft-Body Locomotion

- **arXiv**: [2612.38439v1](https://arxiv.org/abs/2612.38439v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38439v1)
- **作者**: Qiuan Yang, Changyu Hu, Yanke Qu et al.
- **发表**: 2026-12-23  ·  **类别**: cs.GR, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Nature demonstrates that diverse body shapes enable effective locomotion across a wide range of environments. Inspired by this observation, we aim to co-design diverse and effective soft robots by jointly generating their shapes and motions. We develop a generative co-design framework consisting of three key components: representation design, dataset constr…

### 4. Highly Stretchable Additively Manufactured Capacitive Proximity and Tactile Sensors for Soft Robotic Systems

- **arXiv**: [2612.18760v1](https://arxiv.org/abs/2612.18760v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18760v1)
- **作者**: Mohammad Alshawabkeh, Hosam Alagi, Stefan Escaida Navarro et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Soft robotics are considered one of the most promising approaches towards fully collaborative robotic devices. Soft robotic systems are intrinsically safe due to their compliant nature. Using additive fabrication for the development of soft capacitive sensors, enables high flexibility and individualization capabilities in terms of design and material proper…

### 5. Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli

- **arXiv**: [2612.25893v1](https://arxiv.org/abs/2612.25893v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25893v1)
- **作者**: Kawinna Nipatphonsakun, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Phase-change actuators provide a compact approach for untethered soft robotics by converting thermal energy into volumetric expansion of a working fluid. This study investigates a phase-change pouch actuator operating in a hybrid air-water environment, where thermal excitation and buoyancy jointly influence motion. A pouch filled with HFE-71DE was integrate…

### 6. Flat Tube Bending Actuator for Shape-Changing Wearable Technology

- **arXiv**: [2612.25878v1](https://arxiv.org/abs/2612.25878v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25878v1)
- **作者**: Kawinna Nipatphonsakun, Ikumi Hayashi, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Shape-changing garments have gained increasing attention in wearable technology due to their potential applications in adaptive wearables, assistive technology, and soft robotics. This paper presents the design, fabrication, and experimental evaluation of a flat tube bending actuator, focusing on air pressure, flat tube design, and resulting deformation. Th…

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
1. [DexGauge: Benchmarking Dexterous Manipulation Beyond Task Success](https://arxiv.org/abs/2612.38303v1) — score 19
2. [TacSpace: Kinematic Hand-Cloud Querying with Spatial Tactile-Geometric Fusion for Contact-Rich Dexterous Manipulation](https://arxiv.org/abs/2612.39639v1) — score 17
3. [DexDual: Coordination-Aware and Contact-Guided Action Generation for High-DoF Bimanual Dexterous Manipulation](https://arxiv.org/abs/2612.36161v1) — score 17

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
