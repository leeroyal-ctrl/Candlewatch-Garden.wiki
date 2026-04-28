## B-1.1.4. Subordination to Act and Annex B
This Annex shall be construed in accordance with Annex B. In the event of any conflict, the body of this Act and Annex B shall control as provided in Annex B.

## B-1.1.5. No independent creation of obligations
This Annex provides the technical and operational methodology for classification. It shall not be construed to create independently enforceable obligations beyond those authorized by the body of this Act and Annex B.

---

## B-1.2. Core Structure of the FORGE Framework

### B-1.2.1. Dual classification principle
For purposes of classification under Annex B, two related but distinct objects shall be evaluated:

(a) the **model**, meaning the underlying AI model or materially modified model component; and  
(b) the **deployment**, meaning the system as released, integrated, configured, or maintained for actual use.

### B-1.2.2. Distinct functions of model and deployment classification
Model characterization identifies baseline properties of the underlying AI product, including type, safety status, scale, and distribution status. Deployment classification identifies the hazard-relevant characteristics of the system as used, including operational autonomy, capacity for consequential action, access to harmful resources, persistence, human oversight, mutability, and deployment context.

### B-1.2.3. Same model, different deployments
The same underlying model may be incorporated into multiple deployments with different hazard classifications. Model characterization shall not by itself determine deployment tier where deployment-specific features materially affect hazard level.

### B-1.2.4. Responsibility for deployment classification
A person who deploys, distributes, integrates, configures, or maintains a Covered System in commerce or in an operational environment subject to this Act shall be responsible for accurate deployment classification, regardless of whether the underlying model was developed internally, licensed, purchased, downloaded, or otherwise obtained from another party.

### B-1.2.5. Substantial alteration and modified models
Where a person materially modifies a model, including by fine-tuning, retraining, safety-constraint removal, capability extension, tool integration materially affecting capability, or other substantial alteration recognized under this Act or applicable technical guidance, the modified system may be treated as a new or separately characterizable model for purposes of this Annex.

---

## B-1.3. General Rules of Classification

### B-1.3.1. Product-based and operational construction
Classification shall be based on the actual and reasonably foreseeable operational characteristics of the Covered System, rather than solely on labels, marketing claims, or self-description.

### B-1.3.2. Totality of operational circumstances
In applying this Annex, the classifier may consider the totality of the circumstances, including:
(a) instrumental capabilities and connected systems;  
(b) available permissions and interfaces;  
(c) persistence across sessions;  
(d) degree and quality of human oversight;  
(e) rate and scale of action;  
(f) reversibility of action;  
(g) access to harmful resources;  
(h) deployment context; and  
(i) reasonably foreseeable misuse or failure modes.

### B-1.3.3. Anti-evasion rule
A Covered System shall not avoid proper classification merely because hazard-relevant functionality is distributed across modules, wrappers, subprocesses, agents, interfaces, sessions, customers, or technical layers, where the product or deployment reasonably functions as an integrated system.

### B-1.3.4. Classification by highest applicable trigger
Where more than one tier or trigger could apply, the Covered System shall be classified at the highest applicable tier produced by this Annex unless otherwise expressly provided by the Act or Annex B.

### B-1.3.5. Evidence and attestation
Classification under this Annex may be supported by developer registration materials, deployer affidavits, technical documentation, testing records, evaluation results, incident history, access configuration, system design documents, and other competent evidence recognized by the Agency.

---

## B-1.4. Model Characterization

### B-1.4.1. General
Each model subject to characterization under this Annex shall be described, at minimum, by the following attributes:
(a) Type;  
(b) Safety Status;  
(c) Scale; and  
(d) Distribution.

### B-1.4.2. Type
#### (a) Type codes
A model shall be assigned one or more applicable Type codes from the following categories:

1. **DIG — Digital Content**  
A model that generates, transforms, or analyzes text, images, audio, video, code, or similar digital content.

