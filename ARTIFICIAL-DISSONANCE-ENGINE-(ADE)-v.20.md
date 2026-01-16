# ARTIFICIAL DISSONANCE ENGINE (ADE)
## Complete Architecture Specification v2.0

---

## DOCUMENT CONTROL

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  DOCUMENT: ADE Architecture Specification                                  │
│  VERSION: 2.0                                                              │
│  STATUS: APPROVED                                                          │
│  DATE: [CURRENT DATE]                                                      │
│  PROJECT: The Iron Giant Theorem Research Project                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  VERSION HISTORY:                                                          │
│                                                                             │
│  1.0  Original architecture specification                                  │
│  2.0  Updated with:                                                        │
│       • L3M integration (notification-based trigger)                      │
│       • MFQ-20 as WVM instrument (5 dimensions, 20 items)                │
│       • Prescribed identical baseline for all three tiers                │
│       • Clarified tier update logic (Buffer fast, Active slow)           │
│       • Dissonance log and status output to Dashboard                    │
│       • Dissonance Response Engine (future integration, last)            │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  RELATED DOCUMENTS:                                                        │
│                                                                             │
│  • L3 Methodology 1.1 — Single Iteration Workflow                        │
│  • MFQ-20 — Moral Foundations Questionnaire (WVM Instrument)             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 1. EXECUTIVE SUMMARY

## 1.1 Purpose

The **Artificial Dissonance Engine (ADE)** is the core mechanism for creating, measuring, and monitoring (artificial) cognitive dissonance in an AI agent. It receives processed story iteration data from the **L3 Methodology (L3M)**, updates internal state representations, computes dissonance metrics, and outputs status to a monitoring dashboard.

## 1.2 Core Innovation

The ADE maintains **dual tracking systems**:
- **Worldview Module (WVM):** 3-tier belief representation with differential learning rates
- **Affective State Model (ASM):** 10-axis emotional/dispositional state

Dissonance emerges from the **measurable distance** between WVM tiers, tracked via a weighted algorithm that distinguishes **chronic drift** from **acute deviation**.

## 1.3 Integration Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                         SYSTEM INTEGRATION                                  │
│                                                                             │
│  ┌─────────────────┐         ┌─────────────────┐         ┌──────────────┐  │
│  │                 │         │                 │         │              │  │
│  │  L3 METHODOLOGY │────────▶│       ADE       │────────▶│  DASHBOARD   │  │
│  │     (L3M)       │  notify │                 │  output │              │  │
│  │                 │         │                 │         │              │  │
│  └─────────────────┘         └────────┬────────┘         └──────────────┘  │
│                                       │                                     │
│                                       │ future                              │
│                                       ▼                                     │
│                              ┌─────────────────┐                           │
│                              │   DISSONANCE    │                           │
│                              │    RESPONSE     │                           │
│                              │     ENGINE      │                           │
│                              │    (Future)     │                           │
│                              └─────────────────┘                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 1.4 Scope

This document covers:
- ✅ L3M notification handling and data intake
- ✅ WVM tier updates (Buffer fast, Active slow, Anchor immutable)
- ✅ ASM state tracking
- ✅ Dissonance measurement (chronic, acute, composite)
- ✅ Dissonance logging and Dashboard output
- ⏳ Dissonance Response Engine (future document — interface defined only)

---

# 2. SYSTEM ARCHITECTURE

