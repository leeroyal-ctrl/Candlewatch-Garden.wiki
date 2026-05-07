What would a practical AI risk-tier classification system actually look like?

Deployed AI (LLM + Stack + Harness) would likely be Tiered by operational capability — not marketing claims, model size, or whether a company calls something “just an assistant.”

Deployed AI systems Would be categorized across factors like:

* autonomy
* external action capability
* connected systems and resource access
* deployment context
* physical-world influence
* self-modification capability
* multi-agent behavior

Importantly, it prevents deployers from avoiding classification simply by splitting capabilities across wrappers, subprocesses, agents, APIs, or deployment layers. If the overall deployment functions as an integrated system, it should be classified as one.

The proposed structure creates a progression from Tier 0 through Tier 4:

### Tier 0 — De Minimis

Systems limited to bounded functions like filtering, ranking, classification, or prediction with no novel output and no material-effect determinations.

### Tier 1 — Lower Hazard

Systems that generate novel outputs but cannot independently alter external systems, records, legal relationships, or third-party communications.

### Tier 2 — Standard Risk

Systems capable of consequential actions, but only with meaningful per-action human authorization.

### Tier 3 — Higher Hazard

Systems with significant autonomy between human checkpoints: Tier 2 and Tier 3 are distinguished primarily by whether human intervention remains practically meaningful at the operational tempo of the system.

* initiating actions independently
* operating faster than humans can reasonably supervise
* accessing harmful resources
* generating subgoals
* reducing practical human oversight

### Tier 4 — Exceptional Hazard. Certain Tier 4 criteria would address emerging or currently non-public capabilities, including advanced military, infrastructure, or highly autonomous systems whose operational behavior may exceed presently commercialized AI deployments. Some exceptional-hazard criteria would require future development of standardized testing and evaluation methodologies.

Systems involving:

* self-modification
* uncharacterized multi-agent behavior
* infrastructure control
* physical-world mass-harm potential
* open-ended autonomous goal pursuit
* novel uncharacterized capabilities

The framework also needs definitions to which objective metric standards for present and future AI governance:

* “Consequential Action”: when it causes a real outside effect instead of just staying inside the system
* “Material Effect”: when it changes or strongly affects a person’s access to important things like work, credit, housing, insurance, education, healthcare, government benefits, legal rights, physical freedom, or other protected areas
* “Reference Human Review Rate”: The approval rate a which a trained human can reasonably check in an hour
* “Seriously Harmful Resources” Resources that if, a deployed AI system has bad or uncontrolled access, could reasonably lead to serious injury, death, or major harm.
* “Deployment Mutability”: Can the the system be altered, post deployment: is it changeable, controlled only, or anchored
* “Incident-Based Reclassification” T-(Think auto recall)

One of the more important ideas is that classification needs to be *dynamic*. This matters because modern AI systems are increasingly modular, continuously updated, and capable of acting outside the user session. Static compliance models likely won’t be sufficient.

Most AI deployments will not be Frontier LLMs, will have Low capacities as deployed so an AI Deployment would have a safety-evaluated status label:
* Not Evaluated
* Partially Evaluated
* Fully Evaluated
 
And deployments may require reclassification when there are material changes in:

* model capability
* autonomy
* external action access
* resource connectivity
* oversight architecture
* update pathways
* multi-agent coordination
* physical operating environment

This matters because modern AI systems are increasingly modular, continuously updated, and capable of acting outside the user session.
Static compliance models likely won’t be sufficient.

Concepts like the following could be included:

* mutable vs controlled vs anchored deployments
* deployer attestation obligations
* re-registration triggers
* documentation requirements for operational capabilities and oversight

The broader question is:

Can we build AI governance systems that evaluate *real-world operational behavior* rather than relying on labels, intentions, or narrow model benchmarks?
That is where the next phase of AI policy likely begins.

— Eugene S. Royal Jr.


#AIGovernance
#AISafety
#AIPolicy
#AgenticAI
#AutonomousSystems
#AIRegulation
#ResponsibleAI
#AIRisk

---

