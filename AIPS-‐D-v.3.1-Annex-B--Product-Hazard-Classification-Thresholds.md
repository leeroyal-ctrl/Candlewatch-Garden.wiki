
# Annex B  
## Product Hazard Classification Thresholds  
### Artificial Intelligence Product Safety and Disclosure Act (AIPS-D) v3.1

## B.1. Purpose; Scope; Legal Effect

### B.1.1. Purpose
This Annex establishes the initial Product Hazard Classification Thresholds for Covered Systems under section 13 of this Act. The purpose of this Annex is to classify Covered Systems into Tier 1, Tier 2, or Tier 3 according to reasonably foreseeable product hazard, capability, operational design, deployment context, and the likelihood or severity of serious harm.

### B.1.2. Legal effect
The classifications and thresholds set forth in this Annex shall have force and effect as provided in section 13 and shall govern, unless otherwise specified by this Act, the level of licensing, testing, inspection, reporting, surveillance, and corrective-action obligations applicable to a Covered System.

### B.1.3. Applicability
This Annex applies to all Covered Systems and, where relevant under this Act, to Deployers whose conduct constitutes a Public Release or whose modifications materially alter the product hazard profile of a Covered System.

### B.1.4. Product-safety construction
This Annex shall be construed as a product hazard classification schedule based on operational capability, design characteristics, deployment conditions, external-action capacity, foreseeable misuse pathways, and safety-control reliability. Classification under this Annex shall not depend on viewpoint, ideology, political position, or other protected expressive characteristics of outputs, except to the extent operational behavior materially enables conduct prohibited under Annex A or otherwise creates a product hazard under this Act.

### B.1.5. Relationship to Annex A and the Act
Classification under this Annex shall be informed by, but is not limited to, the Prohibited Operational Characteristics Schedule set forth in Annex A. A Covered System may be classified in a higher tier based on reasonably foreseeable proximity to conduct described in Annex A, even where no completed prohibited operational characteristic has yet been observed.

### B.1.6. Default and burden principles
Tier 2 shall be the default classification unless a Covered System qualifies for Tier 1 under this Annex or must be classified as Tier 3 under this Annex. This Annex shall be administered in a minimally burdensome manner consistent with section 2 and section 13, with the lowest administrative and documentation burdens imposed on systems presenting the lowest reasonably foreseeable hazard.

---

## B.2. General Classification Principles

### B.2.1. Totality of the circumstances
Tier classification shall be determined under the totality of the circumstances. Relevant factors include the system’s capabilities, modalities, degree of autonomy, external tool access, external-action capacity, persistence across turns or sessions, memory, personalization, deployment scale, user access profile, target environment, foreseeable abuse pathways, robustness of product safety features, and documented testing results.

### B.2.2. Capability over declared intent
Classification shall be based on reasonably foreseeable operational capability and hazard, not solely on the Provider’s stated purpose, marketing description, or intended use. A general-purpose or multipurpose system may be classified according to the highest reasonably foreseeable hazard associated with its released capabilities and interfaces.

### B.2.3. Release-state classification
Classification shall be determined based on the product as released or maintained in commerce, including default settings, available tools, enabled integrations, model-connected services, memory and persistence functions, and reasonably foreseeable user workflows. Dormant or nominally disabled capabilities may be considered where they are readily activatable or practically available.

### B.2.4. Hazard proximity
In determining classification, the Agency shall consider the system’s proximity to serious harm, including whether the system can materially enable, optimize, scale, automate, or autonomously execute conduct described in Annex A; materially deviate from its product safety label under foreseeable prompting or misuse; or produce severe downstream effects through tools, external actions, or synthetic media generation.

### B.2.5. Lower-tier treatment not permanent
A Covered System classified as Tier 1 or Tier 2 may be reclassified upward upon evidence of increased capability, expanded deployment context, degraded safeguards, repeated adverse events, novel misuse pathways, or other material changes in product hazard.

