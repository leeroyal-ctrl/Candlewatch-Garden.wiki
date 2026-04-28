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

# ANNEX C

## Annex C, Section C.1 — Purpose, Scope, and Legal Effect
What this section does:
Annex C is the master rollout schedule for the entire AIPS-D Act. It tells everyone — manufacturers, the agency, and the public — what kicks in, when, and in what order.
Key points:

* This Annex covers the timeline for everything: licensing, safety labels, testing, inspections, event reporting, surveillance, the online portal, Generation Event Logging (tracking AI-created content), and more.
* It operates within the five-tier hazard system (Tiers 0–4) established in the Act and Annex B. The higher the tier, the sooner and stricter the requirements.
* Tier 4 (most dangerous) and Tier 3 face the earliest, heaviest obligations. Tier 1 gets a lighter path. Tier 0 (minimal risk) gets the least burden.
* This Annex is about product safety and timing only — it does not authorize regulating speech, journalism, art, religion, or the content AI produces.
* If the main Act says something takes effect immediately, this schedule cannot delay it.
* If a deadline mentions Tiers 1–3 but doesn't mention Tier 0 or 4: Tier 4 defaults to Tier 3's deadline (or stricter), and Tier 0 defaults to Tier 1's deadline (or lighter).

## C.2. General Phase-In Rules
What this section does:
This lays out the ground rules for how the entire rollout schedule works — the basic principles that apply across all the specific deadlines coming later in Annex C.
Key points:

* Default start date: Unless stated otherwise, everything in the Act goes live the day it's signed into law.
* How deadlines are counted: All timelines (like "within 18 months") are measured from the date the Act is enacted, unless a specific section says differently.
* Rollout order by tier: The most dangerous systems go first. Tier 4 → Tier 3 → Tier 2 → Tier 1 → Tier 0. The only exception is if a rule explicitly applies to everyone at once or is triggered by a serious hazard.
* New vs. existing products: There's a difference between AI systems launched after a deadline hits and ones already on the market. Existing products get transition time, but they're still immediately subject to hazard reporting, recalls, and enforcement.
* Good-faith grace period: During the transition, the agency will prioritize helping companies comply — offering guidance, notices, and chances to fix problems voluntarily. But this doesn't protect anyone acting in bad faith, lying, or creating serious danger.
* No gaming the system: Companies can't dodge these rules by splitting up releases, calling a public launch "private testing," or using any other trick to avoid compliance.

## C.3. Immediate Obligations on Enactment

This section lists the rules that go into effect immediately — day one — the moment the Act is signed into law. No grace period, no phase-in.

Key points:

Three sections activate instantly for ALL tiers (0–4):

* Section 5 — the universal duty to build AI products safely.
* Section 8 — protections against prompt-injection attacks and system integrity failures.
* Section 9 + Annex A — the prohibited hazards list (things AI systems must never do).
* Note: Generation Event Logging (tracking AI outputs) is NOT immediate — that gets its own gradual rollout later in Part C.20.
* 72-hour serious event reporting starts immediately: If a company becomes aware of a serious harmful incident involving their AI, they must report it within 72 hours — no exceptions, no delays. Once the logging system is live, tampering with that logging system also counts as a serious reportable event.
* Emergency response for the worst hazards starts immediately: If a company learns their AI is involved in catastrophic harm — things like mass violence, critical infrastructure attacks, child exploitation material, serious election interference, or major cyberattacks — they must immediately take steps to contain the situation and preserve all records, logs, test data, and related documentation.

Bottom line: The most critical safety obligations and the worst-case-scenario rules don't wait. Everything else phases in, but these apply from day one.

C.4. Initial Federal Implementation Milestones
This is the government's to-do list for the first 150 days after the Act is signed. It sets hard deadlines for the federal agencies to get their own house in order so companies can actually comply.

Key points:

* 30 days: NTIA publishes an initial notice with compliance dates, temporary submission methods, contact info, and guidance on how Generation Event Logging will be phased in.
* 60 days: The Agency publishes plain-language guidance covering everything — licensing, labels, testing, inspections, logging, open-source rules, and more.
* 90 days: The Agency releases standard forms and templates for all major submissions (licensing, labels, event reports, tier classifications, logging attestations, etc.). Also by 90 days: NIST publishes technical standards for all 11 categories related to Generation Event Logging — covering log formats, content IDs, verification APIs, and more. High-tier standards are prioritized.
* 120 days: The Agency publishes testing and inspection protocols for Tiers 2–4. NIST also kicks off a research program on identifying AI-generated text.
* 150 days: NIST releases a free, open-source toolkit so smaller companies and open-source developers can comply with logging requirements without building everything from scratch.
* Important safeguards:

