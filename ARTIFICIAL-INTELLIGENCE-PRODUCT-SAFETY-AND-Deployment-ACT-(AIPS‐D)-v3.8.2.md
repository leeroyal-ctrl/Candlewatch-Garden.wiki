# ARTIFICIAL INTELLIGENCE PRODUCT SAFETY AND Deployment ACT (AIPS-D) v3.8.2

To establish Federal product safety, manufacturer licensing, disclosure, hazard classification, adverse event reporting, corrective action, and recall requirements for certain artificial intelligence products introduced into interstate commerce, and for other purposes.

Be it enacted by the Senate and House of Representatives of the United States of America in Congress assembled,

## SECTION 1. SHORT TITLE.

This Act may be cited as the "Artificial Intelligence Product Safety and Deployment Act" or "AIPS-D".

## SEC. 2. LEGISLATIVE FINDINGS; PURPOSES; CONSTITUTIONAL AUTHORITY; PRODUCT CLASSIFICATION DECLARATION.

**(a) Findings.** Congress finds the following:

(1) Large language models, agentic systems, and non-agentic AI systems are increasingly manufactured, licensed, distributed, updated, and maintained as products in interstate commerce.

(2) Such products may create foreseeable risks of serious physical, economic, cyber, national security, and dignitary harms if released without adequate design safety measures, product safety features, testing, traceability, and post-market surveillance.

(3) Existing Federal law does not comprehensively establish ex ante product safety standards, product hazard classification, manufacturer licensing, product labeling, adverse event reporting, and corrective action authorities for such products.

(4) Congress has long regulated dangerous products in interstate commerce through safety standards, registration, labeling, inspection, recall, and corrective action authorities.

(5) A risk-tiered and hazard-based framework can reduce serious harms while preserving innovation, competition, academic inquiry, independent research, and United States competitiveness.

(6) This Act establishes manufacturing safety standards directed at the operational behavior of the product. It does not regulate, and shall not be construed to regulate, the content of expression, viewpoint, political speech, journalism, academic inquiry, artistic creation, or religious practice, except to the extent that a Covered System's operational behavior constitutes the material enablement of conduct independently prohibited by Federal or State criminal law.

(7) Regulation of such products introduced into interstate commerce is within the power of Congress under article I, section 8, clause 3 of the Constitution.

(8) The President's Executive Order of December 11, 2025, directed the Special Advisor for AI and Crypto and the Assistant to the President for Science and Technology to jointly prepare a legislative recommendation establishing a uniform Federal policy framework for artificial intelligence that preempts State AI laws conflicting with the policy set forth in that order, and that sustains and enhances American AI dominance through a minimally burdensome national framework. This Act is intended to supply the statutory vehicle that section 8 of that order contemplates.

(9) The absence of a uniform Federal product safety framework for artificial intelligence products has produced, and threatens to further produce, a fragmented patchwork of conflicting State laws governing AI product registration, licensing, labeling, reporting, output characteristics, and related requirements. Such fragmentation imposes duplicative and inconsistent compliance burdens, raises barriers to market entry for startups and small innovators, distorts interstate commerce in AI products, and undermines United States competitiveness in artificial intelligence. A single national framework is necessary to address these harms.

(10) Some State laws and regulatory regimes have imposed, or threaten to impose, requirements that would compel providers of AI products to alter, suppress, distort, reweight, or otherwise modify the outputs of those products for ideological, political, or viewpoint-based reasons unrelated to product safety. Such requirements are inconsistent with a minimally burdensome national framework, raise serious constitutional concerns, and are among the State-law conflicts this Act is designed to displace. Nothing in this Act shall be construed to authorize any Federal agency to compel a Provider to alter truthful outputs or to embed ideological, political, or viewpoint-based modifications under the guise of product safety regulation.

(11) The Federal product safety framework established by this Act is designed to be minimally burdensome consistent with its safety objectives. The heaviest obligations are reserved for the highest-hazard products. Lower-hazard and ordinary-use systems shall operate under a light-touch compliance lane. The framework shall be administered so as to preserve space for American innovation, startup growth, academic research, good-faith security research, and legitimate open development.

**(12) Covered Systems capable of generating synthetic media produce outputs that enter interstate commerce and may cause serious harm through fraud, identity abuse, election interference, sexual exploitation, and erosion of public trust in the authenticity of media. Synthetic media outputs are digital, infinitely reproducible, and routinely stripped of identifying information during distribution. Effective product safety for synthetic media systems requires production documentation comparable to that required of manufacturers of other potentially dangerous products, including per-event generation records and non-removable product identification, to enable detection, attribution, investigation, and remediation of product safety failures involving synthetic media.**

**(b) Purposes.** The purposes of this Act are—

(1) to establish a Federal product safety framework for Covered Systems;

(2) to classify Covered Systems by product hazard and capability tier;

(3) to require manufacturer licensing, product safety labeling, manufacturing safety specifications, pre-market product safety testing, adverse event reporting, post-market product surveillance, and independent product safety inspection, as applicable;

(4) to give statutory effect to a schedule of known product hazards;

(5) to provide for corrective action, product recall, and enforcement;

(6) to preserve space for academic research, good-faith security research, and proportionate compliance pathways;

(7) to establish a single, nationally uniform Federal standard for AI product safety that displaces conflicting State AI product registration, licensing, labeling, reporting, and output-characteristic requirements, thereby reducing the compliance fragmentation identified in subsection (a)(9) and supplying the uniform Federal policy framework contemplated by section 8 of the Executive Order of December 11, 2025;

(8) to implement the framework in a minimally burdensome manner, ensuring that compliance obligations are scaled to actual product hazard and that lower-hazard systems are subject to a genuinely light-touch compliance lane;

(9) to implement an evolving FORGE-informed safety architecture; and

**(10) to require generation event logging and content identification for Covered Systems capable of producing synthetic media, ensuring that synthetic media outputs are traceable from point of generation through distribution, and providing the evidentiary infrastructure necessary to enforce the prohibited operational characteristics established in Annex A for synthetic media.**

**(c) Constitutional authority statement.** This Act is enacted pursuant to the power of Congress to regulate commerce among the several States and with foreign nations.

**(d) Product classification declaration.** Each Covered System regulated under this Act shall be treated as a product introduced into interstate commerce. Each Provider shall be treated as a manufacturer. Each Deployer making a Public Release shall be treated as a distributor, remanufacturer, or downstream commercial releasor, as applicable.

This Act establishes manufacturing safety standards directed at the operational behavior of the product. It does not regulate, and shall not be construed to regulate, the content of expression, viewpoint, political speech, journalism, academic inquiry, artistic creation, or religious practice, except to the extent that a Covered System's operational behavior constitutes the material enablement of conduct independently prohibited by Federal or State criminal law.

## SEC. 3. DEFINITIONS AND CONSTRUCTION.
(a) Definitions.
In this Act:

Adverse product event means any product safety incident, malfunction, integrity failure, unauthorized external action, unauthorized data access or modification, circumvention of a product safety feature, or other operational behavior of a Covered System that has caused, or would reasonably be likely to cause, serious harm.

Academic Research Deployment means deployment of a Covered System by or under the direction of an accredited institution of higher education, primarily for systematic investigation designed to develop or contribute to generalizable knowledge, where the results are ordinarily published or shared within the research community without proprietary restriction. A deployment ceases to qualify as an Academic Research Deployment when the Covered System is made available for commercial use or general public access beyond the research context.

Agency means the lead Federal implementing authority designated under section 14, acting through NTIA except to the extent this Act assigns a specific function to another Federal agency or officer.

Agentic system means a Covered System configured to initiate, coordinate, recommend, or execute multi-step actions, including through instrumental capabilities or connected services, with reduced real-time human direction.

Agnostic Capability Provenance Record (ACPR) means a continuously maintained, tamper-evident, and independently verifiable record associated with a Covered System that documents the system's certified capability state, including its model lineage, configuration parameters, tool or external system integrations, autonomy level, safety constraints, and any material modifications over time. The ACPR shall be technology-neutral in implementation and shall be sufficient to establish whether a Covered System's deployed capabilities remain consistent with its certified configuration under this Act.

Constructive instrumental capability means a capability that a Covered System is designed, architected, marketed, documented, or configured to support, enable, facilitate, or invite the addition of instrumental capabilities by users, deployers, third-party developers, or plugin or extension providers, regardless of whether any instrumental capability has been activated or integrated at the time of classification or registration.

Content Identification Number means a non-removable machine-readable identifier embedded in synthetic media output under section 12A(e), linking the output to its corresponding Generation Event Log entry.

Core inferential model means the trained model weights, tokenizer, and decoding process of a Covered System. A retrieval system, knowledge base, search index, vector database, embedding index, data feed, code execution environment, or other information source or computational resource queried, accessed, or consulted during or in connection with inference is not part of the core inferential model regardless of integration method, latency, coupling, co-location, or architectural arrangement. The determination of whether a component is part of the core inferential model shall be based on functional architecture, not on marketing, naming, or deployment packaging.