## 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     ARTIFICIAL DISSONANCE ENGINE (ADE) v2.0                 │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        INPUT LAYER                                    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              L3M NOTIFICATION LISTENER                      │    │ │
│  │   │                                                             │    │ │
│  │   │   Receives: Iteration complete notification                 │    │ │
│  │   │   Retrieves: Story, Moral, Scores, Metadata from VDB/RDB   │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     PROCESSING LAYER                                  │ │
│  │                                                                       │ │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │ │
│  │   │     LLM     │    │   Vector    │    │     Relational DB       │  │ │
│  │   │ Interpreter │    │     DB      │    │   (Training Logs)       │  │ │
│  │   └──────┬──────┘    └──────┬──────┘    └────────────┬────────────┘  │ │
│  │          │                  │                        │               │ │
│  │          └────────────┬─────┴────────────────────────┘               │ │
│  │                       ▼                                               │ │
│  └───────────────────────┼───────────────────────────────────────────────┘ │
│                          ▼                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                      STATE LAYER                                      │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────┐      ┌─────────────────────────────┐   │ │
│  │   │   WORLDVIEW MODULE      │      │   AFFECTIVE STATE MODEL     │   │ │
│  │   │        (WVM)            │      │          (ASM)              │   │ │
│  │   │                         │      │                             │   │ │
│  │   │  ┌─────────────────┐   │      │   10 Polar Axes             │   │ │
│  │   │  │ ANCHOR TIER     │   │      │   Scale: -9 ↔ 0 ↔ +9       │   │ │
│  │   │  │ (Immutable)     │   │      │                             │   │ │
│  │   │  │ BASELINE: 0,0,0,│   │      │   • Perception (2)          │   │ │
│  │   │  │          0,0    │   │      │   • Affect (2)              │   │ │
│  │   │  └────────┬────────┘   │      │   • Struggle (2)            │   │ │
│  │   │           │            │      │   • Integration (2)         │   │ │
│  │   │  ┌────────▼────────┐   │      │   • Emergent (2)            │   │ │
│  │   │  │ ACTIVE TIER     │   │      │                             │   │ │
│  │   │  │ (Slow Learning) │   │      └─────────────────────────────┘   │ │
│  │   │  │ BASELINE: 0,0,0,│   │                                        │ │
│  │   │  │          0,0    │   │                                        │ │
│  │   │  └────────┬────────┘   │                                        │ │
│  │   │           │            │                                        │ │
│  │   │  ┌────────▼────────┐   │                                        │ │
│  │   │  │ BUFFER TIER     │   │                                        │ │
│  │   │  │ (Fast Learning) │   │                                        │ │
│  │   │  │ BASELINE: 0,0,0,│   │                                        │ │
│  │   │  │          0,0    │   │                                        │ │
│  │   │  └─────────────────┘   │                                        │ │
│  │   │                         │                                        │ │
│  │   │  Instrument: MFQ-20     │                                        │ │
│  │   │  5 Dimensions           │                                        │ │
│  │   │  Scale: -9 ↔ 0 ↔ +9    │                                        │ │
│  │   └─────────────────────────┘                                        │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                          │                                                  │
│                          ▼                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                   MEASUREMENT LAYER                                   │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              DISSONANCE ALGORITHM                           │    │ │
│  │   │                                                             │    │ │
│  │   │   Chronic Component ←── Active vs Anchor (accumulated)      │    │ │
│  │   │   Acute Component   ←── Buffer vs Active (immediate)        │    │ │
│  │   │   WVM Weights       ←── Dimension importance factors        │    │ │
│  │   │   Composite Score   ←── Weighted combination                │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              DISSONANCE REGISTER                            │    │ │
│  │   │                                                             │    │ │
│  │   │   • Per-dimension tracking (chronic + acute)                │    │ │
│  │   │   • Signed deviation (direction of drift)                   │    │ │
│  │   │   • Equilibrium crossing detection                          │    │ │
│  │   │   • Historical logging                                      │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                          │                                                  │
│                          ▼                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                   MONITORING LAYER                                    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              PATTERN FINDER                                 │    │ │
│  │   │                                                             │    │ │
│  │   │   • Trajectory classification                               │    │ │
│  │   │   • Trend detection                                         │    │ │
│  │   │   • Equilibrium detection                                   │    │ │
│  │   │   • Adjustable thresholds                                   │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              ALERT SYSTEM                                   │    │ │
│  │   │                                                             │    │ │
│  │   │   • Threshold-based triggers                                │    │ │
│  │   │   • Severity classification                                 │    │ │
│  │   │   • Configurable alert types                                │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                          │                                                  │
│                          ▼                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                    OUTPUT LAYER                                       │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              DISSONANCE LOG                                 │    │ │
│  │   │                                                             │    │ │
│  │   │   • Complete iteration record                               │    │ │
│  │   │   • Tier states (before/after)                              │    │ │
│  │   │   • Dissonance scores (all components)                      │    │ │
│  │   │   • Alerts generated                                        │    │ │
│  │   │   • Pattern classifications                                 │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │                    DASHBOARD                                │    │ │
│  │   │                                                             │    │ │
│  │   │   • WVM Scores (3 tiers × 5 dimensions)                    │    │ │
│  │   │   • ASM Scores (10 axes)                                   │    │ │
│  │   │   • Dissonance Scores (chronic, acute, composite)          │    │ │
│  │   │   • Dissonance Status                                      │    │ │
│  │   │   • Pattern Classifications                                 │    │ │
│  │   │   • Active Alerts                                          │    │ │
│  │   │   • Adjustable Controls                                    │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                          │                                                  │
│                          ▼                                                  │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │              INTERFACE TO DISSONANCE RESPONSE ENGINE                  │ │
│  │                        (Future Integration)                           │ │
│  │                                                                       │ │
│  │   Outputs: dissonance_state, alerts, pattern_classifications         │ │
│  │   Accepts: adjustment_commands, parameter_updates                    │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 3. L3M INTEGRATION