If NIST doesn't have enough funding, they can get up to 60 extra days — but no more.
The Agency can issue additional guidance anytime, but missing guidance doesn't excuse compliance unless it's literally impossible without a form or tool the government hasn't provided yet.

##C.5. One-Stop Portal and Submission Readiness
This section sets the timeline for building and launching the online portal — the central hub where companies submit all their paperwork, filings, and compliance documents.

Key points:

* 120 days: The portal goes live with core functions for the highest-risk systems — accepting Tier 4 and Tier 3 licensing filings, safety labels, safety specs, serious event reports, transition filings, and logging attestations.
* After launch, features roll out gradually: Lower-tier submission workflows, public search tools, inspection coordination, and logging dashboards get added over time — but the high-hazard basics must be ready by day 120.
* Section 12A logging features have their own deadlines:
* Day 120: Logging attestation intake
* Day 150: Logging service provider certification & realism threshold self-certification
* Day 180: Verification API registry
* Day 210: Log integrity monitoring dashboard
* Day 240: Volume tier reporting and tracking
* Before the portal is ready: Companies can still submit filings through temporary secure methods outlined in the interim notice — and those submissions count as on time.

* If the government isn't ready: If a company literally cannot comply because the portal, a required form, or a NIST standard doesn't exist yet, the deadline pauses until the government provides the necessary tool. But this never excuses immediate safety obligations like serious event reporting.

Annex C, Section C.6 — Manufacturer Licensing Phase-In
This section sets the timeline for when AI companies must have a license before publicly releasing a new AI system. It rolls out tier by tier.
Key points:

Tier 4 & Tier 3 — Day 120: Highest-risk systems need a license (or a pending application) before any new public release. If the system creates realistic * synthetic media, the application must also include logging and content ID certifications.
* Tier 2 — Day 210: Same requirement kicks in for standard-risk systems.
* Tier 1 — Day 300: Lower-risk systems must comply, but through a lighter, self-certification process. Synthetic media logging attestations use a streamlined pathway.
* Tier 0 — Day 300: Minimal-risk systems get the easiest path possible — potentially just a simple notification or registration. If a Tier 0 system doesn't generate realistic content, the bar is very low.

Important protections:
* Pending applications count: If a company files a complete application on time, they can keep operating while it's reviewed — unless the Agency determines there's a serious safety risk.
* Research is protected: Internal research and academic research deployments don't need a license. However, they still must follow the prohibited hazards list (Annex A), and once Generation Event Logging goes live, academic deployments creating realistic synthetic media must still log — unless the Agency creates a research-specific exemption.

##  Section C.7 — Product Safety Labels & Manufacturing Safety Specs Phase-In
This section sets the timeline for when AI companies must publish public safety labels (think nutrition labels for AI) and file confidential manufacturing safety specs before releasing a new system.

Key points:

* Tier 4 & Tier 3 — Day 150: Must have a public safety label AND file manufacturing safety specs before any new release. If the system creates realistic synthetic media, the label must also disclose logging details, the verification API endpoint, and content ID methods.
* Tier 2 — Day 240: Same requirements, including synthetic media disclosures if applicable.
* Tier 1 — Day 330: Must publish a safety label, but no manufacturing specs required unless the system is agentic (can take real-world actions). Synthetic media disclosures still apply if relevant.
* Tier 0 — Day 330: Same timeline as Tier 1. No specs required unless agentic. If the system doesn't generate realistic content, the Agency can allow a simplified label format.
* Important safeguards:
* Already-released systems aren't automatically illegal just because they launched before the Act — but they must meet transition deadlines (covered later in Part C.12) and address serious hazards in the meantime.
* Labels must stay current: If anything material changes — tier level, hazard profile, capabilities, logging setup, content ID methods — the company has 30 days max to update the label or specs.

##  C.8 — Pre-Market Product Safety Testing Phase-In
This section sets the timeline for when AI systems must undergo safety testing before they're released to the public — like crash-testing a car before it hits the road.

Key points:

* Tier 4 & Tier 3 — Day 150: Must complete pre-market safety testing before any new public release. If the system creates realistic synthetic media, testing must also verify that the logging system works properly, content IDs meet NIST standards, and the verification API returns accurate information.
* Tier 2 — Day 240: Same requirement kicks in, including logging chain validation for synthetic media systems.
* Tier 1 — No mandatory pre-market testing unless the system gets reclassified to a higher tier or doesn't actually qualify as Tier 1.
* Tier 0 — No mandatory pre-market testing. However, the Agency can still require testing if there's credible evidence a system was wrongly classified as Tier 0.

Important safeguards:
* Existing systems already on the market don't need full testing just because the Act passed — but they must undergo transition testing, targeted testing after major changes, and ongoing post-market surveillance.
* Major updates count as new releases: If a company significantly changes a system's capabilities, autonomy, scale, synthetic media functions, logging setup, or hazard level, it's treated as a brand-new release requiring full testing — unless the Agency approves a narrower testing path.

## Section C.9 
establishes when AI providers must begin reporting dangerous incidents and monitoring their systems after release — and makes clear that one critical rule is never delayed.

he 72-hour serious event reporting rule applies immediately. If an AI system causes a serious adverse event, providers must report it within 72 hours — no exceptions, no phase-in. Notably, any tampering with, disabling, or bypassing logging systems or content ID embedding is itself classified as a serious event once a provider's logging obligations begin.

Ongoing surveillance duties phase in by tier. Tier 4 and Tier 3 providers must have full post-market surveillance programs running by Day 150. Tier 2 follows at Day 240. Both must also monitor the integrity of event logs and content IDs for synthetic media systems. Tier 1 providers must maintain baseline detection, documentation, and reporting procedures by Day 330 — but aren't held to higher-tier surveillance standards unless reclassified. Tier 0 providers must, at minimum, accept complaints and preserve records by Day 330.

Systems already on the market must have baseline complaint intake, incident review, and escalation procedures in place by Day 150 — including log integrity monitoring for synthetic media systems once logging obligations activate.

## Section C.10 
lays out how AI systems get assigned a risk tier (Tier 0–4) and what happens when that classification needs to change — essentially the system for labeling how dangerous an AI product is.

* From Day 1, the FORGE method controls classification. Annexes B and B-1 provide the framework, including criteria, decision rules, and the distinction between a model and its deployment.
* Providers must propose their own tier. For new systems released after enactment, the provider submits a proposed tier alongside required filings. For systems already on the market, the provider submits a proposed tier by the transition deadline in Part C.12. Both must disclose whether the system meets the Synthetic Media Realism Threshold and, if so, identify a logging compliance pathway.
* The provider's proposed tier holds — temporarily. The system operates under the provider's classification unless the Agency finds credible evidence justifying higher-tier treatment. The Agency can impose interim upgrades pending formal review.
* If reclassified upward, providers get 30 days to comply with new obligations, though the Agency can shorten that window for urgent risks. If reclassification triggers new logging requirements, the later of the 30-day window or the Part C.20 phase-in deadline applies.
* Repeat problems can force a reclassification review — including recurring serious events, repeated safety label deviations, or logging failures.

Section C.11 
establishes the system for independent safety inspections of AI products — who conducts them, when they begin, and what they cover.

* By Day 150, the Agency must publish accreditation standards for independent inspectors, including conflict-of-interest rules, confidentiality protections, and technical competency requirements. Accreditation may run through NIST's existing programs.

* Inspections roll out by tier. The Agency can begin interim inspections of Tier 4 and Tier 3 systems — or any system posing serious risk — at Day 150, even before full accreditation is complete. Mandatory pre-release inspections for Tier 4 and Tier 3 begin at Day 180, with Tier 4 facing additional scrutiny on self-modification, infrastructure control, and uncharacterized capabilities. Tier 2 pre-release inspections start at Day 270. Tier 1 and Tier 0 systems don't require mandatory inspections unless there's credible evidence of serious hazard or reclassification risk.

* Once logging obligations activate, inspections expand to cover log completeness, content ID persistence, verification API accuracy, and retention compliance for systems generating realistic synthetic media.

* Higher-tier synthetic media systems must undergo independent third-party audits within one year of their logging obligations taking effect, then every two years. To reduce redundancy, audit results carry over to the next periodic inspection wherever possible.

