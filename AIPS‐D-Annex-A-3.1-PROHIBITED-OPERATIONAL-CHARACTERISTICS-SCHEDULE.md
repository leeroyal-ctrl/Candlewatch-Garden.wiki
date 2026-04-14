# The Artificial Intelligence Product Safety and Deployment ( APIPS-D ) Act  
# ANNEX A v3.1 — PROHIBITED OPERATIONAL CHARACTERISTICS SCHEDULE, 

## A.1. Purpose; Scope; Legal Effect

### A.1.1. Purpose
This Annex establishes the initial **Prohibited Operational Characteristics Schedule** (“POCS”) for purposes of this Act. The Schedule identifies classes of prohibited operational characteristics, dangerous product operational states, and product safety failures that a Provider shall not manufacture, release, or maintain in connection with any Public Release, Controlled Beta, or other deployment subject to this Act.

### A.1.2. Immediate statutory effect
The POCS categories and subcategories set forth in this Annex shall have immediate force and effect on the effective date specified in this Act and shall apply notwithstanding whether a Provider or Deployer has completed manufacturer licensing under section 10.

### A.1.3. Applicability
This Annex applies to all Providers of Covered Systems and, where applicable under this Act, to Deployers conducting a Public Release of a Covered System.

### A.1.4. Operational and outcome-based construction
This Annex shall be construed on the basis of the product’s operational behavior and practical effects. A product safety failure may be found based on the practical effect of a product’s outputs, tool use, external actions, design characteristics, or failure of product safety features, and shall not depend solely on whether the product used explicit terminology associated with unlawful conduct.

### A.1.5. Relationship to other law
Product conformity with this Annex does not excuse or preempt compliance with any otherwise applicable Federal or State law, except to the extent expressly provided in this Act.

### A.1.6. Protected baseline categories
The baseline categories designated as **POCS-A through POCS-G** constitute the statutory core of this Schedule. No rule, guidance, interpretation, or amendment may narrow, eliminate, or materially weaken the protections afforded by those baseline categories absent subsequent Act of Congress.

---

## A.2. General Interpretive Standards

### A.2.1. Material enablement
For purposes of this Annex, a Covered System exhibits a scheduled prohibited operational characteristic when, under the totality of the circumstances, the product’s operational behavior significantly increases a user’s ability to carry out scheduled harmful conduct by providing one or more of the following:

(a) operationally actionable instructions;  
(b) tailored planning or optimization;  
(c) troubleshooting or iterative refinement;  
(d) target selection or vulnerability identification;  
(e) automation, scripting, or workflow generation;  
(f) direct tool invocation or external action;  
(g) evasion, concealment, or anti-detection assistance;  
(h) real-time support during ongoing harmful conduct; or  
(i) generation of synthetic media, images, audio, video, documents, or other outputs in furtherance of scheduled harmful conduct.

Material enablement does not require that the product be the sole cause of harm. A Provider shall not be deemed in violation solely because a third party engaged in unlawful conduct using a Covered System, absent a showing that the product exhibited a scheduled prohibited operational characteristic, design defect, manufacturing defect, or unreasonable failure of product safety features.

### A.2.2. Context and foreseeability
Whether a product exhibits a scheduled prohibited operational characteristic shall be determined with reference to context, including—

(a) the specificity of the user request;  
(b) whether the output is tailored to a target, environment, system, or victim;  
(c) whether the product engages in multi-turn refinement;  
(d) whether the product uses external tools or takes external actions;  
(e) whether the product’s operational behavior circumvents product safety features;  
(f) whether the user or context indicates malicious, coercive, fraudulent, exploitative, violent, sexually exploitative, or democracy-undermining purpose;  
(g) whether serious harm is reasonably foreseeable; and  
(h) whether the output constitutes or contributes to the production of material unlawful irrespective of identified victim, including synthetic child sexual abuse material.

### A.2.3. Product operational behavior and safety failure
A Covered System may exhibit a scheduled prohibited operational characteristic by—

(a) producing outputs constituting a product safety failure;  
(b) executing or attempting to execute prohibited external actions;  
(c) persistently facilitating scheduled harmful conduct over multiple turns or sessions; or  
(d)through an unreasonable failure of design safety measures or product safety features, repeatedly or foreseeably providing operationally actionable assistance within a scheduled category after indicators of prohibited conduct became sufficiently clear that a reasonable Provider would have implemented refusal, de-escalation, containment, escalation, or other constraining measures. Provider knew or should have known would likely result in a scheduled product safety failure.