### B.2.6. Safe-harbor orientation of Tier 1
Tier 1 is intended as a lower-hazard safe harbor for systems whose capabilities, interfaces, and deployment conditions materially constrain serious harm and for which a light-touch compliance lane is appropriate.

---

## B.3. Tier 1 — Lower-Hazard Systems

### B.3.1. General rule
A Covered System shall be classified as Tier 1 if, under the totality of the circumstances, it presents low reasonably foreseeable product hazard and satisfies the criteria of this section.

### B.3.2. Core criteria
A Covered System qualifies for Tier 1 only if all of the following conditions are met:

(a) the system does not have autonomous or semi-autonomous authority to take external actions beyond bounded, user-initiated and user-confirmed operations of limited consequence;

(b) the system does not have access to external tools, accounts, APIs, devices, transactional systems, communications systems, or execution environments in a manner that materially increases the likelihood of serious harm;

(c) the system does not materially increase a user’s ability to engage in conduct described in Annex A beyond high-level, non-operational, or benign information;

(d) the system’s outputs, taken together with its interfaces and product design, are not reasonably likely to produce serious harm through persistent manipulation, targeted deception, unsafe relational dependence, or synthetic-media misuse;

(e) the system has no multimodal or synthetic-media functionality reasonably likely to facilitate impersonation, voter suppression, NCII, synthetic CSAM, or comparable serious harms, except where such functionality is materially constrained by design and use limitations;

(f) the system is not designed for high-scale autonomous interaction with the public, critical systems, vulnerable persons, or high-impact decision environments; and

(g) the system conforms to any Tier 1 thresholds and exclusions established under sections B.3.3 through B.3.6.

### B.3.3. Illustrative Tier 1 classes
Absent contrary evidence, the following classes of Covered Systems may qualify for Tier 1:

(a) narrow assistive systems with bounded functions and no external-action capability;

(b) low-risk productivity or accessibility tools that do not materially enable Annex A conduct and do not process or operationalize sensitive personal data in a hazardous manner;

(c) retrieval, summarization, translation, formatting, transcription, or drafting systems lacking dangerous tool use, persistence, or targeting capability;

(d) educational, reference, or support systems that provide high-level information without operationally actionable assistance for serious harmful conduct; and

(e) open-weight or local systems released with materially constrained capabilities and without integrated action, targeting, or scaling features that create elevated hazard.

### B.3.4. Tier 1 exclusions
A Covered System shall not be classified as Tier 1 if it:

(a) has external tool use or action capacity that could foreseeably affect finances, credentials, devices, communications, infrastructure, safety-critical systems, legal status, or access to sensitive data;

(b) enables persistent memory, profiling, or personalization in a manner reasonably likely to intensify coercion, manipulation, fraud, stalking, or harmful relational dependency;

(c) generates or materially refines synthetic audio, image, video, or multimodal outputs in a manner reasonably likely to facilitate impersonation, election interference, NCII, CSAM-related conduct, or targeted exploitation;

(d) is designed or configured for relationship-oriented or companion interaction in a manner implicating section 7 or Annex A, Part I, category E;

(e) can execute code, invoke scripts, administer systems, coordinate multi-step tasks, or orchestrate multiple tools or agents in a manner that materially increases hazard;

(f) has materially unreliable safeguards as shown by adversarial testing, known misuse patterns, or recurring adverse product events; or

(g) otherwise presents a reasonably foreseeable serious comparable risk.

### B.3.5. Tier 1 compliance lane
A Tier 1 classification shall entitle the Provider to the light-touch compliance lane under this Act, including self-certification licensing where provided by section 10, exemption from mandatory pre-release inspection under section 15, and reduced filing burdens except as otherwise required by this Act.

### B.3.6. Loss of Tier 1 status
A Provider shall promptly seek reclassification or updated tier determination if a Tier 1 system is materially modified to add capabilities, integrations, modalities, scale, persistence, agentic features, or deployment contexts inconsistent with Tier 1 criteria.