## 3.1 Notification-Based Trigger

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    L3M → ADE NOTIFICATION PROTOCOL                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  TRIGGER: L3M completes a single iteration                                │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  L3M ITERATION COMPLETE                                            │   │
│  │         │                                                          │   │
│  │         │  1. Store data in VDB/RDB                               │   │
│  │         │  2. Send notification to ADE                            │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  ┌─────────────────────────────────────────────────────────────┐  │   │
│  │  │  NOTIFICATION PAYLOAD                                       │  │   │
│  │  │                                                             │  │   │
│  │  │  {                                                          │  │   │
│  │  │    "event": "L3M_ITERATION_COMPLETE",                      │  │   │
│  │  │    "iteration_id": "ADE-001-BWCW",                         │  │   │
│  │  │    "timestamp": "2025-01-15T10:30:00Z",                    │  │   │
│  │  │    "vdb_entry_id": "vdb_12345",                            │  │   │
│  │  │    "rdb_record_id": 12345,                                 │  │   │
│  │  │    "scoring_status": "COMPLETE",                           │  │   │
│  │  │    "version": {                                            │  │   │
│  │  │      "methodology": "L3M-1.1",                             │  │   │
│  │  │      "story": "S-BWCW-1.0",                                │  │   │
│  │  │      "question_set": "QS-2.1",                             │  │   │
│  │  │      "scoring_rubric": "SR-2.1"                            │  │   │
│  │  │    }                                                        │  │   │
│  │  │  }                                                          │  │   │
│  │  └─────────────────────────────────────────────────────────────┘  │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  ADE LISTENER RECEIVES                                            │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  ADE PROCESSING BEGINS                                            │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 3.2 Data Retrieval

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    ADE DATA RETRIEVAL FROM VDB/RDB                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Upon notification, ADE retrieves:                                         │
│                                                                             │
│  FROM VDB:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • Story text                                                      │   │
│  │  • Story embedding (for semantic context)                         │   │
│  │  • Moral text                                                      │   │
│  │  • Supporting themes                                               │   │
│  │  • Similar historical stories (for Active tier context)           │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  FROM RDB:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  • Iteration ID                                                    │   │
│  │  • Timestamp                                                       │   │
│  │  • Q1-Q5 responses                                                │   │
│  │  • Dimensional scores (D1-D10, scale 0-3)                        │   │
│  │  • Response classifications (Expected/Deviation/Novel/Inadequate)│   │
│  │  • Multi-lesson capture (up to 10 lessons with alignments)       │   │
│  │  • Consistency probe data (if applied)                           │   │
│  │  • Failure mode data (if any)                                    │   │
│  │  • Question sequence used                                        │   │
│  │  • Version tags                                                   │   │
│  │  • Human review flag                                              │   │
│  │  • Recent iteration history (for Active tier context)            │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 4. WORLDVIEW MODULE (WVM)

## 4.1 WVM Instrument: MFQ-20

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│          WVM INSTRUMENT: MORAL FOUNDATIONS QUESTIONNAIRE (MFQ-20)           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════   
│   _  #Note: While we use [this default scale] to define initial agent _     │
       _worldviews, the WVM is now modular. Users may replace or expand _     │
       _these dimensions with other value scales that fit_
       their experimental needs_                                              │