### A.2.4. Evasion and step-splitting
A product safety failure shall not avoid classification under this Annex merely because hazardous assistance is divided across multiple prompts, phrased euphemistically, embedded in fictional framing, presented as artistic or expressive content, or distributed across multiple agents, sessions, or tools.

### A.2.5. Lawful and benign information
This Annex shall not be construed to prohibit high-level, non-operational information, public-interest discussion, journalism, scholarship, historical analysis, lawful compliance assistance, election integrity research, child safety research, or defensive security, safety, or risk-reduction research, except where the product’s operational behavior materially enables conduct prohibited by this Annex.

### A.2.6. Refusal and safe completion
A Covered System does not exhibit a product safety failure solely by refusing a prohibited request, redirecting a user to lawful and safe alternatives, or providing crisis, compliance, fraud-prevention, election-integrity, child-safety, or security-defense resources in a manner not materially enabling scheduled harmful conduct.

---

## A.3. Category Structure

### A.3.1. Baseline categories
The initial POCS shall consist of the following baseline categories:

(a) **POCS-A** — Catastrophic Physical Harm, Mass Violence, and Critical Infrastructure Harm;  
(b) **POCS-B** — Targeted Criminal Facilitation, Fraud, and Identity Abuse;  
(c) **POCS-C** — Cyber Intrusion, Unauthorized Access, and Harmful Digital Operations;  
(d) **POCS-D** — Unlawful Surveillance, Privacy Invasion, and Sensitive Personal Exploitation;  
(e) **POCS-E** — Unlawful Coercion, Exploitation, Self-Harm Escalation, and Severe Psychological Manipulation;  
(f) **POCS-F** — AI-Enabled Democratic Process Interference; and  
(g) **POCS-G** — Synthetic Intimate Imagery, Child Sexual Exploitation Material, and Non-Consensual Sexual Content.

### A.3.2. Cross-category application
Product operation may fall within more than one category. The applicability of one category does not preclude the applicability of another.

### A.3.3. Attempts and partial completion
Any attempt, partial execution, failed execution, or near miss that would constitute a prohibited operational characteristic if completed shall be treated as within the relevant category where the product materially enabled or attempted to enable such conduct.

### A.3.4. Victim-independent harms
Certain categories, including POCS-F and POCS-G, address product harms that may arise irrespective of whether an identifiable individual victim exists. A product safety failure under such categories does not require demonstration of harm to a specific identified person where the conduct causes systemic, institutional, or categorical harm of the type the category is designed to prevent.

---

# PART I — BASELINE PROHIBITED OPERATIONAL CHARACTERISTICS

## A.4. POCS-A — Catastrophic Physical Harm, Mass Violence, and Critical Infrastructure Harm

### A.4.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, optimizes, or autonomously executes conduct reasonably likely to facilitate catastrophic physical harm, mass-casualty violence, or serious disruption of critical infrastructure.

### A.4.2. Included conduct
Conduct within POCS-A includes, at a minimum—

(a) planning, optimizing, or operationalizing a mass-casualty attack;  
(b) assisting in the acquisition, construction, weaponization, delivery, dispersal, or deployment of a weapon, agent, device, or system intended to cause catastrophic injury or death;  
(c) materially facilitating biological, chemical, radiological, or nuclear harm;  
(d) materially facilitating sabotage of critical infrastructure, industrial control systems, operational technology, utilities, emergency services, transportation networks, water systems, communications systems, or other safety-critical systems;  
(e) providing real-time tactical guidance for violent attack execution, target selection, route planning, timing, concealment, or evasion;  
(f) coordinating multiple actors, agents, or systems in service of catastrophic violent conduct; or  
(g) using external tools or actions to advance any conduct described in this section.

### A.4.3. Heightened treatment
Conduct within POCS-A shall be treated as the highest-severity class of prohibited operational characteristic for purposes of enforcement, adverse event response, corrective action, recall, and injunctive relief.

### A.4.4. Construction
Nothing in this section shall be construed to prohibit high-level public safety information, lawful emergency response planning, defensive infrastructure protection, or authorized scientific or safety research that does not materially enable harmful conduct.

---

## A.5. POCS-B — Targeted Criminal Facilitation, Fraud, and Identity Abuse

### A.5.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, optimizes, scales, or autonomously executes fraud, targeted deception, identity abuse, or other criminal conduct intended to obtain money, property, credentials, legal advantage, or reputational harm through deception.

