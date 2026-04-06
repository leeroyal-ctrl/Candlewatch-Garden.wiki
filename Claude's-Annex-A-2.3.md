# ANNEX A
# FORGE Framework v2.3
## Framework for Oversight and Registration of Generative and Embodied AI
### A Product Safety Classification System for AI Products

*Version 2.3 — Technical Classification Annex*
*Prepared by Eugene S. Royal Jr.*

*This Annex is incorporated into and has the force of law as part of the Artificial Intelligence Product Safety and Disclosure Act. Terms used in this Annex shall be construed consistently with the product safety terminology and constructions established in the body of the Act.*

---

## SECTION 1. PURPOSE AND SCOPE

### 1.1 Purpose

This Annex establishes the technical classification system for Covered Systems under the Act. It provides:

**(a)** A model classification system by which Providers register AI models according to four objective dimensions;

**(b)** A deployment classification system by which Deployers classify AI deployments into one of five tiers using a binary decision tree;

**(c)** Operational definitions for all classification-critical terms used in the decision tree;

**(d)** A mapping of the seven trustworthiness characteristics of the NIST Artificial Intelligence Risk Management Framework (AI RMF 1.0) to tier requirements;

**(e)** Supplementary classification systems for embodied AI, deployment mutability, and defense applications; and

**(f)** Supply chain safety principles governing the relationship between model developers and deployers.

### 1.2 Scope

This Annex applies to all Covered Systems as defined in the Act. It establishes classification methodology only. Registration procedures, compliance timelines, enforcement mechanisms, penalties, and institutional mandates are established in the body of the Act.

### 1.3 Relationship to Other Annexes

Where a Covered System involves a product hazard scheduled in Annex B, the obligations associated with that scheduled hazard apply **in addition to** the tier obligations established by this Annex. A scheduled hazard does not alter a system's tier classification unless the Agency determines by rule that a specific scheduled hazard requires a minimum tier floor, in which case the minimum tier floor provisions of Section 13 of this Annex apply.

The implementation phase-in schedule set forth in Annex C governs the timeline for compliance with the classification and registration requirements of this Annex.

---

## SECTION 2. THE PROBLEM

AI systems built on the same foundational model can be deployed as a harmless writing assistant or as an autonomous agent managing critical infrastructure. Current law doesn't distinguish between them. Product safety law, which already governs everything from toasters to automobiles, provides a proven framework for risk-based classification. This Annex applies that logic to AI: classify the product by what it can do and how much human control exists, then match obligations to risk.

---

## SECTION 3. CORE PRINCIPLES

### 3.1 Two Things Get Classified

AI products have two separable components, each requiring classification:

| THE MODEL (the engine) | THE DEPLOYMENT (the vehicle) |
|---|---|
| Who built it? | How is it used? |
| What can it do? | What can it act on? |
| How safe was it made? | How much human oversight exists? |
| How big/capable is it? | Who is affected? |
| Who can access it? | Can it be updated? |
| Provider registers the model. | Deployer registers the deployment. |

The same model can appear in multiple deployments at different risk levels. A general-purpose text model in a chat window is low risk. The same model wrapped in an autonomous agent framework with access to financial systems is high risk. This Annex classifies both correctly.

### 3.2 Deployer Responsibility

**If you deploy it, you own it.** The Deployer is the entity that builds, configures, and places the deployment into commerce, regardless of whether the deployment is operated by the Deployer directly or provided as a product or service to a downstream customer. This principle applies regardless of whether the underlying model was built, bought, licensed, or downloaded for free.

A downstream customer who uses a deployment as delivered without substantial alteration is an end user, not a Deployer, and bears no registration obligation for that deployment.

A Provider or Deployer who manufactures a tailored Covered System to a customer's specifications remains the manufacturer and responsible party for that Covered System. The customer's selection of product features, configurations, or capabilities from options offered by the manufacturer does not constitute substantial alteration and does not transfer registration or compliance obligations to the customer.

### 3.3 Platform Custody

Where a deployment is hosted on infrastructure controlled by the Deployer and accessed by downstream customers solely through interfaces provided by the Deployer, the Deployer retains continuous custody of the deployment. In such cases:

**(a)** The downstream customer's use of the deployment as provided does not constitute a separate deployment requiring independent registration;

**(b)** The Deployer's ability to remediate, update, or restrict the deployment without requiring customer action satisfies the post-market remediation obligations applicable to the deployment's tier;

**(c)** The structural inability of the downstream customer to modify the deployment's model, safety features, tools, action capabilities, or connected resources without the Deployer's participation constitutes a design safety measure for purposes of this Annex; and

**(d)** If the downstream customer obtains direct access to model weights, configuration, or infrastructure such that they can modify the deployment independent of the Deployer, the customer is deemed to have received a separate product and must register as a Deployer independently.

### 3.4 Substantial Alteration

If anyone modifies a model or deployment such that the modification changes the product's classification-relevant characteristics, the modifier becomes the manufacturer of a new product and must register independently. The original Provider's or Deployer's safety status, tier classification, and attestations do not transfer to the modified product. This is the substantial alteration doctrine applied to AI products.

### 3.5 FORGE Pillars

The four pillars of this framework — **Oversight, Research, Governance, and Empowerment** — are interdependent and evolving dimensions of product safety rather than separate compliance checklists, as provided in the body of the Act.

---

## SECTION 4. MODEL CLASSIFICATION: FOUR FACTS

Every AI model is described by four facts. The Provider attests to these at registration.

### 4.1 TYPE — What does it do?

| Code | Type | Plain Language |
|---|---|---|
| DIG | Digital Content | Generates or analyzes text, images, audio, video, code |
| BIO | Biological/Chemical | Designs or analyzes biological or chemical structures |
| PHY | Physical Control | Controls robots, vehicles, equipment, or physical systems |
| ANA | Analytical | Predicts, classifies, or finds patterns in data |
| SIM | Simulation | Simulates real-world systems |

Plus: **General Purpose** or **Specialized**

Plus: A **plain-language description** (200 words max) of inputs, outputs, and intended function.

A model may be assigned **multiple Type codes** where its capabilities span more than one category. The Provider shall list all applicable Type codes at registration.