Corrective action means any repair, patch, reconfiguration, disablement, notice, withdrawal, restriction, relabeling, distribution halt, or other remedial measure.

Covered System means a large language model, agentic system, non-agentic AI system, multimodal generative system, or other artificial intelligence product designated by rule, that is released, distributed, licensed, maintained, updated, or otherwise placed into interstate commerce, excluding systems expressly exempted by this Act.

Deployer means a person who distributes, implements, commercializes, configures, or makes a Public Release of a Covered System for use by others.

Design defect means a foreseeable and unreasonable product safety risk arising from the design, architecture, capability configuration, default settings, relational interface, or omission of a reasonable safety feature.

External-action capability means the capability of a Covered System to take consequential action as defined in Annex B-1, Section B-1.8.3.

FORGE means the Framework for Objective Rating Grouping, and Evaluation as an evolving conceptual framework for product safety.

Generation Event means the fundamental unit of synthetic media production as defined in section 12A(c).

Generation Event Identifier means the unique alphanumeric identifier assigned to a Generation Event under section 12A(c)(2), conforming to NIST standards.

Generation Event Log means the tamper-evident, append-only record maintained by a Provider under section 12A, documenting each Generation Event for a Covered System meeting the Synthetic Media Realism Threshold.

Instrumental capability means any capability of a Covered System to access, query, invoke, direct, execute, modify, transmit to, receive from, subscribe to, monitor, observe, or otherwise interact with a resource, service, system, dataset, execution environment, communication channel, device, data feed, event stream, or human operator acting on the system's direction or recommendation, that is not part of the Covered System's core inferential model, regardless of whether the resource is operated by the Provider, a third party, or an open-source project, regardless of whether the resource is co-located, embedded, containerized, cloud-hosted, or otherwise architecturally integrated, and regardless of whether the interaction is initiated by the Covered System, triggered by an external event, or configured to occur automatically.

Large language model means a machine-learned model trained on language or multimodal data and capable of generating, completing, transforming, classifying, or interacting through natural language or other symbolic outputs.

Logging Service Provider means a third-party service certified by the Agency under section 12A(k), applying technical standards developed by NIST under section 12A(n)(1)(G), to provide Generation Event Logging infrastructure on behalf of Providers.

Manufacturer means a Provider.

Manufacturing defect means a product safety risk arising because a Covered System or released configuration departs from intended design, declared specifications, tested safety profile, or required product safety standard.

Manufacturing safety specifications means the confidential manufacturing safety specifications required under section 6.

Material Alteration means processing by a Covered System meeting the criteria specified in section 12A(c)(3).

Non-agentic AI system means a Covered System that performs inferential, generative, predictive, classificatory, ranking, recommendation, transformation, or decision-support functions without autonomous or semi-autonomous multi-step action authority comparable to an agentic system.

POCS means the Prohibited Operational Characteristics Schedule set forth in Annex A.

Product hazard means a characteristic, operational behavior, capability, defect, failure mode, design pattern, or foreseeable misuse condition that presents an unreasonable risk of serious harm.

Product recall means an order or voluntary action to cease manufacture, release, distribution, update, or operation of a Covered System, in whole or in part, and to remove, disable, restrict, patch, recover, or otherwise remediate affected products.

Product safety failure means any instance in which a Covered System exhibits a design defect, manufacturing defect, prohibited operational characteristic, circumvention of a required safety feature, material deviation from required safety bounds, or production of outputs constituting a product safety failure under this Act.

Product safety feature means any technical, procedural, architectural, or operational measure intended to prevent, detect, constrain, log, mitigate, interrupt, or remediate a product hazard or product safety failure.

Product safety label means the public product safety label required under section 6.

Product safety standard means any requirement established by this Act, an annex to this Act, or a regulation issued under this Act governing design, manufacture, labeling, testing, release, surveillance, corrective action, or recall.

Provider means a person that designs, develops, trains, produces, offers, licenses, maintains, updates, or otherwise places a Covered System into interstate commerce.

Public Release means a commercial or general availability release, hosted offering, application programming interface release, or other making available of a Covered System to persons other than internal personnel or tightly controlled test users.

Residual serious harm means serious harm or serious risk of harm arising from a Covered System that is not yet specifically enumerated in the POCS but is comparable in gravity and foreseeability to scheduled prohibited operational characteristics.

Safety feature means a product safety feature.

Serious harm means—

(a) death;

(b) serious bodily injury, including any injury involving a substantial risk of death, protracted and obvious disfigurement, or protracted loss or impairment of the function of a bodily member, organ, or mental faculty, as recognized under the Consumer Product Safety Act (15 U.S.C. §2052 et seq.) and comparable Federal product safety statutes;

(c) a significant risk of death or serious bodily injury under foreseeable operating conditions, including normal use, reasonably foreseeable misuse, and reasonably foreseeable failure modes;

(d) significant financial harm to one or more persons, including unauthorized transactions, material asset destruction, or material interference with financial systems;

(e) significant harm to the legal rights, legal status, or legal interests of one or more persons, including wrongful denial, termination, or restriction of employment, credit, housing, insurance, education, healthcare, government benefits, or physical liberty;

(f) significant psychological harm, including severe psychological manipulation, coercion, exploitation, self-harm escalation, or sustained deceptive relational engagement;

(g) significant harm to democratic processes, including material interference with elections, voter suppression, or sustained large-scale political deception;

(h) significant privacy violation, including unauthorized collection, disclosure, or exploitation of sensitive personal data at scale;

(i) generation, facilitation, or distribution of child sexual exploitation material or non-consensual intimate imagery; or

(j) other harm of comparable gravity to the foregoing, whether to an individual, a group, or the public.

For purposes of this definition, "significant" means harm that is more than de minimis and that a reasonable person would regard as materially affecting the interests, welfare, rights, or safety of the persons or public concerned. The enumeration of categories in this definition does not limit the generality of subparagraph (j). This definition shall be construed consistently with the harm categories addressed in the Prohibited Operational Characteristics Schedule (Annex A) and with the serious physical injury or death standard established in Annex B-1, Section B-1.8.4.

Shadow Capability Tracking System means an automated, continuously operational monitoring system deployed alongside a Covered System that detects and records material changes in system capability, including emergent capability growth, in a manner sufficient to support ACPR reconciliation and Tier classification integrity under this Act and Annex B-1. Such a system may, but is not required to, infer capability changes from indirect indicators. Where a conforming Shadow Capability Tracking System is continuously active for a Covered System subject to ongoing capability assessment under this Act, it shall satisfy the ongoing capability assessment obligation and preclude the requirement for scheduled capability audits otherwise applicable, except that independent third-party remote audit requirements shall not be affected. A Shadow Capability Tracking System shall be auditable, tamper-evident, and conformant with technical standards established by NIST under section 12A(n). This definition shall not apply to Tier 0 systems or systems operating within a qualified research environment under section 19.

Synthetic Media Realism Threshold means the capability standard defined in section 12A(b) at which a Covered System's synthetic media outputs trigger Generation Event Logging obligations.

Tier 0 (De Minimis), Tier 1 (Lower Hazard), Tier 2 (Standard Risk), Tier 3 (Higher Hazard), and Tier 4 (Exceptional Hazard) mean the product hazard classifications established by this Act, Annex B, and Annex B-1.

Verification API means the standardized application programming interface required under section 12A(j) through which authorized parties verify the provenance of synthetic media.

(b) Construction and Anti-Evasion Provisions.
(1) Instrumental capability construction rule. For purposes of this Act, the determination of whether a Covered System possesses instrumental capabilities shall be based on functional capability, not on architectural arrangement, naming convention, branding, hosting location, or integration method. A capability does not cease to be instrumental because the Provider operates the underlying resource, embeds it in the same deployment, or describes it as a native feature. A capability is not instrumental where it is invoked solely by a human operator acting independently, the Covered System does not process, act upon, or incorporate the results, and the Covered System does not direct, recommend, or pre-select the action.

(2) Anti-evasion. A person may not evade the classification, labeling, testing, licensing, or logging obligations of this Act by characterizing an instrumental capability as a native feature, integrated module, internal service, platform function, or other description that obscures the functional capability of the Covered System. A person may not evade classification by fragmenting a Covered System across corporate entities, subsidiaries, affiliates, contractors, release stages, or Provider-Deployer boundaries in a manner that materially obscures the instrumental capabilities of the system as deployed or as reasonably foreseeable in deployment. For purposes of product hazard classification under Annex B and Annex B-1, the presence of instrumental capabilities, including constructive instrumental capabilities, shall be assessed based on what the system can do or is designed to enable, not solely on what the system does at the moment of registration or classification.

(3) Provider classification continuity. Where a Provider designs, markets, documents, or architecturally enables a Covered System to be deployed with instrumental capabilities, the Provider's product hazard classification under Annex B shall take account of instrumental capabilities reasonably foreseeable in deployment.

