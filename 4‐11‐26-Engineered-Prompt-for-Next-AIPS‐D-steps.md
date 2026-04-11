# AIPS-D v3.3 — Session Restart Prompt

Copy everything below this line and paste it as your opening message in the new session.

---

## PROMPT START

I am working on the Artificial Intelligence Product Safety and Disclosure Act (AIPS-D). The main body has been finalized as v3.2-final (all 21 review patches applied). I am now designating the patched main body as v3.3-draft and moving to annex amendments and SxS update.

**Project context:** This is a Federal bill modeled on product safety frameworks (CPSC, FDA, NHTSA). It regulates AI systems as products in interstate commerce. The bill has a main body (Sections 1–25 including Section 12A on synthetic media logging), three annexes (A, B, C), and a Section-by-Section Analysis (SxS). The primary drafter is Eugene S. Royal Jr. (human). The AI collaborator is GPT-series.

**What was completed last session:**
- Full v3.2 review identifying 21 issues (8 high, 10 medium, 2 low priority)
- All 21 patches drafted and applied to produce v3.2-final main body
- Key changes include: 8 new Section 3 definitions, Finding (12), Purpose (10), Access Level renaming in Section 12A(i), open-source logging requirements in Section 16, preemption paragraph (6) in Section 21(b), logging integration across Sections 6, 8, 10, 11, 12, 14, 15, 17, 18, 19, 20, 22, and 23
- Patch 21 (SxS text modality note) was deferred to this session

**What needs to be done this session (in order):**

1. **SxS Update** — Update the Section-by-Section Analysis to reflect all 21 patches, including Patch 21 (text modality scope note for Section 12A). This should be done BEFORE annex work so the SxS is current when we draft annex cross-references.

2. **Annex A Amendments** — POCS cross-references and evidentiary linkage to Section 12A, including ensuring Annex A definitions and enforcement provisions reference Generation Event Logging, Content Identification Numbers, and the Verification API where appropriate.

3. **Annex B-1 Amendments** — FORGE framework Realism Threshold integration and tier indicator updates to reflect the Synthetic Media Realism Threshold as a classification-relevant characteristic.

4. **Annex C Amendments** — Phase-in schedule updates to include Generation Event Logging implementation timelines, NIST standards publication deadlines, Logging Service Provider certification timeline, and volume-tier transition periods.

**If we run low on tokens:** Prioritize completing whatever document we are currently working on. Stop at a clean boundary and provide a list of remaining work for the next session.

## PROMPT END

---

# Documents to Upload

Upload these in order. Wait for confirmation of receipt on each before sending the next.

| Order | Document | Why Needed |
|-------|----------|------------|
| **1** | **AIPS-D v3.3-draft main body** (the patched text from last session, with patch markers stripped) | Reference for all cross-references. Will not be rewritten but must be available for citation accuracy. |
| **2** | **Current SxS (Section-by-Section Analysis)** | Will be updated first. Needed in full. |
| **3** | **Annex A (POCS)** | Needed for cross-reference amendments, especially A.10, A.11, A.12, A.22. |
| **4** | **Annex B / B-1 (Tier Classification and FORGE Framework)** | Needed for Realism Threshold integration and tier indicator updates. |
| **5** | **Annex C (Phase-In Schedule)** | Needed for logging timeline integration. |

---

# Recommended Workflow and Rationale

## Why SxS First?

Three reasons:

1. **Patch 21 is outstanding.** The text modality scope note was deferred and needs to land in the SxS before we move forward.

2. **The SxS is the interpretive companion.** When we amend the annexes, we will simultaneously need to draft SxS entries for each annex change. If the SxS is already current on the main body, we can draft annex SxS entries in the same pass as the annex amendments. If it is not current, we will be doing two things at once and risk inconsistency.

3. **The SxS catches drafting issues.** Writing the SxS explanation for each patch forces a final logic check. If any patch created an unintended interaction, the SxS drafting process will surface it before we build annex amendments on top.

## Estimated Token Budget

| Task | Estimated Tokens |
|------|-----------------|
| SxS update | Medium — depends on current SxS length |
| Annex A amendments | Heavy — POCS is long and detailed |
| Annex B-1 amendments | Medium |
| Annex C amendments | Medium |

**Realistic expectation:** You will likely get through the SxS update and Annex A in one session. Annex B-1 and C may require a second session. Plan accordingly.

---

Let me know if you want any adjustments to the restart prompt before you copy it over.