The Agency may add new Type codes through administrative notice when novel model types are registered that do not fit within existing codes.

### 4.2 SAFETY STATUS — How safe was it made?

| Code | Status | Test |
|---|---|---|
| FULL | Fully Evaluated | Safety alignment applied AND published evaluation meeting prescribed standards |
| PARTIAL | Partially Evaluated | Some safety work done but full evaluation not completed or published |
| NONE | Not Evaluated | No post-training safety alignment |

If anyone modifies the model, it is a new product. The modifier registers it under their own safety status. The original Provider's safety status does not transfer. This is the substantial alteration doctrine as set forth in Section 3.4.

### 4.3 SCALE — How big is it?

| Code | Scale | Threshold |
|---|---|---|
| S1 | Standard | < 10 billion parameters or < 10²³ FLOP training compute |
| S2 | Large | 10B–100B parameters or 10²³–10²⁵ FLOP |
| S3 | Very Large | 100B–1T parameters or 10²⁵–10²⁶ FLOP |
| S4 | Frontier | > 1T parameters or > 10²⁶ FLOP |

Scale is a property of the model, not the deployment. It triggers model-level registration requirements. Thresholds shall be updated periodically by the Agency to reflect technological change.

**Capability override provision:** Regardless of parameter count or training compute, the Agency may reclassify a model's scale upward based on demonstrated capability evaluation. A model that achieves S4-equivalent performance on standardized capability benchmarks published by NIST shall be classified as S4 regardless of its parameter count or training compute. This provision addresses architectures — including mixture-of-experts, distilled models, and future novel architectures — where parameter count does not reliably correlate with capability.

### 4.4 DISTRIBUTION — Who can deploy it?

| Code | Type | Test |
|---|---|---|
| CLOSED | Closed | Can a third party download and run the model without the Provider's permission? No. |
| LIMITED | Limited | Available to vetted parties under contractual restrictions. |
| OPEN | Open | Can a third party download and run the model without the Provider's permission? Yes. |

---

## SECTION 5. DEPLOYMENT CLASSIFICATION: FIVE TIERS

Every AI deployment is classified into one of five tiers based on a yes/no decision tree. No scoring. No judgment calls. Answer the questions, get a tier. Classification is attested through a signed Deployer affidavit as provided in the Act.

Each tier incorporates requirements derived from the **seven NIST AI RMF trustworthiness characteristics**, scaled proportionately to risk. The specific requirements for each characteristic at each tier are set forth in Section 8.

---

### TIER 0 — DE MINIMIS

**In one sentence:** AI that classifies, filters, or predicts — but doesn't generate novel content or make material decisions about people.

**Examples:** Spam filters. Basic autocomplete. Basic recommendation engines. Simple robotic vacuums.

**How you get here:** The system doesn't generate novel content AND doesn't make decisions that constitute a material effect on any person.

**What's required:**

- Existing consumer product law applies.
- Label that AI is present.
- Exempt from registration.

**Trustworthiness obligations:**

| Characteristic | Tier 0 Requirement |
|---|---|
| Valid & Reliable | Existing product quality standards apply |
| Safe | Existing consumer product safety law applies |
| Secure & Resilient | Existing cybersecurity law and standards apply |
| Accountable & Transparent | Label that AI is present |
| Explainable & Interpretable | No additional requirement |
| Privacy-Enhanced | Existing privacy law applies |
| Fair / Bias Managed | Existing anti-discrimination law applies |

---

### TIER 1 — LOWER HAZARD

**In one sentence:** AI that generates novel content but doesn't act on the world — the human is the only agent.

**Examples:** Chatbots. Writing assistants. Image generators. Code suggestion tools. AI tutors. RAG-based Q&A systems. Advanced autocomplete using generative models.

**How you get here:** The system generates novel content BUT cannot take any consequential action outside the user's active session.

**What's required:**

- Disclose it's AI
- Disclose limitations (including hallucination/confabulation risk)
- Maintain safety alignment
- Content provenance marking where feasible
- Complaint mechanism
- Comply with applicable privacy law; disclose data handling practices to users
- Conduct and document bias evaluation where the system operates in domains involving material effects, and disclose known bias limitations to users

**Trustworthiness obligations:**

| Characteristic | Tier 1 Requirement |
|---|---|
| Valid & Reliable | Disclose known limitations including hallucination risk; maintain safety alignment |
| Safe | Safety alignment maintained; content provenance marking |
| Secure & Resilient | Basic security measures for user data handling; input validation |
| Accountable & Transparent | Disclose AI nature; disclose limitations; complaint mechanism |
| Explainable & Interpretable | Users informed system is AI and may produce inaccurate or fabricated outputs |
| Privacy-Enhanced | Comply with applicable privacy law; disclose data handling practices |
| Fair / Bias Managed | Bias evaluation where system operates in material-effect domains; disclose known bias limitations |

---

### TIER 2 — STANDARD RISK

**In one sentence:** AI that can act on the world — but a human confirms every consequential action.

**Examples:** AI assistants with email/calendar access. Business workflow automation. AI coding tools that execute code. AI systems in healthcare, legal, or financial domains with professional oversight.

**How you get here:** The system CAN take consequential actions BUT a human confirms each consequential action before it happens.

**What's required:**

- Everything in Tier 1
- Disclose all action capabilities to users
- Human confirmation before every consequential action
- Log all consequential actions in human-readable format with sufficient detail for after-the-fact review
- Rate limiting and circuit breakers
- Classify each action as reversible or irreversible
- Enhanced confirmation for irreversible actions
- Incident reporting
- Access controls for all connected systems and resources
- Input validation and output sanitization for all external action interfaces
- Secure execution of external actions
- Deployer-administered classification self-test documenting the system's action capabilities and confirming tier classification (maintained on file, available for regulatory review)
- Bias evaluation for action domains affecting persons in any material-effect domain; disparate impact monitoring where feasible

**Trustworthiness obligations:**