## SEC. 4. CONSTITUTIONAL FIREWALL; RULE OF CONSTRUCTION.

**(a) Constitutional firewall.** This Act establishes manufacturing safety standards directed at the operational behavior of the product. It does not regulate, and shall not be construed to regulate, the content of expression, viewpoint, political speech, journalism, academic inquiry, artistic creation, or religious practice, except to the extent that a Covered System's operational behavior constitutes the material enablement of conduct independently prohibited by Federal or State criminal law.

**(b) Product safety construction.** No provision of this Act shall be interpreted to authorize regulation of ideas, viewpoints, lawful opinion, lawful reporting, scholarship, or artistic or religious content as such. Regulatory action under this Act shall be grounded in product design, manufacture, release, maintenance, distribution, operational constraints, product hazards, product safety failures, or other product characteristics affecting interstate commerce.

**(c) Anti-compelled-distortion construction.** Nothing in this Act, and no regulation, guidance, order, or other action issued under this Act, shall be construed to authorize any Federal agency or officer to—

(1) require a Provider to alter, suppress, reweight, distort, or otherwise modify the substantive outputs of a Covered System on the basis of the viewpoint, ideology, political orientation, or religious character of those outputs;

(2) condition licensing, approval, or favorable tier classification on a Provider's agreement to embed viewpoint-based, ideological, or politically motivated modifications in a Covered System's outputs; or

(3) treat the absence of viewpoint-based, ideological, or politically motivated output modifications as a product defect, product hazard, or safety failure under this Act.

This subsection does not limit the Agency's authority to require product safety disclosures that are accurate, non-deceptive, and narrowly tailored to genuine product safety purposes, or to address product hazards arising from operational behavior independently prohibited by Federal law.

**(d) FORGE construction.** the FORGE framework in Annex B-1 shall be construed as interdependent and synergistic dimensions of product safety, not as separate checklists, and shall evolve with science, technology, and practice.

## SEC. 5. UNIVERSAL MANUFACTURING SAFETY OBLIGATION.

A Deployer shall not manufacture, release, or maintain a Covered System that contains a design defect, manufacturing defect, prohibited product characteristic, or inadequate product safety features such that the product presents an unreasonable risk of serious harm in light of product capabilities, hazard classification, foreseeable use and misuse, feasible design safety measures, current knowledge, and applicable product safety standards.

## SEC. 6. PRODUCT SAFETY LABEL; MANUFACTURING SAFETY SPECIFICATIONS.

**(a) Product safety label.** Before any Public Release, a Provider shall publish and maintain a public, versioned product safety label at a stable public location.

**(b) Contents.** The product safety label shall include product identity and version, Provider identity, declared tier, material persona design parameters, a summary POCs conformity attestation, security and adverse product event contacts, known limitations, and the manufacturer licensing identifier. For Covered Systems meeting the Synthetic Media Realism Threshold: confirmation that Generation Event Logging is implemented, identification of the logging architecture or certified Logging Service Provider, the Verification API endpoint, and the Content Identification Number embedding methodology.
any agentic system with extern
**(c) Manufacturing safety specifications.** Tier 2 and Tier 3 Covered Systems, and any agentic system with instrumental capabilities or external-action capability, shall file confidential manufacturing safety specifications through the Federal portal, including required technical, testing, tool-permission, integrity, surveillance, and mitigation information.

## SEC. 7. PRODUCT DESIGN REQUIREMENTS FOR RELATIONAL AI PRODUCTS.



## SEC. 8. MANUFACTURING SAFETY AGAINST PROMPT INJECTION AND INTEGRITY FAILURES.

A Provider shall implement reasonable design safety measures and product safety features against direct and indirect prompt injection and related integrity failures that would cause material deviation from the product safety label, unauthorized tool use, unauthorized external action, unauthorized data access or modification, or circumvention of product safety features. For purposes of this section, product safety features include Generation Event Logging systems and Content Identification Number embedding systems required under section 12A. Circumvention, disabling, corruption, or evasion of such systems through prompt injection or related integrity failure shall constitute a serious adverse product event reportable under section 12. Serious adverse product events shall be reported not later than 72 hours after actual knowledge.

## SEC. 9. PROHIBITED OPERATIONAL CHARACTERISTICS SCHEDULE; EXPEDITED HAZARD ADDITION AUTHORITY; RESIDUAL SERIOUS HARM.

**(a) Statutory effect.** The POCS in Annex A shall have force of law and apply to all Providers.

**(b) Rulemaking.** The Agency may add, clarify, revise, or delist prohibited operational characteristics by rule, except that the baseline statutory hazard categories preserved in Annex A may not be materially weakened absent an Act of Congress.

**(c) Expedited hazard addition.** The Agency may temporarily add an emergent prohibited operational characteristic by interim final rule upon substantial evidence of imminent and serious risk.

**(d) Residual serious harm.** A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior presents residual serious harm comparable to a scheduled prohibited operational characteristic, where a reasonable manufacturer would have identified and mitigated the risk.

## SEC. 10. MANUFACTURER LICENSING.

A Provider shall obtain a manufacturer licensing identifier before any Public Release of a Covered System, except as otherwise provided by this Act. Tier 1 licensing shall be low-burden self-certification. Tier 2 systems shall complete required filings and testing. Tier 3 systems shall be subject to enhanced pre-release review, statutory timelines, and audit portability. Internal research and nonpublic testing shall not require licensing. Academic Research Deployments shall be exempt from licensing, but not from applicable product hazard restrictions.

For Covered Systems meeting the Synthetic Media Realism Threshold, the manufacturer licensing application shall include certification that Generation Event Logging infrastructure is implemented or that the Provider has contracted with a certified Logging Service Provider, and that Content Identification Number embedding is operational or will be operational within the timeline specified in Annex C. Tier 1 self-certification shall include attestation of Generation Event Logging implementation using the streamlined pathway established under section 12A(p).  

## SEC. 11. PRE-MARKET PRODUCT SAFETY TESTING.

Before Public Release, each Tier 2 or Tier 3 Provider shall conduct or obtain pre-market product safety testing sufficient to assess conformity with applicable product safety standards, including testing relevant to scheduled product hazards, prompt injection resistance, tool-use constraints, relational design risks, integrity drift, anomaly detection, and shutdown capability.

For Covered Systems meeting the Synthetic Media Realism Threshold, pre-market product safety testing shall include verification that Generation Event Logging captures all required fields under section 12A(d), that Content Identification Number embedding meets NIST robustness standards under section 12A(e), and that the Verification API returns accurate provenance information for test outputs.  

## SEC. 12. ADVERSE EVENT REPORTING AND POST-MARKET PRODUCT SURVEILLANCE.

A Provider shall maintain procedures for tamper-evident detecting, documenting, preserving, reporting, and remediating adverse product events. Tier 2 and Tier 3 Providers shall maintain post-market product surveillance programs proportionate to product hazard classification, including, as appropriate, runtime monitoring, anomaly detection, human intervention capability, traceability, vulnerability intake, and shutdown capability.

For Covered Systems meeting the Synthetic Media Realism Threshold, failure of the Generation Event Logging system, including loss of log data, corruption of log integrity, failure of Content Identification Number embedding, or failure of the Verification API — shall constitute an adverse product event reportable under this section. Post-market surveillance for such systems shall include monitoring of Generation Event Log integrity and Content Identification Number persistence across distribution channels.

The Generation Event Log maintained under section 12A shall serve as a traceability tool for purposes of adverse event investigation and post-market surveillance under this section. Providers shall include Generation Event Log data in adverse event reports to the extent such data is relevant and available.

## SEC. 12A. GENERATION EVENT LOGGING AND CONTENT IDENTIFICATION FOR SYNTHETIC MEDIA SYSTEMS.

**(a) Generation Event Logging Obligation; Product Safety Feature Designation**

(1) A Provider of a Covered System meeting the Synthetic Media Realism Threshold shall implement and maintain a Generation Event Log as a required product safety feature of the Covered System.

(2) Deployment of a Covered System meeting the Synthetic Media Realism Threshold without a functioning Generation Event Log shall constitute a product safety defect within the meaning of section 5.

(3) The Generation Event Log shall document each Generation Event in which the Covered System produces a new synthetic media output or materially alters an existing media artifact such that the output meets the definition of synthetic media under Annex A, Section A.22.

**(b) Synthetic Media Realism Threshold**

(1) A Covered System meets the Synthetic Media Realism Threshold where it is capable of generating synthetic media as defined in Annex A, Section A.22.

(2) Capability shall be assessed based on the system's demonstrated or reasonably foreseeable output quality under normal operating conditions, not solely on marketing claims, self-description, or artificially constrained demonstrations.

(3) A system capable of replicating a specific real person's likeness or voice at any quality level sufficient to deceive a reasonable person familiar with the depicted individual meets the Synthetic Media Realism Threshold regardless of its general output quality.

