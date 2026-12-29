# 机器人研究每日摘要 · 2026-12-30

> 自动生成,共 117 篇命中论文。

> ⚠️ **本次抓取不完整** —— 以下内容缺失,引用前请注意:
> - GitHub 仓库: 3/8 个查询失败(robotics manipulation、humanoid robot、dexterous hand),仓库条目可能偏少

## 🧠 视觉-语言-动作模型 (VLA) (7 篇)

### 1. RoboFlywheel: Towards a Data-Centric Foundation for Embodied AI

- **arXiv**: [2612.44705v1](https://arxiv.org/abs/2612.44705v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44705v1)
- **作者**: Bo Zhao, Chaojian Li, Cong Yan et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: As embodied intelligence cycles through new model architectures and training paradigms, one question remains fundamental: what makes embodied data effective? We present RoboFlywheel, an open, reproducible, and continuously evolving data-centric foundation for embodied AI research. It aggregates over 156,500 hours of multi-source embodied data, including 11,…

### 2. Curvature-Aware Federated Edge Fine-Tuning: An Adaptive Sparse Framework with Fisher Information for Wireless Embodied Agents

- **arXiv**: [2612.42494v1](https://arxiv.org/abs/2612.42494v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42494v1)
- **作者**: Lin Li, Lixin Li, Wensheng Lin et al.
- **发表**: 2026-12-26  ·  **类别**: cs.AI
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Deploying large foundation models in embodied federated edge networks faces a dual bottleneck: the uplink volume of parameter-efficient fine-tuning exceeds the capacity of bandwidth-constrained wireless links; conventional magnitude-based compression ignores loss curvature and erroneously discards action-critical parameters, causing embodied task failures;…

### 3. S$^2$Ctrl: Speculative Steering for Non-Blocking VLA Control

- **arXiv**: [2612.45130v1](https://arxiv.org/abs/2612.45130v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.45130v1)
- **作者**: Chujie Wang, Yuhao Pan, Sibo He et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: General-purpose vision-language models (VLMs) offer strong semantic understanding and reasoning, yet their high inference latency and potential for harmful interventions limit their deployment in real-time robot control. We introduce S$^2$Ctrl, a speculative steering framework for non-blocking vision-language-action (VLA) control. While the VLA continuously…

### 4. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 5. ACA: Adaptive Action Chunking for Efficient Vision-Language-Action Asynchronous Inference

- **arXiv**: [2612.44403v1](https://arxiv.org/abs/2612.44403v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44403v1)
- **作者**: Sifan Zhou, Ao Li, Hongbo Gao et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: In real-time vision-language-action (VLA) execution, adaptive action chunking determines not only how long the robot executes without new feedback, but also the time window available to hide the latency of the next asynchronous inference. Given the selected chunk length, the inference start time must be carefully scheduled: starting too early leads to stale…

### 6. Learning Spatial Representations with Distance Fields for Diffusion-Based Local Navigation

- **arXiv**: [2612.04982v1](https://arxiv.org/abs/2612.04982v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04982v1)
- **作者**: Eunjin Son, Sang Jun Lee
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Visual local planning aims to navigate robots toward target destinations using visual observations. Recent diffusion-based methods have shown promise in modeling multiple trajectories toward the same goal. However, existing methods mainly rely on camera-view features with limited spatial context for trajectory generation and critics for selecting the best c…

### 7. WindowWorld0: The Interface Between Video Prediction and Robot Control

- **arXiv**: [2612.22650v2](https://arxiv.org/abs/2612.22650v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.22650v2)
- **作者**: Bingye Chen, Hao Dong, Hongfei Niu et al.
- **发表**: 2026-12-14  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: WindowWorld0 is a robot foundation model that denoises, with one transformer, two future video latents per camera and a 32-step action chunk under a shared flow time, and its design is organized around three interface decisions: each camera is encoded by its own pass through a shared frozen autoencoder, so a missing view contributes no tokens instead of pad…

## 🌐 具身智能 / 机器人基础模型 (6 篇)

### 1. BIRD: On-Policy Reasoning Distillation for Efficient Embodied AI

- **arXiv**: [2612.42716v1](https://arxiv.org/abs/2612.42716v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42716v1)
- **作者**: Alessandro Sestini, Florian Fuchs Joakim Bergdahl, Amir Baghi et al.
- **发表**: 2026-12-26  ·  **类别**: cs.AI
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Large Language Models (LLMs) have demonstrated strong reasoning capabilities that raise hopes for their use for embodied AI. However, their computational cost limits real-time, on-device deployment. Smaller models provide efficiency but fall short on reasoning-intensive tasks. We propose Behavioral Inference and Reasoning Distillation (BIRD), an on-policy o…

### 2. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots

- **arXiv**: [2612.44887v1](https://arxiv.org/abs/2612.44887v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44887v1)
- **作者**: Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy et al.
- **发表**: 2026-12-28  ·  **类别**: cs.CL, cs.AI, cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the acti…

### 3. ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents

- **arXiv**: [2612.41074v1](https://arxiv.org/abs/2612.41074v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.41074v1)
- **作者**: Bohao Liao, Boyu Deng, Qipeng Song et al.
- **发表**: 2026-12-24  ·  **类别**: cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Embodied agents follow natural language instructions by repeatedly observing and acting on their surroundings. External messages can distort an agent's interpretation of its task, and each action changes what the agent sees and does next. Existing safeguards often overlook the distinct relationships among modalities that determine each risk. Predictions bas…

### 4. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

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

## 🦵 人形 / 足式机器人 (27 篇)

### 1. Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation

- **arXiv**: [2612.42549v1](https://arxiv.org/abs/2612.42549v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42549v1)
- **作者**: Zhenchen Dong, Qiuyou Lian, Zaiyang Liu et al.
- **发表**: 2026-12-26  ·  **类别**: cs.RO
- **相关性评分**: 22  ·  **🔥 read_now**
- **摘要**: Responding quickly to changes in tasks and objectives is a core capability of physical intelligence. It requires a model that can run inference and replan quickly, and a control system with the bandwidth to execute the fast trajectories the model plans. In this work, we bring $π_{0.5}$, the most popular open-source vision-language-action model, to a 60 Hz r…

### 2. BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence

- **arXiv**: [2612.44088v1](https://arxiv.org/abs/2612.44088v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44088v1)
- **作者**: Pengyu Mo, Po-Yun Cheng, Chao-Chin Cheng et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 20  ·  **🔥 read_now**
- **摘要**: Many everyday tasks in human environments require coordinated whole-body motion of legs and hands. Humanoid robots are well suited to these tasks because their embodiment fits spaces and objects designed for humans. Humanoid policies are evolving rapidly, but progress on whole-body tasks is challenging to measure without a common benchmark. Simulation has b…

### 3. GRAM: Geometric Relational Action Model for Robotic Manipulation

- **arXiv**: [2612.40603v1](https://arxiv.org/abs/2612.40603v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40603v1)
- **作者**: Yingji Zhong, Xiaoji Zheng, Xiaoyang Guo et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Recent Vision-Language-Action models have achieved strong robotic manipulation performance by predicting future visual goals to guide action generation through inverse dynamics. However, we find that policies learn shortcuts from visual-goal conditioning that limit spatial generalization, and these shortcuts continue to dominate even when additional geometr…

### 4. From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

- **arXiv**: [2612.40954v1](https://arxiv.org/abs/2612.40954v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40954v1)
- **作者**: Yichong Zhang, Jiayi Qian, Yanxiang Zhu et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level poli…

### 5. SteerWBC: Precise and Steerable Whole-Body Control for Humanoids

- **arXiv**: [2612.40660v1](https://arxiv.org/abs/2612.40660v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40660v1)
- **作者**: Jingze Zhang, Ziyu Meng, Dianyi Yang et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trac…

### 6. SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller

- **arXiv**: [2612.39819v1](https://arxiv.org/abs/2612.39819v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39819v1)
- **作者**: Jinyi Sun, Zuxing Lu, Yangsong Zhang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limit…

### 7. LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control

- **arXiv**: [2612.39159v1](https://arxiv.org/abs/2612.39159v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39159v1)
- **作者**: Zeru Zhao, Junhao Li, Yujun Liang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control. We…

### 8. Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots

- **arXiv**: [2612.43096v1](https://arxiv.org/abs/2612.43096v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.43096v1)
- **作者**: Yan Gong, Zheng Chu, Hari Mohan Pandey et al.
- **发表**: 2026-12-27  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: LLM agents such as Codex and OpenCode live in the world of software. We extend them into the physical world by giving them a body. An off-the-shelf command-line (CLI) agent can then operate a full humanoid robot: it walks, squats, and uses both hands to finish household tasks, with no robot training and no task-specific code. What makes this possible is Age…

### 9. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 10. Unifying Fingertip Motion and Joint Posture for Dexterous Hand Retargeting

- **arXiv**: [2612.44305v1](https://arxiv.org/abs/2612.44305v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44305v1)
- **作者**: Juhan Park, Yeoncheol Jang, joong Gil Kim et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Unsupervised hand retargeting trains a feed-forward map from the operator's hand, the leader, to a robot hand, the follower, using geometric objectives alone. These objectives constrain fingertip positions but leave the hand posture ambiguous. The robot may bend at a different joint from the operator, causing grasps such as finger wrapping to fail. Direct j…

## 🦾 操控 / 灵巧手 / 抓取 (47 篇)

### 1. DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling

- **arXiv**: [2612.43260v1](https://arxiv.org/abs/2612.43260v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.43260v1)
- **作者**: Yibiao Hu, Haoyu Zhao, Xudong Wang et al.
- **发表**: 2026-12-27  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Visuomotor imitation policies learn complex manipulation skills from demonstrations, yet they must infer grasp stability from images and proprioception. When the fingers obscure the object, a policy may miss the onset of slip and continue to the next stage after losing its grasp. Changes in fingertip forces can reveal slip before the object visibly moves, g…

### 2. DexHarness: Harness Learning for Dexterous Manipulation

- **arXiv**: [2612.42300v1](https://arxiv.org/abs/2612.42300v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42300v1)
- **作者**: Dongjae Jeon, Hyunseung Kim, Kangwook Lee
- **发表**: 2026-12-25  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Recent frontier models have demonstrated the ability to control robots directly without a dedicated action model. However, recent studies have reported limited success on dexterous manipulation tasks that require fine coordination of multiple fingers. In this work, we investigate whether harness learning can improve the dexterous manipulation capabilities o…

### 3. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 4. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 5. DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement

- **arXiv**: [2612.41909v1](https://arxiv.org/abs/2612.41909v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.41909v1)
- **作者**: Changhong He, Xuetao Xing, Zhibo Zhang
- **发表**: 2026-12-25  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: In contact-rich dexterous manipulation, world models enable action refinement before execution by predicting action consequences. However, existing world models primarily rely on visual predictions, which struggle to distinguish physically different interactions with similar visual appearances but distinct contact states and mechanical loads. Moreover, rela…

### 6. ProDigi: Towards Generalized Dexterous Manipulation with Agentic Policies

- **arXiv**: [2612.41434v1](https://arxiv.org/abs/2612.41434v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.41434v1)
- **作者**: Sooyoung Kim, Nicolas Dickenmann, Sai Haneesh Allu et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Recent work shows that agents based on large language models can act as robot policies that plan movements and adapt them through visual feedback. These results use robots with parallel grippers, and it remains unclear whether the approach extends to dexterous manipulation, where an agent must coordinate multiple joints across the arms, hands and torso. We…

### 7. DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos

- **arXiv**: [2612.40788v1](https://arxiv.org/abs/2612.40788v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40788v1)
- **作者**: Haoxuan Xu, Yinghao Liu, Chengfeng Zhao et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Learning dexterous manipulation from human videos is important for scaling robot skills. A common approach estimates the hand and object poses from a monocular video and learns the task with reinforcement learning (RL) in simulation. However, the estimated poses are inevitably noisy, and residual errors can remain even after reference refinement. We observe…

### 8. RoboNCAP: Would Your Robot Brake for a Hand? Contact, Recovery and Indirect Risk in Robot Manipulation

- **arXiv**: [2612.44596v1](https://arxiv.org/abs/2612.44596v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44596v1)
- **作者**: Hai Yang, Anqing Jiang, Wenliang Su et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: A robot can finish a task by pushing past a hand. It can also turn on a stove without touching the hand resting on the burner. We introduce RoboNCAP, a simulation protocol that adapts three ideas from automotive safety assessment to manipulation: standardized encounters, paired controls and a rating limited by the weakest area. We ask whether a robot brakes…

### 9. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 10. Paidex: Dense Interaction Caption is All You Need

- **arXiv**: [2612.44304v1](https://arxiv.org/abs/2612.44304v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44304v1)
- **作者**: Primotion Team, Shiyi Liang, Xinpan Meng et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on appr…

## 🎓 模仿学习 / 强化学习 (14 篇)

### 1. RoboTisan: Robotic English-Wheel Forming with Vision-Language Planning and Online Adaptation

- **arXiv**: [2612.42508v1](https://arxiv.org/abs/2612.42508v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42508v1)
- **作者**: Xiangyu Shi, Putong Kang, Danish Tiro Galebotswe et al.
- **发表**: 2026-12-26  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Artisan-type manufacturing is flexible but depends on skilled operators, which limits its throughput and repeatability. Automating it with a robot raises two challenges: solving a complex inverse problem to plan where to apply the tool, and adapting to physical uncertainty when errors cannot be undone. To address these challenges, we present RoboTisan, a cl…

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

### 6. Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents

- **arXiv**: [2612.44020v1](https://arxiv.org/abs/2612.44020v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44020v1)
- **作者**: Emmanuel A. Olowe, Danial Chitnis
- **发表**: 2026-12-27  ·  **类别**: cs.AI
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Measurement automation is a long-horizon task in which later steps depend on earlier instrument states and readings. An autonomous agent must verify instrument identity, match load, range and time base to the signal, allow circuits to settle, acquire fresh readings after each change and safely disable all outputs. A wrong load setting or a stale waveform ca…

### 7. Data-Efficient Sim-to-Real Transfer for Multi-Agent Trajectory Generation in Professional Soccer

- **arXiv**: [2612.42244v1](https://arxiv.org/abs/2612.42244v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42244v1)
- **作者**: Takayuki Mizuno, Shouji Fujimoto, Atushi Ishikawa et al.
- **发表**: 2026-12-25  ·  **类别**: cs.LG, cs.MA, physics.soc-ph
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Multi-agent trajectory generation in professional soccer is constrained by the cost and scarcity of tracking data. We propose a data-efficient sim-to-real framework: an autoregressive Transformer is pretrained on 4250 of the 5000 eSoccer matches---soccer video-game matches played automatically with \eFootball{}---with the 22 players and the ball represented…

### 8. Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation

- **arXiv**: [2612.29779v1](https://arxiv.org/abs/2612.29779v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29779v1)
- **作者**: Shri Harish Manoharan, Wei-Yu Chiu, Chao-Tsung Huang
- **发表**: 2026-12-17  ·  **类别**: cs.RO, eess.SY
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: The objective of PointGoal navigation is to guide mobile robot to their destination in the shortest distance possible without a prioir map. However, due to the environment uncertainty, finding a solution is complicated. To address this issue, we propose a conscious frontier analysis model based on a partially observable Markov decision process. Our model us…

### 9. Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References

- **arXiv**: [2612.32457v1](https://arxiv.org/abs/2612.32457v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32457v1)
- **作者**: Jiahe Cui, Shuyao Shi, Yuze He et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: Visual SLAM is a promising approach for localization and mapping in autonomous driving using cost-effective visual sensors. However, existing visual SLAM frameworks suffer from substantial cumulative drift in real-world driving scenarios. In this paper, we propose VI-SLAM, a system that leverages distributed intelligent roadside infrastructure to achieve hi…

### 10. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

## 🗺️ SLAM / 视觉里程计 / 3D 感知 (10 篇)

### 1. SKiD-SLAM: Resource-Aware Distributed Multi-Robot LiDAR SLAM for Planetary Missions with Field Deployments at Analog Sites

- **arXiv**: [2610.38141v1](https://arxiv.org/abs/2610.38141v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.38141v1)
- **作者**: Hogyun Kim, Juwon Kim, Dongjin Cho et al.
- **发表**: 2026-10-28  ·  **类别**: cs.RO
- **相关性评分**: 11  ·  **📚 综述(归档备查,按协议 §4 不深读)**
- **摘要**: Future planetary exploration missions require teams of robots to collaboratively map unknown environments under severe communication limits, constrained onboard computation, and no central infrastructure. In this field report, we present SKiD-SLAM, a distributed multi-robot LiDAR simultaneous localization and mapping (SLAM) system for such environments, and…

### 2. LIN-SLAM: Lightweight LiDAR--Inertial Neural SLAM for Real-Time Onboard Navigation

- **arXiv**: [2610.21199v1](https://arxiv.org/abs/2610.21199v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.21199v1)
- **作者**: Shiqi Che, Yijie Liu, Shuo Wang et al.
- **发表**: 2026-10-15  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **✅ 已研读**
- **摘要**: Geometric light detection and ranging (LiDAR)--inertial simultaneous localization and mapping (SLAM) provides efficient state estimation but lacks the continuous map representation and global refinement capabilities of neural implicit SLAM, while neural implicit methods remain computationally expensive. We propose Lightweight LiDAR--Inertial Neural SLAM (LI…

### 3. MiND-SLAM: A Microcontroller-deployable Neural Dense SLAM

- **arXiv**: [2612.30703v1](https://arxiv.org/abs/2612.30703v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.30703v1)
- **作者**: Luca Crupi, Lorenzo Lamberti, Alessandro Giusti et al.
- **发表**: 2026-12-18  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: We present MiND-SLAM, the first neural dense SLAM system that runs entirely on an ultra-low-power microcontroller unit (MCU): a device 3-4 orders of magnitude less capable than the GPUs required for existing approaches. Neural SLAM algorithms track camera poses and learn a signed distance function to encode the map implicitly in the network parameters, requ…

### 4. WildFlow: Monocular Dynamic SLAM via Online Flow Residual Learning

- **arXiv**: [2612.03881v1](https://arxiv.org/abs/2612.03881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03881v1)
- **作者**: Namtae Kim, Haebeom Jung, Jaesik Park
- **发表**: 2026-12-02  ·  **类别**: cs.CV
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Most visual SLAM systems assume a static scene, which can limit tracking and reconstruction accuracy in dynamic environments. We present WildFlow, a monocular dynamic SLAM pipeline that learns per-pixel uncertainty online from optical flow. The predicted uncertainty reduces the influence of dynamic object on camera tracking. We robustly fit rigid flow to op…

### 5. AdaFF-SLAM: Dense Monocular SLAM with Adaptive Feed-forward Mapping

- **arXiv**: [2612.41073v1](https://arxiv.org/abs/2612.41073v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.41073v1)
- **作者**: Lipu Zhou, Yaoyun Kang, Shengkai Sun et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Dense monocular simultaneous localization and mapping (SLAM) is a fundamental problem in robotics. Recent advances in feed-forward models (FFMs) have demonstrated remarkable capabilities in dense geometric reconstruction, opening up new possibilities for dense monocular SLAM. Typically, existing methods sequentially apply pre-trained FFMs to arriving images…

### 6. SDF-BA: Geometric Bundle Adjustment in Signed Distance Fields for LiDAR SLAM

- **arXiv**: [2611.38137v1](https://arxiv.org/abs/2611.38137v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.38137v1)
- **作者**: Yingyu Wang, Tiancheng Li, Lan Wu et al.
- **发表**: 2026-11-27  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Signed distance fields (SDFs) provide continuous representations for dense geometric mapping, but in conventional tracking and fusion pipelines, pose errors can become embedded in the reconstructed geometry when observations are integrated using imperfect pose estimates. We present SDF-BA, a geometric bundle adjustment formulation that jointly optimizes rob…

### 7. Smartphone Indoor Localization Enhanced by Hierarchical Multi-Sensor Context Recognition

- **arXiv**: [2610.39691v2](https://arxiv.org/abs/2610.39691v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.39691v2)
- **作者**: Wenhui Feng, Muhan Weng, Jianyu Liu et al.
- **发表**: 2026-10-29  ·  **类别**: cs.LG, cs.RO
- **相关性评分**: 4  ·  **📌 info**
- **摘要**: Smartphone indoor localization requires low-cost, robust positioning across scene transitions and phone-use variations. Pedestrian dead reckoning (PDR) enables infrastructure-free deployment but accumulates errors from heading drift, structural transitions, and carrying-mode changes. Existing methods often treat contextual cues as a single event stream or l…

### 8. RTISSLAM-3D: Full 6-DoF SLAM With an In-Air 3D Imaging Sonar

- **arXiv**: [2610.22552v1](https://arxiv.org/abs/2610.22552v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.22552v1)
- **作者**: Jan Steckel, Vincent Katter, Wouter Jansen
- **发表**: 2026-10-15  ·  **类别**: cs.RO
- **相关性评分**: 2  ·  **📌 info**
- **摘要**: Echolocating bats navigate dense forests using sonar alone, and in-air 3D imaging sonars now capture the entire frontal hemisphere with every pulse. Sonar SLAM, however, has so far been planar: current systems estimate a 2D trajectory and discard the elevation information in the sonar images, an assumption that does not hold on rough and sloped terrain such…

### 9. Parameter Sensitivity Analysis for Aerial LiDAR-Inertial Odometries in low-altitude flights

- **arXiv**: [2609.12837v1](https://arxiv.org/abs/2609.12837v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2609.12837v1)
- **作者**: Robert Milijas, Jose Ramiro Martinez-de Dios, Stjepan Bogdan
- **发表**: 2026-09-11  ·  **类别**: cs.RO
- **相关性评分**: 2  ·  **📌 info**
- **摘要**: LiDAR-based SLAM (Simultaneous Localization and Mapping) and LIO (LiDAR-inertial odometry) algorithms are often used for precise navigation of unmanned aerial vehicles, especially during interactions with the aerial robot's environment. However, the performance of these algorithms is greatly dependent on the scenario, LiDAR, and robot motion characteristics…

### 10. Geodesic Flow Matching for Denoising High-Dimensional Structured Representations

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

### 1. RF-DROPO: Data-Efficient Adaptive Domain Randomization for Zero-Shot Sim-to-Real Transfer of Soft Robot Control Policies

- **arXiv**: [2612.34831v1](https://arxiv.org/abs/2612.34831v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.34831v1)
- **作者**: Andrea Protopapa, Gabriele Tiboni, Julien Vandaele et al.
- **发表**: 2026-12-21  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 12  ·  **🔥 read_now**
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

### 4. Buoyancy-Assisted Phase-Change Actuation of a Soft Robotic Limb Using Ambient Thermal Stimuli

- **arXiv**: [2612.25893v1](https://arxiv.org/abs/2612.25893v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.25893v1)
- **作者**: Kawinna Nipatphonsakun, Tetsuyou Watanabe
- **发表**: 2026-12-16  ·  **类别**: cs.RO
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Phase-change actuators provide a compact approach for untethered soft robotics by converting thermal energy into volumetric expansion of a working fluid. This study investigates a phase-change pouch actuator operating in a hybrid air-water environment, where thermal excitation and buoyancy jointly influence motion. A pouch filled with HFE-71DE was integrate…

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
1. [Bringing $π_{0.5}$ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation](https://arxiv.org/abs/2612.42549v1) — score 22
2. [BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence](https://arxiv.org/abs/2612.44088v1) — score 20
3. [DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling](https://arxiv.org/abs/2612.43260v1) — score 17

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
