
# DOCUMENT 2.1: THE FORGE FRAMEWORK — WHITE PAPER
*Version 2.1 — Working Draft for Technical Review*
*Prepared by Eugene S. Royal Jr.*

---

# THE FORGE FRAMEWORK
## **F**ramework for **O**versight and **R**egistration of **G**enerative and **E**mbodied AI

### A Product Safety Approach to AI Classification

Imagine an AI brain as an app on an offline phone: it can chat but remains trapped in isolation. Giving it internet access empowers it, though it’s still confined to your device. Next, you attach it to a robot dog on a leash, allowing it to move while you maintain control. Then you place the brain in a human like robot, but you still have a leash. Finally, you unleash that robot to roam autonomously. Using the FORGE framework, we distinguish between the AI "brain" and its "deployment," creating a clear system that applies proven safety laws to regulate AI's evolution without stifling innovation—ensuring that as capability grows, so does our ability to manage risk.

## 1. EXECUTIVE SUMMARY

FORGE is a technical classification framework developed for AI systems, conceived of to serve as an annex to AI product safety legislation. It applies proven and widely accepted product safety principles to AI by classifying two things separately — the AI **model** (by the developer) and the **deployment** (by the deployer) — and assigning obligations proportionate to risk. In this version it is designed to introduce it to the National Institute of Standards and Technology for a preliminary opinion of whether it is useful as a measurable registration and standard. WE hope to incorporate your comments into the framework.

Deployments are classified into five tiers (0–4) using a binary yes/no decision tree that any deployer can self-administer. The tiers are distinguished by a single governing variable: **the degree of autonomous action capability and the presence or absence of meaningful human oversight.**

FORGE does not propose new legal theories. It extends existing product liability doctrine, automotive safety law (TREAD Act), FDA device classification principles, and consumer product safety law to AI products. It includes parallel tracks for embodied AI (physical systems), defense applications, and supply chain safety.

The framework envisions NIST as the body responsible for developing detailed registration sub-categories, technical standards, and the online registration system.

---

## 2. THE PROBLEM

AI systems built on the same foundational model can be deployed as a harmless writing assistant or as an autonomous agent managing critical infrastructure. Current law doesn't distinguish between them. Product safety law, which already governs everything from toasters to automobiles, provides a proven framework for risk-based classification. FORGE applies that logic to AI: classify the product by what it can do and how much human control exists, then match obligations to risk.

---

## 3. CORE PRINCIPLE: TWO THINGS GET CLASSIFIED

FORGE recognizes that AI products have two separable components, each requiring classification:

```
THE MODEL                          THE DEPLOYMENT
(the engine)                       (the vehicle)

Who built it?                      How is it used?
What can it do?                    What can it act on?
How safe was it made?              How much human oversight exists?
How big/capable is it?             Who is affected?
Who can access it?                 Can it be updated?

Developer registers the model.     Deployer registers the deployment.
```

**The same model can appear in multiple deployments at different risk levels.** A general-purpose text model in a chat window is low risk. The same model wrapped in an autonomous agent framework with access to financial systems is high risk. FORGE classifies both correctly.

**If you deploy it, you own it.** Regardless of whether the underlying model was built, bought, licensed, or downloaded for free. This is the Unix/Linux principle: Red Hat is liable for Red Hat Enterprise Linux, not AT&T. Canonical is liable for Ubuntu, not Linus Torvalds. If you distribute it, you are the responsible party.

---

## 4. THE MODEL: FOUR FACTS

Every AI model is described by four facts. The developer attests to these at registration.

### 4.1 TYPE — What does it do?

| Code | Type | Plain Language |
|---|---|---|
| DIG | Digital Content | Generates or analyzes text, images, audio, video, code |
| BIO | Biological/Chemical | Designs or analyzes biological or chemical structures |
| PHY | Physical Control | Controls robots, vehicles, equipment, or physical systems |
| ANA | Analytical | Predicts, classifies, or finds patterns in data |
| SIM | Simulation | Simulates real-world systems |

Plus: **General Purpose** or **Specialized**

Plus: A plain-language description (200 words max) of inputs, outputs, and intended function.

The regulatory authority may add new Type codes through administrative notice when novel model types are registered that do not fit within existing codes.

### 4.2 SAFETY STATUS — How safe was it made?

| Code | Status | Test |
|---|---|---|
| FULL | Fully Evaluated | Safety alignment applied AND published evaluation meeting prescribed standards |
| PARTIAL | Partially Evaluated | Some safety work done but full evaluation not completed or published |
| NONE | Not Evaluated | No post-training safety alignment |

**If anyone modifies the model, it's a new product. They register it themselves under their own safety status.** The original developer's status does not transfer. This is the substantial alteration doctrine applied: the modifier becomes the manufacturer.