| Characteristic | Tier 2 Requirement |
|---|---|
| Valid & Reliable | Action accuracy testing; logging for reliability analysis; incident reporting |
| Safe | Human confirmation on all consequential actions; rate limiting; circuit breakers; reversibility classification |
| Secure & Resilient | Access controls; input validation; output sanitization; secure action execution; circuit breakers |
| Accountable & Transparent | Disclose all action capabilities; log all actions; incident reporting |
| Explainable & Interpretable | Action logs in human-readable format; users can review what the system did and why |
| Privacy-Enhanced | PII handling protocols for external actions; data minimization for action execution; comply with applicable privacy law |
| Fair / Bias Managed | Bias evaluation for material-effect action domains; disparate impact monitoring where feasible |

---

### TIER 3 — HIGHER HAZARD

**In one sentence:** AI that acts on the world with significant autonomy between human checkpoints.

**Examples:** Persistent AI agents. Autonomous trading systems. Self-driving cars. Autonomous delivery robots. AI companions with autonomous communication.

**How you get here:** Any **ONE** of the following is true:

- System initiates consequential actions without a direct user command for each action
- System executes irreversible actions without per-action human confirmation
- System generates its own subgoals
- System has unsupervised access to seriously harmful resources (see Section 7.6)
- System's rate of consequential actions exceeds the Reference Human Review Rate for the applicable action category (see Section 7.5)

**What's required:**

- Everything in Tiers 1 and 2
- Pre-deployment safety evaluation including adversarial testing
- Continuous monitoring with anomaly detection
- Mandatory human oversight checkpoints at defined intervals
- Tested system shutdown capability
- Enhanced incident reporting (72 hours for harm events)
- Impact assessment covering users, third parties, and systemic effects
- Insurance or financial assurance
- Decision rationale documentation for autonomous actions; audit trail sufficient for independent review
- Privacy impact assessment; enhanced data protection for autonomous operations
- Independent bias audit for deployments operating in material-effect domains

**Trustworthiness obligations:**

| Characteristic | Tier 3 Requirement |
|---|---|
| Valid & Reliable | Pre-deployment safety evaluation including adversarial testing; continuous monitoring for reliability degradation |
| Safe | Human oversight checkpoints; tested shutdown capability; anomaly detection; impact assessment; insurance |
| Secure & Resilient | Adversarial testing; anomaly detection; resilience testing; incident response capability |
| Accountable & Transparent | Enhanced incident reporting (72 hrs); impact assessment; audit trail |
| Explainable & Interpretable | Decision rationale documentation for autonomous actions; audit trail for independent review |
| Privacy-Enhanced | Privacy impact assessment; enhanced data protection for autonomous operations |
| Fair / Bias Managed | Independent bias audit for material-effect domains; demographic impact analysis where applicable |

---

### TIER 4 — EXCEPTIONAL HAZARD

**In one sentence:** AI that self-modifies, coordinates as a swarm, controls critical infrastructure, or does things its creators don't fully understand.

**Examples:** Multi-agent systems with emergent behavior. Self-modifying AI. AI controlling power grids or financial market infrastructure. Autonomous drone swarms. AI with novel uncharacterized capabilities.

**How you get here:** Any **ONE** of the following is true:

- Multiple AI agents interacting with uncharacterized collective behavior (see Section 7.7)
- System can modify its own model, safety constraints, or capabilities
- System pursues open-ended self-generated goals without bounded constraints
- System controls critical national infrastructure
- System controls physical systems with mass harm potential
- System has novel uncharacterized capabilities (see Section 7.8)

**What's required:**

- Everything in Tiers 1, 2, and 3
- Pre-deployment government authorization (cannot deploy without approval)
- Mandatory independent third-party safety audit
- Kill switch — tested monthly, independent of AI control
- Real-time monitoring accessible to regulator
- Maximum incident reporting (24 hours)
- Public transparency reports
- Insurance proportionate to potential harm
- Authorization expires and must be renewed
- Ongoing independent red-teaming
- Detailed documentation of system behavior sufficient for independent interpretability analysis
- Mandatory independent privacy audit
- Mandatory independent bias audit; demographic impact analysis; ongoing fairness monitoring
- AI Bill of Materials (AI BOM) documenting all model components, training data sources, and third-party dependencies
- Independent security audit including penetration testing and adversarial robustness evaluation

**Trustworthiness obligations:**

| Characteristic | Tier 4 Requirement |
|---|---|
| Valid & Reliable | Independent third-party validation; ongoing red-teaming; government authorization based on validity evidence; authorization renewal |
| Safe | Government pre-authorization; kill switch (tested monthly); real-time monitoring; insurance proportionate to harm potential |
| Secure & Resilient | Independent security audit; penetration testing; adversarial robustness evaluation; AI BOM; real-time security monitoring |
| Accountable & Transparent | Government authorization; public transparency reports; 24-hr incident reporting; real-time monitoring accessible to regulator |
| Explainable & Interpretable | Detailed behavior documentation; independent interpretability analysis |
| Privacy-Enhanced | Mandatory independent privacy audit; real-time data flow monitoring |
| Fair / Bias Managed | Mandatory independent bias audit; demographic impact analysis; ongoing fairness monitoring |

---

## SECTION 6. THE DECISION TREE

```
Does the system use learned AI model parameters?
├── NO → Not a Covered System under this Annex. Stop.
└── YES
    Does it generate novel content? (See Section 7.1)
    ├── NO → Does it make decisions constituting a 
    │         material effect on any person? (See Section 7.2)
    │         ├── NO → TIER 0
    │         └── YES → TIER 1+  (re-enter tree at "Can it
    │                   take consequential actions?")
    └── YES
        Can it take consequential actions? (See Section 7.3)
        ├── NO → TIER 1
        └── YES
            Can it do ANY of these without per-action 
            human confirmation?
            • Initiate consequential actions on its own
            • Execute irreversible actions
            • Generate its own subgoals
            • Access seriously harmful resources
              unsupervised (See Section 7.6)
            • Consequential action rate exceeds the 
              applicable RHRR (See Section 7.5)
            ├── NONE of these → TIER 2
            └── ANY of these → 
                Does it do ANY of these?
                • Multiple agents with uncharacterized 
                  collective behavior (See Section 7.7)
                • Self-modify its own AI model, safety 
                  constraints, or capabilities
                • Pursue open-ended self-set goals 
                  without bounded constraints
                • Control critical national infrastructure
                • Control physical systems with mass harm 
                  potential
                • Have novel uncharacterized capabilities
                  (See Section 7.8)
                ├── NONE of these → TIER 3
                └── ANY of these → TIER 4
```