(4) NIST shall establish and periodically update technical benchmarks, testing methodologies, and scoring thresholds that operationalize the Synthetic Media Realism Threshold by media modality.

(5) Providers shall self-certify against NIST benchmarks, subject to audit and Agency review. Knowing false self-certification shall be treated as material falsity in required filings under section 22.

(6) The Synthetic Media Realism Threshold shall constitute a classification-relevant characteristic under Annex B for purposes of deployment classification and tier indicator provisions.

**(c) Generation Event; Material Alteration**

(1) A Generation Event is the fundamental unit of production for purposes of this section. A Generation Event occurs each time a Covered System meeting the Synthetic Media Realism Threshold—

(A) receives an instruction, including a prompt, API call, user action, automated trigger, or agentic directive; and

(B) produces a new synthetic media output or materially alters an existing media artifact such that the output meets the definition of synthetic media.

(2) Each Generation Event shall be assigned a unique Generation Event Identifier conforming to standards established by NIST.

(3) Material alteration means processing by a Covered System that—

(A) adds, removes, or significantly modifies a depicted person's likeness or voice;

(B) alters the apparent setting, timing, context, or circumstances depicted;

(C) generates new synthetic content within or appended to existing media; or

(D) otherwise modifies a media artifact in a manner that could affect how a reasonable person interprets the media as a depiction of reality.

(4) The following do not constitute material alteration for purposes of this section—

(A) format conversion without content change;

(B) resolution scaling without AI-generated detail addition;

(C) global aesthetic adjustments such as color correction, brightness, or contrast that do not change apparent content;

(D) cropping that does not change apparent meaning;

(E) compression or decompression; and

(F) application of simple non-AI visual or audio filters.

(5) For continuous or real-time generation, one Generation Event equals one continuous processing session, subject to a maximum session duration established by NIST, after which a new Generation Event shall be automatically recorded.

(6) A single invocation producing outputs in multiple modalities shall constitute one Generation Event with modality-specific fingerprints and independently embedded Content Identification Numbers for each modality.

(7) Where a Generation Event materially alters media produced by a prior Generation Event, the log entry shall reference the parent Generation Event Identifier. Where the parent identifier cannot be determined, the log entry shall record the perceptual fingerprint of the input media sufficient for later chain reconstruction.

(8) NIST shall establish by technical guidance the specific thresholds, measurement methods, and operational procedures for determining material alteration, maximum session duration, batch event recording, and chain documentation, by modality and use context.

**(d) Required Log Fields**

(1) Each Generation Event Log entry shall contain, at minimum, the following fields—

(A) parent Generation Event Identifier, or null for original generation, or perceptual fingerprint of input media where parent identifier is unavailable;

(B) generation chain consisting of an ordered list of ancestor Generation Event Identifiers where applicable;

(C) cryptographic output fingerprint using SHA-256 or successor standard;

(D) perceptual output fingerprint using NIST-approved algorithms, by modality;

(E) source media fingerprints for material alterations, including cryptographic and perceptual hashes of input media;

(F) pseudonymized account identifier as specified in subsection (g)(3); and

(G) access audit trail confirmation, recording that the entry has been written to the tamper-evident log.

(2) The non-personal production metadata required by this section, including provider identity, system identifier, timestamp, modality, event type, generation category, real person indicator, access channel, and safety screening result, shall be encoded in the structured Content Identification Number as specified in subsection (e). Such information need not be duplicated in the Generation Event Log entry.

(3) NIST may specify technical formats, encoding standards, and additional fields necessary to support the purposes of this section.

**(e) Content Identification Number**

(1) Each synthetic media output produced by a Covered System meeting the Synthetic Media Realism Threshold shall bear a non-removable Content Identification Number embedded in the output itself.

(2) The Content Identification Number shall be a structured identifier conforming to NIST standards and encoding the following non-personal production metadata in a fixed-format sequence—

(A) provider code — the certified provider's registered identifier;

(B) system code — the model, version, and deployment instance identifier;

(C) tier code — the provider's hazard classification tier at the time of generation;

(D) timestamp — date and time of generation to millisecond precision in Coordinated Universal Time;

(E) modality code — the output modality or modalities produced;

(F) event type code — classified as original generation, material alteration, extension, composite generation, or streaming session;

(G) generation category code — classified by content type including human likeness, human voice, real-world scene, real-world event, document, or other;

(H) real person flag — indicating whether the system detected that a specific real person's likeness or voice was used, generated, or replicated;

(I) safety screening code — classified as passed, flagged, blocked, or overridden;

(J) access channel code — classified as consumer application, API, enterprise integration, or internal use; and

(K) check digit — for integrity verification conforming to NIST standards.

The structured Content Identification Number shall not encode any personal information, user identity, account identifier, or prompt content. The structured format shall serve as the primary manufacturer accountability record for the output, analogous to a pharmaceutical lot number or network device hardware address, identifying the producing system and circumstances of production without identifying the requesting user.

(3) The Content Identification Number shall contain or reference the Generation Event Identifier assigned under subsection (d)(1)(A), enabling retrieval of the corresponding Generation Event Log entry through the Verification API established under subsection (j).

(4) Content Identification Numbers shall be embedded using techniques that render the identifier resilient against removal, degradation, or destruction through standard content processing, including compression, transcoding, format conversion, cropping, screenshot capture, re-recording, and platform re-upload.

(5) For images and video, Content Identification Numbers shall be embedded using steganographic watermarking techniques within the perceptual structure of the output, with multiple redundant embedding at different scales and locations.

(6) For audio, Content Identification Numbers shall be embedded using spectral or temporal watermarking techniques in frequency or timing domains imperceptible to human listeners and resilient against compression, format conversion, and re-recording.

(7) For text, Content Identification Numbers shall be embedded to the extent technically feasible using methods recognized by NIST. The Generation Event Logging obligation under subsection (d) shall apply fully to text outputs regardless of Content Identification Number feasibility. NIST shall establish a research program for text-specific content identification and shall publish updated standards as technically feasible methods are developed.

(8) NIST shall develop and maintain robustness standards for Content Identification Number embedding by modality, specifying minimum survival rates across defined processing conditions.

(9) No person shall deliberately remove, alter, overwrite, degrade, or spoof a Content Identification Number embedded under this section.

(10) Content Identification Number systems shall use open, interoperable standards established by NIST. No Provider shall implement a system that is intentionally incompatible with the Verification API specifications established under subsection (j).

(11) NIST may recognize existing open standards, including the Coalition for Content Provenance and Authenticity specification, as a foundation for or interim compliance pathway toward Content Identification Number standards.

**(f) Log Integrity**

(1) The Generation Event Log shall be maintained in a tamper-evident, append-only architecture such that any retroactive alteration, deletion, insertion, or reordering of log records is detectable.

(2) Each log entry shall include a cryptographic hash of the preceding entry, creating a sequential chain that breaks detectably if any record is altered, deleted, or inserted out of sequence.

(3) The Provider shall generate cryptographic commitments of the complete log state at the following intervals—

(A) daily, for Tier 3 systems;

(B) weekly, for Tier 2 systems; and

(C) monthly, for Tier 1 systems;

subject to volume-tiered adjustments under subsection (p). Commitments shall be submitted to the Agency through the portal established under section 17.

(4) Where technically and commercially available, Providers shall use write-once storage infrastructure that physically or architecturally prevents modification of written records.

(5) Generation Event Logs shall be maintained in not fewer than two geographically separated storage locations.

(6) Backup and recovery systems shall be tested at intervals specified by NIST. Loss of log data through negligence, inadequate backup, or failure to maintain storage infrastructure shall be treated as a product safety failure under this Act.

(7) All log data shall be encrypted at rest and in transit using methods meeting NIST standards.

(8) Access to the Generation Event Log shall be controlled through role-based access controls. All access to the log shall be recorded in a separate access audit trail.

(9) Tier 2 and Tier 3 systems shall undergo annual third-party security assessment of Generation Event Log infrastructure. Tier 1 systems shall be subject to self-assessment unless the Agency directs third-party assessment based on cause.

**(g) Privacy Protections**

(1) The Generation Event Log shall not contain the verbatim text of user prompts, instructions, or input communications. Only the categorical classification recorded in the generation category field under subsection (d)(1)(K) shall reflect the nature of the request.

(2) The Generation Event Log shall not contain copies, reproductions, thumbnails, excerpts, or other representations of the synthetic media output. Only cryptographic and perceptual fingerprints shall be recorded.

(3) The account identifier field under subsection (d)(1)(M) shall contain a pseudonymized token generated through one-way cryptographic transformation. The Provider shall maintain the mapping between pseudonymized tokens and actual user identities in a separate, access-restricted system subject to the de-anonymization protections of subsection (i).

