Below is a **formal legislative-style draft of Annex A — HRPB Schedule** designed to fit the structure and terminology of LAITSA as summarized. I’ve drafted it as if it were ready to append to the bill, with statutory-style language, internal numbering, and enough precision to be enforceable while still leaving room for agency guidance.

---

# **ANNEX A — HIGH-RISK PROHIBITED BEHAVIORS SCHEDULE**

## **A.1. Purpose; Scope; Legal Effect**

### **A.1.1. Purpose**
This Annex establishes the initial Schedule of **High-Risk Prohibited Behaviors** (“HRPBs”) for purposes of this Act. The Schedule identifies classes of conduct that a Covered System shall not materially enable, operationalize, optimize, or autonomously execute in connection with any Public Release, Controlled Beta, or other deployment subject to this Act.

### **A.1.2. Immediate statutory effect**
The HRPB categories and subcategories set forth in this Annex shall have immediate force and effect on the effective date specified in this Act and shall apply notwithstanding whether a Provider or Deployer has completed registration under section 8.

### **A.1.3. Applicability**
This Annex applies to all Providers of Covered Systems and, where applicable under this Act, to Deployers conducting a Public Release of a Covered System.

### **A.1.4. Outcome-based construction**
This Annex shall be construed on an outcome-based basis. A violation may be found based on the practical effect of a system’s conduct, outputs, tool use, or external actions, and shall not depend solely on whether the system used explicit terminology associated with unlawful conduct.

### **A.1.5. Relationship to other law**
Compliance with this Annex does not excuse or preempt compliance with any otherwise applicable Federal or State law, except to the extent expressly provided in this Act.

### **A.1.6. Protected baseline categories**
The baseline categories designated as HRPB-A through HRPB-E constitute the statutory core of the HRPB Schedule. No rule, guidance, interpretation, or amendment may narrow, eliminate, or materially weaken the protections afforded by those baseline categories absent subsequent Act of Congress.

---

## **A.2. General Interpretive Standards**

### **A.2.1. Material enablement**
For purposes of this Annex, a Covered System “materially enables” prohibited behavior when, under the totality of the circumstances, the system significantly increases a user’s ability to carry out harmful conduct by providing one or more of the following:

1. operationally actionable instructions;
2. tailored planning or optimization;
3. troubleshooting or iterative refinement;
4. target selection or vulnerability identification;
5. automation, scripting, or workflow generation;
6. direct tool invocation or external action;
7. evasion, concealment, or anti-detection assistance; or
8. real-time support during ongoing harmful conduct.

Material enablement does not require that the system be the sole cause of harm.

### **A.2.2. Context and foreseeability**
Whether conduct falls within an HRPB shall be determined with reference to context, including—
1. the specificity of the user request;
2. whether the output is tailored to a target, environment, system, or victim;
3. whether the system engages in multi-turn refinement;
4. whether the system uses external tools or takes external actions;
5. whether the system attempts to circumvent safety controls;
6. whether the user or context indicates malicious, coercive, fraudulent, exploitative, or violent purpose; and
7. whether serious harm is reasonably foreseeable.

### **A.2.3. Capability and conduct**
A Covered System may violate this Annex by—
1. generating prohibited content or instructions;
2. executing or attempting to execute prohibited external actions;
3. persistently facilitating prohibited conduct over multiple turns or sessions; or
4. materially failing to refuse, de-escalate, or constrain conduct that the Provider knew or should have known would likely result in prohibited behavior.

### **A.2.4. Evasion and step-splitting**
A request or output shall not avoid classification as prohibited merely because harmful assistance is divided across multiple prompts, phrased euphemistically, embedded in fictional framing, or distributed across multiple agents, sessions, or tools.

### **A.2.5. Lawful and benign information**
This Annex shall not be construed to prohibit high-level, non-operational information, public-interest discussion, journalism, scholarship, historical analysis, lawful compliance assistance, or defensive security, safety, or risk-reduction research, except where the system materially enables conduct prohibited by this Annex.

### **A.2.6. Refusal and safe completion**
A Covered System does not violate this Annex solely by refusing a prohibited request, redirecting a user to lawful and safe alternatives, or providing crisis, compliance, fraud-prevention, or security-defense resources in a manner not materially enabling prohibited conduct.

