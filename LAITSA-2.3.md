LAITSA DRAFT 2.3
### Full Revised Bill Text

---

# LLM & Agent Integrity, Transparency, and Safety Act
## Draft 2.3
*All confirmed amendments incorporated. Three items remain sponsor-determined and are marked [SPONSOR-DETERMINED]. Statutory Annexes A, B, and C are referenced throughout and will be drafted as a separate companion document. Items 7, 10, and 11 remain open and are marked [PENDING SPONSOR DECISION].*

---

## SECTION 1. SHORT TITLE

This Act may be cited as the **"LLM & Agent Integrity, Transparency, and Safety Act"** or **"LAITSA."**

---

## SECTION 2. FINDINGS AND PURPOSE

### 2.1 Congressional Findings

Congress finds that:

(a) Artificial intelligence systems, including large language models and autonomous agents, are rapidly being deployed across critical sectors of the American economy, including communications, finance, healthcare, defense, and public infrastructure;

(b) The United States has a compelling national interest in maintaining global leadership in artificial intelligence research, development, and deployment, and in ensuring that such leadership is built on a foundation of accountability, transparency, and security consistent with the Executive Order on the National Policy Framework for Artificial Intelligence signed December 11, 2025;

(c) Current federal law does not provide a unified framework for the registration, disclosure, or behavioral accountability of AI systems prior to public release, creating regulatory uncertainty that disadvantages responsible developers and leaves the public without enforceable protections;

(d) Certain AI behaviors — including enablement of weapons of mass destruction, large-scale fraud, cyberoffense, and coercive surveillance — present risks of a magnitude that warrants categorical prohibition as reflected in the High-Risk Prohibited Behaviors Schedule set forth in Annex A to this Act, which has immediate statutory effect upon enactment;

(e) Anthropomorphic deception by AI systems — including systems designed to simulate human identity, emotional attachment, or consciousness — poses specific risks to vulnerable populations and to the integrity of human-AI interaction;

(f) A risk-tiered, outcome-based regulatory framework that imposes minimal burden on low-risk innovators while establishing rigorous accountability for high-capability frontier systems is the approach most consistent with American competitiveness and with the policy objectives of the Executive Branch;

(g) Existing federal agencies — including the National Telecommunications and Information Administration, the Federal Trade Commission, the Federal Communications Commission, the Department of Homeland Security, and the National Institute of Standards and Technology — possess the expertise and existing authority to implement such a framework without the creation of a new federal agency;

(h) Harmonization with existing legal regimes governing civil rights, privacy, child protection, intellectual property, election integrity, and FCC-regulated communications is essential to the coherence and legitimacy of any AI accountability framework;

(i) The protection of academic and nonprofit AI research — including defensive research into high-risk AI behaviors — is essential to maintaining American AI leadership and must be preserved through appropriately tailored exemptions that maintain security without creating undue compliance burden.

### 2.2 Purposes

The purposes of this Act are to:

(1) Prevent anthropomorphic deception and AI-induced dependency harms to consumers, particularly vulnerable populations;
(2) Require transparent, versioned public disclosures of model and agent behavior prior to public release;
(3) Require prompt-injection and jailbreak defenses and auditable incident handling procedures;
(4) Prohibit high-risk AI-enabled behaviors through the statutory HRPB Schedule in Annex A, with agency authority to update through notice-and-comment rulemaking;
(5) Establish low-burden registration requirements prior to public release, calibrated to system risk tier as defined in Annex B;
(6) Preserve low-barrier pathways for innovation, particularly for Tier 1 and open-source systems;
(7) Harmonize with existing federal and state legal regimes without preemption of stronger protections except as specifically provided in Section 9.3;
(8) Protect academic and nonprofit AI research through appropriately tailored exemptions while maintaining full HRPB behavioral prohibitions.

---

## SECTION 3. DEFINITIONS

As used in this Act:

**(a) "Covered System"** means any large language model, generative AI system, or autonomous AI agent made available for public use or Controlled Beta within the United States, whether operated by a Provider directly or made available through a Deployer, excluding:
(i) Internal research and development systems not accessible to external users;
(ii) Systems used exclusively for classified government purposes;
(iii) Systems used solely for personal non-commercial use with no public-facing deployment;
(iv) Academic Research Deployments qualifying under Section 8.6.

**(b) "Large Language Model" or "LLM"** means a machine learning model trained on large-scale text or multimodal data and capable of generating natural language outputs in response to natural language inputs, including but not limited to generative pre-trained transformer models and their successors.

**(c) "Agent"** means a Covered System that takes or initiates actions in external environments — including executing code, accessing external data sources, sending communications, interacting with APIs, or operating tools — with or without human approval of each individual action step.

**(d) "Provider"** means any person or entity that develops, trains, fine-tunes, or maintains a Covered System and makes it available for Public Release or Controlled Beta.

**(e) "Deployer"** means any person or entity that obtains access to a Covered System from a Provider and offers it to end users, whether directly or through an intermediary product or service.

**(f) "Public Release"** means making a Covered System available to any member of the general public without meaningful technical access restriction, including through web interfaces, APIs with public key access, downloadable model weights, or app store distribution.

**(g) "Controlled Beta"** means a pre-release deployment of a Covered System with documented access controls limiting users to a defined population, active monitoring, capability gating, and beta-specific disclosures as required under Section 8.5.

**(h) "Name Plate"** means the versioned, public-facing disclosure document required under Section 5 for each materially distinct model, version, or deployment mode.

**(i) "Security Annex"** means the confidential technical filing required under Section 5.2, divided into Tier A content filed with NTIA and Tier B content filed with CISA, both through the single portal established under Section 14.

**(j) "Security Annex — Tier A Content"** means Security Annex content routed to and maintained by the NTIA Security Annex Custodian, including persona design enforcement mechanics, HRPB compliance thresholds, tool permission structures, and red team summaries without exploit details.

**(k) "Security Annex — Tier B Content"** means Security Annex content routed to and maintained by CISA under the Protected Critical Infrastructure Information program, including specific prompt injection defense implementations, exploit-adjacent technical details, vulnerability threshold configurations, and tool wiring specifics that if disclosed would materially increase attack surface.

**(l) "Prompt Injection — Direct"** means an adversarial instruction embedded in a user-provided input that attempts to override, circumvent, or materially alter a Covered System's programmed behavior, safety constraints, or persona boundaries.

**(m) "Prompt Injection — Indirect"** means an adversarial instruction embedded in external content retrieved or processed by a Covered System that attempts to override, circumvent, or materially alter the system's programmed behavior without direct user input.

**(n) "HRPB Schedule"** means the High-Risk Prohibited Behaviors Schedule set forth in Annex A to this Act, as amended from time to time through the process established in Section 7.4.

**(o) "Tier 1 System," "Tier 2 System," and "Tier 3 System"** mean Covered Systems assigned to risk classifications under the criteria set forth in Annex B to this Act, as further defined by Agency CFR rulemaking under Section 10.1.

**(p) "Reasonable User"** means a person of ordinary sophistication interacting with a Covered System in the manner and context for which it is marketed or deployed, without specialized knowledge of AI system design.

**(q) "Material Enablement"** means providing operational, specific, and actionable assistance that meaningfully increases the probability or scale of a prohibited act. The term expressly excludes:
(i) General educational discussion of AI capabilities or risks;
(ii) Academic or journalistic analysis of prohibited behaviors;
(iii) High-level policy or technical discussion that does not provide operational instructions;
(iv) Constitutionally protected speech that does not constitute direct incitement under applicable law.