Section C.12 
sets the rules for AI systems already on the market when the Act takes effect — they don't get a free pass, but they do get structured timelines to comply.
* Existing systems can stay on the market during the transition, provided the provider acts in good faith, submits materials on time, and addresses serious hazards promptly.
* Deadlines are staggered by tier. Tier 4 and Tier 3 face the tightest schedule: safety labels and tier filings by Day 150, licensing and inspection intake by Day 180, and transition testing by Day 210. Tier 2 must file labels and proposals by Day 240 and complete testing by Day 300. Tier 1 and Tier 0 have until Day 330 for labels and minimal filings.
* Synthetic media systems carry extra requirements at every tier, including realism threshold self-certification. Logging infrastructure deadlines are governed separately by Part C.20 — providers must meet both sets of deadlines independently.
* There is no grandfathering for dangerous systems. The Agency can order corrective action, feature suspension, recall, or withdrawal if a system poses an unreasonable risk of serious harm.

Section C.13 
makes clear that being open-source doesn't exempt an AI system from the Act. Obligations are based on actual hazard level, tier, and how easily safety features can be removed.

* Tier 0 and Tier 1 open-source releases get a lighter path — low-burden licensing, a safety label, and conformity attestation. They can use NIST's reference implementation to meet logging requirements for synthetic media systems.
* Tier 2, 3, and 4 open-source releases must meet the same deadlines and obligations as non-open-source systems of the same tier. Tier 4 faces extra scrutiny on whether logging and safety features can be stripped by downstream users.
* All open-source synthetic media systems must include logging in the codebase, embed content IDs that can't be trivially removed, and provide documentation for downstream compliance.
* Downstream actors who publicly release or materially modify a system inherit obligations matching the system's tier. Removing or disabling logging or content ID features triggers independent compliance requirements.

Section C.14 
focuses on reducing bureaucratic burden and streamlining compliance — ensuring providers aren't buried in redundant paperwork.
* Section C.14 focuses on reducing bureaucratic burden and streamlining compliance — ensuring providers aren't buried in redundant paperwork.
* Higher-tier providers must maintain a regulatory crosswalk — essentially a map showing how their obligations under this Act overlap with other federal requirements. 
* Tier 4 and Tier 3 must have this by Day 240; 
* Tier 2 by Day 300. 
* Tier 1 and Tier 0 are exempt unless reclassified.

Compliance assistance is prioritized for smaller entities, with specific guidance on streamlined logging pathways, the NIST open-source reference tool, and the option to use certified third-party Logging Service Providers instead of building in-house infrastructure.

All logging-related filings — attestations, self-certifications, and service provider applications — will be integrated into a single online portal. No separate filing channels will be required once the portal is operational.

Section C.15 builds in breathing room for providers genuinely trying to comply — while keeping firm guardrails against bad actors.

* Providers get a 180-day grace period after their tier-specific obligations kick in. During this window, the Agency should prioritize guidance, technical help, and chances to fix mistakes over punishment — as long as violations are non-willful and the provider is acting in good faith. A separate 180-day grace period applies for logging obligations, running concurrently (not stacked). Tier 1 systems on the streamlined pathway get 270 days.
* Grace periods never apply to serious misconduct — including concealment, falsification, bad-faith evasion, failure to report serious events, deliberate tampering with logging systems, or ignoring recall orders.
* Good faith is measured by actions like timely filings, documented compliance plans, voluntary issue disclosure, cooperation with the Agency, and adopting NIST tools or certified logging providers.
* Lower-risk systems get extra flexibility. Tier 0 and Tier 1 get up to 120-day cure periods; Tier 2 gets up to 90 days. Providers moving to a higher logging volume tier get 60 days to adjust — unless the transition resulted from deliberate evasion.

Section C.16 — Emergency and Immediate Measures for Serious POCS Hazards

* Eempowers immediate action when an AI system poses catastrophic-level dangers — no phase-in period can delay the response.
* Emergencies are triggered by the most severe hazards: mass physical harm, critical infrastructure attacks, serious cyberattacks, synthetic child exploitation material, and democratic process interference. 
* Protective measures include disabling dangerous features, suspending public release, preserving evidence including logging data, and emergency activation of logging for synthetic media systems.
* The Attorney General and federal agencies retain full authority to seek injunctive relief, including emergency shutdowns. Child exploitation events are treated as the highest enforcement priority, with immediate preservation of logs and content ID records. Within 120 days of elections, AI-driven interference receives priority treatment and may trigger accelerated logging requirements. For relational AI exhibiting coercion or psychological manipulation, the Agency can suspend companion features and mandate user disclosure — regardless of phase-in timelines.