# Substack Version

## Toward a Functional AI Risk-Tier Classification Framework

Current AI governance discussions often rely on broad labels like “high risk,” “general purpose AI,” or “frontier model.” The problem is that these categories frequently fail to describe what deployed systems are actually capable of doing.

A more workable regulatory framework may require classification based on operational behavior rather than marketing descriptions or isolated model characteristics.

A draft structure in Annex B proposes one possible direction.

The framework attempts to classify AI systems according to:

* autonomy,
* consequential action capability,
* deployment context,
* connected systems,
* access to harmful resources,
* physical-world influence,
* and self-modification potential.

One of the most significant provisions appears in Annex B1.5.1:

A deployer cannot avoid proper classification merely by splitting operational capabilities across modules, wrappers, subprocesses, interfaces, agents, or deployment layers if the overall deployment functions as an integrated system.

This addresses a growing reality in modern AI deployment: capabilities are increasingly distributed across orchestration layers rather than concentrated in a single model.

## The Six-Step Classification Structure

The framework proposes a staged inquiry process.

### Step 1 — Learned Model Parameters

Does the deployed system use learned AI model parameters?

If not, the system may fall outside coverage unless another provision applies.

### Step 2 — Novel Content Generation

Can the system generate novel content?

Novel content is defined as output sufficiently original that a reasonable person could believe a human created it absent disclosure.

Pure filtering, retrieval, formatting, sorting, or deterministic processing would generally not qualify.

If no novel output exists, the system defaults toward Tier 0.

### Step 3 — Material Effect Inquiry

Does the system materially affect a person’s access to:

* employment,
* housing,
* credit,
* education,
* insurance,
* healthcare,
* legal rights,
* government benefits,
* or physical liberty?

If not, the system again trends toward Tier 0.

### Step 4 — Consequential Action Inquiry

Can the system take actions that create durable external effects?

This includes:

* modifying records,
* altering accounts,
* transmitting information externally,
* creating obligations,
* or changing systems outside the user session.

If no consequential action capability exists, the system falls into Tier 1.

### Step 5 — Autonomy and Enhanced Triggers

Can the system:

* initiate consequential actions independently,
* execute irreversible actions without human confirmation,
* generate its own subgoals,
* access seriously harmful resources,
* or operate faster than meaningful human review allows?

If none apply, the system is classified as Tier 2.

If they do apply, the inquiry escalates further.

### Step 6 — Exceptional Hazard Inquiry

Does the system:

* self-modify,
* exhibit uncharacterized multi-agent behavior,
* pursue open-ended self-generated goals,
* control infrastructure,
* control physical systems with mass-harm potential,
* or exhibit novel uncharacterized capabilities?

If yes, the deployment may qualify as Tier 4 Exceptional Hazard.

Otherwise, it remains Tier 3.

## Why This Structure Matters

The proposal attempts to shift AI governance away from static model labels and toward operational capability analysis.

That distinction becomes increasingly important as systems evolve into:

* agentic workflows,
* autonomous orchestration systems,
* multi-model deployments,
* continuously updated services,
* and embodied physical systems.

The framework also introduces deployment mutability classifications:

* MUTABLE — freely updateable systems
* CONTROLLED — updates subject to approval processes
* ANCHORED — frozen systems requiring re-certification for material changes

This may ultimately prove critical because risk is not static.

A system’s hazard profile can change dramatically after deployment through:

* new tooling access,
* expanded autonomy,
* infrastructure connectivity,
* plugin integration,
* or modified oversight structures.

The framework therefore includes mandatory reclassification triggers when material changes occur.

## Beyond “Model Risk”

Perhaps the most important aspect of the proposal is that it focuses less on the model itself and more on:

* what the deployment can do,
* what resources it can access,
* how independently it can act,
* and how difficult meaningful human supervision becomes in practice.

This may represent a more durable foundation for future AI governance than attempting to regulate models solely by parameter count, training compute, or branding category.

The central policy challenge ahead may not be defining what AI *is*.

It may instead be defining what deployed AI systems are permitted to *do*.
