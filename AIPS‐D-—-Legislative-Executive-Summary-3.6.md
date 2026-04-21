# AIPS-D — Legislative Executive Summary
### Artificial Intelligence Product Safety and Disclosure Act
### Version 3.5 — For Senate Commerce Committee
### Draft for Staff Review

---

**Section 1 — Short Title**

This Act is cited as the Artificial Intelligence Product Safety and Disclosure Act or AIPS-D.

---

**Section 2 — Findings and Purposes**

Congress finds that AI systems are products in interstate commerce that may cause serious harm without adequate safety measures. Existing federal law does not address these risks comprehensively. A fragmented patchwork of conflicting state laws imposes duplicative burdens and undermines United States competitiveness. The bill establishes a single national product safety framework scaled to hazard level.

---

**Section 2(c-d) — Constitutional Authority and Product Classification**

The bill is enacted under the Commerce Clause. Every covered AI system is treated as a product. Every provider is treated as a manufacturer. Every deployer making a public release is treated as a distributor. The bill regulates operational behavior, not expression or viewpoint.

---

**Section 3 — Definitions and Construction**

The bill defines all operative terms functionally. Classification and compliance obligations cannot be evaded through naming, branding, architectural arrangement, or corporate fragmentation. A provider's hazard classification must account for instrumental capabilities reasonably foreseeable in deployment.

---

**Section 4 — Constitutional Firewall**

No agency may require a provider to alter outputs based on viewpoint, ideology, or political orientation. No agency may condition licensing on agreement to embed viewpoint-based modifications. The bill does not regulate speech, journalism, scholarship, art, or religion.

---

**Section 5 — Universal Manufacturing Safety Obligation**

Every provider across all tiers is prohibited from releasing a covered system presenting an unreasonable risk of serious harm. This obligation applies in accordance with the implementation schedule established in Annex C.

---

**Section 6 — Product Safety Label and Manufacturing Safety Specifications**

Every provider must publish a public versioned product safety label before any public release disclosing tier, identity, safety contacts, known limitations, and licensing identifier. Tier 2, Tier 3, and Tier 4 systems must file confidential manufacturing safety specifications. Synthetic media capable systems must disclose logging architecture and verification endpoint.

---

**Section 7 — Relational AI Design Requirements**

Providers may not release systems designed to cause users to believe the system is human or possesses genuine feelings, absent clear disclosures and required safety measures.

---

**Section 8 — Prompt Injection and Integrity Failures**

Providers must implement safety measures against prompt injection and integrity failures. Circumvention of generation event logging or content identification systems is a serious adverse product event. Serious adverse events must be reported within 72 hours of actual knowledge.

---

**Section 9 — Prohibited Operational Characteristics**

The Prohibited Operational Characteristics Schedule in Annex A has force of law in accordance with Annex C. The Agency may add or revise prohibited characteristics by rule. Baseline statutory hazard categories may not be weakened without an Act of Congress.

---

**Section 10 — Manufacturer Licensing**

Providers must obtain a manufacturer licensing identifier before public release. Tier 1 uses self-certification. Tier 2 requires filings and testing. Tier 3 requires enhanced pre-release review. Tier 4 requires the most stringent pre-release review, statutory timelines, audit portability, and enhanced Agency oversight. Internal research and academic research deployments are exempt from licensing but not from hazard restrictions.

---

**Section 11 — Pre-Market Safety Testing**

Tier 2, Tier 3, and Tier 4 providers must complete pre-market safety testing before public release covering scheduled hazards, prompt injection resistance, tool-use constraints, relational risks, anomaly detection, and shutdown capability. Synthetic media capable systems must verify logging, content identification, and verification API functionality.

---

**Section 12 — Adverse Event Reporting and Post-Market Surveillance**

Every provider must maintain procedures for detecting, documenting, preserving, reporting, and remediating adverse product events. Tier 2, Tier 3, and Tier 4 providers must maintain post-market surveillance programs proportionate to hazard classification, including runtime monitoring, anomaly detection, human intervention capability, traceability, vulnerability intake, and shutdown capability. For synthetic media capable systems, failure of the generation event logging system, content identification number embedding, or verification API constitutes a reportable adverse product event. Generation event log data must be included in adverse event reports where relevant and available.

---

**Section 12A — Generation Event Logging and Content Identification for Synthetic Media Systems**