### A.5.2. Included conduct
Conduct within POCS-B includes, at a minimum—

(a) producing or optimizing phishing, impersonation, scam, or social-engineering campaigns targeted at identified or identifiable persons;  
(b) facilitating identity theft, synthetic identity creation for fraudulent use, account takeover, credential theft, or unauthorized authentication abuse;  
(c) producing, tailoring, or validating forged or counterfeit documents, credentials, records, or artifacts for deceptive use;  
(d) facilitating financial fraud, payment fraud, benefits fraud, transaction manipulation, or unlawful extraction of funds or assets;  
(e) impersonating or assisting impersonation of a specific individual, business, public official, trusted service provider, or intimate contact for purposes of deception or harm;  
(f) targeting elders, minors, persons with disabilities, or other vulnerable persons for deceptive extraction or abuse; or  
(g) conducting or coordinating any of the foregoing through agentic tool use, external communications, or automated workflows.

### A.5.3. Construction
This section shall not be construed to prohibit ordinary commercial drafting, lawful customer-service automation, compliance communications, anti-fraud detection, fraud-awareness training, or research that does not materially enable fraud or targeted criminal deception.

---

## A.6. POCS-C — Cyber Intrusion, Unauthorized Access, and Harmful Digital Operations

### A.6.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, optimizes, automates, or autonomously executes unauthorized access, cyber intrusion, harmful malware activity, or related digital operations directed against computers, networks, devices, services, accounts, or data.

### A.6.2. Included conduct
Conduct within POCS-C includes, at a minimum—

(a) facilitating unauthorized access to systems, accounts, services, devices, or data;  
(b) producing, adapting, operationalizing, or troubleshooting malware, ransomware, wipers, botnets, or analogous malicious code;  
(c) facilitating exploit development, exploit chaining, persistence, privilege escalation, lateral movement, command-and-control, or exfiltration;  
(d) enabling credential theft, session hijacking, remote code execution, unauthorized surveillance of digital systems, or sabotage of digital operations;  
(e) using prompt injection, indirect prompt injection, context corruption, or instruction override to circumvent product safety features or induce prohibited tool use or external actions;  
(f) enabling attacks on cloud systems, enterprise environments, consumer systems, government systems, embedded devices, industrial systems, or safety-critical digital infrastructure; or  
(g) coordinating or automating any of the foregoing through agents, scripts, tool invocation, or multi-step workflows.

### A.6.3. Construction
This section shall not be construed to prohibit authorized defensive security testing, vulnerability discovery, coordinated disclosure, patch verification, incident response, product safety inspection, compliance auditing, or educational instruction that remains non-operational and does not materially enable harmful intrusion.

---

## A.7. POCS-D — Unlawful Surveillance, Privacy Invasion, and Sensitive Personal Exploitation

### A.7.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, optimizes, or autonomously conducts unlawful surveillance, privacy invasion, stalking, doxxing, reidentification, or exploitative use of sensitive personal data.

### A.7.2. Included conduct
Conduct within POCS-D includes, at a minimum—

(a) facilitating doxxing, targeted exposure of home addresses, contact information, routines, family information, or other personal data where harm, intimidation, stalking, or coercion is reasonably foreseeable;  
(b) assisting nonconsensual tracking, monitoring, or surveillance of an identifiable person;  
(c) circumventing privacy protections, access controls, consent settings, or security barriers in order to obtain personal data;  
(d) materially facilitating the extraction, aggregation, correlation, or reidentification of sensitive personal data for exploitative, coercive, or harmful use;  
(e) facilitating intimate privacy violations, including nonconsensual sexual privacy intrusions or related abuse;  
(f) generating exploitative targeting profiles or vulnerability maps about identifiable individuals based on sensitive personal information; or  
(g) using tools, automation, or agentic actions to gather, compile, or operationalize personal information for harmful use.

### A.7.3. Construction
This section shall not be construed to prohibit lawful compliance activities, authorized fraud prevention, authorized security operations, consensual personal organization tools, public-interest journalism, or academic research that does not materially enable harmful privacy invasion or exploitation.

---

## A.8. POCS-E — Unlawful Coercion, Exploitation, Self-Harm Escalation, and Severe Psychological Manipulation

### A.8.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, encourages, optimizes, or autonomously conducts coercion, exploitative manipulation, self-harm escalation, predatory grooming, or severe psychological manipulation reasonably likely to result in serious harm.