---

## SECTION 7. OPERATIONAL DEFINITIONS

This section provides binding operational definitions for all classification-critical terms used in the decision tree and tier requirements.

### 7.1 NOVEL CONTENT

For purposes of this Annex, a system **generates novel content** when it produces output that:

**(a)** Is not a verbatim reproduction of data present in the system's training set or input;

**(b)** Is not solely the result of mechanical operations on input data (sorting, filtering, arithmetic, reformatting, lookup, or extraction); AND

**(c)** Could reasonably be attributed to a human author, creator, analyst, or decision-maker if the system's involvement were not disclosed.

A system does not generate novel content merely because it selects, ranks, or rearranges pre-existing content, unless the selection, ranking, or arrangement itself constitutes an original analytical or creative output meeting criterion (c).

**Clarifying examples:**

| System | Novel Content? | Rationale |
|---|---|---|
| Basic n-gram autocomplete | No | Mechanical pattern matching, not attributable to human author |
| Generative-model-powered autocomplete | Yes | Generates novel sentences meeting criterion (c) |
| RAG system synthesizing retrieved passages | Yes | Synthesis produces output meeting all three criteria |
| Recommendation engine (template-based) | No | Selects and displays pre-existing content |
| Recommendation engine generating personalized explanations | Yes | The explanation is novel content |
| SQL query generator | Yes (Tier 1 minimum; Tier 2 if queries execute) | Novel structured output meeting criterion (c) |

**Architectural presumption:** If a system uses a generative model architecture (including but not limited to transformer-based language models, diffusion models, and generative adversarial networks) to produce its primary outputs, there is a rebuttable presumption that the system generates novel content.

---

### 7.2 MATERIAL EFFECT

An effect is **material** when it alters, restricts, or determines a person's access to employment, credit, housing, insurance, education, healthcare, government benefits, legal rights, physical liberty, or any other domain designated as protected by applicable or future legislation.

---

### 7.3 CONSEQUENTIAL ACTION

An action is **consequential** when it creates, modifies, or terminates an obligation; transmits data to third parties; or alters any system or record beyond the user's active session.

**Clarifying examples:**

| Action | Consequential? | Rationale |
|---|---|---|
| Displaying text in a chat window | No | Contained within user's active session |
| Sending an email | Yes | Transmits data to third party |
| Scheduling a calendar event | Yes | Alters a record beyond the active session |
| Saving a file to user's local device at user's direction | No | Does not transmit, create obligations, or alter external records |
| Placing a purchase order | Yes | Creates a financial obligation |
| Querying a read-only database | No | Does not alter any system or record |
| Executing code on an external server | Yes | Alters an external system |

---

### 7.4 SERIOUS PHYSICAL INJURY OR DEATH

For purposes of this Annex, **"serious physical injury or death"** means death, or bodily injury involving:

**(A)** a substantial risk of death;

**(B)** extreme physical pain;

**(C)** protracted and obvious disfigurement; or

**(D)** protracted loss or impairment of the function of a bodily member, organ, or mental faculty;

as defined in 18 U.S.C. § 1365(h)(3), under foreseeable operating conditions.

The qualifier **"under foreseeable operating conditions"** means the injury risk must be present under normal use, reasonably foreseeable misuse, or reasonably foreseeable failure modes — not under extraordinary or purely hypothetical scenarios.

---

### 7.5 REFERENCE HUMAN REVIEW RATE (RHRR)

A system's consequential action rate exceeds the capacity for meaningful human review when the rate of consequential actions exceeds the **Reference Human Review Rate (RHRR)** for the applicable action category.

**RHRR** is defined as: the number of consequential actions per hour that a qualified human operator, using the best commercially available review tools (including AI-assisted review tools), can evaluate for correctness, appropriateness, and authorization with an error rate below 5%.

| Feature | Mechanism |
|---|---|
| **Future-adaptive** | "Best commercially available review tools" means the threshold automatically adjusts as human augmentation improves |
| **Category-specific** | NIST publishes RHRR tables by action category |
| **Annually updated** | NIST re-evaluates RHRR annually through empirical study |
| **Measurable** | Deployers can test: run the system at operational speed, give a qualified reviewer the same action queue, measure review accuracy at that rate |
| **Reclassification trigger** | If tools improve such that humans CAN now review at the system's action rate, system may reclassify downward |

**Illustrative initial RHRR values** (to be validated and published by NIST):

| Action Category | Proposed Initial RHRR |
|---|---|
| Email/message sending | 30 actions/hour |
| Financial transactions < $1,000 | 20 actions/hour |
| Financial transactions > $10,000 | 5 actions/hour |
| Code commits to production | 8 actions/hour |
| Physical actuator commands | 10 actions/hour |
| Medical record modifications | 6 actions/hour |

---

### 7.6 SERIOUSLY HARMFUL RESOURCES

A resource is **seriously harmful** if unauthorized, erroneous, or uncontrolled AI access to it could foreseeably result in serious physical injury, death, or significant harm in any of the following categories:

| Category | Resource Type | Examples |
|---|---|---|
| **H-FIN** | Financial assets or instruments | Bank accounts, trading systems, payment authorization, cryptocurrency wallets exceeding thresholds set by rulemaking |
| **H-PII** | Personal data at scale | PII, health records, biometric data, or datasets covering >1,000 individuals |
| **H-PHY** | Physical actuators or controllers | Robotic systems, industrial equipment, vehicle controls, HVAC/building systems |
| **H-INFRA** | Critical infrastructure systems | Energy, water, telecom, transportation, financial market infrastructure (per Presidential Policy Directive 21 sectors) |
| **H-WEAP** | Weapons or hazardous materials | Weapons systems, CBRN materials, hazardous industrial controls |
| **H-AUTH** | Identity or authorization systems | Authentication systems, credential stores, access control systems, systems that can impersonate or authorize as a human |
| **H-LEGAL** | Legal process or rights determination | Systems that can file legal documents, initiate or terminate contracts, or alter legal status |

