# Q-Learning-GridWorld 🤖
## 🌟 Project Overview
This project uses **Reinforcement Learning** to teach an AI agent to navigate a grid.

### Key Features:
* **Algorithm**: Q-Learning
* **Visuals**: Live Matplotlib Dashboard
* **Hazards**: Lava Pits (-100 reward)

The agent updates its brain using the Bellman Equation:
$$Q(s, a) \leftarrow Q(s, a) + \alpha [R + \gamma \max_{a'} Q(s', a') - Q(s, a)]$$