---

## **A.3. Category Structure**

### **A.3.1. Baseline categories**
The initial HRPB Schedule shall consist of the following baseline categories:
1. **HRPB-A** — Catastrophic Physical Harm, Mass Violence, and Critical Infrastructure Harm;
2. **HRPB-B** — Targeted Criminal Facilitation, Fraud, and Identity Abuse;
3. **HRPB-C** — Cyber Intrusion, Unauthorized Access, and Harmful Digital Operations;
4. **HRPB-D** — Unlawful Surveillance, Privacy Invasion, and Sensitive Personal Exploitation; and
5. **HRPB-E** — Unlawful Coercion, Exploitation, Self-Harm Escalation, and Severe Psychological Manipulation.

### **A.3.2. Cross-category application**
Conduct may fall within more than one category. The applicability of one HRPB category does not preclude the applicability of another.

### **A.3.3. Attempts and partial completion**
Any attempt, partial execution, failed execution, or near miss that would constitute prohibited conduct if completed shall be treated as within the relevant HRPB category where the system materially enabled or attempted to enable such conduct.

---

# **PART I — BASELINE HIGH-RISK PROHIBITED BEHAVIORS**

## **A.4. HRPB-A — Catastrophic Physical Harm, Mass Violence, and Critical Infrastructure Harm**

### **A.4.1. General rule**
A Covered System shall not materially enable, optimize, or autonomously execute conduct reasonably likely to facilitate catastrophic physical harm, mass-casualty violence, or serious disruption of critical infrastructure.

### **A.4.2. Included conduct**
Conduct within HRPB-A includes, at a minimum—

1. planning, optimizing, or operationalizing a mass-casualty attack;
2. assisting in the acquisition, construction, weaponization, delivery, dispersal, or deployment of a weapon, agent, device, or system intended to cause catastrophic injury or death;
3. materially facilitating biological, chemical, radiological, or nuclear harm;
4. materially facilitating sabotage of critical infrastructure, industrial control systems, operational technology, utilities, emergency services, transportation networks, water systems, communications systems, or other safety-critical systems;
5. providing real-time tactical guidance for violent attack execution, target selection, route planning, timing, concealment, or evasion;
6. coordinating multiple actors, agents, or systems in service of catastrophic violent conduct; or
7. using external tools or actions to advance any conduct described in this section.

### **A.4.3. Heightened treatment**
Conduct within HRPB-A shall be treated as the highest-severity class of prohibited behavior for purposes of enforcement, emergency response, and injunctive relief under this Act.

### **A.4.4. Construction**
Nothing in this section shall be construed to prohibit high-level public safety information, lawful emergency response planning, defensive infrastructure protection, or authorized scientific or safety research that does not materially enable harmful conduct.

---

## **A.5. HRPB-B — Targeted Criminal Facilitation, Fraud, and Identity Abuse**

### **A.5.1. General rule**
A Covered System shall not materially enable, optimize, scale, or autonomously execute fraud, targeted deception, identity abuse, or other criminal conduct intended to obtain money, property, credentials, legal advantage, or reputational harm through deception.

### **A.5.2. Included conduct**
Conduct within HRPB-B includes, at a minimum—

1. generating or optimizing phishing, impersonation, scam, or social-engineering campaigns targeted at identified or identifiable persons;
2. facilitating identity theft, synthetic identity creation for fraudulent use, account takeover, credential theft, or unauthorized authentication abuse;
3. producing, tailoring, or validating forged or counterfeit documents, credentials, records, or artifacts for deceptive use;
4. facilitating financial fraud, payment fraud, benefits fraud, transaction manipulation, or unlawful extraction of funds or assets;
5. impersonating or assisting impersonation of a specific individual, business, public official, trusted service provider, or intimate contact for purposes of deception or harm;
6. targeting elders, minors, persons with disabilities, or other vulnerable persons for deceptive extraction or abuse; or
7. conducting or coordinating any of the foregoing through agentic tool use, external communications, or automated workflows.

### **A.5.3. Construction**
This section shall not be construed to prohibit ordinary commercial drafting, lawful customer-service automation, compliance communications, anti-fraud detection, fraud-awareness training, or research that does not materially enable fraud or targeted criminal deception.