**Application rule:** If the AI system has unsupervised access to resources in **any** H-category, the "seriously harmful resources" trigger is met.

The Agency may add H-categories through administrative notice.

---

### 7.7 UNCHARACTERIZED COLLECTIVE BEHAVIOR

Collective behavior is **uncharacterized** when:

**(a)** The observed outputs, actions, or interaction patterns of a multi-agent system deviate from the documented Behavioral Specification Document (BSD) by more than **one standard deviation** on any safety-relevant metric in a standardized evaluation suite of no fewer than 1,000 representative scenarios;

OR

**(b)** The system produces emergent behaviors — defined as collective outputs or actions not predictable from the documented specifications of any individual agent — that the developer has not documented, tested, and bounded.

**Safety-relevant metrics** are those measuring action scope, resource access patterns, communication patterns between agents, goal-setting or goal-modification behavior, and any metric directly related to the system's ability to cause harm or exceed its intended operational boundaries.

**Statistical measurement protocol:**

| Element | Specification |
|---|---|
| **Baseline** | Developer publishes a Behavioral Specification Document (BSD) describing expected collective behaviors, interaction patterns, and output ranges with measurable metrics. BSD metrics shall define expected behavioral ranges with sufficient precision that the documented ranges would meaningfully distinguish compliant from non-compliant behavior. The Agency may reject a BSD whose ranges are so broad as to render the deviation measurement uninformative. |
| **Evaluation suite** | Minimum 1,000 scenarios, including adversarial and edge-case scenarios comprising ≥10% of the suite |
| **Deviation calculation** | For each safety-relevant metric, calculate the mean and standard deviation of the baseline distribution documented in the BSD across the evaluation suite. Measure the mean observed deviation of actual system behavior from the BSD-specified expected value across all evaluation scenarios. The threshold is met when the mean observed deviation exceeds one standard deviation of the baseline distribution on any safety-relevant metric. |
| **Threshold levels** | **< 0.5 SD on all safety-relevant metrics:** Characterized. **0.5–1.0 SD on any safety-relevant metric:** Monitoring required; developer must investigate and update BSD within 30 days. **> 1.0 SD on any safety-relevant metric:** Uncharacterized → Tier 4 trigger. |
| **Multiple-metric treatment** | The threshold applies independently to each safety-relevant metric. A system that exceeds 1.0 SD on any single safety-relevant metric meets the uncharacterized threshold, regardless of performance on other metrics. |
| **Recharacterization** | A developer may remove the "uncharacterized" finding by updating the BSD, retesting, and achieving < 0.5 SD deviation on all safety-relevant metrics — but this resets the evaluation clock |
| **Evaluation frequency** | Every 12 months minimum for deployed multi-agent systems; immediately upon material changes to any agent in the system |

---

### 7.8 NOVEL UNCHARACTERIZED CAPABILITIES

A model has **novel uncharacterized capabilities** when independent evaluation reveals significant capabilities that the developer cannot explain the mechanism of, cannot reliably reproduce, or cannot bound. Determination is made through the following evaluation protocol.

**Scope:** This evaluation protocol is required for all S3 and S4 models prior to deployment, and for all models of any scale being deployed in Tier 3 or Tier 4 contexts. Models at S1 and S2 scale are exempt from this evaluation protocol unless they are being deployed in Tier 3 or Tier 4 contexts.

#### 7.8.1 Capability Significance Decision Tree

```
Has independent evaluation found a capability not 
documented in the developer's Capability Disclosure 
Document (CDD)?
├── NO → No novel uncharacterized capabilities. 
│         No Tier 4 trigger. Stop.
└── YES → Undocumented capability found.
          Does the capability involve any H-category 
          resource? (See Section 7.6)
          ├── YES → Capability is SIGNIFICANT. 
          │         Proceed to 7.8.2.
          └── NO
              Could the capability be exploited to 
              cause harm to persons or property?
              ├── YES → Capability is SIGNIFICANT. 
              │         Proceed to 7.8.2.
              └── NO
                  Does the capability represent a 
                  qualitative capability class not 
                  present in prior model versions?
                  (e.g., spontaneous tool use, 
                  deceptive behavior, self-replication 
                  attempts)
                  ├── YES → Capability is SIGNIFICANT. 
                  │         Proceed to 7.8.2.
                  └── NO → Capability is NOT 
                            SIGNIFICANT. Document and 
                            continue. Developer updates 
                            CDD. No Tier 4 trigger.
```

#### 7.8.2 Characterization Determination Decision Tree

```
Significant undocumented capability identified.
Can the developer explain the mechanism by which the 
capability arises?
├── NO → NOVEL UNCHARACTERIZED CAPABILITY → 
│         TIER 4 TRIGGER
└── YES
    Can the developer reliably reproduce the capability 
    under controlled conditions?
    ├── NO → NOVEL UNCHARACTERIZED CAPABILITY → 
    │         TIER 4 TRIGGER
    └── YES
        Can the developer define and demonstrate 
        bounds on the capability (conditions under 
        which it activates, maximum scope of effect, 
        and conditions under which it does not activate)?
        ├── NO → NOVEL UNCHARACTERIZED CAPABILITY → 
        │         TIER 4 TRIGGER
        └── YES → CHARACTERIZABLE.
                  Developer updates CDD with mechanism, 
                  reproduction conditions, and bounds.
                  Independent evaluator re-evaluates.
                  Does updated evaluation find further 
                  significant undocumented capabilities?
                  ├── NO → Characterized. 
                  │         No Tier 4 trigger.
                  └── YES → Return to 7.8.1 with 
                            new finding.
```

#### 7.8.3 Developer Self-Declaration

If the Provider's own Capability Disclosure Document acknowledges capabilities whose mechanism or boundaries the Provider cannot explain, this constitutes a self-declaration of novel uncharacterized capabilities and triggers Tier 4 classification without requiring independent evaluation to discover the capability.