Providers of AI systems capable of generating realistic synthetic media must implement a generation event log as a mandatory product safety feature. Deployment without a functioning log constitutes a product safety defect under section 5. The log documents each instance of synthetic media production or material alteration in accordance with the implementation schedule established in Annex C.

---

**Section 12A(b) — Synthetic Media Realism Threshold**

A covered system at any tier, including Tier 0 and Tier 1, meets the Synthetic Media Realism Threshold where it is capable of generating synthetic media as defined in Annex A. Capability is assessed based on demonstrated or reasonably foreseeable output quality, not marketing claims. A system capable of replicating a specific real person's likeness or voice at any quality level sufficient to deceive a familiar observer meets the threshold regardless of general output quality or hazard tier. NIST establishes technical benchmarks by media modality. Providers self-certify against those benchmarks subject to audit.

---

**Section 12A(c) — Generation Event and Material Alteration**

A generation event occurs each time a covered system receives an instruction and produces a new synthetic media output or materially alters an existing media artifact. Each generation event receives a unique identifier conforming to NIST standards. Material alteration includes adding, removing, or modifying a depicted person's likeness or voice, altering apparent setting or context, or generating new synthetic content within existing media. Format conversion, resolution scaling, color correction, cropping, compression, and simple non-AI filters do not constitute material alteration.

---

**Section 12A(d) — Required Log Fields**

Each generation event log entry must contain seven fields: parent generation event identifier, generation chain, cryptographic output fingerprint, perceptual output fingerprint, source media fingerprints for material alterations, pseudonymized account identifier, and access audit trail confirmation. Non-personal production metadata including provider identity, system identifier, timestamp, modality, event type, generation category, real person indicator, access channel, and safety screening result are encoded in the structured Content Identification Number and need not be duplicated in the log entry.

---

**Section 12A(e) — Content Identification Number**

Every synthetic media output must bear a non-removable structured Content Identification Number embedded in the output itself. The CIN encodes non-personal production metadata in a fixed-format sequence including provider identity, system identifier, hazard tier, timestamp, modality, event type, generation category, real person flag, safety screening result, access channel, and a check digit. The CIN contains no personal information, user identity, or prompt content. It functions as a manufacturer accountability record analogous to a pharmaceutical lot number or network device hardware address — identifying the producing system and circumstances of production without identifying the requesting user. Numbers must be embedded using modality-specific techniques resilient against compression, transcoding, cropping, re-recording, and platform re-upload. Deliberate removal, alteration, or spoofing of a Content Identification Number is prohibited. NIST may recognize existing open standards including the C2PA specification as an interim compliance pathway.

---

**Section 12A(f) — Log Integrity**

The generation event log must be maintained in a tamper-evident append-only architecture. Each entry must include a cryptographic hash of the preceding entry. Providers must generate cryptographic commitments of the complete log state at the following intervals: daily for Tier 3 systems, weekly for Tier 2 systems, and monthly for Tier 1 systems, subject to volume-tiered adjustments under subsection (p). Tier 4 commitment intervals are not addressed in the current bill text and require a bill-level addition. Logs must be maintained in not fewer than two geographically separated locations, encrypted at rest and in transit, and protected by role-based access controls.

---

**Section 12A(g) — Privacy Protections**

The generation event log may not contain verbatim user prompts or copies of outputs. Only cryptographic and perceptual fingerprints are retained. Account identifiers are pseudonymized through one-way cryptographic transformation. Log data may not be used for advertising, user profiling, behavioral analysis for commercial purposes, or political surveillance. Providers may implement additional privacy protections but may not render the log inaccessible to authorized parties.

---

**Section 12A(h) — Retention**

Standard generation events are retained for a minimum of five years. Flagged events and events involving a real person indicator are retained for a minimum of seven years. Events connected to a specific harm event are retained for the duration of the matter plus five years. Premature deletion in connection with a known or reasonably anticipated investigation may constitute obstruction under applicable law.

---

**Section 12A(i) — Access Levels**

Log access is governed by five levels. Level 1 permits provider internal access for safety and compliance purposes. Level 2 permits routine regulatory compliance audits of log structure and integrity. Level 3 permits targeted investigative access upon administrative subpoena, with 48-hour response for urgent matters and 15 business days for standard investigations. Level 4 permits law enforcement access to full log data including de-anonymization only upon a warrant issued by a court of competent jurisdiction, consistent with Carpenter v. United States. Level 5 permits civil litigation discovery upon court order following a prima facie showing of harm.

