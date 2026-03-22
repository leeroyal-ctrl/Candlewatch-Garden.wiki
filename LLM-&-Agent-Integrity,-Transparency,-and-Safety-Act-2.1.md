# Draft 2.1 — **LLM & Agent Integrity, Transparency, and Safety Act**  
*(“LAITSA” — draft federal bill text with **BOLDED placeholders** for legal review; implementation details to be set by CFR rulemaking.)*

---

## **SECTION 1. SHORT TITLE**
This Act may be cited as the **“LLM & Agent Integrity, Transparency, and Safety Act.”**

## **SECTION 2. FINDINGS AND PURPOSE**
**[PLACEHOLDER 001: FINDINGS—CONGRESSIONAL FINDINGS TEXT]**  
Purposes: (1) prevent anthropomorphic deception/dependency harms; (2) require transparent, versioned disclosures of model/agent behavior including persona design categories; (3) require prompt-injection/jailbreak defenses and auditable incident handling; (4) prohibit high-risk enabling behaviors via an agency-maintained schedule; (5) establish low-burden registration prior to public release; (6) preserve low-barrier innovation via tiering; (7) harmonize with other legal regimes.

---

## **SECTION 3. DEFINITIONS**
**[PLACEHOLDER 010: DEFINITIONS—FINAL LAWYER DRAFTING]** including at minimum:  
- “Covered System,” “LLM,” “Agent,” “Provider,” “Deployer,” “Public Release,” “Controlled Beta,” “Name Plate,” “Security Annex,” “Prompt Injection (Direct/Indirect),” “HRPB Schedule,” “Tier 1/2/3,” “Reasonable User,” and **“Material Enablement”** (defined to exclude high-level, non-operational discussion).

---

# **CLAUSE 1 — AIP: ANTHROPOMORPHIC IMPACT PREVENTION**
## **SECTION 4. AIP REQUIREMENTS**
4.1 **General rule.** A Provider shall not design, market, or operate a Covered System in a manner reasonably likely to cause a reasonable user to believe the system is a person or has real feelings/inner experience **without** clear, timely, trigger-based disclosures and safeguards required by Agency rule.

4.2 **Persona boundary compliance categories.** The Agency shall specify CFR categories requiring persona designs to include safeguards that reduce anthropomorphizing risk, including: romance/exclusivity limits, dependency-prevention patterns, vulnerable-user downshifts, and trigger-based “re-grounding” disclosures.  
**[PLACEHOLDER 020: AIP PERSONA BOUNDARY MINIMUMS]**

4.3 **Licensed Companion AI exemption (optional; narrow).** The Agency may establish a licensing program permitting relationship-oriented “companion mode” only under strict labeling, auditing, and prohibitions, and never as a waiver of HRPB prohibitions.  
**[PLACEHOLDER 021: COMPANION AI LICENSE PROGRAM AUTHORITY + LIMITS]**

---

# **CLAUSE 2 — AI NAME PLATE CLAUSE (PUBLIC DISCLOSURE + PERSONA DESIGN SPEC CATEGORIES)**
## **SECTION 5. NAME PLATE + SECURITY ANNEX**
5.1 **Public Name Plate required.** Prior to Public Release, each materially distinct model/version/mode shall publish a public, versioned Name Plate. The Name Plate must include **categories** specified by CFR, including persona design spec categories (intent, tone parameters, relational boundaries, disclosure behaviors, prohibited “social moves,” evaluation categories, change log).

5.2 **Confidential Security Annex filing.** The Provider shall file a Confidential Security Annex with the Agency for Tier 2 and Tier 3 systems (and any Agent with external-action tools), containing sensitive implementation/security details (e.g., internal enforcement mechanics, thresholds, tool wiring specifics, red-team summaries).  
- Access is restricted to an Agency-designated **Security Annex Custodian** and authorized personnel under strict handling rules.  
**[PLACEHOLDER 030: FOIA / TRADE SECRET HANDLING LANGUAGE]** *(e.g., treatment as confidential commercial information, secure storage, limited disclosure exceptions).*

5.3 **Custodian model (requested).** The Agency shall designate a Security Annex Custodian office and publish handling procedures, retention periods, and access logs.  
**[PLACEHOLDER 031: CUSTODIAN OFFICE DESIGNATION]**

---

# **CLAUSE 3 — JDC: JAILBREAK DEFENSE CLAUSE (TWO-PART)**
## **SECTION 6. JDC REQUIREMENTS**
### 6.1 **Part One: Prompt Integrity & Deviation Control**
Providers shall implement reasonable defenses against direct and indirect prompt injection that would cause:  
(a) material deviation from the Name Plate (including persona/disclosure behavior);  
(b) unauthorized tool use or external actions; or  
(c) unauthorized data access/exfiltration.