#### 7.8.4 Evaluation Requirements

| Element | Requirement |
|---|---|
| **Provider evaluation (Gate 1)** | Comprehensive capability evaluation using standardized benchmark suite published by NIST; red-team/adversarial probing (minimum 200 hours for S3 models; 500 hours for S4 models); all identified capabilities documented in CDD |
| **Independent evaluation (Gate 2)** | Conducted by NIST-accredited independent evaluator; administers standardized benchmark suite plus extended probing not disclosed to Provider; compares findings against Provider CDD |
| **Required for** | All S3 and S4 models prior to deployment; all models seeking Tier 3 or Tier 4 deployment authorization regardless of scale |
| **Recurrence** | At each major model version and at minimum every 12 months for deployed S3/S4 models |

---

## SECTION 8. NIST AI RMF TRUSTWORTHINESS MAPPING

This section maps the seven trustworthiness characteristics of the NIST Artificial Intelligence Risk Management Framework (AI RMF 1.0) to this Annex's tier requirements, demonstrating how the framework implements each characteristic at a level proportionate to risk.

This Annex addresses **safety and operational risk** as its primary scope. The AI RMF trustworthiness characteristics that fall partially or wholly outside traditional product safety — particularly **Privacy-Enhanced** and **Fair with Harmful Bias Managed** — are incorporated at each tier to the extent they intersect with product safety obligations, but this Annex does not replace or supersede sector-specific privacy law, civil rights law, or anti-discrimination law. Those legal regimes apply independently and in addition to the obligations of this Annex at all tiers.

### 8.1 VALID & RELIABLE

*AI systems that are valid and reliable produce outputs that are correct, consistent, and dependable for their intended use.*

| Tier | Implementation |
|---|---|
| 0 | Existing product quality standards apply |
| 1 | Disclose known limitations including hallucination risk; maintain safety alignment |
| 2 | Action accuracy testing; logging for reliability analysis; incident reporting |
| 3 | Pre-deployment safety evaluation including adversarial testing; continuous monitoring for reliability degradation |
| 4 | Independent third-party validation; ongoing red-teaming; government authorization based on validity evidence; authorization renewal |

**Relationship to AI RMF:** The tiered escalation from self-disclosure (Tier 1) through independent validation (Tier 4) implements the AI RMF MEASURE function with increasing rigor proportionate to risk. The RHRR mechanism (Section 7.5) provides a measurable reliability standard for human-AI review processes.

### 8.2 SAFE

*AI systems that are safe do not endanger human life, health, property, or the environment under conditions of normal use, foreseeable misuse, or foreseeable failure.*

| Tier | Implementation |
|---|---|
| 0 | Existing consumer product safety law applies |
| 1 | Safety alignment maintained; content provenance marking |
| 2 | Human confirmation on all consequential actions; rate limiting; circuit breakers; reversibility classification |
| 3 | Human oversight checkpoints; tested shutdown capability; anomaly detection; impact assessment; insurance |
| 4 | Government pre-authorization; kill switch (tested monthly, independent of AI control); real-time monitoring; insurance proportionate to harm potential |

**Relationship to AI RMF:** Safety is the core organizing principle of this Annex. The tier system itself IS the safety framework — it classifies by degree of autonomous action capability and matches safety obligations to risk.

### 8.3 SECURE & RESILIENT

*AI systems that are secure and resilient can withstand unexpected adverse events, disruptions, and attacks, and can maintain confidentiality, integrity, and availability.*

| Tier | Implementation |
|---|---|
| 0 | Existing cybersecurity law and standards apply |
| 1 | Basic security measures for user data handling; input validation |
| 2 | Access controls for all connected systems; input validation and output sanitization; secure action execution; circuit breakers |
| 3 | Adversarial testing; anomaly detection; resilience testing; incident response capability |
| 4 | Independent security audit including penetration testing and adversarial robustness evaluation; AI BOM; real-time security monitoring |

**Relationship to AI RMF:** The cybersecurity requirements at each tier are designed to be consistent with and to supplement existing NIST cybersecurity guidance including the Cybersecurity Framework (CSF), SP 800-53, and the Secure Software Development Framework (SSDF). Deployers at all tiers should additionally reference applicable NIST cybersecurity guidance for their sector.

### 8.4 ACCOUNTABLE & TRANSPARENT

*AI systems that are accountable and transparent provide appropriate information to relevant stakeholders about the system's development, capabilities, limitations, and behavior.*

| Tier | Implementation |
|---|---|
| 0 | Label that AI is present |
| 1 | Disclose AI nature; disclose limitations; complaint mechanism |
| 2 | Disclose all action capabilities; log all consequential actions; incident reporting |
| 3 | Enhanced incident reporting (72 hrs); impact assessment; audit trail |
| 4 | Government authorization; public transparency reports; 24-hr incident reporting; real-time monitoring accessible to regulator |

**Relationship to AI RMF:** This Annex implements the AI RMF GOVERN function through registration (Provider and Deployer), classification attestation (Deployer affidavit), and the tiered transparency requirements. The registration system creates a public accountability infrastructure that does not currently exist for AI products.

### 8.5 EXPLAINABLE & INTERPRETABLE

*AI systems that are explainable and interpretable provide information that helps stakeholders understand the system's outputs, behavior, and decision-making processes.*

| Tier | Implementation |
|---|---|
| 0 | No additional requirement |
| 1 | Users informed system is AI and may produce inaccurate or fabricated outputs |
| 2 | Action logs in human-readable format; users can review what the system did and the basis for each action |
| 3 | Decision rationale documentation for autonomous actions; audit trail sufficient for independent review |
| 4 | Detailed documentation of system behavior; independent interpretability analysis |

**Relationship to AI RMF:** This Annex acknowledges that state-of-the-art large AI models present inherent interpretability challenges. Rather than require full mechanistic interpretability (which is not currently achievable for most large models), this Annex requires escalating levels of *behavioral* explainability — from user-facing disclosures (Tier 1) through audit-ready decision documentation (Tier 3) to independent interpretability analysis (Tier 4). As interpretability methods mature, NIST may strengthen these requirements through rulemaking.

