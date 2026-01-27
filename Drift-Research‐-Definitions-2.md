Below is a **clear, governance‑grade comparison table** showing **how organizations operating at or near frontier thresholds define “AI drift.”**  
Important: there is **no single canonical definition**—each regime emphasizes *different drift vectors* based on its risk model.

---

## What “AI drift” means (baseline)

**AI drift = material change in an AI system’s behavior, risk profile, or performance over time, without an explicit, approved re‑training or re‑certification event.**

Drift can be caused by:
- Model updates
- Tool or data changes
- User behavior shifts
- Agent learning or memory
- Environment changes

---

## AI Drift Definitions by Frontier‑Threshold Regime

| Regime / Company Type | Term Used | What Counts as Drift | Primary Concern | Governance Trigger |
|----------------------|----------|----------------------|-----------------|-------------------|
| **US (NIST / EO 14110)** | *Model or Performance Drift* | Change in outputs, misuse risk, or eval scores post‑deployment | Safety + national security | Re‑evaluation, reporting |
| **EU (AI Act – GPAI)** | *Performance Degradation / Behavioral Change* | Any material change affecting risk classification or downstream use | Systemic societal harm | Updated risk assessment |
| **UK (AI Safety Institute)** | *Capability Emergence / Regression* | New or worsened capabilities vs prior safety case | Catastrophic risk | Re‑review before scale |
| **China (CAC)** | *Algorithm Change* | Any update affecting content control or public influence | Information security | Mandatory refiling |
| **Canada (AIDA)** | *Material Change* | Change increasing likelihood or severity of harm | Consumer & civil harm | Updated impact assessment |
| **Frontier Labs (OpenAI, Anthropic, etc.)** | *Safety Drift* | Divergence from approved safety envelope | Loss of alignment | Release gating |
| **Scale AI / Evaluators** | *Eval Drift* | Degradation or movement in benchmark results | Undetected failure modes | Re‑red‑team |
| **Enterprise Deployers** | *Operational Drift* | Change in task distribution or user intent | Business & compliance risk | Monitoring alerts |

---

## Drift Dimensions (common across regimes)

| Drift Dimension | Example |
|----------------|--------|
| **Capability drift** | Model gains stronger reasoning or autonomy |
| **Behavioral drift** | Tone, refusal patterns, or safety boundaries shift |
| **Risk drift** | Misuse becomes easier or more effective |
| **Data drift** | Inputs differ from training distribution |
| **Tool drift** | New APIs or tools alter model impact |
| **Policy drift** | Model no longer adheres to updated rules |
| **Agent drift** | Long‑term memory or planning changes behavior |

---

## Key differences across frontier regimes

### US & EU
- Focus on **measurable performance or risk change**
- Drift is tied to **obligations to reassess**

### UK
- Focus on **emergent capability**
- Drift = *anything that invalidates the safety case*

### China
- Drift = **any algorithmic change**
- Very low tolerance for unreported updates

### Frontier labs (internal)
- Drift is **defined relative to an internal “safety envelope”**
- Often stricter than law

---

## Why this matters for frontier compliance

> **Most regulatory violations do not come from bad initial models — they come from unmanaged drift.**

Frontier labs increasingly treat:
- Drift detection
- Drift classification
- Drift response

as **first‑class safety systems**.

---

## Governance‑Agent translation (practical)

A Governance Agent should:
1. Maintain a **baseline safety envelope**
2. Continuously monitor **capability + behavior signals**
3. Classify drift type
4. Trigger:
   - Re‑eval
   - Red teaming
   - Reporting
   - Rollback or gating

---

## One‑sentence takeaway

> **“AI drift” is defined differently across frontier regimes, but universally means unapproved change that alters risk — and it is one of the primary triggers for re‑evaluation and regulatory action.**

If you want, I can:
- Build a **drift taxonomy for agents**
- Map **drift types → regulatory actions**
- Design an **automated drift‑detection pipeline**

Just say the word.