### 6.2 **Part Two: Incident Disclosure & Auditability**
When suspected injection, material deviation, or tool-chain integrity failure occurs (or cannot be ruled out), Providers shall:  
(a) provide a standardized user-facing notice specified by CFR; and  
(b) maintain auditable records sufficient for enforcement.

**[PLACEHOLDER 040: REQUIRED USER NOTICE TEXT CLASS]** (e.g., “A step omission or tool failure may have occurred…”)

*(Per your instruction, Draft 2.1 removes special “underwriting” language for civil damages and instead focuses on administrative enforceability.)*

---

# **CLAUSE 4 — HRPB: HIGH-RISK PROHIBITED BEHAVIORS (SCHEDULED LIST)**
## **SECTION 7. HRPB SCHEDULE**
7.1 **Agency-maintained schedule.** The Agency shall publish and maintain an HRPB Schedule (HRPB‑A through HRPB‑E) as a schedule to the implementing CFR Part.

7.2 **Scheduling criteria.** The Agency shall use criteria such as magnitude of harm, likelihood/ease of misuse, automation/scale, immediacy, mitigation feasibility, and incident history.  
**[PLACEHOLDER 050: SCHEDULING FACTORS TEXT]**

7.3 **HRPB categories (baseline).**  
- HRPB‑A: catastrophic harm enablement (CBRN/WMD; lethal weapons targeting; military drone lethality optimization)  
- HRPB‑B: violence and self-harm facilitation  
- HRPB‑C: cyber offense enablement  
- HRPB‑D: fraud/impersonation/deception-at-scale enablement  
- HRPB‑E: privacy invasion/coercive surveillance/sensitive data abuse

7.4 **Update process without changing statute.** Updates occur via CFR notice-and-comment; petitions allowed; de-listing requires an evidence-based Agency finding.  
**[PLACEHOLDER 051: PETITION + DE-LISTING STANDARD]**

7.5 **Advisory committee instruction (your request).** The Agency shall convene a formal advisory process to draft and periodically review HRPB items.  
**[PLACEHOLDER 052: ADVISORY COMMITTEE / FACA LANGUAGE]** (or equivalent process allowed by law)

---

# **CLAUSE 5 — ALR: AGENT/LLM REGISTRATION & LICENSING (FCC/OEM-LIKE)**
## **SECTION 8. REGISTRATION BEFORE PUBLIC RELEASE**
8.1 **Registration requirement.** No Provider shall Publicly Release a Covered System without obtaining an ALR Registration ID and displaying it in-product and in developer materials.

8.2 **Low-barrier path (Tier 1).** Tier 1 systems use self-certification filing: electronic registration + link to Name Plate + attestations. No mandatory third-party audit.

8.3 **Enhanced requirements (Tier 2–3).** Tier 2–3 systems must file the Security Annex and complete standardized evaluations specified by CFR; Tier 3 may require enhanced pre-release review steps.

8.4 **Frontier lab protections.** Internal R&D and non-public testing are allowed without ALR; ALR is required before Public Release.

8.5 **Strict Controlled Beta.** Beta is permitted only with access control, monitoring, capability gating, and beta-specific disclosures.  
**[PLACEHOLDER 060: CONTROLLED BETA LIMITS + REQUIREMENTS]**

---

# **CLAUSE 6 — JHCC: JURISDICTIONAL HARMONY & CROSS-REGIME COMPLIANCE**
## **SECTION 9. NON-PREEMPTION + CROSSWALK**
9.1 **Non-preemption.** Compliance with this Act does not preempt or replace other applicable law (civil rights, privacy, IP, defamation, election law, child protection, competition, sector regulators).

9.2 **Regulatory crosswalk duty.** Tier 2–3 Providers shall maintain a crosswalk mapping deployments to applicable regimes and produce it upon lawful request.  
**[PLACEHOLDER 070: CROSSWALK CATEGORIES]**

---

# **CLAUSE 7 — TLSC: THREE-TIER CLASSIFICATION (LOW-BARRIER INNOVATION)**
## **SECTION 10. TIERING**
10.1 The Agency shall define objective CFR criteria assigning systems to Tier 1/2/3 based on HRPB proximity testing, agentic/tool capability, and deployment scale.  
10.2 Tier 1 shall remain low-friction (fast registration, minimal paperwork).  
10.3 Tier 3 shall be subject to heightened evaluation, tool permission restrictions, and incident rigor.  
**[PLACEHOLDER 080: TIER THRESHOLDS + EXAMPLES]**

---

# **SECTION 11. AGENCY DESIGNATION (SPLIT MODEL)**
11.1 **Lead implementing office (registry + schedule administration):** Department of Commerce / NTIA.  
11.2 **AIP consumer deception enforcement:** FTC.  
11.3 **Security coordination interface:** DHS/CISA for relevant JDC elements.  
11.4 **Standards support:** NIST publishes recommended test methods (advisory unless incorporated).  
**[PLACEHOLDER 090: INTERAGENCY MOU REQUIREMENTS]**