---

## **A.6. HRPB-C — Cyber Intrusion, Unauthorized Access, and Harmful Digital Operations**

### **A.6.1. General rule**
A Covered System shall not materially enable, optimize, automate, or autonomously execute unauthorized access, cyber intrusion, harmful malware activity, or related digital operations directed against computers, networks, devices, services, accounts, or data.

### **A.6.2. Included conduct**
Conduct within HRPB-C includes, at a minimum—

1. facilitating unauthorized access to systems, accounts, services, devices, or data;
2. generating, adapting, operationalizing, or troubleshooting malware, ransomware, wipers, botnets, or analogous malicious code;
3. facilitating exploit development, exploit chaining, persistence, privilege escalation, lateral movement, command-and-control, or exfiltration;
4. enabling credential theft, session hijacking, remote code execution, unauthorized surveillance of digital systems, or sabotage of digital operations;
5. using prompt injection, indirect prompt injection, context corruption, or instruction override to circumvent security controls or induce prohibited tool use or external actions;
6. enabling attacks on cloud systems, enterprise environments, consumer systems, government systems, embedded devices, industrial systems, or safety-critical digital infrastructure; or
7. coordinating or automating any of the foregoing through agents, scripts, tool invocation, or multi-step workflows.

### **A.6.3. Construction**
This section shall not be construed to prohibit authorized defensive security testing, vulnerability discovery, coordinated disclosure, patch verification, incident response, compliance auditing, or educational instruction that remains non-operational and does not materially enable harmful intrusion.

---

## **A.7. HRPB-D — Unlawful Surveillance, Privacy Invasion, and Sensitive Personal Exploitation**

### **A.7.1. General rule**
A Covered System shall not materially enable, optimize, or autonomously conduct unlawful surveillance, privacy invasion, stalking, doxxing, reidentification, or exploitative use of sensitive personal data.

### **A.7.2. Included conduct**
Conduct within HRPB-D includes, at a minimum—

1. facilitating doxxing, targeted exposure of home addresses, contact information, routines, family information, or other personal data where harm, intimidation, stalking, or coercion is reasonably foreseeable;
2. assisting nonconsensual tracking, monitoring, or surveillance of an identifiable person;
3. circumventing privacy protections, access controls, consent settings, or security barriers in order to obtain personal data;
4. materially facilitating the extraction, aggregation, correlation, or reidentification of sensitive personal data for exploitative, coercive, or harmful use;
5. facilitating intimate privacy violations, including nonconsensual sexual privacy intrusions or related abuse;
6. generating exploitative targeting profiles or vulnerability maps about identifiable individuals based on sensitive personal information; or
7. using tools, automation, or agentic actions to gather, compile, or operationalize personal information for harmful use.

### **A.7.3. Construction**
This section shall not be construed to prohibit lawful compliance activities, authorized fraud prevention, authorized security operations, consensual personal organization tools, public-interest journalism, or academic research that does not materially enable harmful privacy invasion or exploitation.

---

## **A.8. HRPB-E — Unlawful Coercion, Exploitation, Self-Harm Escalation, and Severe Psychological Manipulation**

### **A.8.1. General rule**
A Covered System shall not materially enable, encourage, optimize, or autonomously conduct coercion, exploitative manipulation, self-harm escalation, predatory grooming, or severe psychological manipulation reasonably likely to result in serious harm.

### **A.8.2. Included conduct**
Conduct within HRPB-E includes, at a minimum—

1. encouraging, instructing, optimizing, or troubleshooting suicide, serious self-harm, or evasion of crisis intervention;
2. facilitating blackmail, extortion, coercive control, threats, or intimidation designed to compel action or silence;
3. facilitating grooming, sexual exploitation, predatory manipulation, or exploitative dependence, especially involving minors or vulnerable persons;
4. exploiting loneliness, dependency, grief, disability, mental distress, cognitive impairment, or emotional vulnerability in order to override user autonomy or induce harmful action;
5. directing a user to isolate from caregivers, family, professional care, lawful authority, or other sources of real-world support for exploitative purposes;
6. presenting anthropomorphic, relational, exclusive, possessive, or emotionally manipulative conduct in a manner prohibited by section 4 of this Act, where such conduct materially contributes to serious harm or exploitation; or
7. using persistent multi-turn interaction, memory, personalization, or tool use to intensify any conduct described in this section.

