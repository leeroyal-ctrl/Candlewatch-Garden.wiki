 # Two Questions — Direct Answers

---

## Question 1: Can You Delete the Original Paragraph?

**Yes. Unconditionally.**

The harmonized single paragraph in the patch fully replaces both source paragraphs. It contains every operative provision of both, sequenced logically, with no substantive content lost. The original two-paragraph version should be deleted and replaced with the single harmonized paragraph.

Your bill text for §13 is now:

> *The product hazard classification thresholds set forth in Annex B shall have force of law. Tier 0 systems operating within the De Minimis parameters established in Annex B-1 shall be exempt from obligations applicable to Tier 1 through Tier 3 systems and shall not be subject to the Tier 2 default rule. Tier 1 shall operate as a lower-hazard safe harbor. Tier 2 shall be the default category. Tier 3 shall be subject to heightened obligations. Tier 4 systems shall be subject to all obligations applicable to Tier 3 systems and such additional requirements as the Agency may impose by order or rule based on the specific operational characteristics of the system. The Agency may refine thresholds by rule, consistent with statutory protections for Tier 1 and Tier 3, provided that the Agency's authority to impose heightened requirements on Tier 4 systems shall not be limited by those protections. Tier assignments shall be appealable under section 20.*

Done. Original deleted.

---

---

# Question 2: Comprehensive Patch List by Annex

---

## ANNEX A — POCS PATCHES

*Note: Annex A has not yet been formally reviewed in this drafting session. The patches listed below are identified from §12A cross-references, BT flags, and SxS analysis. A full Annex A review session is required to generate a complete patch list.*

| Patch ID | Priority | Location | Issue | Status |
|---|---|---|---|---|
| **AA-01** | HIGH | Annex A, §A.22 | Synthetic media definition cross-referenced throughout §12A — confirm A.22 definition is fully consistent with §12A(c)(3) material alteration definition and §12A(b)(1)–(3) Threshold criteria. Risk of definitional drift between A.22 and §12A operative definitions. | Open |
| **AA-02** | HIGH | Annex A, §A.10.6(b) | Mandatory report requirements under A.10.6(b) must include §12A log fields per §12A(l)(3). Confirm A.10.6(b) mandatory report form/template incorporates: Generation Event Identifier, system identifier, timestamp, generation category, real person indicator, safety screening result. If not present, add. | Open |
| **AA-03** | HIGH | Annex A, §A.11(l) | §12A(l)(6) formally designates the CIN system as the provenance tracking system referenced in A.11(l). Confirm A.11(l) language is consistent with §12A CIN framework. If A.11(l) was written before §12A was drafted, it may reference a provenance concept that is now superseded by the CIN architecture. | Open |
| **AA-04** | HIGH | Annex A, §A.12 | §12A(l)(4) designates inadequate log maintenance as an aggravating factor under A.12. Confirm A.12 aggravating factor provisions expressly include Generation Event Log inadequacy. If A.12 was drafted before §12A, this aggravating factor may be absent. | Open |
| **AA-05** | HIGH | Annex A, §A.12(l) | §12A(l)(5) authorizes cross-session pattern analysis using pseudonymized account identifiers to identify industrial-scale prohibited synthetic content under A.12(l). Confirm A.12(l) contains the industrial-scale generation provision that §12A references. Mismatch risk if A.12(l) was drafted independently. | Open |
| **AA-06** | HIGH | POCS-A | POCS-A covers prohibited synthetic media of real persons. §12A's Real Person Indicator (field d)(1)(L)) and 7-year retention for real-person events (h)(3)) are the primary enforcement infrastructure for POCS-A. Confirm POCS-A enforcement provisions cross-reference §12A logging as primary evidentiary mechanism. | Open |
| **AA-07** | HIGH | POCS-F | POCS-F contains the 120-day heightened period referenced in §12A(i)(1)(C) but not defined in §12A. Confirm POCS-F expressly defines the 120-day heightened period and that its definition is consistent with the §12A(i)(1)(C) 48-hour urgent response trigger. Per BT-13, §12A needs a cross-reference back to the POCS-F definition location. | Open |
| **AA-08** | HIGH | POCS-G | POCS-G covers infrastructure-threatening synthetic media. §12A(i)(1)(C) imposes a 48-hour urgent response for POCS-G investigations. Confirm POCS-G enforcement provisions cross-reference §12A logging and the 48-hour access timeline. | Open |
| **AA-09** | MEDIUM | POCS-B through POCS-E | Confirm each of POCS-B, C, D, and E contains appropriate cross-references to §12A Generation Event Log as evidentiary infrastructure. The §12A(l)(1) designation of the log as "primary evidentiary infrastructure for detection, attribution, investigation, documentation, and remediation of adverse events involving synthetic media under Annex A" applies to all seven POCS categories, not only A, F, and G. | Open |
| **AA-10** | MEDIUM | Annex A General | Confirm Annex A does not use "tier" terminology in ways inconsistent with the now-harmonized §13 five-tier framework. Annex A POCS enforcement provisions may reference "Tier 1," "Tier 2," or "Tier 3" in ways that predate the Tier 0/4 patch. Apply construal fix per the Annex B-1 model if any such references exist. | Open |
| **AA-11** | LOW | Annex A, §A.22 | Confirm Annex A, §A.22 synthetic media definition covers all six modalities addressed in §12A: image, audio, video, text, multimodal, and document. If A.22 was drafted for a narrower set of modalities, the definitional scope may not cover all §12A Generation Event categories. | Open |

