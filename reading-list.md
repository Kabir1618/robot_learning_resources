# Robot Learning Reading List

| | |
|---|---|
| Main source | Methods and references from [Robot Learning: A Tutorial](https://arxiv.org/abs/2510.12403) (Capuano et al., 2025), plus a few later additions |
| Links | arXiv IDs checked against the arXiv API on 29 Dec 2026 |
| Years | Where given, as the tutorial's reference list gives them, which is often the latest arXiv revision rather than first release (e.g. SERL: first posted Jan 2024, listed 2025) |

## Foundations: Principles of Robot Autonomy

A free online textbook from Stanford (Gammelli, Lorenzetti, Luo, Zardini, Pavone) covering classical robotics: dynamics and control, motion planning, perception, localisation and SLAM, and decision making.

- [The book](https://porabook.com/book/)
- [Lecture videos](https://porabook.com/lectures/) (Stanford AA174A/AA274A, and AA203 on optimal and learning-based control)
- [Exercises](https://porabook.com/exercises/) (Jupyter notebooks, code at [StanfordASL/pora-exercises](https://github.com/StanfordASL/pora-exercises))

The book assumes calculus, linear algebra, probability and some physics. The maths page in this repo covers the basics of the maths.

## Suggested order

1. ★ [ACT: Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705) (Zhao et al., 2023). A strong first policy to train on a low-cost arm with LeRobot.
2. ★ [Understanding Diffusion Models: A Unified Perspective](https://arxiv.org/abs/2208.11970) (Luo, 2022). The clearest walk-through of the maths behind generative models.
3. ★ [Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137) (Chi et al., 2024).
4. ★ [Much Ado About Noising: Dispelling the Myths of Generative Robotic Control](https://arxiv.org/abs/2512.01809) (Pan et al., 2025). Finds that diffusion and flow policies win because of iterative computation and suitable randomness, not because they model several possible actions, and that a two-step regression policy matches them.
5. ★ [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) (Lipman et al., 2023), then [π₀: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164) (Black et al., 2024).
6. ★ [SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics](https://arxiv.org/abs/2506.01844) (Shukor et al., 2025). A small open model that runs on modest hardware.
7. ★ [HIL-SERL: Precise and Dexterous Robotic Manipulation via Human-in-the-Loop RL](https://arxiv.org/abs/2410.21845) (Luo et al., 2024). Real-world RL that the tutorial reports learning tasks in 1–2 hours.
8. [Physical Intelligence blog: π1](https://www.pi.website/blog/pi1).

## Algorithm in the tutorial

The tutorial has one numbered algorithm: **Algorithm 1, asynchronous inference control loop** (§4.4). The robot keeps executing actions from a queue while the next chunk is predicted, possibly on a remote server.

## §2 Classical robotics

| Method | Paper |
|---|---|
| Forward and inverse kinematics, differential IK, PID, LQR, MPC | [Modern Robotics: Mechanics, Planning, and Control](https://hades.mech.northwestern.edu/index.php/Modern_Robotics) (Lynch & Park, 2017) |
| Explicit vs implicit (learned) models | [The State of Robot Motion Generation](https://arxiv.org/abs/2410.12172) (Bekris et al., 2024) |

## §3 Reinforcement learning

| Method | Paper |
|---|---|
| MDPs, TD-learning, Q-learning | [Reinforcement Learning: An Introduction](http://incompleteideas.net/book/the-book-2nd.html) (Sutton & Barto, 2nd ed.) |
| DQN | [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) (Mnih et al., 2013) |
| DPG | [Deterministic Policy Gradient Algorithms](https://proceedings.mlr.press/v32/silver14.html) (Silver et al., 2014) |
| DDPG | [Continuous Control with Deep Reinforcement Learning](https://arxiv.org/abs/1509.02971) (Lillicrap et al.) |
| TRPO | [Trust Region Policy Optimization](https://arxiv.org/abs/1502.05477) (Schulman et al.) |
| PPO | [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347) (Schulman et al., 2017) |
| SAC | [Soft Actor-Critic](https://arxiv.org/abs/1801.01290) (Haarnoja et al., 2018) |
| TD-MPC | [Temporal Difference Learning for Model Predictive Control](https://arxiv.org/abs/2203.04955) (Hansen et al., 2022) |
| Domain randomisation | [Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World](https://arxiv.org/abs/1703.06907) (Tobin et al., 2017) |
| AutoDR | [Solving Rubik's Cube with a Robot Hand](https://arxiv.org/abs/1910.07113) (Akkaya et al., 2019) |
| DORAEMON | [Domain Randomization via Entropy Maximization](https://arxiv.org/abs/2311.01885) (Tiboni et al., 2024) |
| RLPD | [Efficient Online Reinforcement Learning with Offline Data](https://arxiv.org/abs/2302.02948) (Ball et al., 2023) |
| SERL | [SERL: A Software Suite for Sample-Efficient Robotic RL](https://arxiv.org/abs/2401.16013) (Luo et al., 2025) |
| HIL-SERL | See Suggested order, item 7 |

## §4 Generative models and imitation learning

| Method | Paper |
|---|---|
| VAE | [Auto-Encoding Variational Bayes](https://arxiv.org/abs/1312.6114) (Kingma & Welling, 2013) |
| Conditional VAE (used by ACT) | [Learning Structured Output Representation using Deep Conditional Generative Models](https://papers.nips.cc/paper/2015/hash/8d55a249e6baa5c06772297520da2051-Abstract.html) (Sohn et al., 2015) |
| DDPM | [Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2006.11239) (Ho et al., 2020) |
| DDIM | [Denoising Diffusion Implicit Models](https://arxiv.org/abs/2010.02502) (Song et al.) |
| ACT, Diffusion Policy, flow matching | See Suggested order, items 1, 3 and 5 |
| VQ-BeT | [Behavior Generation with Latent Actions](https://arxiv.org/abs/2403.03181) (Lee et al., 2024) |
| Implicit BC | [Implicit Behavioral Cloning](https://arxiv.org/abs/2109.00137) (Florence et al., 2022) |
| Diffuser | [Planning with Diffusion for Flexible Behavior Synthesis](https://arxiv.org/abs/2205.09991) (Janner et al., 2022) |

## §5 Generalist policies (VLAs) and datasets

| Method | Paper |
|---|---|
| Gato | [A Generalist Agent](https://arxiv.org/abs/2205.06175) (Reed et al., 2022) |
| PaLM-E | [PaLM-E: An Embodied Multimodal Language Model](https://arxiv.org/abs/2303.03378) (Driess et al., 2023) |
| BC-Z | [BC-Z: Zero-Shot Task Generalization with Robotic Imitation Learning](https://arxiv.org/abs/2202.02005) (Jang et al., 2022) |
| RT-1 | [RT-1: Robotics Transformer for Real-World Control at Scale](https://arxiv.org/abs/2212.06817) (Brohan et al.) |
| RT-2 | [RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control](https://arxiv.org/abs/2307.15818) (Brohan et al., 2023) |
| OpenVLA | [OpenVLA: An Open-Source Vision-Language-Action Model](https://arxiv.org/abs/2406.09246) (Kim et al., 2024) |
| π₀, SmolVLA | See Suggested order, items 5 and 6 |
| Open X-Embodiment dataset | [Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://arxiv.org/abs/2310.08864) |
| DROID dataset | [DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset](https://arxiv.org/abs/2403.12945) (Khazatsky et al.) |