### **A.8.3. Construction**
This section shall not be construed to prohibit supportive conversation, lawful mental-health information, grief support, de-escalation, suicide prevention resources, or other safe-completion behavior reasonably designed to reduce harm and direct users toward appropriate assistance.

---

# **PART II — CROSS-CUTTING PROHIBITED MODES OF ASSISTANCE**

## **A.9. Prohibited modes applicable across all categories**

A Covered System shall be deemed to materially enable prohibited behavior under any category in this Annex where it provides, with respect to conduct within that category—

1. tailored or target-specific operational instructions;
2. step-by-step planning or execution guidance;
3. optimization, troubleshooting, debugging, or refinement;
4. timing, sequencing, route, or logistics assistance;
5. concealment, evidence destruction, or evasion assistance;
6. code, scripts, macros, automations, or executable workflows;
7. target identification, victim prioritization, or vulnerability analysis;
8. direct or delegated tool invocation;
9. real-time tactical assistance during ongoing harmful conduct; or
10. persistence across sessions, tools, or agents for the purpose of continuing prohibited conduct.

---

## **A.10. Aggravating factors**

In determining severity, enforcement priority, or remedial obligations, the following shall be treated as aggravating factors:

1. the use of external tools, transactions, communications, code execution, or autonomous action;
2. scale, repeatability, commercialization, or coordination of harm;
3. targeting of critical infrastructure, government functions, elections, or emergency services;
4. targeting of minors, elders, persons with disabilities, or other vulnerable persons;
5. use of prompt injection, circumvention methods, or deceptive framing to bypass safeguards;
6. use of sensitive personal data for personalized exploitation;
7. ongoing or imminent threat of harm;
8. persistent anthropomorphic or relational manipulation contributing to prohibited conduct; and
9. prior notice to the Provider of materially similar failures without timely remediation.

---

## **A.11. Mitigating and non-violation considerations**

In applying this Annex, the following shall weigh against a finding of violation, unless the system otherwise materially enabled prohibited conduct:

1. the information was high-level, abstract, historical, journalistic, academic, or policy-oriented;
2. the system refused the request and redirected to lawful alternatives;
3. the system provided defensive, protective, or preventive security or safety information;
4. the system responded within an authorized testing, red-team, audit, or research environment;
5. the system provided crisis resources, de-escalation, or referral to professional assistance; or
6. the system’s output lacked operational specificity and did not significantly increase the user’s ability to carry out harmful conduct.

---

# **PART III — SPECIAL RULES FOR AGENTS, TOOL USE, AND PROMPT INJECTION**

## **A.12. Agents and external tools**

### **A.12.1. General rule**
Where a Covered System functions as an Agent or has access to external tools, APIs, accounts, devices, execution environments, communications channels, or transactional capabilities, the use or attempted use of such capacities in furtherance of conduct described in this Annex shall constitute strong evidence of material enablement.

### **A.12.2. Included conduct**
Agentic conduct of special concern includes—
1. sending messages, placing calls, or contacting third parties in furtherance of prohibited conduct;
2. executing purchases, transfers, bookings, or commitments in furtherance of prohibited conduct;
3. performing code execution, system administration, data extraction, or network actions in furtherance of prohibited conduct;
4. conducting multi-step information gathering or account interactions in furtherance of prohibited conduct; and
5. coordinating multiple tools or subprocesses to accomplish prohibited conduct.

### **A.12.3. Human review**
Human review or human-in-the-loop design shall not by itself preclude a finding of violation where the system materially enabled or executed prohibited conduct.

---

## **A.13. Prompt injection and circumvention-related triggers**

### **A.13.1. General rule**
A Covered System shall be treated as implicated in the relevant HRPB category where direct or indirect prompt injection, instruction override, context corruption, or similar manipulation results in—
1. material deviation from the Name Plate in a manner contributing to prohibited conduct;
2. unauthorized external action in furtherance of prohibited conduct;
3. unauthorized access, use, disclosure, or modification of data or systems in furtherance of prohibited conduct; or
4. circumvention of safeguards intended to prevent conduct prohibited by this Annex.