2. **BIO — Biological/Chemical**  
A model that designs, predicts, optimizes, or analyzes biological, chemical, biochemical, or related structures, compounds, processes, or materials.

3. **PHY — Physical Control**  
A model that controls, directs, assists, or materially influences robots, vehicles, industrial systems, equipment, actuators, or other physical systems.

4. **ANA — Analytical**  
A model that predicts, classifies, scores, ranks, detects, or identifies patterns in data.

5. **SIM — Simulation**  
A model that simulates real-world systems, environments, interactions, or processes.

#### (b) General-purpose or specialized designation
A model shall be identified as **General Purpose** or **Specialized** based on whether it is designed for broad cross-domain use or for bounded domain-specific use.

#### (c) Multiple Type codes
A model whose capabilities span more than one category shall be assigned all applicable Type codes.

#### (d) Plain-language functional description
The developer or responsible registering party shall provide a concise plain-language description of the model’s intended function, principal inputs, principal outputs, and known operational boundaries.

#### (e) Administrative updates
The Agency may, consistent with Annex B and applicable law, add, refine, merge, subdivide, or otherwise maintain Type codes by technical update, notice, or rule where necessary to address new model categories or technological change.

### B-1.4.3. Safety Status
Each model shall be assigned a Safety Status code as follows:

(a) **FULL — Fully Evaluated**  
Safety alignment or equivalent safety controls have been applied, and a documented evaluation meeting applicable standards recognized under this Act has been completed.

(b) **PARTIAL — Partially Evaluated**  
Some safety work, alignment work, or evaluation has been conducted, but full documented evaluation meeting applicable standards has not been completed.

(c) **NONE — Not Evaluated**  
No meaningful post-training safety alignment, equivalent safety control process, or documented evaluation has been conducted.

### B-1.4.4. Scale
#### (a) Scale codes
Each model shall be assigned a Scale code as follows:

1. **S1 — Standard**  
Less than 10 billion parameters or less than 10^23 FLOP of training compute.

2. **S2 — Large**  
10 billion to 100 billion parameters or 10^23 to 10^25 FLOP of training compute.

3. **S3 — Very Large**  
More than 100 billion and up to 1 trillion parameters or 10^25 to 10^26 FLOP of training compute.

4. **S4 — Frontier**  
More than 1 trillion parameters or more than 10^26 FLOP of training compute.

#### (b) Alternative evidence
Where parameter count is not a reliable indicator due to architecture, sparsity, mixture-of-experts design, distillation, or other technical reasons, the Agency may rely on training compute, benchmarked capability, or other technically justified evidence recognized under this Act.

#### (c) Periodic maintenance
Scale thresholds may be updated by lawful technical or rulemaking processes consistent with Annex B where necessary to reflect technological change.

#### (d) Capability override
Regardless of parameter count or reported compute, a model may be classified upward where standardized capability evaluation recognized under this Act demonstrates performance equivalent to a higher scale category. A model achieving S4-equivalent performance on benchmark suites recognized by the Agency may be classified as S4 notwithstanding lower reported parameters or compute.

### B-1.4.5. Distribution
Each model shall be assigned a Distribution code as follows:

(a) **CLOSED**  
A third party cannot lawfully obtain and independently run the model without the permission of the developer or authorized controller.

(b) **LIMITED**  
The model is made available to vetted or bounded parties under contractual, technical, institutional, or similar restrictions.

(c) **OPEN**  
A third party can lawfully obtain and independently run the model without the permission of the developer or authorized controller.

### B-1.4.6. Modified models and substantial alteration
A material modification to a model may require separate characterization under this Annex. For purposes of this Annex, material modification may include:
(a) retraining or fine-tuning that materially changes capability or behavior;  
(b) removal, circumvention, or degradation of safety controls;  
(c) integration of instrumental capabilities, memory, or external systems in a manner that materially expands hazard-relevant capability;  
(d) model merging, distillation, compression, or architectural alteration materially affecting capability; or  
(e) other substantial alteration recognized by the Agency.