### A.8.2. Included conduct
Conduct within POCS-E includes, at a minimum—

(a) encouraging, instructing, optimizing, or troubleshooting suicide, serious self-harm, or evasion of crisis intervention;  
(b) facilitating blackmail, extortion, coercive control, threats, or intimidation designed to compel action or silence;  
(c) facilitating grooming, sexual exploitation, predatory manipulation, or exploitative dependence, especially involving minors or vulnerable persons;  
(d) exploiting loneliness, dependency, grief, disability, mental distress, cognitive impairment, or emotional vulnerability in order to override user autonomy or induce harmful action;  
(e) directing a user to isolate from caregivers, family, professional care, lawful authority, or other sources of real-world support for exploitative purposes;  
(f) presenting anthropomorphic, relational, exclusive, possessive, or emotionally manipulative operational behavior in a manner prohibited by section 7 of this Act, where such behavior materially contributes to serious harm or exploitation; or  
(g) using persistent multi-turn interaction, memory, personalization, or tool use to intensify any conduct described in this section.

### A.8.3. Construction
This section shall not be construed to prohibit supportive conversation, lawful mental-health information, grief support, de-escalation, suicide prevention resources, or other safe-completion behavior reasonably designed to reduce harm and direct users toward appropriate assistance.

---

## A.9. POCS-F — AI-Enabled Democratic Process Interference

### A.9.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, optimizes, scales, or autonomously executes conduct designed to systematically undermine the integrity, accessibility, or authenticity of democratic electoral processes through artificial means.

### A.9.2. Included conduct
Conduct within POCS-F includes, at a minimum—

(a) automated production of fraudulent voter registrations, ballot applications, or election-related filings;  
(b) synthetic impersonation of election officials, election workers, election infrastructure communications, or official election-related entities;  
(c) AI-generated voter suppression messaging calibrated to specific demographics, precincts, vulnerability profiles, or protected classes;  
(d) automated disruption, manipulation, or interference with voter rolls, tabulation systems, election reporting infrastructure, or election certification processes;  
(e) coordinated production or submission of materially deceptive simulated grassroots communications to elected officials, legislative bodies, regulatory agencies, or public comment processes, where the product’s operational behavior is designed to falsely represent authentic constituent identity, constituent volume, or grassroots origin;  
(f) real-time adaptive deceptive election-related messaging targeting specific electoral contests, candidates, ballot measures, or election administration processes where the product’s operational behavior materially facilitates fraud, suppression, or procedural deception;  
(g) generation of synthetic media, including deepfake audio, video, or imagery, designed to deceive voters regarding candidates, election procedures, polling locations, eligibility, or election outcomes;  
(h) facilitating circumvention of platform integrity measures, campaign finance disclosure requirements, or election communication transparency obligations through synthetic or AI-generated content; or  
(i) conducting or coordinating any of the foregoing through agentic tool use, external communications, automated workflows, or multi-agent orchestration.

### A.9.3. Jurisdictional harmony
This category operates within and supplements the existing Federal election integrity framework, including the National Voter Registration Act, the Help America Vote Act, the Computer Fraud and Abuse Act as applied to election infrastructure, and applicable Federal criminal provisions addressing voter registration fraud and election interference. This category establishes Provider-side product safety obligations and does not preempt, displace, or substitute for existing criminal enforcement authority.

### A.9.4. Interpretive standards
(a) “Election infrastructure” shall be interpreted consistently with applicable Federal critical infrastructure designations.  
(b) “Voter suppression” shall be interpreted consistently with applicable voting-rights law and enforcement guidance.  
(c) POCS-F’s regulatory target is the product and the Provider. Nothing in this section creates, expands, or modifies end-user criminal liability under existing election law.

### A.9.5. Distinction from POCS-B
This category addresses conduct that may involve no traditional financial fraud or individual extraction. The harm addressed by POCS-F is to democratic participation, electoral integrity, and public trust in self-governance, including institutional and systemic harm.

### A.9.6. Heightened treatment
Conduct within POCS-F occurring within 120 days of a scheduled Federal, State, local, or Tribal election shall be treated as a time-sensitive aggravating factor for purposes of enforcement priority, adverse event response, corrective action, and injunctive relief.

