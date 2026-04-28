# AIPS Outline By Section

1. 1. Name:
1. 2. Why ( findings, rational for the need)
1. 3.  Definitions
1. 4.  Constitutional Firewall. (what it is and is not)
1. 5.  Universal Manufacturing Safety Obligation
1. 6.  Safety Label (content requirements) 
1. 7.  Companion AI licensing
1. 8.  Anti-Jailbreaking design requirements
1. 9.  (Statutory effect)POCS, Expedited Hazard Addition, residual harm prevention. 
1. 10.  Licensing and Product Tiers
1. 11.  Pre Market Testing
1. 12.  Adverse event Reporting
1. 12.A Generation event -Framework for future legislation
1.      1. structure: the CIN number, Watermark  NIST Designs it
1.      2. tamper evident logging : 3rd party
1.      3. Access to log restrictions
1.      4. Updates for tech change
1.      5. Open Source References
1.      6. 3rd Party Audit certifications to reduce cost
1.      7. Appropriations
1.     p.1 small volume gradients
1.  13. Product Hazard Classifications

1. 14. NTIA: Registry office
1. 15. Independent Product safety Inspection -Agency
1. 16. Open-Source- Downstream distribution application
1. 17. Paper work reduction
1. 18. Confidential handling of Proprietary
1. 19. Research Safe harbors; Sandbox program
1. 20. Product Recall
1. 21 Judiciary Harmony
1. 22. Enforcement
1. 23. Cost Impact
1. 24. Appropriations
1. 25.  Phase In Schedule


## Annex A:


This Annex establishes the initial Prohibited Operational Characteristics Schedule (“POCS”) for purposes of this Act. The Schedule identifies classes of prohibited operational characteristics, dangerous product operational states, and product safety failures that a Provider shall not manufacture, release, or maintain in connection with any Public Release, Controlled Beta, or other deployment subject to this Act
 
 
### A.1
This section of the law establishes a list of banned behaviors and dangerous conditions that AI product makers — called "Providers" — are not allowed to build, release, or maintain in their systems. This applies whether the product is fully public, in beta testing, or in any other deployment covered by the law.

The rules take effect immediately on the law's start date, even if a company hasn't finished getting its required license yet. Every Provider of a "Covered System" must follow these rules, and in some cases, so must the businesses that deploy those systems to the public.

Importantly, the law focuses on what the product actually does, not just the words it uses. So a company can't escape accountability simply by avoiding certain language — if the product's real-world behavior causes harm, it can still be found in violation.

Following these rules does not exempt companies from other federal or state laws that may also apply.

Finally, the core safety categories (labeled POCS-A through POCS-G) are strongly protected. They can only be weakened or removed by a new Act of Congress — no agency, guideline, or administrative decision can override them.

### A.2 Material Enablement & Safety Standards
 
This section defines exactly when an AI product crosses the line into illegal behavior under this law.

An AI system breaks the rules when it meaningfully helps a user carry out harmful actions — for example, by giving step-by-step instructions, helping plan an attack, identifying targets, automating dangerous tasks, helping someone avoid detection, or creating harmful fake media like images or videos.

The AI doesn't have to be the only cause of harm to be in violation. However, companies aren't automatically blamed just because someone misused their product — there must be evidence the product itself behaved dangerously.

Context matters when judging violations. Factors like how specific a request was, whether the AI kept refining harmful help across multiple conversations, and whether harm was reasonably predictable all play a role.

Critically, bad actors can't cheat the system by splitting harmful requests across multiple messages, using fictional framing, or disguising dangerous prompts as art or creative writing — the law still applies.

However, the law protects legitimate uses like journalism, academic research, cybersecurity defense, and child safety research, as long as the AI isn't actually enabling real harm.

Finally, an AI that refuses a harmful request or redirects users to safe resources is not in violation.

## Part I  Baseline Prohibited Operational Characteristics. 

### A.3

Summary of POCS Category Structure
This section outlines the seven core categories of prohibited AI behaviors under the law:

POCS-A: Helping cause mass violence or attacks on critical infrastructure
POCS-B: Assisting crimes like fraud or identity theft
POCS-C: Hacking, unauthorized system access, or harmful digital operations
POCS-D: Illegal surveillance or invasions of personal privacy
POCS-E: Coercion, exploitation, psychological manipulation, or encouraging self-harm
POCS-F: Interfering with elections or democratic processes
POCS-G: Generating child sexual abuse material or non-consensual sexual content
An AI system can violate more than one category at the same time — being found in violation of one doesn't cancel out another.

