# The Differentiated Affective Agent (DAA) 
Structured as an agent that learns through interaction with data over time. This paradigm is core to Reinforcement Learning, where an agent learns a policy by interacting with an environment to maximize a cumulative reward signal (Sutton & Barto, 2018). The DAA's learning process, which involves perceiving a state from an Expert Creative Trajectory and updating its internal model, is structurally analogous to an RL agent's state-action-reward loop.

# The Affective State Model (ASM)
A key innovation of the DAA is its internal state representation. Unlike the opaque hidden states of a traditional RNN, the DAA possesses an explicit and interpretable Affective State Model. The ASM is a low-dimensional tensor representing the agent's internal "disposition" along a set of predefined, semantically meaningful polar axes (e.g., Resonance/Dissonance, Confidence/Fear). This is the agent's "personality" or "artistic philosophy."