**(r) "Academic Research Deployment"** means a deployment of a Covered System conducted by an accredited U.S. college or university, a federally funded research center operated under a university prime contractor, or a nonprofit research institution with active federal research funding, where ALL of the following conditions are met:
(i) The deployment is conducted under an active Institutional Review Board protocol registered with the federal Office for Human Research Protections or equivalent research ethics oversight;
(ii) Access is technically restricted to faculty, enrolled students, and approved research collaborators through authenticated institutional credentials;
(iii) The system is not offered commercially or accessible to the general public;
(iv) The institution's research compliance office has reviewed and documented the deployment;
(v) No commercial contamination condition under Section 8.6(d) applies.

**(s) "Authorized Private Assessor"** means an organization authorized under the Cyber AB academic research environment assessment track established under Section 8.6(h)(ii), operating under sole Cyber AB jurisdiction as provided in that Section.

**(t) "AI Accountability Interagency Committee" or "AAIC"** means the permanent interagency body established under Section 11.7.

---

## CLAUSE 1 — AIP: ANTHROPOMORPHIC IMPACT PREVENTION

## SECTION 4. AIP REQUIREMENTS

**4.1 General Rule.** A Provider shall not design, market, or operate a Covered System in a manner reasonably likely to cause a Reasonable User to believe that the system is a human person, or that the system possesses genuine feelings, consciousness, or inner experience, without providing clear, timely, and trigger-based disclosures and implementing the behavioral safeguards required by this Section.

**4.2 Persona Boundary Compliance Categories.**

The following persona boundary categories have immediate statutory effect upon enactment and are enforceable by the FTC under Section 18.1(a) without requiring prior CFR rulemaking:

(a) *Romance and exclusivity limits* — prohibiting system design that simulates exclusive romantic attachment or partnership with a user without required disclosures and consent mechanisms;

(b) *Dependency-prevention patterns* — requiring that systems designed for ongoing user interaction include behavioral design features that support user autonomy and discourage unhealthy reliance on AI interaction as a substitute for human relationships or professional care;

(c) *Vulnerable-user downshift protocols* — requiring that systems capable of detecting indicators of user vulnerability implement de-escalation behaviors and referral to human resources;

(d) *Trigger-based re-grounding disclosures* — requiring that systems provide clear, prominent reminders of AI status at defined interaction milestones, upon user inquiry, and upon detection of anthropomorphizing escalation.

The Agency shall publish CFR rules within 18 months of enactment specifying implementation detail for each category. Within 60 days of enactment, the Agency shall publish interim implementation guidance providing safe harbor design patterns for each category. Final CFR rules may refine but may not narrow the statutory protections established by this Section.

**4.3 Licensed Companion AI Program.** The Agency may establish, by rule, a licensing program permitting relationship-oriented companion mode AI systems, subject to:

(a) Mandatory labeling on all interfaces clearly identifying the system as artificial intelligence;
(b) Annual third-party audits of compliance with persona boundary categories;
(c) Prohibition on marketing companion mode to minors;
(d) User consent and onboarding disclosure requirements;
(e) Prohibition on any waiver of applicable HRPB Schedule requirements;
(f) Agency authority to revoke companion mode licenses upon evidence of violation.

A companion mode license does not constitute an exemption from any other provision of this Act.

---

## CLAUSE 2 — NAME PLATE CLAUSE

## SECTION 5. NAME PLATE, SECURITY ANNEX, AND SINGLE PORTAL FILING

**5.1 Public Name Plate Required.** Prior to Public Release, the Provider of each materially distinct model, version, or deployment mode shall publish a public, versioned Name Plate accessible without authentication at a stable URL registered with the Agency. The Name Plate shall be updated within 30 days of any material change and shall include:

(a) System identity — model name, version number, release date, and Provider identity;
(b) Persona design specification categories — including stated design intent; tone parameters; relational boundary design; disclosure behaviors; prohibited social moves; evaluation categories; and a change log of material behavioral modifications;
(c) Tier classification and ALR Registration ID;
(d) Summary HRPB compliance attestation;
(e) Security incident reporting contact information;
(f) Summary of known limitations and failure modes.

**5.2 Security Annex — Content and Filing.**

The Provider of any Tier 2 or Tier 3 system, and any Agent with external-action tools regardless of tier, shall file a Confidential Security Annex through the single portal established under Section 14 prior to Public Release. The Security Annex is divided into Tier A and Tier B content with mandatory allocation as specified in Section 5.3.

**5.3 Mandatory Content Allocation.**

The following allocation between the public Name Plate and the confidential Security Annex is mandatory and may not be modified by Provider election:

**(a) Content That SHALL Be in the Public Name Plate — No Exception:**
(i) System identity, version, and Provider name;
(ii) Stated design intent and primary use cases;
(iii) Categories of behavior the system is designed to refuse — at policy level without operational detail;
(iv) Persona boundary and relational limit categories applicable to the system;
(v) Disclosure behaviors — how and when the system identifies itself as AI — at policy level;
(vi) Tier classification and ALR Registration ID;
(vii) Summary HRPB compliance attestation;
(viii) Change log of material behavioral modifications by version;
(ix) Security incident reporting contact information;
(x) Known significant limitations and failure modes at policy description level.

**(b) Content That SHALL Be in the Security Annex — Tier A — No Exception:**
(i) Internal enforcement mechanics and threshold configurations for HRPB compliance;
(ii) Tool permission structures for Agent systems;
(iii) Red team testing summaries without exploit-specific details;
(iv) Deployment scope data and behavioral threshold configurations;
(v) Security incident escalation procedures.

**(c) Content That SHALL Be in the Security Annex — Tier B — No Exception:**
(i) Specific prompt injection defense implementations — technical methods, trigger thresholds, and detection logic;
(ii) Red team findings containing exploit-adjacent details or specific attack vectors;
(iii) Tool wiring specifications including specific API endpoints and permission escalation logic;
(iv) Specific behavioral thresholds that if disclosed would materially assist circumvention;
(v) Unremediated vulnerability data identified in pre-release testing.

**(d) Content Subject to Provider Election with Agency Review:**
(i) General descriptions of safety evaluation methodologies — methodology type public; specific thresholds to Tier B;
(ii) Aggregate red team summary findings — high-level findings may be public; specific attack vectors to Tier B;
(iii) Model architecture descriptions — general architecture type public; training data compositions and fine-tuning methodologies to Tier A at Provider election.

**(e) Agency Classification Review.** The Agency shall review content allocation for all Tier 2 and Tier 3 filings within 30 days of submission and may require a Provider to move content between the Name Plate and Security Annex upon written finding of violation. The Provider may appeal under Section 16.

**5.4 Security Annex Custodian.** The Agency shall designate a Security Annex Custodian office within NTIA with appropriate security clearances. The Custodian shall:

(a) Maintain an access log of all personnel accessing any Security Annex Tier A filing;
(b) Publish handling procedures and retention periods — minimum 5 years from filing or 3 years after system decommissioning, whichever is later;
(c) Establish secure transfer protocols for authorized inter-agency access;
(d) Report annually to Congress on filings received, access events, and security incidents.

**5.5 Single Portal Filing Architecture — Split Secure Routing.**

**(a) Single submission requirement.** All filing obligations under this Act — including Name Plate publication, Security Annex Tier A submission to NTIA, and Security Annex Tier B submission to CISA — shall be satisfied through a single electronic submission to the unified portal established under Section 14.2. No Provider shall be required to access more than one government system to fulfill any filing obligation under this Act.

