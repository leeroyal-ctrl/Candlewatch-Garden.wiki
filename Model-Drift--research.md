
# [Signs of Introspection in Large Language Models]{https://www.anthropic.com/research/introspection)
10/28/2025:  Anthropic Researh BLog: https://transformer-circuits.pub/2025/introspection/index.html

The abilities we observe are highly unreliable; failures of introspection remain the norm.
Our experiments do not seek to pin down a specific mechanistic explanation for how introspection occurs. While we do rule out several non-introspective strategies that models might use to “shortcut” our experiments, the mechanisms underlying our results could still be rather shallow and narrowly specialized (we speculate on these possible mechanisms in the [Discussion](https://transformer-circuits.pub/2025/introspection/index.html#mechanisms)).

 versions of Claude up to 4.1
### Injected Thoughts"
* we explained to the model the possibility that “thoughts” may be artificially injected into its activations
* We found that models can sometimes accurately identify injection trials, and go on to correctly name the injected concept

### [Distinguishing “thoughts” from text](https://transformer-circuits.pub/2025/introspection/index.html#distinguish)
* we tested whether models can distinguish between injected “thoughts” and their actual text inputs
*  We found that models maintain the ability to transcribe input text even as they are simultaneously capable of reporting “thoughts” injected  

### [Detecting unintended outputs](https://transformer-circuits.pub/2025/introspection/index.html#prefill)
*  we tested whether models employ introspection to detect artificially prefilled outputs. 
* the model refers to its activations prior to its previous response in order to determine whether it was responsible for producing that response

### [Intentional control of internal states](https://transformer-circuits.pub/2025/introspection/index.html#control)
* We asked a model to write a particular sentence, and instructed it to “think about” (or “don’t think about”) an unrelated word while writing the sentence
* We found that models do represent the “thinking word” internally (in certain layers) when instructed to do so
* they represent the word less strongly (though still above baseline levels) when instructed not to think about it
* we also explored prompts in which the model is incentivized to think about the word

## Conclusions:
* The most capable models we tested, Claude Opus 4 and 4.1, exhibit the greatest degree of introspective awareness, suggesting that introspection is aided by overall improvements in model intelligence.
* Post-training strategies can strongly influence performance on introspective tasks. In particular, some older Claude production models are reluctant to participate in introspective exercises, and variants of these models that have been trained to avoid refusals perform better. These results suggest that underlying introspective capabilities can be elicited more or less effectively by different post-training strategies.
* In Claude Opus 4 and 4.1, we noticed that two of the introspective behaviors we assessed are most sensitive to perturbations in the same layer, about two-thirds of the way through the model, suggesting common underlying mechanisms. However, one of the behaviors (prefill detection) is most sensitive to a different, earlier layer, indicating that different forms of introspection likely invoke mechanistically different processes.