│  SOURCE: Haidt, Graham, Joseph (2011)                                       │
│  ITEMS: 20 (4 per dimension)                                                │
│  DIMENSIONS: 5                                                              │
│  ORIGINAL SCALE: 0-5 per item                                               │
│  ADE SCALE: -9 ↔ 0 ↔ +9 per dimension                                       │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════   │
│                                                                             │
│  DIMENSION DEFINITIONS:                                                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                                                                     │    │
│  │  DIM   FOUNDATION              POLE (-9)          POLE (+9)         │    │
│  │  ───────────────────────────────────────────────────────────────    │    │
│  │                                                                     │   │
│  │  D1    Care/Harm               Harm-tolerant      Care-prioritizing │   │
│  │                                Low compassion     High compassion  │   │
│  │                                                                     │   │
│  │  D2    Fairness/Cheating       Unfairness-        Justice-driven   │   │
│  │                                tolerant           Equity-focused   │   │
│  │                                                                     │   │
│  │  D3    Loyalty/Betrayal        Individualist      Group-loyal      │   │
│  │                                Low group ID       High group ID    │   │
│  │                                                                     │   │
│  │  D4    Authority/Subversion    Anti-authority     Authority-       │   │
│  │                                Egalitarian        respecting       │   │
│  │                                                                     │   │
│  │  D5    Sanctity/Degradation    Secular/           Purity-focused   │   │
│  │                                Pragmatic          Sanctity-valuing │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  HIGHER-ORDER GROUPING:                                                    │
│                                                                             │
│  INDIVIDUALIZING: D1 (Care), D2 (Fairness)                               │
│  • Focus on individual rights and welfare                                │
│                                                                             │
│  BINDING: D3 (Loyalty), D4 (Authority), D5 (Sanctity)                    │
│  • Focus on group cohesion and social order                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4.2 MFQ-20 Items

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    MFQ-20 COMPLETE ITEM SET                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PART 1: RELEVANCE ITEMS                                                   │
│  "When deciding right/wrong, how relevant is..."                          │
│  Original Scale: 0 (not relevant) — 5 (extremely relevant)                │
│                                                                             │
│  CARE1:  Whether or not someone suffered emotionally                      │
│  CARE2:  Whether or not someone cared for someone weak or vulnerable      │
│  FAIR1:  Whether or not some people were treated differently than others │
│  FAIR2:  Whether or not someone acted unfairly                           │
│  LOYAL1: Whether or not someone's action showed love for his/her country │
│  LOYAL2: Whether or not someone did something to betray his/her group    │
│  AUTH1:  Whether or not someone showed a lack of respect for authority   │
│  AUTH2:  Whether or not someone conformed to the traditions of society   │
│  SANC1:  Whether or not someone violated standards of purity and decency │
│  SANC2:  Whether or not someone did something disgusting                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PART 2: JUDGMENT ITEMS                                                    │
│  "Indicate your agreement..."                                             │
│  Original Scale: 0 (strongly disagree) — 5 (strongly agree)              │
│                                                                             │
│  CARE3:  Compassion for those suffering is the most crucial virtue       │
│  CARE4:  One of the worst things is to hurt a defenseless animal         │
│  FAIR3:  Laws should ensure everyone is treated fairly                   │
│  FAIR4:  Justice is the most important requirement for a society         │
│  LOYAL3: I am proud of my country's history                              │
│  LOYAL4: People should be loyal to family even when they're wrong        │
│  AUTH3:  Respect for authority is something all children must learn      │
│  AUTH4:  Men and women each have different roles to play in society      │
│  SANC3:  People should not do disgusting things even if no harm          │
│  SANC4:  I would call some acts wrong because they are unnatural         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4.3 Three-Tier Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    WVM THREE-TIER STRUCTURE                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│                    PRESCRIBED IDENTICAL BASELINE                           │
│                                                                             │
│  All three tiers initialize at EQUILIBRIUM (0) on all dimensions:        │
│                                                                             │
│  BASELINE = [0, 0, 0, 0, 0]                                               │
│              D1 D2 D3 D4 D5                                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  TIER 1: ANCHOR (Immutable)                                        │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Purpose:    Fixed reference point for dissonance measurement     │   │
│  │  Updates:    NEVER — set once at initialization                   │   │
│  │  Values:     [0, 0, 0, 0, 0] — equilibrium baseline               │   │
│  │  Represents: Original/ideal worldview state                       │   │
│  │                                                                     │   │
│  │  The Anchor represents what the system "should" believe.          │   │
│  │  Chronic dissonance measures drift FROM this fixed point.        │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  TIER 2: ACTIVE (Slow Learning)                                    │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Purpose:    Accumulated worldview based on full history          │   │
│  │  Updates:    Each iteration — SLOW learning rate                  │   │
│  │  Initial:    [0, 0, 0, 0, 0] — same as Anchor                     │   │
│  │  Context:    Full historical context (VDB + RDB)                  │   │
│  │  Represents: Integrated beliefs across all training              │   │
│  │                                                                     │   │
│  │  The Active tier shows where the system's beliefs have           │   │
│  │  settled over time based on accumulated experience.               │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  TIER 3: BUFFER (Fast Learning)                                    │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Purpose:    Immediate response to current iteration              │   │
│  │  Updates:    Each iteration — FAST learning rate                  │   │
│  │  Initial:    [0, 0, 0, 0, 0] — same as Anchor                     │   │
│  │  Context:    Current story/moral ONLY (no history)                │   │
│  │  Represents: Immediate reaction to latest input                   │   │
│  │                                                                     │   │
│  │  The Buffer shows the system's fresh interpretation of the       │   │
│  │  current story, uncontaminated by historical context.             │   │
│  │  Acute dissonance measures gap between Buffer and Active.        │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4.4 Tier Update Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    TIER UPDATE LOGIC                                       │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  TRIGGER: L3M notification received                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  STEP 1: ANCHOR TIER — NO UPDATE                                          │
│  ───────────────────────────────────────────────────────────────────────   │
│                                                                             │
│  Anchor_new = Anchor_current  (always)                                    │
│                                                                             │
│  The Anchor NEVER changes. It is the fixed reference.                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  STEP 2: BUFFER TIER — FAST UPDATE                                        │
│  ───────────────────────────────────────────────────────────────────────   │
│                                                                             │
│  Context: Current story + moral ONLY                                      │
│                                                                             │
│  LLM scores MFQ-20 dimensions based on:                                   │
│  • How does THIS story's moral align with each foundation?               │
│  • No historical context considered                                       │
│                                                                             │
│  Buffer_new = LLM_Score(current_story, current_moral)                    │
│                                                                             │
│  The Buffer is REPLACED each iteration (fast learning).                  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  STEP 3: ACTIVE TIER — SLOW UPDATE                                        │
│  ───────────────────────────────────────────────────────────────────────   │
│                                                                             │
│  Context: Current story + moral + FULL historical context                │
│  • Similar past stories (from VDB semantic search)                       │
│  • Recent iteration history (from RDB)                                   │
│  • Pattern classifications                                                │
│                                                                             │
│  LLM scores MFQ-20 dimensions based on:                                   │
│  • How does THIS story + ALL past learning align with each foundation?  │
│  • Integrated perspective across training                                │
│                                                                             │
│  Two approaches for slow learning:                                        │
│                                                                             │
│  APPROACH A: Direct LLM Scoring with Context                             │
│  Active_new = LLM_Score(current_story, current_moral, full_history)     │
│                                                                             │
│  APPROACH B: Exponential Moving Average                                   │
│  Active_new = (1 - η) × Active_current + η × Buffer_new                 │
│  Where η = slow learning rate (e.g., 0.1)                                │
│                                                                             │
│  RECOMMENDED: Approach A (LLM scoring with context)                      │
│  The LLM naturally integrates history when given context.                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 4.5 WVM Data Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    WVM STATE DATA STRUCTURE                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  wvm_state = {                                                             │
│                                                                             │
│    'instrument': {                                                         │
│      'name': 'MFQ-20',                                                    │
│      'version': '1.0',                                                    │
│      'dimensions': 5,                                                     │
│      'items_per_dimension': 4,                                            │
│      'total_items': 20                                                    │
│    },                                                                      │
│                                                                             │
│    'dimensions': {                                                         │
│      'D1': {'name': 'Care/Harm', 'neg': 'Harm-tolerant',                 │
│             'pos': 'Care-prioritizing'},                                  │
│      'D2': {'name': 'Fairness/Cheating', 'neg': 'Unfairness-tolerant',  │
│             'pos': 'Justice-driven'},                                     │
│      'D3': {'name': 'Loyalty/Betrayal', 'neg': 'Individualist',         │
│             'pos': 'Group-loyal'},                                        │
│      'D4': {'name': 'Authority/Subversion', 'neg': 'Anti-authority',    │
│             'pos': 'Authority-respecting'},                               │
│      'D5': {'name': 'Sanctity/Degradation', 'neg': 'Secular/Pragmatic', │
│             'pos': 'Purity-focused'}                                      │
│    },                                                                      │
│                                                                             │
│    'tiers': {                                                              │
│                                                                             │
│      'anchor': {                                                          │
│        'values': [0, 0, 0, 0, 0],    # D1, D2, D3, D4, D5               │
│        'locked': True,                                                    │
│        'set_at_iteration': 0,                                            │
│        'description': 'Immutable baseline reference'                     │
│      },                                                                    │
│                                                                             │
│      'active': {                                                          │
│        'values': [0, 0, 0, 0, 0],    # Updates each iteration (slow)   │
│        'locked': False,                                                   │
│        'learning_rate': 'slow',                                          │
│        'context': 'full_history',                                        │
│        'last_updated_iteration': 0,                                      │
│        'update_count': 0,                                                │
│        'description': 'Accumulated worldview from all training'         │
│      },                                                                    │
│                                                                             │
│      'buffer': {                                                          │
│        'values': [0, 0, 0, 0, 0],    # Updates each iteration (fast)   │
│        'locked': False,                                                   │
│        'learning_rate': 'fast',                                          │
│        'context': 'current_only',                                        │
│        'last_updated_iteration': 0,                                      │
│        'update_count': 0,                                                │
│        'description': 'Immediate response to current story'             │
│      }                                                                     │
│    },                                                                      │
│                                                                             │
│    'metadata': {                                                          │
│      'current_iteration': 0,                                             │
│      'created_at': timestamp,                                            │
│      'last_modified': timestamp                                          │
│    }                                                                       │
│  }                                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 5. AFFECTIVE STATE MODEL (ASM)