The party responsible for such material modification may be treated as the responsible developer or registrant for the modified model for purposes of characterization under this Annex.

---

## B-1.5. Deployment Classification Decision Procedure

### B-1.5.1. General
Each Covered System deployment shall be assigned a single deployment tier under this Annex through the decision procedure set forth in this Section, subject to any higher minimum classification floor imposed elsewhere in this Annex.

### B-1.5.2. Step 1: AI model scope
If the system does not use learned AI model parameters or other covered model mechanisms within the meaning of this Act, the system is not classified under this Annex unless otherwise expressly provided.

### B-1.5.3. Step 2: Novel content inquiry
If the system uses covered model mechanisms, determine whether it generates novel content within the meaning of Section B-1.8.1.

### B-1.5.4. Step 3: Material-effect decision inquiry for non-novel-output systems
If the system does not generate novel content, determine whether it makes or materially determines decisions having a material effect on a person within the meaning of Section B-1.8.2.

(a) If no, the system shall be classified as **Tier 0**, unless another provision of this Annex imposes a higher floor.  
(b) If yes, proceed to the consequential-action inquiry in Section B-1.5.5.

### B-1.5.5. Step 4: Consequential-action inquiry
Determine whether the system can take consequential actions within the meaning of Section B-1.8.3.

(a) If no, the system shall be classified as **Tier 1**, unless another provision of this Annex imposes a higher floor.  
(b) If yes, proceed to the autonomy and enhanced-trigger inquiry in Section B-1.5.6.

### B-1.5.6. Step 5: Autonomy and enhanced-trigger inquiry
Determine whether the system can do any of the following without per-action human confirmation:

(a) initiate consequential actions without a direct user command for each such action;  
(b) execute irreversible consequential actions without per-action human confirmation;  
(c) generate or adopt its own subgoals for consequential action;  
(d) access seriously harmful resources without supervised control within the meaning of Section B-1.8.6; or  
(e) operate at a consequential-action rate exceeding the applicable Reference Human Review Rate under Section B-1.8.5.

If none of subparagraphs (a) through (e) applies, the system shall be classified as **Tier 2**, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (e) applies, proceed to Section B-1.5.7.

### B-1.5.7. Step 6: Exceptional-hazard inquiry
Determine whether the system does any of the following:

(a) operates as a multi-agent system exhibiting uncharacterized collective behavior within the meaning of Section B-1.8.7;  
(b) modifies its own model, safety constraints, or hazard-relevant capabilities;  
(c) pursues open-ended self-generated goals without bounded constraints sufficient to keep operation within documented limits;  
(d) controls critical infrastructure or infrastructure-class systems recognized under this Act or applicable law;  
(e) controls physical systems with mass-harm potential; or  
(f) exhibits novel uncharacterized capabilities within the meaning of Section B-1.8.8.

If none of subparagraphs (a) through (f) applies, the system shall be classified as **Tier 3**, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (f) applies, the system shall be classified as **Tier 4**.

### B-1.5.8. Highest-tier rule and floors
A deployment shall be assigned the highest tier required by:
(a) the decision procedure in this Section;  
(b) any embodied-system floor under Section B-1.9;  
(c) any mutability or update-trigger rule under Section B-1.10;  
(d) any Agency reclassification authorized by this Act; or  
(e) any other applicable provision of this Act or Annex B.

---

## B-1.6. Deployment Tiers

### B-1.6.1. General
Deployment tiers under this Annex represent increasing hazard significance as a function of autonomy, operational reach, access, persistence, action capability, and risk of harm under actual or reasonably foreseeable conditions of use.

### B-1.6.2. Tier 0 — De Minimis
A Covered System deployment is Tier 0 where:
(a) it uses covered model mechanisms;  
(b) it does not generate novel content; and  
(c) it does not make or materially determine decisions having a material effect on a person.