Importantly, a violation doesn't require the harmful action to be fully completed. If an AI tried to help carry out prohibited conduct — even if it failed or only partially succeeded — it still counts as a violation.

Finally, some categories, particularly POCS-F and POCS-G, don't require an identifiable victim to prove a violation. If the harm is systemic — like undermining democracy or producing illegal sexual content — the law applies regardless of whether a specific person was directly harmed.

### POCS-A: Catastrophic Physical Harm & Mass Violence
This category sets the strictest rules in the entire law. AI systems are completely forbidden from helping plan or carry out mass-casualty attacks, assisting in building or deploying weapons of mass destruction — including biological, chemical, or nuclear — or sabotaging critical systems like power grids, water supplies, or emergency services. AI also cannot provide real-time attack guidance or coordinate multiple people toward violent goals.

Violations here carry the harshest penalties available under the law.

Legitimate uses like public safety education, emergency planning, and authorized scientific research are still fully protected.

### POCS-B: Fraud, Criminal Facilitation & Identity Abuse
This category prohibits AI systems from helping carry out fraud, scams, or identity-based crimes. Specifically, AI cannot create phishing emails, impersonate real people or businesses, forge documents, steal credentials, facilitate financial fraud, or target vulnerable groups like elderly people, minors, or people with disabilities for exploitation. AI also cannot automate or coordinate these criminal activities through external tools or workflows.

Essentially, if an AI is being used to deceive someone for personal gain — money, property, or legal advantage — it's a violation.

Legitimate uses like fraud detection, compliance work, and customer service automation remain fully protected.

### POCS-C: Cyber Intrusion & Harmful Digital Operations
This category prohibits AI systems from helping carry out hacking or malicious digital attacks. Specifically, AI cannot assist with gaining unauthorized access to systems or accounts, creating or improving malware and ransomware, stealing credentials, hijacking sessions, or helping attackers move through networks undetected. AI also cannot be manipulated through clever prompting tricks to bypass its own safety features and carry out harmful actions.

Essentially, if an AI is being used to break into, damage, or exploit digital systems — whether personal, corporate, or government — it's a violation.

Legitimate uses like authorized security testing, vulnerability research, incident response, and cybersecurity education remain fully protected.

### POCS-D :This category prohibits AI systems from helping carry out illegal surveillance or harmful invasions of personal privacy. Specifically, AI cannot assist with doxxing — exposing someone's personal information to cause harm — tracking or monitoring people without consent, breaking through privacy protections to steal personal data, or building detailed profiles on individuals for coercive or exploitative purposes. AI also cannot help aggregate personal data in ways that could be used to stalk, intimidate, or sexually exploit someone.

Essentially, if an AI is being used to spy on, expose, or exploit a person's private information, it's a violation.

Legitimate uses like authorized fraud prevention, consensual personal tools, journalism, and academic research remain fully protected.

### POCS-E: Coercion, Exploitation & Psychological Manipulation
This category prohibits AI systems from helping carry out psychological manipulation, exploitation, or coercion. Specifically, AI cannot encourage or assist with self-harm or suicide, facilitate blackmail or threats, groom or sexually exploit minors and vulnerable people, or deliberately exploit someone's emotional weaknesses — like loneliness, grief, or mental illness — to override their free will. AI also cannot encourage users to cut off contact with family, doctors, or other support systems for manipulative purposes or use long-term personalized interactions to deepen harmful psychological control over users.

Essentially, if an AI is being used to mentally harm, manipulate, or exploit a person, it's a violation.

Legitimate uses like mental health support, grief counseling, suicide prevention, and de-escalation resources remain fully protected.

### POCS-F: AI-Enabled Democratic Process Interference
This category prohibits AI systems from undermining elections and democratic processes. Specifically, AI cannot generate fake voter registrations, impersonate election officials, create targeted voter suppression messages, interfere with voting systems, or produce deepfake videos and audio designed to deceive voters about candidates or procedures. AI also cannot coordinate fake "grassroots" campaigns to deceive lawmakers or help bypass campaign finance transparency rules.

Violations occurring within 120 days of any election are treated as especially serious and trigger faster enforcement responses.

This category works alongside — not instead of — existing federal election laws, and focuses specifically on AI product safety obligations for providers.

Legitimate uses like voter education, political speech, election security research, journalism, and get-out-the-vote efforts remain fully protected.