### 4.3 SCALE — How big is it?

| Code | Scale | Threshold |
|---|---|---|
| S1 | Standard | < 10 billion parameters or < 10²³ FLOP training compute |
| S2 | Large | 10B–100B parameters or 10²³–10²⁵ FLOP |
| S3 | Very Large | 100B–1T parameters or 10²⁵–10²⁶ FLOP |
| S4 | Frontier | > 1T parameters or > 10²⁶ FLOP |

Scale is a property of the model, not the deployment. It triggers model-level registration requirements. Thresholds updated periodically to reflect technological change.

### 4.4 DISTRIBUTION — Who can deploy it?

| Code | Type | Test |
|---|---|---|
| CLOSED | Closed | Can a third party download and run the model without the developer's permission? **No.** |
| LIMITED | Limited | Available to vetted parties under contractual restrictions. |
| OPEN | Open | Can a third party download and run the model without the developer's permission? **Yes.** |

---

## 5. THE DEPLOYMENT: FIVE TIERS

Every AI deployment is classified into one of five tiers based on a **yes/no decision tree.** No scoring. No judgment calls. Answer the questions, get a tier. Classification is attested through a signed deployer affidavit.

### TIER 0 — DE MINIMIS

**In one sentence:** AI that classifies, filters, or predicts — but doesn't generate true novel content or make consequential decisions about people.

**Examples:** Spam filters. Basic autocomplete. Basic recommendation engines. Simple robotic vacuums.

**How you get here:** The system doesn't generate novel content AND doesn't make decisions that materially affect people's rights or opportunities.

**What's required:** Existing consumer product law applies. Label that AI is present. Exempt from registration.

### TIER 1 — LOWER HAZARD

**In one sentence:** AI that generates novel content but doesn't act on the world — the human is the only agent.

**Examples:** Chatbots. Writing assistants. Image generators. Code suggestion tools. AI tutors.

**How you get here:** The system generates novel content BUT cannot take any action outside the chat or display interface.

**What's required:**
- Disclose it's AI
- Disclose limitations (including hallucination risk)
- Maintain safety alignment
- Content provenance marking where feasible
- Complaint mechanism

### TIER 2 — STANDARD RISK

**In one sentence:** AI that can act on the world — but a human confirms every consequential action.

**Examples:** AI assistants with email/calendar access. Business workflow automation. AI coding tools that execute code. AI systems in healthcare, legal, or financial domains with professional oversight.

**How you get here:** The system CAN take external actions BUT a human confirms each consequential action before it happens.

**What's required:**
- Everything in Tier 1
- Disclose all action capabilities to users
- Human confirmation before every consequential external action
- Log all external actions
- Rate limiting and circuit breakers
- Classify each action as reversible or irreversible
- Enhanced confirmation for irreversible actions
- Incident reporting

### TIER 3 — HIGHER HAZARD

**In one sentence:** AI that acts on the world with significant autonomy between human checkpoints.

**Examples:** Persistent AI agents. Autonomous trading systems. Self-driving cars. Autonomous delivery robots. AI companions with autonomous communication.

**How you get here:** Any ONE of the following is true:

- System initiates actions without a direct user command for each action
- System executes irreversible actions without per-action human confirmation
- System generates its own subgoals
- System has access to resources that could cause serious harm without per-action confirmation
- System acts faster than humans can meaningfully review

**What's required:**
- Everything in Tiers 1 and 2
- Pre-deployment safety evaluation including adversarial testing
- Continuous monitoring with anomaly detection
- Mandatory human oversight checkpoints at defined intervals
- Tested system shutdown capability
- Enhanced incident reporting (72 hours for harm events)
- Impact assessment covering users, third parties, and systemic effects
- Insurance or financial assurance

### TIER 4 — EXCEPTIONAL HAZARD

**In one sentence:** AI that self-modifies, coordinates as a swarm, controls critical infrastructure, or does things its creators don't fully understand.

**Examples:** Multi-agent systems with emergent behavior. Self-modifying AI. AI controlling power grids or financial market infrastructure. Autonomous drone swarms. AI with novel uncharacterized capabilities.

**How you get here:** Any ONE of the following is true:

- Multiple AI agents interacting with uncharacterized collective behavior
- System can modify its own model, safety constraints, or capabilities
- System pursues open-ended self-generated goals without bounded constraints
- System controls critical national infrastructure
- System controls physical systems with mass harm potential
- System has novel capabilities its developer cannot fully characterize

**What's required:**
- Everything in Tiers 1, 2, and 3
- **Pre-deployment government authorization** (cannot deploy without approval)
- Mandatory independent third-party safety audit
- Kill switch — tested monthly, independent of AI control
- Real-time monitoring accessible to regulator
- Maximum incident reporting (24 hours)
- Public transparency reports
- Insurance proportionate to potential harm
- Authorization expires and must be renewed
- Ongoing independent red-teaming

