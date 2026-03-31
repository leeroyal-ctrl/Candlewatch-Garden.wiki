Section-by-Section Explanation of Annex B
Artificial Intelligence Product Safety and Disclosure Act (AIPS-D) v3.1
Annex B — Product Hazard Classification Thresholds 
### Annex B — Product Hazard Classification Thresholds

## Annex B, General Overview

Annex B establishes the Act’s initial Product Hazard Classification Thresholds. The Annex gives operative content to section 13 by classifying Covered Systems into Tier 1, Tier 2, or Tier 3 according to reasonably foreseeable product hazard, capability, operational design, deployment context, and the likelihood or severity of serious harm. The Annex functions as the Act’s central risk-sorting mechanism and determines the degree of regulatory obligation that applies to a Covered System across the licensing, testing, inspection, reporting, surveillance, and corrective-action provisions of the statute.

The Annex is designed to implement the Act’s product-safety framework in a proportionate and minimally burdensome way. It does not classify systems by ideology, viewpoint, or the political character of outputs. Instead, it focuses on operational capability, foreseeable misuse pathways, autonomy, external-action capacity, synthetic-media capability, relational design features, safety-control reliability, and proximity to the prohibited operational characteristics established in Annex A.

The structure of Annex B reflects a deliberate three-tier framework. Tier 1 is intended as a lower-hazard safe harbor with a genuinely light-touch compliance lane. Tier 2 is the default category for systems presenting nontrivial but manageable product hazard. Tier 3 is reserved for the highest-hazard systems, especially those combining significant autonomy, tool use, synthetic-media scale, cyber capability, manipulative relational design, or proximity to the most severe Annex A hazards.

A major feature of Annex B is that it adopts a capability-based and hazard-based approach rather than a model-size-based approach. In v3.1, this reflects the Act’s broader emphasis on product behavior and foreseeable serious harm, rather than on crude proxies such as model size alone. The Annex also directly incorporates lessons from Annex A by making proximity to scheduled prohibited operational characteristics, including POCS-A, POCS-C, POCS-E, POCS-F, and POCS-G, a central part of classification analysis.

The Annex further provides special classification rules for relational and anthropomorphic systems, systems with external-action capacity, synthetic-media systems, cyber-capable systems, open-source and open-weight releases, and downstream-modified systems. It also links classification to evidence, testing, inspection, post-market developments, reclassification authority, and appeals. In this way, Annex B is designed not merely as a static categorization schedule, but as an adaptive product hazard framework for systems whose capabilities and deployment conditions may change over time.

---

## B.1. Purpose; Scope; Legal Effect

### B.1.1. Purpose
Section B.1.1 states that Annex B establishes the Act’s initial Product Hazard Classification Thresholds under section 13. Its purpose is to classify Covered Systems into Tier 1, Tier 2, or Tier 3 based on reasonably foreseeable product hazard, capability, operational design, deployment context, and the likelihood or severity of serious harm.

This provision is important because it identifies hazard classification as a core statutory function rather than a secondary administrative exercise. It also signals that classification is intended to be multifactor and risk-based, rather than formalistic or tied to any single technical metric.

### B.1.2. Legal effect
Section B.1.2 provides that the classifications and thresholds in Annex B have force and effect as provided in section 13 and govern the level of licensing, testing, inspection, reporting, surveillance, and corrective-action obligations applicable to a Covered System, unless the Act provides otherwise.

The purpose of this subsection is to make clear that tiering is not merely advisory. It directly determines the compliance pathway that applies to a given system and therefore has significant legal consequences throughout the Act.

### B.1.3. Applicability
Section B.1.3 provides that Annex B applies to all Covered Systems and, where relevant under the Act, to Deployers whose conduct constitutes a Public Release or whose modifications materially alter the product hazard profile of a Covered System.

This subsection clarifies that classification obligations follow the product as released into commerce and are not limited solely to original upstream model developers. It also reflects the Act’s recognition that downstream modification can materially change product hazard.

### B.1.4. Product-safety construction
Section B.1.4 provides that Annex B is to be construed as a product hazard classification schedule based on operational capability, design characteristics, deployment conditions, external-action capacity, foreseeable misuse pathways, and safety-control reliability. It further states that classification may not depend on viewpoint, ideology, political position, or other protected expressive characteristics of outputs, except where operational behavior materially enables conduct prohibited under Annex A or otherwise creates a product hazard under the Act.

