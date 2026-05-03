# Week 8 Reinforcement Learning Project  
## Algorithm Comparison: Q-Learning vs DQN vs PPO

### Overview
This project implements and compares three reinforcement learning algorithms on the CartPole-v1 environment:

- Tabular Q-Learning (discretized state space)
- Deep Q-Network (DQN)
- Proximal Policy Optimization (PPO)

The goal is to analyze differences in learning performance, stability, and convergence behavior across classical and modern RL methods.

---

### Environment
- Gymnasium: CartPole-v1  
- State space: Continuous (4 dimensions)  
- Action space: Discrete (2 actions)

---

### Algorithms Implemented

#### 1. Q-Learning
- Tabular method with discretized state space
- Uses ε-greedy exploration
- Suffers from lack of generalization

#### 2. DQN
- Neural network approximation of Q-values
- Uses:
  - Experience replay buffer
  - Target network
- Improves stability over tabular methods

#### 3. PPO
- Policy gradient method
- Uses clipped objective function
- Provides stable and efficient learning

---

### Experimental Setup
- Environment: CartPole-v1
- Number of seeds: 3 (0, 42, 100)
- Q-Learning: 800 episodes
- DQN/PPO: 50,000 timesteps
- Evaluation metric: Episode reward
- Results averaged across seeds
- Error bands computed using standard error

---

### Results
- Learning curves are plotted with error bands
- Final performance compared using average reward over last 50 episodes

Expected observations:
- Q-Learning performs worst due to discretization limitations
- DQN improves performance via function approximation
- PPO achieves highest and most stable performance

---

### How to Run

1. Install dependencies:

pip install -r requirements.txt


2. Run the script:

python week8_optionA.py
or
run all the cells


3. Output:
- Learning curve plot
- Final performance comparison chart

---

### File Structure

.
├── week8_optionA.py
├── README.md
├── requirements.txt


---

### Notes
- Results may vary slightly due to stochasticity
- Ensure correct Python environment is used
- Kernel restart may be required after installing dependencies