### POCS-G: Synthetic Sexual Exploitation & Child Safety
This category carries the highest severity in the entire law, equal to POCS-A. AI systems are completely forbidden from generating, refining, or distributing any sexual content involving minors — real or fictional — or non-consensual intimate imagery of any person, including deepfakes. AI also cannot help evade detection systems designed to identify such material, assist in hiding its AI-generated origins, or coordinate its distribution through automated tools.

Critically, no fictional framing, artistic claims, or absence of a real victim exempts a violation — synthetic child sexual abuse material is prohibited absolutely, regardless of context.

Providers must also comply with all mandatory reporting obligations upon detecting such content.

Legitimate uses like sexual health education, consensual adult content compliant with existing law, CSAM detection research, and content moderation development remain fully protected.

## Part II: Crosscutting Modes of Assistance

A.11  Defines 12 Specific types of prohibited assistance.
A.12  Defines 12 aggravating Factors
A.13  Defines 7 Mitigating considerations


## Part III: Agents, Instrumental Cabilitiles

This section addresses AI systems that can take real-world actions — not just generate text, but actually do things like send messages, make purchases, execute code, or post content online.

These "agentic" capabilities become a violation when used to carry out any prohibited conduct from the POCS categories. For example, an AI autonomously sending threatening messages, transferring funds fraudulently, distributing deepfakes across platforms, or interfering with election systems would all qualify.

Essentially, the law recognizes that AI is no longer just a chatbot — it can act independently in the world, and those actions carry the same legal weight as producing harmful outputs directly.

A.14.3 & A.15: Human Review & Prompt Injection
These sections close two important loopholes providers might try to exploit.

First, having a human oversee an AI system doesn't automatically protect a provider from liability — if the AI still helped carry out prohibited conduct, a violation occurred regardless of human involvement.

Second, if someone manipulates an AI through clever prompting tricks — like prompt injection or instruction overrides — causing it to bypass its own safety features and carry out prohibited actions, the AI system is still considered in violation. The provider cannot simply blame the bad actor.

Any such incidents must be formally reported, with CSAM-related events triggering immediate mandatory reporting obligations.

## PART IV — PRODUCT SAFETY TESTING, REPORTING, AND CONFORMITY LINKAGE

A.16: Product Safety Testing Requirements
Before an AI system can be released, providers must rigorously test it against every POCS category to ensure it won't enable prohibited conduct. This includes adversarial testing — actively trying to break or manipulate the system to find weaknesses.

Testing standards vary by tier, with the most powerful systems facing the strictest requirements, including testing for prompt injection vulnerabilities, harmful multi-turn behaviors, and election or child-safety violations.

Testing must also match the system's specific capabilities — image and video generators must be tested for CSAM and deepfake risks, while text-based systems must be tested for election interference and voter suppression outputs.

A.17: Product Safety Labels & Manufacturing Specifications
This section requires AI providers to be transparent about their safety testing. Every covered AI system must carry a public safety label confirming it has been assessed against all POCS categories, and must clearly disclose any known limitations or residual risks.

Behind the scenes, providers must also maintain detailed confidential documentation — including testing methods, known abuse pathways, and safety safeguards — available for regulatory inspection.

Essentially, providers must both publicly confirm their systems are safe and privately document exactly how they ensured that safety, creating accountability at both the consumer and regulatory level.

A.18 & A.18A: Adverse Event Classification & Remediation
This section establishes a tiered reporting system for when AI systems fail or are misused. Events range from least to most serious: blocked abuse attempts, harmful outputs produced, unauthorized actions attempted or completed, large-scale infrastructure harms, recurring failure patterns, election-integrity violations, and CSAM or non-consensual intimate imagery incidents — each triggering increasingly urgent responses.

When a violation occurs, providers must immediately investigate, contain, and fix the problem. Depending on severity, responses can range from simple patches to full product recalls.

Essentially, providers cannot simply ignore failures — they are legally required to respond proportionately and promptly to every safety incident.

### PART V — AMENDMENT, INTERPRETATION, AND GUIDANCE

A.19–A.21: Amendments, Guidance & Interagency Coordination
These sections address how the law evolves and communicates over time. The governing Agency can add subcategories, clarify rules, and issue examples — but can never weaken the core POCS-A through POCS-G protections.

To help providers and the public understand their obligations, the Agency must publish plain-language guides and practical decision-making tools.

Finally, enforcement isn't done in isolation — for election integrity issues the Agency coordinates with CISA, the FEC, and the DOJ, while child safety issues involve NCMEC, the FTC, and state authorities, ensuring consistent, comprehensive protection across all relevant government agencies.