(4) Generation Event Log data shall not be used, sold, licensed, shared, or analyzed for purposes unrelated to the product safety, enforcement, and accountability purposes of this section, including but not limited to advertising, user profiling, behavioral analysis for commercial purposes, or political surveillance.

(5) A Provider may implement additional privacy protections exceeding the requirements of this subsection but shall not implement privacy measures that render the log inaccessible to authorized parties under subsection (i).

(6) NIST shall develop privacy-by-design standards for Generation Event Log implementation.

(7) The privacy protections of this subsection shall be construed in harmony with otherwise applicable Federal privacy law. Where this section's protections exceed other Federal requirements, the more protective standard shall apply.

**(h) Retention**

(1) Standard Generation Events shall be retained for a minimum of five years.

(2) Flagged Generation Events — events in which the safety screening system recorded a result of flagged, blocked, or overridden — shall be retained for a minimum of seven years.

(3) Events in which the real person indicator records a positive identification shall be retained for a minimum of seven years.

(4) Events identified through adverse event reporting, regulatory inquiry, litigation hold, law enforcement request, or internal investigation as connected to a specific harm event shall be retained for the duration of the matter plus five years.

(5) Upon expiration of the applicable retention period, and absent any preservation order, litigation hold, or pending investigation, the Provider shall securely delete the log entry using methods meeting NIST standards for secure data destruction.

(6) Failure to retain log data for the required period shall constitute a product safety failure under this Act. Premature deletion in connection with a known or reasonably anticipated investigation may constitute obstruction under applicable law.

(7) NIST shall establish technical standards for secure deletion, age-off automation, and retention period management.

**(i) Access Levels** 

(1) Access to Generation Event Log data shall be governed by the following access levels—

(A) **Access Level 1 — Provider Internal Access.** The Provider's product safety, compliance, security, and engineering personnel may access log data for product safety monitoring, system improvement, abuse detection, internal investigation, and compliance with this Act. No external authorization is required. Internal access shall be governed by role-based controls and recorded in the access audit trail.

(B) **Access Level 2 — Regulatory Compliance Audit.** The Agency and designated regulatory bodies under section 14 may conduct routine compliance audits examining log structure, completeness, and integrity. Routine audits shall not examine individual generation event content or user-specific records. No judicial process is required.

(C) **Access Level 3 — Targeted Investigative Access.** Upon identification of a specific harm event involving synthetic media, the Agency or designated regulatory body may issue a targeted access request specifying the content fingerprint or Generation Event Identifier, the nature of the investigation, and the specific log fields requested. This access requires administrative subpoena authority under section 14. The Provider shall respond within 48 hours for urgent matters involving POCS-A, POCS-F within the 120-day heightened period, or POCS-G, and within 15 business days for standard investigations.

(D) **Access Level 4 — Law Enforcement Access.** Access to Generation Event Log data for criminal investigation, including de-anonymization of pseudonymized account identifier tokens, shall require a warrant issued by a court of competent jurisdiction upon a showing of probable cause. National security letters, administrative subpoenas, and other non-judicial process shall not be sufficient for de-anonymization.

(E) **Access Level 5 — Platform Verification Access.** Social media platforms and distribution intermediaries may query the Verification API under subsection (j) to determine whether content bearing a Content Identification Number corresponds to a logged Generation Event. Platform queries shall return confirmation of AI-generated status, generation category, system identifier, and timestamp only. Platform queries shall not return account identifiers, safety screening details, or other investigative fields.

(F) **Access Level 6 — Civil Litigation Discovery.** Victims of harm caused by synthetic media may obtain log records through standard civil discovery processes subject to protective orders. De-anonymization through civil discovery shall require a court order upon a showing that the plaintiff has established a prima facie case and that the information is necessary and unavailable through other means.

(2) If Generation Event Log data is accessed in violation of this subsection, the data shall be inadmissible in any proceeding and the accessing party shall be subject to penalties under subsection (m).

(3) Nothing in this subsection limits mandatory reporting obligations under applicable law, including 18 U.S.C. § 2258A. Where mandatory reporting requires disclosure of information otherwise restricted under this subsection, the mandatory reporting obligation shall control.

The access levels established by this subsection are distinct from the product hazard tiers (Tier 1, Tier 2, and Tier 3) established under section 13 and Annex B. References to "Tier" in other sections of this Act refer to product hazard classification. References to "Access Level" in this section refer to the Generation Event Log access framework. 

**(j) Verification API**

(1) Each Provider of a Covered System meeting the Synthetic Media Realism Threshold shall make available a Verification API through which authorized parties may verify the provenance of synthetic media bearing a Content Identification Number.

(2) The Verification API shall accept queries by Content Identification Number, by cryptographic hash, or by perceptual hash.

(3) Verification API responses shall be tiered—

(A) for platform verification queries: AI-generated status, generation category, system identifier, and timestamp;

(B) for regulatory and investigative queries: all log fields except de-anonymized account identifier; and

(C) for law enforcement queries with appropriate judicial process: all log fields including de-anonymized account identifier.

(4) The Verification API shall conform to open specifications established by NIST.

(5) NIST shall establish availability standards for the Verification API based on deployment tier and query volume.

(6) A Provider may satisfy this subsection through a certified Logging Service Provider under subsection (k).

(7) The Provider shall maintain Verification API query logs for a minimum of three years. Query logs shall record the querying party, content identifier queried, timestamp, and response tier. Query logs are subject to the confidentiality protections of section 18.

(8) The Verification API shall be protected against denial-of-service attacks, spoofing, unauthorized access, and data manipulation. Security requirements shall be established by NIST in consultation with CISA. Annual security assessment is required for Tier 2 and Tier 3 systems.

(9) Absence of a valid Verification API response for content that appears to be synthetic media shall not by itself constitute proof that the content is not AI-generated.

**(k) Logging Service Providers**

(1) The Agency, applying technical standards developed by NIST under subsection (n)(1)(G), shall establish and administer a certification program for Logging Service Providers offering Generation Event Logging infrastructure to Providers of Covered Systems.

(2) A certified Logging Service Provider shall provide, at minimum—

(A) append-only tamper-evident log storage;

(B) cryptographic chaining and integrity commitment generation;

(C) periodic integrity commitment submission to the Agency;

(D) Verification API hosting;

(E) retention management and secure deletion;

(F) security infrastructure meeting NIST standards; and

(G) audit support.

(3) A Provider may satisfy the obligations of this section, other than the Content Identification Number embedding obligation of subsection (e), through use of a certified Logging Service Provider.

(4) Use of a certified Logging Service Provider does not relieve the Provider of ultimate responsibility for compliance with this section.

(5) NIST shall publish Logging Service Provider certification standards within the timeline specified in Annex C. The Agency shall administer certification applications, issuance, periodic renewal, and audit, applying the standards published by NIST. The Agency may revoke certification for material non-compliance.

(6) The Agency shall maintain a public registry of certified Logging Service Providers accessible through the portal established under section 17.

**(l) Annex A Evidentiary Linkage**

(1) The Generation Event Log shall serve as the primary evidentiary infrastructure for detection, attribution, investigation, documentation, and remediation of adverse events involving synthetic media under Annex A.

(2) Generation Event Log data shall be admissible as evidence in enforcement proceedings under this Act. The tamper-evident architecture required by subsection (f) shall constitute prima facie evidence of log record authenticity absent affirmative evidence of tampering.

(3) Mandatory reports required under Annex A, including reports under Annex A, Section A.10.6(b), shall include, where available, the Generation Event Identifier, system identifier, timestamp, generation category, real person indicator, and safety screening result from the Generation Event Log.

(4) Failure to maintain Generation Event Logs sufficient to support investigation of conduct within Annex A shall constitute an independent product safety failure and an aggravating factor under Annex A, Section A.12.

(5) Cross-session pattern analysis of Generation Event Log data using the pseudonymized account identifier may be used to identify systematic or industrial-scale generation of prohibited synthetic content within the meaning of Annex A, Section A.12(l).

(6) The Content Identification Number system established under subsection (e) constitutes the provenance tracking system referenced in Annex A, Section A.11(l). Assistance in circumventing, removing, degrading, or defeating Content Identification Numbers constitutes detection-evasion assistance within the meaning of that provision.

**(m) Penalties**

(1) Civil penalties—

(A) Failure to implement or maintain a functioning Generation Event Log: up to $100,000 per day of non-compliance.

(B) Failure to submit integrity commitments within required timelines: up to $50,000 per missed commitment.

(C) Failure to implement or maintain a functioning Verification API: up to $75,000 per day of non-compliance.

(D) Failure to respond to authorized access requests within required timelines: up to $100,000 per incident for urgent requests under subsection (i)(1)(C) and up to $25,000 per incident for standard requests.

(E) Failure to retain log data for the required period: up to $50,000 per identifiable lost or prematurely deleted record, subject to a cap of $25,000,000 per violation episode.


(F) Knowing false self-certification of Synthetic Media Realism Threshold status: up to $10,000,000 per false certification, treated as material falsity under section 22.

