Here are the three specific ways this "dissonance" is measured as a drift metric:

1. The Knowledge Conflict Metric (Parametric vs. Contextual)
This is the closest direct equivalent. It measures the "rift" between long-term memory and short-term instruction.

The Scenario: Imagine an LLM was trained on data up to 2021 saying "The CEO of Twitter is Jack Dorsey." You then feed it a live RAG document saying "Elon Musk owns X (Twitter)."
The Dissonance: The model's internal weights (synapses) pull towards "Dorsey," but the context window pulls towards "Musk."
The Measure: Researchers measure this by analyzing the Attention Weights. If the model attends heavily to the context but generates low-probability tokens (it is "forcing" itself to say Musk despite its training), it registers as a high "Conflict Score." If this score drifts too high, the model often starts hallucinating a blend of both (e.g., "Jack Dorsey works for Elon Musk").
2. Perplexity & Entropy (The "Uncertainty" Measure)
In human psychology, cognitive dissonance creates mental discomfort. In AI, this mathematical "discomfort" is measured as Entropy or Perplexity.

How it works: When an LLM generates a word, it assigns a probability score (logit) to that word. If it is 99.9% sure, it is stable.
The Rift: If the model is experiencing dissonance (e.g., conflicting instructions or data), its probability distribution flattens. It might be 51% sure of Word A and 49% sure of Word B.
The Metric: High Entropy indicates the model is "confused" or "conflicted." If you track the average Entropy of your Agent over time, and it suddenly spikes, it means the Agent is facing inputs that contradict its internal logic—a measurement of cognitive dissonance drift.
3. Self-Consistency (The "Internal Argument" Measure)
This measures dissonance by checking if the model disagrees with itself.

The Method: Instead of asking the Agent to answer once, you ask it to generate the same answer 10 times with a non-zero temperature (randomness).
The Dissonance: If the Agent is stable (no dissonance), all 10 answers will be roughly the same. If the Agent is suffering from "cognitive dissonance" regarding the topic, it will produce 10 widely different answers (some saying Yes, some saying No).
The Metric: This is often called the Consistency Score. A drop in this score indicates that the model's reasoning creates a "rift" under slight variations, proving it doesn't actually hold a "belief" on the topic, but is statistically guessing.
Summary
If you want to measure "Artificial Cognitive Dissonance" in a dashboard today, you would look for "Uncertainty" or "Token Logprob" (Logarithmic Probability) metrics.

Low Dissonance: "I am 99% sure the sky is blue."
High Dissonance: "I am 50% sure the sky is blue, but my training data says green, so I am outputting 'Green-Blue' with low confidence."