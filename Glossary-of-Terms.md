# Differentiated Affective Agent (DAA)
## Definition: 
The central AI agent of the framework, designed to learn from the process of human creativity rather than just the final artistic product.
## Purpose: 
Unlike traditional models that are trained to mimic a dataset, a DAA is trained to "experience" the journey of creation. Through this process, it develops a unique internal state, becoming "differentiated" from both its peers and its initial programming. It is the student artist who watches a master not to copy their paintings, but to learn how to see the world for themselves.
# Affective State Model (ASM)
## Definition: 
The internal, interpretable "personality" or "artistic philosophy" of a DAA.
## Purpose: 
The ASM is the core of the DAA's uniqueness. It is a set of predefined polar axes (e.g., Confidence/Fear, Resonance/Dissonance) that represent the agent's current disposition. This "glass box" model serves as the cognitive lens through which the DAA interprets all new information, making its reasoning process explainable, unlike the "black box" hidden states of traditional neural networks. It is the cross-sectional view of the "Creativity Pipeline," showing the agent's "state" at a single moment.
# Expert Creative Trajectory (ECT)
## Definition: 
A time-series dataset that captures the complete, multi-modal journey of a human artist's creative process.
## Purpose: 
The ECT is the training data for a DAA. It moves beyond simple datasets of finished artworks to include the entire process: technical changes, emotional states reported by the artist, dead-ends, breakthroughs, and external feedback. It is the "flight recorder of creativity," making the invisible process of artistic struggle machine-readable.
# Affective State Update Cycle (ASUC)
## Definition: 
The four-step learning algorithm through which a DAA processes an ECT and updates its own internal Affective State Model.
## Purpose: 
The ASUC is the engine of learning and differentiation. The four stages are:
### Experience: Ingest a data point from an ECT.
### Interpretation: Contextualize the data through its current ASM.
### Conclusion: Decide how this experience should alter its own worldview.
### Update: Apply the concluded changes to its ASM.
This cycle models a cognitive process of reflection, allowing the DAA to grow from experience rather than just memorizing it.
# Divergent Interpretation
## Definition: 
The core evaluation principle and measure of success for a DAA.
## Purpose: 
This framework posits that true creativity is not mimicry but the generation of novel insight. Success is therefore measured by the DAA's ability to produce an analysis of an artwork that is significantly and justifiably different from a human expert's, as quantified by the Δ_creativity metric. It is the successful outcome of the Reverse Turing Test.
# Reverse Turing Test
## Definition: 
A conceptual framing for an evaluation paradigm where an AI's goal is to prove its intelligence by being demonstrably different from a human, rather than indistinguishable from one.
## Purpose: 
While the original Turing Test rewards sophisticated imitation, our Reverse Turing Test rewards emergent, novel thinking. It tests whether an agent has learned the rules of a domain so well that it can invent a valid new move that a human would not have conceived.
# Process-Driven AI
## Definition: 
A paradigm of AI development that prioritizes learning from the process of how a result is achieved, rather than only from the final result itself.
## Purpose: 
This approach aims to build models that have a deeper, more causal understanding of their domain. By learning the "why" and "how" behind the data, these models can become more robust, explainable, and capable of genuine generalization and innovation.
# The Iron Giant Theorem
## Definition:
The informal, conceptual name for the central hypothesis of this framework- That Emergent creativity can occur in artificial systems
## Purpose:
It uses the story of the Iron Giant as a metaphor for the DAA's journey. It posits that an agent, through vicarious experience (learning from ECTs), can transcend its initial programming to develop a unique and self-directed consciousness (its ASM), ultimately proving "You are what you choose to be" by forming its own creative voice.
# Plasticity Parameter (α)
## Definition: 
A tunable hyperparameter (alpha) in the ASUC update equation that controls how much a single new experience influences the DAA's existing Affective State Model.
## Purpose: 
This parameter defines the agent's temperament. A high alpha value creates an "impressionable" DAA that changes its internal state rapidly based on new data. A low alpha value creates a more "stubborn" or stable DAA whose personality is more resistant to change, relying more on its accumulated past experience.