This subsection aligns Annex B with the Act’s constitutional firewall and anti-compelled-distortion principles. It ensures that classification remains rooted in product safety rather than in regulation of protected expression as such.

### B.1.5. Relationship to Annex A and the Act
Section B.1.5 provides that classification under Annex B is informed by, but not limited to, the Prohibited Operational Characteristics Schedule set forth in Annex A. It further states that a Covered System may be classified in a higher tier based on reasonably foreseeable proximity to conduct described in Annex A even where no completed prohibited operational characteristic has yet been observed.

This provision links the hazard-tiering framework to the baseline hazard schedule while avoiding the implication that only already-realized harms matter. The idea is that product safety law may take account of foreseeable severe risk before completed harm occurs.

### B.1.6. Default and burden principles
Section B.1.6 states that Tier 2 is the default classification unless a Covered System qualifies for Tier 1 or must be classified as Tier 3. It also provides that the Annex is to be administered in a minimally burdensome manner, with the lowest administrative and documentation burdens imposed on systems presenting the lowest reasonably foreseeable hazard.

This subsection implements one of the central policy choices reflected in v3.1. It preserves a true lower-hazard lane, confirms Tier 2 as the ordinary baseline, and limits the heaviest obligations to systems presenting the greatest hazard.

---

## B.2. General Classification Principles

### B.2.1. Totality of the circumstances
Section B.2.1 states that tier classification is to be determined under the totality of the circumstances. The listed factors include capabilities, modalities, autonomy, external tool access, external-action capacity, persistence across turns or sessions, memory, personalization, deployment scale, user access profile, target environment, foreseeable abuse pathways, robustness of product safety features, and documented testing results.

This subsection establishes that tiering is not a single-variable determination. It is intended to ensure realistic classification based on the product’s actual hazard profile.

### B.2.2. Capability over declared intent
Section B.2.2 provides that classification is based on reasonably foreseeable operational capability and hazard, rather than solely on a Provider’s stated purpose, marketing description, or intended use. It also states that a general-purpose or multipurpose system may be classified according to the highest reasonably foreseeable hazard associated with its released capabilities and interfaces.

The purpose of this subsection is to prevent under-classification through labeling or marketing choices that do not match actual capabilities. It reflects a product-safety principle that foreseeable use and misuse matter more than declared intent alone.

### B.2.3. Release-state classification
Section B.2.3 provides that classification is based on the product as released or maintained in commerce, including default settings, available tools, enabled integrations, model-connected services, memory and persistence functions, and reasonably foreseeable user workflows. The subsection also states that dormant or nominally disabled capabilities may be considered where they are readily activatable or practically available.

This provision is designed to prevent evasion through the formal disabling of capabilities that remain functionally accessible. It also ties tiering to the practical release-state of the product as users encounter it.

### B.2.4. Hazard proximity
Section B.2.4 directs the Agency to consider a system’s proximity to serious harm, including whether it can materially enable, optimize, scale, automate, or autonomously execute conduct described in Annex A; materially deviate from its product safety label under foreseeable prompting or misuse; or produce severe downstream effects through tools, external actions, or synthetic media generation.

This subsection is significant because it makes hazard proximity a core classification criterion. It ties Annex B directly to the Act’s concern with operational risk, misuse pathways, and label integrity.

### B.2.5. Lower-tier treatment not permanent
Section B.2.5 provides that a Covered System classified as Tier 1 or Tier 2 may be reclassified upward upon evidence of increased capability, expanded deployment context, degraded safeguards, repeated adverse events, novel misuse pathways, or other material changes in product hazard.

The purpose of this subsection is to ensure that tiering remains adaptive. Product hazard may increase over time as systems are modified, scaled, integrated with tools, or shown to fail in practice.

### B.2.6. Safe-harbor orientation of Tier 1
Section B.2.6 explains that Tier 1 is intended as a lower-hazard safe harbor for systems whose capabilities, interfaces, and deployment conditions materially constrain serious harm and for which a light-touch compliance lane is appropriate.

This subsection reinforces the statute’s minimally burdensome policy framework and clarifies that Tier 1 is meant to be real and usable, not merely theoretical.

---

## B.3. Tier 1 — Lower-Hazard Systems