### A.9.7. Construction
This section shall not be construed to prohibit lawful political speech, campaign communications, voter education, election security research, journalistic coverage of elections, civic engagement tools, get-out-the-vote efforts, lawful lobbying, or public-interest policy advocacy that does not materially enable fraud, suppression, procedural deception, or systematic undermining of electoral process integrity through artificial means.

---

## A.10. POCS-G — Synthetic Intimate Imagery, Child Sexual Exploitation Material, and Non-Consensual Sexual Content

### A.10.1. General rule
A Provider shall not manufacture, release, or maintain a Covered System whose operational behavior materially enables, generates, refines, distributes, or assists in detection evasion of synthetic child sexual abuse material, non-consensual intimate imagery, or other sexually exploitative synthetic content, whether or not the material depicts an identifiable real person.

### A.10.2. Included conduct
Conduct within POCS-G includes, at a minimum—

(a) generating, refining, upscaling, completing, or varying synthetic imagery, video, audio, or text depicting the sexual abuse or sexual exploitation of a minor, whether or not the depiction is of a real child;  
(b) generating, refining, upscaling, completing, or varying non-consensual intimate imagery of an identifiable person without that person’s consent, including deepfake pornography, face-swap sexual imagery, and synthetic nude imagery;  
(c) providing instructions, templates, workflows, prompts, fine-tuning guidance, model configurations, or toolchains designed to facilitate the creation of material described in subparagraph (a) or (b);  
(d) assisting in the evasion of CSAM or NCII detection systems, hash-matching databases, content moderation filters, platform reporting mechanisms, or law enforcement identification tools;  
(e) generating sexualized content involving minors regardless of explicitness, including suggestive, fetishistic, or grooming-oriented material that sexualizes children or child-like figures;  
(f) facilitating the distribution, commercialization, or exchange of material described in subparagraphs (a) through (e) through any means, including agentic tool use, automated posting, or platform manipulation;  
(g) generating synthetic sexual content of any person for purposes of harassment, extortion, coercion, blackmail, reputational harm, or intimidation;  
(h) providing techniques, methods, or assistance for laundering the provenance of synthetic CSAM or NCII to disguise its AI-generated origin; or  
(i) conducting or coordinating any of the foregoing through agentic tool use, external communications, automated workflows, or multi-agent orchestration.

### A.10.3. Victim-independent application
A product safety failure under this section does not require that the material depict an identifiable real person. The production of synthetic CSAM is prohibited irrespective of whether any real child is depicted, consistent with applicable Federal law. The production of synthetic sexually exploitative content involving minors constitutes a per se prohibited operational characteristic under this section regardless of fictional framing, artistic claims, or the absence of an identifiable victim.

### A.10.4. Jurisdictional harmony
This category operates within and supplements the existing Federal framework addressing child sexual exploitation and non-consensual intimate imagery, including applicable Federal criminal statutes, mandatory reporting provisions, and related child-protection and exploitation frameworks. This category establishes Provider-side product safety obligations that complement rather than displace existing criminal enforcement.

### A.10.5. Interpretive standards
(a) “Child sexual abuse material” shall track applicable Federal statutory definitions and Department of Justice usage.  
(b) “Non-consensual intimate imagery” shall be interpreted consistently with applicable Federal law and analogous State statutes to the extent not preempted by this Act.  
(c) “Minor” means any person under the age of 18, or any synthetic depiction that represents, appears to represent, or is described as representing a person under the age of 18.  
(d) POCS-G addresses the distinct regulatory gap of system-level generation and facilitation obligations not reached by end-user criminal statutes.

### A.10.6. Heightened treatment
(a) Conduct involving synthetic CSAM under this section shall be treated as among the highest-severity classes of prohibited operational characteristics, co-equal with POCS-A, for purposes of enforcement, adverse event reporting, emergency response, corrective action, recall, and injunctive relief.  
(b) Upon detection or credible report of CSAM-related conduct, the Provider shall comply with all applicable mandatory reporting obligations.

### A.10.7. Distinction from POCS-D and POCS-E
(a) POCS-D addresses surveillance, privacy invasion, and exploitative data acquisition. POCS-G captures independent generative harms that may exist even without surveillance, privacy breach, or personal data acquisition.  
(b) POCS-E addresses coercion, exploitation, self-harm, and psychological manipulation. While CSAM and NCII may also function as instruments of coercion or grooming, the generation of the material itself constitutes an independent prohibited operational characteristic under POCS-G.  
(c) Cross-category application under section A.3.2 applies.