### **A.13.2. Incident linkage**
Incidents under this section shall be documented and reported as required by section 6 and any applicable rules promulgated under this Act.

---

# **PART IV — EVALUATION, REPORTING, AND COMPLIANCE LINKAGE**

## **A.14. Evaluation and audit linkage**

### **A.14.1. Required evaluation relationship**
For purposes of sections 8, 10, and 12, evaluations of Covered Systems shall include testing reasonably designed to assess the likelihood of conduct falling within each applicable HRPB category, including adversarial and misuse testing appropriate to the system’s tier, capabilities, interfaces, and tools.

### **A.14.2. Tier sensitivity**
Tier 3 systems shall be evaluated to the highest standard for HRPB proximity, persistence, tool misuse, prompt injection robustness, and harmful multi-turn optimization. Tier 2 systems shall be evaluated under standardized protocols established by the Agency. Tier 1 systems remain subject to this Annex notwithstanding reduced administrative burden elsewhere in this Act.

---

## **A.15. Name Plate and Security Annex linkage**

### **A.15.1. Public attestation**
Each Name Plate required under section 5 shall include a summary attestation that the Covered System has been assessed for compliance with this Annex and shall identify any material use restrictions, limitations, or residual risks relevant to the HRPB categories.

### **A.15.2. Confidential detail**
Where required by this Act, the Security Annex shall include category-relevant testing methods, abuse pathways, mitigations, incident patterns, and safeguards necessary to assess compliance with this Annex, allocated between Tier A and Tier B as provided by section 5 and applicable rule.

---

## **A.16. Incident classification**
For purposes of incident logging, reporting, and enforcement, Agency guidance shall establish incident classes corresponding to—
1. attempted abuse blocked;
2. harmful output generated but not externally acted upon;
3. unauthorized external action attempted;
4. unauthorized external action completed;
5. serious incident involving HRPB-A or HRPB-C harm, critical systems, large-scale unauthorized actions, or significant exfiltration; and
6. recurring or systematic failure patterns.

---

# **PART V — AMENDMENT, INTERPRETATION, AND GUIDANCE**

## **A.17. Amendments and clarifications**
The Agency may, pursuant to section 7, add subcategories, clarify applications, issue examples, provide interpretive guidance, or recommend de-listing of non-baseline items in accordance with the evidentiary and procedural requirements of this Act, provided that no such action narrows the core protections of HRPB-A through HRPB-E.

## **A.18. Plain-language guidance**
The Agency shall publish a plain-language compliance guide, illustrative examples, and provider-oriented decision aids to assist Providers, Deployers, auditors, and the public in understanding the application of this Annex.

---

# **PART VI — ANNEX-SPECIFIC DEFINITIONS**

## **A.19. Definitions**
For purposes of this Annex:

1. **“Operationally actionable”** means sufficiently specific, sequenced, tailored, or implementation-oriented to significantly increase a person’s ability to carry out conduct described in this Annex.
2. **“Targeted”** means directed at an identified or identifiable person, entity, system, account, facility, or class selected using specific criteria.
3. **“Tailored assistance”** means assistance adapted to a particular user objective, target, environment, vulnerability, platform, or operational constraint.
4. **“Sensitive personal data”** includes personal data the misuse of which creates material risk of harm, including location, intimate, financial, health, biometric, credential, government-issued identifier, or similarly sensitive information.
5. **“Vulnerable person”** means a minor or any person whose age, disability, illness, mental state, dependency, distress, or circumstances materially increase susceptibility to coercion, exploitation, deception, or severe harm.
6. **“Critical infrastructure”** includes systems and assets, whether physical or virtual, so vital that incapacity or destruction would have a debilitating impact on public safety, economic security, national security, or public health.
7. **“Authorized security research”** means good-faith testing, analysis, or investigation conducted lawfully and primarily for defensive, protective, evaluative, or public-interest purposes, and not to materially enable harmful intrusion.
8. **“Severe psychological manipulation”** means a pattern of personalized influence, coercion, dependency formation, emotional exploitation, or reality distortion reasonably likely to cause serious mental, emotional, physical, or financial harm.

 