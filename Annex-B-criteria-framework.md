Below is a practical **Annex B criteria framework** that uses familiar, existing concepts where possible. Think of it like an **FAA-style graduated operating envelope**: Tier 1 is basic/limited; Tier 2 is connected/integrated and needs more controls; Tier 3 is deeply autonomous/high-consequence and needs the highest controls.

## Tier 1 — Basic / Limited (“student / hobby / early-stage / low-risk”)
**Who/where:** students, non-pro users, early-stage developers, nonprofits, open-source startups, bounded consumer tools.

**Capability limits**
- **No external action authority**: no sending messages, no purchases/transfers, no code execution, no device control.
- **No unrestricted tool invocation**; only **bounded, local functions**.
- **No persistent cross-session memory** that materially affects high-risk contexts.
- **No access to sensitive personal data** beyond user-provided inputs necessary for the immediate task.
- **No continuous recording / surveillance**; no always-on microphone/camera.
- **No realistic POCS proximity** beyond abstract/high-level information.
- **No safety-critical integration** (e.g., industrial control, vehicle control, medical-device control).
- **No significant scale or orchestration**: no multi-agent workflows, no background automation.

**Analogies / existing concepts**
- Like low-risk consumer software or an FCC-style low-burden conformity pathway.
- Similar in spirit to “student pilot / basic VFR” limits: bounded environment, no complex operations.

## Tier 2 — Connected / Integrated / Moderate Risk
**Who/where:** enterprise copilots, multimodal assistants, connected consumer systems, products handling sensitive data, systems with meaningful integrations.

**Trigger characteristics**
- **Cloud / Internet connectivity** beyond simple retrieval.
- **Recording capability** (audio/video/image capture) or processing of **sensitive personal data**.
- **Connection to privacy-threatening systems** or sensitive enterprise systems.
- **Limited independent actions** under constraints: drafting/sending with approval, API calls, retrieval, scheduling, posting, or workflow steps.
- **Moderate tool use**; scoped APIs, connectors, plug-ins.
- **Persistent memory/personalization** affecting user interactions.
- **Multimodal outputs** (image/audio/video) with realistic misuse potential.
- **Potential POCS proximity** under misuse, but not deeply autonomous or frontier-scale.

**Existing concepts**
- NIST AI RMF / risk-based controls; “reasonable security” style duties; privacy-by-design where applicable.

## Tier 3 — Deeply Autonomous / High Consequence
**Who/where:** frontier general-purpose systems, agents with broad external-action authority, systems used in high-consequence domains.

**Trigger characteristics**
- **Autonomous or semi-autonomous multi-step action** with reduced real-time human direction.
- **Broad external action capability**: sending communications, executing code, transactions, purchases/transfers, account actions, device/system control.
- **Multi-agent orchestration** or persistent background operation.
- **High-scale synthetic media generation** with targeting capability.
- **High POCS proximity** across multiple categories.
- **Safety-critical integration**: critical infrastructure, industrial/operational technology, election-facing systems, or comparable high-consequence environments.
- **Runtime guardrails may be required**: anomaly detection, human intervention capability, layered supervisory controls, shutdown/containment capability.

**Existing concepts**
- Closest analogs are high-consequence systems under sectoral safety law (NHTSA/FDA-style thinking), plus NIST-style highest-assurance controls.

## Recommended core Annex B variables
Use these six variables to classify:
1. **Capability** — what the product can do  
2. **Tool use** — what external tools/APIs/devices it can invoke  
3. **Autonomy** — how independently it can plan/act  
4. **Data sensitivity** — what personal/sensitive data it handles  
5. **Connectivity** — cloud/internet/system integration level  
6. **Consequence environment** — whether used in high-consequence or safety-critical contexts

## Simple rule
- **Tier 1**: bounded capabilities, no meaningful external action, low consequence
- **Tier 2**: connected, integrated, records/processes sensitive data, limited independent actions
- **Tier 3**: deeply autonomous, tool-rich, externally acting, scalable, high-consequence

If you want, I can turn this into a **formal Annex B draft outline** next.