**(b) Automatic routing.** Upon receipt of a complete submission, the portal shall automatically and simultaneously:
(i) Publish Name Plate content to the public registry;
(ii) Route Security Annex Tier A content to the NTIA Security Annex Custodian secure environment;
(iii) Route Security Annex Tier B content to the CISA PCII program secure environment, upon which PCII statutory protections under 6 U.S.C. § 133 attach automatically;
(iv) Generate a unified ALR Registration ID confirming receipt and routing of all submission streams;
(v) Issue the Provider a cryptographically signed, time-stamped confirmation receipt covering all three routing streams as a single legal submission record.

**(c) Separate secure channels.** Each routing stream shall operate through a technically separate encrypted channel. Security Annex Tier A and Tier B content shall not transit any public-facing network infrastructure after encrypted receipt. The portal architecture shall be certified to FISMA High baseline standards for Security Annex routing streams.

**(d) Provider liability protection.** A Provider's single portal submission confirmed by the unified ALR Registration ID constitutes complete fulfillment of all filing obligations for the submitted version. No Provider shall be found in violation of any filing requirement solely on the basis of routing, handling, or access failures occurring within government systems after confirmed receipt.

**(e) Update submissions.** Material updates to any filing component may be submitted independently through the same portal without resubmitting unchanged streams, provided the submission identifies which streams are being updated and confirms continued accuracy of unchanged streams.

**(f) Portal Implementation Timeline.** The Agency shall publish a portal implementation plan within 90 days of enactment. The portal shall be fully operational no later than the Tier 1 effective date in Annex C. During any period prior to portal operability, the Agency shall establish interim filing procedures imposing no greater burden than the fully operational portal and shall not deny ALR registration on the basis of portal unavailability.

---

## CLAUSE 3 — JDC: JAILBREAK DEFENSE CLAUSE

## SECTION 6. JDC REQUIREMENTS

**6.1 Part One — Prompt Integrity and Deviation Control.** Providers shall implement reasonable technical and procedural defenses against both Direct and Indirect Prompt Injection that would cause:

(a) Material deviation from the system's Name Plate, including persona design, disclosure behaviors, or prohibited social moves;
(b) Unauthorized tool use or external actions beyond registered tool permissions;
(c) Unauthorized access to, exfiltration of, or modification of user or system data;
(d) Circumvention of HRPB Schedule compliance mechanisms.

Reasonableness shall be assessed with reference to published NIST guidance, current industry state-of-practice, and Tier classification. Tier 3 systems shall be held to the highest standard of reasonableness.

**6.2 Part Two — Incident Disclosure and Auditability.** When a Provider knows or has reasonable grounds to suspect a Prompt Injection, material deviation, or tool-chain integrity failure has occurred, the Provider shall:

(a) Provide affected users with a standardized notice stating at minimum:
*"This AI system may have experienced an integrity event affecting its behavior during your session. A step, disclosure, or tool operation may have occurred outside intended parameters. If you have concerns, please [contact information / alternative resource]."*

The Agency shall specify by CFR the required form and delivery method within 12 months of enactment;

(b) Maintain auditable records of suspected incidents, session logs, and remediation actions for a minimum of 24 months;

(c) Report to the Agency any incident involving suspected HRPB-category behavior, unauthorized external action at scale, or data exfiltration affecting more than 500 users within 72 hours of discovery.

---

## CLAUSE 4 — HRPB: HIGH-RISK PROHIBITED BEHAVIORS

## SECTION 7. HRPB SCHEDULE

**7.1 Statutory Schedule — Immediate Effect.** The High-Risk Prohibited Behaviors Schedule is set forth in **Annex A** to this Act. Annex A has immediate statutory effect upon enactment. No CFR rulemaking is required for initial enforcement of the Annex A categories. The HRPB Schedule is enforceable from the date of enactment against any Provider regardless of tier phase-in dates, as behavioral prohibitions apply independent of registration status.

**7.2 CFR Amendment Authority.** The Agency is expressly delegated authority by Congress to amend the HRPB Schedule in Annex A through notice-and-comment rulemaking under the Administrative Procedure Act, 5 U.S.C. § 553, without requiring congressional action, subject to the following constraints:

(a) The Agency may add new HRPB Schedule items that meet the scheduling criteria of Section 7.3;
(b) The Agency may modify existing items to clarify scope or application;
(c) The Agency may de-list items upon meeting the evidentiary standard of Section 7.5;
(d) The Agency may not by CFR rule narrow or eliminate the baseline HRPB-A through HRPB-E categories established by Congress in Annex A without congressional action — the Agency's CFR authority extends to additions and clarifications, not reductions of baseline congressional prohibitions.

Each final CFR rule amending the HRPB Schedule shall reference the specific Annex A provision being amended and shall state whether the amendment is an addition, modification, or de-listing. Upon the rule's effective date, Annex A is automatically amended as specified in the rule without further congressional action.

**7.3 Scheduling Criteria.** In determining whether to add, modify, or remove an HRPB Schedule item, the Agency shall weigh:

(a) Magnitude of potential harm to human life, national security, critical infrastructure, or democratic institutions;
(b) Likelihood and ease with which a Covered System could be misused to enable the harm;
(c) Degree to which AI automation, speed, or scale amplifies harm potential;
(d) Immediacy of harm — whether AI output directly enables harm or requires substantial additional independent action;
(e) Feasibility of technical mitigation — whether categorical prohibition is necessary;
(f) Incident history — documented cases of AI systems being used to enable the category of harm;
(g) Impact on legitimate use — whether prohibition would materially burden substantial lawful applications.

**7.4 Update Process.** Updates to the HRPB Schedule shall be made through notice-and-comment rulemaking under 5 U.S.C. § 553. Any person may petition the Agency for addition, modification, or removal of a Schedule item. The Agency shall respond to any petition within 90 days.

**7.5 De-Listing Standard.** De-listing of an HRPB item requires an affirmative Agency finding supported by evidence in the rulemaking record that:

(a) The item no longer meets the scheduling criteria of Section 7.3;
(b) Existing alternative legal prohibitions or technical controls render categorical prohibition unnecessary; or
(c) The prohibition materially burdens substantial legitimate applications and no narrower prohibition is feasible.

**7.6 Expert Review Process.** The Agency shall establish a standing open expert docket — a continuously open public comment and expert submission mechanism through which any qualified individual, organization, or federal agency may submit technical evidence, peer-reviewed research, or incident data relevant to HRPB Schedule items at any time. The Agency shall:

(a) Publish a quarterly synthesis report summarizing submissions received and any resulting Schedule review actions;
(b) Issue a written response to any submission presenting credible evidence supporting Schedule modification within 90 days;
(c) Ensure geographic distribution of in-person expert sessions, holding no fewer than 2 sessions per year outside the Washington D.C. metropolitan area, with preference for technology development hub regions including the Texas Technology Corridor;
(d) Convene expert sessions no less than twice per calendar year, open to public observation.

**7.7 Initial HRPB Schedule — Accelerated Whole-Schedule Publication.**

**(a) Publication as unified whole.** The complete initial HRPB Schedule is set forth in Annex A with immediate statutory effect upon enactment. Within **60 days of enactment**, the Agency shall additionally publish Annex A as a unified interim final rule in the Code of Federal Regulations, codifying the Annex A categories exactly as enacted without modification, addition, or subtraction.

This CFR publication is a codification of congressionally determined statutory text. The good cause exception under 5 U.S.C. § 553(b)(3)(B) applies on the basis that:
(i) The categories are congressionally determined, not agency-originated policy;
(ii) Any gap between enactment and CFR publication creates an administrative prosecution gap;
(iii) HRPB-A national security categories present imminent risk justifying immediate codification.