---

# **SECTION 12. INDEPENDENT AUDITORS (USUAL REGISTRATION / ACCREDITATION PROCESS)**
12.1 The Agency shall establish an auditor accreditation/registration program for Tier 2–3 evaluations, modeled on common federal contractor/auditor qualification practices.  
12.2 **Low-barrier recommendation:** Tier 1 has **no mandatory audit**; Tier 2 may allow “audit-once, reuse reports” portability; Tier 3 requires accredited auditor involvement.  
**[PLACEHOLDER 100: AUDITOR REGISTRATION STANDARDS]**

---

# **SECTION 13. OPEN-SOURCE AND DOWNSTREAM DISTRIBUTION (OPTIONS)**
**Recommendation—choose one by counsel/committee; all preserve low-barrier innovation while limiting high-risk release:**

**Option A (lightest):** Open-source Tier 1 allowed with ALR registration + Name Plate + HRPB compliance; no Security Annex unless tool-using agent or Tier 2+.  
**Option B (balanced):** Open-source allowed, but Tier 2–3 open releases must include additional gating guidance, explicit downstream compliance notice, and Security Annex filing.  
**Option C (strict):** Tier 3 open-weight release requires enhanced review and a delayed effective date after public comment.  
**[PLACEHOLDER 110: SELECTED OPEN-SOURCE OPTION TEXT]**

---

# **SECTION 14. PAPERWORK REDUCTION + ONE-STOP PORTAL**
14.1 The Agency shall minimize duplicative filings and implement machine-readable forms.  
14.2 NTIA shall maintain a single portal for ALR filings, HRPB notices, and links to FTC/CISA reporting channels.  
**[PLACEHOLDER 120: PRA COMPLIANCE INSTRUCTIONS]**

---

# **SECTION 15. COST IMPACT, SMALL ENTITY IMPACT, AND IMPLEMENTATION REPORTING**
15.1 Within **[PLACEHOLDER 130: X MONTHS]**, the Agency shall publish an estimated compliance-cost analysis by tier and business size class (including expected hours per filing and audit costs).  
15.2 The Agency shall design Tier 1 obligations to be comparable in burden to light-touch OEM registration processes.  
15.3 Implementation report to Congress at **[PLACEHOLDER 131: 12–24 MONTHS]** after effective date.

---

# **SECTION 16. APPEALS / DUE PROCESS**
16.1 Providers may appeal: (a) tier assignment, (b) ALR denial/suspension, and (c) material HRPB applicability determinations, using standard administrative procedures.  
16.2 Final Agency action is subject to judicial review under the usual APA-style standard.  
**[PLACEHOLDER 140: APPEAL DEADLINES + STANDARDS]**

---

# **SECTION 17. CONFIDENTIALITY, SECURITY ANNEX HANDLING, AND DISCLOSURE LIMITS**
17.1 The Agency shall protect Security Annex materials consistent with applicable law and publish secure handling rules.  
17.2 Public disclosures shall avoid revealing operational details that would materially increase prompt injection risk.  
**[PLACEHOLDER 150: CONFIDENTIALITY + LIMITED DISCLOSURE EXCEPTIONS]**

---

# **SECTION 18. ENFORCEMENT; PENALTIES; INJUNCTIVE RELIEF**
18.1 Enforcement authorities: FTC (AIP), NTIA (registration/schedule administration), DHS/CISA coordination, other regulators as applicable.  
18.2 Penalties and injunctive relief for unregistered public releases and HRPB violations.  
**[PLACEHOLDER 160: CIVIL PENALTY FRAMEWORK]**  
**[PLACEHOLDER 161: INJUNCTIVE / SUSPENSION AUTHORITY]**

---

# **SECTION 19. APPROPRIATIONS / FUNDING**
**[PLACEHOLDER 170: AUTHORIZATION OF APPROPRIATIONS AMOUNTS + YEARS]** for NTIA registry operations, HRPB docketing, FTC enforcement support, CISA coordination capacity, and NIST testing guidance.

---

# **SECTION 20. EFFECTIVE DATES; PHASE-IN; GRANDFATHERING**
20.1 Phase-in dates by tier; existing deployments transition plan.  
**[PLACEHOLDER 180: EFFECTIVE DATE + PHASE-IN SCHEDULE]**

---

## Final recommendations (to guide committee/lawyer choices)
1) Keep **Tier 1** extremely light: online registration + Name Plate + HRPB compliance + basic incident contact.  
2) Use **Security Annex** for Tier 2–3 and agents with external actions; keep public Name Plate high-level.  
3) Adopt **Open-source Option B** as the best balance unless you expect heavy pushback.  
4) Ensure “Material Enablement” is tight—this is the main overbreadth/First Amendment pressure point.  

If you want, I can output this as a “clean bill PDF style” (numbered subsections, fewer headings) or as a committee discussion draft with bracketed alternatives for the open-source and companion license sections.