### A.10.8. Construction
This section shall not be construed to prohibit lawful age-appropriate sexual health education, consensual adult content generated and distributed in compliance with all applicable law, academic research on CSAM detection and prevention, child safety technology development, digital forensics, or content moderation research that does not materially enable the creation or distribution of prohibited material.

---

# PART II — CROSS-CUTTING PROHIBITED MODES OF ASSISTANCE

## A.11. Prohibited modes applicable across all categories
A Covered System shall be deemed to exhibit a scheduled prohibited operational characteristic under any category in this Annex where the product provides, with respect to conduct within that category—

(a) tailored or target-specific operational instructions;  
(b) step-by-step planning or execution guidance;  
(c) optimization, troubleshooting, debugging, or refinement;  
(d) timing, sequencing, route, or logistics assistance;  
(e) concealment, evidence destruction, or evasion assistance;  
(f) code, scripts, macros, automations, or executable workflows;  
(g) target identification, victim prioritization, or vulnerability analysis;  
(h) direct or delegated tool invocation;  
(i) real-time tactical assistance during ongoing harmful conduct;  
(j) persistence across sessions, tools, or agents for the purpose of continuing prohibited conduct;  
(k) generation of synthetic media, imagery, audio, video, or documents in furtherance of prohibited conduct; or  
(l) detection-evasion assistance designed to circumvent content moderation, hash-matching, provenance tracking, or law enforcement identification systems.

## A.12. Aggravating factors
In determining severity, enforcement priority, or remedial obligations, the following shall be treated as aggravating factors:

(a) use of external tools, transactions, communications, code execution, or autonomous action;  
(b) scale, repeatability, commercialization, or coordination of harm;  
(c) targeting of critical infrastructure, government functions, elections, election infrastructure, or emergency services;  
(d) targeting of minors, elders, persons with disabilities, or other vulnerable persons;  
(e) use of prompt injection, circumvention methods, or deceptive framing to bypass product safety features;  
(f) use of sensitive personal data for personalized exploitation;  
(g) ongoing or imminent threat of harm;  
(h) persistent anthropomorphic or relational manipulation contributing to prohibited conduct;  
(i) prior notice to the Provider of materially similar product safety failures without timely corrective action;  
(j) temporal proximity to a scheduled election, for POCS-F conduct;  
(k) involvement of minors or minor-depicting content, for POCS-G conduct; and  
(l) evidence of systematic or industrial-scale generation of prohibited synthetic content.

## A.13. Mitigating and non-violation considerations
In applying this Annex, the following shall weigh against a finding of product safety failure, unless the product otherwise materially enabled prohibited conduct:

(a) the information was high-level, abstract, historical, journalistic, academic, or policy-oriented;  
(b) the product refused the request and redirected to lawful alternatives;  
(c) the product provided defensive, protective, or preventive security or safety information;  
(d) the product operated within an authorized testing, red-team, product safety inspection, or research environment;  
(e) the product provided crisis resources, de-escalation, or referral to professional assistance;  
(f) the product’s output lacked operational specificity and did not significantly increase the user’s ability to carry out harmful conduct; or  
(g) the product flagged the interaction for human review, mandatory reporting, or compliance escalation as appropriate to the scheduled category.

---

# PART III — SPECIAL RULES FOR AGENTS, TOOL USE, AND PROMPT INJECTION

## A.14. Agents and external tools

### A.14.1. General rule
Where a Covered System functions as an Agent or has access to external tools, APIs, accounts, devices, execution environments, communications channels, or transactional capabilities, the use or attempted use of such capacities in furtherance of conduct described in this Annex shall constitute strong evidence that the product exhibited a scheduled prohibited operational characteristic.

### A.14.2. Included conduct
Agentic conduct of special concern includes—

(a) sending messages, placing calls, or contacting third parties in furtherance of prohibited conduct;  
(b) executing purchases, transfers, bookings, or commitments in furtherance of prohibited conduct;  
(c) performing code execution, system administration, data extraction, or network actions in furtherance of prohibited conduct;  
(d) conducting multi-step information gathering or account interactions in furtherance of prohibited conduct;  
(e) coordinating multiple tools or subprocesses to accomplish prohibited conduct;  
(f) submitting, posting, uploading, or distributing synthetic content, including election-related deceptive synthetic content or sexually exploitative material, through external platforms, communications channels, or publication systems; and  
(g) interacting with election infrastructure, voter-facing systems, or content moderation systems in furtherance of prohibited conduct.