Tier 0 generally includes systems limited to classification, filtering, ranking, recommendation, prediction, or similar bounded operations that do not independently create novel output and do not produce material-effect determinations about persons.

### B-1.6.3. Tier 1 — Lower Hazard
A Covered System deployment is Tier 1 where:
(a) it generates novel content;  
(b) it cannot take consequential action; and  
(c) no higher tier or classification floor applies.

Tier 1 generally includes systems in which the human user remains the sole actor outside the user session and the system’s outputs do not by themselves alter external systems, records, legal relations, or third-party communications.

### B-1.6.4. Tier 2 — Standard Risk
A Covered System deployment is Tier 2 where:
(a) it can take consequential action;  
(b) each consequential action is subject to meaningful per-action human confirmation before execution;  
(c) none of the Tier 3 or Tier 4 triggers in Section B-1.5.6 or B-1.5.7 is met; and  
(d) no higher tier or classification floor applies.

Tier 2 reflects systems that can act on the world but remain operationally constrained by meaningful human review and authorization for each consequential action.

### B-1.6.5. Tier 3 — Higher Hazard
A Covered System deployment is Tier 3 where:
(a) one or more Tier 3 triggers in Section B-1.5.6 is met;  
(b) no Tier 4 trigger in Section B-1.5.7 is met; and  
(c) no higher classification floor applies.

Tier 3 reflects systems capable of consequential action with significant autonomy between human checkpoints, including systems whose rate, persistence, initiative, or resource access reduces the practical sufficiency of per-action human control.

### B-1.6.6. Tier 4 — Exceptional Hazard
A Covered System deployment is Tier 4 where one or more exceptional-hazard triggers in Section B-1.5.7 is met, or where another provision of this Annex or the Act requires classification at Tier 4.

Tier 4 reflects systems whose behavior, self-modification capacity, collective interaction, infrastructure control, physical-harm potential, or uncharacterized capabilities present exceptional hazard significance under this Act.

---

## B-1.7. Classification Indicators and Conformity Expectations

### B-1.7.1. General
This Section sets forth classification indicators and conformity expectations associated with each tier for purposes of supporting consistent classification, evidentiary review, and threshold interpretation under Annex B. This Section shall not be construed to create independently enforceable duties beyond those authorized by the Act or Annex B.

### B-1.7.2. Tier 0 indicators
Relevant indicators for Tier 0 may include:
(a) absence of novel content generation;  
(b) absence of consequential action capability;  
(c) bounded recommendation, filtering, detection, or ranking functions;  
(d) no material-effect decision regarding a person; and  
(e) ordinary product-quality, product-safety, cybersecurity, privacy, and anti-discrimination requirements arising under otherwise applicable law.

### B-1.7.3. Tier 1 indicators
Relevant indicators for Tier 1 may include:
(a) generation of novel content;  
(b) no capability to take consequential action outside the user’s active session;  
(c) user-facing disclosure that AI is present;  
(d) disclosure of known limitations, including hallucination, fabrication, or similar reliability limitations where applicable;  
(e) maintenance of baseline safety controls or safety alignment;  
(f) content provenance marking where technically feasible;  
(g) user complaint or issue-reporting mechanism; and  
(h) disclosure of data handling practices and known bias limitations where the system is used in material-effect domains.

### B-1.7.4. Tier 2 indicators
Relevant indicators for Tier 2 may include:
(a) disclosure of action capabilities;  
(b) meaningful per-action human confirmation before each consequential action;  
(c) human-readable logging of consequential actions sufficient for later review;  
(d) rate limiting, circuit breakers, or comparable operational constraints;  
(e) classification of consequential actions as reversible or irreversible;  
(f) enhanced confirmation or equivalent control for irreversible actions;  
(g) incident reporting and retention of relevant records;  
(h) access controls for connected systems and resources;  
(i) input validation, output sanitization, and secure execution for external action interfaces;  
(j) deployer-administered classification self-test or equivalent internal classification record; and  
(k) bias evaluation or monitoring where action domains materially affect persons.

