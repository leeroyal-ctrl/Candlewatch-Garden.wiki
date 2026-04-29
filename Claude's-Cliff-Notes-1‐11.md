# Essential Study Notes: Federal AI Product Safety Bill

## 📌 Core Purpose
Establishes a **single, nationally uniform federal product safety framework** for AI systems in interstate commerce — preempting conflicting state AI laws. Explicitly designed to fulfill the legislative recommendation called for in the **Dec. 11, 2025 Executive Order (Section 8)**.

---

## 🏗️ Structural Framework

### **Who's Covered**
- **Provider** = Manufacturer (anyone who designs, trains, licenses, updates, or places an AI system into commerce)
- **Deployer** = Distributor/remanufacturer (anyone making a Public Release)
- **Covered System** = LLMs, agentic systems, non-agentic AI, multimodal generative systems, or others designated by rule

### **Tier Classification (Risk-Based)**
| Tier | Label | Burden |
|------|-------|--------|
| 0 | De Minimis | Exempt from most obligations |
| 1 | Lower Hazard | Light-touch self-certification |
| 2 | Standard Risk | Required filings, testing, confidential safety specs |
| 3 | Higher Hazard | Enhanced pre-release review, audits |
| 4 | Exceptional Hazard | Highest obligations |

---

## 🔑 Key Obligations

1. **Manufacturer Licensing (§10):** Required before any Public Release (scaled by tier).
2. **Product Safety Label (§6):** Public, versioned document — identity, tier, safety attestation, known limitations, synthetic media logging info.
3. **Confidential Manufacturing Safety Specs (§6c):** Required for Tier 2+, agentic systems with instrumental/external-action capabilities.
4. **Pre-Market Safety Testing (§11):** Required for Tier 2+ — covers prompt injection resistance, tool-use constraints, integrity drift, shutdown capability, etc.
5. **Adverse Event Reporting (§8):** **72-hour reporting window** after actual knowledge of a serious adverse product event.
6. **POCS Compliance (§9):** Prohibited Operational Characteristics Schedule (Annex A) has force of law. Agency can add emergent hazards via interim final rule.
7. **Residual Serious Harm (§9d):** Even if not on the POCS, providers must mitigate comparable harms a reasonable manufacturer would foresee.

---

## 🎨 Synthetic Media Provisions (§12A)
- **Synthetic Media Realism Threshold** triggers logging obligations
- **Generation Event Logging:** Tamper-evident, append-only records per generation event
- **Content Identification Numbers:** Non-removable machine-readable IDs embedded in outputs
- **Verification API:** Standardized endpoint for authorized provenance checks
- **Certified Logging Service Providers:** Third parties certified by the Agency (NIST standards)

---

## 🛡️ Constitutional Firewall (§4) — CRITICAL FOR ALIGNMENT

- **Does NOT regulate:** expression, viewpoint, political speech, journalism, academic inquiry, artistic creation, religious practice
- **Only exception:** operational behavior that *materially enables conduct independently prohibited by criminal law*
- **Anti-Compelled-Distortion (§4c):** No agency may:
  - Force providers to alter outputs based on viewpoint/ideology
  - Condition licensing on embedding ideological modifications
  - Treat *absence* of viewpoint-based modifications as a defect
- **Explicitly targets** state laws that compel ideological output modification (§Finding 10)

---

## 🔧 Anti-Evasion Provisions (§3b)
- Classification based on **functional capability**, not naming/branding/architecture
- Can't dodge obligations by fragmenting across entities, subsidiaries, or release stages
- **Constructive instrumental capabilities** count (designed-to-enable, not just currently-active)

---

## 📋 Key Definitions to Track
- **Instrumental capability** = Any interaction with external resources (broad — covers APIs, tools, data feeds, etc.)
- **Core inferential model** = Weights + tokenizer + decoding only (RAG databases, search indexes explicitly excluded)
- **ACPR** = Agnostic Capability Provenance Record (tamper-evident audit trail of a system's capability state)
- **Shadow Capability Tracking System** = Continuous monitoring for emergent capability growth
- **FORGE** = Framework for Objective Rating Grouping and Evaluation (evolving safety architecture)

---

## 🎯 Alignment-Relevant Takeaways

1. **Pro-innovation framing:** Minimally burdensome, scaled to risk, preserves startup/research space
2. **Federal preemption** of state AI laws is a central goal
3. **Strong First Amendment guardrails** — designed to prevent weaponizing safety regulation for content/viewpoint control
4. **Product liability lens** (design defect, manufacturing defect) rather than content regulation lens
5. **Universal safety obligation (§5):** Applies to ALL providers regardless of tier — no Covered System may present unreasonable risk of serious harm
6. **Post-market surveillance + recall authority** built in
7. **Academic/research exemptions** from licensing (but not from hazard restrictions)