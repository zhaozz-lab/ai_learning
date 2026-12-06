# Robot

机器人方向的学习资源与课程整理，聚焦 MIT Russ Tedrake 的两门经典机器人课程。

## 课程

### MIT 6.4210/6.4212 · Robotic Manipulation

- **开设**：MIT EECS / CSAIL，主讲 Russ Tedrake
- **官网**：https://manipulation.csail.mit.edu/
- **教材**：开放教材 *Robotic Manipulation: Perception, Planning, and Control*，全书配套 MIT **Drake** 工具箱（Python）
- **主题**：非结构化环境中的机器人操作 ——
  - **感知**：深度学习与基于 3D 几何的方法、状态估计
  - **规划**：运动学与微分逆运动学、轨迹优化、基于采样的运动规划（RRT 等）、任务与运动规划、不确定性下的规划
  - **动力学与控制**：基于模型与基于学习的方法、抓取与接触、MPC
  - **学习**：行为克隆 / 模仿学习、强化学习（策略梯度、PPO）、视觉运动策略
- **形式**：Problem Sets 从零搭建一套操作软件栈（在 Drake 中控制仿真机器人），加期末项目

### MIT 6.8210 · Underactuated Robotics

- **开设**：MIT EECS，主讲 Russ Tedrake（原课程号 6.832，春季开课）
- **官网**：https://underactuated.mit.edu/
- **教材**：开放教材 *Underactuated Robotics: Algorithms for Walking, Running, Swimming, Flying, and Manipulation*
- **主题**：欠驱动机器人的非线性动力学与控制计算方法 ——
  - 动态规划、LQR、Lyapunov 分析、轨迹优化、MPC、运动规划
  - 应用涵盖足式 / 双足运动、柔性操作、水下机器人与飞行器
- **形式**：每周作业（手写数学推导 + Drake/Python 编程），无需机器人背景，先修要求为线性代数与微分方程