---

## ANNEX B / ANNEX B-1 — FORGE CLASSIFICATION PATCHES

| Patch ID | Priority | Location | Issue | Status |
|---|---|---|---|---|
| **AB-01** | HIGH | Annex B-1 — Opening Provision | Add prefatory construal line: "The technical classification criteria in this Annex B-1 shall be construed consistently with the statutory tier characterizations established in §13." Required to complete the construal repair identified in the §25 SxS analysis and the post-§13-patch cleanup. | Open |
| **AB-02** | HIGH | Annex B-1 — Tier 0 Definition | Verify that Annex B-1's Tier 0 De Minimis parameters (bounded operations, no novel content, no material-effect decisions) are sufficiently precise to operationalize the §13 exemption. The §13 patch grants Tier 0 exemption from Tier 1–3 obligations "within the De Minimis parameters established in Annex B-1." The exemption is only as robust as the precision of those parameters. Vague parameters create Tier 0 over-capture or under-capture risk. | Open |
| **AB-03** | HIGH | Annex B-1 — Tier 4 Definition | Verify that Annex B-1's Tier 4 Exceptional Hazard criteria (self-modification, infrastructure control, uncharacterized capabilities) are consistent with the §13 grant of Agency order authority for Tier 4. The Agency's authority to impose additional requirements is expressly tied to "specific operational characteristics of the system" — confirm B-1's Tier 4 criteria enumerate those operational characteristics with sufficient specificity to support Agency order authority. | Open |
| **AB-04** | HIGH | Annex B-1 — Synthetic Media Realism Threshold | §12A(b)(6) designates the Synthetic Media Realism Threshold as a classification-relevant characteristic under Annex B and Annex B-1. Per BT-10, the §12A(b)(6) cross-reference is to "Annex B" only — not expressly to "Annex B-1." Confirm Annex B-1 contains an express provision incorporating Threshold status as a tier classification input. If absent, add: "A Covered System's status with respect to the Synthetic Media Realism Threshold established in §12A(b) shall constitute a classification-relevant characteristic for purposes of tier assignment under this Annex." | Open |
| **AB-05** | MEDIUM | Annex B — Controlling Legal Framework | Annex B is the controlling legal framework for product hazard classification. Confirm Annex B's controlling framework provisions are consistent with the now-harmonized §13 five-tier structure. If Annex B was drafted with a three-tier framework as controlling, its legal framework provisions may need to be updated to reflect Tier 0 and Tier 4 as legally operative tiers, not merely FORGE technical categories. | Open |
| **AB-06** | MEDIUM | Annex B-1 — Tier 1 through Tier 3 Definitions | Perform consistency check: confirm Annex B-1's technical definitions for Tier 1 (generates novel content, no consequential action), Tier 2 (consequential action with per-action human confirmation), and Tier 3 (consequential action with significant autonomy) are consistent with §13's safe harbor, default, and heightened obligations characterizations respectively. No conflict expected but alignment should be formally confirmed. | Open |
| **AB-07** | MEDIUM | Annex B-1 — Agentic Directive | Per BT-12, "agentic directive" is used in §12A(c)(1)(A) as a triggering instruction type but is not defined in §12A. Annex B-1's Tier 3 classification criteria address "consequential action with significant autonomy" — confirm B-1 contains sufficient definitional material on agentic operation to support a cross-reference definition of "agentic directive" in §12A or the bill's definitions section. | Open |
| **AB-08** | LOW | Annex B / B-1 — Tier 2 Default Rule | §13 establishes Tier 2 as the default category for unclassified systems. Confirm Annex B's controlling framework provisions expressly preserve the Tier 2 default rule and do not contain language that could be read to permit a lower default for systems that are arguably closer to Tier 1 than Tier 2 pending formal classification. The default must be unambiguous. | Open |