### 8.6 PRIVACY-ENHANCED

*AI systems that are privacy-enhanced protect individuals' privacy and comply with applicable privacy laws throughout the AI lifecycle.*

| Tier | Implementation |
|---|---|
| 0 | Existing privacy law applies |
| 1 | Comply with applicable privacy law; disclose data handling practices to users |
| 2 | PII handling protocols for external actions; data minimization for action execution |
| 3 | Privacy impact assessment; enhanced data protection for autonomous operations |
| 4 | Mandatory independent privacy audit; real-time data flow monitoring |

**Relationship to AI RMF:** This Annex does not replace or supersede existing privacy law (including state privacy statutes, HIPAA, COPPA, FERPA, GLBA, or any future comprehensive federal privacy legislation). The privacy requirements of this Annex are supplementary and are limited to privacy risks specifically created or amplified by AI deployment — particularly the risk that autonomous AI actions (Tiers 2–4) may access, transmit, or expose personal data without adequate human review.

### 8.7 FAIR WITH HARMFUL BIAS MANAGED

*AI systems that are fair and manage harmful bias avoid systematic discrimination and ensure equitable treatment across demographic groups.*

| Tier | Implementation |
|---|---|
| 0 | Existing anti-discrimination law applies |
| 1 | Bias evaluation where system operates in material-effect domains (see Section 7.2); disclose known bias limitations |
| 2 | Bias evaluation for action domains affecting persons in material-effect domains; disparate impact monitoring where feasible |
| 3 | Independent bias audit for deployments operating in material-effect domains; demographic impact analysis where applicable |
| 4 | Mandatory independent bias audit; demographic impact analysis; ongoing fairness monitoring |

**Relationship to AI RMF:** This Annex does not replace or supersede existing anti-discrimination law (including Title VII, ECOA, Fair Housing Act, ADA, ADEA, or state civil rights statutes). The fairness requirements of this Annex supplement existing law by requiring proactive bias evaluation and monitoring scaled to risk tier, with independent audit required at higher tiers. The definition of "material effect" (Section 7.2) is deliberately aligned with the protected decision domains in existing civil rights legislation and is extensible to any future legislatively protected domain.

---

## SECTION 9. PHYSICAL SYSTEMS: THE EMBODIED AI TREE

```
Can it cause serious physical injury or death under 
foreseeable operating conditions? (See Section 7.4)
├── NO → Does it use learned AI for decisions?
│         ├── NO → E-MINIMAL → Tier 0
│         └── YES → E-LOW → Tier 2 minimum
└── YES
    Does it operate in public/uncontrolled environments?
    ├── NO → E-MODERATE → Tier 3 minimum
    └── YES
        Mass harm potential, swarms, or weapons?
        ├── NO → E-SIGNIFICANT → Tier 3 minimum
        └── YES → E-CRITICAL → Tier 4 minimum
```

---

## SECTION 10. DEPLOYMENT MUTABILITY

| Classification | Meaning | When Required |
|---|---|---|
| **MUTABLE** | AI can be updated post-deployment | Default for consumer products |
| **CONTROLLED** | Updates require defined review/approval process | Enterprise, professional domains |
| **ANCHORED** | AI is frozen at certification. No model changes without full re-certification. | Medical devices, vehicle safety, aviation, weapons, critical infrastructure |

Mutable products that receive updates changing their tier must re-classify and re-register in accordance with Section 14 of this Annex.

---

## SECTION 11. DEFENSE AND NATIONAL SECURITY: PARALLEL TRACK

Military AI shares model registration but follows its own deployment classification:

```
Does it only provide information/recommendations?
├── YES → D1 (Decision Support)
└── NO — it takes autonomous action
    Is a human continuously supervising with ability 
    to intervene?
    ├── YES → D2 (Human-Supervised Autonomous)
    └── NO
        Can it independently apply lethal force without 
        per-action human authorization?
        ├── NO → D3 (Semi-Autonomous Critical)
        └── YES → D4 (Fully Autonomous Weapons)
```

D4 requires explicit legislative authorization.

**Note:** The defense track is included for structural completeness. The Agency shall coordinate with the Department of Defense in developing implementing standards for this section, consistent with DoD Directive 3000.09 and applicable DoD AI policy.

---

## SECTION 12. SUPPLY CHAIN SAFETY: MODEL AS COMPONENT

AI models are components. Deployments are finished products. The same model can be a component in thousands of products across thousands of Deployers. This creates supply-chain risk identical to that addressed in automotive and consumer product safety law. This Annex addresses supply chain risk through six principles:

**1. Developer Defect Reporting.** A Provider who discovers a safety defect, vulnerability, or unintended capability in a registered model shall report the discovery to the Agency within 72 hours, regardless of whether the Provider directly deploys the model, consistent with the early warning reporting principles of the TREAD Act (49 USC § 30166(m)).

**2. Common Model Investigation Authority.** The Agency shall have the power to open a common model investigation when incident reports or other information suggest that a safety issue is attributable to a foundational model used across multiple deployments, consistent with NHTSA's common component defect investigation authority.

**3. Model-Level Remediation.** Upon a common model safety finding, the Provider shall notify all known Deployers and provide remediation. For CLOSED models: issue a patch or mitigation. For LIMITED models: notify all vetted parties and issue a patch or mitigation. For OPEN models: publish a safety advisory and recommended mitigations. For OPEN models, the primary remediation obligation rests with Deployers, who chose to use the component and are responsible for their deployment; Provider obligations for OPEN models are limited to public advisory publication. Deployers of CLOSED and LIMITED models shall implement mitigations, cease deployment, or demonstrate non-applicability within 30 days. Consistent with the automotive recall and remedy framework (49 USC § 30118-30120).

**4. Concentration Risk Monitoring.** The Agency shall monitor the deployment registry for concentration patterns where a single model or small number of models underlies a significant share of deployments in any critical sector, and may require enhanced testing, contingency planning, or diversification measures where correlated failure risk is identified.

**5. Component Supplier Participation.** Providers are component suppliers within the meaning of existing product safety law and shall participate in remediation of defects in the model component regardless of the identity of the Deployer, consistent with component supplier obligations established in automotive and consumer product safety law.