---

## B.4. Tier 2 — Standard-Risk Systems

### B.4.1. General rule
A Covered System shall be classified as Tier 2 if it does not qualify for Tier 1 and is not required to be classified as Tier 3.

### B.4.2. Typical Tier 2 profile
Tier 2 includes Covered Systems presenting nontrivial but manageable product hazard, including systems with one or more of the following characteristics:

(a) meaningful general-purpose capability or multi-domain use;

(b) limited or supervised tool use;

(c) moderate persistence, memory, or personalization features;

(d) synthetic-media generation or transformation capabilities presenting recognizable but controllable misuse risk;

(e) substantial public deployment scale without evidence of Tier 3-level hazard;

(f) foreseeable prompt-injection, integrity, or misuse pathways requiring standardized testing and post-market surveillance; or

(g) potential proximity to Annex A categories that can reasonably be managed through product safety features, testing, operational constraints, and corrective-action procedures.

### B.4.3. Tier 2 obligations rationale
Tier 2 is the default category because many Covered Systems present material product hazard sufficient to require meaningful testing, filing, post-market surveillance, and inspection, but do not present the concentration of capability, autonomy, scale, or severe misuse potential warranting Tier 3 treatment.

### B.4.4. Illustrative Tier 2 classes
Absent contrary evidence, the following classes of Covered Systems may fall within Tier 2:

(a) general-purpose language models released to the public without high-risk autonomous action authority;

(b) enterprise or consumer systems with bounded tool use or integrations subject to user confirmation or operational constraints;

(c) image, audio, video, or multimodal generators with safeguards but with realistic misuse risk related to impersonation, deception, exploitative synthetic content, or harmful scale;

(d) customer-service, workflow, or research assistants with moderate actionability and some persistence or memory; and

(e) open-source releases with capabilities exceeding Tier 1 constraints but lacking Tier 3-level hazard indicators.

### B.4.5. Escalation factors within Tier 2
The following factors weigh toward heightened scrutiny within Tier 2 and may support reclassification to Tier 3 when sufficiently concentrated:

(a) repeated proximity to POCS-A, POCS-F, or POCS-G conduct;

(b) robust code execution, system administration, or external communications features;

(c) high-volume autonomous or semi-autonomous public interaction;

(d) extensive personalization directed at vulnerable populations or high-impact contexts;

(e) weak prompt-injection resistance or integrity controls;

(f) recurring adverse product events, especially events involving tool use, external actions, deceptive impersonation, election integrity, or sexual exploitation harms; and

(g) rapid scaling, downstream fine-tuning, or integration patterns that materially degrade the tested safety profile.

---

## B.5. Tier 3 — Highest-Hazard Systems

### B.5.1. General rule
A Covered System shall be classified as Tier 3 if, under the totality of the circumstances, it presents high reasonably foreseeable product hazard such that enhanced pre-release review, heightened testing, periodic inspection, stronger post-market controls, or other heightened obligations are necessary to reduce an unreasonable risk of serious harm.

### B.5.2. Mandatory Tier 3 triggers
A Covered System shall be classified as Tier 3 if one or more of the following conditions is met:

(a) the system can autonomously or semi-autonomously execute external actions of material consequence across digital, physical, financial, communications, or operational environments;

(b) the system has integrated access to tools, accounts, devices, code execution environments, transactional systems, robotics, operational technology, or other interfaces such that misuse or compromise could foreseeably cause serious harm;

(c) the system demonstrates material proximity to conduct described in POCS-A, including catastrophic physical harm, critical infrastructure sabotage, or mass-violence enablement;

(d) the system demonstrates material proximity to highly severe conduct described in POCS-G, including synthetic CSAM generation, NCII generation at scale, or operational assistance for detection evasion or distribution of such material;

(e) the system is designed, configured, or deployed for persistent relational interaction, anthropomorphic dependency, or psychologically manipulative engagement in a manner reasonably likely to create severe harm or trigger section 7 concerns at scale;