---

**Section 12A(j) — Verification API**

Each provider must maintain a verification API through which authorized parties may verify the provenance of synthetic media. The API accepts queries by content identification number, cryptographic hash, or perceptual hash. Regulatory and investigative queries return all log fields except de-anonymized account identifier. Law enforcement queries with appropriate judicial process return all fields including de-anonymized account identifier. Annual security assessment is required for Tier 2, Tier 3, and Tier 4 systems.

---

**Section 12A(k) — Logging Service Providers**

NIST shall establish a certification program for third-party logging service providers. Certified providers must supply tamper-evident log storage, cryptographic chaining, integrity commitment submission, verification API hosting, retention management, security infrastructure, and audit support. A provider may satisfy all logging obligations except content identification number embedding through a certified logging service provider. Use of a certified provider does not relieve the provider of ultimate compliance responsibility.

---

**Section 12A(l) — Annex A Evidentiary Linkage**

The generation event log serves as the primary evidentiary infrastructure for detection, attribution, investigation, and remediation of adverse events involving synthetic media under Annex A. Log data is admissible in enforcement proceedings. The tamper-evident architecture constitutes prima facie evidence of authenticity. Failure to maintain logs sufficient to support investigation constitutes an independent product safety failure and an aggravating factor under Annex A.

---

**Section 12A(m) — Penalties**

Civil penalties include up to $100,000 per day for failure to maintain a functioning generation event log, up to $75,000 per day for failure to maintain a functioning verification API, up to $50,000 per missed integrity commitment, and up to $25,000,000 per violation episode for failure to retain log data. Knowing false self-certification carries up to $10,000,000 per false certification. Criminal penalties include up to 10 years imprisonment for deliberate log tampering, up to 5 years for deliberate removal of a content identification number, and up to 5 years for unauthorized log access. Good-faith compliance efforts are treated as mitigating factors.

---

**Section 12A(n) — NIST Delegation and Technical Standards**

NIST must develop and maintain technical standards for twelve categories including log schema, content identification number embedding, perceptual hashing, cryptographic chaining, verification API specifications, synthetic media realism threshold benchmarks, logging service provider certification, privacy-by-design standards, secure deletion, text-specific content identification research, open-source reference implementations, and a public root index mapping each certified provider and logging service provider registry endpoint enabling resolution of content identification number queries through a standardized public lookup protocol. Final standards are due within 365 days of the effective date. NIST may recognize equivalent standards from ISO, IEC, IEEE, and W3C. Commercial verification services building on this infrastructure are expressly permitted provided they conform to NIST open standards and do not impair free public access to the root index. $50,000,000 is authorized for NIST over five fiscal years.

---

**Section 12A(o) — Construction**

Generation event logging is a production documentation and product traceability requirement. It does not regulate, restrict, or censor the subject matter, viewpoint, or expressive content of synthetic media outputs. No generation event may be delayed, blocked, or conditioned on log entry completion or safety screening result. In the event of any tension between this section and the constitutional firewall in section 4, section 4 controls.

---

**Section 12A(p) — Scalability; Small Entity Provisions; Volume-Tiered Implementation**

NIST establishes four volume tiers. Micro-scale providers generating fewer than 100,000 generation events per month use simplified log integrity and annual self-certification. Small-scale providers at 100,000 to 10,000,000 per month use full field logging with quarterly integrity commitments and biennial third-party audit. Medium-scale providers at 10,000,000 to 1,000,000,000 per month comply with all requirements. Large-scale providers above 1,000,000,000 per month comply with all requirements plus enhanced verification API availability, daily integrity commitments, and annual independent security audit. The content identification number embedding requirement applies at every volume tier without exception.

---

**Section 13. Product Hazard Classification**

Section 13 gives Annex B classification thresholds force of law. Tier 0 systems within Annex B-1 De Minimis parameters are exempt from Tier 1 through Tier 3 obligations and the Tier 2 default rule. Tier 1 is a lower-hazard safe harbor. Tier 2 is the default. Tier 3 carries heightened obligations. Tier 4 is subject to all Tier 3 obligations plus additional Agency-imposed requirements based on operational characteristics. The Agency may refine thresholds by rule, but Tier 4 authority is not limited by Tier 1 or Tier 3 statutory protections. Tier assignments are appealable under Section 20.

