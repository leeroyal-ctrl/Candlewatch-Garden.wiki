A **Markov Decision Process (MDP)** is a mathematical framework used to model **decision‑making in situations where outcomes are partly under the control of a decision‑maker and partly random**. It’s the backbone of reinforcement learning and many planning algorithms.

## 🧩 Core Components of an MDP

### **1. States \(S\)**  
All the possible situations the agent can be in.

### **2. Actions \(A\)**  
Choices the agent can make in each state.

### **3. Transition Function \(P(s' \mid s, a)\)**  
A probability distribution describing how likely the agent is to move to state \(s'\) when taking action \(a\) in state \(s\).  
This is where the “Markov” part comes in:  
> The next state depends **only** on the current state and action, not on the past.

### **4. Reward Function \(R(s, a)\)**  
The immediate payoff for taking action \(a\) in state \(s\).

### **5. Discount Factor \(\gamma\)**  
A number between 0 and 1 that determines how much the agent values future rewards.

---

## 🎯 What an MDP Represents  
An MDP formalizes the idea of an agent interacting with an environment over time, trying to choose actions that maximize long‑term reward.

If you imagine a robot navigating a maze, a self‑driving car choosing maneuvers, or an AI playing a game—those are all naturally modeled as MDPs.

---
 