---

## 6. THE DECISION TREE

```
Does the system use learned AI model parameters?
├── NO → Not in scope. Stop.
└── YES
    Does it generate novel content?
    ├── NO → Does it make decisions affecting people's 
    │         rights or opportunities?
    │         ├── NO → TIER 0
    │         └── YES → TIER 1+
    └── YES
        Can it take external actions?
        ├── NO → TIER 1
        └── YES
            Can it do ANY of these without per-action 
            human confirmation?
            • Initiate actions on its own
            • Execute irreversible actions
            • Generate its own subgoals
            • Access seriously harmful resources
            • Act faster than humans can review
            ├── NONE of these → TIER 2
            └── ANY of these → 
                Does it do ANY of these?
                • Multiple agents, uncharacterized behavior
                • Self-modify its own AI
                • Pursue open-ended self-set goals
                • Control critical infrastructure
                • Control physical systems with mass harm 
                  potential
                • Have uncharacterized novel capabilities
                ├── NONE of these → TIER 3
                └── ANY of these → TIER 4

---

## 7. KEY DEFINITION: NOVEL CONTENT

For purposes of this framework, a system **generates novel content** when it produces output that:

**(a)** Is not a verbatim reproduction of data present in the system's training set or input;

**(b)** Is not solely the result of mechanical operations on input data (sorting, filtering, arithmetic, reformatting, lookup, or extraction); AND

**(c)** Could reasonably be attributed to a human author, creator, analyst, or decision-maker if the system's involvement were not disclosed.

A system does not generate novel content merely because it selects, ranks, or rearranges pre-existing content, unless the selection, ranking, or arrangement itself constitutes an original analytical or creative output meeting criterion (c).

---

## 8. PHYSICAL SYSTEMS (dog and robot): THE EMBODIED AI TREE

```
Can it cause serious physical injury or death?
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

## 9. DEPLOYMENT MUTABILITY

| Classification | Meaning | When Required |
|---|---|---|
| **MUTABLE** | AI can be updated post-deployment | Default for consumer products |
| **CONTROLLED** | Updates require defined review/approval process | Enterprise, professional domains |
| **ANCHORED** | AI is frozen at certification. No model changes without full re-certification. | Medical devices, vehicle safety, aviation, weapons, critical infrastructure |

Mutable products that receive updates changing their tier must re-classify and re-register.

---

## 10. DEFENSE AND NATIONAL SECURITY: PARALLEL TRACK

Military AI shares model registration but follows its own deployment classification:

```
Does it only provide information/recommendations?
├── YES → D1 (Decision Support)
└── NO — it takes autonomous action
    Is a human continuously supervising with 
    ability to intervene?
    ├── YES → D2 (Human-Supervised Autonomous)
    └── NO
        Can it independently apply lethal force 
        without per-action human authorization?
        ├── NO → D3 (Semi-Autonomous Critical)
        └── YES → D4 (Fully Autonomous Weapons)
```

D4 requires explicit legislative authorization.

---

## 11. SUPPLY CHAIN SAFETY: MODEL AS COMPONENT

AI models are components. Deployments are finished products. The same model can be a component in thousands of products across thousands of deployers. This creates supply-chain risk identical to that addressed in automotive and consumer product safety law. FORGE addresses this through five principles:

**1. Developer Defect Reporting.** A model developer who discovers a safety defect, vulnerability, or unintended capability in a registered model shall report the discovery to the regulatory authority within 72 hours, regardless of whether the developer directly deploys the model, consistent with the early warning reporting principles of the TREAD Act (49 USC § 30166(m)).

**2. Common Model Investigation Authority.** The regulatory authority shall have the power to open a common model investigation when incident reports or other information suggest that a safety issue is attributable to a foundational model used across multiple deployments, consistent with NHTSA's common component defect investigation authority.

**3. Model-Level Remediation.** Upon a common model safety finding, the model developer shall notify all known deployers and provide remediation. For closed models: issue a patch or mitigation. For open models: publish a safety advisory and recommended mitigations. Deployers shall implement mitigations, cease deployment, or demonstrate non-applicability within 30 days. Consistent with the automotive recall and remedy framework (49 USC § 30118-30120).

**4. Concentration Risk Monitoring.** The regulatory authority shall monitor the deployment registry for concentration patterns where a single model or small number of models underlies a significant share of deployments in any critical sector, and may require enhanced testing, contingency planning, or diversification measures where correlated failure risk is identified.