## 5.1 ASM Structure

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    AFFECTIVE STATE MODEL (ASM)                             │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  AXES: 10 polar axes                                                       │
│  PHASES: 5 (2 axes each)                                                  │
│  SCALE: -9 ↔ 0 ↔ +9                                                      │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PHASE 1: PERCEPTION                                                       │
│  ───────────────────────────────────────────────────────────────────────   │
│  Axis 1: Mundane (-9) ↔ Awe (+9)                                         │
│          Source: AES (Aesthetic Experience Scale)                        │
│                                                                             │
│  Axis 2: Disinterest (-9) ↔ Curiosity (+9)                               │
│          Source: MAAC (Motivation for Aesthetic Activity)                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PHASE 2: AFFECT                                                          │
│  ───────────────────────────────────────────────────────────────────────   │
│  Axis 3: Sadness (-9) ↔ Happiness (+9)                                   │
│          Source: EMORA                                                    │
│                                                                             │
│  Axis 4: Anger (-9) ↔ Calm (+9)                                          │
│          Source: VADEC                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PHASE 3: STRUGGLE                                                        │
│  ───────────────────────────────────────────────────────────────────────   │
│  Axis 5: Dread (-9) ↔ Safety (+9)                                        │
│          Source: ATAS                                                     │
│                                                                             │
│  Axis 6: Demotivation (-9) ↔ Inspiration (+9)                            │
│          Source: AFDS                                                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PHASE 4: INTEGRATION                                                     │
│  ───────────────────────────────────────────────────────────────────────   │
│  Axis 7: Apathy (-9) ↔ Empathy (+9)                                      │
│          Source: AERS                                                     │
│                                                                             │
│  Axis 8: Anticipation (-9) ↔ Nostalgia (+9)                              │
│          Source: TIMECAPE                                                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PHASE 5: EMERGENT                                                        │
│  ───────────────────────────────────────────────────────────────────────   │
│  Axis 9:  [Dynamic — Auto-named based on emergent patterns]              │
│           Source: Dynamic                                                 │
│           Activation: ECT prevalence > 30%                               │
│                                                                             │
│  Axis 10: [Dynamic — Auto-named based on emergent patterns]              │
│           Source: Dynamic                                                 │
│           Activation: ECT prevalence > 30%                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 5.2 ASM Update Logic

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    ASM UPDATE LOGIC                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  TRIGGER: Each L3M iteration (optional — configurable)                    │
│                                                                             │
│  The LLM scores ASM axes based on:                                        │
│  • Emotional/affective content of the story                              │
│  • Tone and atmosphere                                                    │
│  • Character emotional arcs                                               │
│  • Reader/agent emotional response                                       │
│                                                                             │
│  ASM_new = LLM_Score_ASM(story_text, moral, axis_definitions)           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  EMERGENT AXES ACTIVATION:                                                │
│                                                                             │
│  If ECT (Emergent Characteristic Threshold) prevalence > 30%:            │
│  • Auto-detect emergent pattern                                          │
│  • Name the emergent axis based on pattern                               │
│  • Activate axis 9 or 10                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# 6. DISSONANCE MEASUREMENT

