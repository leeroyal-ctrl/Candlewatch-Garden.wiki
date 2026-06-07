


We First looked at [7 Principles for evaluating AI legislation ](https://eugeneroyal.substack.com/p/7-principles-for-evaluating-ai-legislation) to propose balanced Oversight. The First Principle was establishing clear Human accountability in every AI Loop. There are (at least) 4 Roles in the AI life cycle: Developers, Deployers, Operators, and maintainer/Modifiers. So here is more detail about those roles.

1. **Developers:** People the build and Train LLM Models

*Responsibility Domain: Owner, licenser, scheduled maintenance designer, sales and service to Deployer

* Anyone who creates models used in Deployed Agents 
* Before Tools or any capacity for action outside a Sandbox
* Conducts Pretraining/foundation model training.

Examples

1. a SLM / small language model: Compact models optimized for speed, cost, and narrow tasks; they can be effective on focused workloads even when they are much smaller.
2. LLM / general-purpose language model: Broad-purpose models that handle nuanced language, reasoning, and generation across many tasks. Model size classes are approximate groupings, often in the billions of parameters.
3.Frontier model: The most capable class, typically very large models with stronger reasoning, broader multimodal ability, with No access across the Public Access Line.
4.On-device / edge model: A deployment-oriented category for models small enough to run locally on consumer hardware or in-browser, often after quantization or other shrinking techniques.  

2.** Deployers** People who design AI systems for Deployment with tools across the public access line and build deployed AI systems which use capacity enhancing tools like the following:
*Responsibility Domain: product safety Specs, registration, sales marketing customer service, possibly training

* Anyone who creates models used in Deployed Agents
* Conducts Fine-tuning /Supervised Fine Tuning (SFT) 
* Provisions a Deployed system for activities beyond the Public Access Line: A Risk assessment boundary that separates an AI system’s internal, closed-environment capabilities from its external, publicly accessible capabilities. AI Capabilities are engage with the outside world beyond a controlled, closed network, and/or send data, commands, products, or outputs to external systems, services, or people.

3. **Operator **means a person who uses a covered deployed system to create any product, content, or Generation Event.
*Responsibility Domain: Buyer of a deployed Product, Customer, user. Packaging, loading, serving, monitoring (May be done or assisted by agreement by Developer or Deployer, or maintainer but is in the responsibility domain of the Operator.

* Operates a Deployed System for Inference
*Responsibility Domain: If Deployed system is designed to and is operating Safely, then Operator is accountable for any generation event that produces a product that violates Prohibited Operational Category or a crime. (e.g. uses AI to enhance fraud, created election interference, etc.)

4. Maintainer/Modifier is a person who maintains or makes adjustments or modifications to a Developed LLM or Deployed AI system.
*Responsibility Domain: Think plant maintenance, conducted first level maintenance functions. Responsible to keep Deployed AI system in Spec. Initiates reclassification of Deployed AI system if it begins to operated outside Spec.


* Anyone who creates models used in Deployed Agents
* Instruction tuning when tuning to follow instructions better.
* Post-training (after pretraining)



**4 Roles to Keep Humans Accountable for All AI Workflows**

AI isn’t replacing human accountability — it’s shifting it. To make sure humans stay accountable for every AI workflow, we need to clearly define who does what.

Here are the 4 roles:

***

**1. Developer** (Like NVIDIA)  
Builds the base AI model — the “CPU” of AI.  
- Does pretraining/foundation model training  
- Creates SLM, LLM, frontier, or edge models  
- Responsible for base model safety and performance  
- **Liability**: Base model defects, unsafe behavior, inadequate disclosure

**2. Deployer** (Like Dell)  
Builds the deployed AI system — the “computer” that interacts with the real world.  
- Does fine-tuning, instruction tuning, SFT  
- Adds tools across the Public Access Line (email, payments, data access, device control)  
- Decides what the AI can do outside a closed network  
- **Liability**: System design, external tools, risk assessment, safeguards

**3. User** (The Customer)  
Uses the deployed system to create products, content, or outputs.  
- Operates the system for inference  
- Provides prompts, inputs, parameters  
- Creates products, content, decisions  
- **Liability**: Misuse, fraud, illegal content, prohibited operational categories

**4. Maintainer** (The Service Team)  
Keeps the system in spec and maintains it over time.  
- Performs updates, patches, configuration changes  
- Monitors system health and safety  
- Reclassifies system if it operates outside spec  
- **Liability**: Unauthorized modifications, failure to keep system in spec

***

**Why This Matters**

- One company can play multiple roles (e.g., AWS = Developer + Deployer + Maintainer) → carries combined liability
- The **Public Access Line** marks the risk boundary: inside = internal, outside = external actions that affect humans
- **Developers build CPUs, Deployers build computers** → this distinction keeps accountability clear

***

**Not the EU Model**

In the EU AI Act, the Deployer is like a car distributor (passive user).  
In this framework, the Deployer is the **vehicle builder** — they decide what the AI can do in the real world → and are primarily liable for it.

***

**Accountability Flow**

Developer → Model Safety  
Deployer → External Capabilities  
User → How It’s Used  
Maintainer → System Integrity

Every AI workflow has humans accountable at every layer. No gaps.

***

This is how we keep humans accountable for AI — without creating bureaucratic bottlenecks.

#AIGovernance #AILiability #Accountability #AIRegulation #TechPolicy