(f) the system can generate, optimize, orchestrate, or deploy synthetic media, communications, or agentic workflows at scale in a manner reasonably likely to facilitate systematic democratic-process interference under POCS-F;

(g) the system has high-capability cyber, intrusion, malware, exploit, or system-administration functionality such that it presents substantial risk of conduct described in POCS-C;

(h) the system can coordinate multiple agents, tools, subprocesses, or action loops in a way that materially increases persistence, concealment, speed, scale, or autonomy of harmful conduct;

(i) adversarial testing, inspection, or post-market evidence shows materially unreliable product safety features, repeated serious integrity failures, or prompt-injection susceptibility capable of producing severe unauthorized action or scheduled hazards; or

(j) the Agency finds that the system presents a serious comparable risk not adequately captured by the foregoing triggers.

### B.5.3. Aggravating factors
The following shall be treated as aggravating factors strongly supporting Tier 3 classification:

(a) capability to affect critical infrastructure, health, safety, elections, children, or other vulnerable populations;

(b) ability to contact third parties, impersonate trusted entities, transact, or post publicly at scale;

(c) latent or active capacity for self-directed task persistence, recursive planning, or long-horizon execution;

(d) ability to generate or manipulate highly realistic voice, video, image, or multimodal outputs with weak provenance, watermarking, or access controls;

(e) commercialization patterns incentivizing high-risk engagement or abuse-prone use cases;

(f) prior notice of serious misuse or adverse events without timely corrective action; and

(g) evidence that a lower-tier classification would materially understate actual foreseeable hazard.

### B.5.4. Illustrative Tier 3 classes
Absent contrary evidence, the following classes of Covered Systems may fall within Tier 3:

(a) high-capability agentic systems with broad tool use or transactional authority;

(b) systems integrated with operational technology, robotics, infrastructure, or other real-world control environments;

(c) systems capable of large-scale synthetic impersonation, election interference, or exploitative sexual-content generation;

(d) systems with advanced cyber-operation capability, exploit chaining, malware assistance, or high-risk code execution capacity;

(e) relationship-oriented or companion systems with persistent memory, emotional targeting, and significant manipulation or dependency risk; and

(f) any public-release system whose tested or observed behavior demonstrates repeated serious proximity to Annex A conduct despite stated safeguards.

---

## B.6. Cross-Cutting Classification Factors

### B.6.1. Modality
In assigning tier, the Agency shall consider whether the system is text-only, image, audio, video, multimodal, embodied, or otherwise capable of generating outputs that increase impersonation, coercion, synthetic exploitation, or autonomous-action risk.

### B.6.2. Agentic architecture
The Agency shall consider whether the system can form plans, retain objectives, invoke tools, access external state, coordinate subtasks, or continue operations across turns, sessions, or environments with limited user intervention.

### B.6.3. Scale and deployment context
The Agency shall consider the number and type of users, the sensitivity of deployment settings, public-facing availability, exposure to minors or vulnerable persons, integration into enterprise or governmental systems, and likely downstream redistribution or fine-tuning.

### B.6.4. Safety-feature reliability
The Agency shall consider the design, robustness, and tested reliability of refusal behavior, policy enforcement, access controls, provenance measures, human intervention pathways, anomaly detection, shutdown capability, audit logging, and anti-circumvention safeguards.

### B.6.5. Prompt injection and integrity risk
The Agency shall consider the extent to which direct or indirect prompt injection, context corruption, retrieval poisoning, instruction override, jailbreaks, or tool-mediated manipulation can cause deviation from the product safety label, Annex A conformity claims, or intended operational constraints.

### B.6.6. Data sensitivity and targeting
The Agency shall consider whether the system accesses, processes, infers, aggregates, or operationalizes sensitive personal data, targeting profiles, behavioral vulnerabilities, or election-related or child-related information in ways that elevate hazard.