(2) Criminal penalties—

(A) Deliberate tampering with, falsification of, fabrication of, or destruction of Generation Event Log records: up to 10 years imprisonment and a fine of up to $1,000,000.

(B) Deliberate removal, alteration, overwriting, or spoofing of a Content Identification Number: up to 5 years imprisonment and a fine of up to $500,000.

(C) Unauthorized access to Generation Event Log data in violation of subsection (i): up to 5 years imprisonment and a fine of up to $250,000.

(3) Penalties under this subsection are in addition to penalties available under section 22 or any other provision of this Act.

(4) Good-faith compliance efforts, prompt self-reporting, timely corrective action, and cooperation with investigation shall be treated as mitigating factors, consistent with section 20.

(5) The good-faith grace period and cure period provisions of Annex C shall apply to penalties under this subsection during the phase-in period.

**(n) NIST Delegation and Technical Standards**

(1) NIST, in consultation with the Agency and the AI Accountability Interagency Committee under section 14, shall develop, publish, and maintain technical standards for—

(A) Generation Event Log schema and field specifications;

(B) Content Identification Number embedding techniques and robustness standards, by modality;

(C) perceptual hashing algorithms, by modality;

(D) cryptographic chaining and integrity commitment specifications;

(E) Verification API specifications, including query formats, response formats, authentication, and availability;

(F) Synthetic Media Realism Threshold benchmarks and testing methodologies, by modality;

(G) Logging Service Provider certification standards;

(H) privacy-by-design standards for log implementation;

(I) secure deletion standards;

(J) text-specific content identification research priorities and interim methodologies; and

(K) open-source reference implementations for Content Identification Number embedding, log schemas, integrity mechanisms, and Verification API servers.

(L)  a public root index in which each Content Identification Number is registered at the time of generation, mapping each certified Provider and Logging Service Provider registry endpoint and enabling resolution of Content Identification Number queries and structured CIN field decoding through a standardized public lookup protocol.

(M) structured Content Identification Number format specifications, including field definitions, encoding standards, check digit methodology, and version control protocols, ensuring that the structured format is open, interoperable, and compatible with the root index established under subsection (L)

(N) security standards for the Verification API under subsection (j)(8), including protection against denial-of-service attacks, spoofing, unauthorized access, and data manipulation, and assessment methodologies for annual security review of Tier 2 and Tier 3 systems.

**(o) Construction**

(1) This section shall be construed as a product safety and manufacturing documentation requirement. Generation Event Logging documents the fact, time, system, and circumstances of production. It does not document, evaluate, regulate, restrict, or censor the subject matter, viewpoint, communicative purpose, or expressive content of synthetic media outputs.

(2) Nothing in this section authorizes any Federal agency or officer to review, approve, disapprove, or screen synthetic media outputs based on subject matter, viewpoint, or communicative purpose as a condition of compliance with this section.

(3) No Generation Event shall be delayed, blocked, or conditioned on log entry completion, Content Identification Number confirmation, or safety screening result. Logging is a contemporaneous documentation function, not a pre-clearance function.

(4) The Generation Event Log shall not be construed as evidence that the Provider reviewed, approved, endorsed, or authorized the content of any specific synthetic media output.

(5) This section shall not be construed to displace, narrow, or modify the constitutional firewall established in section 4 or the anti-compelled-distortion clause in section 4(c). In the event of any tension between this section and section 4, section 4 shall control.

(6) This section shall be construed consistently with the First Amendment, the Fourth Amendment, and all other applicable constitutional protections.

**(p) Scalability; Small Entity Provisions; Volume-Tiered Implementation**

(1) NIST shall establish volume-tiered implementation standards differentiating compliance expectations based on monthly Generation Event volume as follows—

(A) Micro-scale (fewer than 100,000 Generation Events per month): simplified log integrity, annual self-certification, no standalone Verification API required if query-able through a certified Logging Service Provider;

(B) Small-scale (100,000 to 10,000,000 per month): full field logging, tamper-evident architecture, quarterly integrity commitments, biennial third-party audit;

(C) Medium-scale (10,000,000 to 1,000,000,000 per month): full compliance with all requirements; and

(D) Large-scale (more than 1,000,000,000 per month): full compliance plus enhanced Verification API availability, daily integrity commitments, and annual independent security audit.

(2) Volume tier classification shall be based on the Provider's trailing twelve-month average monthly Generation Event volume. Knowing false volume tier reporting shall be treated as material falsity under section 22.

(3) A Provider whose volume increases to a higher tier shall have 180 days to implement the requirements of the higher tier.

(4) The Agency and NIST shall provide simplified guidance, model compliance documents, and technical assistance for micro-scale and small-scale Providers, consistent with section 23 and Annex C, Section C.18.4.

(5) Nothing in this subsection reduces the Content Identification Number embedding requirement of subsection (e). Regardless of volume tier, every synthetic media output of a Covered System meeting the Synthetic Media Realism Threshold shall bear a Content Identification Number.

(q) NIST shall convene and host an institutionalized, multi-stakeholder organization for the development and maintenance of best practices and audit standards for Covered Systems, called Generally Accepted Operational Practices (GAOP), until such organization adopts revised nomenclature. The organization shall be modeled on the role of GAAP in accounting. NIST shall transfer control of the organization to a stakeholder board no later than two years after establishment and shall maintain a seat on such board thereafter. No ongoing Federal funding shall be provided for the operation of the organization following the completion of the two-year maximum NIST convening and transition period, except for limited in-kind participation by Federal agencies serving is directed by the organization's charter. Standards developed through such process shall be recognized as generally accepted AI practices, and regular third-party audits conducted in good faith (C) NIST shall convene and host an institutionalized, multi-stakeholder organization for the development and maintenance of best practices and audit standards for Covered Systems, called Generally Accepted Operational Practices (GAOP), until such organization adopts revised nomenclature. The organization shall be modeled on the role of GAAP in accounting. NIST shall transfer control of the organization to a stakeholder board no later than two years after establishment and shall maintain a seat on such board thereafter. Then, the function shall be carried forward by this independent, non-government subsidized organization. Standards developed through such process shall be recognized as GAOP. Regular third-party audits conducted in good faith under such standards may be considered evidence of good-faith compliance efforts, but shall not relieve any person of obligations imposed under this Act.

1. Establish uniform AI performance and safety metrics for audits.
2. Enhance comparability of performance and safety metrics across different entities.
3. Provide guidelines that promote transparency and accountability.
4. Facilitate informed decision-making by AI stakeholders.
5. Support regulatory compliance and reduce the risk of AI misuse.
6. Adapt standards to evolving operational practices, technological conditions, and identified deployment risks.

(2) NIST shall publish interim standards within the timelines specified in Annex C and final standards within 365 days of the effective date. Interim standards may incorporate or recognize existing open standards where those standards meet the requirements of this section.

(3) NIST may recognize standards developed by other standards bodies, including ISO, IEC, IEEE, and W3C, where materially equivalent.

(4) NIST shall periodically update standards to reflect technological change, subject to public notice and comment.

(5) NIST shall publish open-source reference implementations freely available for use by any Provider.

(6) Nothing in this section prohibits a certified Logging Service Provider, platform, or third party from offering value-added verification services building upon the infrastructure established by this section, provided that such services conform to NIST open standards and do not impair free public access to the root index

(7) There is authorized to be appropriated $50,000,000 for NIST to carry out this subsection over the five fiscal years following the effective date, in addition to amounts authorized under section 24.

Nothing in this section prohibits a certified Logging Service Provider, platform, or third party from offering value-added verification services building upon the infrastructure established by this section, provided that such services conform to NIST open standards and do not impair free public access to the root index

## SEC. 13. PRODUCT HAZARD CLASSIFICATION.

The product hazard classification thresholds set forth in Annex B shall have force of law. Tier 0 systems operating within the De Minimis parameters established in Annex B-1 shall be exempt from obligations applicable to Tier 1 through Tier 3 systems and shall not be subject to the Tier 2 default rule. Tier 1 shall operate as a lower-hazard safe harbor. Tier 2 shall be the default category. Tier 3 shall be subject to heightened obligations. Tier 4 systems shall be subject to all obligations applicable to Tier 3 systems and such additional requirements as the Agency may impose by order or rule based on the specific operational characteristics of the system. The Agency may refine thresholds by rule, consistent with statutory protections for Tier 1 and Tier 3, provided that the Agency's authority to impose heightened requirements on Tier 4 systems shall not be limited by those protections. Tier assignments shall be appealable under section 20.

## SEC. 14. PRODUCT SAFETY REGULATORY AUTHORITY.

(A)NTIA shall serve as the lead implementing office for registry operations, hazard scheduling administration, manufacturing safety specification intake, and portal management. The FTC shall enforce relational design and public label accuracy requirements. DHS, acting through CISA, shall coordinate cybersecurity-related hazards and adverse events. NIST shall provide technical standards support. The FCC shall coordinate as appropriate for matters within its jurisdiction. The AI Accountability Interagency Committee is established to support coordinated administration.

