## PHASE 3 RESTART PROMPT

---

**PHASE 3 RESTART PROMPT**

You are assisting me in building a formal document titled "AIPS-D: Summary of NIST Roles and Obligations Under the Proposed Act" for advance review submission to NIST.

**PROJECT CONTEXT:** I am the author of AIPS-D (Artificial Intelligence Product Safety — Deployment), a proposed federal AI product safety bill structured as a companion to S. 1750, 119th Congress. The bill applies a consumer product safety regulatory model to deployed AI systems. Bill version is **v3.7.1** following patches applied in Phase 2. We have completed Phase 1 (extraction of all NIST references from bill Sections 1–25) and Phase 2 (functional categorization into 10 categories, plus resolution of FLAG #1). Annexes are deferred to a separate session.

**TONE RULES (BINDING):**
- NIST is the authoritative agent. We never imply we are telling them what to do.
- We are asking how this bill would impact their workload.
- No additions without my approval. No omissions without my approval.
- Collaborative, respectful temperature throughout.

---

### FLAG #1 — RESOLVED (v3.7.1)

**Issue:** §12A(j)(8) assigned NIST as lead with CISA consultation; §14 ¶2 assigned CISA as lead with NIST consultation, regarding Verification API security standards. Identical subject matter, inverted assignment.

**Resolution:** Option A — NIST leads, CISA consults and retains operational cybersecurity guidance authority.

**Patches applied:**

**P-1 — §12A(j)(8): Retained as-is.**
> (8) The Verification API shall be protected against denial-of-service attacks, spoofing, unauthorized access, and data manipulation. Security requirements shall be established by NIST in consultation with CISA. Annual security assessment is required for Tier 2 and Tier 3 systems.

**P-2 — §14 ¶2, CISA sentence amended.**
STRIKE:
> DHS, acting through CISA, shall establish security standards for the Verification API in consultation with NIST.

INSERT:
> DHS, acting through CISA, shall provide cybersecurity consultation to NIST regarding security standards for the Verification API under section 12A(j)(8), and may issue supplemental operational cybersecurity guidance for federal systems interfacing with the Verification API.

**P-4 — §12A(n)(1), new subparagraph added after (M):**
> (N) security standards for the Verification API under subsection (j)(8), including protection against denial-of-service attacks, spoofing, unauthorized access, and data manipulation, and assessment methodologies for annual security review of Tier 2 and Tier 3 systems.

**Version note:** v3.7.1 — Resolved internal conflict between §12A(j)(8) and §14 ¶2 regarding Verification API security standards lead assignment. Amended §14 ¶2 CISA sentence. Added §12A(n)(1)(N).

---

### STRESS TEST PARKING LOT (Deferred)

- §12A(n)(1)(L) — infrastructure vs. standards resourcing distinction (root index is operational, not just a specification)
- §12A(n)(1)(K) — operational code maintenance as distinct budget line (open-source reference implementations)
- §12A(n)(1)(J) — research program cost and duration profile (text-specific content ID)
- §12A(n)(1)(L)→(M) — dependency chain / sequencing requirement
- Entry 24a — Annex B cross-reference for assessment framework
- Appropriations sufficiency: is $50M/5 years adequate for 42 obligations spanning standards, certification, research, infrastructure, and ongoing review?

---

### SOURCE TEXT RECEIVED

**§12A(j)(8):**
> (8) The Verification API shall be protected against denial-of-service attacks, spoofing, unauthorized access, and data manipulation. Security requirements shall be established by NIST in consultation with CISA. Annual security assessment is required for Tier 2 and Tier 3 systems.

**§14 ¶2 (as amended v3.7.1):**
> For purposes of section 12A: NTIA shall administer Generation Event Log integrity commitment intake through the portal and maintain the Logging Service Provider registry. The FTC shall enforce Generation Event Logging obligations and Content Identification Number requirements as product safety features. NIST shall develop all technical standards specified in section 12A(n) and administer the Logging Service Provider certification program under section 12A(k). DHS, acting through CISA, shall provide cybersecurity consultation to NIST regarding security standards for the Verification API under section 12A(j)(8), and may issue supplemental operational cybersecurity guidance for federal systems interfacing with the Verification API. The AI Accountability Interagency Committee shall coordinate cross-agency access to Generation Event Log data for enforcement purposes and shall establish procedures to prevent duplicative or conflicting access requests.

**§12A(n)(1)(A)–(N) (as amended v3.7.1):**
> NIST, in consultation with the Agency and the AI Accountability Interagency Committee under section 14, shall develop, publish, and maintain technical standards for—
> (A) Generation Event Log schema and field specifications;
> (B) Content Identification Number embedding techniques and robustness standards, by modality;
> (C) perceptual hashing algorithms, by modality;
> (D) cryptographic chaining and integrity commitment specifications;
> (E) Verification API specifications, including query formats, response formats, authentication, and availability;
> (F) Synthetic Media Realism Threshold benchmarks and testing methodologies, by modality;
> (G) Logging Service Provider certification standards;
> (H) privacy-by-design standards for log implementation;
> (I) secure deletion standards;
> (J) text-specific content identification research priorities and interim methodologies;
> (K) open-source reference implementations for Content Identification Number embedding, log schemas, integrity mechanisms, and Verification API servers;
> (L) a public root index in which each Content Identification Number is registered at the time of generation, mapping each certified Provider and Logging Service Provider registry endpoint and enabling resolution of Content Identification Number queries and structured CIN field decoding through a standardized public lookup protocol;
> (M) structured Content Identification Number format specifications, including field definitions, encoding standards, check digit methodology, and version control protocols, ensuring that the structured format is open, interoperable, and compatible with the root index established under subsection (L); and
> (N) security standards for the Verification API under subsection (j)(8), including protection against denial-of-service attacks, spoofing, unauthorized access, and data manipulation, and assessment methodologies for annual security review of Tier 2 and Tier 3 systems.

---

### PHASE 1 EXTRACTION TABLE (42 entries — updated)

| # | Section | Subsection | NIST Role | Type | Timeline | Related Agency |
|---|---------|------------|-----------|------|----------|----------------|
| 1 | 3(a) | Def: Generation Event Identifier | Establish standards for unique alphanumeric identifier format | Direct — Standards | Per §12A | None |
| 2 | 3(a) | Def: Logging Service Provider | Certify third-party LSPs under §12A(k) | Direct — Certification | Per §12A(k) | None |
| 3 | 11 | ¶2 (Synthetic Media testing) | Establish CIN embedding robustness standards under §12A(e) | Direct — Standards | Per §12A(e) | None |
| 4 | 12A(b) | (4) | Establish/update SMRT benchmarks, testing methodologies, scoring thresholds by modality | Direct — Standards | Periodic; initial per Annex C | None |
| 5 | 12A(c) | (2) | Establish Generation Event Identifier standards | Direct — Standards | Not specified | None |
| 6 | 12A(c) | (5) | Establish max session duration for continuous generation | Direct — Standards | Not specified | None |
| 7 | 12A(c) | (8) | Technical guidance: material alteration thresholds, session duration, batch recording, chain documentation by modality | Direct — Technical Guidance | Not specified | None |
| 8 | 12A(d) | (1)(D) | Approve perceptual output fingerprint algorithms by modality | Direct — Standards | Not specified | None |
| 9 | 12A(d) | (3) | May specify technical formats, encoding standards, additional log fields | Direct — Standards (discretionary) | Not specified | None |
| 10 | 12A(e) | (2) | Establish structured CIN format and field encoding standards | Direct — Standards | Not specified | None |
| 11 | 12A(e) | (2)(K) | Establish CIN check digit standards | Direct — Standards | Not specified | None |
| 12 | 12A(e) | (4)–(6) | CIN embedding resilience standards across modalities (image/video/audio) | Direct — Standards | Not specified | None |
| 13 | 12A(e) | (7) | Establish research program for text-specific content identification; publish updated standards | Direct — Research Program | Ongoing | None |
| 14 | 12A(e) | (8) | Develop/maintain CIN robustness standards by modality with minimum survival rates | Direct — Standards | Ongoing | None |
| 15 | 12A(e) | (10) | Establish open interoperable CIN standards | Direct — Standards | Not specified | None |
| 16 | 12A(e) | (11) | May recognize existing standards including C2PA as foundation/interim pathway | Direct — Standards Recognition (discretionary) | Not specified | None |
| 17 | 12A(f) | (6) | Specify backup/recovery testing intervals | Direct — Standards | Not specified | None |
| 18 | 12A(f) | (7) | Encryption standards for log data at rest and in transit | Framework — SP 800 implied | Not specified | None |
| 19 | 12A(g) | (6) | Develop privacy-by-design standards for GEL implementation | Direct — Standards | Not specified | None |
| 20 | 12A(h) | (5) | Standards for secure data destruction | Direct — Standards | Not specified | None |
| 21 | 12A(h) | (7) | Technical standards for secure deletion, age-off automation, retention management | Direct — Standards | Not specified | None |
| 22 | 12A(j) | (4) | Establish open Verification API specifications | Direct — Standards | Not specified | None |
| 23 | 12A(j) | (5) | Establish Verification API availability standards by tier and volume | Direct — Standards | Not specified | None |
| 24 | 12A(j) | (8) | Establish Verification API security requirements | Direct — Standards | Not specified | CISA (consultation) |
| 24a | 12A(j) | (8) sentence 3 | Define annual security assessment methodology for Verification API (Tier 2/3) | Direct — Conformity Assessment | Annual | CISA (consultation) — Annex B cross-ref |
| 25 | 12A(k) | (1) | Establish LSP certification program | Direct — Certification | Not specified | None |
| 26 | 12A(k) | (2)(F) | LSP security infrastructure must meet NIST standards | Framework — compliance baseline | Not specified | None |
| 27 | 12A(k) | (5) | Publish LSP certification standards; periodic renewal/audit; revocation authority | Direct — Certification/Oversight | Per Annex C | None |
| 28 | 12A(n) | (1)(A)–(N) | Master delegation: develop/publish/maintain standards across 14 enumerated areas | Direct — Comprehensive Standards/Infrastructure | Interim per Annex C; final within 365 days | Agency, AI Accountability Interagency Committee (consultation) |
| 29 | 12A(n) | (3) | May recognize ISO, IEC, IEEE, W3C standards where equivalent | Direct — Standards Recognition (discretionary) | Ongoing | None |
| 30 | 12A(n) | (4) | Periodically update standards; public notice and comment | Direct — Ongoing Review | Periodic | None |
| 31 | 12A(n) | (5) | Publish open-source reference implementations | Direct — Infrastructure | Not specified | None |
| 32 | 12A(n) | (7) | $50M authorized over 5 fiscal years for §12A(n) | Direct — Funding Authorization | 5 years post-effective | None |
| 33 | 12A(p) | (1) | Establish volume-tiered implementation standards (4 tiers) | Direct — Standards | Not specified | None |
| 34 | 12A(p) | (4) | Simplified guidance, model docs, technical assistance for micro/small Providers | Direct — Guidance/Assistance | Not specified | Agency (joint) |
| 35 | 14 | ¶1 | General mandate: provide technical standards support | Direct — Standards Support | Ongoing | NTIA, FTC, CISA, FCC, AI Accountability Interagency Committee |
| 36 | 14 | ¶2 | Confirms: develop all §12A(n) standards; administer LSP certification | Direct — Standards/Certification | Per §12A(n) | NTIA, FTC, CISA, AI Accountability Interagency Committee |
| 37 | 14 | ¶2 | CISA provides cybersecurity consultation to NIST on Verification API security standards (amended v3.7.1) | Consultation | Not specified | CISA (consultation) |
| 38 | 19(c) | ¶1 | CSF and SP 800 series listed as research environment conformity standards | Framework — CSF, SP 800 | Ongoing | CISA, Agency |
| 39 | 19(c) | ¶1–¶2 | Agency designates additional frameworks and certification criteria "in consultation with NIST and CISA" | Consultation — Certification | By rule | Agency (lead), CISA |
| 40 | 19(d)(2) | ¶1 | Implied role in SANDBOX-to-AIPS-D crosswalk (NIST standards underpin crosswalked obligations) | Implied — Crosswalk Support | Updated within 90 days of changes | Agency, OSTP |
| 41 | 19(e) | ¶1 | Agency develops responsible disclosure standards "in consultation with NIST, CISA, and OSTP" | Consultation — Disclosure Standards | ≤1 year after enactment | Agency (lead), CISA, OSTP |

---

### PHASE 2 CATEGORIZATION SUMMARY

| Cat | Name | Entry Count |
|-----|------|-------------|
| 1 | Standards Development | 16 |
| 2 | Certification/Conformity Assessment | 5 |
| 3 | Consultation on Agency Rulemaking | 2 |
| 4 | Research Environment Certification (§19(c)) | 2 |
| 5 | Cybersecurity/Infrastructure Integration | 5 |
| 6 | SANDBOX Coordination (S. 1750 crossover) | 1 |
| 7 | Tier Classification Technical Support | 3 |
| 8 | Synthetic Media/Provenance Standards (§12A) | 8 |
| 9 | Ongoing/Periodic Review Obligations | 8 |
| 10 | Interagency Coordination (CISA, OSTP, Agency) | 8 |

Full category-by-entry assignments available from Phase 2 session.

---

### DOCUMENTS TO LOAD WITH THIS PROMPT

Please paste the following source texts immediately after this restart prompt:

| # | Document | Purpose |
|---|----------|---------|
| 1 | **§14 ¶1** | Confirm general mandate language; check for secondary conflicts |
| 2 | **§3 defined terms** (full or key terms: "establish," "standards," "consultation," "Agency," "Provider," "Logging Service Provider") | Drafting consistency for NIST letter |
| 3 | **§12A(e)(7)** | Text-specific content ID research program — most open-ended NIST obligation, needed for gap analysis |
| 4 | **§12A(k)(1)–(5)** | LSP certification program — significant new institutional function, needed for gap analysis |
| 5 | **§12A(n)(7)** | Full funding authorization language — confirm scope and sufficiency |

---

### PHASE 3 TASK

Map all 42 extracted obligations against existing NIST programs, frameworks, and institutional capabilities. For each entry or cluster, identify:

- **Existing NIST work** that partially or fully covers the obligation
- **Gaps** where the bill would require NIST to stand up new programs, capabilities, or infrastructure
- **Resource intensity estimate** (light / moderate / significant) based on whether the obligation extends existing work or creates new work

Then structure findings for inclusion in the NIST consultation letter.

**BEGIN Phase 3 upon receiving source documents.**

---

*End of restart prompt.*