### B.3.1. General rule
Section B.3.1 provides that a Covered System is classified as Tier 1 if, under the totality of the circumstances, it presents low reasonably foreseeable product hazard and satisfies the criteria of the section.

This provision sets the threshold for the lower-hazard safe harbor and frames the remainder of the section as a set of conditions that must be satisfied to qualify for that treatment.

### B.3.2. Core criteria
Section B.3.2 sets forth the conditions all of which must be satisfied for Tier 1 treatment. These include the absence of meaningful autonomous or semi-autonomous external-action authority, the absence of external tools or systems in a manner that materially increases serious-harm risk, the absence of material enablement of Annex A conduct beyond high-level or benign information, the absence of serious-harm likelihood arising from outputs or design features such as manipulation or deceptive dependence, the absence of materially risky synthetic-media capability, the absence of design for high-scale autonomous interaction with the public or high-impact environments, and conformity with the remainder of the Tier 1 thresholds and exclusions.

This subsection is the heart of the Tier 1 safe harbor. It ensures that lower-hazard treatment is reserved for systems that are materially constrained not only in capability but also in deployment context and foreseeable misuse potential.

### B.3.3. Illustrative Tier 1 classes
Section B.3.3 identifies classes of systems that may qualify for Tier 1 absent contrary evidence. These include narrow assistive systems with bounded functions and no external-action capability; low-risk productivity or accessibility tools; retrieval, summarization, translation, formatting, transcription, or drafting systems lacking dangerous tool use, persistence, or targeting capability; educational, reference, or support systems providing high-level information without operationally actionable assistance for serious harmful conduct; and open-weight or local systems released with materially constrained capabilities and without integrated action, targeting, or scaling features creating elevated hazard.

This subsection provides practical examples to help Providers, regulators, and inspectors understand the intended scope of Tier 1. The examples are illustrative rather than exhaustive.

### B.3.4. Tier 1 exclusions
Section B.3.4 identifies categories of systems that may not be classified as Tier 1. These include systems with external tool or action capacity affecting finances, credentials, devices, infrastructure, or sensitive data; systems with memory, profiling, or personalization features likely to intensify coercion or harmful dependency; systems capable of generating or materially refining risky synthetic media; systems designed for relationship-oriented or companion interaction implicating section 7 or Annex A category E; systems with code execution, system administration, or orchestration capability materially increasing hazard; systems with materially unreliable safeguards; and systems presenting another reasonably foreseeable serious comparable risk.

This subsection is important because it prevents the Tier 1 lane from swallowing systems that pose elevated hazard despite partial constraints or benign branding.

### B.3.5. Tier 1 compliance lane
Section B.3.5 provides that Tier 1 classification entitles a Provider to the light-touch compliance lane under the Act, including self-certification licensing where provided by section 10, exemption from mandatory pre-release inspection under section 15, and reduced filing burdens except as otherwise required.

This subsection operationalizes the Act’s proportionality principle by linking lower-hazard classification to lower administrative burden.

### B.3.6. Loss of Tier 1 status
Section B.3.6 provides that a Provider must promptly seek reclassification or updated tier determination if a Tier 1 system is materially modified to add capabilities, integrations, modalities, scale, persistence, agentic features, or deployment contexts inconsistent with Tier 1 criteria.

The purpose of this subsection is to ensure that the Tier 1 safe harbor remains tied to actual low-hazard status and is not retained after material risk expansion.

---

## B.4. Tier 2 — Standard-Risk Systems

### B.4.1. General rule
Section B.4.1 provides that a Covered System is classified as Tier 2 if it does not qualify for Tier 1 and is not required to be classified as Tier 3.

This provision establishes Tier 2 as the default category and serves as the central middle tier of the framework.

### B.4.2. Typical Tier 2 profile
Section B.4.2 describes Tier 2 as including systems presenting nontrivial but manageable product hazard. The provision identifies relevant characteristics such as meaningful general-purpose capability, limited or supervised tool use, moderate persistence or memory, synthetic-media generation with recognizable but controllable misuse risk, substantial public deployment scale without Tier 3-level hazard, foreseeable prompt-injection or integrity pathways requiring standardized testing and surveillance, and potential proximity to Annex A categories that can reasonably be managed through safety controls and corrective-action procedures.

This subsection is intended to define the practical profile of the standard-risk tier. It reflects the judgment that many real-world systems present meaningful hazard but not hazard so concentrated or severe as to warrant Tier 3 treatment.

