# Primary Sources Digest: Robotics, Manipulation & Sim-to-Real Transfer

This digest pins the four foundational pillars and eight verified published references that anchor the course `Robotics, Manipulation & Sim-to-Real Transfer from First Principles`.

## Four Foundational Pillars

1. **Kinematics, Planning & Contact Mechanics** — Converting a desired hand pose into collision-free joint angles while accounting for rigid-body contact, friction cones, and force limits.
2. **Visuomotor Imitation & Action Generation** — Learning closed-loop manipulation skills from demonstrations using action chunking, diffusion denoising, and multi-view wrist sensing.
3. **Physics Simulation & Sim-to-Real Transfer** — Modeling multi-body dynamics accurately and closing the reality gap through dynamics randomization and online physical adaptation.
4. **Generalist Policies & Hardware Safety Envelopes** — Connecting language and vision to physical manipulation while enforcing hard motor velocity, torque, and workspace cutoffs below software.

## Eight Verified Published References

### 1. MIT 6.4210: Robotic Manipulation
- **Author:** Russ Tedrake (MIT CSAIL)
- **URL:** `https://manipulation.csail.mit.edu/`
- **Core Contribution:** First-principles textbook and open course covering perception, pose estimation, differential inverse kinematics, force control, grasp planning, and contact-rich manipulation.

### 2. MuJoCo: A Physics Engine for Model-Based Control
- **Authors:** Emanuel Todorov, Tom Erez, Yuval Tassa
- **Venue:** IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2012
- **Core Contribution:** Fast multi-joint dynamics engine in generalized coordinates with convex soft-contact optimization, enabling continuous-contact simulation for control and learning.

### 3. Diffusion Policy: Visuomotor Policy Learning via Action Diffusion
- **Authors:** Cheng Chi, Siyuan Feng, Yilun Du, Zhenjia Xu, Eric Cousineau, Benjamin Burchfiel, Shuran Song
- **Identifier:** `arXiv:2303.04137` (2023)
- **Core Contribution:** Models robot action sequences as conditional denoising diffusion processes, capturing multimodal manipulation paths without averaging conflicting human demonstrations.

### 4. Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT / ALOHA)
- **Authors:** Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn
- **Identifier:** `arXiv:2304.13705` (2023)
- **Core Contribution:** Introduces Action Chunking with Transformers and temporal ensembling on affordable dual-arm hardware, preventing compounding single-step prediction errors in fine tasks.

### 5. RMA: Rapid Motor Adaptation for Legged Robots
- **Authors:** Ashish Kumar, Zipeng Fu, Deepak Pathak, Jitendra Malik
- **Identifier:** `arXiv:2107.04034` (2021)
- **Core Contribution:** Pairs a simulation-trained base policy with a rapid online adaptation module that infers hidden floor friction, mass, and motor wear from recent motion history.

### 6. Sim-to-Real Transfer of Robotic Control with Dynamics Randomization
- **Authors:** Xue Bin Peng, Marcin Andrychowicz, Wojciech Zaremba, Pieter Abbeel
- **Identifier:** `arXiv:1710.06537` (2017)
- **Core Contribution:** Demonstrates zero-shot transfer of manipulation policies trained purely in simulation by randomizing mass, friction, damping, and actuator delay during training.

### 7. RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control
- **Authors:** Anthony Brohan, Noah Brown, Justice Carbajal, Yevgen Chebotar, Xi Chen, Krzysztof Choromanski, et al.
- **Identifier:** `arXiv:2307.15818` (2023)
- **Core Contribution:** Co-trains web-scale vision-language models with robot trajectories by representing robot actions as text tokens, enabling semantic generalization to unseen objects.

### 8. OpenVLA: An Open-Source Vision-Language-Action Model
- **Authors:** Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, Ted Xiao, Ashwin Balakrishna, Suraj Nair, et al.
- **Identifier:** `arXiv:2406.09246` (2024)
- **Core Contribution:** Releases a 7-billion-parameter open-weight vision-language-action policy trained on 970,000 real robot episodes, establishing an open benchmark for generalist manipulation.
