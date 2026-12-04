# 机器人研究每日摘要 · 2026-12-04

> 自动生成,共 116 篇命中论文。

## 🧠 视觉-语言-动作模型 (VLA) (6 篇)

### 1. AeroVLA+: A Minimalist End-to-End Vision-Language-Action Framework for UAV Navigation with Onboard Deployment

- **arXiv**: [2612.03001v1](https://arxiv.org/abs/2612.03001v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03001v1)
- **作者**: Peng Xu, Chengcheng Wang, Linbo Wang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Vision-language navigation for unmanned aerial vehicles requires visual interpretation and continuous control in three-dimensional environments. Existing hierarchical approaches often rely on dense oracle guidance or auxiliary object detectors, limiting navigation autonomy and potentially creating semantic gaps between multimodal perception and action. To a…

### 2. InterTrojan: Interaction-Aware Backdoor Attacks on Multi-Agent Vision-Language-Action Systems

- **arXiv**: [2612.03110v1](https://arxiv.org/abs/2612.03110v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03110v1)
- **作者**: Haotian Zhou
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Vision-language-action (VLA) models are moving from single-robot control to teams of embodied agents that share a workspace, observe one another, and coordinate over long horizons. This shift creates a new attack surface: a victim observes teammates whose articulated activities may serve as visual trigger conditions. Existing VLA backdoors focus on isolated…

### 3. System-Level Pipeline Architectures for Eliminating Inference and Data Redundancy in Autonomous Robots

- **arXiv**: [2612.04953v1](https://arxiv.org/abs/2612.04953v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04953v1)
- **作者**: Kin Chit Chao, Shu Jui Chang, Di Wu
- **发表**: 2026-12-03  ·  **类别**: cs.RO, cs.DC, cs.LG
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Autonomous robots increasingly rely on vision-language and vision-language-action models for perception and reasoning, but running these models at every control step repeats work whose results are often still valid. This survey examines system-level approaches to reducing this redundancy through three complementary dimensions: scheduling, which determines w…

### 4. Weight-Space Programming for Targeted Repair of Robot Foundation Models

- **arXiv**: [2611.31715v2](https://arxiv.org/abs/2611.31715v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.31715v2)
- **作者**: Kyle Coelho, Eugen Solowjow
- **发表**: 2026-11-24  ·  **类别**: cs.RO
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: This paper demonstrates an approach for correcting failures of robot foundation models (RFMs) without additional data collection, demonstrations, or training. We apply weight-space programming (WSP), in which a language-model agent directly reads and writes a neural network's parameters, to a large, pre-trained vision-language-action policy. The idea is sim…

### 5. PAT: A Local Physical Agent That Teaches Its Own VLA

- **arXiv**: [2612.04896v1](https://arxiv.org/abs/2612.04896v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04896v1)
- **作者**: Juyi Lin, Siyuan Ma, Yu Qi et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO, cs.CL
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Vision-language-action (VLA) models follow language commands across many scenes, yet struggle with vague or knowledge-intensive instructions, multi-step tasks and recovery. A vision-language orchestrator that hands a VLA one subgoal at a time can follow such instructions, but the VLA is trained without it, and naively fine-tuning the VLA often lowers overal…

### 6. SpatioSight: From Motion Intent to Spatially Informed Flight Actions for Aerial Vision-Language Navigation

- **arXiv**: [2612.04110v1](https://arxiv.org/abs/2612.04110v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04110v1)
- **作者**: Zhen Li, Zhongrui You, Junli Liu et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Aerial vision-language navigation requires a UAV to translate high-level task intent into 3D actions as motion continuously changes its pose and observation. Direct-prediction vision-language-action models learn spatial regularities implicitly through action supervision, but do not explicitly model the relation between intended motion and subsequent scene g…

## 🌐 具身智能 / 机器人基础模型 (12 篇)

### 1. PingParty: Real-Time Coordination of Embodied Agent Teams

- **arXiv**: [2612.04935v1](https://arxiv.org/abs/2612.04935v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04935v1)
- **作者**: Yunwei Jiang, Fanrui Zhang, Kang He et al.
- **发表**: 2026-12-03  ·  **类别**: cs.AI
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Embodied foundation-model teams are mostly evaluated in worlds that pause while agents think, isolating paused task capability while hiding the physical cost of deliberation and communication. For real-time tasks, teams must act in small time frames while agents still share private observations about the environment, creating a speed-expressiveness tension…

### 2. BioAVNav: Emulating Biological Multisensory Integration in a Hierarchical Framework for Audio-Visual Navigation

- **arXiv**: [2612.01439v1](https://arxiv.org/abs/2612.01439v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.01439v1)
- **作者**: Hanyu Liu, Guoxuan Chi, Yuchong Gao et al.
- **发表**: 2026-12-01  ·  **类别**: cs.AI
- **相关性评分**: 10  ·  **👀 watch**
- **摘要**: Audio--visual navigation in multi-source environments requires an embodied agent to determine whether auditory and visual observations refer to the target, reject salient distractors, and retrieve useful history during long-horizon search. Existing methods often fuse modality-specific observations and memory features without explicitly modeling target-condi…

### 3. EPGS-World: Contactable Physical Gaussian Worlds for Real-Time Simulation of Robot Interaction with Elastoplastic Environments

- **arXiv**: [2612.03496v1](https://arxiv.org/abs/2612.03496v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03496v1)
- **作者**: Zhenyu Liang, Taicong Chen, Luyu Ju et al.
- **发表**: 2026-12-02  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Physically augmented Gaussian splatting can turn real environments into digital twins for training embodied agents. Extending these worlds to deformable terrain is difficult: Gaussian primitives usually serve only as a visual layer, so contact acts on geometry other than the rendered one, and accurate elastoplastic solvers such as the material point method…

### 4. Praxis-1: From Video Pretraining to Robot Control

- **arXiv**: [2612.04352v1](https://arxiv.org/abs/2612.04352v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04352v1)
- **作者**: Aarush Gupta, Anastasis Germanidis, Andy Chen et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Praxis-1 is a visuomotor policy built on a 27B-parameter mixture-of-experts video foundation model. A small action expert reads the video backbone while both denoise the next chunk of video and actions, so the actions are conditioned on the future the model imagines. To locate the remaining error, we compare actions read off the true future with actions rea…

### 5. IncR-3DSGG: Incremental Posed RGB Image Based 3D Scene Graph Generation via Privileged Depth Supervision

- **arXiv**: [2611.15429v1](https://arxiv.org/abs/2611.15429v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15429v1)
- **作者**: Mrunmai Phatak, Daniel Kienzle, Roman Küble et al.
- **发表**: 2026-11-11  ·  **类别**: cs.CV
- **相关性评分**: 9  ·  **👀 watch**
- **摘要**: Scene graphs provide a compact, structured representation of environments by capturing objects and their spatial or semantic relationships in a form suitable for embodied agents. Existing 3D scene graph generation methods often rely on depth sensing at inference, either to associate object instances across views via point cloud overlap or to compute inter-o…

### 6. EmbodiEvo: Continual Experience Evolution for Self-Improving Embodied Agents

- **arXiv**: [2612.03276v1](https://arxiv.org/abs/2612.03276v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03276v1)
- **作者**: Zhifeng Gu, Ying Chen, Zhe Hu et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 8  ·  **👀 watch**
- **摘要**: As environments and task demands change, previously useful experience may become less effective, requiring embodied agents to continually evolve their stored experience. Experiences are inherently interdependent: revising one can alter when and how others apply, calling for experiences and their relations to evolve together. We present EmbodiEvo, a self-imp…

### 7. MCN-SLAM: Multi-Agent Collaborative Neural SLAM with Hybrid Implicit Neural Scene Representation

- **arXiv**: [2506.18678v2](https://arxiv.org/abs/2506.18678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2506.18678v2)
- **作者**: Tianchen Deng, Guole Shen, Xun Chen et al.
- **发表**: 2025-06-23  ·  **类别**: cs.CV, cs.RO
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Neural implicit scene representations have recently shown promising results in dense visual SLAM. However, existing implicit SLAM algorithms are constrained to single-agent scenarios, and fall difficulties in large-scale scenes and long sequences. Existing NeRF-based multi-agent SLAM frameworks cannot meet the constraints of communication bandwidth. To this…

### 8. Robot Control Does Not Make Agents More Robust to Visual Attacks

- **arXiv**: [2612.03452v1](https://arxiv.org/abs/2612.03452v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03452v1)
- **作者**: Caibo Fu, Xiaoyu Zhang, Tianlin Li
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Vision-language models can now control robot arms without task-specific training. Their safety is usually tested with harmful commands or with instructions hidden in digital content such as emails and tool outputs. Visual attacks place text in the images an agent sees, such as a printed note in the scene or a banner on a camera feed. This paper asks whether…

### 9. Words to Masks: Pixel Grounding by Reading Out Pretrained MLLM Representations

- **arXiv**: [2612.02971v1](https://arxiv.org/abs/2612.02971v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.02971v1)
- **作者**: Yejie Guo, Haobo Yuan, Haotao Wang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.CV
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Pixel-level grounding enables multimodal large language models (MLLMs) to translate visual understanding into precise interactions for AI assistants and embodied agents. However, existing methods rely on costly specialist segmenters or segmentation-specific adaptations, increasing computation and risking degradation of general vision-language capabilities.…

### 10. ProgressFlip: Learning Frame-Level Relative Progress for Long-Horizon Tasks from Human Interventions

- **arXiv**: [2611.38804v1](https://arxiv.org/abs/2611.38804v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.38804v1)
- **作者**: Qiuyi Gu, Zhipeng Hu, Jinyang Xiao et al.
- **发表**: 2026-11-28  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Post-training of robot foundation models increasingly relies on mixed-quality interaction data, which interleaves autonomous rollouts, failure-prone behaviors, and manual recoveries within single trajectories. Exploiting such data requires fine-grained credit assignment, yet accurately evaluating real failure states remains challenging, especially for long-…

## 🦵 人形 / 足式机器人 (31 篇)

### 1. QLIMB: End-to-End Whole-Body Control for Quadruped Loco-Manipulation and Balance on Complex Terrains

- **arXiv**: [2612.04860v1](https://arxiv.org/abs/2612.04860v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04860v1)
- **作者**: Quancheng Qian, Peng Zhai, Zonghao Zhang et al.
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 22  ·  **🔥 read_now**
- **摘要**: Equipping quadruped robots with manipulators significantly expands their operational workspace. However, for small-scale systems constrained by limited joint torques, achieving robust whole-body control on unstructured terrains remains a substantial challenge. Existing learning-based methods often face an inherent trade-off between locomotion stability and…

### 2. HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation

- **arXiv**: [2611.41337v1](https://arxiv.org/abs/2611.41337v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.41337v1)
- **作者**: Jiajun Fu, Shuanghao Bai, Youyi Kou et al.
- **发表**: 2026-11-30  ·  **类别**: cs.RO
- **相关性评分**: 20  ·  **🔥 read_now**
- **摘要**: Recent advances in vision-language-action models and whole-body control have rapidly expanded the capabilities of humanoid loco-manipulation, enabling generalist policies to perform increasingly diverse tasks with a single model. However, existing benchmarks often focus on individual tasks or small task suites, making it difficult to systematically evaluate…

### 3. QuadArm-VLA: Shaping Vision-Language-Action Systems for General Quadrupedal Whole-Body Loco-Manipulation

- **arXiv**: [2611.40244v1](https://arxiv.org/abs/2611.40244v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.40244v1)
- **作者**: Zhiming Xu, Xu Li, Yi Zou et al.
- **发表**: 2026-11-30  ·  **类别**: cs.RO
- **相关性评分**: 20  ·  **🔥 read_now**
- **摘要**: Autonomous quadrupedal loco-manipulation systems remain underexplored. Extending humanoid vision-language-action (VLA) pipelines is not straightforward, as this composite embodiment has no direct kinematic counterpart from which motion references can be retargeted. This raises two open questions: how an arm-body-coordinated whole-body controller should be d…

### 4. SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain

- **arXiv**: [2612.03074v1](https://arxiv.org/abs/2612.03074v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03074v1)
- **作者**: Aneesh Chavan, Claudia Castagna, Rohan Chandra
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation. This paradigm is relatively unexplored for photoreal…

### 5. EMR: Efficient and High-Fidelity Motion Retargeting for Humanoids and Dexterous Hands

- **arXiv**: [2612.03948v1](https://arxiv.org/abs/2612.03948v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03948v1)
- **作者**: Zuxing Lu, Jinyi Sun, Han Zhou et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Large-scale human motion datasets offer a scalable path toward general-purpose humanoid robots, but transferring human demonstrations to robot embodiments requires kinematic retargeting for locomotion, dexterous manipulation, and whole-body human-object interaction (HOI). Most existing methods address a single domain and face a trade-off between speed and p…

### 6. LocoMan: A Large-Scale Dataset and Benchmark for Whole-Body Humanoid Loco-Manipulation

- **arXiv**: [2612.01678v2](https://arxiv.org/abs/2612.01678v2)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.01678v2)
- **作者**: Tengjie Zhu, Guanzhu Ren, Tianshuo Yang et al.
- **发表**: 2026-12-01  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Whole-body humanoid loco-manipulation is crucial and challenging for general-purpose embodied intelligence, requiring the integration of locomotion, dexterous manipulation, and adaptive posture control. However, existing datasets and benchmarks offer limited coverage of these coordinated behaviors or narrow task suites, hindering systematic assessment of hu…

### 7. Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots

- **arXiv**: [2611.37799v1](https://arxiv.org/abs/2611.37799v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.37799v1)
- **作者**: Haihong Hao, Hui Zhu, Tingda Zhuang et al.
- **发表**: 2026-11-27  ·  **类别**: cs.RO, cs.AI
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Reali…

### 8. Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads

- **arXiv**: [2612.00188v1](https://arxiv.org/abs/2612.00188v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.00188v1)
- **作者**: Sri Aditya Deevi, Guillem Casadesus Vila, Grace X. Gao
- **发表**: 2026-11-30  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Humanoids sent to disaster sites, remote facilities, or space habitats will need to move equipment and clear paths. This can mean walking while pushing or pulling an object such as a cart, a trolley, or a chair. A common design pairs a learned locomotion policy with a separate upper-body controller, which is convenient as long as the hands carry nothing. On…

### 9. From Tabletop to Walking Bot: Deploying a VLA Model on a Legged Manipulator Robot

- **arXiv**: [2610.32271v1](https://arxiv.org/abs/2610.32271v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.32271v1)
- **作者**: Giovanni Minelli, Antonio Langella, Giovanni B. Dessy et al.
- **发表**: 2026-10-23  ·  **类别**: cs.RO
- **相关性评分**: 13  ·  **🔥 read_now**
- **摘要**: Vision-language-action (VLA) models are typically pretrained on broad, diverse datasets and subsequently fine-tuned on a comparatively small dataset tailored to a specific target robot. Such adaptation recipe is now widely established, achieving its most mature results on fixed-base arms due to their static base dynamics and consistent reference frame. Moun…

### 10. Safety-Conditioned Motion Tracking for Humanoid Robots

- **arXiv**: [2612.03087v1](https://arxiv.org/abs/2612.03087v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03087v1)
- **作者**: Daniel Morton, Marco Pavone, Carmelo Sferrazza et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 12  ·  **🔥 read_now**
- **摘要**: Reinforcement learning has recently enabled humanoid robots to track agile reference motions, but blindly tracking these motions (with no knowledge of the external environment) can quickly lead to damage or injury to the robot, its surroundings, and any people in close proximity. Purely model-based safety layers provide an initial approach to addressing the…

## 🦾 操控 / 灵巧手 / 抓取 (36 篇)

### 1. DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation

- **arXiv**: [2612.03165v1](https://arxiv.org/abs/2612.03165v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03165v1)
- **作者**: Zhongjin Luo, Haiyang Sun, Naiyu Fang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO, cs.AI, cs.CV
- **相关性评分**: 20  ·  **🔥 read_now**
- **摘要**: Large-scale demonstration datasets and standardized benchmarks have advanced gripper-based manipulation, yet extending this progress to dexterous hands requires resources that capture fine-grained hand-object interactions within functional tasks. Script-based generators require task-specific engineering, while teleoperation incurs substantial operator effor…

### 2. WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning

- **arXiv**: [2612.03667v1](https://arxiv.org/abs/2612.03667v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03667v1)
- **作者**: Liyou Zhou, Omar Faris, Sebastian Pattinson et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Teleoperation of robot arms is the backbone of dataset collection for imitation learning methods. Existing human-to-robot teleoperation solutions typically rely on mapping the human hand pose to the robot end-effector, rendering them ineffective for whole-arm teleoperation of redundant robot arms where null-space control is necessary for task execution. In…

### 3. SageVLA-D0: A Dual-System Framework for High-Frequency Interaction-Aware Dexterous Manipulation

- **arXiv**: [2612.02556v1](https://arxiv.org/abs/2612.02556v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.02556v1)
- **作者**: Yangkun Zhu, Yifan Zhu, Chengyu Lin et al.
- **发表**: 2026-12-01  ·  **类别**: cs.RO, cs.CV
- **相关性评分**: 19  ·  **🔥 read_now**
- **摘要**: Generalist vision-language-action(VLA) policies can generate task-level plans, but dexterous manipulation requires adapting ongoing actions to changing contact conditions while preserving task intent. We present SageVLA-D0, an asynchronous dual-system framework that, to our knowledge, is the first VLA framework to couple a generalist task-level planner with…

### 4. GigaWorld-Policy-0.6: Learning Dexterous Manipulation from Human Videos

- **arXiv**: [2611.40739v1](https://arxiv.org/abs/2611.40739v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.40739v1)
- **作者**: Angyuan Ma, Boyuan Wang, Bingyao Yu et al.
- **发表**: 2026-11-30  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Dexterous manipulation is essential for many real-world tasks, yet robots still struggle to achieve human-like agility under occlusion and complex hand-object interactions. World-action models (WAMs) offer a promising approach by jointly learning action generation and visual dynamics. However, robot demonstrations are costly and limited in diversity. Compar…

### 5. TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation

- **arXiv**: [2611.07881v1](https://arxiv.org/abs/2611.07881v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.07881v1)
- **作者**: Yijiong Lin, Wenhao He, Toby Jack et al.
- **发表**: 2026-11-05  ·  **类别**: cs.RO
- **相关性评分**: 17  ·  **🔥 read_now**
- **摘要**: Robotic simulators that represent shear within tactile sensing are becoming increasingly important for contact-rich manipulation. However, simulating contact shear with high-fidelity deformable or soft-body simulation is computationally demanding, limiting scalability to large-scale reinforcement learning. Here we introduce \textit{TactileLab}, a scalable m…

### 6. Brick But Agile: A Compact, Modular Anthropomorphic LEGO Dexterous Hand for Education and Research

- **arXiv**: [2611.39594v1](https://arxiv.org/abs/2611.39594v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.39594v1)
- **作者**: Renjun Gao, Cheng Li, Yuhang Hu et al.
- **发表**: 2026-11-29  ·  **类别**: cs.RO
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: Dexterous hands enable versatile robotic manipulation, yet custom fabrication can limit access to these platforms. LEGO's readily available parts and reversible connections simplify reproduction and modification. We present Brick But Agile (BBA), the first LEGO dexterous robotic hand: a modular, human-scale five-finger platform assembled from standard LEGO…

### 7. SoTa: Soft Tactile Skins for Dexterous Manipulation

- **arXiv**: [2610.02338v1](https://arxiv.org/abs/2610.02338v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2610.02338v1)
- **作者**: Jingyun Yang, Baiyu Shi, Timothy Yu et al.
- **发表**: 2026-10-01  ·  **类别**: cs.RO, cs.LG
- **相关性评分**: 16  ·  **🔥 read_now**
- **摘要**: A growing body of work suggests that tactile sensing gives robot policies contact information that complements vision in dexterous manipulation. However, visuo-tactile robot data remains scarce: dexterous demonstrations require teleoperating robots, which limits dataset scale. Human demonstrations are far cheaper to collect and offer a path to scale this da…

### 8. DexLaWAM: Geometry-Grounded Latent World Action Model for Dexterous Manipulation

- **arXiv**: [2612.00916v1](https://arxiv.org/abs/2612.00916v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.00916v1)
- **作者**: Yuheng Zhao, Jianshu Hu, Zhiyuan Guan et al.
- **发表**: 2026-12-01  ·  **类别**: cs.RO
- **相关性评分**: 15  ·  **🔥 read_now**
- **摘要**: Latent world models have manifested great potential in enhancing policies' performance on various kinds of gripper-based manipulation tasks with world dynamic priors gained through pretraining over colossal egocentric data, but extending their success to dexterous manipulation tasks remains challenging because the coarse-grained nature of latent feature rep…

### 9. Repair2Skill: A Vision-Language-Action Framework for Robotic Furniture Repair

- **arXiv**: [2612.04796v1](https://arxiv.org/abs/2612.04796v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.04796v1)
- **作者**: Mukesh Mani Tripathi, Huang Xin, Qingqing Li
- **发表**: 2026-12-03  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Repair tasks differ fundamentally from robotic assembly, requiring fault localization, reverse dependency reasoning, and safe interaction with structurally degraded objects. While recent vision-language models have shown promise for high-level task reasoning, applying them to repair scenarios demands careful integration with perception, dependency modeling,…

### 10. UA-WAM: Unified Action Representation For World Action Model

- **arXiv**: [2612.03374v1](https://arxiv.org/abs/2612.03374v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03374v1)
- **作者**: Dong Fang, Youjun Wu, Feixuan Huang et al.
- **发表**: 2026-12-02  ·  **类别**: cs.RO
- **相关性评分**: 14  ·  **🔥 read_now**
- **摘要**: Learning dexterous manipulation with world action models (WAMs) is limited by the scarcity of dexterous-hand data and their fragmentation across hardware designs, which hinder joint training across embodiments. We present UA-WAM, a WAM framework with an explicit, unified action representation for heterogeneous dexterous hands. This representation accommodat…

## 🎓 模仿学习 / 强化学习 (14 篇)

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

### 8. EventBridgeVLM: Always-On Events, On-Demand RGB for Efficient Video-Language Understanding

- **arXiv**: [2612.03156v1](https://arxiv.org/abs/2612.03156v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.03156v1)
- **作者**: Hongbo Lan, Junbo Li, Jiaying Du et al.
- **发表**: 2026-12-02  ·  **类别**: cs.CV, cs.AI
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Future personal agents will rely on battery-powered edge devices to capture visual input and on vision-language models (VLMs) to interpret these visual signals. Most methods for improving video-VLM efficiency reduce the visual tokens the VLM processes after RGB capture. However, the edge device still keeps capturing and encoding redundant frames that the VL…

### 9. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents

- **arXiv**: [2612.02821v1](https://arxiv.org/abs/2612.02821v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2612.02821v1)
- **作者**: Zijian Chen, Gonçalo Faria, Jingming Zhuo et al.
- **发表**: 2026-12-01  ·  **类别**: cs.CL, cs.LG
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Long-horizon reinforcement learning (RL) for Deep Research agents is challenging to scale. Repeated live web search API calls make long rollouts slow and costly, and synthesizing realistic tasks beyond entity-centric web questions remains difficult. Inspired by automatic environment construction for coding agents, we introduce DR-Anything, a framework that…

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
- **相关性评分**: 8  ·  **👀 watch**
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

## 🤏 软体机器人 / 柔性控制 (6 篇)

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
- **相关性评分**: 7  ·  **👀 watch**
- **摘要**: Cross-embodiment offline reinforcement learning offers a potential way to address the limited availability of robot interaction data. It aims to learn a shared policy from datasets collected across robots with different physical configurations. However, these differences can lead to conflicting updates during shared actor training. Existing Embodiment Group…

### 3. Ferrofluid Shape Control with Deep Reinforcement Learning

- **arXiv**: [2611.25232v1](https://arxiv.org/abs/2611.25232v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.25232v1)
- **作者**: Anthony Czubarow, Antonio Terpin, Raffaello D'Andrea
- **发表**: 2026-11-18  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Ferrofluids are liquids containing magnetic nanoparticles, enabling shape control through external magnetic fields. This deformability supports their use as soft robotic bodies that can navigate confined spaces and manipulate objects. Their nonlinear continuum dynamics, however, make reliable control challenging. Existing work shows how spatial magnetic fie…

### 4. Actuation and Control of Passive Tendon-Driven Soft Extensions Through Rigid Manipulator Motion

- **arXiv**: [2611.15386v1](https://arxiv.org/abs/2611.15386v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.15386v1)
- **作者**: Ignacio Cuiral-Zueco, Gonzalo López-Nicolás, Youcef Mezouar
- **发表**: 2026-11-11  ·  **类别**: cs.RO
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Industrial manipulators offer reach and precision but can damage nearby structures in confined spaces. Soft robots provide compliant contact but typically have limited reach. Rigid-soft systems combine their advantages, although they often require dedicated actuation and control hardware. We propose actuating a passive tendon-driven soft extension through m…

### 5. SunLightBots: Turning sunlight into self-sustained, high-power motion in soft robots

- **arXiv**: [2611.14729v1](https://arxiv.org/abs/2611.14729v1)  ·  **PDF**: [link](https://arxiv.org/pdf/2611.14729v1)
- **作者**: Yoo Jin Lee, Melanie Torres Crespo, Zhongxiao Deng et al.
- **发表**: 2026-11-10  ·  **类别**: cs.RO, cond-mat.soft, physics.app-ph
- **相关性评分**: 5  ·  **📌 info**
- **摘要**: Soft robots built from active materials can directly convert environmental stimuli into motion, offering a route to energy autonomy and embodied control. However, environmental energy is generally harvested at low power, whereas rapid, mechanically demanding actions require high mechanical output power. Reconciling this mismatch while sustaining self-regula…

### 6. Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots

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
2. [DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation](https://arxiv.org/abs/2612.03165v1) — score 20
3. [HUMANO: A Large-Scale Benchmark for Generalist Humanoid Loco-Manipulation](https://arxiv.org/abs/2611.41337v1) — score 20

> 筛选说明:本次 Top 3 已排除(已研读跳过 1 篇、综述跳过 1 篇)。

- 对 read_now 的论文,按 `docs/机器人研究协议.md §9` 模板生成研读报告
- 在 `docs/机器人_深度研读报告.md` 末尾追加新报告链接
- 关注 `analysis/repo_watchlist/` 中的新增高 Star 仓库