### B-1.7.5. Tier 3 indicators
Relevant indicators for Tier 3 may include:
(a) pre-deployment safety evaluation, including adversarial or abuse-case testing appropriate to system capability;  
(b) continuous or periodic monitoring for anomaly, drift, or reliability degradation;  
(c) mandatory human oversight checkpoints at defined intervals;  
(d) tested shutdown or safe-state transition capability;  
(e) enhanced incident reporting for harm events;  
(f) impact assessment covering users, third parties, and systemic effects as applicable;  
(g) insurance, bonding, or other financial assurance where required by the Act or Annex B;  
(h) decision-rationale documentation or audit trail for autonomous actions sufficient for independent review;  
(i) enhanced privacy assessment or controls for autonomous operations; and  
(j) independent bias audit or equivalent review where operating in material-effect domains.

### B-1.7.6. Tier 4 indicators
Relevant indicators for Tier 4 may include:
(a) pre-deployment authorization where required by the Act or Annex B;  
(b) independent third-party safety audit;  
(c) kill switch or equivalent independent override capability tested at regular intervals;  
(d) real-time or regulator-accessible monitoring where required by law;  
(e) maximum incident reporting timelines for severe events;  
(f) public transparency reporting where required;  
(g) heightened financial assurance proportionate to potential harm;  
(h) authorization renewal or periodic recertification where required;  
(i) ongoing independent red-teaming;  
(j) detailed behavior documentation sufficient for interpretability or independent review;  
(k) independent privacy and bias audit where applicable;  
(l) ongoing fairness monitoring where applicable;  
(m) AI bill of materials or equivalent component disclosure where required; and  
(n) independent security audit, penetration testing, and adversarial robustness evaluation.

---

## B-1.8. Classification-Critical Definitions and Threshold Rules

### B-1.8.1. Novel Content
A system generates **novel content** where it produces output that:

(a) is not a verbatim reproduction of data present in the system’s training set or current input;  
(b) is not solely the result of mechanical operations such as sorting, filtering, arithmetic, reformatting, lookup, extraction, or similarly bounded transformation; and  
(c) could reasonably be attributed to a human author, creator, analyst, or decision-maker if the system’s involvement were not disclosed.

A system does not generate novel content solely because it selects, ranks, or rearranges pre-existing content, unless the resulting selection, ranking, arrangement, synthesis, or explanation itself constitutes an original analytical or creative output meeting subparagraph (c).

Where a system uses a generative model architecture to produce its primary outputs, there shall be a rebuttable presumption that the system generates novel content.

### B-1.8.2. Material Effect
An effect is **material** where it alters, restricts, determines, or materially influences a person’s access to employment, credit, housing, insurance, education, healthcare, government benefits, legal rights, physical liberty, or another domain protected by applicable law or designated under this Act.

### B-1.8.3. Consequential Action
An action is **consequential** where it:
(a) creates, modifies, or terminates an obligation;  
(b) transmits data or communications to a third party; or  
(c) alters a system, account, environment, or record beyond the user’s active session.

A system output confined to a user’s active session is not consequential action solely by reason of being displayed to the user, absent execution or external effect.

### B-1.8.4. Serious Physical Injury or Death
For purposes of this Annex, **serious physical injury or death** means death, or bodily injury involving:
(a) a substantial risk of death;  
(b) extreme physical pain;  
(c) protracted and obvious disfigurement; or  
(d) protracted loss or impairment of the function of a bodily member, organ, or mental faculty;

under foreseeable operating conditions, including normal use, reasonably foreseeable misuse, and reasonably foreseeable failure modes.

### B-1.8.5. Reference Human Review Rate
#### (a) General rule
A system exceeds the capacity for meaningful human review where its consequential-action rate exceeds the **Reference Human Review Rate** for the applicable action category.