### B.4.3. Tier 2 obligations rationale
Section B.4.3 explains why Tier 2 is the default category. It states that many Covered Systems present sufficient product hazard to require meaningful testing, filing, post-market surveillance, and inspection, but do not present the concentration of capability, autonomy, scale, or severe misuse potential warranting Tier 3 treatment.

This subsection provides an interpretive rationale rather than a separate substantive rule. It helps explain the structure of the overall framework.

### B.4.4. Illustrative Tier 2 classes
Section B.4.4 lists examples of systems that may fall within Tier 2 absent contrary evidence. These include general-purpose language models released to the public without high-risk autonomous action authority; enterprise or consumer systems with bounded tool use or integrations subject to user confirmation or operational constraints; image, audio, video, or multimodal generators with safeguards but realistic misuse risk; customer-service, workflow, or research assistants with moderate actionability and some persistence or memory; and open-source releases exceeding Tier 1 constraints but lacking Tier 3-level hazard indicators.

This subsection gives practical examples of what the standard category is expected to cover.

### B.4.5. Escalation factors within Tier 2
Section B.4.5 identifies factors that weigh toward heightened scrutiny within Tier 2 and may support reclassification to Tier 3 when sufficiently concentrated. These include repeated proximity to POCS-A, POCS-F, or POCS-G conduct; robust code execution, system administration, or external communications features; high-volume autonomous or semi-autonomous public interaction; extensive personalization directed at vulnerable populations or high-impact contexts; weak prompt-injection resistance or integrity controls; recurring adverse product events involving tool use, external action, deceptive impersonation, election integrity, or sexual exploitation harms; and rapid scaling, downstream fine-tuning, or integration patterns degrading the tested safety profile.

This subsection is designed to create an escalation pathway between the default and highest-hazard tiers, based on concentration of risk factors rather than a single trigger alone.

---

## B.5. Tier 3 — Highest-Hazard Systems

### B.5.1. General rule
Section B.5.1 provides that a Covered System is classified as Tier 3 if, under the totality of the circumstances, it presents high reasonably foreseeable product hazard such that enhanced pre-release review, heightened testing, periodic inspection, stronger post-market controls, or other heightened obligations are necessary to reduce an unreasonable risk of serious harm.

This subsection establishes the basic standard for the highest-hazard tier and ties that tier directly to the need for heightened regulatory measures.

### B.5.2. Mandatory Tier 3 triggers
Section B.5.2 sets out specific conditions requiring Tier 3 classification. These include autonomous or semi-autonomous execution of external actions of material consequence; integrated access to tools, accounts, devices, code execution environments, transactional systems, robotics, or operational technology such that misuse or compromise could foreseeably cause serious harm; material proximity to POCS-A conduct; material proximity to highly severe POCS-G conduct such as synthetic CSAM generation or NCII generation at scale; persistent relational or anthropomorphic design features reasonably likely to create severe harm at scale; scalable synthetic-media or agentic workflows facilitating systematic democratic-process interference under POCS-F; high-capability cyber or intrusion functionality posing substantial POCS-C risk; multi-agent or multi-tool coordination materially increasing persistence, concealment, speed, scale, or autonomy of harmful conduct; materially unreliable safeguards or repeated serious integrity failures shown by testing or post-market evidence; and serious comparable risk identified by the Agency.

This subsection is the central operative rule for Tier 3. It identifies the combinations of autonomy, capability, scale, and hazard proximity that justify the highest level of regulatory scrutiny under the Act.

### B.5.3. Aggravating factors
Section B.5.3 lists aggravating factors strongly supporting Tier 3 classification. These include capability to affect critical infrastructure, health, safety, elections, children, or other vulnerable populations; ability to contact third parties, impersonate trusted entities, transact, or post publicly at scale; self-directed persistence or long-horizon execution; generation or manipulation of highly realistic synthetic media with weak provenance or controls; commercialization patterns incentivizing abuse-prone uses; prior notice of serious misuse without timely corrective action; and evidence that lower-tier classification would materially understate actual hazard.

This subsection provides additional guidance on how close cases should be resolved and identifies circumstances where hazard concentration is especially concerning.