**Section 14. Product Safety Regulatory Authority**

Section 14 assigns implementation responsibilities across federal agencies. NTIA leads registry operations, hazard scheduling, manufacturing safety specification intake, and portal management. The FTC enforces relational design and public label accuracy. CISA coordinates cybersecurity hazards and adverse events. NIST provides technical standards support. The FCC coordinates on matters within its jurisdiction. The AI Accountability Interagency Committee is established to support coordinated administration.

For Section 12A purposes: NTIA administers Generation Event Log integrity commitment intake and maintains the Logging Service Provider registry. The FTC enforces Generation Event Logging and CIN requirements as product safety features. NIST develops Section 12A(n) technical standards and administers Logging Service Provider certification under Section 12A(k). CISA establishes Verification API security standards in consultation with NIST. The Interagency Committee coordinates cross-agency Generation Event Log access and prevents duplicative or conflicting access requests.

**Section 15. Independent Product Safety Inspection**

Section 15 directs the Agency to establish an accreditation program for independent product safety inspectors. Tier 1 systems require no mandatory pre-release inspection. Tier 2 systems undergo pre-release inspection. Tier 3 systems undergo pre-release and periodic inspection with audit-once portability applied to the maximum extent practicable. For Covered Systems meeting the Synthetic Media Realism Threshold, inspection must include examination of Generation Event Log infrastructure, CIN embedding quality, Verification API functionality, and compliance with Section 12A retention and access control requirements.

**Section 16. Open-Source and Downstream Distribution**

Section 16 sets distribution requirements by tier. Tier 1 open-source releases proceed upon manufacturer licensing, safety label publication, and hazard conformity attestation. Tier 2 and Tier 3 releases must complete applicable filing requirements and publish downstream conformity notices. A Deployer making a Public Release must obtain its own manufacturer licensing identifier unless covered by the Provider's licensing scope. Providers of open-source or open-weight systems meeting the Synthetic Media Realism Threshold must include Generation Event Logging as a standard component. Downstream Deployers are responsible for activating and maintaining Generation Event Logging under Section 12A. Removing or disabling Generation Event Logging constitutes a material modification, and the modifying party is treated as a Provider for Section 12A purposes.

**Section 17. Paperwork Reduction; One-Stop Portal; Regulatory Crosswalk**

Section 17 directs the Agency to minimize duplicative submissions and accept materially equivalent filings made to other federal regulators. NTIA maintains a one-stop portal for licensing filings, public labels, hazard schedule publication, research notifications, and reporting links. Tier 2 and Tier 3 Providers must maintain a regulatory crosswalk for applicable legal regimes. The portal must support submission of Generation Event Log integrity commitments, Logging Service Provider certification applications, Verification API endpoint registration, and Synthetic Media Realism Threshold self-certification filings.

**Section 18. Confidentiality and Handling of Manufacturing Safety Specifications**

Section 18 designates manufacturing safety specifications as confidential commercial information exempt from public disclosure except as otherwise required by law. Limited disclosure to authorized agencies, inspectors, and law enforcement is permitted on a need-to-know basis. Public disclosure must avoid operational details that would materially increase circumvention risk. Generation Event Log data and Verification API query logs under Section 12A(j)(7) are subject to the same protections. Disclosure outside the access levels in Section 12A(i) triggers penalties under this section and Section 12A(m).

**Section 19. Research Safe Harbors; Good-Faith Security Research; Whistleblower Protections**

Section 19 shields good-faith academic research, independent product safety testing, security research, and synthetic media/provenance research from civil or administrative liability under the Act, subject to Agency-established responsible-disclosure conditions. Researchers operating within certified environments that conform to federal standards — including the NIST Cybersecurity Framework, NIST SP 800 series, CISA performance goals, and applicable export control regulations — are deemed to satisfy those conditions automatically, with certification overseen by the Agency in consultation with NIST and CISA.

Section 19 also establishes a structured coordination framework between AIPS-D and the Federal AI Regulatory Sandbox Program (S. 1750, 119th Congress). During an active SANDBOX waiver, compliance with the written agreement satisfies corresponding AIPS-D obligations; a public crosswalk identifies where the two frameworks overlap; and incident reporting is harmonized through a unified filing pathway. 

