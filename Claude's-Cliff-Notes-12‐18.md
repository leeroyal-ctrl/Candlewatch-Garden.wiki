# WORKING NOTES — Middle Sections (§§12–18) for Full-Bill Alignment Analysis

Below are structured notes designed to capture every architecturally significant element in these sections so we can later check for internal consistency, cross-reference integrity, constitutional alignment, and policy coherence across the entire bill.

---

## I. SECTION 12 — ADVERSE EVENT REPORTING & POST-MARKET SURVEILLANCE

### Core Obligations
- **All Providers** must maintain tamper-evident procedures for detecting, documenting, preserving, reporting, and remediating adverse product events.
- **Tier 2 & Tier 3 only** must maintain post-market surveillance programs proportionate to hazard classification (runtime monitoring, anomaly detection, human intervention, traceability, vulnerability intake, shutdown capability).
- **Tier 1** is conspicuously lighter — no mandatory post-market surveillance program mentioned. *(Check: does this align with §13's "lower-hazard safe harbor" for Tier 1?)*

### Synthetic Media–Specific Provisions
- For systems meeting the **Synthetic Media Realism Threshold (SMRT)**, the following are **adverse product events** reportable under §12:
  - Failure of Generation Event Logging system
  - Loss of log data
  - Corruption of log integrity
  - Failure of Content Identification Number (CIN) embedding
  - Failure of Verification API
- Post-market surveillance for SMRT systems must include monitoring of log integrity and CIN persistence across distribution channels.

### Cross-Reference Hooks
- Generation Event Log under **§12A** serves as the traceability tool for adverse event investigation.
- Providers must include Generation Event Log data in adverse event reports "to the extent such data is relevant and available."
- *(Cross-check needed: §5 — "product safety defect" is referenced but not in this excerpt. Need to verify the definition aligns.)*

---

## II. SECTION 12A — GENERATION EVENT LOGGING & CONTENT IDENTIFICATION FOR SYNTHETIC MEDIA SYSTEMS

This is the **longest and most technically dense section** in the excerpt. It establishes an entire parallel regulatory infrastructure for synthetic media. Notes are broken into sub-sections.

### §12A(a) — Logging Obligation & Product Safety Feature Designation
- **Generation Event Log = required product safety feature** for any Covered System meeting SMRT.
- Deploying a SMRT system **without** a functioning log = **product safety defect under §5.**
- Log must document **each Generation Event** where the system produces new synthetic media or **materially alters** existing media to the point it meets the Annex A, §A.22 definition.
- *(Alignment note: The act treats the log the way product safety law treats, e.g., a safety interlock — not as content regulation. This framing is reiterated in §12A(o). Important for First Amendment analysis.)*

### §12A(b) — Synthetic Media Realism Threshold (SMRT)
- A Covered System meets SMRT if it is **capable of generating synthetic media** (as defined in Annex A, §A.22). *(Need that definition for full analysis.)*
- **Capability assessment**: based on demonstrated or reasonably foreseeable output quality under **normal operating conditions**, NOT solely marketing claims or artificially constrained demos.
- **Special rule for real-person likeness/voice**: a system capable of replicating a specific real person at **any quality level sufficient to deceive a reasonable person familiar with that individual** meets SMRT **regardless of general output quality.** *(Very low bar — could pull in many systems.)*
- **NIST** establishes and updates technical benchmarks, testing methodologies, and scoring thresholds by media modality.
- **Self-certification** by Providers against NIST benchmarks, subject to audit and Agency review.
- **Knowing false self-certification = material falsity under §22.**
- SMRT is a **classification-relevant characteristic under Annex B** (affects tier assignment).

### §12A(c) — Generation Event; Material Alteration
- **Generation Event** = fundamental unit of production. Occurs when:
  1. System **receives an instruction** (prompt, API call, user action, automated trigger, agentic directive); AND
  2. **Produces new synthetic media output** OR **materially alters** existing media to meet synthetic media definition.
- Each event gets a **unique Generation Event Identifier** per NIST standards.
- **Material Alteration** includes:
  - Adding/removing/significantly modifying a depicted person's likeness or voice
  - Altering apparent setting, timing, context, circumstances
  - Generating new synthetic content within or appended to existing media
  - Otherwise modifying media in a way that could affect how a reasonable person interprets it as a depiction of reality
- **Exclusions from material alteration**: format conversion, resolution scaling (without AI-generated detail), global aesthetic adjustments (color correction, brightness, contrast), cropping (if meaning unchanged), compression/decompression, simple non-AI visual/audio filters.
- **Continuous/real-time generation**: one session = one event, subject to NIST max session duration, after which a new event auto-records.
- **Multi-modal outputs**: single invocation = one Generation Event with modality-specific fingerprints and independently embedded CINs per modality.
- **Chain documentation**: if a Generation Event materially alters media from a prior event, log entry must reference **parent Generation Event Identifier**. If parent ID unknown, record **perceptual fingerprint** of input media for later chain reconstruction.
- **NIST** sets specific thresholds, methods, and procedures for material alteration, session duration, batch recording, chain docs — by modality and use context.

### §12A(d) — Required Log Fields
**Minimum required fields per log entry:**
1. Parent Generation Event Identifier (or null for original, or perceptual fingerprint if parent unknown)
2. Generation chain (ordered list of ancestor IDs)
3. Cryptographic output fingerprint (SHA-256 or successor)
4. Perceptual output fingerprint (NIST-approved, by modality)
5. Source media fingerprints for material alterations (cryptographic + perceptual hashes of input)
6. Pseudonymized account identifier (per §12A(g)(3))
7. Access audit trail confirmation

**Non-personal production metadata** (provider ID, system ID, timestamp, modality, event type, generation category, real person indicator, access channel, safety screening result) is **encoded in the CIN**, not duplicated in the log.

*(Alignment note: There is a subtle inconsistency in field cross-references — subsection (d)(1) lists items (A)–(G), but subsection (g)(3) references "subsection (d)(1)(M)" for the account identifier. The actual letter is (F). Flag this for the alignment analysis as a drafting error.)*

### §12A(e) — Content Identification Number (CIN)
- **Every synthetic media output** of a SMRT system must bear a **non-removable CIN embedded in the output itself.**
- **CIN = structured identifier** encoding non-personal production metadata in a fixed-format sequence:
  - (A) Provider code
  - (B) System code (model, version, deployment instance)
  - (C) Tier code (hazard classification at time of generation)
  - (D) Timestamp (millisecond UTC)
  - (E) Modality code
  - (F) Event type code (original, material alteration, extension, composite, streaming)
  - (G) Generation category code (human likeness, human voice, real-world scene, event, document, other)
  - (H) Real person flag
  - (I) Safety screening code (passed, flagged, blocked, overridden)
  - (J) Access channel code (consumer app, API, enterprise, internal)
  - (K) Check digit
- **CIN shall NOT encode**: personal information, user identity, account identifier, or prompt content.
- **Analogy given**: pharmaceutical lot number or network device hardware address.
- CIN must **contain or reference the Generation Event Identifier**, enabling retrieval via Verification API.
- **Resilience requirement**: CIN must survive compression, transcoding, format conversion, cropping, screenshots, re-recording, platform re-upload.
- **Image/video**: steganographic watermarking, multiple redundant embedding at different scales/locations.
- **Audio**: spectral or temporal watermarking, imperceptible to humans, resilient against compression/conversion/re-recording.
- **Text**: CIN embedded "to the extent technically feasible" — but Generation Event Logging applies **fully regardless.** NIST shall run a research program for text-specific CIN and publish updated standards.
- **NIST** develops robustness standards by modality with minimum survival rates.
- **Prohibited**: deliberate removal, alteration, overwriting, degradation, or spoofing of a CIN. *(Criminal penalty in §12A(m).)*
- **Open, interoperable standards** required. No intentional incompatibility with Verification API.
- NIST **may recognize existing standards** (e.g., C2PA) as foundation or interim compliance pathway.

### §12A(f) — Log Integrity
- **Tamper-evident, append-only architecture** — any retroactive alteration/deletion/insertion/reordering must be detectable.
- **Cryptographic chaining**: each entry includes hash of preceding entry (blockchain-like sequential chain).
- **Cryptographic commitments** of complete log state submitted to Agency:
  - Tier 3: daily
  - Tier 2: weekly
  - Tier 1: monthly
  - Subject to volume-tiered adjustments under §12A(p).
- **Write-once storage** where technically and commercially available.
- **Geographically separated storage**: ≥2 locations.
- **Backup/recovery** tested per NIST intervals. Loss of log data through negligence/inadequate backup = **product safety failure.**
- **Encryption** at rest and in transit per NIST.
- **Role-based access controls**; all access recorded in separate access audit trail.
- **Third-party security assessment**: annual for Tier 2 & 3. Tier 1 = self-assessment (unless Agency directs otherwise for cause).

### §12A(g) — Privacy Protections
- **No verbatim prompts/instructions** in log — only categorical classification.
- **No copies/thumbnails/excerpts of output** — only cryptographic and perceptual fingerprints.
- **Pseudonymized account identifier** via one-way cryptographic transformation; mapping to real identities kept in **separate, access-restricted system** subject to de-anonymization protections of §12A(i).
- **Use restrictions**: log data shall NOT be used for advertising, user profiling, behavioral analysis for commercial purposes, or political surveillance.
- Providers may add additional privacy protections but cannot render the log inaccessible to authorized parties.
- **NIST** develops privacy-by-design standards.
- Construed in harmony with Federal privacy law; more protective standard applies.

### §12A(h) — Retention
- **Standard events**: 5 years minimum
- **Flagged events** (flagged, blocked, overridden safety screening): 7 years minimum
- **Real person positive ID events**: 7 years minimum
- **Harm-connected events** (adverse event, regulatory inquiry, litigation hold, law enforcement, internal investigation): duration of matter + 5 years
- **Secure deletion** required after retention expires (absent preservation order/hold/pending investigation), per NIST standards.
- **Failure to retain = product safety failure**; premature deletion during known/anticipated investigation may = **obstruction.**

### §12A(i) — Access Levels (6-tier framework)
This is a **critical section for constitutional and civil liberties alignment.**

| Level | Who | What | Process Required |
|-------|-----|------|-----------------|
| 1 — Provider Internal | Provider's safety/compliance/security/engineering staff | All log data for safety monitoring, improvement, abuse detection, internal investigation, compliance | None (internal RBAC + audit trail) |
| 2 — Regulatory Compliance Audit | Agency + designated regulatory bodies (§14) | Log structure, completeness, integrity — **NOT individual event content or user-specific records** | None (routine audit authority) |
| 3 — Targeted Investigative Access | Agency/regulatory body | Specific log fields tied to specific harm event, identified by content fingerprint or Generation Event ID | **Administrative subpoena under §14**; 48-hour response for urgent (POCS-A, POCS-F within 120 days, POCS-G); 15 business days standard |
| 4 — Law Enforcement | Criminal investigators | Full log data **including de-anonymization** | **Warrant + probable cause**; national security letters and admin subpoenas **NOT sufficient** for de-anonymization |
| 5 — Platform Verification | Social media platforms/distribution intermediaries | AI-generated status, generation category, system ID, timestamp **only** — NO account IDs, safety screening, investigative fields | Verification API query |
| 6 — Civil Litigation Discovery | Victims of synthetic media harm | Log records through standard civil discovery + protective orders; de-anonymization requires **court order + prima facie case + necessity showing** | Court order for de-anonymization |

- **Exclusionary rule**: data accessed in violation of these levels = **inadmissible + penalties.**
- **Mandatory reporting carve-out**: 18 U.S.C. §2258A (CSAM reporting) overrides access restrictions.
- **Explicit clarification**: Access Levels ≠ Product Hazard Tiers (Tier 1/2/3). Separate frameworks.

*(Alignment notes: The 48-hour urgent response categories reference "POCS-A," "POCS-F," and "POCS-G" — these appear to be categories from Annex A that aren't in this excerpt. Need to cross-reference. The warrant requirement for de-anonymization is a strong Fourth Amendment protection. The exclusionary rule is unusually robust for a regulatory statute.)*

### §12A(j) — Verification API
- Each SMRT Provider must offer a **Verification API** for provenance verification.
- Accepts queries by CIN, cryptographic hash, or perceptual hash.
- **Tiered responses**:
  - Platform verification: AI-generated status, category, system ID, timestamp
  - Regulatory/investigative: all fields except de-anonymized account ID
  - Law enforcement with judicial process: all fields including de-anonymized account ID
- Must conform to **NIST open specifications.**
- **Availability standards** set by NIST based on deployment tier and query volume.
- Can be satisfied through **certified Logging Service Provider** (§12A(k)).
- **Query logs** retained 3 years (querying party, identifier queried, timestamp, response tier) — subject to §18 confidentiality.
- Must be protected against DoS, spoofing, unauthorized access, data manipulation (NIST + CISA standards). Annual security assessment for Tier 2/3.
- **Important limitation**: absence of valid API response ≠ proof content isn't AI-generated.

### §12A(k) — Logging Service Providers (LSPs)
- **Agency-administered certification program** using NIST technical standards.
- LSPs must provide: append-only storage, cryptographic chaining, integrity commitment submission, Verification API hosting, retention management, secure deletion, security infrastructure, audit support.
- Provider can satisfy §12A obligations (except CIN embedding) through a certified LSP.
- **Ultimate responsibility stays with the Provider** regardless.
- Public registry of certified LSPs via §17 portal.

### §12A(l) — Annex A Evidentiary Linkage
- Generation Event Log = **primary evidentiary infrastructure** for synthetic media adverse events under Annex A.
- Log data **admissible in enforcement proceedings**; tamper-evident architecture = **prima facie evidence of authenticity** absent affirmative evidence of tampering.
- Mandatory reports under Annex A must include log data where available.
- **Failure to maintain adequate logs = independent product safety failure AND aggravating factor under Annex A, §A.12.**
- **Cross-session pattern analysis** using pseudonymized account ID may be used to identify systematic/industrial-scale generation of prohibited content (Annex A, §A.12(l)).
- CIN system = "provenance tracking system" referenced in Annex A, §A.11(l). Circumvention assistance = detection-evasion assistance under that provision.

### §12A(m) — Penalties
**Civil:**
| Violation | Maximum Penalty |
|-----------|----------------|
| No functioning log | $100K/day |
| Missed integrity commitments | $50K/missed commitment |
| No functioning Verification API | $75K/day |
| Failed urgent access response | $100K/incident |
| Failed standard access response | $25K/incident |
| Lost/prematurely deleted records | $50K/record (cap $25M/episode) |
| Knowing false SMRT self-certification | $10M/false certification (= material falsity under §22) |

**Criminal:**
| Violation | Maximum Penalty |
|-----------|----------------|
| Log tampering/falsification/fabrication/destruction | 10 years + $1M |
| CIN removal/alteration/spoofing | 5 years + $500K |
| Unauthorized log access violating §12A(i) | 5 years + $250K |

- Penalties are **additive** to §22 and other provisions.
- **Mitigating factors**: good-faith compliance, prompt self-reporting, timely corrective action, cooperation (consistent with §20).
- **Grace/cure periods** from Annex C apply during phase-in.

### §12A(n) — NIST Delegation & Technical Standards
NIST develops/maintains standards for:
(A) Log schema/field specs; (B) CIN embedding techniques/robustness by modality; (C) Perceptual hashing by modality; (D) Cryptographic chaining/integrity commitments; (E) Verification API specs; (F) SMRT benchmarks by modality; (G) LSP certification; (H) Privacy-by-design; (I) Secure deletion; (J) Text-specific CIN research; (K) Open-source reference implementations; (L) **Public root index** — maps each CIN to certified Provider/LSP registry endpoint, enables resolution through standardized public lookup protocol; (M) Structured CIN format specs (field definitions, encoding, check digit, version control); (N) Security standards for Verification API (with CISA consultation).

- **Timeline**: Interim standards per Annex C; final standards within 365 days of effective date.
- May recognize ISO, IEC, IEEE, W3C standards.
- Periodic updates with notice-and-comment.
- Open-source reference implementations freely available.
- Third parties may offer value-added verification services if conforming to NIST standards and not impairing free public access to root index.
- **$50M authorized** for NIST over 5 fiscal years (in addition to §24 amounts).

*(Note: subsection (L) creating a public root index is a major infrastructure element — essentially a DNS-like system for synthetic media provenance.)*

### §12A(o) — Construction (Constitutional & Interpretive Safeguards)
This is **crucial for alignment with §4 (constitutional firewall):**
1. **Product safety framing**: Logging = manufacturing documentation, NOT content regulation. Documents fact, time, system, circumstances — NOT subject matter, viewpoint, communicative purpose, or expressive content.
2. **No content review authority**: No federal agency may review/approve/disapprove/screen outputs based on subject matter, viewpoint, or purpose as condition of compliance.
3. **No pre-clearance**: No Generation Event shall be delayed, blocked, or conditioned on log completion, CIN confirmation, or safety screening result. Logging = contemporaneous documentation, NOT pre-clearance.
4. **No implied endorsement**: Log ≠ evidence that Provider reviewed/approved/endorsed content.
5. **§4 supremacy clause**: In tension between §12A and §4, **§4 controls.**
6. **Constitutional construction**: Consistent with 1A, 4A, and all other constitutional protections.

### §12A(p) — Scalability & Volume-Tiered Implementation
| Volume Tier | Monthly Events | Requirements |
|-------------|---------------|-------------|
| Micro-scale | <100K | Simplified integrity, annual self-cert, no standalone Verification API if using certified LSP |
| Small-scale | 100K–10M | Full field logging, tamper-evident, quarterly integrity commitments, biennial third-party audit |
| Medium-scale | 10M–1B | Full compliance |
| Large-scale | >1B | Full compliance + enhanced API availability, daily integrity commitments, annual independent security audit |

- Based on trailing 12-month average.
- Knowing false volume tier reporting = material falsity under §22.
- 180-day transition window when moving to higher tier.
- Agency + NIST provide simplified guidance/model docs/technical assistance for micro and small.
- **CIN embedding requirement is NOT reduced** regardless of volume tier.

---

## III. SECTION 13 — PRODUCT HAZARD CLASSIFICATION

### Tier Structure
| Tier | Description | Key Characteristics |
|------|-------------|-------------------|
| 0 | De Minimis | Exempt from Tier 1–3 obligations; not subject to Tier 2 default; parameters in Annex B-1 |
| 1 | Lower-hazard safe harbor | Lightest obligations |
| 2 | **Default category** | Applies unless provider demonstrates otherwise |
| 3 | Heightened obligations | |
| 4 | Maximum obligations | All Tier 3 obligations + Agency may impose additional requirements by order or rule |

- Thresholds in **Annex B** have **force of law.**
- Agency may refine thresholds by rule, consistent with statutory protections for Tier 1 and Tier 3, **BUT Agency authority over Tier 4 is NOT limited by those protections.**
- Tier assignments are **appealable under §20.**
- *(Alignment note: Tier 2 as default is a strong regulatory choice — burden is on provider to demonstrate lower hazard. Check how this interacts with §12A(f)(3) commitment frequencies, §15 inspection requirements, and constitutional safeguards.)*

---

## IV. SECTION 14 — PRODUCT SAFETY REGULATORY AUTHORITY

### Interagency Division of Labor
| Agency | Role |
|--------|------|
| **NTIA** | Lead implementing office: registry operations, hazard scheduling, manufacturing safety spec intake, portal management |
| **FTC** | Enforce relational design + public label accuracy |
| **DHS/CISA** | Cybersecurity-related hazards and adverse events |
| **NIST** | Technical standards support |
| **FCC** | Coordinate as appropriate within jurisdiction |
| **AI Accountability Interagency Committee** | Coordinated administration (established here) |

### §12A-Specific Roles
| Agency | §12A Role |
|--------|-----------|
| **NTIA** | Log integrity commitment intake via portal; LSP registry; LSP certification program under §12A(k) |
| **FTC** | Enforce Generation Event Logging + CIN requirements as product safety features |
| **NIST** | All technical standards under §12A(n), including LSP certification standards |
| **DHS/CISA** | Cybersecurity consultation to NIST on Verification API security (§12A(j)(8)); supplemental operational cybersecurity guidance for federal systems interfacing with Verification API |
| **Interagency Committee** | Coordinate cross-agency log data access for enforcement; prevent duplicative/conflicting access requests |

*(Alignment notes: FTC enforcement of logging and CIN as "product safety features" — check consistency with FTC Act authority and §12A(o) construction provisions. Potential jurisdictional friction between NTIA admin role and FTC enforcement role. The Interagency Committee's access coordination role is important for preventing §12A(i) violations by government.)*

---

## V. SECTION 15 — INDEPENDENT PRODUCT SAFETY INSPECTION

### Tier-Based Requirements
| Tier | Inspection Requirement |
|------|----------------------|
| 1 | No mandatory pre-release inspection |
| 2 | Pre-release inspection |
| 3 | Pre-release + periodic inspection, with audit-once portability |

### SMRT-Specific Inspection Scope
For SMRT systems, inspection must cover:
- Generation Event Log infrastructure
- Integrity mechanisms
- CIN embedding quality
- Verification API functionality
- Retention compliance
- Access control compliance under §12A

*(Alignment note: "Audit-once portability" for Tier 3 reduces duplicative burden — consistent with §17's paperwork reduction principle. But does pre-release inspection for Tier 2 create tension with §12A(o)(3)'s no-pre-clearance rule? Inspection ≠ clearance, but worth flagging.)*

---

## VI. SECTION 16 — OPEN-SOURCE & DOWNSTREAM DISTRIBUTION

### General Framework
| Tier | Open-Source Release Requirements |
|------|--------------------------------|
| 1 | Manufacturer licensing + publish product safety label + hazard conformity attestation |
| 2 & 3 | Complete applicable filing requirements + publish downstream conformity notices |

- Deployer making Public Release must get own manufacturer licensing identifier unless expressly covered by Provider's licensing scope.

### SMRT-Specific Open-Source Provisions
- Provider of open-source/open-weight SMRT system must **include Generation Event Logging capability as standard component.**
- **Downstream Deployer** who deploys in commerce = responsible for **activating and maintaining** logging under §12A.
- **Removal or disabling** of Generation Event Logging from a released open-source/open-weight system = **material modification**, and the person doing it = **treated as Provider** for §12A purposes.

*(Alignment notes: This is a critical provision — it attempts to maintain the logging regime even in the open-source context. The "material modification" / "treated as Provider" provision is aggressive and potentially creates tension with open-source norms. The bill doesn't address the case where someone fine-tunes an open model and the logging capability is technically disrupted without intentional removal. Also — does this create liability for contributors to open-source projects? Need to check definitions of "Provider" and "Deployer" in earlier sections.)*

---

## VII. SECTION 17 — PAPERWORK REDUCTION; ONE-STOP PORTAL; REGULATORY CROSSWALK

### General Principles
- Minimize duplicative submissions
- Accept materially equivalent filings from other Federal regulators
- NTIA maintains one-stop portal for: licensing filings, public labels, hazard schedule publication, research notifications, reporting links
- Tier 2 & 3: maintain regulatory crosswalk for applicable legal regimes

### §12A Portal Functionality
Portal includes:
- Generation Event Log integrity commitment submission (§12A(f))
- LSP certification applications + registry access
- Verification API endpoint registration
- SMRT self-certification filings

---

## VIII. SECTION 18 — CONFIDENTIALITY & HANDLING OF MANUFACTURING SAFETY SPECIFICATIONS
*(Only the heading is provided — text cuts off. Need the rest for full analysis.)*

---

## IX. KEY CROSS-REFERENCES NEEDED FOR ALIGNMENT ANALYSIS

These items are referenced but not in this excerpt — needed to complete the full alignment picture:

| Reference | What It Likely Contains | Why It Matters |
|-----------|------------------------|----------------|
| **§4** | Constitutional firewall; anti-compelled-distortion clause (§4(c)) | §12A(o)(5) makes §4 supreme in any tension |
| **§5** | Product safety defect definition | §12A(a)(2) defines missing log as defect under §5 |
| **Annex A, §A.22** | Definition of synthetic media | Core trigger for SMRT |
| **Annex A, §A.10.6(b)** | Mandatory reporting requirements | Linked to §12A(l)(3) |
| **Annex A, §A.11(l)** | Provenance tracking system reference | CIN system = this |
| **Annex A, §A.12** | Aggravating factors | Log failure = aggravating |
| **Annex A, §A.12(l)** | Industrial-scale prohibited content | Cross-session pattern analysis |
| **Annex B** | Product hazard classification thresholds | Force of law per §13 |
| **Annex B-1** | Tier 0 De Minimis parameters | Exemption scope |
| **Annex C** | Phase-in timelines, grace/cure periods | Implementation schedule |
| **Annex C, §C.18.4** | Small entity technical assistance | Referenced in §12A(p)(4) |
| **§20** | Appeals; mitigating factors | Tier assignment appeals; penalty mitigation |
| **§22** | Required filings; material falsity | False self-certification treated under §22 |
| **§23** | Small entity provisions | Referenced for micro/small providers |
| **§24** | Appropriations | NIST funding baseline |
| **POCS-A, POCS-F, POCS-G** | Probably Annex A harm categories | Trigger 48-hour urgent response |

---

## X. PRELIMINARY ALIGNMENT FLAGS (to verify against full bill)

1. **Drafting Error — Field Cross-Reference**: §12A(g)(3) refers to "subsection (d)(1)(M)" but the account identifier is listed as (d)(1)(F) in the actual enumeration. Check if this is a renumbering artifact.

2. **Tier 2 Default + Pre-Release Inspection (§13 + §15)**: The combination of Tier 2 as default plus mandatory pre-release inspection for Tier 2 creates a **de facto pre-release inspection requirement for most systems.** Check against §12A(o)(3)'s no-pre-clearance construction.

3. **Open-Source "Material Modification" Doctrine (§16)**: Treating removal of logging capability as material modification making the person a "Provider" is a significant legal innovation. Need to check against definitions and due process considerations.

4. **NIST Dependency Risk**: Virtually every technical standard in §12A delegates to NIST. If NIST standards are late (they have 365 days for final), there's a massive implementation gap. Annex C phase-in may address this but need to verify.

5. **$50M NIST Appropriation**: Is this adequate for the scope of standards development, reference implementation, root index maintenance, research program (text CIN), and ongoing updates?

6. **Verification API as Critical Infrastructure**: The Verification API becomes a dependency for platforms, law enforcement, and the regulatory system. The bill addresses DoS/spoofing but should be checked against single-point-of-failure risks.

7. **CIN Persistence Across Platforms**: The bill requires CIN to survive re-upload, screenshots, etc. This is technically ambitious, especially for text. The text carve-out ("to the extent technically feasible") is appropriate but creates an enforcement gap.

8. **Constitutional Firewall Interaction**: §12A(o) repeatedly frames logging as manufacturing documentation, not content regulation. But the **safety screening code** field (passed/flagged/blocked/overridden) in the CIN inherently records content-level decisions. Check tension with §4.

9. **Access Level 3 POCS Categories**: The 48-hour urgent response categories (POCS-A, POCS-F within 120 days, POCS-G) imply a severity classification system. Need to verify these are defined consistently in Annex A and that the urgency calibration is appropriate.

10. **Duplicate Provision**: The sentence "Nothing in this section prohibits a certified Logging Service Provider, platform, or third party from offering value-added verification services..." appears **twice** — once in §12A(n)(6) and once as a standalone paragraph after §12A(n)(7). Drafting redundancy.

11. **Retention Asymmetry**: Standard events = 5 years, but Verification API query logs = 3 years (§12A(j)(7)). If a query reveals something suspicious about a 4-year-old event, the query log documenting the investigation path may already be gone.

12. **Volume Tiers vs. Hazard Tiers**: §12A(p) creates a parallel classification (micro/small/medium/large by volume) alongside the §13 hazard tiers (0–4). The interaction between these two systems needs careful mapping — e.g., a Tier 3 micro-scale provider has conflicting signals about compliance intensity.

---

These notes should provide a solid foundation for analyzing alignment across the full bill once the remaining sections (beginning, end, and Annexes) are provided.