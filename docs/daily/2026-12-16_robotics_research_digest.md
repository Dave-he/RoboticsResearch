# 机器人研究每日摘要 · 2026-12-16

> 自动生成,共 120 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (7 篇)

### 1. VAGA: Towards Scalable Subtask Supervision for Robot Foundation Models

- **arXiv**: [2612.13611v1](https://arxiv.org/abs/2612.13611v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13611v1)
- **作者**: Zijing Hu, Fengda Zhang, Kesen Zhao et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Recent robot foundation models use high-level policies to decompose complex tasks into executable subtasks, reducing the reasoning burden on low-level vision-language-action (VLA) policies. However, most existing robot datasets provide only episode-level instructions, lacking the temporally aligned subtask annotations needed to supervise high-level planning…

### 2. Collective Robot Learning through Shared Motor Experience

- **arXiv**: [2612.22644v1](https://arxiv.org/abs/2612.22644v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22644v1)
- **作者**: Zhekai Duan, Kevin Ziyang Xie, Xiangyu Wen et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Deploying generalist vision-language-action (VLA) policies across diverse environments continually generates valuable robot data, from policy rollouts to newly collected demonstrations, yet this experience is largely wasted because multi-view camera videos capture private spaces or are costly to transmit and store centrally. Federated learning (FL) avoids c…

### 3. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 4. SEER: State-Estimated Event-Triggered Replanning for Frozen Robot Foundation Models

- **arXiv**: [2612.09158v1](https://arxiv.org/abs/2612.09158v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.09158v1)
- **作者**: Jiaqian Zhu, Yang Zhang
- **发表**: 2026-12-05  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Robot foundation models, such as vision-language planners and vision-language-action (VLA) policies, are increasingly deployed on robots without further training. Building upon these models, hierarchical systems decompose a long-horizon instruction into subgoals with the planner and execute each subgoal with the policy. However, these systems query the plan…

### 5. From My Robot to Yours: Turning Local Experience into Transferable Robot Skills

- **arXiv**: [2612.17072v2](https://arxiv.org/abs/2612.17072v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.17072v2)
- **作者**: Peiyan Li, Tianyi Xia, Yunfan Lou et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Robot developers accumulate valuable experience when implementing and debugging tasks. To transfer this experience to a new embodiment, camera, or scene, learning-based approaches typically require new data and retraining of model weights. Instead, we investigate whether coding agents can distill this experience into explicit task skills, which another agen…

### 6. WindowWorld0: The Interface Between Video Prediction and Robot Control

- **arXiv**: [2612.22650v1](https://arxiv.org/abs/2612.22650v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22650v1)
- **作者**: Bingye Chen, Hao Dong, Hongfei Niu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its design is organized around three interface decisions: each camera is encoded by its own pass through a shared frozen autoencoder, so a missing view contributes no tokens instead of pad…

### 7. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

## 🌐 具身智能 / 机器人基础模型 (8 篇)

### 1. FRAME: Fact-Grounded Reasoning and Arbitration for Multiple Embodied Agents on Edge Devices

- **arXiv**: [2612.22655v1](https://arxiv.org/abs/2612.22655v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22655v1)
- **作者**: Yaxuan Wang, Zeming Li, Ruizi Yu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO, cs.AI, cs.MA
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Multi-agent embodied systems can accomplish complex tasks through coordinated perception and action. However, when these systems are deployed on resource-constrained edge devices, small vision-language models (VLMs) must reason over growing interaction histories while handling inter-agent task dependencies and resource conflicts. We propose FRAME, a semi-ce…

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

### 4. A Controlled Evaluation of Memory Architectures for Embodied Long-Horizon Planning

- **arXiv**: [2612.21549v1](https://arxiv.org/abs/2612.21549v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.21549v1)
- **作者**: Raphael Schwalb, Duleesha Gunaratne, Lucas Cooper et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Memory lets an embodied agent that plans with a language model reuse what it learned in earlier tasks. Many memory designs exist, but each has been evaluated with its own agent, model, prompts and tasks, so the effect of the memory itself is hard to isolate. We present an evaluation framework in which only the memory architecture varies, and use it to compa…

### 5. ArtiLogic: Manual-Grounded Generation of 3D Appliances with Physically Executable Logic

- **arXiv**: [2612.20635v1](https://arxiv.org/abs/2612.20635v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20635v1)
- **作者**: Jinze Wu, Yurun Chen, Minchao Jiang et al.
- **发表**: 2026-12-13  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Existing 3D generation methods model geometry, articulation, and physical properties to provide interactive assets for training and evaluating embodied agents in simulation. However, correctly executing device functions also requires control logic that specifies operating modes and dependencies on assembly states. Such logic is typically programmed manually…

### 6. PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- **arXiv**: [2612.20216v1](https://arxiv.org/abs/2612.20216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20216v1)
- **作者**: Calvin Joyce, Vela Benedicto, Jake Honma et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training da…

### 7. Multi-Submap Implicit Neural SLAM with Local-to-Global Loop Closure for Large-Scale Scene Reconstruction

- **arXiv**: [2608.09146v1](https://arxiv.org/abs/2608.09146v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2608.09146v1)
- **作者**: Tianchen Deng, Chongdi Wang, Nailin Wang et al.
- **发表**: 2026-08-10  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Neural Radiance Fields (NeRF)-based SLAM has demonstrated impressive results in small-scale scene reconstruction, yet scaling these methods to extensive, complex environments remains challenging due to catastrophic forgetting and accumulated trajectory drift. This paper presents a robust, large-scale neural SLAM system featuring a multi-submap architecture…

### 8. Agentic Policies: A Tutorial

- **arXiv**: [2612.06301v1](https://arxiv.org/abs/2612.06301v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06301v1)
- **作者**: Benjamin A. Christie, Simon Stepputtis, Dylan P. Losey
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: General-purpose policies are a goal of modern robotics. One route is to train ever-larger robot foundation models on as much robot data as possible, as internet-scale data did for language models. But robot data is scarcer and more expensive than language and vision data. Agentic policies take a different route: they pair an off-the-shelf language or vision…

## 🦵 人形 / 足式机器人 (32 篇)

### 1. Floating-Base Distillation: Accelerating RL Skill Training over Humanoid Whole-Body Controllers

- **arXiv**: [2612.19425v1](https://arxiv.org/abs/2612.19425v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19425v1)
- **作者**: Devin Crowley, Aayam Shrestha, Alan Fern
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Humanoid skills are often trained with reinforcement learning (RL) on top of a whole-body controller (WBC) that exposes a floating-base interface. Through this interface, a task-specific skill controller issues arm targets and root commands for torso velocity and posture, while the WBC abstracts away the legs and drives their motors. Yet every training step…

### 2. AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control

- **arXiv**: [2612.20951v1](https://arxiv.org/abs/2612.20951v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20951v1)
- **作者**: Zixuan Liu, Mingkai Jia, Ziyue Zhu et al.
- **发表**: 2026-12-13  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a different approach to policy learning. Can VLM-based coding agents synthesize non-neura…

### 3. 3D Value Maps from Human Demonstrations for Learning Scene-Aware Humanoid Locomotion

- **arXiv**: [2612.19342v1](https://arxiv.org/abs/2612.19342v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19342v1)
- **作者**: Beichen Wang, Chujiang Wu, Yuen-Hei Yeung et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Learning scene-aware humanoid locomotion from human demonstrations requires simultaneously preserving spatial relations and bridging morphological variations across diverse demonstrators and target humanoids. Existing methods, such as motion retargeting, attempt to transfer demonstrator intent by enforcing human-to-humanoid posture similarity, which often l…

### 4. $Σ$-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration

- **arXiv**: [2612.18396v1](https://arxiv.org/abs/2612.18396v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18396v1)
- **作者**: Sheng Yin, Rui Li, Jiabao Tang et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.CV, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid demonstrations now come from diverse sources, including teleoperation through different whole-body controllers, wearable human motion capture, and public online datasets. However, existing interfaces tie each demonstration to how it was collected: hardware-matched geometric interfaces such as UMI transfer across robots only when the capture gripper…

### 5. OnCue: Reusing a Humanoid Whole-Body Policy for Precision Manipulation

- **arXiv**: [2612.16075v2](https://arxiv.org/abs/2612.16075v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.16075v2)
- **作者**: Keqi Zhu, Zhengyao Wang, Zixuan Li et al.
- **发表**: 2026-12-10  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Whole-body controllers keep humanoids balanced, but adapting them to precision manipulation typically requires retraining. Retraining lower bodies or learning task-specific residuals is costly and range-limited, whereas directly overriding arm joints alters encoder feedback to the base policy and triggers arm-body conflict. We present OnCue, a deployment-ti…

### 6. EmbodiChain: Generative Simulation and Model Learning for Physical AI

- **arXiv**: [2612.18550v1](https://arxiv.org/abs/2612.18550v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18550v1)
- **作者**: Yueci Deng, Junhui Chen, Yulong Wu et al.
- **发表**: 2026-12-11  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Physical AI requires learning both how the physical world evolves and how embodied agents can act within it. Scaling these capabilities calls for diverse, physically grounded experience and computational models that support prediction, interaction, and decision-making. We present EmbodiChain, a unified platform that connects Generative Simulation with neura…

### 7. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 8. Nav2Manip: Bridging Long-Horizon Navigation and Physical Manipulation with a Unified Model

- **arXiv**: [2612.20732v1](https://arxiv.org/abs/2612.20732v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20732v1)
- **作者**: Jiahang Liu, Tianyu Xu, Wenbo Cui et al.
- **发表**: 2026-12-13  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: General-purpose household robots are expected to follow language instructions across rooms, integrating long-horizon navigation with precise object interaction. However, the separation of navigation and manipulation introduces brittle execution handoffs, hindering reliable mobile manipulation and scalable learning from heterogeneous embodied data. We introd…

### 9. Tabletop Benchmarks Hide the Gap: Evaluating Frontier LLMs on Real Humanoids and Dexterous Hands

- **arXiv**: [2612.19531v1](https://arxiv.org/abs/2612.19531v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19531v1)
- **作者**: Current Robotics Research Team, Yaxuan Li, Yefei Chen et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Frontier LLMs can control robots directly through visual reasoning and tool use. Existing real-robot evaluations, however, largely focus on gripper-based tabletop tasks, where frontier models achieve comparable performance. Outside this setting, robots may need to move and adjust their viewpoint to see and reach objects. Humanoids must coordinate their step…

### 10. Confidently Lost: Silent Failure and Edge Deployment of Dense Visual SLAM under Photon Starvation

- **arXiv**: [2611.30173v1](https://arxiv.org/abs/2611.30173v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.30173v1)
- **作者**: Shrikrishna Bhagirath Rajule, Srinath Neelamagam, Aniket Bera
- **发表**: 2026-11-23  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Dense visual SLAM built on learned two-view geometry is evaluated in good light; in low light it fails silently. Two frames of 9-level quantized noise, no scene at all, give MASt3R-SLAM's network a cross-view geometric self-consistency of 0.936; a real dark frame pair gives 0.935. Starved of structure, the network invents the same geometry for both views an…

## 🦾 操控 / 灵巧手 / 抓取 (42 篇)

### 1. InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation

- **arXiv**: [2612.21930v1](https://arxiv.org/abs/2612.21930v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.21930v1)
- **作者**: InSpatio Team, Bo Xu, Buqing Nie et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Simulation scales robot manipulation data with compute rather than human labor. Given a task scene and a privileged-state planning expert, demonstrations can be generated in parallel without per-trajectory teleoperation. We introduce InSpatio-R2S2R, an open-source real-to-sim-to-real system for developing manipulation policies in simulation and deploying th…

### 2. ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting

- **arXiv**: [2612.22931v1](https://arxiv.org/abs/2612.22931v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22931v1)
- **作者**: Yuemin Mao, Richard Xu, Uksang Yoo et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Dexterous manipulation depends on how the hand interacts with an object and how the object interacts with its surroundings. Contact pressure provides a representation of these interactions and can guide their transfer from humans to robots. We present ImPress, a framework built around contact pressure for learning dexterous robot manipulation from immersive…

### 3. CoMaR: Collecting Contact Map Representation for Cross-Embodiment Dexterous Manipulation

- **arXiv**: [2612.22294v1](https://arxiv.org/abs/2612.22294v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22294v1)
- **作者**: Jia Zuo, Tianhao Long, Yuyang Cai et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Morphological differences across human and robot hands break motion-centric transfer of dexterous demonstrations: copying joint angles misplaces contacts, while matching fingertips ignores the rest of the hand. Since hands act on objects only through surface contact, we introduce CoMaR (Contact Map Representation), a morphology-agnostic interface encoding t…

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

### 6. Progress-aware Visual Token Pruning for Efficient Vision-Language-Action Manipulation

- **arXiv**: [2612.22290v1](https://arxiv.org/abs/2612.22290v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22290v1)
- **作者**: Wentao Huang, Jie Liu, Joaquin Vanschoren
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models have shown great promise for embodied AI, yet repeatedly processing hundreds of visual tokens during robot execution incurs substantial computational overhead. Existing pruning methods reduce this cost by retaining task-relevant visual tokens and discarding irrelevant ones. However, the retention priority of task-relevant…

### 7. CP-VLA: Coding Prior-Guided Visual Token Pruning for Efficient Vision-Language-Action Models

- **arXiv**: [2612.22363v1](https://arxiv.org/abs/2612.22363v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22363v1)
- **作者**: Lei Xiong, Zihao Ren, Jinyu Qiu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Robotic manipulation with vision-language-action (VLA) models requires efficient inference over multimodal inputs, yet processing dense visual tokens increases computational cost. Existing training-free pruning methods often rely on model-internal computations, such as attention statistics or feature similarity, to estimate token importance. Meanwhile, visu…

### 8. Trust-Region Residual Alignment: Dynamic Meta-Alignment for Embodied Agents

- **arXiv**: [2612.20734v1](https://arxiv.org/abs/2612.20734v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20734v1)
- **作者**: Saptarshi Pani, Jotiraditya Banerjee, Rajdeep Pal
- **发表**: 2026-12-13  ·  **类别**: cs.CL, cs.AI, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Many ways of aligning an embodied agent with human input, including behavior cloning, inverse reinforcement learning, preference fine-tuning, and fixed-blend shared autonomy, reduce the question of how much to trust a person to a single global weight. A human teacher is not uniformly reliable. Guidance can be clear in one state and ambiguous or unsafe to ex…

### 9. DexGS: Learning Dynamic Dexterous Grasping via Large-Scale Reverse Trajectory Pre-Training

- **arXiv**: [2612.18062v1](https://arxiv.org/abs/2612.18062v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.18062v1)
- **作者**: Fuqiang Zhao, Wenjun Zhu, Qian Liu
- **发表**: 2026-12-11  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Dynamic multi-fingered grasping is limited by scarce sequence data and costly planning in high-DoF hand-arm spaces. Synthesizing such data via forward-chaining reinforcement learning often exploits simulation loopholes, yielding unnatural and physically unexecutable hand configurations. To circumvent these limitations, we introduce the Reverse Trajectory St…

### 10. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

## 🎓 模仿学习 / 强化学习 (13 篇)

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

### 10. C-WARP: Confidence-Aware World-Action-Reward Prediction for Long-Range Visual Servoing on Nonholonomic Robots

- **arXiv**: [2612.13812v1](https://arxiv.org/abs/2612.13812v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.13812v1)
- **作者**: Sumin Hu, Yukang Cao, Rahul Moorthy Mahesh et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Imagine a mobile robot equipped with a camera is given a single image and must drive to the pose implicitly specified by the image. As the robot moves, the scene in the image can go out of sight, and non-holonomic motion constraints make this problem hard for classical visual servoing methods. We present C-WARP (Confidence-Aware World-Action-Reward Predicti…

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

## 🧪 仿真 / Sim2Real (2 篇)

### 1. LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting

- **arXiv**: [2612.19636v1](https://arxiv.org/abs/2612.19636v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.19636v1)
- **作者**: Xuanwei Chang, Fangjie Li, Ayberk Acar et al.
- **发表**: 2026-12-12  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Generating training data through surgical simulation provides an alternative to collecting data from real laparoscopic procedures. However, the visual domain gap between simulated and real surgical scenes limits the use of synthetic data for robotic learning. Existing image and video translation methods can improve visual realism, but maintaining temporal a…

### 2. Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice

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
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Soft robots in contact must move, hold position and yield, but these functions often remain coupled within one actuator. For short-stroke artificial muscles, this coupling limits travel under load and ties holding and yielding to the same actuator response. Here we show that soft muscles can separate these functions when the element carrying the load betwee…

### 5. Nonlinear Model Order Reduction for Soft Robots: A Kernel-based Approach

- **arXiv**: [2612.12780v1](https://arxiv.org/abs/2612.12780v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.12780v1)
- **作者**: Sizhe Tian, Etienne M{é}nager, Yinoussa Adagolodjo et al.
- **发表**: 2026-12-08  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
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
1. [InSpatio-R2S2R: An Open-Source Real-to-Sim-to-Real System for Learning Robot Manipulation from Simulation](https://arxiv.org/abs/2612.21930v1) — score 17
2. [ImPress: Imitation Learning from VR Human Demonstrations via Contact Pressure-Guided Retargeting](https://arxiv.org/abs/2612.22931v1) — score 16
3. [CoMaR: Collecting Contact Map Representation for Cross-Embodiment Dexterous Manipulation](https://arxiv.org/abs/2612.22294v1) — score 16

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 2 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