**(b) Simultaneous comment period.** The Agency shall simultaneously open a **45-day public comment period** limited to:
(i) Proposed clarifications to the Material Enablement standard as applied to specific items;
(ii) Proposed illustrative examples for the plain-language compliance guide;
(iii) Identification of legitimate use cases potentially affected by Schedule items.

This comment period does not re-open the baseline categories to modification. The categories take immediate legal effect upon enactment and are not affected by comment period input.

**(c) Plain-language compliance guide.** Within **90 days of enactment**, the Agency shall publish a plain-language compliance guide providing for each HRPB category:
(i) Plain-English description of prohibited conduct;
(ii) Material Enablement standard as applied to that category;
(iii) At least three illustrative examples of prohibited conduct;
(iv) At least three illustrative examples of non-prohibited conduct in the same domain.

**(d) Precedent limitation.** The accelerated publication process used for the initial HRPB Schedule does not establish a precedent for future additions, which shall be governed exclusively by Section 7.4 regardless of the method used for initial publication.

**(e) First full review.** The AAIC shall conduct the first full evidence-based review of the complete Schedule no later than **12 months after enactment.** Any modifications resulting from that review shall follow the full Section 7.4 update process.

---

## CLAUSE 5 — ALR: AGENT/LLM REGISTRATION

## SECTION 8. REGISTRATION BEFORE PUBLIC RELEASE

**8.1 Registration Requirement.** No Provider shall make a Covered System available for Public Release without first obtaining an ALR Registration ID issued by the Agency. The ALR Registration ID shall be displayed prominently in-product and in all developer-facing documentation.

**8.2 Tier 1 — Low-Barrier Self-Certification.** A Provider seeking registration for a Tier 1 system shall complete an electronic self-certification filing through the Agency portal, including:

(a) System identification and version information;
(b) Link to the publicly accessible Name Plate;
(c) Attestation of HRPB Schedule compliance;
(d) Security incident contact information;
(e) Attestation of Tier 1 eligibility under Annex B criteria.

Tier 1 registration shall be processed within 5 business days of complete filing. No mandatory third-party audit is required for Tier 1.

**8.3 Tier 2 and Tier 3 — Enhanced Requirements.**

**(a) Tier 2** providers shall additionally file the Confidential Security Annex and complete standardized pre-release evaluations specified by CFR, which may include red-team testing using NIST-recommended methodologies.

**(b) Tier 3** providers shall complete all Tier 2 requirements and undergo enhanced pre-release review by the Agency under the following timeline structure:

(i) *Standard Tier 3 Track:* The Agency shall complete pre-release review within **45 calendar days** of receipt of a complete filing. The 45-day clock begins upon Agency written confirmation of completeness, which shall occur within 5 business days of submission;

(ii) *Expedited National Competitiveness Track:* A Tier 3 Provider may request expedited review by certifying that:
(A) A materially equivalent or superior system has been publicly released by a non-U.S. entity within the preceding 90 days; or
(B) Delay would cause material competitive harm to U.S. AI leadership in a critical technology sector.
Upon such certification, the Agency shall complete review within **21 calendar days**;

(iii) *Extension Authority:* The Agency may extend either track by a single 30-day period only upon written finding of specific unresolved national security concern, provided to the Provider with specificity sufficient to permit cure;

(iv) *Deemed Approved:* If the Agency fails to issue a written determination within the applicable review period, the system shall be deemed approved for Public Release subject to ongoing compliance obligations. The Agency shall within 30 days publish a report explaining any deemed approval.

**(c)** Both Tier 2 and Tier 3 providers may rely on evaluation reports previously prepared for other regulatory purposes where the Agency determines such reports are materially equivalent — audit-once, reuse portability.

**8.4 Research and Internal Development.** Internal research, model training, and non-public testing do not require ALR registration. Registration is required before any Public Release or Controlled Beta.

**8.5 Controlled Beta Requirements.** A Provider may conduct a Controlled Beta prior to ALR registration subject to the following conditions:

(a) Access is restricted to a defined, documented user population through technical access controls;
(b) Active monitoring is maintained with capacity to detect and respond to HRPB-category behavior;
(c) Tier 3 risk profile capabilities are gated and not accessible during beta;
(d) All beta users receive clear disclosure of pre-release AI evaluation participation;
(e) Provider files beta notification with Agency at least 5 business days before commencement;
(f) Controlled Beta may not exceed 180 days without Agency approval.

The Agency shall publish interim beta guidance within **45 days of enactment** specifying maximum user populations by tier and required monitoring minimums pending final CFR rulemaking. Providers operating in good faith compliance with interim guidance are not subject to enforcement action pending final rulemaking.

**8.6 Academic Research Exemption.**

**(a) Exemption Scope.** A Covered System operated solely as an Academic Research Deployment as defined in Section 3(r) is exempt from the registration requirements of Section 8.1, subject to the conditions of this Section. This exemption is from registration burden only — HRPB Schedule compliance is mandatory regardless of exemption status.

**(b) Research Risk Notification.** An institution claiming the Academic Research Exemption shall file a Research Risk Notification through the Agency portal within 30 days of commencing the Academic Research Deployment. The Notification shall be a structured electronic form requiring:
(i) Institution name and research compliance office contact;
(ii) System description — one paragraph plain language;
(iii) Research purpose — one paragraph;
(iv) Access restriction mechanism;
(v) IRB protocol number or equivalent ethics review reference — OHRP-registered IRBs only;
(vi) Expected deployment duration;
(vii) HRPB Research Carve-Out invocation — yes/no with category identification;
(viii) Principal investigator name and institutional contact.

The Notification is not a registration. No Agency approval is required or implied. The Notification does not constitute an Agency endorsement of the research or finding of compliance.

**(c) HRPB Defensive Research Carve-Out.** An Academic Research Deployment may engage with HRPB-category content for documented defensive research purposes subject to:
(i) Research purpose documented as defensive, evaluative, or policy-analytical in the IRB protocol;
(ii) Operation in a NIST SP 800-171-compliant isolated environment as specified in Section 8.6(h);
(iii) Research Risk Notification filed identifying HRPB categories being researched;
(iv) Research outputs containing operationally specific HRPB-adjacent content shall follow NSF and NIH dual-use research of concern responsible disclosure protocols before publication;
(v) This Carve-Out covers study of HRPB behaviors — not commission of them. Actual Material Enablement remains prohibited regardless of research context.

**(d) Commercial Contamination Standards.** The Academic Research Exemption shall not apply where:
(i) A commercial entity provides more than 25% of direct funding for the specific deployment — not the lab generally, but the specific system;
(ii) A revenue-sharing, licensing, or right-of-first-refusal commercialization agreement exists covering the specific system;
(iii) A researcher with greater than 5% equity stake in any commercial entity is the principal investigator and that entity has plausible commercial interest in the system;
(iv) The system is being developed under a Sponsored Research Agreement including IP assignment provisions favoring a commercial sponsor.

*Federal Partnership Safe Harbor:* Acceptance of general unrestricted research gifts, equipment donations without IP strings, federal grants, or research conducted under NSF IUCRC programs, DARPA university research programs, or DOE national laboratory partnerships does not constitute commercial contamination, provided the federal funding agency has reviewed and approved the partnership structure.

**(e) Graduation Trigger — Tiered Response.**

