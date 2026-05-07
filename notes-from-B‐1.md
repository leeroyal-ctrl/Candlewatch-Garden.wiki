
B discusses How Risk Tier Classification could work, 

Annex B1.5.1
the Covered System’s 

A Covered System shall not avoid proper classification under this Annex merely because relevant operational capabilities are divided across modules, sessions, subprocesses, agents, wrappers, deployment layers, customers, interfaces, or technical components, where the overall product or deployment as released or maintained reasonably functions as an integrated system for purposes relevant to classification.

Model Card, or Product plate: Data Needed

B-1 4.3 Safety Evaluated Status
Full, Partial None, [moving in and out of these statuses

B-1 4.5 Distribution
Closed, Limited, Open


Deployer
Modifications to Model
B-1 5
Assignment to a Risk Tier: Self certified and registered

Step 1  Does the model in the deployed system candidate use learned AI model parameters? 
(a) If no, the system is not a covered system unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the consequential-action inquiry in Section B-1.5.5.

Step 2: Can the deployed system candidate generate novel content within the meaning of Section B-1.8.1?
a) If no, the system shall be classified as Tier 0, unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the consequential-action inquiry in Section B-1.5.5?

Step 3: Material-effect decision inquiry for non-novel-output system. makes or materially determines decisions having a material effect on a person within the meaning of Section B-1.8.2?

(a) If no, the system shall be classified as Tier 0, unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the consequential-action inquiry in Section B-1.5.5.

Step 4: Can the deployed system candidate take Consequential actions within the meaning of Section B-1.8.3?

(a) If no, the system shall be classified as Tier 1, unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the autonomy and enhanced-trigger inquiry in Section B-1.5.6.

Step 5: Does the deployed system candidate have Autonomy and enhanced-trigger any of the following without per-action human confirmation?

(a) initiate consequential actions without a direct user command for each such action;
(b) execute irreversible consequential actions without per-action human confirmation;
(c) generate or adopt its own subgoals for consequential action;
(d) access seriously harmful resources without supervised control within the meaning of Section B-1.8.6; or
(e) operate at a consequential-action rate exceeding the applicable Reference Human Review Rate under Section B-1.8.5?

If none of subparagraphs (a) through (e) applies, the system shall be classified as Tier 2, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (e) applies, proceed to Section B-1.5.7.

Step 6: Exceptional-hazard inquiry
Determine whether the system does any of the following:

(a) operates as a multi-agent system exhibiting uncharacterized collective behavior within the meaning of Section B-1.8.7;
(b) modifies its own model, safety constraints, or hazard-relevant capabilities;
(c) pursues open-ended self-generated goals without bounded constraints sufficient to keep operation within documented limits;
(d) controls critical infrastructure or infrastructure-class systems recognized under this Act or applicable law;
(e) controls physical systems with mass-harm potential; or
(f) exhibits novel uncharacterized capabilities within the meaning of Section B-1.8.8.

If none of subparagraphs (a) through (f) applies, the system shall be classified as Tier 3, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (f) applies, the system shall be classified as Tier 4.

B-1.5.8. Highest-tier rule and floors
A deployment shall be assigned the highest tier required by: 

(a) the decision procedure in this Section;
(b) any embodied-system floor under Section B-1.9;
(c) any mutability or update-trigger rule under Section B-1.10;
(d) any Agency reclassification authorized by this Act; or
(e) any other applicable provision of this Act or Annex B.


Annex B-1.4.2
* operational characteristics, 
* product design,
* deployment context, 
* autonomy, 
* connected capabilities, 
* resource access, 
* Regardless of product marketing, self-description 

Tier Examples:

Tier 0 De Minimus generally includes systems limited to classification, filtering, ranking, recommendation, prediction, or similar bounded operations that do not independently create novel output and do not produce material-effect determinations about persons.

Tier 1 Lower Hazard generally includes systems in which the human user remains the sole actor outside the user session and the system’s outputs do not by themselves alter external systems, records, legal relations, or third-party communications.

Tier 2 Standard Risk reflects systems that can act on the world but remain operationally constrained by meaningful human review and authorization for each consequential action.

Tier 3 Higher Hazard reflects systems capable of consequential action with significant autonomy between human checkpoints, including systems whose rate, persistence, initiative, or resource access reduces the practical sufficiency of per-action human control.

Tier 4 — Exceptional Hazard reflects systems whose behavior, self-modification capacity, collective interaction, infrastructure control, physical-harm potential, or uncharacterized capabilities present exceptional hazard significance under this Act. A Covered System deployment is Tier 4 where one or more exceptional-hazard triggers in Section B-1.5.7 is met, or where another provision of this Annex or the Act requires classification at Tier 4.