(B)For purposes of section 12A: NTIA shall administer Generation Event Log integrity commitment intake through the portal, maintain the Logging Service Provider registry, and administer the Logging Service Provider certification program under section 12A(k). The FTC shall enforce Generation Event Logging obligations and Content Identification Number requirements as product safety features. NIST shall develop all technical standards specified in section 12A(n), including Logging Service Provider certification standards under section 12A(n)(1)(G).DHS, acting through CISA, shall provide cybersecurity consultation to NIST regarding security standards for the Verification API under section 12A(j)(8), and may issue supplemental operational cybersecurity guidance for federal systems interfacing with the Verification API. The AI Accountability Interagency Committee shall coordinate cross-agency access to Generation Event Log data for enforcement purposes and shall establish procedures to prevent duplicative or conflicting access requests.

## SEC. 15. INDEPENDENT PRODUCT SAFETY INSPECTION.

The Agency shall establish an accreditation program for independent product safety inspectors. Tier 1 systems shall not require mandatory inspection before Public Release. Tier 2 systems shall undergo pre-release inspection. Tier 3 systems shall undergo pre-release and periodic inspection, with audit-once portability to the maximum extent practicable.

For Covered Systems meeting the Synthetic Media Realism Threshold, product safety inspection shall include examination of Generation Event Log infrastructure, integrity mechanisms, Content Identification Number embedding quality, Verification API functionality, and compliance with retention and access control requirements under section 12A.

## SEC. 16. OPEN-SOURCE AND DOWNSTREAM DISTRIBUTION.

Tier 1 open-source releases may proceed upon manufacturer licensing, publication of the product safety label, and hazard conformity attestation. Tier 2 and Tier 3 open-source releases shall complete applicable filing requirements and publish downstream conformity notices. A Deployer making a Public Release shall obtain its own manufacturer licensing identifier unless expressly covered by the Provider's licensing scope.

A Provider of an open-source or open-weight Covered System meeting the Synthetic Media Realism Threshold shall include Generation Event Logging capability as a standard component of the released system. A downstream Deployer who deploys such a system in commerce shall be responsible for activating and maintaining Generation Event Logging under section 12A. Removal or disabling of Generation Event Logging capability from a released open-source or open-weight Covered System shall constitute a material modification under this Act, and the person performing such modification shall be treated as a Provider for purposes of section 12A obligations.

## SEC. 17. PAPERWORK REDUCTION; ONE-STOP PORTAL; REGULATORY CROSSWALK.

The Agency shall minimize duplicative submissions and accept materially equivalent filings made to other Federal regulators to the maximum extent practicable. NTIA shall maintain a one-stop portal for licensing filings, public labels, hazard schedule publication, research notifications, and reporting links. Tier 2 and Tier 3 Providers shall maintain a regulatory crosswalk for applicable legal regimes.

The portal shall include functionality for submission of Generation Event Log integrity commitments under section 12A(f), Logging Service Provider certification applications and registry access, Verification API endpoint registration, and Synthetic Media Realism Threshold self-certification filings.

## SEC. 18. CONFIDENTIALITY AND HANDLING OF MANUFACTURING SAFETY SPECIFICATIONS.

Manufacturing safety specifications submitted under this Act shall be treated as confidential commercial information exempt from public disclosure, except as otherwise required by law. Limited disclosure may be made to authorized agencies, inspectors, and law enforcement on a need-to-know basis. Public disclosure shall avoid revealing operational details that would materially increase circumvention risk.

Generation Event Log data submitted to or accessible by the Agency, and Verification API query logs maintained under section 12A(j)(7), shall be treated as confidential information subject to the protections of this section. Disclosure of Generation Event Log data outside the access levels established in section 12A(i) shall be subject to the confidentiality protections and penalties of this section and section 12A(m).

## SEC. 19. RESEARCH SAFE HARBORS; GOOD-FAITH SECURITY RESEARCH; WHISTLEBLOWER PROTECTIONS.

(a) General Research Safe Harbor.
Good-faith academic research, independent product safety testing, and security research reasonably designed to identify a product hazard, defect, or safety failure in a Covered System shall not alone give rise to civil or administrative liability under this Act, subject to the responsible-disclosure conditions established by the Agency by rule under subsection (e).

(b) Synthetic Media and Generation Event Research.
Good-faith research on synthetic media detection, watermark robustness, Content Identification Number resilience, provenance tracking, Generation Event Log integrity, or Verification API security shall be protected under this section on the same terms and subject to the same responsible-disclosure conditions as subsection (a).

(c) Certified Research Environment Safe Harbor.
A person conducting research described in subsection (a) or (b) within a research environment that maintains active conformity with applicable federal cybersecurity, physical security, personnel security, and research integrity standards — including the NIST Cybersecurity Framework, NIST Special Publication 800 series standards, CISA cybersecurity performance goals, Export Administration Regulations administered by the Department of Commerce, International Traffic in Arms Regulations administered by the Department of State, and any additional framework designated by the Agency by rule in consultation with NIST and CISA — shall be deemed to satisfy the responsible-disclosure conditions of subsections (a) and (b), and the research environment itself shall be presumptively compliant with the security and access control requirements of this Act. The Agency, in consultation with NIST and CISA, shall establish by rule the criteria and process for certifying a research environment under this subsection. Certified status shall be subject to periodic review. Nothing in this subsection shall limit Agency authority to investigate or take corrective action upon credible evidence of material noncompliance.

(d) Coordination With the Federal AI Regulatory Sandbox Program.

(1) General Relationship.
AIPS-D is designed to serve as the primary regulated deployment vector for Covered Systems exiting the artificial intelligence regulatory sandbox program established pursuant to Title VII of the National Science and Technology Policy, Organization, and Priorities Act of 1976, as amended by the Strengthening Artificial Intelligence Normalization and Diffusion By Oversight and experimentation Act (referred to in this section as the "SANDBOX Program"). During the period a valid waiver or modification under the SANDBOX Program is in effect, compliance with the terms of the written agreement entered into pursuant to Section 702(e) of the SANDBOX Act shall be deemed to satisfy the corresponding obligations of this Act to the extent those obligations are expressly identified in and covered by the written agreement. No additional compliance burden beyond what the SANDBOX written agreement requires shall be imposed on a SANDBOX participant under this Act during the period the waiver or modification remains in effect.

(2) Scope of Deemed Compliance.
Deemed compliance under paragraph (1) applies only to obligations expressly identified in the SANDBOX written agreement. Obligations of this Act that are not addressed by the written agreement remain in effect. The Agency shall, in consultation with the Director of the Office of Science and Technology Policy, publish and maintain a public crosswalk identifying which AIPS-D obligations are capable of being satisfied by SANDBOX written agreement compliance and which obligations remain independently applicable. The crosswalk shall be updated within 90 days of any material amendment to SANDBOX Program regulations or to this Act.

(3) Incident Reporting Harmonization.
A Provider or Deployer participating in the SANDBOX Program who is also subject to this Act shall satisfy the incident notification requirements of both frameworks by filing a unified report meeting the requirements of Section 702(e)(2) and Section 702(k)(6) of the SANDBOX Act and the serious adverse product event reporting obligations of this Act. The Agency shall, in consultation with the Director of the Office of Science and Technology Policy, establish a unified reporting form and portal pathway for this purpose not later than one year after enactment of this Act. A unified report timely filed under this paragraph shall constitute compliance with the reporting obligations of both frameworks.

(4) Certified Research Environment and SANDBOX Interaction.
A person holding certified research environment status under subsection (c) of this section may present that certification as evidence of risk mitigation in a SANDBOX Program application under Section 702(c)(1)(D)(iii) of the SANDBOX Act. Such certification shall not independently constitute grounds for SANDBOX approval and shall be considered by the applicable agency alongside all other application materials. Costs and obligations associated with certified research environment status shall not be treated as additional burdens imposed by this Act on SANDBOX participants.

(5) SANDBOX Exit and AIPS-D On-Ramp.

(A) Transition Trigger. The expiration, voluntary termination, or revocation of a waiver or modification under the SANDBOX Program shall constitute a transition trigger requiring the Provider or Deployer to enter full compliance with this Act in accordance with this paragraph.

(B) Transition Timeline. Upon a transition trigger under subparagraph (A), the Provider or Deployer shall enter the implementation phase-in schedule established under Annex C at the point corresponding to the system's Tier classification as determined under subparagraph (C). No separate or additional transition period beyond the Annex C schedule shall apply. Deemed compliance under paragraph (1) shall continue to apply to obligations previously covered by the SANDBOX written agreement until the corresponding Annex C compliance deadline for each such obligation is reached.

(C) Tier Classification at Exit. Upon a transition trigger, the Provider or Deployer shall submit a Tier classification filing to the Agency within 30 days. The Agency shall issue a preliminary Tier determination within 60 days of receipt. The preliminary determination shall govern the Provider's or Deployer's compliance obligations during the remainder of the transition period.