**5. Component Supplier Participation.** Model developers are component suppliers within the meaning of existing product safety law and shall participate in remediation of defects in the model component regardless of the identity of the deployer, consistent with component supplier obligations established in automotive and consumer product safety law.

---

## 12. LIABILITY

FORGE applies existing product safety law — not new legal theories:

| Situation | Who Is Responsible | Legal Basis |
|---|---|---|
| Model has defect as shipped | Developer | Standard product liability |
| Third party modifies model, harm from modification | Modifier (becomes manufacturer) | Substantial alteration doctrine |
| Developer prohibits military use, enforces it | Developer shielded | Misuse doctrine |
| Developer permits or ignores military use | Developer liable as component supplier | Component supplier liability |
| Developer actively partners with military | Developer jointly liable | Joint liability |
| Anyone strips safety alignment from FULL model for deployment | **Prohibited** | Analogous to 49 USC § 30122 |
| Deployer wraps model in scaffolding that elevates tier | Deployer bears higher-tier obligations | Deployer is manufacturer of composite product |
| Safety defect discovered in model used across deployments | Developer must report and remediate | TREAD Act principles |

---

## 13. MINIMUM TIER FLOORS

Regardless of decision tree result, these minimums apply:

| Condition | Minimum Tier |
|---|---|
| Model Safety Status is NONE and deployed to end users | Tier 2 |
| Model modified and safety not re-verified, deployed to end users | Tier 2 |
| Model Scale is S4 (Frontier) and deployed to public | Tier 2 |
| Embodied classification E-MODERATE or higher | Tier 3 or 4 per Embodied AI tree |

---

## 14. REGISTRATION

### Multi-Product Registration

A deployer may group multiple products into a single registration at each tier level. Each tier level requires a separate registration. Products within a grouped registration must share the same tier classification. When a product's tier classification changes, it moves to the appropriate tier-level registration.

### Multi-Component Products

Where a product incorporates multiple AI components with different tier classifications, the deployer shall register the product at the tier of its highest-classified component.

### Transition for Existing Products

AI systems deployed prior to the operative date of (Approved legislation) are grandfathered from registration requirements until the deployer modifies, updates, or adds AI capabilities to the system, at which point the system shall be registered and classified as a new deployment under this Act; provided that all AI systems, regardless of modification, shall be registered no later than 48 months after the operative date; and provided further that Tier 0 systems are exempt from registration at all times, subject only to labeling requirements and existing applicable law.

---

## 15. THE FORGE FRAMEWORK IN ONE PAGE

**What gets classified:** Two things — the model (by the developer) and the deployment (by the deployer).

**How models are classified:** Four objective facts — Type, Safety Status, Scale, Distribution.

**How deployments are classified:** A yes/no decision tree producing a tier from 0 to 4. **Attested through signed deployer affidavit.**

**What the tiers mean:**

| Tier | One Word | Key Question |
|---|---|---|
| 0 | Exempt | Does it generate novel content or make consequential decisions? **No.** |
| 1 | Assisted | Can it act outside the chat window? **No.** |
| 2 | Supervised | Does a human confirm every consequential action? **Yes.** |
| 3 | Autonomous | Does it act with significant autonomy? **Yes.** |
| 4 | Exceptional | Does it self-modify, swarm, control critical infrastructure, or exceed characterization? **Yes.** |

**How obligations scale:** More autonomy and action capability = more oversight, transparency, and accountability.

**Who is responsible:** Developers for the model. Deployers for the deployment. Modifiers become manufacturers. Existing product safety law applies.

**How supply chain risk is managed:** Developer defect reporting, common model investigations, model-level remediation, and concentration risk monitoring — modeled on the automotive TREAD Act and recall framework.

**How it handles military AI:** Parallel defense track (D1–D4) sharing the same model registry with defense-specific deployment obligations.

**How it handles physical AI:** Embodied AI decision tree sets minimum tier floors based on injury potential, environment, and mass harm capability.

**How it handles immutable products:** Three mutability classifications (MUTABLE, CONTROLLED, ANCHORED) determine whether and how AI can be updated post-deployment.

**How it handles existing products:** Grandfathered until modified. 48-month backstop. Tier 0 exempt from registration entirely.

**How it handles the future:** Decision tree works for any AI system. Sub-categories created through rulemaking without amending the law. Open registration categories accept novel model types.

---

*THE FORGE FRAMEWORK — Version 2.1*
*For Technical Review*
*[04/02/2026]*
*Contact: Eugene S. Royal Jr.  — lee.royal@gmail.com 469-404-1862

---

*Both documents ready. Go. — Claude*
---

*THE FORGE FRAMEWORK — Version 2.0*
*For Technical Review*
*[Date]*
*Contact: [Eugene Royal — contact information]*

---

*Both documents ready. Go. — Claude*