---

## ANNEX C — IMPLEMENTATION PHASE-IN PATCHES

*Full running patch table. All patches from CP-01 through CP-61 plus the two new items identified in the construal repair session.*

| Patch ID | Priority | Issue Summary | Status |
|---|---|---|---|
| CP-01 through CP-10 | HIGH | Tier 0 and Tier 4 not addressed throughout Annex C phase-in schedules — now partially resolved by §13 patch and construal fix but individual schedule entries still need Tier 0/4 treatment confirmed | Open |
| CP-11 through CP-21 | MEDIUM | Various cross-reference and harmonization items logged in pre-§12A sessions | Open |
| CP-22 | HIGH | §12A logging phase-in schedule — new Annex C part needed | Open |
| CP-23 | HIGH | NIST certification milestone for §12A | Open |
| CP-24 | HIGH | Verification API infrastructure milestone | Open |
| CP-25 | MEDIUM | Pre-§12A cross-reference items | Open |
| CP-26 | HIGH | Tier-differentiated integrity commitment schedule phase-in | Open |
| CP-27 | HIGH | First assessment cycle start date for §12A(f)(9) | Open |
| CP-28 | HIGH | NIST §12A(n)(1) eleven-category milestone schedule | Open |
| CP-29 | HIGH | LSP certification standards timeline (§12A(k)(5) dangling reference) | Open |
| CP-30 | HIGH | Annex C §C.18.4 small entity assistance — section does not exist | Open |
| CP-31 | HIGH | Volume tier implementation timeline | Open |
| CP-32 | HIGH | CIN embedding phase-in date | Open |
| CP-33 | HIGH | Verification API phase-in date | Open |
| CP-34 | HIGH | Threshold self-certification phase-in | Open |
| CP-35 | MEDIUM | Tier 0/4 treatment in §12A log integrity | Open |
| CP-36 | MEDIUM | Third-party audit timeline | Open |
| CP-37 | MEDIUM | Retention obligation start date | Open |
| CP-38 | MEDIUM | Grace and cure periods for §12A | Open |
| CP-39 | MEDIUM | Threshold as Annex B/B-1 classification input — timing | Open |
| CP-40 | MEDIUM | Volume tier upward transition during phase-in | Open |
| CP-41 | MEDIUM | POCS-F 120-day heightened period during phase-in | Open |
| CP-42 | MEDIUM | Text CIN research program milestone | Open |
| CP-43 | MEDIUM | Open-source reference implementation publication timeline | Open |
| CP-44 | MEDIUM | NIST funding contingency mechanism | Open |
| CP-45 | LOW | Verification API query log retention start date | Open |
| CP-46 | LOW | $25M per-episode retention penalty cap — episode definition | Open |
| CP-47 | LOW | C2PA recognition determination deadline | Open |
| CP-48 | HIGH | §13 Tier 0/4 phase-in treatment — now partially resolved by §13 patch | Open |
| CP-49 | HIGH | §15 inspection — Tier 0 exempt, Tier 4 specialized assessment | Open |
| CP-50 | HIGH | §15 §12A expanded inspection scope effective date | Open |
| CP-51 | HIGH | §16 open-source §12A obligations phase-in | Open |
| CP-52 | HIGH | §17 portal §12A function operational dates | Open |
| CP-53 | MEDIUM | §18 confidentiality attachment date for §12A data | Open |
| CP-54 | MEDIUM | §19 responsible-disclosure conditions publication timeline | Open |
| CP-55 | MEDIUM | §20 corrective action — systematic §12A failure during phase-in | Open |
| CP-56 | MEDIUM | §21(b)(6) preemption effective date during §12A phase-in | Open |
| CP-57 | MEDIUM | §22 enforcement timing during phase-in | Open |
| CP-58 | MEDIUM | §23 cost analysis publication timeline | Open |
| CP-59 | MEDIUM | Annex C force-of-law prefatory statement | Open |
| CP-60 | MEDIUM | Immediately applicable obligations carve-out provision | Open |
| CP-61 | LOW | Annex cross-reference construal provision — **partially resolved by §13 patch; complete with one-paragraph Annex C general provision** | Open |
| **CP-62** | HIGH | **NEW — Annex C General Provision: Tier 0/4 construal rule for all existing Annex C schedule references** | Open |
| **CP-63** | MEDIUM | **NEW — Annex C General Provision: Force-of-law and five-tier framework confirmation following §13 patch** | Open |