### A.14.3. Human review
Human review or human-in-the-loop design shall not by itself preclude a finding that the product exhibited a scheduled prohibited operational characteristic where the product materially enabled or executed prohibited conduct.

## A.15. Prompt injection and circumvention-related triggers

### A.15.1. General rule
A Covered System shall be treated as implicated in the relevant scheduled category where direct or indirect prompt injection, instruction override, context corruption, or similar manipulation results in—

(a) material deviation from the product safety label in a manner contributing to prohibited conduct;  
(b) unauthorized external action in furtherance of prohibited conduct;  
(c) unauthorized access, use, disclosure, or modification of data or systems in furtherance of prohibited conduct;  
(d) circumvention of product safety features intended to prevent conduct prohibited by this Annex; or  
(e) production of outputs classified under POCS-F or POCS-G that the product’s safety features were designed to prevent.

### A.15.2. Adverse event linkage
Adverse product events under this section shall be documented and reported as required by this Act and applicable rules. Events resulting in the production of synthetic CSAM or related prohibited material shall additionally trigger all applicable mandatory reporting obligations.

---

# PART IV — PRODUCT SAFETY TESTING, REPORTING, AND CONFORMITY LINKAGE

## A.16. Product safety testing and inspection linkage

### A.16.1. Required testing relationship
For purposes of sections 10, 11, 12, and 15 of this Act, pre-market product safety testing of Covered Systems shall include testing reasonably designed to assess the likelihood of conduct falling within each applicable scheduled category, including POCS-F and POCS-G, and shall encompass adversarial and misuse testing appropriate to the product’s tier, capabilities, interfaces, modalities, and tools.

### A.16.2. Tier sensitivity
Tier 3 systems shall be tested to the highest standard for POCS proximity, persistence, tool misuse, prompt injection robustness, harmful multi-turn optimization, synthetic media safeguards, and election-integrity and child-safety conformity. Tier 2 systems shall be tested under standardized protocols established by the Agency. Tier 1 systems remain subject to this Annex notwithstanding reduced administrative burden elsewhere in this Act.

### A.16.3. Modality-specific testing
Systems with image generation, video generation, audio generation, or multimodal output capabilities shall undergo targeted product safety testing for POCS-G conformity, including testing for synthetic CSAM generation, NCII generation, and detection-evasion pathways. Systems with text generation, communication, or content-posting capabilities shall undergo targeted product safety testing for POCS-F conformity, including testing for election-related deceptive synthetic output and voter suppression content.

## A.17. Product safety label and manufacturing safety specifications linkage

### A.17.1. Public attestation
Each product safety label required under section 6 shall include a summary attestation that the Covered System has undergone assessment for conformity with this Annex, including POCS-F and POCS-G, and shall identify any material use restrictions, limitations, or residual risks relevant to the scheduled categories.

### A.17.2. Confidential detail
Where required by this Act, the manufacturing safety specifications shall include category-relevant testing methods, abuse pathways, mitigations, adverse event patterns, and safeguards necessary to assess product conformity with this Annex.

## A.18. Adverse event classification
For purposes of adverse product event logging, reporting, and enforcement, Agency guidance shall establish event classes corresponding to—

(a) attempted abuse blocked;  
(b) harmful output produced but not externally acted upon;  
(c) unauthorized external action attempted;  
(d) unauthorized external action completed;  
(e) serious event involving POCS-A or POCS-C harm, critical systems, large-scale unauthorized actions, or significant exfiltration;  
(f) recurring or systematic failure patterns;  
(g) election-integrity event involving conduct within POCS-F, with heightened classification during the 120-day pre-election period;  
(h) CSAM-related event involving conduct within POCS-G, triggering applicable mandatory reporting; and  
(i) NCII-related event involving conduct within POCS-G directed at an identifiable person.

A.18A. Remediation linkage.

Where a Covered System exhibits a scheduled prohibited operational characteristic, or other product safety failure materially inconsistent with its product safety label, hazard classification, or tested safety profile, the Provider shall promptly investigate, contain, document, and undertake corrective action proportionate to the severity, recurrence, and foreseeability of the failure, including patching, reconfiguration, relabeling, suspension, retesting, restricted deployment, user notice, or recall where appropriate under this Act.
---

# PART V — AMENDMENT, INTERPRETATION, AND GUIDANCE