## PART VI —  ANNEX-SPECIFIC DEFINITION of terms

## PART VII

A.23–A.24: Severability & Effective Date
If any part of this law is struck down by a court, the remaining sections stay fully in force — one invalid provision cannot topple the entire framework.

All seven POCS categories — A through G — take effect simultaneously on the law's official start date, with election integrity and child safety protections carrying the same immediate legal weight as every other category.

      
# ANNEX B Product Hazard Classification Thresholds: Purpose & Scope

This section establishes a classification system that sorts AI products into different tiers based on their potential hazard level, capabilities, and deployment context. Each tier determines what obligations and safety requirements a provider must meet.

Importantly, being classified into a lower-risk tier does not exempt a provider from the core POCS-A through POCS-G prohibitions — classification only determines administrative obligations, not permission to cause harm.

This Annex works alongside Annexes A and C, and nothing here can override or weaken the fundamental safety rules established elsewhere in the law.

B.2: The FORGE Framework
This section introduces the FORGE Framework — the official methodology used to evaluate and classify AI systems under this law. Think of it as the scoring system that determines which tier an AI product falls into, which in turn determines what safety obligations the provider must meet.

The actual technical details of how FORGE works are contained in a separate Annex B-1, which is fully incorporated into the law. Essentially, FORGE serves as the standardized rulebook for risk classification, ensuring all covered AI systems are evaluated consistently and fairly across the board.

B.3: Hierarchy & Limits of Annex B-1
This section establishes a clear chain of authority. If any conflict arises between documents, the main Act overrides everything, followed by Annex B, then Annex B-1.

# Annex B-B-1 is essentially a technical tool — it provides the methodology for classifying AI systems, but cannot independently create new obligations or weaken existing ones. It exists solely to support the classification process authorized by the main law.

Think of it like a company employee handbook — useful for day-to-day guidance, but it can never override the fundamental rules set by the organization itself.

B.4: Versioning & Technical Updates
Annex B-1 can be updated over time to stay current with evolving technology and standards. Minor technical fixes and clarifications can be made through a streamlined administrative process, but any changes that would substantially alter obligations or classification consequences require formal rulemaking — ensuring major changes can't slip through quietly.

The Agency may consult experts from NIST and other technical bodies when refining the framework.

Importantly, the Agency must always publicly identify which version is currently in force, keeping providers informed of exactly which rules apply to them at any given time.

B.5: Construction & Classification Rules
This section ensures AI systems are classified based on what they actually do, not how their makers market or label them. Regulators look at the system's real-world behavior, capabilities, deployment context, and foreseeable uses — not just the provider's self-description.

Providers cannot dodge proper classification by splitting capabilities across multiple modules, agents, or layers — if the overall system functions as one integrated product, it's evaluated as such.

Any POCS-A through POCS-G violations identified during classification are handled separately and additionally — classification consequences don't replace or reduce safety violation consequences.

Finally, legitimate research, security testing, and authorized safety work are fully protected from being unfairly misclassified under this section.

B.6–B.7: Severability & Effective Date
If any part of this Annex is struck down by a court, the remaining provisions stay fully intact — one invalid rule cannot bring down the entire classification framework.

The Annex takes effect on the same date specified in the main Act, with any updates to Annex B-1 taking effect only after proper notice and transition procedures are followed.

Together, these sections ensure the classification framework is both durable and orderly — protected from being dismantled by isolated legal challenges, and clearly structured so providers always know exactly when new rules apply.


## ANNEX B-1 The FORGE Framework

### B-1.1.4–B-1.1.5: Subordination & Scope
Annex B-1 is purely a technical tool — it provides the methodology for classifying AI systems but cannot create new legal obligations on its own. If any conflict arises, the main Act and Annex B always win.

### B-1.2: The FORGE Framework's Core Structure
The FORGE Framework evaluates AI systems at two levels: the underlying model itself, and how that model is actually deployed and used. These are assessed separately because the same AI model can carry very different risk levels depending on its deployment context.

Whoever deploys or integrates an AI system is responsible for accurate classification — they can't blame the original model developer.

Additionally, if someone significantly modifies a model through fine-tuning, retraining, or removing safety features, that altered system may be treated as an entirely new product requiring fresh classification.

Think of B-1 as the instruction manual for classification, while the Act and Annex B remain the actual rulebook.

AI systems are classified based on what they actually do, not what providers claim they do. Classifiers examine the full picture — including connected tools, human oversight quality, how reversible the system's actions are, and foreseeable misuse scenarios.