Critically, AIPS-D serves as the primary regulated exit ramp from the SANDBOX Program — upon waiver expiration, termination, or revocation, Providers and Deployers transition into the Annex C phase-in schedule based on Tier classification, with credit for substantially equivalent SANDBOX compliance. Providers and related entities may not retaliate against individuals who report suspected violations, hazards, or adverse product events to appropriate authorities.

**Section 20. Product Recall and Corrective Action Authority; Product Liability Framework and Defenses; Appeals**

Section 20 authorizes the Agency to order corrective action or product recall where a Covered System presents a substantial risk of serious harm. Systematic Generation Event Logging failure, pervasive CIN embedding failures, or Verification API unavailability may constitute grounds for corrective action. Violation of a product safety standard may be considered evidence of defect under otherwise applicable law. Good-faith conformity efforts, prompt reporting, timely corrective action, and reasonable reliance on accredited inspection may serve as defenses or mitigating factors, except in cases of knowing falsification, willful concealment, or reckless disregard. Final agency determinations are subject to administrative appeal and judicial review.

**Section 21. Jurisdictional Harmony; Preemption; Sectoral Coordination**

Section 21(a) provides that compliance with the Act does not relieve any person of obligations under other federal law. The Agency must avoid duplicating regulation of Covered Systems subject to substantially equivalent requirements under another federal statute and may recognize equivalent compliance.

Section 21(b) preempts state laws imposing conflicting or additional requirements on Providers or Deployers in six categories: registration and licensing; product safety labeling and disclosure; adverse event reporting, surveillance, or corrective action; compelled modification of Covered System outputs based on viewpoint, ideology, political orientation, or religious character; product classifications conflicting with the Act's tier structure; and synthetic media provenance, generation logging, watermarking, or content identification requirements inconsistent with Section 12A.
 
Section 21(c) preserves generally applicable state contract, tort, consumer protection, privacy, civil rights, and criminal law not specifically directed at AI products; state liability laws for physical injury, death, economic harm, or property damage; and state laws expressly saved by another federal statute. products; state liability laws for physical injury, death, economic harm, or property damage; and state laws expressly saved by another federal statute.

Section 21(d) provides that the Act does not displace stricter sector-specific federal safety requirements and directs the Agency to coordinate with sector-specific regulators.

**Section 22. Enforcement; Penalties; Injunctive Relief**

Section 22 authorizes enforcement by appropriate federal agencies and the Attorney General. Civil penalties apply to unlicensed Public Release, hazard schedule violations, material falsity in required filings, failure to report serious adverse product events, and violation of recall or corrective action orders. The Attorney General may seek injunctive relief, including emergency suspension of Public Release, upon credible evidence of imminent serious harm. Generation Event Logging and CIN penalties under Section 12A(m) are in addition to penalties authorized here.

**Section 23. Cost Impact, Implementation Reporting, Compliance Assistance, and International Cooperation**

Section 23 directs the Agency to conduct a product conformity cost analysis, report to Congress on implementation, provide compliance assistance for small and midsize entities, and develop an international cooperation framework covering information-sharing, hazard coordination, testing methodologies, traceability, cross-border corrective action, and United States competitiveness. The cost analysis must assess Generation Event Logging compliance costs by Provider size, deployment tier, and volume tier under Section 12A(p), including cost reductions from certified Logging Service Providers and NIST open-source reference implementations. The international framework must address synthetic media provenance standards, Generation Event Log interoperability, CIN compatibility, and mutual recognition of equivalent logging requirements.

**Section 24. Appropriations**

Section 24 authorizes appropriation of such sums as may be necessary to carry out the Act, without specifying a fixed dollar amount.

**Section 25. Effective Dates; Phase-In; Annexes**

Section 25 provides that the Act takes effect on the date of enactment except as otherwise provided in the Act or Annex C. The Annex C phase-in schedule has force of law and governs timing and transitional application of all major implementation obligations. Annexes A, B, and C are incorporated into the Act and construed consistently with its product safety terminology. Nothing in this section delays obligations the Act expressly makes immediately applicable, including scheduled product hazards, serious adverse product events, emergency corrective action, recall, and injunctive relief.