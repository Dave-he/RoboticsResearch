# 机器人研究每日摘要 · 2026-12-23

> 自动生成,共 121 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (5 篇)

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

### 3. Action Error Is Not Consequence: Closed-Loop Memory Allocation for Vision-Language-Action Policies

- **arXiv**: [2612.35054v1](https://arxiv.org/abs/2612.35054v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35054v1)
- **作者**: Chongyi Wang, Jianing Liang, Jiacheng Qv et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Which details should a robot remember most precisely? Minimizing action error can lead a vision-language-action policy to preserve the wrong information. On RoboMME's RouteStick task, the public LTM-$π$ policy completed 53 of 128 episodes with one compressed memory and 17 with another. The more successful memory had higher mean action error but lower error…

### 4. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

### 5. WindowWorld0: The Interface Between Video Prediction and Robot Control

- **arXiv**: [2612.22650v2](https://arxiv.org/abs/2612.22650v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22650v2)
- **作者**: Bingye Chen, Hao Dong, Hongfei Niu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its design is organized around three interface decisions: each camera is encoded by its own pass through a shared frozen autoencoder, so a missing view contributes no tokens instead of pad…

## 🌐 具身智能 / 机器人基础模型 (9 篇)

### 1. Measuring progress in embodied AI for autonomous scientific experimentation

- **arXiv**: [2612.35038v1](https://arxiv.org/abs/2612.35038v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35038v1)
- **作者**: Yuming Fu, Yiming Luo, Lirong Zeng et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Artificial intelligence advances scientific discovery along two disconnected tracks: computational AI scientists reasoning over literature and code, and self-driving laboratories built on bespoke automation. Can embodied agents execute a prescribed experiment and produce the evidence needed to answer its scientific question? Here we introduce LabAtlas, a ph…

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

### 4. FS-Nav: A Parallel Fast-Slow Dual-System Framework for Large-Model-Based Zero-Shot Object Navigation

- **arXiv**: [2612.34800v1](https://arxiv.org/abs/2612.34800v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34800v1)
- **作者**: Enze Zhu, Xiaoxuan Liu, Zhan Chen et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Zero-Shot Object Navigation (ZSON) requires embodied agents to locate goal objects in unfamiliar environments without task-specific training. Existing Large-Model-based (LM-based) ZSON methods can incorporate high-level understanding through commonsense reasoning, but their accuracy gains and practical utility are often offset by high latency. To reconcile…

### 5. RealArt: Bridging Generation and Reconstruction for Articulated 3D Objects

- **arXiv**: [2612.34728v1](https://arxiv.org/abs/2612.34728v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34728v1)
- **作者**: Yuxin Yao, Ruining Li, Hirokatsu Kataoka et al.
- **发表**: 2026-12-21  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Reconstructing real-world articulated 3D objects is essential for robotics simulation, virtual reality, and embodied agents. Recent works generate articulated objects from single or multiple images with either 3D generative models or coding agents. However, faithful reconstruction requires recovering the observed object with its correct 3D extent together w…

### 6. ReSegMap: Online Zero-Shot 3D Instance Segmentation with Continual Correction in Evolving Scenes

- **arXiv**: [2612.34265v1](https://arxiv.org/abs/2612.34265v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34265v1)
- **作者**: Bo Feng, Xinyang Zhu, Yuanyang Zhang et al.
- **发表**: 2026-12-21  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Online zero-shot 3D instance segmentation enables embodied agents to build instance maps from RGB-D streams without category-specific 3D training. However, existing methods mainly accumulate observations, allowing errors from noisy or incomplete 2D masks to persist and propagate as incorrect instance associations and fragmented or mixed regions. They also l…

### 7. Experience Prompting: In-context Adaptation to Object Physics in Video Models

- **arXiv**: [2612.34022v1](https://arxiv.org/abs/2612.34022v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34022v1)
- **作者**: Zitian Tang, Jerry Xia, Yinghua Zhou et al.
- **发表**: 2026-12-21  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Video generative models hold great promise as visual world models for embodied agents. However, their predictions rely largely on appearance priors from pre-training (e.g., how brittle an object looks in a static image), rather than on the agent's visual experience with the objects at hand and the physical properties it reveals. We introduce in-context adap…

### 8. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 9. PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- **arXiv**: [2612.20216v1](https://arxiv.org/abs/2612.20216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20216v1)
- **作者**: Calvin Joyce, Vela Benedicto, Jake Honma et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training da…

## 🦵 人形 / 足式机器人 (32 篇)

### 1. Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots

- **arXiv**: [2612.35514v1](https://arxiv.org/abs/2612.35514v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35514v1)
- **作者**: Runpei Dong, Xialin He, Saurabh Gupta et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3…

### 2. ConfluxNav: Unifying RL Specialists via On-Policy Distillation for Generalist Embodied Navigation

- **arXiv**: [2612.34907v1](https://arxiv.org/abs/2612.34907v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34907v1)
- **作者**: Aocheng Luo, Shaoan Wang, Shihan Kong et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Online reinforcement learning (RL) has emerged as an effective approach to improving vision-and-language navigation beyond imitation learning. However, extending RL to multiple navigation tasks can undermine the performance of individual tasks. Empirically, a policy trained jointly on instruction following, object goal navigation and embodied visual trackin…

### 3. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 4. Preparing for Humanoid Robot Integration in Construction Sites: Autonomy, Operational Integration, and Safety Management

- **arXiv**: [2612.35051v1](https://arxiv.org/abs/2612.35051v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35051v1)
- **作者**: Sihoo Yoon, Kanghyeok Yang, Changbum Ryan Ahn et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.CY, cs.HC
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Rapid advances in physical AI and humanoid robotics are opening new possibilities for construction automation. Their integration into construction sites raises fundamental questions about industry preparedness. While previous studies have examined construction robot adoption and technical capabilities, limited evidence is available on how expectations regar…

### 5. Density-Aware Policy Adaptation for Reference-Guided Whole-Body Loco-Manipulation

- **arXiv**: [2612.32859v1](https://arxiv.org/abs/2612.32859v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32859v1)
- **作者**: Feifan Liu, Yongyan Wen, Peng Liu et al.
- **发表**: 2026-12-20  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Whole-body loco-manipulation represents a core capability of embodied agents, particularly for humanoid robots across diverse real-world applications. Existing approaches that leverage human-object interaction (HOI) data as motion priors or references primarily rely on observed human and object motions, while physical object properties that are critical to…

### 6. Certified Exciting Trajectories to Identify the Limbs of a Full-Size Humanoid for Sim-to-Real Imitation

- **arXiv**: [2612.33252v1](https://arxiv.org/abs/2612.33252v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.33252v1)
- **作者**: Constant Roux, Mathias Gatineau, Vincent Bonnet et al.
- **发表**: 2026-12-20  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Humanoid policies are often trained with the manufacturer's (CAD) model, which differs from the robot. Classical exciting trajectories fix the duration and optimize a global criterion. We instead bound the accuracy and the coupling of each parameter, and the duration becomes the result. We minimize it by column generation over brief collision-free minimum-t…

### 7. Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation

- **arXiv**: [2611.30173v1](https://arxiv.org/abs/2611.30173v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.30173v1)
- **作者**: Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera
- **发表**: 2026-11-23  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views an…

### 8. A Cross-Embodiment Agent for Humanoid Loco-Manipulation

- **arXiv**: [2612.35138v1](https://arxiv.org/abs/2612.35138v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35138v1)
- **作者**: Jun Xue, Wei Zhang
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: We study how a single agent coordinates locomotion and manipulation on simulated bipedal humanoids and wheeled robots. Given onboard observations, GPT-6.3 Astra issues direct commands or writes programs that respond to sensor feedback. Across 10 simulation benchmarks, the agent passed 72 of 145 tasks (49.66%) with one seed per task and no vision-language-ac…

### 9. Factored Q-Chunking

- **arXiv**: [2612.30343v2](https://arxiv.org/abs/2612.30343v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.30343v2)
- **作者**: Zecheng Zhu, Hongze Yu, Stephen James
- **发表**: 2026-12-18  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Reinforcement learning (RL) from demonstrations can teach robots long-horizon manipulation skills despite sparse rewards. Q-chunking, a simple and effective recipe for this setting, has the policy output a short sequence (a chunk) of future actions and scores the whole chunk with one critic. However, it commits every joint of the robot to the same chunk, ev…

### 10. Extending Behavior Foundation Models for Interaction-Aware Humanoid Control

- **arXiv**: [2612.26057v1](https://arxiv.org/abs/2612.26057v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.26057v1)
- **作者**: Kangning Yin, Weishuai Zeng, Xiang Zhuo et al.
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **👀 watch**
- **摘要**: Humanoid control requires accurate responses to diverse commands, coordinated whole-body motion, and robust generalization across environments. Behavior Foundation Models (BFMs) have recently emerged as a promising paradigm for achieving these capabilities. By decoupling behavior learning from task specifications, BFMs enable large-scale pretraining of gene…

## 🦾 操控 / 灵巧手 / 抓取 (42 篇)

### 1. Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation

- **arXiv**: [2612.32233v1](https://arxiv.org/abs/2612.32233v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32233v1)
- **作者**: Mohsen Kaboli
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 21  ·  **🔥 read_now**
- **摘要**: Robust robotic grasping and manipulation in unstructured environments require more than passive perception of object geometry. While vision provides global information about objects and their surroundings, physical properties such as friction, compliance, mass distribution and contact dynamics often become observable only through purposeful physical interac…

### 2. CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation

- **arXiv**: [2612.34071v1](https://arxiv.org/abs/2612.34071v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34071v1)
- **作者**: Yongwei Chen, Zexin He, Zhi Hou et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photor…

### 3. DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation

- **arXiv**: [2612.35449v1](https://arxiv.org/abs/2612.35449v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35449v1)
- **作者**: Sharpa, :, Shuai Chen et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Agentic robotics extends the capabilities of vision-language models (VLMs) from the digital realm to the physical world. However, directly relying on VLMs for physical execution often incurs high computational overhead and leads to open-loop control, which is particularly problematic in dexterous manipulation. We advocate for a two-level architecture for ag…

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

### 6. WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming

- **arXiv**: [2612.29333v1](https://arxiv.org/abs/2612.29333v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29333v1)
- **作者**: Ziqian Wang, Haoyang Wu, Fan Yang et al.
- **发表**: 2026-12-17  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Can a vision-language model (VLM) use its knowledge of a task to control a dexterous hand without being queried at every control step? We introduce WISP (Weight-space Iterative Synthesis of Policies), in which a VLM designs a small neural network and writes its weights from scratch. During each rollout, the network controls the hand using joint and tactile…

### 7. DR-JEPA: Dead Reckoning with JEPA World Models for Long-Horizon Manipulation under Unreliable Vision

- **arXiv**: [2612.35193v1](https://arxiv.org/abs/2612.35193v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.35193v1)
- **作者**: Yonghao Wang, Yunpeng Zhang, Dalong Du et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: JEPA world models learn to predict the consequences of actions in a compact latent space. However, most existing methods focus on short-horizon visual goal reaching. Recent methods combine JEPA with behavior cloning to solve more complex tasks, making it difficult to isolate the contribution of the world model itself. Moreover, the predictive ability of JEP…

### 8. ShiftBack: Coordinated Spatial and Visual Correction for Imitation-Learned Robot Manipulation

- **arXiv**: [2612.32225v1](https://arxiv.org/abs/2612.32225v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32225v1)
- **作者**: Xinjian Deng, Zhixiang Wang, Yifeng Zhang et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: In robotic manipulation, imitation-learned policies typically perform well in in-distribution (ID) layouts but struggle with out-of-distribution (OOD) object configurations. Adapting these policies to new layouts often requires substantial additional data collection and policy retraining, even when the manipulation task remains unchanged. We propose ShiftBa…

### 9. Scaling Embodiments for Robot Manipulation

- **arXiv**: [2612.31577v1](https://arxiv.org/abs/2612.31577v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.31577v1)
- **作者**: Bo Ai, Shresth Grover, Darin Djapri et al.
- **发表**: 2026-12-18  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Robot foundation models underpin the vision of controlling any robot to perform any task, but existing robot datasets cover only a sparse set of embodiments, fundamentally limiting the breadth of cross-embodiment transfer. We introduce a training recipe that enables a single policy to control robots that differ in sensing, kinematics, dynamics, actuation, a…

### 10. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

## 🎓 模仿学习 / 强化学习 (15 篇)

### 1. Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation

- **arXiv**: [2612.29779v1](https://arxiv.org/abs/2612.29779v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29779v1)
- **作者**: Shri Harish Manoharan, Wei-Yu Chiu, Chao-Tsung Huang
- **发表**: 2026-12-17  ·  **类别**: cs.RO, eess.SY
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: The objective of PointGoal navigation is to guide mobile robot to their destination in the shortest distance possible without a prioir map. However, due to the environment uncertainty, finding a solution is complicated. To address this issue, we propose a conscious frontier analysis model based on a partially observable Markov decision process. Our model us…

### 2. Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation

- **arXiv**: [2612.34667v1](https://arxiv.org/abs/2612.34667v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34667v1)
- **作者**: Xiangzhu Kong, Shaokun Wang, Peng Zhang et al.
- **发表**: 2026-12-21  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Vision-and-language navigation (VLN) requires agents to ground language instructions in visual observations and make sequential navigation decisions in unseen environments. However, generalization across diverse scenes, instruction styles, and tasks, as well as sim-to-real transfer, remains challenging. We therefore propose FLARE-Nav, a Frequency-Guided Lea…

### 3. DANCER: Learning Agile Visual Flight through Clutter

- **arXiv**: [2612.32090v1](https://arxiv.org/abs/2612.32090v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32090v1)
- **作者**: Xin Guan, Yuanli Feng, Shengyang Wang et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Maintaining dynamically feasible high-speed flight with reliable obstacle avoidance remains challenging for vision-based quadrotor navigation under limited onboard sensing. We present DANCER, a single-stage differentiable reinforcement learning framework for agile flight in clutter. A multimodal context estimator jointly estimates velocity and infers latent…

### 4. Degeneracy-Orthogonal Geometric Constraints for LiDAR SLAM

- **arXiv**: [2609.36753v1](https://arxiv.org/abs/2609.36753v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.36753v1)
- **作者**: Minseo Kim, Yina Kim, Jinhwa Hwang et al.
- **发表**: 2026-09-29  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Autonomous robot navigation relies on simultaneous localization and mapping (SLAM) to estimate motion and maintain an accurate pose within an environment. However, in axially uniform corridors such as long tunnels and pipelines, LiDAR odometry is fundamentally limited by unconstrained drift along the feature-weak travel direction. This structural degeneracy…

### 5. Chain-SLAM: Globally Consistent Backend for Multi-Session LiDAR SLAM via Chained Loop Closure

- **arXiv**: [2609.12221v1](https://arxiv.org/abs/2609.12221v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.12221v1)
- **作者**: Zhiheng Li, Xinhao Liu, Juexiao Zhang et al.
- **发表**: 2026-09-10  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Maintaining consistency over long spatial and temporal horizons remains a fundamental challenge in large-scale LiDAR SLAM, particularly when integrating maps collected across multiple sessions. We present Chain-SLAM, a LiDAR SLAM backend enabling online multi-session map alignment and reuse with global consistency at large scale. We implement a chained loop…

### 6. Generative adversarial imitation learning for robot swarms: Learning from human demonstrations and trained policies

- **arXiv**: [2603.02783v1](https://arxiv.org/abs/2603.02783v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.02783v1)
- **作者**: Mattes Kraus, Jonas Kuckling
- **发表**: 2026-03-03  ·  **类别**: cs.RO, cs.LG, cs.MA
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, robots are supposed to learn from demonstrations of the desired behavior. Most of the work in imitation learning for swarm robotics provides the demonstrations as rollouts of an existing policy. In this work, we provide a framework based on generative adversarial imitation learning that aims to learn collective behaviors from human de…

### 7. End-to-End Deep Imitation Learning: Robot Soccer Case Study

- **arXiv**: [1807.09205v1](https://arxiv.org/abs/1807.09205v1)  ·  **PDF**: [link](https://arxiv.org/pdf/1807.09205v1)
- **作者**: Okan Aşık, Binnur Görer, H. Levent Akın
- **发表**: 2018-06-28  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: In imitation learning, behavior learning is generally done using the features extracted from the demonstration data. Recent deep learning algorithms enable the development of machine learning methods that can get high dimensional data as an input. In this work, we use imitation learning to teach the robot to dribble the ball to the goal. We use B-Human robo…

### 8. Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References

- **arXiv**: [2612.32457v1](https://arxiv.org/abs/2612.32457v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32457v1)
- **作者**: Jiahe Cui, Shuyao Shi, Yuze He et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Visual SLAM is a promising approach for localization and mapping in autonomous driving using cost-effective visual sensors. However, existing visual SLAM frameworks suffer from substantial cumulative drift in real-world driving scenarios. In this paper, we propose VI-SLAM, a system that leverages distributed intelligent roadside infrastructure to achieve hi…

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

## 🤏 软体机器人 / 柔性控制 (7 篇)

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
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Control and manipulation with soft robots remain challenging because their complex deformations are difficult to model, and mechanically transparent proprioceptive sensors are difficult to integrate. To address these challenges, we intro- duce SOFT-VLA, a compact multimodal policy that predicts sequences of pneumatic pressure changes from visual obser- vati…

### 3. Contact Mechanics of Highly Deformable and Dynamic Robots via Strain-Based Modeling

- **arXiv**: [2612.15202v1](https://arxiv.org/abs/2612.15202v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15202v1)
- **作者**: Anup Teejo Mathew, Anees Peringal, Daniele Caradonna et al.
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.GR, physics.comp-ph
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Safe and adaptive physical interaction is one of the defining principles of soft robotics. These interactions often involve fast, highly dynamic motions with large deformations. While contact mechanics has matured for rigid-body dynamics, simulating such interactions accurately and efficiently for highly deformable and dynamic robots remains an open problem…

### 4. Highly Stretchable Additively Manufactured Capacitive Proximity and Tactile Sensors for Soft Robotic Systems

- **arXiv**: [2612.18760v1](https://arxiv.org/abs/2612.18760v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18760v1)
- **作者**: Mohammad Alshawabkeh, Hosam Alagi, Stefan Escaida Navarro et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Soft robotics are considered one of the most promising approaches towards fully collaborative robotic devices. Soft robotic systems are intrinsically safe due to their compliant nature. Using additive fabrication for the development of soft capacitive sensors, enables high flexibility and individualization capabilities in terms of design and material proper…

### 5. Analytic policy gradients for contact-rich loco-manipulation in soft robots

- **arXiv**: [2612.15864v1](https://arxiv.org/abs/2612.15864v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.15864v1)
- **作者**: Luke Strgar, Sam Kriegman
- **发表**: 2026-12-09  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: Analytic policy gradients are widely considered impractical for contact-rich manipulation, where contact discontinuities induce bias and stiff or chaotic dynamics can produce high-variance estimates and exploding gradients over long horizons. Contrary to this view, we demonstrate contact-rich, soccer-inspired loco-manipulation in soft robots with up to 2,42…

### 6. Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli

- **arXiv**: [2612.25893v1](https://arxiv.org/abs/2612.25893v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25893v1)
- **作者**: Kawinna Nipatphonsakun, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Phase-change actuators provide a compact approach for untethered soft robotics by converting thermal energy into volumetric expansion of a working fluid. This study investigates a phase-change pouch actuator operating in a hybrid air-water environment, where thermal excitation and buoyancy jointly influence motion. A pouch filled with HFE-71DE was integrate…

### 7. Flat Tube Bending Actuator for Shape-Changing Wearable Technology

- **arXiv**: [2612.25878v1](https://arxiv.org/abs/2612.25878v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25878v1)
- **作者**: Kawinna Nipatphonsakun, Ikumi Hayashi, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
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
1. [Embodied Visuo-Tactile Intelligence in Robotics: From Predictive Perception and Active Learning to Robust Grasping and Manipulation](https://arxiv.org/abs/2612.32233v1) — score 21
2. [CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](https://arxiv.org/abs/2612.34071v1) — score 17
3. [DexWLA: Scaling Embodied Foundation Models for Agentic Dexterous Manipulation](https://arxiv.org/abs/2612.35449v1) — score 16

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