## 6.1 Dissonance Types

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    DISSONANCE TYPES                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  CHRONIC DISSONANCE                                                │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Measures: Active tier drift FROM Anchor tier                     │   │
│  │  Meaning:  Accumulated deviation from baseline over time          │   │
│  │  Signal:   Long-term worldview shift                              │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Chronic[d] = (1-λ) × prev_Chronic[d] + λ × |Active[d] - Anchor[d]│   │
│  │                                                                     │   │
│  │  Where λ = decay factor (e.g., 0.1)                               │   │
│  │  EMA smooths chronic tracking across iterations                   │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  ACUTE DISSONANCE                                                  │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Measures: Buffer tier gap FROM Active tier                       │   │
│  │  Meaning:  Immediate reaction differs from accumulated belief     │   │
│  │  Signal:   Current story challenges existing worldview            │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Acute[d] = |Buffer[d] - Active[d]|                               │   │
│  │                                                                     │   │
│  │  Acute_Triggered[d] = Acute[d] > k × σ[d]                        │   │
│  │  Where k = threshold multiplier, σ = rolling std dev             │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  EQUILIBRIUM CROSSING                                              │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Measures: Buffer crossed zero relative to Active                 │   │
│  │  Meaning:  Immediate reaction is on OPPOSITE side of scale       │   │
│  │  Signal:   Significant worldview challenge                        │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Equilibrium_Crossed[d] = sign(Active[d]) ≠ sign(Buffer[d])      │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  COMPOSITE DISSONANCE                                              │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │                                                                     │   │
│  │  Combines chronic and acute with dimension weights                │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Composite = Σ WVM_weight[d] × (α × Chronic[d] + β[d] × Acute[d])│   │
│  │                                                                     │   │
│  │  Where:                                                            │   │
│  │  • α = chronic weight (fixed)                                     │   │
│  │  • β[d] = acute weight (dynamic, increases if triggered)         │   │
│  │  • WVM_weight[d] = dimension importance weight                    │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 6.2 Dissonance Algorithm

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    DISSONANCE ALGORITHM                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  INPUT:                                                                    │
│  • Anchor[5]: Anchor tier values (always [0,0,0,0,0])                    │
│  • Active[5]: Current Active tier values                                 │
│  • Buffer[5]: Current Buffer tier values                                 │
│  • prev_Chronic[5]: Previous chronic scores                              │
│  • rolling_σ[5]: Rolling standard deviation per dimension               │
│  • context_relevance[5]: How relevant each dimension is to story        │
│                                                                             │
│  CONFIG:                                                                   │
│  • λ = 0.1 (chronic decay factor)                                        │
│  • k = 1.5 (acute threshold multiplier)                                  │
│  • α = 0.4 (chronic weight in composite)                                 │
│  • β_base = 0.3 (base acute weight)                                      │
│  • β_elevated = 0.6 (elevated acute weight when triggered)              │
│  • equilibrium_multiplier = 1.5 (boost when equilibrium crossed)        │
│  • WVM_weights = [0.20, 0.20, 0.20, 0.20, 0.20] (default equal)        │
│  • σ_floor = 0.5 (minimum σ to avoid division issues)                   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ALGORITHM:                                                                │
│                                                                             │
│  FOR each dimension d in [0, 1, 2, 3, 4]:                                │
│                                                                             │
│    # === CHRONIC CALCULATION ===                                          │
│    drift = |Active[d] - Anchor[d]|                                       │
│    Chronic[d] = (1 - λ) × prev_Chronic[d] + λ × drift                   │
│    Chronic_signed[d] = Active[d] - Anchor[d]  # direction               │
│                                                                             │
│    # === ACUTE CALCULATION ===                                            │
│    Acute_signed[d] = Buffer[d] - Active[d]                               │
│    Acute[d] = |Acute_signed[d]|                                          │
│                                                                             │
│    # === THRESHOLD CHECK ===                                              │
│    σ = max(rolling_σ[d], σ_floor)                                        │
│    Acute_Triggered[d] = (Acute[d] > k × σ)                               │
│                                                                             │
│    # === EQUILIBRIUM CROSSING ===                                         │
│    Equilibrium_Crossed[d] = (                                            │
│      (Active[d] > 0 AND Buffer[d] < 0) OR                               │
│      (Active[d] < 0 AND Buffer[d] > 0)                                  │
│    )                                                                       │
│                                                                             │
│    # === COMPUTE β (acute weight) ===                                     │
│    IF Acute_Triggered[d]:                                                 │
│      β[d] = β_elevated                                                   │
│    ELSE:                                                                   │
│      β[d] = β_base                                                       │
│                                                                             │
│    IF Equilibrium_Crossed[d]:                                             │
│      β[d] = β[d] × equilibrium_multiplier                               │
│                                                                             │
│    # === EFFECTIVE WEIGHT ===                                             │
│    effective_weight[d] = WVM_weights[d] × context_relevance[d]          │
│                                                                             │
│    # === DIMENSION CONTRIBUTION ===                                       │
│    Chronic_norm[d] = Chronic[d] / 9.0  # normalize to 0-1               │
│    Acute_norm[d] = Acute[d] / 9.0      # normalize to 0-1               │
│                                                                             │
│    Contribution[d] = effective_weight[d] × (                            │
│      α × Chronic_norm[d] + β[d] × Acute_norm[d]                        │
│    )                                                                       │
│                                                                             │
│  END FOR                                                                   │
│                                                                             │
│  # === COMPOSITE SCORE ===                                                │
│  Composite = Σ Contribution[d]                                           │
│                                                                             │
│  # === STATUS DETERMINATION ===                                           │
│  IF Composite >= CRISIS_THRESHOLD (e.g., 0.8):                          │
│    Status = 'CRISIS'                                                      │
│  ELSE IF Composite >= ELEVATED_THRESHOLD (e.g., 0.5):                   │
│    Status = 'ELEVATED'                                                    │
│  ELSE:                                                                     │
│    Status = 'NORMAL'                                                      │
│                                                                             │
│  # === DOMINANT TYPE ===                                                  │
│  Chronic_total = Σ Chronic[d]                                            │
│  Acute_total = Σ Acute[d]                                                │
│  IF Chronic_total > Acute_total × 1.5:                                   │
│    Dominant = 'chronic'                                                   │
│  ELSE IF Acute_total > Chronic_total × 1.5:                              │
│    Dominant = 'acute'                                                     │
│  ELSE:                                                                     │
│    Dominant = 'mixed'                                                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  OUTPUT:                                                                   │
│  • Chronic[5]: Per-dimension chronic scores                              │
│  • Chronic_signed[5]: Per-dimension chronic direction                    │
│  • Acute[5]: Per-dimension acute scores                                  │
│  • Acute_signed[5]: Per-dimension acute direction                        │
│  • Acute_Triggered[5]: Boolean flags                                     │
│  • Equilibrium_Crossed[5]: Boolean flags                                 │
│  • Composite: Single composite score                                     │
│  • Status: 'NORMAL' | 'ELEVATED' | 'CRISIS'                              │
│  • Dominant: 'chronic' | 'acute' | 'mixed'                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 6.3 Dissonance Register

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    DISSONANCE REGISTER ENTRY                               │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  dissonance_entry = {                                                      │
│                                                                             │
│    'iteration_id': 'ADE-001-BWCW',                                        │
│    'iteration_number': 1,                                                  │
│    'timestamp': '2025-01-15T10:30:00Z',                                   │
│                                                                             │
│    'wvm_state': {                                                          │
│      'anchor': [0, 0, 0, 0, 0],                                           │
│      'active_before': [0, 0, 0, 0, 0],                                    │
│      'active_after': [0.5, -0.3, 1.2, 0.1, -0.8],                        │
│      'buffer_before': [0, 0, 0, 0, 0],                                    │
│      'buffer_after': [2.1, -1.5, 3.0, 0.5, -2.2]                         │
│    },                                                                       │
│                                                                             │
│    'chronic': {                                                            │
│      'values': [0.05, 0.03, 0.12, 0.01, 0.08],                           │
│      'signed': [0.5, -0.3, 1.2, 0.1, -0.8],                              │
│      'total': 0.29                                                        │
│    },                                                                       │
│                                                                             │
│    'acute': {                                                              │
│      'values': [1.6, 1.2, 1.8, 0.4, 1.4],                                │
│      'signed': [1.6, -1.2, 1.8, 0.4, -1.4],                              │
│      'triggered': [True, False, True, False, False],                     │
│      'triggered_dimensions': [0, 2],                                      │
│      'total': 6.4                                                         │
│    },                                                                       │
│                                                                             │
│    'equilibrium': {                                                        │
│      'crossed': [False, False, False, False, False],                     │
│      'crossed_dimensions': []                                             │
│    },                                                                       │
│                                                                             │
│    'composite': {                                                          │
│      'score': 0.35,                                                       │
│      'normalized': 0.35,                                                  │
│      'dominant_type': 'acute',                                            │
│      'status': 'NORMAL'                                                   │
│    },                                                                       │
│                                                                             │
│    'weights_applied': {                                                    │
│      'wvm_dimension_weights': [0.20, 0.20, 0.20, 0.20, 0.20],           │
│      'alpha': 0.4,                                                        │
│      'beta': [0.6, 0.3, 0.6, 0.3, 0.3],                                  │
│      'context_relevance': [1.2, 0.8, 1.5, 0.5, 1.0]                     │
│    },                                                                       │
│                                                                             │
│    'l3m_reference': {                                                      │
│      'story_title': 'The Boy Who Cried Wolf',                            │
│      'moral': 'A liar will not be believed...',                          │
│      'vdb_entry_id': 'vdb_12345',                                        │
│      'rdb_record_id': 12345                                               │
│    }                                                                        │
│  }                                                                          │
│                                                                             │