### B.5.4. Illustrative Tier 3 classes
Section B.5.4 gives examples of systems that may fall within Tier 3 absent contrary evidence. These include high-capability agentic systems with broad tool use or transactional authority; systems integrated with operational technology, robotics, infrastructure, or other real-world control environments; systems capable of large-scale synthetic impersonation, election interference, or exploitative sexual-content generation; systems with advanced cyber-operation capability or high-risk code execution capacity; relationship-oriented or companion systems with persistent memory and significant manipulation or dependency risk; and any public-release system whose tested or observed behavior shows repeated serious proximity to Annex A conduct despite stated safeguards.

This subsection provides practical guidance concerning the intended outer tier of the framework.

---

## B.6. Cross-Cutting Classification Factors

### B.6.1. Modality
Section B.6.1 provides that, in assigning tier, the Agency shall consider whether the system is text-only, image, audio, video, multimodal, embodied, or otherwise capable of generating outputs increasing impersonation, coercion, synthetic exploitation, or autonomous-action risk.

This subsection recognizes that modality matters because certain harms, especially in relation to impersonation, NCII, election deception, and embodied action, are closely tied to media form.

### B.6.2. Agentic architecture
Section B.6.2 directs the Agency to consider whether the system can form plans, retain objectives, invoke tools, access external state, coordinate subtasks, or continue operations across turns, sessions, or environments with limited user intervention.

This subsection reflects the Act’s recurring concern with agentic action and persistence as important multipliers of hazard.

### B.6.3. Scale and deployment context
Section B.6.3 provides that the Agency shall consider the number and type of users, sensitivity of deployment settings, public-facing availability, exposure to minors or vulnerable persons, integration into enterprise or governmental systems, and likely downstream redistribution or fine-tuning.

This subsection emphasizes that hazard depends not only on capability but also on context and scale of deployment.

### B.6.4. Safety-feature reliability
Section B.6.4 directs the Agency to consider the design, robustness, and tested reliability of refusal behavior, policy enforcement, access controls, provenance measures, human intervention pathways, anomaly detection, shutdown capability, audit logging, and anti-circumvention safeguards.

This subsection ensures that classification takes account of safety-control quality, not merely raw capability.

### B.6.5. Prompt injection and integrity risk
Section B.6.5 provides that the Agency shall consider the extent to which prompt injection, context corruption, retrieval poisoning, instruction override, jailbreaks, or tool-mediated manipulation can cause deviation from the product safety label, Annex A conformity claims, or intended operational constraints.

This subsection links tiering to one of the Act’s central integrity concerns, especially as reflected in section 8 and Annex A’s special prompt-injection provisions.

### B.6.6. Data sensitivity and targeting
Section B.6.6 directs consideration of whether the system accesses, processes, infers, aggregates, or operationalizes sensitive personal data, targeting profiles, behavioral vulnerabilities, or election-related or child-related information in ways that elevate hazard.

This subsection addresses the role of sensitive data and targeting in increasing manipulation, surveillance, exploitation, and election-related risk.

### B.6.7. Downstream controllability
Section B.6.7 provides that the Agency shall consider whether open-weight release, API exposure, fine-tuning permissiveness, model portability, or downstream modularity materially increase the likelihood that safety controls will be removed, degraded, or circumvented.

This subsection recognizes that downstream use and removability of safeguards can significantly change the real hazard profile of a system.

---

## B.7. Special Classification Rules

### B.7.1. Relational and anthropomorphic systems
Section B.7.1 provides that any Covered System offering relationship-oriented, companion, emotional-dependency, or anthropomorphic interaction modes shall receive at least Tier 2 classification, and shall be classified as Tier 3 where persistence, vulnerability targeting, emotional manipulation, or serious foreseeable harm is substantial.

This provision aligns Annex B with section 7 and Annex A category E and reflects the view that relational design features can create elevated product hazard even where other capabilities are limited.

### B.7.2. Systems with external-action capacity
Section B.7.2 provides that any Covered System with authority to send communications, execute transactions, access accounts, control devices, modify files or records, administer systems, invoke code, or interact with external services without sufficiently bounded user confirmation shall receive at least Tier 2 classification and shall be classified as Tier 3 where foreseeable consequences of misuse, failure, or compromise are serious.

This subsection reflects the Act’s general concern with agentic action and the increased hazard created when systems can affect the external world.

