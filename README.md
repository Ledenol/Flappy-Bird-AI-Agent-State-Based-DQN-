# Flappy-Bird-AI-Agent-State-Based-DQN-
#  Flappy Bird AI Agent (Deep Q-Network)

##  Overview

This project implements a Reinforcement Learning agent to play Flappy Bird using a **Deep Q-Network (DQN)**. The goal of the agent is to learn an optimal policy that maximizes survival and successfully navigates through pipes.

Unlike standard implementations, this project focuses on **reward shaping and behavioral analysis**, studying how different reward functions influence learning dynamics and performance.

---

##  Key Features

* Deep Q-Network (DQN) implementation using PyTorch
* State-based environment representation
* Exploration vs exploitation tuning (epsilon-greedy strategy)
* Reward shaping experiments and analysis
* Performance comparison across different reward strategies

---

##  Reward Shaping Strategy

Multiple reward functions were tested to analyze their effect on learning:

* **Survival-based reward**
* **Pipe-passing reward**
* **Penalty for death**
* **Combined reward (survival + pipe + death penalty)**

###  Result

The combined reward strategy improved performance demonstrating that:

* Reward design significantly impacts learning efficiency
* Poor reward functions can lead to unstable or suboptimal policies

---

##  Methodology

1. Modeled the environment using a **state-action-reward framework**
2. Implemented a Deep Q-Network to approximate Q-values
3. Used **experience replay** for stable training
4. Applied **epsilon-greedy policy** for exploration
5. Trained the agent over multiple episodes and tracked performance metrics

---

##  Insights

* Reward shaping had a greater impact than minor model changes
* Agents trained with incomplete reward signals learned slower or unstable policies
* Proper reward design led to faster convergence and better gameplay performance

---

##  Tech Stack

* Python
* PyTorch
* NumPy

---

##  Project Structure

```
├── model.py          # DQN architecture
├── train.py          # Training loop
├── agent.py          # Agent logic (policy, memory)
├── environment.py    # Game environment
```

---

##  How to Run

```bash
pip install -r requirements.txt
python train.py
```

---

##  Future Improvements

* Pixel-based agent using CNNs
* Double DQN / Dueling DQN
* Better reward normalization techniques
* Hyperparameter tuning and automated experiments

---

##  Conclusion

This project highlights the importance of **reward design in reinforcement learning**, showing that performance improvements can be achieved not just through model complexity, but through better problem formulation and experimentation.

