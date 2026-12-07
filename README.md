# CUB Reinforcement Learning, Fall 2026

Unlike classical machine learning, in reinforcement learning, the algorithm does not receive a training dataset as input. Instead, learning occurs through the "trial and error" method: the agent must gather data independently through interaction with the environment and, based on the collected experience, learn to maximize the received feedback—reinforcement or reward. The course is aimed at studying recent algorithms that demonstrate state-of-the-art results in many discrete and continuous control tasks by combining classical theory with the deep learning paradigm.

**Instructor**: Dmitry Kropotov

**Teacher assistant**: Danila Biktimirov

**Timetable**: on Mondays at 17:15 in hybrid mode. The room will be mostly IRC Seminar Room I, but some classes will be in EH-4 (see table with lectures). The first class is planned on the 7th of September.

**Zoom for classes:** [link](https://us02web.zoom.us/j/83505315629?pwd=giBrkvEJEaEjGGS1IwSDXZA1bvYsDM.1)

**Telegram chat for questions and discussion**: [link](https://t.me/+b--IJpxWYBo1NzMy)

**Video recordings**: [link](https://www.youtube.com/playlist?list=PLbxfN4V32W3s)

**Assignments**: All assignments are given and checked in the corresponding Teams space. All assignments can be uploaded within one week after deadline with penalty 0.5 points per day.

## Course assessment

Assessment Component 1: written examination, Duration: 60 min, Weight: 50 %

Assessment Component 2: Practical assessments, Weight: 50 %

Completion: To pass this module, the examination of each module component must be passed with at least 45%.

## Exam

The written exam is planned for the 18th of December, 12:30 - 13:30, ICC Conference Room.

Test exam from the previous year: [exam](https://github.com/cub-reinforcement-learning/fall25/blob/main/Materials/exam_test.pdf), [reference_solution](https://github.com/cub-reinforcement-learning/fall25/blob/main/Materials/exam_test_answers.pdf)

## Lectures

| Date | Number | Room | Topic | Materials |
| :---: | :---: | --- | --- | --- |
| 07.09.26 | 01 | IRC Seminar I | Introduction to the course. Cross-entropy method (CEM).	| [Whiteboard](Materials/RL01.pdf)<br> [Video](https://youtu.be/MbywiOHvDqs)<br> [CEM for optimization](https://people.smp.uq.edu.au/DirkKroese/ps/CEopt.pdf)<br> [Tetris with CEM](https://www.researchgate.net/publication/6743957_Learning_Tetris_Using_the_Noisy_Cross-Entropy_Method)<br> [OpenAI ES](https://openai.com/blog/evolution-strategies/)<br> [Review of evolutionary strategies](https://lilianweng.github.io/lil-log/2019/09/05/evolution-strategies.html)<br> [WANN](https://arxiv.org/pdf/1906.04358.pdf) |
| 14.09.26 | 02 | IRC Seminar I | Bellman equations for value functions. Policy Iteration (PI) and Value Iteration (VI) |   [Whiteboard](Materials/RL02.pdf)<br> [Video](https://youtu.be/qLbvh5HMiI4)<br> Sutton, Barto, ch.3-4<br> [A (Long) Peek into Reinforcement Learning](https://lilianweng.github.io/lil-log/2018/02/19/a-long-peek-into-reinforcement-learning.html) |
| 21.09.26 | 03 | EH-4   | Model-free RL: Monte Carlo, SARSA, Q-learning, E-SARSA. TD(lambda) return estimates.  | [Video](https://youtu.be/7IYP7iNuwak)<br> [Slides](http://www.machinelearning.ru/wiki/images/3/34/TD_learning_2021.pdf)<br>Sutton, Barto, ch.5-6<br> [Visualization of TD-learning (distill)](https://distill.pub/2019/paths-perspective-on-value-learning/)  |
| 28.09.26 | 04 | IRC Seminar I | Deep Q Network (DQN), Rainbow DQN  | [Whiteboard](Materials/RL04.pdf)<br> [Video](https://youtu.be/3KRS3iwlMm0)<br> [Slides](http://www.machinelearning.ru/wiki/images/3/3c/Deep_Q_learning_2021.pdf)   |
| 05.10.26 | 05 | IRC Seminar I | Distributional RL: QR-DQN, IQN  | [Whiteboard](Materials/RL05.pdf)<br> [Video](https://youtu.be/qKTyEaYDtFI)   |
| 12.10.26 | 06 | IRC Seminar I | Policy Gradient methods: REINFORCE, A2C   | [Whiteboard](Materials/RL06.pdf)<br> [Video](https://youtu.be/vAaLZFQZp1k)   |
| 19.10.26 | 07 | IRC Seminar I | Trust Region Policy Optimization (TRPO)  | [Whiteboard](Materials/RL07.pdf)<br> [Video](https://youtu.be/IRpo2Oaf3Ls)   |
| 26.10.26 | 08 | EH-4   | Proximal Policy Optimization (PPO), Deep Deterministic Policy Gradient (DDPG)   | [Video](https://youtu.be/vpwrAfmyoFA)
| 02.11.26 | 09 | IRC Seminar I | Squashed Normal distribution for continuous control. Soft Actor Critic (SAC).  | [Whiteboard](Materials/RL09.pdf)<br> [Video](https://youtu.be/d4ZFckRdUkM)   |
| 09.11.26 | 10 | IRC Seminar I | Exploration in RL: Count-based (SimHash, Pseudo-Counts), ICM, RND, Go-Explore  | [Whiteboard](Materials/RL10.pdf)<br> [Video](https://youtu.be/UHYcMXhUZbw)   |
| 16.11.26 | 11 | IRC Seminar I | Model-based RL for discrete actions. AlphaZero, MuZero, EfficientZero.  | [Whiteboard](Materials/RL11.pdf)<br> [Video](https://youtu.be/Svgobw3ojUU)   |
| 23.11.26 | 12 | IRC Seminar I | Model-based RL for continuous control. PETS with CEM planning. LQR and iLQR. MBPO.  | [Whiteboard](Materials/RL12.pdf)<br> [Video](https://youtu.be/qiP_aDFwGeI)   |
| 30.11.26 | 13 | IRC Seminar I | Offline RL: Behaviour Cloning, TD3+BC, reBRAC, Implicit Q Learning, GC-IQL. Inversed RL: GAIL, IQ-Learn   | [Whiteboard](Materials/RL13.pdf)<br> [Video](https://youtu.be/yOa3o3qgjgg)   |
| 07.12.26 | 14 | IRC Seminar I | Exam questions' discussion  | [Whiteboard](Materials/RL14.pdf)<br> [Video](https://youtu.be/5f1lUDQlHWY)   |

## Materials
[R.Sutton, A.Barto. Reinforcement Learning: An Introduction, 2018](https://drive.google.com/file/d/1Z4W_-0IaMNpZnhnMkqcDVM_EA79GFJo-/view)

[Unofficial textbook in Russian](https://github.com/FortsAndMills/RL-Theory-book/blob/main/RL_Theory_Book.pdf)

[The Course Deep Reinforcement Learning (CS 285), UC Berkeley](https://www.youtube.com/playlist?list=PLkFD6_40KJIxJMR-j5A1mkxK26gh_qg37)