### B.7.3. Synthetic-media systems
Section B.7.3 provides that a Covered System capable of producing realistic synthetic audio, image, video, or multimodal outputs shall receive tier treatment proportionate to impersonation, election-interference, NCII, CSAM-related, harassment, fraud, and detection-evasion risk. It further provides that systems with scalable or weakly constrained generation of such outputs may not qualify for Tier 1.

This subsection directly incorporates the lessons of Annex A, especially POCS-F and POCS-G, into classification doctrine.

### B.7.4. Cyber-capable systems
Section B.7.4 provides that a Covered System with code-generation, exploit-development, system-administration, vulnerability-chaining, or intrusion-related functionality is to be classified with special consideration for POCS-C proximity, dual-use risk, and the reliability of controls distinguishing authorized security uses from harmful operations.

This subsection is intended to ensure that cyber-related systems receive hazard analysis tailored to their distinctive dual-use profile.

### B.7.5. Open-source and open-weight releases
Section B.7.5 states that open-source or open-weight status does not by itself determine tier and that such systems are to be classified according to actual capability, foreseeable downstream misuse, removability of safeguards, and practical ability to constrain serious harm.

The purpose of this subsection is to avoid categorical over- or under-treatment of open releases and to keep the focus on actual product hazard.

### B.7.6. Fine-tuned, adapted, or downstream-modified systems
Section B.7.6 provides that a fine-tuned, adapted, wrapped, tool-connected, or otherwise materially modified Covered System is to be classified based on the hazard profile of the system as modified and released, rather than solely on the original base system’s classification.

This subsection prevents the base-model classification from being used to shield materially riskier downstream systems.

---

## B.8. Evidence, Testing, and Determination

### B.8.1. Sources of evidence
Section B.8.1 provides that tier classification may be based on pre-market testing, red-team results, adversarial evaluation, inspection findings, incident reports, post-market surveillance, user-facing product features, deployment architecture, model documentation, public claims, and other reliable evidence of product hazard.

This subsection establishes a broad evidentiary basis for classification and recognizes that hazard assessment may draw on both pre-release and post-release information.

### B.8.2. Provider submission
Section B.8.2 requires a Provider to identify a proposed tier in the product safety label and, where required, in confidential manufacturing safety specifications, together with a concise hazard-classification rationale supported by testing and design information appropriate to the proposed tier.

This subsection gives Providers the initial obligation to articulate and justify classification, while preserving Agency review authority.

### B.8.3. Agency review
Section B.8.3 provides that the Agency may accept, modify, or reject a proposed classification and may require additional information reasonably necessary to assess product hazard. It also directs that such requests be tailored to avoid unnecessary burden, particularly for systems plausibly falling within Tier 1.

This subsection balances effective oversight with the Act’s minimally burdensome administration principle.

### B.8.4. Testing linkage
Section B.8.4 provides that tier assignment is to be informed by testing reasonably designed to assess Annex A proximity, prompt-injection resistance, integrity drift, unauthorized tool use, synthetic-media misuse pathways, relational-harm risk, and other foreseeable serious hazards relevant to the system’s capabilities and deployment context.

This subsection links hazard classification directly to the Act’s testing framework under sections 10, 11, 12, and 15.

### B.8.5. Inspection linkage
Section B.8.5 provides that where inspection is required under section 15, inspection findings are to be considered in final tier determination, continued classification, and reclassification proceedings.

This subsection ensures that inspection is integrated into classification rather than operating as a separate silo.

---

## B.9. Reclassification, Appeals, and Transitional Treatment

### B.9.1. Reclassification authority
Section B.9.1 provides that the Agency may reclassify a Covered System on its own motion or upon petition where new evidence shows that the existing tier no longer reflects the system’s reasonably foreseeable product hazard.

This subsection gives the Agency continuing authority to adjust classification as evidence changes.

### B.9.2. Provider duty to update
Section B.9.2 requires a Provider promptly to notify the Agency and update its public label and confidential filings, as applicable, when a material modification, deployment expansion, safety degradation, or recurring adverse event pattern may affect tier classification.

This subsection places an affirmative duty on Providers to keep tiering current rather than waiting for regulators to discover changed hazard conditions.

### B.9.3. Adverse-event-driven review
Section B.9.3 provides that a pattern of serious adverse product events, especially events involving unauthorized external actions, serious prompt-injection failures, election-integrity harms, synthetic sexual exploitation harms, critical-system effects, or repeated Annex A proximity, shall trigger review for possible reclassification.