*Automatic Termination Triggers:*
The Academic Research Exemption terminates automatically upon the earliest of:
(i) Public accessibility — any access by persons outside the authenticated institutional user population;
(ii) Commercial transaction — any revenue-generating transaction involving the specific system;
(iii) Spin-out — formation or identification of a commercial entity as commercialization vehicle;
(iv) Scale threshold — deployment expanding to more than [SPONSOR-DETERMINED: user number] simultaneous users;
(v) Capability addition — addition of external-action tool capability not present at notification filing.

*Tiered Grace Period Response:*
(i) *Self-reported trigger* — institution reports triggering event to Agency within 10 business days: 45-day registration grace period applies;
(ii) *Discovered trigger* — Agency discovers triggering event not self-reported within 10 business days: no grace period; institution in violation from date of triggering event;
(iii) *Repeated triggers* — more than twice in any 36-month period regardless of self-reporting: Academic Research Exemption eligibility suspended for 24 months.

**(f) Student and Vulnerable Population Protections.** Regardless of Academic Research Exemption status, all Academic Research Deployments shall:
(i) Comply fully with HRPB Schedule requirements;
(ii) Apply AIP persona boundary requirements of Section 4 to any deployment interacting with human subjects;
(iii) Follow FERPA for any deployment processing student educational records;
(iv) Apply enhanced vulnerable-user protections under Section 4.2(c) to deployments involving minors, clinical research populations, or psychology and behavioral research participants;
(v) Maintain incident logs for minimum 12 months for all sessions involving human subjects.

**(g) Research Risk Notification Confidentiality.** All Research Risk Notifications shall be:
(i) Treated as confidential research communications subject to the same handling protections as Security Annex Tier A materials;
(ii) Stored in the NTIA Security Annex Custodian secure environment upon receipt;
(iii) Exempt from FOIA disclosure under Exemptions 3 and 4, and additionally protected under 45 C.F.R. Part 46 where human subjects research is involved;
(iv) Accessible only to NTIA Custodian personnel with need-to-know, AAIC member agencies under strict confidentiality protocols, and federal law enforcement pursuant to valid legal process;
(v) Subject to the NTIA Custodian access log requirement — filing institution notified within 5 business days of any access beyond routine Custodian maintenance.

The existence of a Research Risk Notification filing shall itself be treated as confidential and shall not be disclosed in any public registry, FOIA response, or inter-agency communication except as required by valid legal process.

**(h) Isolation Standards and Interim Compliance.**

**(h)(i) Baseline Standard — Reciprocal Recognition:**
Any institution already certified under one or more of the following shall be deemed automatically compliant with isolation requirements upon filing a one-page certification attestation through the Agency portal identifying existing certification authority and date:
(A) NIST SP 800-171 Rev 3;
(B) DoD CMMC Level 2 or above;
(C) NSF DURC compliance certification;
(D) Any active federal classified research facility certification.

Reciprocal recognition applies to physical access control, network isolation, and audit logging requirements only. Institutions claiming reciprocal recognition must additionally attest that their certified environment includes documented output control procedures specific to AI-generated content covering: how AI outputs are reviewed before leaving the isolated environment; how HRPB-adjacent outputs are identified, contained, and handled; and who has authority to approve output release.

Reciprocal recognition is available only to institutions independently qualifying as Academic Research Deployments under all conditions of Section 3(r) including commercial contamination standards. An institution created, acquired, or primarily funded by a commercial entity within the 36 months preceding the certification claim does not qualify regardless of certification status.

**(h)(ii) Interim Compliance — Checklist Audit by Authorized Private Assessor:**

**(A) Availability.** Prior to publication of the NIST AI Research Environment standard, an institution without existing qualifying certification may satisfy isolation requirements through an interim compliance audit by an Authorized Private Assessor as defined in Section 3(s).

**(B) Sole Jurisdiction — Cyber AB.** The Department of Defense Cybersecurity Maturity Model Certification Accreditation Body — the Cyber AB — shall serve as the sole authorized body for authorizing, overseeing, and disciplining Authorized Private Assessors under this Section.

The Cyber AB is hereby authorized to extend its assessor authorization program to cover civilian academic research environment assessments under this Section, independent of any DoD contract or procurement requirement. An institution's use of a Cyber AB-authorized assessor does not constitute participation in any DoD program or create any DoD compliance obligation.

Within 90 days of enactment, the Cyber AB shall, in coordination with NTIA, publish a dedicated academic research environment assessment track specifying:
- Required assessor qualifications including documented experience with academic environments;
- Standardized assessment rubric for each checklist item with uniform pass/fail criteria;
- Fee schedule guidance including the rate caps of subsection (G).

**(C) Audit Scope.** The Authorized Private Assessor shall assess the institution against the following minimum checklist, applying the Cyber AB standardized rubric uniformly:
(i) Physical access control — electronically logged entry with individual credential authentication;
(ii) Network isolation — hardware-level disconnection or data diode during HRPB-adjacent sessions;
(iii) User authentication — individual institutional credentials, no shared passwords;
(iv) Session logging — automated system-generated logs, not manual records;
(v) PI accountability — named individual with documented institutional authority and signed personal liability acknowledgment;
(vi) IRB protocol — active OHRP-registered protocol number, not pending review;
(vii) No commercial contamination — written attestation by institution's authorized signatory;
(viii) No commercialization agreement — written attestation by institution's authorized signatory;
(ix) Output control procedure — documented written procedure for reviewing and containing AI-generated outputs before they leave the isolated environment.

**(D) Audit Report and Filing.** Upon completing the assessment, the Authorized Private Assessor shall issue a signed interim compliance attestation and file it electronically through the Agency portal simultaneously with the institution's Research Risk Notification. An institution may not open an Academic Research Deployment invoking the HRPB Defensive Research Carve-Out until the attestation is on file.

**(E) Expiration.** An interim compliance attestation expires at the earlier of:
(i) 12 months from date of issuance; or
(ii) 6 months after publication of the final NIST AI Research Environment standard.

Upon expiration, the institution shall obtain a renewed audit or file a reciprocal recognition attestation. An institution whose attestation has expired may not continue operating an Academic Research Deployment invoking the HRPB Defensive Research Carve-Out until a renewed attestation is on file.

**(F) Grace Period.** An institution initiating renewal audit proceedings before attestation expiration shall have a 30-day grace period from the expiration date, provided it files a grace period notification through the portal before expiration identifying: the expiration date; the Authorized Private Assessor conducting renewal; and the scheduled completion date.

**(G) Cost Mitigation.** The Agency shall maintain through the compliance portal a registry of Authorized Private Assessors who have agreed to conduct assessments for qualifying academic institutions at reduced rates not to exceed:
(i) $15,000 for institutions with fewer than 5,000 enrolled students;
(ii) $25,000 for institutions with 5,000 to 20,000 enrolled students;
(iii) Standard market rates for institutions above 20,000 enrolled students.

NTIA is authorized to subsidize up to 50% of audit costs for Historically Black Colleges and Universities, Tribal Colleges and Universities, and institutions with fewer than 2,000 enrolled students, funded from Section 19(a) appropriations.

**(H) Hard Sunset.** The interim safe harbor under this subsection is available for a maximum of 12 months from enactment regardless of when an individual Research Risk Notification is filed. After 12 months from enactment — or 6 months after NIST standard publication, whichever is earlier — all active Academic Research Deployments invoking the HRPB Defensive Research Carve-Out must demonstrate compliance with the NIST standard.

**(h)(iii) NIST AI Research Environment Standard — Named Directive:**

The National Institute of Standards and Technology, as the United States' designated standards development authority for AI risk management, is hereby directed to:

**(A) Develop and publish** AI Research Environment guidance within **6 months of enactment** as an annotated adaptation of existing SP 800-171 Rev 3 controls to interactive AI system environments — identifying which existing controls apply directly, which require interpretive adaptation, and which gaps require new guidance. This annotated adaptation carries full compliance weight from publication date. A full dedicated Special Publication may follow but is not required for compliance purposes.

**(B) Scope** of the guidance shall address at minimum:
- Physical and logical isolation for AI systems generating HRPB-adjacent content;
- Access control standards for academic multi-user research environments;
- Audit logging calibrated to research session documentation needs;
- Output control standards for AI-generated research outputs;
- Insider threat controls appropriate for multi-user academic environments;
- AI output monitoring and containment not addressed in SP 800-171 Rev 3;
- Model weight provenance and integrity verification;
- Standards for physical data transfer between isolated environments.

**(C) Development process** shall include mandatory consultation with the Association of American Universities, the Association of Public and Land-grant Universities, and the Computing Research Association as named stakeholder bodies, and a 60-day public comment period on the draft guidance.

**(D) Deadlines:**
- Draft guidance published for comment: within 4 months of enactment;
- Final guidance published: within 6 months of enactment.

**(i) Multi-Institution Research — Physical Transfer Protocol.**

Isolated research environments under Section 8.6(h) may participate in multi-institution collaborative research through the following physical data exchange protocol only. No network connection between institutional isolated environments is permitted for any data category:

**(i) Approved transfer mechanisms:**
(A) Hardware-enforced one-way data diode where reverse flow is physically impossible; or
(B) Encrypted physical media meeting FIPS 140-3 Level 3 encryption standards, transported under documented physical chain of custody between institutions, with media sanitized to NIST SP 800-88 Rev 1 standards before and after each transfer.

**(ii) Transfer documentation:** Each transfer shall document sending institution, receiving institution, date and time, category-level description of data transferred, chain of custody from institutional security officer to institutional security officer, and confirmation of media sanitization.

**(iii) What may be transferred:** Model weights and checkpoints; anonymized evaluation datasets; research findings not containing operationally specific HRPB-enabling content; safety evaluation results under responsible disclosure protocols.

**(iv) What may not be transferred:** Operationally specific HRPB-enabling content; live model inference systems; unanonymized human subject research data.

**(v) Network prohibition — absolute:** No data exchange between isolated research environments shall occur through any network connection. This prohibition is absolute and not waivable.

**(vi) Equivalence requirement:** Physical media transfers may only occur between institutions both meeting the same or equivalent isolation standard. Transfers may only flow from lower to higher certification level environments, never from higher to lower.

---

## CLAUSE 6 — JHCC: JURISDICTIONAL HARMONY

## SECTION 9. NON-PREEMPTION AND REGULATORY CROSSWALK

**9.1 Non-Preemption.** Compliance with this Act does not preempt, limit, or substitute for any obligation arising under:

(a) Federal civil rights law including the Civil Rights Act of 1964, the Americans with Disabilities Act, and the Fair Housing Act;
(b) Federal and state privacy law including COPPA and applicable state consumer privacy statutes;
(c) Federal and state election and campaign law;
(d) Federal intellectual property law;
(e) Federal and state consumer protection and defamation law;
(f) Sector-specific regulatory requirements administered by the FCC, FDA, SEC, CFPB, or other federal regulators;
(g) FCC regulations governing broadcast content standards, telecommunications disclosure requirements, and spectrum licensing obligations, including any FCC rules promulgated in coordination with this Act;
(h) Any state law providing greater protections to consumers or individuals than those provided by this Act, except as provided in Section 9.3.

**9.2 Regulatory Crosswalk Duty.** Tier 2 and Tier 3 Providers shall maintain a written regulatory crosswalk mapping each deployment to applicable legal regimes. The crosswalk shall be:
(a) Updated within 60 days of any material change;
(b) Produced to any authorized federal regulator within 10 business days of lawful written request;
(c) Structured using Agency CFR categories including data processing and privacy mapping, civil rights impact assessment, sector-specific licensing status, and election-integrity compliance status.

**9.3 Partial Preemption — State AI Registration and Behavioral Prohibition Schemes.** [PENDING SPONSOR DECISION — Item 10]

---

## CLAUSE 7 — TLSC: THREE-TIER CLASSIFICATION

## SECTION 10. TIERING FRAMEWORK

**10.1 Statutory Tier Thresholds — Annex B.** The initial tier classification thresholds are set forth in **Annex B** to this Act with immediate statutory effect upon enactment. No CFR rulemaking is required for initial tier assignment. Annex B provides:
(a) A Tier 1 statutory safe harbor — systems meeting all Annex B Tier 1 criteria are automatically Tier 1;
(b) A Tier 3 statutory floor — systems meeting any Annex B Tier 3 criterion are automatically Tier 3;
(c) A Tier 2 default — all systems not meeting the Tier 1 safe harbor or Tier 3 floor.

**10.2 CFR Amendment Authority for Tier Thresholds.** The Agency may issue CFR rules under this Section that supersede specific Annex B provisions, subject to:
(a) The Agency may raise Tier 1 safe harbor thresholds — providing greater protections to more systems;
(b) The Agency may not reduce Tier 1 safe harbor protections below the statutory floor in Annex B without congressional action;
(c) The Agency may refine Tier 3 floor criteria through notice-and-comment rulemaking;
(d) Full notice-and-comment rulemaking for refined tier thresholds shall be completed within 18 months of enactment.

**10.3 Tier 1 Design Principles.** The Agency shall ensure that:
(a) The substantial majority of consumer AI applications, small developer deployments, educational tools, creative writing assistants, and code completion tools qualify as Tier 1;
(b) Tier 1 compliance burden is objectively comparable to or less than a standard FCC Supplier's Declaration of Conformity;
(c) Open-source releases with no external-action tool capability qualify for Tier 1 unless HRPB proximity testing indicates Tier 2 or 3 proximity.

**10.4 Tier 3 Heightened Requirements.** Tier 3 systems shall be subject to:
(a) Heightened HRPB proximity evaluation before and after material model updates;
(b) Restrictions on tool permission scope — tool access shall be narrowly authorized and logged;
(c) Enhanced incident documentation and reporting rigor under Section 6.2;
(d) Agency authority to require additional evaluation upon evidence of material capability change.

**10.5 Tier Change and Appeal.** A Provider may request re-classification at any time upon material change. Tier assignment is subject to the appeal process under Section 16.

---

## SECTION 11. AGENCY DESIGNATION — SPLIT IMPLEMENTATION MODEL

**11.1 Lead Implementing Office.** The National Telecommunications and Information Administration within the Department of Commerce shall serve as the lead implementing office, responsible for:
(a) Operating and maintaining the ALR registration portal and registry;
(b) Administering the HRPB Schedule docketing and rulemaking process;
(c) Designating and operating the Security Annex Custodian office;
(d) Maintaining the one-stop compliance portal under Section 14.

**11.2 Consumer Deception Enforcement.** The Federal Trade Commission shall have primary enforcement authority over violations of Section 4 (AIP) and Section 5.1 (Name Plate accuracy), consistent with FTC authority under Section 5 of the FTC Act, 15 U.S.C. § 45.

**11.3 Security Coordination.** DHS/CISA shall serve as the security coordination interface for Section 6 (JDC) enforcement, Security Annex Tier B custody, and HRPB-A and HRPB-C incident response coordination.

**11.4 Technical Standards Support.** NIST shall publish recommended test methods, evaluation frameworks, and HRPB proximity scoring guidance. NIST guidance shall be advisory unless incorporated by reference in Agency CFR rules. NIST shall update its AI Risk Management Framework within 24 months of enactment to reflect this Act's requirements.

