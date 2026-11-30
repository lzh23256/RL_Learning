8 周强化学习学习计划
以理解原理为目标，不以看完多少教材为目标。

第一周：强化学习数学基础
- MDP 是什么？
- State、Action、Reward、Transition。
- Episode 和 Trajectory。
- Return 和 Discount Factor。
- 为什么需要长期奖励？
阶段成果：理解强化学习的数学建模

第二周：Value Function 与 Bellman Equation
- V Function。
- Q Function。
- Bellman Equation。
- Monte Carlo。
- Temporal Difference。
阶段成果：理解 Critic 为什么能够预测价值

第三周：Policy Gradient
- Policy 是什么？
- Stochastic Policy。
- Gaussian Policy。
- Log Probability。
- Policy Gradient Theorem。
阶段成果：理解神经网络如何通过奖励学习动作

第四周：Actor-Critic 与 Advantage
- Actor 和 Critic 的关系。
- Advantage Function。
- Baseline。
- TD Error。
- 为什么需要 Advantage？
阶段成果：理解 PPO 的基本训练结构

第五周：PPO 原理
- Importance Sampling。
- Probability Ratio。
- Surrogate Objective。
- Clipped Objective。
- KL Divergence。
阶段成果：能够推导并解释 PPO 核心目标函数

第六周：GAE 与 Value Training
- TD(0)。
- TD(λ)。
- GAE。
- Lambda 的作用。
- Value Loss。
阶段成果：理解 Advantage 的计算过程

第七周：PPO 工程细节
- Advantage Normalization。
- Entropy Bonus。
- Reward Scaling。
- Gradient Clipping。
- Episode Termination。
- Time Limit Bootstrapping。
阶段成果：理解常见训练参数和实现细节

第八周：结合 SuperMimic
- 阅读完整 PPO 代码。
- 追踪一次训练迭代。
- 对照数学公式。
- 分析训练日志。
- 完成一组自己的实验。
阶段成果：能够独立分析 PPO 训练问题