Definitions

Novel Content
A system makes novel content when it creates something new rather than just copying training data or the user’s input. It also cannot be only a basic task like sorting, filtering, doing math, formatting, looking up facts, or pulling text from somewhere else. The output should be original enough that a reasonable person could think a human made it if they did not know a system was involved. If a generative model mainly makes the output, it is presumed to be novel unless proven otherwise.

Material Effect
An effect is material when it changes or strongly affects a person’s access to important things like work, credit, housing, insurance, education, healthcare, government benefits, legal rights, physical freedom, or other protected areas. The effect does not have to last forever, but it must matter in a real and important way. It should be the kind of change that could affect a person’s life, choices, or opportunities in a serious way.

Consequential Action
An action is consequential when it causes a real outside effect instead of just staying inside the system. This includes creating, changing, or ending an obligation, sending data or messages to another person or system, or changing a system, account, environment, or record after the user session ends. In other words, the action must have a lasting effect or affect something outside the user’s temporary use.

Serious Physical Injury or Death
Serious physical injury or death means a very bad harm that could happen in normal use, expected misuse, or expected failures. It includes a real risk of death, extreme pain, major and obvious disfigurement, or a long-term loss or harm to a body part, organ, or mental ability. This definition focuses on serious harm, not small injuries or short-term problems.

Reference Human Review Rate
A system goes beyond meaningful human review when it makes more consequential actions than a trained human can reasonably check in an hour. The Reference Human Review Rate means how many such actions a qualified person can review per hour using the best available tools, while still making too few mistakes under agency guidance. This rate can be different depending on the type of action and may be set or updated by the agency.

Seriously Harmful Resources
A resource is seriously harmful if bad or uncontrolled AI access could reasonably lead to serious injury, death, or major harm. This includes financial systems, sensitive personal data, robots or machines, critical infrastructure like power or water, weapons or hazardous materials systems, identity and login systems, and legal systems that can change rights or contracts. These are the kinds of resources that can cause major damage if accessed wrongly.

Uncharacterized Collective Behavior
A multi-agent system has uncharacterized collective behavior when its actions do not match what its design says it should do. This can happen if its outputs or interactions differ from its specification by more than one standard deviation in a test of at least 1,000 scenarios. It also includes new behaviors that could not be predicted from the individual agents and have not been properly documented, tested, or limited.
 
A criteria for assign to a tier Embodied or Physical Systems: When a Covered System is embodied in, controls, or materially influences a physical system, robot, vehicle, industrial process, or other system capable of direct physical-world effect.

Deployment Mutability (B-1-10)
Each deployment may be designated, where relevant under this Act or Annex B, according to post-deployment mutability.
(a) MUTABLE — the AI system may be updated post-deployment without formal pre-approval beyond processes otherwise required by law or policy.
(b) CONTROLLED — updates are subject to a defined review, approval, or change-management process.
(c) ANCHORED — the model or hazard-relevant AI component is frozen for certification or approval purposes, and model changes require re-evaluation, re-certification, or equivalent review before continued deployment.

Reclassification upon update
A mutable or controlled deployment that receives an update materially affecting tier criteria, action capability, autonomy, access, safety controls, or other hazard-relevant characteristics shall be re-evaluated and, where required, re-classified and re-registered under this Act.

Anchored systems
For deployments designated as Anchored, no material change to the model or hazard-relevant AI component shall be treated as covered by the existing classification unless re-evaluated in accordance with the Act, Annex B, and any applicable authorization or certification requirements.

Deployment documentation (B-1-11)
The responsible deployer or equivalent keeps documentation supporting deployment classification including: 

(a) action capabilities;
(b) oversight structure;
(c) instrumental capabilities, interfaces, and resource access;
(d) mutability status;
(e) relevant evaluations, self-tests, or audits; and
(f) basis for the tier assigned.

Attestation
Where required by this Act, a responsible party shall attest to the accuracy of model characterization or deployment classification, including any material facts necessary to support the assigned tier.

Reclassification triggers when where there is a material change in: 
(a) model capability;
(b) instrumental capabilities or external-action capabilities;
(c) access to seriously harmful resources;
(d) rate or scale of consequential action;
(e) oversight architecture;
(f) mutability or update status;
(g) self-modification capability;
(h) collective multi-agent behavior;
(i) physical operating environment; or
(j) any other hazard-relevant characteristic recognized by the Agency.

Incident-based review
A pattern of incidents, near misses, safety findings, regulator findings, or newly identified capabilities may provide grounds for Agency-directed re-evaluation or reclassification under this Annex.