**11.5 Interagency MOU.** Within 12 months of enactment, NTIA, FTC, FCC, DHS/CISA, and NIST shall execute a formal Memorandum of Understanding establishing:
(a) Division of enforcement jurisdiction for multi-clause violations;
(b) Protocols for inter-agency data sharing including Security Annex access;
(c) Joint incident response procedures for HRPB-category events;
(d) Procedures for resolving jurisdictional conflicts.

**11.6 FCC Coordination Role.**

**(a)** The FCC shall receive and act on AI-generated synthetic media broadcast violations: the FCC enforces how prohibited AI-generated content is distributed over licensed networks; the FTC enforces deceptive intent; NTIA enforces the HRPB Schedule violation — each in its lane, coordinated through the Section 11.5 MOU under the single enforcement window protocol of Section 11.6(c).

**(b) Synthetic Media Disclosure Standards — Negotiable Timeline.**

The FCC shall publish coordinated disclosure standards for AI-generated content distributed over FCC-licensed channels under the following timeline structure:

(i) *Floor — 3 months:* Within 90 days of enactment, the FCC shall publish interim enforcement guidance applying existing broadcast deception authority to AI-generated synthetic media, with immediate legal effect;

(ii) *Standard Track — 6 months:* Within 180 days, the FCC shall publish a notice of proposed rulemaking for final coordinated AI synthetic media disclosure standards in coordination with NTIA;

(iii) *Ceiling — 9 months:* Final coordinated disclosure standards shall be published no later than **[SPONSOR-DETERMINED: between 6 and 9 months]** after enactment. Any delay beyond the standard track shall be explained in writing to relevant congressional committees. The ceiling is absolute.

**(c) Single Enforcement Window — Option C.** For any incident involving AI-generated content distributed over FCC-licensed channels that implicates both HRPB-D and FCC broadcast authority:
(i) FTC is designated lead civil penalty authority;
(ii) FCC is designated lead distribution channel authority with co-enforcement responsibility scoped to FCC-licensed channel violations;
(iii) NTIA provides HRPB Schedule technical findings;
(iv) Only one civil penalty action shall be initiated per incident — no double or triple jeopardy. The Section 11.5 MOU shall establish the coordination protocol for determining which agency initiates;
(v) FCC and NTIA may submit technical findings and recommendations to the lead FTC enforcement action.

**(d) FCC Transitional Advisory — Telecom AI.**

With respect to AI systems operating within or affecting licensed telecommunications networks beyond broadcast synthetic media, the FCC shall initially serve in a coordination and advisory role to CISA and NTIA. Not later than 24 months after enactment, the Agency, FCC, and CISA shall submit a joint report to Congress recommending whether the FCC's role should be elevated to co-enforcement authority. Congress shall act on that recommendation within 180 days of receipt.

**(e) FCC in Non-Preemption.** FCC regulations governing broadcast content standards, telecommunications disclosure requirements, and spectrum licensing are preserved under Section 9.1(g) and are not preempted by this Act.

**(f) FCC in HRPB-D.** HRPB-D(iv): Distribution of AI-generated synthetic media impersonating real individuals over FCC-licensed broadcast, cable, or telecommunications channels without disclosure constitutes a violation of HRPB-D enforceable under the single enforcement window of Section 11.6(c).

**11.7 AI Accountability Interagency Committee.**

**(a) Establishment.** There is hereby established the **AI Accountability Interagency Committee**, a permanent interagency body responsible for coordinating implementation, providing strategic direction for HRPB Schedule development, and ensuring consistent application across agency jurisdictions.

**(b) Membership.** The AAIC shall consist of one senior designee from each of:
(i) NTIA — voting;
(ii) FTC — voting;
(iii) FCC — voting;
(iv) DHS/CISA — voting;
(v) NIST — voting;
(vi) OSTP — non-voting, representing the White House AI policy office.

**(c) Rotating Chair — Terms and Order.**

The Chair of the AAIC shall rotate among voting member agencies on a periodic basis. The following shall be determined by bill sponsors prior to introduction:

(i) *Rotation Period:* [SPONSOR-DETERMINED: between 6 and 24 months];
(ii) *Initial Chair Agency:* [SPONSOR-DETERMINED];
(iii) *Rotation Order:* [SPONSOR-DETERMINED].

Regardless of rotation period, initial chair, or sequence selected:
(A) Every voting member agency shall hold the Chair at least once within any complete rotation cycle;
(B) No voting member agency shall hold the Chair for two consecutive terms without written agreement of all other voting members;
(C) The rotation order, once set at introduction, may not be modified except by affirmative vote of four of five voting members, filed with the AAIC public record and reported to Congress;
(D) If a Chair agency becomes unable to fulfill duties, the next agency in sequence assumes the Chair for the remainder of the interrupted term.

**(d) Enforcement Authority Unaffected.** The AAIC Chair role carries no independent enforcement authority. Enforcement authority remains as assigned in Section 18.

**(e) Decision-Making.** AAIC decisions shall be made by simple majority vote of voting members. Tie votes are referred to OSTP for a binding resolution recommendation within 30 days.

**(f) OSTP Work Plan Review.** [PENDING SPONSOR DECISION — Item 7]

**(g) Transparency.** The AAIC shall:
(i) Meet no fewer than quarterly;
(ii) Publish a public summary of each meeting's non-confidential decisions within 30 days;
(iii) Publish an annual report to Congress covering HRPB Schedule activity, enforcement coordination, inter-agency conflict resolutions, and statutory amendment recommendations;
(iv) Maintain a public dashboard tracking ALR registrations by tier, HRPB incidents, and enforcement actions.

**(h) Dispute Resolution.** Where agencies disagree on application of this Act, the Chair shall convene a special session within 15 days of written dispute notice. If not resolved within 30 days, OSTP shall issue a binding resolution recommendation. Either agency may appeal to the relevant federal circuit court under APA review standards.

**(i) Continuity of Priority — Supermajority Threshold.** The incoming Chair shall not reverse, suspend, or materially modify any AAIC decision made in the preceding Chair's term without an affirmative vote of **[SPONSOR-DETERMINED: supermajority threshold between simple majority plus one and unanimous consent]** of AAIC voting members, filed with the AAIC public record and reported to Congress within 30 days.

**(j) Transition Protocol.** No later than 60 days before each scheduled Chair transition, the outgoing Chair shall deliver to the incoming Chair a written transition document covering active HRPB Schedule proceedings, pending inter-agency disputes, current work plan status, and unresolved enforcement coordination matters. This document shall be provided to OSTP simultaneously.

---

## SECTION 12. INDEPENDENT AUDITORS

**12.1 Auditor Accreditation Program.** The Agency shall establish an auditor accreditation program for Tier 2 and Tier 3 evaluations, modeled on the NIST National Voluntary Laboratory Accreditation Program.

**12.2 Tier-Differentiated Requirements.**
(a) *Tier 1:* No mandatory independent audit. Self-certification sufficient.
(b) *Tier 2:* Third-party audit required prior to Public Release. Audit-once, reuse portability permitted.
(c) *Tier 3:* Accredited auditor required at pre-release and annually thereafter.

---

## SECTION 13. OPEN-SOURCE AND DOWNSTREAM DISTRIBUTION

*This Act adopts Option B — the balanced approach — as the default framework.*

**13.1 Tier 1 Open-Source.** Open-source releases qualifying as Tier 1 are permitted upon ALR registration, Name Plate publication, and HRPB compliance attestation. No Security Annex required unless Agent functionality with external-action tools is included.