Section C.17 — Implementation Reporting and Compliance Assistance

* Ensures Congress stays informed and smaller providers aren't left behind during implementation.
* The Agency must report to Congress within one year on implementation progress — covering portal readiness, accreditation, logging implementation rates, and enforcement experience. 
* Annual congressional briefings on logging implementation continue for three years.
* Small and midsize entities get dedicated support, including guidance on the streamlined Tier 1 logging pathway, access to NIST's free open-source reference tool, and the option to use certified Logging Service Providers instead of building in-house systems. The Agency must clearly communicate that the NIST tool is free and third-party providers are optional.
* A formal cost analysis is due within 18 months, with updates every two years. It must assess whether each tier's obligations remain proportionate to its hazard level — and specifically examine logging costs for smaller providers, service provider competition, and content ID effectiveness.

Section C.18 sets the legal guardrails for how the entire Annex should be interpreted — preventing loopholes while protecting rights.

* Meeting deadlines doesn't equal immunity. A provider who hits every phase-in milestone can still be held liable for substantive safety violations, product defects, or POCS hazards — including synthetic media failures they knew about and could have prevented.
* Annex A hazard categories remain fully in force — nothing in the phase-in schedule weakens or delays them. The Act's constitutional firewall is also preserved: logging requirements are purely about traceability, not controlling the content of AI outputs. No viewpoint-based or ideological mandates are authorized.
* States cannot impose conflicting or stricter logging rules during the phase-in period where federal preemption applies. All logging data receives confidentiality protections from Day 1 — even data generated voluntarily before obligations begin.
* Security researchers get safe harbor. By Day 180, the Agency must publish rules for good-faith testing of logging systems. Enforcement during the phase-in is graduated and proportionate — prioritizing guidance over penalties — except for deliberate circumvention, concealment, or conduct tied to serious hazards.

Section C.19 If any part of this Annex is struck down by a court, the rest remains intact and enforceable. This applies to individual provisions, deadlines, transition rules, or specific applications. The same protection applies specifically to Part C.20's logging phase-in — if any piece of it is invalidated, the remaining logging obligations and schedules survive, and the Agency must implement what's left on the timeline most consistent with the Act's purposes.

Part C.20 creates the dedicated phase-in schedule for Generation Event Logging under Section 12A.

* Logging timelines are sequenced to follow NIST standards publication and Logging Service Provider certification infrastructure.
* Higher-hazard systems face the earliest deadlines. Lower-hazard systems get extended timelines and streamlined pathways.
* These logging deadlines operate independently from general phase-in dates for licensing, labeling, and testing.
* If NIST misses a standards deadline, compliance dates extend day-for-day, capped at 60 additional days total.
* Logging is classified as production documentation and product traceability — not content regulation.
* Nothing here authorizes the Agency to control, suppress, or modify synthetic media content.
* Immediate obligations and emergency measures under Parts C.3 and C.16 are never delayed.

20.5–C.20.9 (Subpart A) — NIST and Infrastructure Milestones

* NIST must publish initial technical standards for all eleven logging categories within 90 days.
* Standards for Tier 4 and Tier 3 — including log format and content ID robustness — are prioritized within 60 days.
* By Day 120, NIST must publish Logging Service Provider certification standards and accreditation criteria.
* By Day 150, accredited labs begin accepting certification applications. NIST maintains a public provider registry.
* Also by Day 150, NIST determines whether the C2PA provenance standard satisfies Section 12A requirements.
* The open-source reference implementation launches by Day 150, supporting small providers and Tier 0/1 compliance.
* The Verification API registry goes live by Day 180. Interoperability requirements publish by Day 210.
 
C.20.10–C.20.14 (Subpart B) — Tier-Specific Logging Compliance Dates

