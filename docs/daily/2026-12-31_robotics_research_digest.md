# 机器人研究每日摘要 · 2026-12-31

> 自动生成,共 118 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (7 篇)

### 1. Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

- **arXiv**: [2612.06252v2](https://arxiv.org/abs/2612.06252v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.06252v2)
- **作者**: Xinyue Zhu, Shuangyu Xie, Kaiyuan Chen et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the…

### 2. Robustness Margins for Local Visual Perturbations in Vision-Language-Action Policies with Flow Matching

- **arXiv**: [2612.47505v1](https://arxiv.org/abs/2612.47505v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47505v1)
- **作者**: Matthew H. Taylor, Hongzhan Yu, Sicun Gao
- **发表**: 2026-12-30  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Vision-language-action (VLA) policies often remain effective under visual disturbances such as changes in lighting, but it is not well understood why their behavior is insensitive to some perturbations and highly sensitive to others. As a first step toward understanding this robustness, we study a more local question: given a fixed observation and a perturb…

### 3. Do Successful World Model Rollouts Survive Action Replay? A Paired Analysis of Vision-Language-Action Policies in LIBERO

- **arXiv**: [2612.47436v1](https://arxiv.org/abs/2612.47436v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47436v1)
- **作者**: Bojun Long, Zonghao Yan, Xuanlu Zhao et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: When a world model depicts successful task completion, will the recorded actions succeed if replayed from the same initial state? We evaluate 4,500 action sequences selected by a vision-language-action policy under visual feedback from WoVR. We replay each sequence in LIBERO and independently evaluate the same policy with simulator feedback. Among sequences…

### 4. When and How to Apply Visual Instructions for Vision-Language-Action Models

- **arXiv**: [2612.46896v1](https://arxiv.org/abs/2612.46896v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46896v1)
- **作者**: Aleksander Wojsz, Franciszek Sobota, Marek Cygan et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Vision-Language-Action (VLA) models require precise task instructions to reliably control robots. Visual instructions can reduce the ambiguity of language inputs and improve steerability by marking targets directly in camera images, but their effectiveness depends on when and how targets are marked. We systematically ablate instruction timing, shape, delive…

### 5. Why does $π_0$ forget to speak? Model stitching locates different captioning failures in $π_0$ and $π_{0.5}$

- **arXiv**: [2612.47722v1](https://arxiv.org/abs/2612.47722v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47722v1)
- **作者**: Raahim Arbaz, Muhammad Ibrahim Khalid, Walid Khalid et al.
- **发表**: 2026-12-30  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Fine-tuning a vision-language model (VLM) into a vision-language-action model (VLA) for robot control often costs the model its language output. Three descendants of PaliGemma show this: $π_0$ and $π_0$-FAST write no COCO captions, and yet $π_{0.5}$ captions when asked a plain question - which naturally begs the question: where in the network is the loss? W…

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

## 🌐 具身智能 / 机器人基础模型 (9 篇)

### 1. BIRD: On-Policy Reasoning Distillation for Efficient Embodied AI

- **arXiv**: [2612.42716v1](https://arxiv.org/abs/2612.42716v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42716v1)
- **作者**: Alessandro Sestini, Florian Fuchs Joakim Bergdahl, Amir Baghi et al.
- **发表**: 2026-12-26  ·  **类别**: cs.AI
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Large Language Models (LLMs) have demonstrated strong reasoning capabilities that raise hopes for their use for embodied AI. However, their computational cost limits real-time, on-device deployment. Smaller models provide efficiency but fall short on reasoning-intensive tasks. We propose Behavioral Inference and Reasoning Distillation (BIRD), an on-policy o…

### 2. RobotEQ 4.0: Towards Counterfactual Social Proactive Intelligence in Embodied Agents

- **arXiv**: [2612.45889v1](https://arxiv.org/abs/2612.45889v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.45889v1)
- **作者**: Xuehao Wang, Kuofei Fang, Xinyi Che et al.
- **发表**: 2026-12-29  ·  **类别**: cs.CV
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Social Proactive Intelligence (SPI) extends embodied assistance beyond task completion to socially appropriate action selection across diverse embodied contexts and agent roles. However, previous SPI studies predominantly evaluated models in isolated scenarios, and whether embodied agents can fully mine details in complex and dynamic environments remains in…

### 3. Aligned by Default, Divergent on Request:Human LLM Judgments of Social Touch for Embodied AI

- **arXiv**: [2612.46877v1](https://arxiv.org/abs/2612.46877v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46877v1)
- **作者**: Hiroki Ishizuka, Chiaki Ishiguro
- **发表**: 2026-12-29  ·  **类别**: cs.HC, cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Embodied AI agents must decide when and how to touch people. An explicit request for touch expresses a person's preference but does not make every form of touch appropriate. We investigated whether large language models (LLMs) adjust their social touch judgments in response to such requests in the same way humans do. We compared judgments from 400 Japanese-…

### 4. Safety Doesn't Translate: Cross-Lingual Safety Degradation in VLM-Controlled Robots

- **arXiv**: [2612.44887v1](https://arxiv.org/abs/2612.44887v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44887v1)
- **作者**: Dmitrii Korotaev, Ilya Rogatov, Mikhail Sadovskiy et al.
- **发表**: 2026-12-28  ·  **类别**: cs.CL, cs.AI, cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Vision-language models (VLMs) increasingly serve as planners for embodied agents, translating natural language into physical actions, yet their safety is developed and evaluated almost exclusively in English. For an embodied agent a verbal refusal is not enough: BadRobot showed that a model can refuse a harmful request in words while still emitting the acti…

### 5. A Systematic Study of Long-Context Streaming Audiovisual Memory Representations for Embodied Agents

- **arXiv**: [2612.47401v1](https://arxiv.org/abs/2612.47401v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47401v1)
- **作者**: Haochen Zhang, Sachit Mahajan, Omid Alizadeh et al.
- **发表**: 2026-12-29  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Long-term embodied agents operation requires a persistent memory they can update in real time and query for reasoning. Scaling this memory to a deployed system however, remains challenging due to finite storage, increasing multimodal context, and latency constraints. Thus we ask, what makes a useful memory representation for embodied agents? Recent work has…

### 6. SchemaRUA: Bootstrapping and Re-Bootstrapping Motor Skills for Robot-Use Agents

- **arXiv**: [2612.45878v1](https://arxiv.org/abs/2612.45878v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.45878v1)
- **作者**: Dongze He, Qianqian Xu, Zitai Wang et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO, cs.AI, cs.LG
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Embodied agents in changing environments need to learn motor skills from scratch, reuse earlier skills when conditions return, and redesign broken gaits without losing prior ones. Existing robot-use agents (RUAs) often rely on pre-built actions or edit one script in place, overwriting earlier skills and struggling with structural faults. Inspired by cogniti…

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

### 9. PHABS: A Handheld Haptic Device for Force-Annotated Bimanual Teleoperation Data

- **arXiv**: [2612.20216v1](https://arxiv.org/abs/2612.20216v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.20216v1)
- **作者**: Calvin Joyce, Vela Benedicto, Jake Honma et al.
- **发表**: 2026-12-12  ·  **类别**: cs.RO, cs.HC
- **相关性评分**: 3  ·  **📌 info**
- **摘要**: Robot foundation models can be fine-tuned on teleoperated demonstrations, and a demonstration records whatever force the operator applied. Most teleoperation inter- faces return no force, so operators apply more force than the task needs. This extra force can break a fragile object, and even when it does not break, the extra force ends up in the training da…

## 🦵 人形 / 足式机器人 (28 篇)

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

### 3. From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

- **arXiv**: [2612.40954v1](https://arxiv.org/abs/2612.40954v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40954v1)
- **作者**: Yichong Zhang, Jiayi Qian, Yanxiang Zhu et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level poli…

### 4. SteerWBC: Precise and Steerable Whole-Body Control for Humanoids

- **arXiv**: [2612.40660v1](https://arxiv.org/abs/2612.40660v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40660v1)
- **作者**: Jingze Zhang, Ziyu Meng, Dianyi Yang et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Humanoid manipulation data remains scarce, while demonstrations from human hands, hand-held grippers, and other robots are far more abundant. Reusing these sources for humanoids requires a whole-body controller that executes sparse 6D keypoint trajectories with millimeter-level precision and coordinated body support. Existing imitation-based whole-body trac…

### 5. Giving LLM Agents a Body: Zero-Shot Whole-Body Operation of Humanoid Robots

- **arXiv**: [2612.43096v1](https://arxiv.org/abs/2612.43096v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.43096v1)
- **作者**: Yan Gong, Zheng Chu, Hari Mohan Pandey et al.
- **发表**: 2026-12-27  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: LLM agents such as Codex and OpenCode live in the world of software. We extend them into the physical world by giving them a body. An off-the-shelf command-line (CLI) agent can then operate a full humanoid robot: it walks, squats, and uses both hands to finish household tasks, with no robot training and no task-specific code. What makes this possible is Age…

### 6. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 7. Unifying Fingertip Motion and Joint Posture for Dexterous Hand Retargeting

- **arXiv**: [2612.44305v1](https://arxiv.org/abs/2612.44305v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44305v1)
- **作者**: Juhan Park, Yeoncheol Jang, joong Gil Kim et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Unsupervised hand retargeting trains a feed-forward map from the operator's hand, the leader, to a robot hand, the follower, using geometric objectives alone. These objectives constrain fingertip positions but leave the hand posture ambiguous. The robot may bend at a different joint from the operator, causing grasps such as finger wrapping to fail. Direct j…

### 8. SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller

- **arXiv**: [2612.39819v1](https://arxiv.org/abs/2612.39819v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39819v1)
- **作者**: Jinyi Sun, Zuxing Lu, Yangsong Zhang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limit…

### 9. LatentBFM: A Latent-Predictive Behavioral Foundation Model for Zero-Shot Humanoid Whole-Body Control

- **arXiv**: [2612.39159v1](https://arxiv.org/abs/2612.39159v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.39159v1)
- **作者**: Zeru Zhao, Junhao Li, Yujun Liang et al.
- **发表**: 2026-12-23  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Behavioral Foundation Models (BFMs) unify pose goals, motion tracking, and reward-driven humanoid control under one promptable policy. However, existing unsupervised RL BFMs largely rely on Forward-Backward (FB) representations, whose contrastive objective and strong orthonormality constraints can limit latent expressivity in high-DoF whole-body control. We…

### 10. Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video

- **arXiv**: [2612.37691v1](https://arxiv.org/abs/2612.37691v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.37691v1)
- **作者**: Hojune Kim, Vishal Subbiah, Kota Kondo et al.
- **发表**: 2026-12-22  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which…

## 🦾 操控 / 灵巧手 / 抓取 (43 篇)

### 1. Unlocking reliable dexterous manipulation from real-world online learning through a soft hand

- **arXiv**: [2612.47051v1](https://arxiv.org/abs/2612.47051v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47051v1)
- **作者**: Longyan Wu, Jieji Ren, Jun Jiang et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Reliable dexterous manipulation remains challenging given mechanical complexity and the difficulty of learning to coordinate many degrees of freedom with limited demonstration coverage and costly real-world reinforcement learning. Inspired by the joint synergies and soft-tissue compliance of the human hand, we develop SoftSkill. A soft hand adaptively accom…

### 2. DexTacMimic: Toward Long-Horizon Dexterous Manipulation via Touch World Modeling

- **arXiv**: [2612.43260v1](https://arxiv.org/abs/2612.43260v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.43260v1)
- **作者**: Yibiao Hu, Haoyu Zhao, Xudong Wang et al.
- **发表**: 2026-12-27  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Visuomotor imitation policies learn complex manipulation skills from demonstrations, yet they must infer grasp stability from images and proprioception. When the fingers obscure the object, a policy may miss the onset of slip and continue to the next stage after losing its grasp. Changes in fingertip forces can reveal slip before the object visibly moves, g…

### 3. DexHarness: Harness Learning for Dexterous Manipulation

- **arXiv**: [2612.42300v1](https://arxiv.org/abs/2612.42300v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.42300v1)
- **作者**: Dongjae Jeon, Hyunseung Kim, Kangwook Lee
- **发表**: 2026-12-25  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Recent frontier models have demonstrated the ability to control robots directly without a dedicated action model. However, recent studies have reported limited success on dexterous manipulation tasks that require fine coordination of multiple fingers. In this work, we investigate whether harness learning can improve the dexterous manipulation capabilities o…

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

### 6. DexTrust: Learning Dexterous Manipulation from Noisy Hand-Object Estimates in Monocular Videos

- **arXiv**: [2612.40788v1](https://arxiv.org/abs/2612.40788v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.40788v1)
- **作者**: Haoxuan Xu, Yinghao Liu, Chengfeng Zhao et al.
- **发表**: 2026-12-24  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Learning dexterous manipulation from human videos is important for scaling robot skills. A common approach estimates the hand and object poses from a monocular video and learns the task with reinforcement learning (RL) in simulation. However, the estimated poses are inevitably noisy, and residual errors can remain even after reference refinement. We observe…

### 7. Coarse-to-Fine Imitation Learning: Robot Manipulation from a Single Demonstration

- **arXiv**: [2105.06411v2](https://arxiv.org/abs/2105.06411v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2105.06411v2)
- **作者**: Edward Johns
- **发表**: 2021-05-13  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: We introduce a simple new method for visual imitation learning, which allows a novel robot manipulation task to be learned from a single human demonstration, without requiring any prior knowledge of the object being interacted with. Our method models imitation learning as a state estimation problem, with the state defined as the end-effector's pose at the p…

### 8. V2W: Vision-Guided Precision Dexterous Manipulation via Weight-Space Programming

- **arXiv**: [2612.46069v1](https://arxiv.org/abs/2612.46069v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46069v1)
- **作者**: Haochen Liu, Xing Liu, Yaowen Hu et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-guided precision dexterous manipulation demands tight coupling between open-world visual perception and geometrically accurate closed-loop control. Recent weight-space programming methods enable foundation models to synthesize neural controllers without gradient training, yet existing approaches operate blind on fixed scene geometry because reasoning…

### 9. Paidex: Dense Interaction Caption is All You Need

- **arXiv**: [2612.44304v1](https://arxiv.org/abs/2612.44304v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.44304v1)
- **作者**: Primotion Team, Shiyi Liang, Xinpan Meng et al.
- **发表**: 2026-12-28  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: What limits the scalability of dexterous manipulation pretraining from egocentric human demonstrations? A single task description can span many hand movements, allowing a policy to predict actions from visual cues alone. More videos may reinforce these shortcuts and limit generalization. We introduce Paidex, a vision-language-action model pretrained on appr…

### 10. Energy-based modelling of a coupled tendon-driven robot finger with locking friction: identification from built-in sensors and prediction of contact behaviour on the Shadow Dexterous Hand

- **arXiv**: [2612.46347v1](https://arxiv.org/abs/2612.46347v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46347v1)
- **作者**: Rajmeet Singh, Manveen Kaur, Shahpour Alirezaee
- **发表**: 2026-12-29  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: The article addresses a general modelling and simulation problem: simulators of dexterous robot hands use ideal joint actuators and omit the tendon transmission and dry friction that govern slow, contact-rich motion, which widens the gap between simulation and hardware. We build a multi-domain, energy-consistent bond graph simulation model of a tendon-drive…

## 🎓 模仿学习 / 强化学习 (13 篇)

### 1. OSM-VSLAM: A General OpenStreetMap-Aided Framework for On-Road Stereo Visual SLAM

- **arXiv**: [2612.46086v1](https://arxiv.org/abs/2612.46086v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46086v1)
- **作者**: Lingtong Zhong, Guoqing Chen
- **发表**: 2026-12-29  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Stereo visual odometry drifts, and small errors in calibration and matching bias its scale. OpenStreetMap (OSM) could bound this drift, but its centerlines are imprecise, road widths are often missing, and long straight roads say nothing about the distance driven. We present OSM-VSLAM, a general framework that aids on-road stereo visual SLAM with OSM and le…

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

### 6. Recursive Sim-to-Real: Co-Evolving a Simulator and a Policy through Physical Self-Improvement

- **arXiv**: [2612.46234v1](https://arxiv.org/abs/2612.46234v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.46234v1)
- **作者**: Hanjiang Hu, Silong Yong, Cheng Yang et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: Reinforcement learning (RL) is cheap in simulation, but its result is judged on the real robot. The sim-to-real gap is difficult to close because a policy can learn to exploit small errors in the simulator. To narrow this gap, we study how the simulator and the policy co-evolve. Recursive Sim-to-Real (RS2R) alternates between two parameter spaces. In the po…

### 7. Conscious Frontier Analysis Model: Learning-Based Path Planning for PointGoal Navigation

- **arXiv**: [2612.29779v1](https://arxiv.org/abs/2612.29779v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.29779v1)
- **作者**: Shri Harish Manoharan, Wei-Yu Chiu, Chao-Tsung Huang
- **发表**: 2026-12-17  ·  **类别**: cs.RO, eess.SY
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: The objective of PointGoal navigation is to guide mobile robot to their destination in the shortest distance possible without a prioir map. However, due to the environment uncertainty, finding a solution is complicated. To address this issue, we propose a conscious frontier analysis model based on a partially observable Markov decision process. Our model us…

### 8. Enhancing 3D Visual SLAM via Roadside Infrastructure and Cloud-aggregated References

- **arXiv**: [2612.32457v1](https://arxiv.org/abs/2612.32457v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.32457v1)
- **作者**: Jiahe Cui, Shuyao Shi, Yuze He et al.
- **发表**: 2026-12-19  ·  **类别**: cs.RO
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: Visual SLAM is a promising approach for localization and mapping in autonomous driving using cost-effective visual sensors. However, existing visual SLAM frameworks suffer from substantial cumulative drift in real-world driving scenarios. In this paper, we propose VI-SLAM, a system that leverages distributed intelligent roadside infrastructure to achieve hi…

### 9. Neural Multivariate Regression: Qualitative Insights from the Unconstrained Feature Model

- **arXiv**: [2505.09308v2](https://arxiv.org/abs/2505.09308v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2505.09308v2)
- **作者**: George Andriopoulos, Soyuj Jung Basnet, Juan Guevara et al.
- **发表**: 2025-05-14  ·  **类别**: cs.LG
- **相关性评分**: 6  ·  **👀 watch**
- **摘要**: The Unconstrained Feature Model (UFM) is a mathematical framework that enables closed-form approximations for minimal training loss and related performance measures in deep neural networks (DNNs). This paper leverages the UFM to provide qualitative insights into neural multivariate regression, a critical task in imitation learning, robotics, and reinforceme…

### 10. Unblur-SLAM: Dense Neural SLAM for Blurry Inputs

- **arXiv**: [2603.26810v1](https://arxiv.org/abs/2603.26810v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2603.26810v1)
- **作者**: Qi Zhang, Denis Rozumny, Francesco Girlanda et al.
- **发表**: 2026-03-26  ·  **类别**: cs.CV, eess.IV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: We propose Unblur-SLAM, a novel RGB SLAM pipeline for sharp 3D reconstruction from blurred image inputs. In contrast to previous work, our approach is able to handle different types of blur and demonstrates state-of-the-art performance in the presence of both motion blur and defocus blur. Moreover, we adjust the computation effort with the amount of blur in…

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

## 🧪 仿真 / Sim2Real (2 篇)

### 1. A Modular and Auditable Policy-to-Controller Contract for Learned Residual Motion on Industry Robot

- **arXiv**: [2612.47760v1](https://arxiv.org/abs/2612.47760v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47760v1)
- **作者**: Yichen Jiang, Tian Lyu, Hong Cheng et al.
- **发表**: 2026-12-30  ·  **类别**: cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Learning-based seam tracking remains vulnerable to the sim-to-real gap, where policies that perform reliably in simulation may fail when deployed on physical robots. Observation fields, task-space actions, coordinate frames, units, timing, command freshness, and controller ownership are often specified by different software layers. We present ABBpy as a mod…

### 2. Photorealism Is Overrated: Cheap 2.5D Synthesis Matches Path-Traced Rendering for SKU Recognition from Thumbnails

- **arXiv**: [2612.47361v1](https://arxiv.org/abs/2612.47361v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47361v1)
- **作者**: Balakumaran Nandagopal
- **发表**: 2026-12-29  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: A new product reaches the shelf with a pack-shot thumbnail and no labelled shelf images. We study how to train a stock-keeping-unit (SKU) classifier from that thumbnail alone, and how much rendering realism the task needs. The answer is very little. Our synthesis is deliberately cheap: the thumbnail's silhouette becomes a thin mesh, simplex noise crumples i…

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

### 3. Zero-shot Puncture Detection for Soft Robots with a Single IMU

- **arXiv**: [2612.47452v1](https://arxiv.org/abs/2612.47452v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.47452v1)
- **作者**: Tejonidhi R. Deshpande, Rishabh Goel, Yunzhi Li et al.
- **发表**: 2026-12-29  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Soft robots promise safe and compliant interaction. With applications ranging from surgical robotics to search and rescue, these machines often encounter rough interaction with their environment. Soft silicone pneumatic actuators are particularly well suited for powering these systems, providing smooth, flexible, and adaptive movement. While they are inhere…

### 4. Generative Co-Design for Soft-Body Locomotion

- **arXiv**: [2612.38439v1](https://arxiv.org/abs/2612.38439v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.38439v1)
- **作者**: Qiuan Yang, Changyu Hu, Yanke Qu et al.
- **发表**: 2026-12-23  ·  **类别**: cs.GR, cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Nature demonstrates that diverse body shapes enable effective locomotion across a wide range of environments. Inspired by this observation, we aim to co-design diverse and effective soft robots by jointly generating their shapes and motions. We develop a generative co-design framework consisting of three key components: representation design, dataset constr…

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
3. [Unlocking reliable dexterous manipulation from real-world online learning through a soft hand](https://arxiv.org/abs/2612.47051v1) — score 19

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