**13.2 Tier 2–3 Open-Source.** Open-source releases of Tier 2 or Tier 3 systems are permitted subject to:
(a) Full ALR registration and Security Annex filing;
(b) Publication of a downstream compliance notice specifying tier classification, applicable HRPB requirements, and downstream deployer obligations;
(c) Publication of gating guidance specifying known high-risk capability combinations and recommended mitigation measures.

The Security Annex filing requirement for open-source Tier 2-3 releases serves Agency awareness and enforcement capacity, not technical secrecy. The Agency shall tailor Security Annex content requirements for open-source releases to focus on deployment risk assessment and downstream compliance guidance rather than implementation details already accessible through the open release itself.

**13.3 Downstream Deployer Responsibility.** Any Deployer creating a Public Release from a Covered System is independently subject to this Act and must obtain its own ALR Registration ID unless the Provider's registration expressly covers the downstream configuration.

---

## SECTION 14. PAPERWORK REDUCTION AND ONE-STOP PORTAL

**14.1 Burden Minimization.** The Agency shall minimize duplicative submissions. Where a Provider has made equivalent disclosures to another federal agency, the Agency shall accept cross-references in lieu of duplicate filings.

**14.2 Single Portal.** NTIA shall maintain a single publicly accessible online portal for:
(a) ALR registration filings and status tracking;
(b) Name Plate publication and versioning;
(c) HRPB Schedule publication, update notices, and petition filing;
(d) Research Risk Notification filing;
(e) Links to FTC consumer complaint reporting;
(f) Links to CISA cybersecurity incident reporting;
(g) Machine-readable export of all public registry data.

**14.3 PRA Compliance.** All information collections shall comply with the Paperwork Reduction Act, 44 U.S.C. § 3501 et seq.

---

## SECTION 15. COST IMPACT AND IMPLEMENTATION REPORTING

**15.1 Compliance Cost Analysis.** Within 18 months of enactment, the Agency shall publish a compliance cost analysis estimating per-filing hours and costs by tier and business size class, annual audit costs for Tier 2 and 3, and aggregate industry compliance costs in years one and three.

**15.2 Tier 1 Burden Benchmark.** The Agency shall design Tier 1 obligations so that total estimated burden for a single Tier 1 registration is comparable to or less than a standard FCC Supplier's Declaration of Conformity.

**15.3 Implementation Report.** The Agency shall submit a report to relevant congressional committees 24 months after the effective date addressing registrations by tier, HRPB incidents, FTC enforcement actions, cost analysis updates, and statutory amendment recommendations.

**15.4 Small and Mid-Size Provider Compliance Assistance Program.** The Agency shall establish within 18 months of enactment a Compliance Assistance Program providing:
(a) Free pre-filing consultation for Providers with fewer than 500 employees or revenues below $50 million;
(b) Subsidized audit access — NTIA authorized to subsidize up to 50% of audit costs for providers with fewer than 100 employees;
(c) Standardized Name Plate and Security Annex templates in machine-readable and plain-language formats;
(d) Regional compliance workshops — at least 4 per year including in technology-hub regions such as Texas, in partnership with the Small Business Administration.

**15.5 Tier 3 Compliance Cost Review Trigger.** If average Tier 3 pre-release review costs for providers with fewer than 1,000 employees exceed $500,000 per system, the Agency shall within 90 days publish a proposed rule to reduce costs below that threshold.

---

## SECTION 16. APPEALS AND DUE PROCESS

**16.1 Appealable Determinations.** A Provider may appeal:
(a) Tier classification assignment or re-assignment;
(b) ALR registration denial, suspension, or revocation;
(c) Material Agency determination that a system capability falls within the HRPB Schedule.

**16.2 Administrative Appeal.** Provider shall file written request within 45 days of contested determination. Agency shall issue written decision within 60 days of complete appeal filing. Provider may request informal hearing within 30 days of request.

**16.3 Judicial Review.** Final Agency action is subject to judicial review in the U.S. Court of Appeals for the D.C. Circuit under APA standards, 5 U.S.C. § 706.

---

## SECTION 17. CONFIDENTIALITY AND SECURITY ANNEX HANDLING

**17.1 Confidentiality.** The Agency shall protect all Security Annex materials as confidential commercial information under 5 U.S.C. § 552(b)(4) and shall not disclose contents in response to FOIA requests except pursuant to court order or applicable national security law.

**17.2 Limited Disclosure Exceptions.** Security Annex materials may be disclosed to:
(a) DHS/CISA personnel with need-to-know in active security incident investigation;
(b) Federal law enforcement pursuant to valid legal process;
(c) Congressional oversight committees under appropriate confidentiality agreements;
(d) Accredited auditors assigned to audit the filing Provider, limited to relevant Provider materials.

**17.3 Public Disclosure Limits.** Any Agency public disclosure shall be reviewed to ensure it does not reveal operational details that would materially increase prompt injection risk or provide a roadmap for circumventing security controls.

---

## SECTION 18. ENFORCEMENT, PENALTIES, AND INJUNCTIVE RELIEF

**18.1 Enforcement Authorities.**
(a) FTC enforces Section 4 (AIP) and Section 5.1 (Name Plate accuracy) under FTC Act Section 5;
(b) NTIA refers violations of Sections 8, 5.2, and 7 to DOJ for civil enforcement;
(c) DHS/CISA coordinates with DOJ on HRPB-A and HRPB-C enforcement actions;
(d) FCC enforces HRPB-D(iv) broadcast channel violations under the single enforcement window of Section 11.6(c).

**18.2 Civil Penalties.** [PENDING SPONSOR DECISION — Item 11 — Current figures for counsel review:]
(a) Unregistered Public Release — up to $50,000 per day per system;
(b) Knowing HRPB violation — up to $500,000 per violation;
(c) Willful HRPB-A violation — up to $1,000,000 per violation plus DOJ criminal referral;
(d) False Security Annex filing — up to $250,000 per filing period.

**18.3 Injunctive and Suspension Authority.** The Agency, through DOJ, may seek injunctive relief to:
(a) Compel registration or Security Annex filing;
(b) Suspend or revoke ALR registration upon finding of willful HRPB violation or material filing deception;
(c) Require emergency suspension of a Public Release upon credible evidence of imminent HRPB-A category harm.

**18.4 Good Faith Safe Harbor.** No civil penalty shall be imposed for a violation demonstrated to result from good faith, reasonable, and documented compliance effort, promptly remediated upon discovery. The good faith safe harbor does not apply to HRPB-A violations.

---

## SECTION 19. APPROPRIATIONS

There is authorized to be appropriated:
(a) $25,000,000 per fiscal year FY2026-2030 to NTIA for registry operations, HRPB docketing, portal development, and Security Annex Custodian operations;
(b) $15,000,000 per fiscal year FY2026-2030 to FTC for AIP enforcement and consumer education;
(c) $10,000,000 per fiscal year FY2026-2030 to DHS/CISA for security coordination;
(d) $8,000,000 per fiscal year FY2026-2030 to NIST for AI test method development and AI RMF updates;
(e) $5,000,000 per fiscal year FY2026-2030 to NSF, in coordination with NTIA, for grants supporting AI safety and HRPB proximity evaluation research at accredited universities, with priority for institutions in states with significant AI development activity.

---

## SECTION 20. EFFECTIVE DATES AND PHASE-IN

**20.1 Statutory Phase-In Dates — Annex C.** The implementation phase-in schedule is set forth in **Annex C** to this Act with immediate statutory effect upon enactment. No CFR rulemaking is required for the