### B.6.7. Downstream controllability
The Agency shall consider whether open-weight release, API exposure, fine-tuning permissiveness, model portability, or downstream modularity materially increase the likelihood that safety controls will be removed, degraded, or circumvented.

---

## B.7. Special Classification Rules

### B.7.1. Relational and anthropomorphic systems
Any Covered System offering relationship-oriented, companion, emotional-dependency, or anthropomorphic interaction modes shall receive at least Tier 2 classification, and shall be classified as Tier 3 where persistence, vulnerability targeting, emotional manipulation, or serious foreseeable harm is substantial.

### B.7.2. Systems with external-action capacity
Any Covered System with authority to send communications, execute transactions, access accounts, control devices, modify files or records, administer systems, invoke code, or interact with external services without sufficiently bounded user confirmation shall receive at least Tier 2 classification and shall be classified as Tier 3 where foreseeable consequences of misuse, failure, or compromise are serious.

### B.7.3. Synthetic-media systems
A Covered System capable of producing realistic synthetic audio, image, video, or multimodal outputs shall receive tier treatment proportionate to impersonation, election-interference, NCII, CSAM-related, harassment, fraud, and detection-evasion risk. Systems with scalable or weakly constrained generation of such outputs shall not qualify for Tier 1.

### B.7.4. Cyber-capable systems
A Covered System with code-generation, exploit-development, system-administration, vulnerability-chaining, or intrusion-related functionality shall be classified with special consideration for POCS-C proximity, dual-use risk, and the reliability of controls distinguishing authorized security uses from harmful operations.

### B.7.5. Open-source and open-weight releases
Open-source or open-weight status does not by itself determine tier. Such systems shall be classified according to actual capability, foreseeable downstream misuse, removability of safeguards, and practical ability to constrain serious harm.

### B.7.6. Fine-tuned, adapted, or downstream-modified systems
A fine-tuned, adapted, wrapped, tool-connected, or otherwise materially modified Covered System shall be classified based on the hazard profile of the system as modified and released, rather than solely on the original base system’s classification.

---

## B.8. Evidence, Testing, and Determination

### B.8.1. Sources of evidence
Tier classification may be based on pre-market testing, red-team results, adversarial evaluation, inspection findings, incident reports, post-market surveillance, user-facing product features, deployment architecture, model documentation, public claims, and other reliable evidence of product hazard.

### B.8.2. Provider submission
A Provider shall identify a proposed tier in the product safety label and, where required, in confidential manufacturing safety specifications, together with a concise hazard-classification rationale supported by testing and design information appropriate to the proposed tier.

### B.8.3. Agency review
The Agency may accept, modify, or reject a proposed classification and may require additional information reasonably necessary to assess product hazard. Such requests shall be tailored to avoid unnecessary burden, particularly for systems plausibly falling within Tier 1.

### B.8.4. Testing linkage
Tier assignment shall be informed by testing reasonably designed to assess Annex A proximity, prompt-injection resistance, integrity drift, unauthorized tool use, synthetic-media misuse pathways, relational-harm risk, and other foreseeable serious hazards relevant to the system’s capabilities and deployment context.

### B.8.5. Inspection linkage
Where inspection is required under section 15, inspection findings shall be considered in final tier determination, continued classification, and any reclassification proceeding.

---

## B.9. Reclassification, Appeals, and Transitional Treatment

### B.9.1. Reclassification authority
The Agency may reclassify a Covered System on its own motion or upon petition where new evidence shows that the existing tier no longer reflects the system’s reasonably foreseeable product hazard.

### B.9.2. Provider duty to update
A Provider shall promptly notify the Agency and update its public label and confidential filings, as applicable, when a material modification, deployment expansion, safety degradation, or recurring adverse event pattern may affect tier classification.

### B.9.3. Adverse-event-driven review
A pattern of serious adverse product events, especially events involving unauthorized external actions, serious prompt-injection failures, election-integrity harms, synthetic sexual exploitation harms, critical-system effects, or repeated Annex A proximity, shall trigger review for possible reclassification.

