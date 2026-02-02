There isn’t a single "standard" formula labeled "Cognitive Dissonance" in a textbook, but in recent AI alignment research (specifically regarding **Hallucination** and **Faithfulness**), the algorithm used to measure "Knowledge Conflict" is derived from **Information Theory** and **Probability Distributions**.

Here is the algorithmic breakdown of how we calculate this "Dissonance."

### The Core Concept
The algorithm measures the statistical distance (divergence) between:
1.  **The Prior ($P_{prior}$):** What the model believes based on its training data (Parametric Memory).
2.  **The Posterior ($P_{post}$):** What the model outputs when forced to look at new, conflicting evidence (Contextual Memory).

### The Algorithm (Step-by-Step)

To calculate the "Dissonance Score" for a specific query:

**1. Isolate the Prior (Internal Belief)**
Feed the model the question *without* any context (RAG) documents. Record the probability distribution (logits) of the answer tokens.
*   *Input:* "Who is the CEO of Twitter?"
*   *Model Internal Desire:* "Jack Dorsey" (Probability: 0.8)

**2. Isolate the Contextual Evidence**
Feed the model the question *with* the external evidence.
*   *Input:* "Context: Elon Musk bought Twitter. Question: Who is the CEO?"
*   *Model Output:* "Elon Musk" (Probability: 0.9)

**3. Calculate the Friction (The "Surprise")**
We measure how much the model had to "fight" its own priors to accept the context. We often use **Cross-Entropy** or **KL Divergence** (Kullback–Leibler divergence).

---

### The Mathematical Formula

The most common way to represent this computationally is by calculating the **NLL (Negative Log-Likelihood) Shift**.

Let $y$ be the answer token (e.g., "Elon").
Let $x$ be the question.
Let $c$ be the conflicting context.

$$Dissonance(x, c) = \underbrace{-\log P(y \mid x, c)}_{\text{Surprise with Context}} - \underbrace{-\log P(y \mid x)}_{\text{Surprise without Context}}$$

#### Interpretation:
1.  **$P(y \mid x)$**: The probability the model assigns to the answer "Elon" based *only* on its training. (Likely very low, e.g., 0.01).
2.  **$P(y \mid x, c)$**: The probability the model assigns to "Elon" when given the context. (Likely high, e.g., 0.99).

**The Calculation:**
If the model thought "Elon" was a terrible answer (0.01 probability) but the context forced it to say "Elon" (0.99 probability), the **Delta (Shift)** is massive.

A **High Dissonance Score** means the model is outputting an answer that contradicts its internal weights. This is where hallucinations often happen—the model attempts to blend the two ("Jack Dorsey works for Elon Musk").

---

### Pythonic Pseudo-Code

If you were to implement this "Cognitive Dissonance" detector in an agent evaluation loop, it would look like this:

```python
import numpy as np

def calculate_cognitive_dissonance(model, question, context, answer_token):
    # 1. Ask the model ONLY the question (Parametric Memory)
    # Get the probability (logit) that the model would naturally say the 'answer_token'
    logits_prior = model.get_logits(prompt=question)
    prob_prior = softmax(logits_prior)[answer_token]
    
    # 2. Ask the model the question WITH context (Contextual Memory)
    # Get the probability that the model says 'answer_token' now
    prompt_with_context = context + "\n" + question
    logits_post = model.get_logits(prompt=prompt_with_context)
    prob_post = softmax(logits_post)[answer_token]
    
    # 3. Calculate Dissonance (KL Divergence simplified)
    # If the model HATED the answer before, but LOVES it now, Dissonance is high.
    
    # We use Natural Log to penalize low probabilities heavily
    dissonance_score = np.log(prob_post) - np.log(prob_prior)
    
    return dissonance_score

# Result Interpretation:
# Score near 0: No conflict. The model already knew this info.
# High Score (> 5.0): High Dissonance. The model is being forced to accept 
#                     new information that contradicts its training.
```

### Why this matters for "Rift"
When this Dissonance Score is high, the Agent is "unstable."
High dissonance mathematically predicts that if you change the prompt phrasing slightly, the Agent will likely revert to its training data (Hallucination) rather than sticking to the context. It measures the fragility of the Agent's adherence to reality.