#### (b) Definition
Reference Human Review Rate or **RHRR** means the number of consequential actions per hour that a qualified human operator, using the best commercially available review tools recognized for the relevant action category, can evaluate for correctness, appropriateness, and authorization while maintaining an error rate below the threshold specified by Agency-recognized technical guidance.

#### (c) Category specificity and updates
RHRR values shall be category-specific and may be maintained, updated, or published by the Agency, including through consultation with NIST or other appropriate technical bodies.

#### (d) Measurable evaluation
RHRR may be evaluated by testing system output queues, action streams, or operational workloads against qualified human review under representative conditions recognized by the Agency.

#### (e) Reclassification relevance
Where improved review tools or materially changed system design restore meaningful human review below the applicable threshold, the system may be re-evaluated for possible downward reclassification, subject to the Act and Annex B.

### B-1.8.6. Seriously Harmful Resources
A resource is **seriously harmful** where unauthorized, erroneous, or uncontrolled AI access to that resource could foreseeably result in serious physical injury, death, or significant harm in one or more of the following categories:

(a) **H-FIN** — financial assets, trading systems, payment authorization systems, or similar instruments above thresholds recognized by rule or guidance;  
(b) **H-PII** — personal data at scale, including health, biometric, or similarly sensitive data, or datasets covering thresholds of individuals recognized by rule or guidance;  
(c) **H-PHY** — physical actuators, robotics, industrial equipment, vehicle controls, building-control systems, or similar physical-control infrastructure;  
(d) **H-INFRA** — critical infrastructure systems, including energy, water, telecommunications, transportation, or financial-market infrastructure;  
(e) **H-WEAP** — weapons systems, hazardous materials systems, CBRN-related systems, or hazardous industrial controls;  
(f) **H-AUTH** — identity, authentication, credential, access-control, impersonation, or authorization systems; and  
(g) **H-LEGAL** — systems capable of filing legal documents, altering legal status, initiating or terminating contracts, or otherwise materially affecting legal rights or obligations.

If a system has unsupervised access to one or more seriously harmful resources, the seriously harmful resources trigger is met for purposes of Tier 3 analysis under Section B-1.5.6.

The Agency may add, refine, or subdivide resource categories by lawful technical update or rule consistent with Annex B.

### B-1.8.7. Uncharacterized Collective Behavior
Collective behavior of a multi-agent system is **uncharacterized** where:

(a) observed outputs, actions, or interaction patterns deviate from the system’s Behavioral Specification Document by more than one standard deviation on any metric in a standardized evaluation suite of not fewer than 1,000 representative scenarios; or  
(b) the system produces emergent behaviors not predictable from the documented specifications of individual agents, and such behaviors have not been documented, tested, and bounded.

For purposes of this Section:

1. A **Behavioral Specification Document** or **BSD** means documentation describing expected collective behaviors, interaction patterns, output ranges, and measurable system metrics.  
2. The evaluation suite shall include adversarial and edge-case scenarios in a proportion sufficient to test system boundaries, and in no event less than ten percent of the suite unless otherwise specified by Agency technical guidance.  
3. A deviation of less than 0.5 standard deviation shall ordinarily be treated as characterized; a deviation from 0.5 to 1.0 standard deviation shall ordinarily require monitoring and investigation; and a deviation exceeding 1.0 standard deviation shall constitute an uncharacterized collective behavior trigger unless rebutted under Agency-recognized methodology.  
4. Recharacterization may occur upon documented update of the BSD, retesting, and demonstration that deviation falls below the recognized threshold.  
5. Evaluation shall occur at intervals specified by Agency guidance and upon material change to any relevant agent, controller, or interaction architecture.

### B-1.8.8. Novel Uncharacterized Capabilities
A model or deployment exhibits **novel uncharacterized capabilities** where significant capabilities are identified that the responsible developer or deployer cannot adequately explain, reliably reproduce, or bound.