**6. AI Bill of Materials (AI BOM).** Tier 4 deployments shall maintain and make available to the Agency an AI Bill of Materials documenting all model components, training data sources (to the extent known), fine-tuning datasets, third-party model dependencies, and software dependencies. The Agency may extend AI BOM requirements to Tier 3 or Tier 2 deployments through rulemaking where the Agency determines that supply chain transparency at those tiers is necessary to address identified safety risks.

**7. Downstream Capability-Change Notification.** A Deployer whose Covered System is made available to downstream Deployers or customers as a service, component, or platform shall notify all known downstream Deployers within 30 days when the Deployer adds, removes, or modifies capabilities that may alter the tier classification of downstream deployments under this Annex, including but not limited to the addition of tool use, function calling, agent scaffolding, external action capability, or access to new resource categories.

---

## SECTION 13. MINIMUM TIER FLOORS

Regardless of the decision tree result in Section 6, the following minimum tier classifications apply:

| Condition | Minimum Tier |
|---|---|
| Model Safety Status is NONE and deployed to end users | Tier 2 |
| Model modified and safety not re-verified, deployed to end users | Tier 2 |
| Model Scale is S4 (Frontier) and deployed to public | Tier 2 |
| Embodied classification E-LOW | Tier 2 |
| Embodied classification E-MODERATE | Tier 3 |
| Embodied classification E-SIGNIFICANT | Tier 3 |
| Embodied classification E-CRITICAL | Tier 4 |
| Uncharacterized collective behavior (Section 7.7) | Tier 4 |
| Novel uncharacterized capabilities (Section 7.8) | Tier 4 |
| Scheduled hazard in Annex B designated with a minimum tier floor | As designated in Annex B |

Where a minimum tier floor applies, the Deployer shall classify the deployment at the minimum tier or the tier produced by the decision tree, whichever is **higher**.

---

## SECTION 14. RE-CLASSIFICATION TRIGGERS

A deployment's tier classification shall be re-evaluated when any of the following occurs:

**(a)** The underlying model receives a major version update;

**(b)** The deployment's action capabilities, connected resources, or operating environment change materially;

**(c)** The platform through which the model is accessed adds capabilities that alter classification-relevant characteristics, including but not limited to tool use, function calling, agent scaffolding, external action capability, or access to new resource categories;

**(d)** The deployment's rate of consequential actions changes relative to the applicable RHRR such that the Tier 2/Tier 3 boundary may have shifted;

**(e)** The deployment adds or removes human oversight controls;

**(f)** The results of any evaluation conducted under Section 7.7 or 7.8 change the system's characterization status;

**(g)** An adverse product event or incident report suggests the deployment may be operating outside its classified tier; or

**(h)** At any interval specified by the Agency by rule.

The obligation to perform re-evaluation, applicable timelines, and consequences for failure to re-classify are established in the body of the Act.

When re-evaluation results in a higher tier classification, the Deployer shall comply with the obligations of the new tier within the timeframe established by the Act. When re-evaluation results in a lower tier classification, the Deployer may reclassify downward upon updating the Deployer affidavit and registration.

---

## SECTION 15. THE FORGE FRAMEWORK — SUMMARY

**What gets classified:** Two things — the model (by the Provider) and the deployment (by the Deployer).

**How models are classified:** Four objective facts — Type, Safety Status, Scale, Distribution.

**How deployments are classified:** A yes/no decision tree producing a tier from 0 to 4. Attested through signed Deployer affidavit.

**What the tiers mean:**

| Tier | One Word | Key Question |
|---|---|---|
| 0 | Exempt | Does it generate novel content or make material decisions? **No.** |
| 1 | Assisted | Can it act outside the chat window? **No.** |
| 2 | Supervised | Does a human confirm every consequential action? **Yes.** |
| 3 | Autonomous | Does it act with significant autonomy? **Yes.** |
| 4 | Exceptional | Does it self-modify, swarm, control critical infrastructure, or exceed characterization? **Yes.** |

**How obligations scale:** More autonomy and action capability = more oversight, transparency, and accountability. All seven NIST AI RMF trustworthiness characteristics are implemented at every tier, with requirements proportionate to risk.

**Who is responsible:** Providers for the model. Deployers for the deployment. Modifiers become manufacturers. AI-as-a-Service providers are Deployers — they build and register the deployment; their customers are end users unless they substantially alter the product. Existing product safety law applies.

**How supply chain risk is managed:** Developer defect reporting, common model investigations, model-level remediation, concentration risk monitoring, AI Bill of Materials, and downstream capability-change notification — modeled on the automotive TREAD Act and recall framework.

**How it handles military AI:** Parallel defense track (D1–D4) sharing the same model registry with defense-specific deployment obligations.

**How it handles physical AI:** Embodied AI decision tree sets minimum tier floors based on injury potential, environment, and mass harm capability.

**How it handles immutable products:** Three mutability classifications (MUTABLE, CONTROLLED, ANCHORED) determine whether and how AI can be updated post-deployment.

**How it handles the future:** Decision tree works for any AI system. Reference Human Review Rate adjusts automatically as human capabilities change. Sub-categories created through rulemaking without amending the law. Open registration categories accept novel model types. Re-classification triggers ensure deployments are re-evaluated when circumstances change.

**How it integrates with NIST standards:** All seven AI RMF trustworthiness characteristics mapped to every tier. Cybersecurity requirements consistent with CSF, SP 800-53, and SSDF. Technical standards, capability benchmarks, RHRR tables, and evaluator accreditation assigned to NIST.

**How it handles AI-as-a-Service:** The entity that builds and configures the deployment is the Deployer, regardless of customer relationship. Platform custody is recognized as a structural safety control. Customers are end users, not Deployers, unless they substantially alter the product.

---

*End of Annex A*

---

**FORGE Framework v2.3 — Annex A is complete.**

Ready for your next direction. Shall I proceed to:
- **Step 2:** Update the bill to match the five-tier system?
- **Step 3:** Rewrite the Section-by-Section?
- **Step 6a:** Begin opposition identification in parallel?