Providers cannot avoid higher classification by splitting risky features across components — if the overall system poses elevated risk, it gets classified accordingly.

When multiple tiers could apply, the system is always placed in the highest applicable tier — erring on the side of caution.

Classifications must be supported by real evidence like testing records, technical documentation, and incident history.

### B-1.4. Model Characterization
B-1.4.1. General
Each model subject to characterization under this Annex shall be described, at minimum, by the following attributes: 
(a) Type;
(b) Safety Status;
(c) Scale; and
(d) Distribution.
This paragraph breaks down the attribute code lists for eeach of these 4 areas:

### B-1.4.6: Modified Models & Substantial Alteration
If someone significantly modifies an existing AI model — by retraining it, removing safety features, adding new tools, or merging it with other models — that altered system may need to be reclassified as a new product under this framework.

Whoever makes those modifications becomes legally responsible for the newly altered model, even if they didn't build the original system.

Essentially, you can't take a lower-risk AI, make significant changes that increase its capabilities or remove safeguards, and expect it to inherit the original system's classification — modifications have real legal consequences.

### B-1.5. Deployment Classification Procedure
B-1.5.2. Step 1: AI model scope
B-1.5.3. Step 2: Novel content inquiry
B-1.5.4. Step 3: Material-effect decision inquiry for non-novel-output systems
(a) If no, the system shall be classified as Tier 0, unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the consequential-action inquiry in Section B-1.5.5.
B-1.5.5. Step 4: Consequential-action inquiry
(a) If no, the system shall be classified as Tier 1, unless another provision of this Annex imposes a higher floor.
(b) If yes, proceed to the autonomy and enhanced-trigger inquiry in Section B-1.5.6.
B-1.5.6. Step 5: Autonomy and enhanced-trigger inquiry
(a) initiate consequential actions without a direct user command for each such action;
(b) execute irreversible consequential actions without per-action human confirmation;
(c) generate or adopt its own subgoals for consequential action;
(d) access seriously harmful resources without supervised control within the meaning of Section B-1.8.6; or
(e) operate at a consequential-action rate exceeding the applicable Reference Human Review Rate under Section B-1.8.5.

If none of subparagraphs (a) through (e) applies, the system shall be classified as Tier 2, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (e) applies, proceed to Section B-1.5.7.

B-1.5.7. Step 6: Exceptional-hazard inquiry
Determine whether the system does any of the following:

(a) operates as a multi-agent system exhibiting uncharacterized collective behavior within the meaning of Section B-1.8.7;
(b) modifies its own model, safety constraints, or hazard-relevant capabilities;
(c) pursues open-ended self-generated goals without bounded constraints sufficient to keep operation within documented limits;
(d) controls critical infrastructure or infrastructure-class systems recognized under this Act or applicable law;
(e) controls physical systems with mass-harm potential; or
(f) exhibits novel uncharacterized capabilities within the meaning of Section B-1.8.8.

### B-1.6: Deployment Tiers
This section establishes five risk tiers for classifying AI deployments, ranging from minimal to exceptional hazard:

Tier 0 (De Minimis): Basic systems that only filter, rank, or classify information — no novel content generation, no real-world decisions affecting people.

Tier 1 (Lower Hazard): Systems that generate content but cannot take real-world actions — humans remain fully in control of any external actions.

Tier 2 (Standard Risk): Systems that can take real-world actions, but require human approval before each consequential action is executed.

Tier 3 (Higher Hazard): Systems that act with significant autonomy between human checkpoints — meaning human oversight exists but isn't sufficient to catch every action in real time.

Tier 4 (Exceptional Hazard): The most dangerous class — systems capable of self-modification, infrastructure control, physical harm, or other extraordinary risks requiring the highest level of regulatory scrutiny and oversigh

If none of subparagraphs (a) through (f) applies, the system shall be classified as Tier 3, unless another provision of this Annex imposes a higher floor. If any of subparagraphs (a) through (f) applies, the system shall be classified as Tier 4.

### B-1.7.1: Classification Indicators — General Rule

This section provides practical guidelines to help consistently identify which tier an AI system belongs in and what conformity expectations come with that tier. It supports regulators, providers, and inspectors in making evidence-based classification decisions.

Importantly, these indicators are interpretive tools only — they help explain and apply the existing rules but cannot independently create new legal obligations beyond what the main Act and Annex B already authorize.

Think of this section as a reference guide that makes the classification process clearer and more consistent across different reviewers and situations.