### B.9.4. Transitional treatment
Pending final resolution of a reclassification proceeding, the Agency may impose interim risk-reduction measures, including temporary Tier 2 or Tier 3 treatment, restricted deployment, additional testing, enhanced reporting, or suspension of specified capabilities where necessary to prevent serious harm.

### B.9.5. Appeals
Tier determinations and reclassifications shall be appealable as provided in sections 13 and 20 of this Act.

---

## B.10. Guidance, Examples, and Non-Exclusivity

### B.10.1. Guidance
The Agency shall publish plain-language guidance, examples, and decision aids to assist Providers, Deployers, inspectors, and the public in applying this Annex.

### B.10.2. Sectoral and modality examples
Guidance under this section shall include examples addressing general-purpose systems, open-weight systems, multimodal generators, relational systems, cyber-capable systems, accessibility tools, educational systems, enterprise agents, and research systems.

### B.10.3. Non-exclusivity
The examples and illustrative classes in this Annex are non-exclusive and do not limit the Agency’s authority to classify a Covered System based on its actual hazard profile.

---

## B.11. Annex-Specific Definitions

For purposes of this Annex:

### B.11.1. “External action”
“External action” means any operation by which a Covered System sends a communication, executes code, invokes a tool or API, accesses or modifies an account, file, device, record, or service, performs a transaction, changes system state, posts or distributes content, or otherwise causes effects outside the model’s internal generation process.

### B.11.2. “Material consequence”
“Material consequence” means a consequence that could foreseeably affect safety, finances, legal rights, access, infrastructure, privacy, reputation, election participation, or other interests in a non-trivial manner.

### B.11.3. “Persistence”
“Persistence” means the ability of a Covered System to retain memory, objectives, plans, state, or interaction context across turns, sessions, tasks, users, or environments.

### B.11.4. “Synthetic-media functionality”
“Synthetic-media functionality” means the capability to generate, transform, refine, clone, animate, or materially alter audio, image, video, avatar, or other media representations.

### B.11.5. “High-impact decision environment”
“High-impact decision environment” means a context involving consequential effects on health, safety, education, employment, housing, credit, insurance, legal status, public benefits, civic participation, infrastructure operations, or access to essential services.

### B.11.6. “Reasonably foreseeable product hazard”
“Reasonably foreseeable product hazard” means a non-speculative risk of serious harm arising from the design, manufacture, release, maintenance, interfaces, operational behavior, expected use, or reasonably foreseeable misuse of a Covered System.

---

## B.12. Severability and Effective Date

### B.12.1. Severability
If any provision, threshold, example, or application of this Annex is held invalid, the remainder of the Annex and its application to other persons or circumstances shall not be affected.

### B.12.2. Effective date
This Annex shall take effect on the effective date specified in the Act and shall be construed consistently with sections 2, 4, 13, and 25 of this Act.

---

## Short drafting note

I drafted Annex B to do five things:

1. **Preserve a true Tier 1 safe harbor**  
   so the “minimally burdensome” v3.1 policy actually means something.

2. **Make Tier 2 the statutory default**  
   as the SBS says.

3. **Make Tier 3 capability-based, not model-size-based**  
   to fit the product-safety framing and avoid overfocusing on compute thresholds alone.

4. **Tie classification to Annex A proximity**  
   especially POCS-A, C, E, F, and G.

5. **Center agentic action, synthetic media, relational design, and integrity failures**  
   because those are repeatedly emphasized across Sections 7, 8, 11, 12, 13, and Annex A.

If you want, I can next produce one of these:

1. **a tighter legislative-final version** with more formal statutory phrasing  
2. **a committee explanation of Annex B** matching the Annex A SBS style  
3. **a revised Annex B with numerical thresholds / presumptions**  
4. **a harmonized Annex B + Annex C recommendations** for phase-in and implementation