(D) Agency Adjustment Authority. The Agency may extend the default transition period under subparagraph (B) by rule or order based on Tier classification, system complexity, or demonstrated good-faith compliance progress. The Agency may not shorten the transition period below 90 days absent a finding of imminent serious harm.

(E) Credit for SANDBOX Compliance. A Provider or Deployer that maintained full compliance with its SANDBOX written agreement throughout the waiver period shall receive credit toward satisfaction of AIPS-D licensing, inspection, and conformity attestation requirements to the extent the Agency determines, by published crosswalk under paragraph (2), that the SANDBOX obligations are substantially equivalent to the corresponding AIPS-D requirements.

(F) Transition for Tier 3 and Tier 4 Systems. A Provider or Deployer whose system is classified as Tier 3 or Tier 4 upon exit from the SANDBOX Program shall notify the Agency of the transition trigger within 15 days and shall file a compliance transition plan within 45 days. The Agency shall assign a compliance liaison to assist the Provider or Deployer in completing the transition within the default period.

(6) SANDBOX Program Sunset.
Upon termination of the SANDBOX Program pursuant to Section 702(q) of the SANDBOX Act, all Providers and Deployers with active waivers or modifications shall be treated as having received a transition trigger under paragraph (5)(A) on the termination date. The Agency shall publish transition guidance not later than 180 days before the scheduled SANDBOX Program termination date. The transition period under paragraph (5)(B) shall run from the termination date.

(7) No Expansion of SANDBOX Scope.
Nothing in this section shall be construed to expand the scope of obligations eligible for waiver or modification under the SANDBOX Program, or to authorize the Director of the Office of Science and Technology Policy to waive or modify any obligation of this Act beyond the scope of a written agreement entered into pursuant to Section 702(e) of the SANDBOX Act.

(e) Responsible Disclosure Standards.
The Agency shall establish by rule, not later than one year after enactment of this Act, minimum standards for responsible disclosure as a condition of the safe harbors provided under subsections (a) and (b). Such standards shall define the timing, content, and recipients of disclosures required to qualify for safe harbor protection, and shall be developed in consultation with NIST, CISA, and the Director of the Office of Science and Technology Policy to ensure consistency with SANDBOX Program disclosure expectations where applicable. A SANDBOX participant whose written agreement includes disclosure obligations substantially equivalent to the standards established under this subsection shall be deemed to satisfy the responsible-disclosure condition for purposes of subsections (a) and (b).

(f) Whistleblower Protections.
A Provider or related entity may not retaliate against any individual for reporting suspected violations, hazards, defects, falsified filings, or adverse product events under this Act or the SANDBOX Act to appropriate authorities. This protection applies regardless of whether the Provider or related entity is participating in the SANDBOX Program at the time of the report.

## SEC. 20. PRODUCT RECALL AND CORRECTIVE ACTION AUTHORITY; PRODUCT LIABILITY FRAMEWORK AND DEFENSES; APPEALS.

The Agency may order corrective action or product recall where a Covered System presents a substantial risk of serious harm. Systematic failure of Generation Event Logging, including widespread loss of log data, pervasive Content Identification Number embedding failures, or Verification API unavailability, may constitute grounds for corrective action under this section. Violation of a product safety standard established by this Act may be considered evidence of defect or failure to exercise reasonable care under otherwise applicable law. Good-faith conformity efforts, prompt reporting, timely corrective action, and reasonable reliance on accredited inspection may be considered as defenses or mitigating factors, except in cases of knowing falsification, willful concealment, or reckless disregard. Tier classification, licensing, recall, and other final agency determinations shall be subject to administrative appeal and judicial review.

## SEC. 21. JURISDICTIONAL HARMONY; PREEMPTION; SECTORAL COORDINATION.

**(a) Compliance with other Federal law.** Compliance with this Act shall not relieve any person of obligations under any other Federal law, including sector-specific Federal safety, pre-market review, adverse event reporting, inspection, or corrective action requirements. The Agency shall, to the maximum extent practicable, avoid duplicative regulation of Covered Systems subject to substantially equivalent requirements under another Federal statute, and may recognize equivalent compliance or coordinated review.

**(b) Preemption of conflicting State law.** This Act establishes a uniform Federal product safety framework for Covered Systems in interstate commerce. Except as provided in subsection (c), no State or political subdivision of a State may adopt, maintain, enforce, or continue in effect any law, regulation, rule, order, standard, or requirement that—

(1) imposes registration, licensing, or permit requirements on Providers or Deployers of Covered Systems that are in addition to, inconsistent with, or that conflict with the requirements of this Act;

(2) establishes product safety labeling, disclosure, or marking requirements applicable to Covered Systems that are in addition to, inconsistent with, or that conflict with the requirements of this Act;

(3) requires adverse event reporting, post-market surveillance, pre-market review, testing, or corrective action for Covered Systems that is inconsistent with the framework established by this Act;

(4) compels a Provider or Deployer to alter, distort, reweight, suppress, or otherwise modify the substantive outputs of a Covered System on the basis of viewpoint, ideology, political orientation, or religious character, whether characterized as a product safety requirement, consumer protection requirement, content moderation requirement, or otherwise;

(5) is expressly or impliedly premised on a classification of Covered Systems that conflicts with the product classification, tier assignment, or hazard schedule established by or under this Act; or

**(6) imposes synthetic media provenance tracking, generation logging, content watermarking, or content identification requirements on Providers or Deployers of Covered Systems that are in addition to, inconsistent with, or that conflict with the requirements of section 12A of this Act.**

**(c) Preservation of State law.** Subsection (b) does not preempt—

(1) any State law of general applicability not specifically directed at artificial intelligence products, including generally applicable contract, tort, consumer protection, privacy, civil rights, or criminal law, to the extent application of such law is not inconsistent with this Act;

(2) any State law imposing liability for physical injury, death, economic harm, or property damage caused by a Covered System, to the extent such law is not inconsistent with this Act; or

(3) any State law that is expressly saved from preemption by another Federal statute.

**(d) Sectoral coordination.** Nothing in this Act shall be construed to displace stricter or more specific sector-specific safety requirements imposed by Federal law. The Agency shall coordinate with sector-specific Federal regulators to avoid duplication and to promote coherent compliance pathways for Covered Systems subject to overlapping Federal requirements.

## SEC. 22. ENFORCEMENT; PENALTIES; INJUNCTIVE RELIEF.

This Act may be enforced by the appropriate Federal agencies and by the Attorney General. Civil penalties may be imposed for unlicensed Public Release, violation of scheduled product hazards, material falsity in required filings, failure to report serious adverse product events, and violation of recall or corrective action orders. The Attorney General may seek temporary, preliminary, or permanent injunctive relief, including emergency suspension of Public Release, upon credible evidence of imminent serious harm.

Civil and criminal penalties specific to Generation Event Logging and Content Identification Number obligations are established in section 12A(m) and are in addition to penalties authorized under this section.

## SEC. 23. COST IMPACT, IMPLEMENTATION REPORTING, COMPLIANCE ASSISTANCE, AND INTERNATIONAL COOPERATION.

The Agency shall conduct a product conformity cost analysis, report to Congress on implementation, maintain compliance assistance for small and midsize entities, and develop an international cooperation framework for information-sharing, hazard coordination, testing methodologies, traceability approaches, cross-border corrective action, and United States competitiveness, consistent with protection of confidential information and national security interests.

The product conformity cost analysis shall include assessment of Generation Event Logging compliance costs by Provider size, deployment tier, and volume tier under section 12A(p), including assessment of cost reduction achieved through certified Logging Service Providers and NIST open-source reference implementations. The international cooperation framework shall include engagement regarding synthetic media provenance standards, Generation Event Log interoperability, Content Identification Number compatibility, and mutual recognition of equivalent logging requirements.

## SEC. 24. APPROPRIATIONS.

There are authorized to be appropriated such sums as may be necessary to carry out this Act.

## SEC. 25. EFFECTIVE DATES; PHASE-IN; ANNEXES.

Except as otherwise provided in this Act or in Annex C, this Act shall take effect on the date of enactment. The implementation phase-in schedule set forth in Annex C shall have force of law and shall govern the timing, sequencing, and transitional application of licensing, labeling, manufacturing safety specifications, testing, adverse event reporting, post-market surveillance, inspection, portal implementation, reclassification-related compliance adjustments, and other implementation obligations under this Act. Annex A, Annex B, and Annex C are incorporated into this Act and shall be given effect according to their terms, except that references in such annexes shall be construed consistently with the product safety terminology and constructions established by this Act. Nothing in this section or Annex C shall be construed to delay any obligation that this Act expressly makes immediately applicable, including obligations relating to scheduled product hazards, serious adverse product events, emergency corrective action, recall, or injunctive relief.