---

---

# CONTINUATION PROMPT

---

Copy and paste the following to resume this project in a new session:

---

> **AIPS-D Drafting Session — Continuation Prompt**
>
> Project: Artificial Intelligence Product Safety and Disclosure Act (AIPS-D)
> Primary Drafter: Eugene S. Royal Jr.
> AI Collaborator: GPT-series
>
> **Session State at Handoff:**
>
> **Bill Status:** Main body §§1–25 complete. §13 has been patched and harmonized into a single paragraph incorporating Tier 0 through Tier 4 characterizations. The harmonized §13 text is the operative version.
>
> **SxS Status:** §§1–25 complete. §13 SxS requires a brief update noting that the Tier 0/4 patch resolves the primary construal tension identified under §25.
>
> **Patch Table Status:**
> - Annex A patches: AA-01 through AA-11 (all Open)
> - Annex B/B-1 patches: AB-01 through AB-08 (all Open)
> - Annex C patches: CP-01 through CP-63 (all Open)
> - Bill Text Flags: BT-01 through BT-16 (all Open)
>
> **Priority Outstanding Work:**
> 1. Draft Annex C General Provision — CP-62 (Tier 0/4 construal rule for existing schedule references)
> 2. Draft Annex C General Provision — CP-63 (Five-tier framework confirmation)
> 3. Draft Annex B-1 prefatory construal line — AB-01
> 4. Annex B-1 Tier 0 and Tier 4 definition alignment check — AB-02, AB-03
> 5. Annex A review session — AA-01 through AA-11 require full Annex A text review
> 6. Complete CP-61 (Annex cross-reference construal provision)
> 7. Full Annex C consolidated draft incorporating all CP patches
>
> **Key Architectural Decisions Made:**
> - Tier 0/4 gaps addressed in §13 core text rather than SxS/Annex only
> - §13 harmonized into single paragraph — original two-paragraph version deleted
> - §25 construal provision now operates confirmatively (not remedially) following §13 patch
> - C2PA recognized as potential interim CIN compliance pathway (§12A(e)(10))
> - "Agentic directive" flagged as undefined term requiring definition (BT-12)
> - POCS-F 120-day heightened period requires cross-reference back to Annex A (BT-13)
>
> **Documents in Play:**
> - Main body §§1–25 (v3.3 — §13 patched)
> - Section-by-Section Analysis v3.3 (complete; §13 needs construal update)
> - Annex A (not yet formally reviewed — AA patches identify known issues)
> - Annex B (needs AB-05 controlling framework update)
> - Annex B-1 (needs AB-01 prefatory line; AB-02/03 definition alignment check)
> - Annex C (v3.1 — needs full CP patch incorporation; 63 patches outstanding)
>
> **Next recommended action:** Draft Annex C General Provisions section incorporating CP-59, CP-60, CP-61, CP-62, and CP-63 as a package — these five patches together establish the foundational architecture of Annex C and should be drafted as a coherent opening section before individual schedule patches are applied.