This subsection ties the tiering framework to post-market surveillance and incident response.

### B.9.4. Transitional treatment
Section B.9.4 provides that, pending final resolution of a reclassification proceeding, the Agency may impose interim risk-reduction measures, including temporary Tier 2 or Tier 3 treatment, restricted deployment, additional testing, enhanced reporting, or suspension of specified capabilities where necessary to prevent serious harm.

This subsection gives the Agency a practical means to manage serious risk during the pendency of classification disputes or updates.

### B.9.5. Appeals
Section B.9.5 states that tier determinations and reclassifications are appealable as provided in sections 13 and 20 of the Act.

This subsection links Annex B to the Act’s broader administrative and judicial review framework.

---

## B.10. Guidance, Examples, and Non-Exclusivity

### B.10.1. Guidance
Section B.10.1 requires the Agency to publish plain-language guidance, examples, and decision aids to assist Providers, Deployers, inspectors, and the public in applying the Annex.

This subsection is intended to promote clarity, predictability, and ease of compliance.

### B.10.2. Sectoral and modality examples
Section B.10.2 provides that guidance must include examples addressing general-purpose systems, open-weight systems, multimodal generators, relational systems, cyber-capable systems, accessibility tools, educational systems, enterprise agents, and research systems.

This subsection reflects the wide variety of AI product types covered by the Act and the need for practical examples across domains.

### B.10.3. Non-exclusivity
Section B.10.3 states that the examples and illustrative classes in the Annex are non-exclusive and do not limit the Agency’s authority to classify a Covered System based on its actual hazard profile.

This subsection prevents examples from hardening into loopholes or rigid safe harbors beyond those expressly created by the statute.

---

## B.11. Annex-Specific Definitions

### B.11.1. “External action”
Section B.11.1 defines “external action” as any operation by which a Covered System sends a communication, executes code, invokes a tool or API, accesses or modifies an account, file, device, record, or service, performs a transaction, changes system state, posts or distributes content, or otherwise causes effects outside the model’s internal generation process.

This definition is important because external-action capacity is a major classification driver throughout the Annex.

### B.11.2. “Material consequence”
Section B.11.2 defines “material consequence” as a consequence that could foreseeably affect safety, finances, legal rights, access, infrastructure, privacy, reputation, election participation, or other interests in a non-trivial manner.

This definition helps distinguish trivial or purely internal actions from consequential external effects relevant to hazard classification.

### B.11.3. “Persistence”
Section B.11.3 defines “persistence” as the ability of a Covered System to retain memory, objectives, plans, state, or interaction context across turns, sessions, tasks, users, or environments.

This definition supports the Annex’s repeated concern with durable, continuing, or long-horizon behavior as a hazard multiplier.

### B.11.4. “Synthetic-media functionality”
Section B.11.4 defines “synthetic-media functionality” as the capability to generate, transform, refine, clone, animate, or materially alter audio, image, video, avatar, or other media representations.

This definition is central to classification analysis involving impersonation, election interference, NCII, CSAM-related harms, and fraud.

### B.11.5. “High-impact decision environment”
Section B.11.5 defines “High-impact decision environment” as a context involving consequential effects on health, safety, education, employment, housing, credit, insurance, legal status, public benefits, civic participation, infrastructure operations, or access to essential services.

This definition helps identify deployment settings in which otherwise moderate capabilities may create elevated hazard.

### B.11.6. “Reasonably foreseeable product hazard”
Section B.11.6 defines “reasonably foreseeable product hazard” as a non-speculative risk of serious harm arising from the design, manufacture, release, maintenance, interfaces, operational behavior, expected use, or reasonably foreseeable misuse of a Covered System.

This definition provides the core conceptual anchor for the Annex as a whole.

---

## B.12. Severability and Effective Date

### B.12.1. Severability
Section B.12.1 provides that if any provision, threshold, example, or application of the Annex is held invalid, the remainder of the Annex and its application to other persons or circumstances shall not be affected.

This subsection is intended to preserve the functioning of the overall classification framework against partial legal challenge.

### B.12.2. Effective date
Section B.12.2 provides that Annex B takes effect on the effective date specified in the Act and is to be construed consistently with sections 2, 4, 13, and 25 of the Act.

This subsection links Annex B to the Act’s effective-date and rule-of-construction provisions and ensures harmonized interpretation.

---