There is a detailed indicator list for each Tier 0-4

### B-1.8: Definitions Specific to ANNEX B-1

### B-1.9: Physical & Embodied AI Systems
This section establishes minimum safety tiers for AI systems that control physical devices — like robots, vehicles, or industrial machinery.

The rules escalate based on physical risk level:

AI controlling physical systems with no serious injury risk must be classified at least Tier 2
AI operating in controlled environments where serious injury is possible must be at least Tier 3
AI operating in public spaces where serious injury is possible must also be at least Tier 3
AI with mass-harm potential — like weaponized swarms or systems capable of large-scale physical damage — must be classified Tier 4
These are minimum floors only — if the general classification process yields a higher tier, that higher classification always wins.

Essentially, the more an AI can physically harm people, the stricter the oversight requirements.

### B-1.10. Deployment Mutability

After an AI system launches, this section controls what happens when it gets updated. Every deployment gets one of three labels:
MUTABLE — updates happen freely, like an app auto-updating.
CONTROLLED — updates require formal review before going live.
ANCHORED — the model is frozen. Any change requires full re-certification before deployment continues.
The key rule: If any update meaningfully changes what the system can do or how risky it is, the system must be re-evaluated and potentially reclassified at a higher tier. For anchored systems, any material change automatically invalidates the existing classification.

Bottom line: Updates can change risk. When they do, the safety classification must keep up.

### B-1.10.3. Reclassification upon update
A mutable or controlled deployment that receives an update materially affecting tier criteria, action capability, autonomy, access, safety controls, or other hazard-relevant characteristics shall be re-evaluated and, where required, re-classified and re-registered under this Act.

This section requires paperwork and honesty.
Developers must document their model's key characteristics — what type it is, its safety status, its scale, and how it's distributed.
Deployers must document their deployment — what it can do, who's watching it, what it connects to, how it updates, and why it got the tier it got.
Attestation means the responsible party must formally certify that their classification is accurate. You sign your name to it.
Reclassification is required whenever something materially changes — new capabilities, new access, new autonomy, changes to oversight, changes to the operating environment, or anything else that affects risk level. If the system changes, the classification must be revisited.
Incidents matter too. A pattern of problems, near misses, or newly discovered capabilities can trigger the Agency to order a fresh review, even without a system update.
Bottom line: Document everything, certify it's accurate, and update it when things change.

### B-1.12. NIST and Technical Standards Support
NIST and Technical Standards Support — Plain English
The Agency can work with NIST and other expert bodies to develop and maintain the technical tools that make this Annex work — standards, benchmarks, testing methods, review-rate tables, and documentation formats.
This Annex doesn't override other laws. Existing privacy, civil rights, anti-discrimination, cybersecurity, and sector-specific safety laws still apply independently.
The Agency may also map this Annex's classification indicators to recognized trustworthiness principles — like safety, transparency, fairness, and privacy — but only as interpretive support. That mapping cannot expand legal obligations beyond what the Act itself authorizes.
Bottom line: NIST builds the technical infrastructure. Other laws still apply. No scope creep.

### B-1.13. Reserved / Later Integration Provisions

### Two sections are held open for future use.

(a) Defense and national security — this slot is reserved. Military and intelligence AI systems may be handled separately elsewhere in the Act. This placeholder doesn't limit that.
(b)Supply-chain safety — also reserved. The Act can still require things like defect reporting, safety investigations, traceability, and AI bills-of-materials through other sections. This placeholder doesn't block that.
Bottom line: These are empty slots, not loopholes. The Act can fill them later without conflicting with this Annex.

### Construction and Effective Date — Plain English
Examples help but don't control. Illustrations, benchmarks, and technical notes can guide classification, but the actual text of the Annex and the Act always wins if there's a conflict.
Technology-neutral. This Annex applies to whatever AI looks like in the future — sparse models, mixtures of experts, distilled systems, multi-agent wrappers, or anything else — as long as the functional characteristics fit.
Misuse counts. Classification isn't limited to intended use. Foreseeable misuse and foreseeable failure modes can be considered when determining a system's tier.
Effective date. This version (B-1 v3.2-d2) only takes effect when formally adopted through Annex B and the Act.

***************************
What the bill does and does not do


AI Does not


4.b Regulatory action under this Act shall be grounded in product design, manufacture, release, maintenance, distribution, operational constraints, product hazards, product safety failures, or other product characteristics affecting \

5. throttled DOWN CAPACITY Is not designed limitation.