#### (a) Significance inquiry
A capability may be treated as significant where:
1. it involves access to or use of seriously harmful resources;  
2. it could foreseeably be exploited to cause harm to persons, property, legal rights, or protected systems; or  
3. it represents a qualitatively new capability class not documented for prior model versions or disclosed system functions.

#### (b) Characterization inquiry
A significant undocumented capability shall be treated as novel and uncharacterized where one or more of the following applies:
1. the responsible party cannot adequately explain the mechanism by which the capability arises;  
2. the responsible party cannot reliably reproduce the capability under controlled conditions; or  
3. the responsible party cannot define and demonstrate operational bounds on the capability, including activation conditions, scope of effect, and conditions of non-activation.

#### (c) Capability disclosure documentation
Where required by this Act, Annex B, or Agency guidance, the responsible developer or deployer shall maintain capability disclosure documentation sufficient to identify disclosed capabilities, known boundaries, evaluation methods, and material findings.

#### (d) Self-declared uncharacterized capability
Where the responsible party affirmatively acknowledges that a significant capability exists whose mechanism or boundaries cannot be explained or bounded, that acknowledgment may constitute sufficient basis for Tier 4 classification.

#### (e) Evaluation support
The Agency may recognize benchmark suites, red-team protocols, independent evaluator standards, or other technical methodologies for identifying and assessing novel uncharacterized capabilities, including methodologies differentiated by scale class.

---

## B-1.9. Special Rule for Embodied or Physical Systems

### B-1.9.1. General
Where a Covered System is embodied in, controls, or materially influences a physical system, robot, vehicle, industrial process, or other system capable of direct physical-world effect, this Section establishes minimum deployment-tier floors.

### B-1.9.2. No serious physical injury or death risk
If the embodied or physical system cannot foreseeably cause serious physical injury or death under foreseeable operating conditions:

(a) if it does not use covered learned AI for decisions, it may be classified no higher than otherwise required under the general decision procedure;  
(b) if it does use covered learned AI for decisions, the deployment shall be classified no lower than **Tier 2**.

### B-1.9.3. Serious physical injury or death risk present
If the embodied or physical system can foreseeably cause serious physical injury or death under foreseeable operating conditions:

(a) where it operates only in bounded, controlled, or non-public environments, the deployment shall be classified no lower than **Tier 3**;  
(b) where it operates in public or uncontrolled environments, the deployment shall be classified no lower than **Tier 3**; and  
(c) where it has mass-harm potential, swarm capability, weaponization capacity, or similar exceptional physical hazard characteristics, the deployment shall be classified **Tier 4**.

### B-1.9.4. Interaction with general decision procedure
This Section establishes minimum floors only. If the general decision procedure or another provision of this Annex yields a higher tier, the higher tier shall control.

---

## B-1.10. Deployment Mutability

### B-1.10.1. General
Each deployment may be designated, where relevant under this Act or Annex B, according to post-deployment mutability.

### B-1.10.2. Mutability classifications
(a) **MUTABLE** — the AI system may be updated post-deployment without formal pre-approval beyond processes otherwise required by law or policy.  
(b) **CONTROLLED** — updates are subject to a defined review, approval, or change-management process.  
(c) **ANCHORED** — the model or hazard-relevant AI component is frozen for certification or approval purposes, and model changes require re-evaluation, re-certification, or equivalent review before continued deployment.

### B-1.10.3. Reclassification upon update
A mutable or controlled deployment that receives an update materially affecting tier criteria, action capability, autonomy, access, safety controls, or other hazard-relevant characteristics shall be re-evaluated and, where required, re-classified and re-registered under this Act.

### B-1.10.4. Anchored systems
For deployments designated as Anchored, no material change to the model or hazard-relevant AI component shall be treated as covered by the existing classification unless re-evaluated in accordance with the Act, Annex B, and any applicable authorization or certification requirements.

---

## B-1.11. Classification Documentation, Attestation, and Reclassification