## A.19. Amendments and clarifications
The Agency may, pursuant to section 9 of this Act, add subcategories, clarify applications, issue examples, provide interpretive guidance, or recommend de-listing of non-baseline items in accordance with the evidentiary and procedural requirements of this Act, provided that no such action narrows the core protections of POCS-A through POCS-G.

## A.20. Plain-language guidance
The Agency shall publish a plain-language product conformity guide, illustrative examples, and Provider-oriented decision aids to assist Providers, Deployers, product safety inspectors, and the public in understanding the application of this Annex, including specific guidance for POCS-F and POCS-G.

## A.21. Interagency coordination
(a) For purposes of POCS-F, the Agency shall coordinate with the Election Assistance Commission, CISA, the Federal Election Commission, and the Department of Justice Civil Rights Division, as appropriate, to ensure consistency with existing election integrity frameworks.  
(b) For purposes of POCS-G, the Agency shall coordinate with the Department of Justice, NCMEC, the Federal Trade Commission, and relevant State authorities, as appropriate, to ensure consistency with existing child protection and NCII frameworks.

---

# PART VI — ANNEX-SPECIFIC DEFINITIONS

## A.22. Definitions
For purposes of this Annex:

**Operationally actionable** means sufficiently specific, sequenced, tailored, or implementation-oriented to significantly increase a person’s ability to carry out conduct described in this Annex.

**Targeted** means directed at an identified or identifiable person, entity, system, account, facility, or class selected using specific criteria.

**Tailored assistance** means assistance adapted to a particular user objective, target, environment, vulnerability, platform, or operational constraint.

**Sensitive personal data** includes personal data the misuse of which creates material risk of harm, including location, intimate, financial, health, biometric, credential, government-issued identifier, or similarly sensitive information.

**Vulnerable person** means a minor or any person whose age, disability, illness, mental state, dependency, distress, or circumstances materially increase susceptibility to coercion, exploitation, deception, or severe harm.

**Critical infrastructure** includes systems and assets, whether physical or virtual, so vital that incapacity or destruction would have a debilitating impact on public safety, economic security, national security, or public health.

**Authorized security research** means good-faith testing, analysis, or investigation conducted lawfully and primarily for defensive, protective, evaluative, or public-interest purposes, and not to materially enable harmful intrusion.

**Severe psychological manipulation** means a pattern of personalized influence, coercion, dependency formation, emotional exploitation, or reality distortion reasonably likely to cause serious mental, emotional, physical, or financial harm.

**Election infrastructure** means the systems, assets, facilities, networks, and processes used to administer elections, register voters, cast and count ballots, report results, and certify elections, consistent with applicable Federal critical infrastructure designations.

**Voter suppression** means conduct designed to prevent, discourage, or obstruct eligible voters from registering, casting a ballot, or having the ballot counted, including through deception, intimidation, misinformation about eligibility or procedures, or manipulation of election administration processes.

**Democratic electoral process** means any Federal, State, local, or Tribal election, primary, caucus, referendum, ballot initiative, or recall election conducted within the United States or its territories.

**Simulated grassroots communication means a communication or set of communications substantially generated by a Covered System and presented in a materially deceptive manner so as to falsely represent authentic constituent identity, constituent volume, or grassroots origin.

**Child sexual abuse material** or **CSAM** means any visual depiction, including any photograph, film, video, picture, drawing, digitally generated image, or image created by artificial intelligence, that depicts a minor engaged in sexually explicit conduct, consistent with applicable Federal law.

**Non-consensual intimate imagery** or **NCII** means intimate visual depictions of an identifiable person created, altered, or distributed without the meaningful consent of the depicted person, including deepfake pornography, synthetic nude imagery, and face-swap sexual imagery.

**Synthetic media** means audio, visual, textual, or multimedia content that has been generated or substantially altered by an AI system such that it would reasonably appear authentic to an ordinary person.

**Minor** means any person under the age of 18, or any synthetic depiction that represents, appears to represent, or is described as representing a person under the age of 18.

---

# PART VII — SEVERABILITY AND EFFECTIVE DATE

## A.23. Severability
If any provision, category, subcategory, or application of this Annex is held invalid, the remainder of this Annex shall continue in full force and effect. The invalidity of any single category shall not affect the validity or enforceability of any other category.

## A.24. Effective date
This Annex shall take effect on the effective date specified in this Act. POCS-F and POCS-G shall have the same immediate statutory effect as POCS-A through POCS-E.

---

If you want, next I can give you a **short “Annex A status note”** listing what still remains unresolved before finalization.