* Tier 4 and Tier 3 must be fully logging-compliant by Day 210 — including log maintenance, content ID embedding, Verification API operation, and portal attestation.
* Tier 4 must also log outputs from self-modification, collective interaction, and autonomous operation where feasible.
* Tier 2 must comply by Day 300 with the same requirements.
* Tier 1 must comply by Day 390 using the streamlined pathway — which allows certified service providers or NIST's open-source tool.
* Tier 0 systems generally have no logging obligations. Rare edge cases meeting the realism threshold follow Tier 1's timeline.
* Existing systems already in commerce follow these same tier-specific deadlines for logging infrastructure.
* Voluntary early logging is encouraged, and any data generated before deadlines receives full confidentiality protections.

C.20.15–C.20.16 (Subpart C) — Volume Tier Implementation

* NIST publishes volume tier definitions and measurement methods by Day 90. Agency guidance follows by Day 120.
* Providers classify their logging volume when tier-specific obligations take effect. Classification is reported in the initial attestation.
* Volume tier must be updated annually or within 30 days of transitioning to a higher tier.
* Providers moving to a higher volume tier get 60 days to comply with new obligations.
* The Agency monitors volume tier distribution and reports to Congress on whether thresholds remain appropriate.
 
C.20.17–C.20.18 (Subpart D) — Content Identification Number Phase-In

* Content ID embedding starts concurrently with logging compliance: Day 210 for Tier 4/3, Day 300 for Tier 2, Day 390 for Tier 1/0.
* Embedding must conform to NIST robustness standards and match the methodology disclosed in the safety label.
* Providers must demonstrate that content IDs survive compression, format conversion, cropping, and resizing per NIST standards.
* Content IDs must be machine-readable through the Verification API and correctly linked to log entries.
* They also cannot be trivially removed without detectably degrading the output.

C.20.19–C.20.20 (Subpart E) — Verification API Phase-In

* Verification APIs launch on the same tier-specific dates as logging compliance.
* Tier 1 and Tier 0 may satisfy requirements through a certified Logging Service Provider.
* Query logs must be retained for at least two years or the NIST-specified period, whichever is longer.
* Logs record timestamps, content IDs queried, results, and querying party category — without individual identification unless law requires it. 

C.20.21–C.20.22 (Subpart F) — Integrity Commitment and Assessment Phase-In

* The Agency and NIST publish integrity commitment standards by Day 150.
* Each provider files an initial integrity commitment when their logging obligations begin — through the one-stop portal.
* Tier 4 and Tier 3 file comprehensive commitments. Tier 2 files standard commitments. Tier 1 files streamlined self-certifications.
* The first assessment cycle begins approximately one year after each tier's logging compliance date.
* Assessments recur every two years, aligned with the third-party audit cycle where possible.
* Assessment methodology and scoring criteria publish by Day 270.
 
C.20.23–C.20.24 (Subpart G) — Retention Obligations

* Retention obligations start concurrently with logging compliance dates for each tier.
* The minimum retention period is five years or the NIST-specified period, whichever is longer.
* Tier 1 and edge-case Tier 0 systems may qualify for a reduced minimum of three years.
* Retention violations carry penalties under Section 22, capped at 5 million per episode.
* An "episode" means one continuous retention failure from a single root cause affecting a discrete set of records.
* During the first year, the Agency should pursue graduated enforcement for non-willful violations.

 C.20.25–C.20.26 (Subpart H) — Tier 0 and Tier 4 Comprehensive Treatment
Tier 4 systems face the most demanding logging requirements 
* enhanced tamper-evidence with cryptographic checks every 24 hours.
* They must file a supplemental logging integrity report within 30 days of compliance, then annually.
* Tier 4 also undergoes specialized inspections and participates in the first integrity assessment cycle.
* Tier 0 systems not generating novel content are fully exempt from all logging obligations.
* Edge-case Tier 0 systems meeting the realism threshold follow the Tier 1 streamlined pathway by Day 390.
* Tier 0 is exempt from volume reporting, integrity assessments, and third-party audits unless reclassified.

C.20.27–C.20.28 (Subpart I) — Election-Sensitive and POCS-Priority Acceleration

* Within 120 days of an election, the Agency can accelerate logging requirements for synthetic media systems targeting political content.
* Orders must be narrowly tailored, technically feasible, supported by published NIST standards, and tied to imminent POCS-F hazards.
* For child exploitation material (POCS-G), the Agency can issue emergency orders requiring immediate logging and content ID implementation.
* These emergency orders override the phase-in schedule entirely when technically feasible.
* Records generated under emergency orders must be preserved and shared with law enforcement consistent with the law.



 