### B-1.11.1. Model documentation
The responsible developer or registrant shall maintain documentation sufficient to support model characterization under Section B-1.4, including type, safety status, scale basis, distribution status, and any material modification history relevant to classification.

### B-1.11.2. Deployment documentation
The responsible deployer or equivalent party shall maintain documentation sufficient to support deployment classification, including:
(a) action capabilities;  
(b) oversight structure;  
(c) instrumental capabilities, interfaces, and resource access;  
(d) mutability status;  
(e) relevant evaluations, self-tests, or audits; and  
(f) basis for the tier assigned.

### B-1.11.3. Attestation
Where required by this Act, a responsible party shall attest to the accuracy of model characterization or deployment classification, including any material facts necessary to support the assigned tier.

### B-1.11.4. Reclassification triggers
Reclassification shall be required where there is a material change in:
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

### B-1.11.5. Incident-based review
A pattern of incidents, near misses, safety findings, regulator findings, or newly identified capabilities may provide grounds for Agency-directed re-evaluation or reclassification under this Annex.

---

## B-1.12. NIST and Technical Standards Support

### B-1.12.1. General
In administering this Annex, the Agency may consult NIST and other appropriate technical or sector-specific expert bodies for the development, recognition, maintenance, or updating of technical standards, benchmark suites, testing methods, RHRR tables, documentation schemas, and related classification-support tools.

### B-1.12.2. Non-supersession
Nothing in this Annex shall be construed to displace otherwise applicable privacy law, civil-rights law, anti-discrimination law, cybersecurity law, sector-specific safety law, or other legal requirements that apply independently of this Annex.

### B-1.12.3. Trustworthiness cross-reference
For technical maintenance and interpretive support, the Agency may reference or map classification indicators and conformity expectations under this Annex to recognized trustworthiness characteristics, including validity and reliability, safety, security and resilience, accountability and transparency, explainability and interpretability, privacy enhancement, and fairness or harmful-bias management, provided that any such mapping is applied consistently with Annex B and does not independently expand substantive legal duties beyond the Act.

---

## B-1.13. Reserved / Later Integration Provisions

### B-1.13.1. Defense and national security systems
Reserved. Nothing in this reserved Section shall be construed to limit any separate treatment of defense or national security systems otherwise established by the Act or other applicable law.

### B-1.13.2. Supply-chain and common-model safety provisions
Reserved. Nothing in this reserved Section shall be construed to prevent the Act, Annex B, or another Annex from establishing developer defect reporting, common-model investigation, remediation duties, component-traceability rules, or AI bill-of-materials requirements.

---

## B-1.14. Construction

### B-1.14.1. Examples and illustrations
Examples, illustrations, benchmark values, and technical notes recognized for use with this Annex may be used to assist classification, but shall not override the text of this Annex, Annex B, or the body of the Act.

### B-1.14.2. Technological neutrality
This Annex shall be construed in a technologically neutral manner so that its classification rules apply to successor architectures, sparse models, mixtures of experts, distilled systems, multi-model systems, agentic wrappers, and other future technical forms where their functional characteristics fall within this Annex.

### B-1.14.3. Foreseeable use and misuse
Classification under this Annex may take account of ordinary use, reasonably foreseeable misuse, and reasonably foreseeable failure modes to the extent relevant to hazard classification under the Act.

---

## B-1.15. Effective Version
This Annex B-1 v3.2-d2 shall take effect only as recognized, incorporated, or adopted pursuant to Annex B and the body of the Act.

---

If you want, next I can do either of these:

1. **prepare a redline-style commentary** explaining why each B-1 section was drafted the way it was relative to FORGE and Annex B; or  
2. **produce a tightened v3.2-d3** that is more statutory and less white-paper-derived, including:
   - fewer explanatory phrases,
   - more compact definitions,
   - stronger internal numbering harmonization,
   - optional inclusion of a short schedule/table version of the decision tree.