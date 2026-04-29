

# WORKING NOTES — Part 3 (§§19–25) for Full-Bill Alignment Analysis

---

## I. SECTION 19 — RESEARCH SAFE HARBORS; GOOD-FAITH SECURITY RESEARCH; WHISTLEBLOWER PROTECTIONS

### §19(a) — General Research Safe Harbor
- **Protected activity**: Good-faith academic research, independent product safety testing, and security research reasonably designed to identify a product hazard, defect, or safety failure in a Covered System.
- **Scope of protection**: Shall not **alone** give rise to civil or administrative liability under this Act.
- **Condition**: Subject to responsible-disclosure conditions established by Agency rule under §19(e).
- *(Note: "shall not alone" — this means the research activity by itself isn't a basis for liability, but other conduct during research could still create liability. Narrow but meaningful safe harbor.)*

### §19(b) — Synthetic Media and Generation Event Research
- **Extends safe harbor** to good-faith research on:
  - Synthetic media detection
  - Watermark robustness
  - CIN resilience
  - Provenance tracking
  - Generation Event Log integrity
  - Verification API security
- **Same terms and responsible-disclosure conditions** as §19(a).
- *(Alignment note: This is critical because §12A(e)(9) prohibits CIN removal/alteration/spoofing, and §12A(m)(2)(B) imposes criminal penalties for it. Without this safe harbor, security researchers testing watermark robustness could face 5 years imprisonment. Check that the safe harbor language is broad enough to cover the actual research activities — does "resilience" testing necessarily involve removal/alteration attempts? Likely yes, and this should protect that, but the interplay with the criminal provisions in §12A(m) needs careful review.)*

### §19(c) — Certified Research Environment Safe Harbor
- A person conducting §19(a)/(b) research within a **certified research environment** that maintains active conformity with applicable standards is:
  - **Deemed to satisfy** responsible-disclosure conditions.
  - **Presumptively compliant** with security and access control requirements.
- **Applicable standards include**:
  - NIST Cybersecurity Framework
  - NIST SP 800 series
  - CISA cybersecurity performance goals
  - Export Administration Regulations (Commerce Dept)
  - ITAR (State Dept)
  - Additional frameworks designated by Agency rule (in consultation with NIST + CISA)
- Agency establishes criteria and process for certification by rule.
- Certified status subject to periodic review.
- **Savings clause**: Does NOT limit Agency authority to investigate or take corrective action upon credible evidence of material noncompliance.

*(Alignment notes:*
- *The inclusion of EAR and ITAR is notable — signals awareness that frontier AI research may involve export-controlled technology.*
- *"Presumptively compliant" is a rebuttable presumption — useful defense but not absolute.*
- *Need to check: does "security and access control requirements of this Act" include §12A(i) access levels? If so, a certified research environment might have a streamlined path to access log data for research — but §12A(i) doesn't seem to have a research access level. This could be a gap.)*

### §19(d) — Coordination With Federal AI Regulatory Sandbox Program

This is a **complex interoperability section** linking this Act (referred to here as "AIPS-D") with a separate Sandbox Program under the SANDBOX Act.

#### §19(d)(1) — General Relationship
- **AIPS-D = primary regulated deployment vector** for systems exiting the Sandbox.
- During active Sandbox waiver/modification: compliance with Sandbox written agreement = **deemed compliance** with corresponding AIPS-D obligations **to the extent expressly identified in and covered by the written agreement.**
- **No additional burden** beyond Sandbox agreement during waiver period.

#### §19(d)(2) — Scope of Deemed Compliance
- Deemed compliance applies **ONLY** to obligations expressly addressed in the Sandbox agreement.
- Unaddressed AIPS-D obligations remain in effect.
- Agency must publish a **public crosswalk** (in consultation with OSTP Director) identifying:
  - Which AIPS-D obligations can be satisfied by Sandbox compliance
  - Which remain independently applicable
- Crosswalk updated within 90 days of any material amendment to either framework.

#### §19(d)(3) — Incident Reporting Harmonization
- Dual-framework participants file a **unified report** satisfying both Sandbox (§702(e)(2), §702(k)(6)) and AIPS-D serious adverse event reporting requirements.
- Agency establishes **unified reporting form and portal pathway** within 1 year of enactment.
- Timely unified report = compliance with both frameworks.

#### §19(d)(4) — Certified Research Environment and Sandbox Interaction
- Certified research environment status under §19(c) may be presented as **evidence of risk mitigation** in Sandbox application.
- Does NOT independently = grounds for Sandbox approval.
- Costs of certified research environment status ≠ additional AIPS-D burdens on Sandbox participants.

#### §19(d)(5) — Sandbox Exit and AIPS-D On-Ramp
**This is the most operationally significant sub-section:**

- **(A) Transition Trigger**: Expiration, voluntary termination, or revocation of Sandbox waiver/modification.
- **(B) Timeline**: Provider/Deployer enters **Annex C phase-in schedule** at the point corresponding to their Tier classification. No separate/additional transition period. Deemed compliance continues for previously-covered obligations until the corresponding Annex C deadline.
- **(C) Tier Classification at Exit**: File within **30 days** of transition trigger. Agency issues **preliminary determination within 60 days**. Preliminary determination governs during transition.
- **(D) Agency Adjustment**: May **extend** default transition by rule or order. May NOT **shorten below 90 days** absent finding of imminent serious harm.
- **(E) Credit for Sandbox Compliance**: Full Sandbox compliance throughout waiver period = **credit toward** AIPS-D licensing, inspection, and conformity attestation to extent Agency determines substantial equivalence via crosswalk.
- **(F) Tier 3 & 4 Systems**: Notify Agency of transition trigger within **15 days**; file compliance transition plan within **45 days**; Agency assigns **compliance liaison**.

#### §19(d)(6) — Sandbox Program Sunset
- Upon Sandbox termination (§702(q)): all active waiver holders receive automatic transition trigger on termination date.
- Agency publishes transition guidance **≥180 days** before scheduled termination.
- Transition period runs from termination date.

#### §19(d)(7) — No Expansion of Sandbox Scope
- Nothing in this section expands Sandbox waiver/modification scope or authorizes OSTP Director to waive AIPS-D obligations beyond the written agreement.

*(Alignment notes:*
- *This section reveals the Act's self-designation as "AIPS-D" — need to check if this appears earlier in the bill.*
- *The Sandbox interoperability is well-structured but creates complexity. The crosswalk mechanism is critical — if it's incomplete or slow, participants face ambiguity.*
- *The 30-day filing + 60-day determination for Tier classification at exit is tight for complex systems. Combined with the 15-day notification for Tier 3/4, there's potential for operational stress.*
- *"Deemed compliance continues until corresponding Annex C deadline" — this creates a graceful off-ramp rather than a cliff edge. Good design.*
- *Need to verify: does Annex C's phase-in actually have Tier-specific entry points that allow this mapping?)*

### §19(e) — Responsible Disclosure Standards
- Agency establishes by rule within **1 year of enactment**.
- Defines timing, content, and recipients of required disclosures.
- Developed in consultation with NIST, CISA, OSTP Director.
- Consistency with Sandbox disclosure expectations required.
- Sandbox participants with substantially equivalent disclosure obligations = deemed compliant.

### §19(f) — Whistleblower Protections
- **No retaliation** against any individual for reporting suspected violations, hazards, defects, falsified filings, or adverse product events under this Act or the Sandbox Act.
- Applies **regardless** of whether the entity is currently in the Sandbox Program.
- *(Note: "Provider or related entity" — "related entity" is undefined here. Need to check if defined elsewhere. Intended to prevent circumvention through subsidiaries/contractors?)*

---

## II. SECTION 20 — PRODUCT RECALL AND CORRECTIVE ACTION; LIABILITY FRAMEWORK; APPEALS

### Corrective Action / Recall Authority
- Agency may order corrective action or product recall where a Covered System presents **substantial risk of serious harm.**
- **§12A-specific ground**: Systematic failure of Generation Event Logging (widespread log data loss, pervasive CIN embedding failures, Verification API unavailability) may constitute grounds for corrective action.

### Product Liability Framework
- Violation of a product safety standard under this Act = **evidence of defect or failure to exercise reasonable care** under otherwise applicable law.
- *(This is a significant provision — it creates a negligence per se or evidence-of-negligence bridge between this Act's regulatory standards and state tort law. Check interaction with §21 preemption provisions.)*

### Defenses and Mitigating Factors
- Good-faith conformity efforts
- Prompt reporting
- Timely corrective action
- Reasonable reliance on accredited inspection
- **Exceptions**: These defenses do NOT apply in cases of:
  - Knowing falsification
  - Willful concealment
  - Reckless disregard

### Appeals
- Tier classification, licensing, recall, and other **final agency determinations** subject to:
  - Administrative appeal
  - Judicial review

*(Alignment notes:*
- *§20's "violation = evidence of defect" creates a powerful interaction with §21(c)(2), which preserves state tort law for physical injury, death, economic harm, or property damage. Together these mean: AIPS-D violation + state tort claim = strong plaintiff case.*
- *The carve-out of knowing falsification/willful concealment/reckless disregard from defenses is consistent with §12A(m)'s criminal penalty provisions.*
- *"Reasonable reliance on accredited inspection" as a defense connects to §15's inspection framework. A Tier 2 provider who passed pre-release inspection has a meaningful defense if something goes wrong.)*

---

## III. SECTION 21 — JURISDICTIONAL HARMONY; PREEMPTION; SECTORAL COORDINATION

### §21(a) — Compliance with Other Federal Law
- Compliance with this Act does **NOT** relieve obligations under any other Federal law.
- Agency shall avoid duplicative regulation where substantially equivalent Federal requirements exist.
- May recognize equivalent compliance or coordinated review.

### §21(b) — Preemption of Conflicting State Law
**This is a broad preemption provision.** States may NOT:

1. Impose **registration, licensing, or permit** requirements in addition to, inconsistent with, or conflicting with this Act.
2. Establish **product safety labeling, disclosure, or marking** requirements in addition to, inconsistent with, or conflicting with this Act.
3. Require **adverse event reporting, post-market surveillance, pre-market review, testing, or corrective action** inconsistent with this Act's framework.
4. **Compel a Provider/Deployer to alter, distort, reweight, suppress, or modify substantive outputs** based on viewpoint, ideology, political orientation, or religious character — **regardless of how characterized** (product safety, consumer protection, content moderation, or otherwise).
5. Apply a **classification** conflicting with the Act's tiers/hazard schedule.
6. Impose **synthetic media provenance tracking, generation logging, content watermarking, or content identification** requirements in addition to, inconsistent with, or conflicting with §12A.

*(Critical alignment notes:*
- *§21(b)(4) is a constitutional-firewall-through-preemption provision. It prevents states from doing via AI regulation what §4 presumably prevents the federal government from doing. This is a major federalism statement.*
- *§21(b)(6) creates field preemption for synthetic media provenance — states cannot layer on their own watermarking/logging requirements. This protects against a patchwork but may be controversial with states that have already enacted such laws (e.g., California's deepfake laws).*
- *The "in addition to" language in (1), (2), and (6) is notably broad — it preempts not just conflicting state laws but also supplementary ones. This goes beyond conflict preemption toward field preemption in these specific areas.)*

### §21(c) — Preservation of State Law
Preemption does NOT apply to:
1. **Generally applicable state law** not specifically directed at AI products (contract, tort, consumer protection, privacy, civil rights, criminal law) — to extent not inconsistent with this Act.
2. **State liability laws** for physical injury, death, economic harm, or property damage — to extent not inconsistent.
3. State law **expressly saved from preemption by another Federal statute.**

*(Notes:*
- *"Not specifically directed at artificial intelligence products" — this language creates a distinction between AI-specific state laws (preempted) and generally applicable state laws (preserved). But many recent state laws are hybrid — e.g., California's SB 1047 was AI-specific. Need to check whether existing state AI safety laws survive.*
- *The "to the extent not inconsistent" qualifier in (1) and (2) creates a consistency requirement even for preserved laws. This gives federal courts significant interpretive power.*
- *Preservation of state tort law in (2) + §20's "violation = evidence of defect" = federal regulatory standards effectively become the floor for state tort claims.)*

### §21(d) — Sectoral Coordination
- This Act does NOT displace stricter/more specific sector-specific Federal safety requirements.
- Agency coordinates with sector-specific regulators to avoid duplication and promote coherent compliance.
- *(This means FDA, FAA, NHTSA, etc. requirements for AI in their domains remain intact and controlling if stricter.)*

---

## IV. SECTION 22 — ENFORCEMENT; PENALTIES; INJUNCTIVE RELIEF

### Enforcement Authority
- **Federal agencies** (appropriate ones per §14 division of labor) and **Attorney General.**

### Civil Penalties — Triggers
- Unlicensed Public Release
- Violation of scheduled product hazards
- Material falsity in required filings
- Failure to report serious adverse product events
- Violation of recall or corrective action orders

### Injunctive Relief
- AG may seek temporary, preliminary, or permanent injunctive relief.
- Includes **emergency suspension of Public Release.**
- Standard: **credible evidence of imminent serious harm.**

### §12A Integration
- §12A(m) civil and criminal penalties are **in addition to** penalties under this section.

*(Alignment notes:*
- *"Material falsity in required filings" connects to §12A(b)(5) (knowing false SMRT self-certification), §12A(p)(2) (knowing false volume tier reporting), and presumably other filing requirements throughout the Act.*
- *"Emergency suspension of Public Release" is a powerful remedy — effectively a product ban. The "credible evidence of imminent serious harm" standard is lower than the "substantial risk of serious harm" for recall under §20. Check if this disparity is intentional (likely yes — injunctive relief is temporary while recall is more permanent).*
- *The AG enforcement authority means DOJ involvement, not just agency administrative proceedings. This signals serious enforcement intent.)*

---

## V. SECTION 23 — COST IMPACT, IMPLEMENTATION REPORTING, COMPLIANCE ASSISTANCE, AND INTERNATIONAL COOPERATION

### Four Mandates
1. **Product conformity cost analysis** — including §12A costs by Provider size, deployment tier, and volume tier; assessment of cost reduction via certified LSPs and NIST open-source reference implementations.
2. **Report to Congress** on implementation.
3. **Compliance assistance** for small and midsize entities.
4. **International cooperation framework** for:
   - Information-sharing
   - Hazard coordination
   - Testing methodologies
   - Traceability approaches
   - Cross-border corrective action
   - US competitiveness
   - *(Subject to confidential information and national security protections)*

### §12A-Specific International Cooperation
- Synthetic media provenance standards
- Generation Event Log interoperability
- CIN compatibility
- Mutual recognition of equivalent logging requirements

*(Alignment notes:*
- *The cost analysis mandate is politically important — it creates a record of compliance burden that could be used to argue for or against the Act.*
- *International cooperation on CIN compatibility/mutual recognition is forward-looking. If other jurisdictions adopt different watermarking standards, interoperability becomes essential. The EU AI Act has its own transparency requirements for deepfakes — cross-reference needed.*
- *"Mutual recognition of equivalent logging requirements" could reduce burden for companies operating globally if, e.g., EU requirements are deemed equivalent.)*

---

## VI. SECTION 24 — APPROPRIATIONS

- **"Such sums as may be necessary"** — general authorization without specific amounts.
- *(Note: §12A(n)(7) separately authorizes $50M for NIST's §12A work over 5 years. §24 is the general catch-all.)*
- *(Alignment concern: "such sums as necessary" is a weak appropriations authorization — it doesn't guarantee funding. The $50M NIST specific authorization is stronger but may still be inadequate given the scope.)*

---

## VII. SECTION 25 — EFFECTIVE DATES; PHASE-IN; ANNEXES

### Effective Date
- **Date of enactment** — unless otherwise provided in the Act or Annex C.

### Annex C Phase-In
- Phase-in schedule has **force of law.**
- Governs timing, sequencing, and transitional application of:
  - Licensing
  - Labeling
  - Manufacturing safety specifications
  - Testing
  - Adverse event reporting
  - Post-market surveillance
  - Inspection
  - Portal implementation
  - Reclassification-related compliance adjustments
  - Other implementation obligations

### Annex Incorporation
- **Annex A, Annex B, and Annex C** are incorporated and given effect according to their terms.
- Construed consistently with the Act's product safety terminology and constructions.

### Immediate Obligations (No Phase-In Delay)
- Scheduled product hazards
- Serious adverse product events
- Emergency corrective action
- Recall
- Injunctive relief

*(Alignment notes:*
- *The immediate-obligation carve-out is significant — even during phase-in, if a system causes serious harm, the full enforcement apparatus is available.*
- *"Annex A, Annex B, and Annex C are incorporated" — but only three Annexes are mentioned. The bill references Annex B-1 (§13, Tier 0 De Minimis parameters) as separate from Annex B. Is Annex B-1 a sub-annex of Annex B or a separate document? Need to clarify.*
- *Need to see Annex C to verify that it actually has Tier-specific entry points for Sandbox exit (as §19(d)(5)(B) requires).)*

---

## VIII. CUMULATIVE CROSS-REFERENCE MAP (Parts 1–3)

### References to Sections NOT YET Seen (from Parts 1–3)
| Reference | Context Where Referenced | Status |
|-----------|------------------------|--------|
| **§§1–3** | Presumably: short title, findings/purpose, definitions | Not yet seen (Part 1) |
| **§4** | Constitutional firewall; anti-compelled-distortion (§4(c)); §12A(o)(5) makes §4 supreme | Not yet seen (Part 1) |
| **§5** | Product safety defect definition; §12A(a)(2) references | Not yet seen (Part 1) |
| **§§6–11** | Presumably: licensing, labeling, manufacturing safety specs, hazard scheduling, other core framework | Not yet seen (Part 1 or 2) |
| **Annex A** | Scheduled product hazards; synthetic media definition (§A.22); mandatory reporting (§A.10.6(b)); provenance tracking (§A.11(l)); aggravating factors (§A.12); industrial-scale prohibited content (§A.12(l)); POCS-A, POCS-F, POCS-G categories | Not yet seen |
| **Annex B** | Product hazard classification thresholds; classification-relevant characteristics | Not yet seen |
| **Annex B-1** | Tier 0 De Minimis parameters | Not yet seen |
| **Annex C** | Phase-in schedule; grace/cure periods; §C.18.4 small entity assistance; NIST standards timeline | Not yet seen |
| **Sandbox Act** | §702(c)(1)(D)(iii), §702(e), §702(e)(2), §702(k)(6), §702(q) | External legislation |

### The Act's Self-Designation
- §19(d)(1) refers to the Act as **"AIPS-D"** — likely an acronym revealed in §1 (short title). Need to confirm.

---

## IX. STRUCTURAL ARCHITECTURE EMERGING FROM PARTS 1–3

### Regulatory Layers Identified
1. **Product Hazard Classification** (§13 — Tiers 0–4, Annex B)
2. **Volume-Tiered Implementation** (§12A(p) — Micro/Small/Medium/Large)
3. **Access Levels** (§12A(i) — Levels 1–6)
4. **Synthetic Media Realism Threshold** (§12A(b) — binary yes/no)

These four classification systems interact and sometimes create complexity. A single Provider could be: Tier 2 (hazard) + Small-scale (volume) + SMRT-qualifying + subject to all 6 Access Levels.

### Enforcement Architecture
| Actor | Role | Tools |
|-------|------|-------|
| NTIA | Lead admin; portal; registry | Administrative |
| FTC | Enforce labeling, relational design, §12A logging/CIN | Civil penalties |
| DHS/CISA | Cybersecurity hazards | Consultation + guidance |
| NIST | Technical standards | Standards-setting |
| FCC | Jurisdiction-specific coordination | TBD |
| AG/DOJ | Enforcement + injunctive relief | Civil penalties + criminal prosecution + injunctions |
| Interagency Committee | Coordination | Procedural |
| State AGs | Presumably under preserved state law | State tort/consumer protection |

### Constitutional Architecture
| Provision | Protection |
|-----------|-----------|
| §4 (not yet seen) | Constitutional firewall (supreme per §12A(o)(5)) |
| §4(c) (not yet seen) | Anti-compelled-distortion |
| §12A(o) | Product safety framing; no content review; no pre-clearance; no implied endorsement; 1A/4A compliance |
| §21(b)(4) | Preemption of state viewpoint-compulsion laws |
| §12A(i)(1)(D) | Warrant requirement for de-anonymization |
| §12A(i)(2) | Exclusionary rule for improperly accessed data |

### Phase-In / Transition Architecture
| Mechanism | Source |
|-----------|--------|
| Annex C phase-in schedule | §25 (force of law) |
| Grace/cure periods | Annex C (referenced in §12A(m)(5)) |
| Sandbox exit on-ramp | §19(d)(5) |
| Sandbox sunset transition | §19(d)(6) |
| Volume tier upgrade transition | §12A(p)(3) (180 days) |

---

## X. ADDITIONAL ALIGNMENT FLAGS FROM PART 3

11. **(Continued from Part 2 numbering)** **Research Safe Harbor vs. §12A Criminal Penalties**: §19(b) protects research on CIN resilience. §12A(m)(2)(B) criminalizes deliberate CIN removal/alteration/spoofing (5 years + $500K). The safe harbor says "shall not alone give rise to civil or administrative liability." It does NOT explicitly mention **criminal** liability. This could be a critical gap — a security researcher testing watermark robustness might be protected from civil liability but still exposed to criminal prosecution. *(Potential drafting issue — need to verify if §19(a) is intended to cover criminal liability too.)*

12. **Preemption Scope for Existing State Laws**: §21(b)(6) preempts state synthetic media provenance/watermarking/logging requirements "in addition to" federal requirements. States like California, Texas, and others have enacted deepfake-specific laws. Many include their own provenance or labeling requirements. These would likely be preempted. *(Political and legal flashpoint.)*

13. **"Credible Evidence of Imminent Serious Harm" vs. "Substantial Risk of Serious Harm"**: §22 allows emergency injunctive relief (including Public Release suspension) on "credible evidence of imminent serious harm." §20 allows recall on "substantial risk of serious harm." The injunction standard appears lower (credible evidence vs. substantial risk) and more urgent (imminent). This seems intentional but creates two different thresholds for related remedies.

14. **International Mutual Recognition**: §23 contemplates mutual recognition of equivalent logging requirements. But §12A's CIN system is extremely specific (structured format, NIST standards, specific fields). How would mutual recognition work in practice? Would a CIN from an EU-compliant system be queryable through the US Verification API?

15. **Sandbox Exit Tier Classification Timing**: Under §19(d)(5)(C), a Provider has 30 days to file Tier classification and the Agency has 60 days to issue preliminary determination. That's potentially 90 days of ambiguity about which Tier's obligations apply. The provision says "preliminary determination shall govern" — but what governs during the 90-day gap before preliminary determination?

16. **"AIPS-D" Naming**: The Act refers to itself as AIPS-D in §19(d)(1). This suggests the full name includes these initials. Possibly "Artificial Intelligence Product Safety — Deployment" or similar. Need Part 1 to confirm.

17. **Whistleblower Protection Scope**: §19(f) protects against retaliation by "Provider or related entity." It protects reporting to "appropriate authorities." It doesn't explicitly create a private right of action for whistleblower retaliation. Need to check if other provisions (or generally applicable whistleblower law) fill this gap.

18. **Annex A as Fourth Annex**: §25 incorporates Annex A, B, and C. The user mentions "4 Annexes to come." The fourth might be Annex B-1 (Tier 0 De Minimis), which is referenced separately from Annex B in §13. Or there might be an Annex D not yet referenced.

19. **Phase-In vs. Immediate Obligations Tension**: §25 says serious adverse product events are immediately applicable (no phase-in). But §12A logging infrastructure can't realistically be built overnight. If a serious adverse event involving synthetic media occurs before logging infrastructure is in place, the Act seems to require both immediate reporting AND log data that doesn't yet exist. The "to the extent such data is relevant and available" qualifier in §12 may resolve this, but it's worth flagging.

20. **Duplication in §12A(n)**: As noted in Part 2, the "value-added verification services" provision appears twice — once as §12A(n)(6) and once as a standalone paragraph after §12A(n)(7). This is a clear drafting redundancy that should be cleaned up.

---

These notes, combined with the Part 2 notes, should provide comprehensive coverage for analyzing alignment across the full bill and all four Annexes once they are provided.