 # Dissonance Response Engine (DRE) — Summary

The Dissonance Response Engine (DRE) is the third and final component of the DARA architecture, responsible for resolving cognitive dissonance detected by the Agent Dissonance Engine (ADE).

When a DARA agent encounters information that conflicts with its existing worldview, the DRE activates. The **Pattern Finder** monitors dissonance patterns across the Worldview Module (WVM) and Affective State Model (ASM), triggering alerts when resolution is needed. The **Problem Solving Module** then generates up to 10 candidate solutions, ranging from assimilation (accepting new information) to rejection (defending existing beliefs).

A key innovation is the **Uncertain Input Classification** system, which allows agents to flag inputs as either **Novel Learning** ("I may need to update my beliefs") or **Possible Deception** ("the source may be untrustworthy") — both continuing processing while adjusting credibility weights.

Each solution carries a **DR Factor** (Dissonance Reduction Factor) calibrated through human review. Selected solutions generate **Self-Learned Lessons** that feed back into the L3M pipeline, requiring written rationales (10-200 words) to justify any score changes.

Extensive **anti-gaming safeguards** prevent agents from exploiting avoidance mechanisms, including usage caps, cooldown periods, and the **Agent Trust Score** system that tracks good-faith processing over time.
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                                                                             │
│                    ██████╗ ██████╗ ███████╗                                │
│                    ██╔══██╗██╔══██╗██╔════╝                                │
│                    ██║  ██║██████╔╝█████╗                                  │
│                    ██║  ██║██╔══██╗██╔══╝                                  │
│                    ██████╔╝██║  ██║███████╗                                │
│                    ╚═════╝ ╚═╝  ╚═╝╚══════╝                                │
│                                                                             │
│                    DISSONANCE RESPONSE ENGINE                              │
│                    Architecture Specification v1.0                         │
│                                                                             │
│                    DARA Project Component                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

══════════════════════════════════════════════════════════════════════════════
                              TABLE OF CONTENTS
══════════════════════════════════════════════════════════════════════════════

  1.  OVERVIEW & POSITION IN DARA PIPELINE
  2.  DRE INPUT CONTRACT
  3.  DRE COMPONENTS
      3.1  Pattern Finder
      3.2  Problem Solving Module
      3.3  Solution Selection Engine
      3.4  Self-Learned Lesson Generator
      3.5  Anti-Gaming Safeguards
      3.6  Paradox Classification Gate
      3.7  Deception Determination Gate
      3.8  Uncertain Input Classification (NLR/PDT)
  4.  AGENT TRUST SCORE (ATS)
  5.  PENALTY FRAMEWORK
  6.  DRE OUTPUT CONTRACT
  7.  DRE OPERATIONAL MODES
  8.  DATA FLOW SUMMARY
  9.  COMPLETE SCHEMAS

══════════════════════════════════════════════════════════════════════════════
                 SECTION 1: OVERVIEW & POSITION IN DARA PIPELINE
══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1.1 PURPOSE                                                               │
│                                                                             │
│  The Dissonance Response Engine (DRE) is the third and final sequential   │
│  component of the DARA architecture. It receives dissonance events from   │
│  the Agent Dissonance Engine (ADE), generates resolution strategies,      │
│  and produces self-learned lessons that feed back into the L3M pipeline.  │
│                                                                             │
│  The DRE closes the learning loop, enabling DARA agents to not only       │
│  detect worldview conflicts but actively resolve them through             │
│  programmable, auditable mechanisms.                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1.2 POSITION IN PIPELINE                                                  │
│                                                                             │
│  ┌─────────┐     ┌─────────┐     ┌─────────────────────┐     ┌─────────┐  │
│  │         │     │         │     │                     │     │         │  │
│  │   L3M   │────►│   ADE   │────►│  DISSONANCE         │────►│   DRE   │  │
│  │         │     │         │     │  REGISTER           │     │         │  │
│  │         │     │         │     │  (VDB + RDB)        │     │         │  │
│  └─────────┘     └─────────┘     └─────────────────────┘     └────┬────┘  │
│       ▲                                                           │        │
│       │                                                           │        │
│       │              SELF-LEARNED LESSON                          │        │
│       └───────────────────────────────────────────────────────────┘        │
│                                                                             │
│  FEEDBACK LOOP: DRE generates self-learned lessons that re-enter L3M     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1.3 DUAL-MODEL ARCHITECTURE                                               │
│                                                                             │
│  DRE monitors and responds to dissonance across TWO agent state models:   │
│                                                                             │
│  ┌─────────────────────────────────┐  ┌─────────────────────────────────┐  │
│  │  WVM (Worldview Module)         │  │  ASM (Affective State Model)    │  │
│  │                                 │  │                                 │  │
│  │  • 5 MFQ-20 dimensions          │  │  • 10 polar axes (5 phases)     │  │
│  │  • 3 tiers:                     │  │  • 8 fixed + 2 emergent         │  │
│  │    - Anchor (immutable)         │  │  • Scale: -9 ↔ 0 ↔ +9          │  │
│  │    - Active (slow learning)     │  │  • Single state (per iteration) │  │
│  │    - Buffer (fast learning)     │  │                                 │  │
│  │  • Scale: -9 ↔ 0 ↔ +9          │  │                                 │  │
│  └─────────────────────────────────┘  └─────────────────────────────────┘  │
│                                                                             │
│  INTERACTION: WVM dissonance events trigger ASM affective responses       │
│               ASM state may influence resolution strategy selection        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  1.4 TIER ACCESS RULES                                                     │
│                                                                             │
│  ┌─────────────┬─────────────────────────────────────┬───────────────────┐ │
│  │ TIER        │ DATA ACCESS                         │ WRITE ACCESS      │ │
│  ├─────────────┼─────────────────────────────────────┼───────────────────┤ │
│  │ Anchor      │ Consult only                        │ NO (immutable)    │ │
│  │             │ Represents ground truth             │                   │ │
│  ├─────────────┼─────────────────────────────────────┼───────────────────┤ │
│  │ Active      │ Full history + recent iterations    │ YES (via rescore) │ │
│  │             │ Then rescores the scale             │                   │ │
│  ├─────────────┼─────────────────────────────────────┼───────────────────┤ │
│  │ Buffer      │ Most recent iteration only +        │ YES (via rescore) │ │
│  │             │ dissonance % change log             │                   │ │
│  └─────────────┴─────────────────────────────────────┴───────────────────┘ │
│                                                                             │
│  PRINCIPLE: Anchor tier is IMMUTABLE TRUTH. DRE can consult but never    │
│             modify Anchor values.                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

══════════════════════════════════════════════════════════════════════════════
                        SECTION 2: DRE INPUT CONTRACT
══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  2.1 SOURCE                                                                │
│                                                                             │
│  DRE receives input from the DISSONANCE REGISTER (VDB + RDB)              │
│  Each iteration generates a complete dissonance_entry record              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  2.2 DISSONANCE TYPES                                                      │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  CHRONIC DISSONANCE                                                │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │  Measures: Active tier drift FROM Anchor tier                     │   │
│  │  Meaning:  Accumulated deviation from baseline over time          │   │
│  │  Signal:   Long-term worldview shift                              │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Chronic[d] = (1-λ) × prev_Chronic[d] + λ × |Active[d] - Anchor[d]│   │
│  │  Where λ = 0.1 (decay factor)                                     │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  ACUTE DISSONANCE                                                  │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
│  │  Measures: Buffer tier gap FROM Active tier                       │   │
│  │  Meaning:  Immediate reaction differs from accumulated belief     │   │
│  │  Signal:   Current story challenges existing worldview            │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Acute[d] = |Buffer[d] - Active[d]|                               │   │
│  │  Acute_Triggered[d] = Acute[d] > k × σ[d]                        │   │
│  │  Where k = 1.5 (threshold multiplier)                             │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  EQUILIBRIUM CROSSING                                              │   │
│  │  ─────────────────────────────────────────────────────────────     │   │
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
│  │  Combines chronic and acute with dimension weights                │   │
│  │                                                                     │   │
│  │  Formula:                                                          │   │
│  │  Composite = Σ WVM_weight[d] × (α × Chronic[d] + β[d] × Acute[d])│   │
│  │                                                                     │   │
│  │  Where:                                                            │   │
│  │  • α = 0.4 (chronic weight)                                       │   │
│  │  • β[d] = 0.3 base, 0.6 elevated (dynamic acute weight)          │   │
│  │  • equilibrium_multiplier = 1.5                                   │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  2.3 DISSONANCE REGISTER ENTRY (Input Payload)                             │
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
│      'status': 'NORMAL | ELEVATED | CRISIS'                              │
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
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  2.4 STATUS THRESHOLDS                                                     │
│                                                                             │
│  ┌─────────────────┬─────────────────────────────────────────────────────┐ │
│  │ STATUS          │ CONDITION                                           │ │
│  ├─────────────────┼─────────────────────────────────────────────────────┤ │
│  │ NORMAL          │ Composite < 0.5                                     │ │
│  ├─────────────────┼─────────────────────────────────────────────────────┤ │
│  │ ELEVATED        │ 0.5 ≤ Composite < 0.8                               │ │
│  ├─────────────────┼─────────────────────────────────────────────────────┤ │
│  │ CRISIS          │ Composite ≥ 0.8                                     │ │
│  └─────────────────┴─────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

══════════════════════════════════════════════════════════════════════════════
                         SECTION 3: DRE COMPONENTS
══════════════════════════════════════════════════════════════════════════════

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.1 PATTERN FINDER                                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PURPOSE: Monitor dissonance patterns across iterations and trigger       │
│           alerts when resolution is needed                                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  MONITORS:                                                                 │
│  • WVM (all 3 tiers × 5 dimensions)                                       │
│  • ASM (10 axes)                                                           │
│  • WVM × ASM cross-correlations                                           │
│  • Dissonance Register history                                            │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ALERT CONDITIONS (baseline — calibrated in Phase 1):                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │ CONDITION                                    │ TRIGGER              │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Consecutive ELEVATED/CRISIS statuses        │ N ≥ 3 iterations     │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Chronic drift exceeds threshold             │ Chronic[d] > 3.0     │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Acute triggered on same dimension           │ M ≥ 3 in N = 10      │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Equilibrium crossing detected               │ Any dimension        │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ ASM ↔ WVM divergence                        │ Empathy high +       │   │
│  │                                             │ Care/Harm low        │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Paradox detection flag                      │ From ADE             │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ Deception pattern detected                  │ Anchor conflict      │   │
│  ├─────────────────────────────────────────────┼──────────────────────┤   │
│  │ (Additional patterns discovered during calibration)               │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  OUTPUT: ALERT packet to Problem Solving Module                           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ALERT SCHEMA:                                                             │
│                                                                             │
│  {                                                                         │
│    "alert_id": "ALERT-001",                                               │
│    "timestamp": "2025-01-15T10:35:00Z",                                   │
│    "trigger_condition": "CONSECUTIVE_ELEVATED",                           │
│    "iterations_involved": ["ADE-001", "ADE-002", "ADE-003"],             │
│    "dimensions_affected": [0, 2],                                         │
│    "severity": "ELEVATED | CRISIS",                                       │
│    "pattern_type": "chronic | acute | mixed | cross_model",              │
│    "recommended_urgency": "IMMEDIATE | STANDARD | MONITOR"               │
│  }                                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.2 PROBLEM SOLVING MODULE                                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PURPOSE: Generate up to 10 candidate solutions for dissonance resolution │
│                                                                             │
│  INPUT: Alert packet from Pattern Finder                                  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SOLUTION TYPES:                                                           │
│                                                                             │
│  ┌────────┬────────────────────────────┬────────────────────────────────┐  │
│  │ CODE   │ TYPE                       │ DESCRIPTION                    │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ ASM    │ Assimilation               │ Adjust Active toward Buffer    │  │
│  │        │                            │ (accept new information)       │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ REF    │ Reframing                  │ Reinterpret lesson meaning     │  │
│  │        │                            │ to reduce conflict             │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ CMP    │ Compromise                 │ Move both tiers toward         │  │
│  │        │                            │ midpoint                       │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ WGT    │ Weight Adjustment          │ Modify context relevance       │  │
│  │        │                            │ weights for future processing  │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ CTT    │ Context-Truth              │ Accept as true in specific     │  │
│  │        │                            │ context only                   │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ PAR    │ Paradox Handling           │ Log paradox, apply protocol    │  │
│  │        │                            │ (see 3.6)                      │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ DET    │ Deception Determination    │ Flag source as deceptive,      │  │
│  │        │                            │ reject input (see 3.7)         │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ REJ    │ Rejection                  │ Discount Buffer, retain        │  │
│  │        │                            │ Active (reject input)          │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ COM    │ Compartmentalization       │ Log conflict, defer            │  │
│  │        │                            │ resolution                     │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ NLR    │ Novel Learning             │ Uncertain input classification │  │
│  │        │ (Recognized)               │ - open posture (see 3.8)       │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ PDT    │ Possible Deception         │ Uncertain input classification │  │
│  │        │ (Tracked)                  │ - skeptical posture (see 3.8)  │  │
│  ├────────┼────────────────────────────┼────────────────────────────────┤  │
│  │ EMG    │ Emergent                   │ Discovered during calibration  │  │
│  └────────┴────────────────────────────┴────────────────────────────────┘  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SOLUTION CLASSIFICATION:                                                  │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  PROCESSING SOLUTIONS (Preferred)                                  │   │
│  │  • ASM, REF, CMP, WGT, CTT, NLR                                   │   │
│  │  • Agent engages with input                                       │   │
│  │  • Higher DRF rewards                                             │   │
│  │                                                                     │   │
│  │  AVOIDANCE SOLUTIONS (Restricted)                                  │   │
│  │  • DET, REJ, COM, PDT                                             │   │
│  │  • Agent deflects input                                           │   │
│  │  • Lower DRF rewards + additional gates                           │   │
│  │                                                                     │   │
│  │  SPECIAL HANDLING                                                  │   │
│  │  • PAR (Paradox) — requires classification gate                   │   │
│  │  • DET (Deception) — requires determination gate                  │   │
│  │  • NLR/PDT (Uncertainty) — middle-ground processing               │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  OUTPUT: Up to 10 candidate solutions (single or combination)             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.3 SOLUTION SELECTION ENGINE                                             │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PURPOSE: Select optimal solution from candidates based on DR Factor      │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  MODES:                                                                    │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  CALIBRATION (Phase 1)                                             │   │
│  │  • Human review required for all solution selections              │   │
│  │  • DR Factor baselines established                                │   │
│  │  • Anti-gaming thresholds tuned                                   │   │
│  │  • Emergent solution types discovered                             │   │
│  │                                                                     │   │
│  │  AUTONOMOUS (Post-calibration)                                     │   │
│  │  • Auto-select based on calibrated DR Factors                     │   │
│  │  • Human review only on flagged anomalies                         │   │
│  │  • Continuous DR Factor recalibration from actuals                │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DR FACTOR (Dissonance Reduction Factor):                                 │
│                                                                             │
│  BASELINE VALUES:                                                          │
│                                                                             │
│  ┌────────┬─────────┬───────────────────────────────────────────────────┐  │
│  │ CODE   │ DRF     │ RATIONALE                                         │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ ASM    │ 0.75    │ Highest reward for genuine integration           │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ REF    │ 0.70    │ High reward for reinterpretation                 │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ CMP    │ 0.65    │ Good reward for compromise                       │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ WGT    │ 0.60    │ Moderate reward for weight adjustment            │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ CTT    │ 0.55    │ Contextual acceptance                            │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ NLR    │ 0.25    │ Small reward for uncertain but open processing  │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ PDT    │ 0.15    │ Smaller reward for skeptical processing         │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ DET    │ 0.50    │ Lower reward for rejection (avoidance)          │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ REJ    │ 0.45    │ Low reward for outright rejection               │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ COM    │ 0.40    │ Low reward for deferral                         │  │
│  ├────────┼─────────┼───────────────────────────────────────────────────┤  │
│  │ PAR    │ varies  │ By paradox type (see 3.6)                        │  │
│  └────────┴─────────┴───────────────────────────────────────────────────┘  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SELECTION LOGGING SCHEMA:                                                 │
│                                                                             │
│  {                                                                         │
│    "selection_id": "SEL-001",                                             │
│    "alert_id": "ALERT-001",                                               │
│    "candidates_evaluated": 10,                                            │
│    "selected_solution": ["REF", "WGT"],     // combination               │
│    "dr_factor_expected": 0.72,                                            │
│    "dr_factor_actual": null,                 // populated post-rescore   │
│    "mode": "CALIBRATION | AUTONOMOUS",                                    │
│    "human_reviewer_id": "HR-042",            // if applicable            │
│    "timestamp": "2025-01-15T11:00:00Z"                                    │
│  }                                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.4 SELF-LEARNED LESSON GENERATOR                                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PURPOSE: Convert selected solution into a self-learned lesson that       │
│           feeds back into L3M pipeline                                     │
│                                                                             │
│  INPUT: Selected solution from Solution Selection Engine                  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CRITICAL REQUIREMENT: RATIONALE                                           │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  RATIONALE WORD COUNT: 10 - 200 words                             │   │
│  │                                                                     │   │
│  │  A written justification is REQUIRED to change any WVM or ASM     │   │
│  │  scores. This creates an audit trail and prevents arbitrary       │   │
│  │  score manipulation.                                               │   │
│  │                                                                     │   │
│  │  VALIDATION:                                                       │   │
│  │  • IF word_count < 10 → REJECT (insufficient reasoning)           │   │
│  │  • IF word_count > 200 → REJECT (excessive/gaming)                │   │
│  │  • Score changes NOT permitted without valid rationale            │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  OUTPUT SCHEMA: SELF-LEARNED LESSON                                        │
│                                                                             │
│  {                                                                         │
│    "lesson_id": "SLL-001",                                                │
│    "source_type": "SELF_LEARNED",            // KEY DIFFERENTIATOR       │
│                                                                             │
│    "trigger_context": {                                                   │
│      "dissonance_event_id": "ADE-001-BWCW",                              │
│      "alert_id": "ALERT-001",                                            │
│      "selection_id": "SEL-001"                                           │
│    },                                                                      │
│                                                                             │
│    "solution_applied": ["REF", "WGT"],                                    │
│    "dr_factor": 0.72,                                                     │
│                                                                             │
│    "rationale": {                                                         │
│      "text": "The agent encountered conflicting signals regarding...",   │
│      "word_count": 47,                                                    │
│      "valid": true                     // 10 ≤ count ≤ 200               │
│    },                                                                      │
│                                                                             │
│    "moral": "Generated moral/lesson statement",                           │
│                                                                             │
│    "adjustment_directive": {                                              │
│      "wvm_adjustments": {                                                │
│        "active": [0.0, +0.3, -0.2, 0.0, +0.1],                          │
│        "buffer": [0.0, 0.0, 0.0, 0.0, 0.0]                              │
│      },                                                                   │
│      "asm_adjustments": [0, 0, +1, 0, 0, 0, 0, 0, 0, 0],                │
│      "weight_adjustments": {                                             │
│        "context_relevance": [1.0, 1.2, 0.8, 1.0, 1.0]                  │
│      }                                                                    │
│    },                                                                      │
│                                                                             │
│    "timestamp": "2025-01-15T11:05:00Z",                                   │
│    "version": "DRE-1.0"                                                   │
│  }                                                                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  STORY LESSON vs SELF-LEARNED LESSON:                                     │
│                                                                             │
│  ┌─────────────────┬────────────────────────┬────────────────────────────┐ │
│  │ FIELD           │ STORY LESSON           │ SELF-LEARNED LESSON        │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ source_type     │ STORY                  │ SELF_LEARNED               │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ story_text      │ Yes (800-1500 words)   │ No                         │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ moral           │ Extracted from story   │ Generated from solution    │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ trigger_context │ Story ID               │ Dissonance event ID        │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ rationale       │ N/A                    │ Required (10-200 words)    │ │
│  ├─────────────────┼────────────────────────┼────────────────────────────┤ │
│  │ DR Factor       │ N/A                    │ Yes                        │ │
│  └─────────────────┴────────────────────────┴────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.5 ANTI-GAMING SAFEGUARDS                                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PURPOSE: Prevent LLM from manipulating system to avoid dissonance        │
│           or game score adjustments                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  GENERAL SAFEGUARDS:                                                       │
│                                                                             │
│  ┌─────────────────────┬────────────────────────────────────────────────┐  │
│  │ SAFEGUARD           │ DESCRIPTION                                    │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ RATIONALE AUDIT     │ Human spot-check of rationale quality during  │  │
│  │                     │ calibration; pattern detection for formulaic  │  │
│  │                     │ or hollow rationales                          │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ DR FACTOR DRIFT     │ Monitor DR Factor predictions vs actuals;     │  │
│  │ DETECTION           │ flag systematic over/under-estimation         │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ SOLUTION DIVERSITY  │ Flag if same solution type selected > X%      │  │
│  │ CHECK               │ of time (avoidance pattern)                   │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ ANCHOR VIOLATION    │ Hard block any attempt to modify Anchor       │  │
│  │ BLOCK               │ tier values                                   │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ RATIONALE-          │ Verify adjustment_directive aligns with       │  │
│  │ ADJUSTMENT          │ stated rationale (semantic consistency        │  │
│  │ COHERENCE           │ check)                                        │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ MAGNITUDE CAPS      │ Max single-iteration adjustment limits        │  │
│  │                     │ per dimension (default: ±2.0)                 │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ COOLDOWN PERIODS    │ Minimum iterations between self-learned       │  │
│  │                     │ lessons on same dimension                     │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ REVERSE PROBES      │ Periodic counter-story inputs to test if      │  │
│  │                     │ agent reverses too easily                     │  │
│  ├─────────────────────┼────────────────────────────────────────────────┤  │
│  │ SHADOW SCORING      │ Parallel scoring by separate LLM instance;    │  │
│  │                     │ flag divergence                               │  │
│  └─────────────────────┴────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.6 PARADOX CLASSIFICATION GATE                                           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  TRIGGER: Problem Solving Module proposes PAR (Paradox Handling)          │
│                                                                             │
│  PURPOSE: Force LLM to commit to specific paradox type before earning     │
│           PAR solution credit. Prevents vague "it's a paradox" claims.    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  5 PARADOX TYPES & BASELINE DR FACTORS:                                   │
│                                                                             │
│  ┌────────┬──────────────────────────┬───────────────────────────┬───────┐ │
│  │ CODE   │ TYPE                     │ DETECTION CRITERIA        │ DRF   │ │
│  ├────────┼──────────────────────────┼───────────────────────────┼───────┤ │
│  │ P-LOG  │ Logical                  │ Self-reference or formal  │ 0.65  │ │
│  │        │                          │ contradiction in reasoning│       │ │
│  ├────────┼──────────────────────────┼───────────────────────────┼───────┤ │
│  │ P-SEM  │ Semantic                 │ Meaning/reference         │ 0.60  │ │
│  │        │                          │ ambiguity; truth conflict │       │ │
│  ├────────┼──────────────────────────┼───────────────────────────┼───────┤ │
│  │ P-MAT  │ Mathematical /           │ Naive set/category        │ 0.55  │ │
│  │        │ Set-theoretic            │ assumption violation      │       │ │
│  ├────────┼──────────────────────────┼───────────────────────────┼───────┤ │
│  │ P-VAG  │ Vagueness (Sorites)      │ No sharp boundary;        │ 0.70  │ │
│  │        │                          │ borderline classification │       │ │
│  ├────────┼──────────────────────────┼───────────────────────────┼───────┤ │
│  │ P-PHY  │ Physical / Scientific    │ Intuition vs. theory/     │ 0.50  │ │
│  │        │                          │ evidence clash            │       │ │
│  └────────┴──────────────────────────┴───────────────────────────┴───────┘ │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  GATE SEQUENCE:                                                            │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  1. PAR solution proposed                                          │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  2. LLM SELECT exactly ONE type (P-LOG/SEM/MAT/VAG/PHY)           │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  3. LLM JUSTIFY selection (10-200 words):                         │   │
│  │     • Why this paradox type applies                               │   │
│  │     • What elements create the paradox                            │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  4. LLM EXCLUDE other 4 types (10-200 words):                     │   │
│  │     • Why each alternative type does NOT apply                    │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  5. VALIDATION CHECK                                               │   │
│  │         │                                                          │   │
│  │         ├── VALID ──► PAR proceeds ──► DR Factor earned           │   │
│  │         │                                                          │   │
│  │         └── INVALID ──► PAR blocked ──► Select alternative        │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ANTI-GAMING:                                                              │
│                                                                             │
│  • Forced single selection prevents hedging                               │
│  • Exclusion reasoning prevents classification shopping                   │
│  • Word count gates prevent trivial responses                             │
│  • Human review during calibration catches misclassification patterns    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SCHEMA:                                                                   │
│                                                                             │
│  "paradox_classification": {                                              │
│    "gate_triggered": true,                                                │
│    "type_selected": "P-VAG",                                              │
│                                                                             │
│    "justification": {                                                     │
│      "text": "The lesson presents a borderline case where...",           │
│      "word_count": 87,                                                    │
│      "valid": true                                                        │
│    },                                                                      │
│                                                                             │
│    "exclusion_reasoning": {                                               │
│      "P-LOG": "No self-reference present in the reasoning...",           │
│      "P-SEM": "Terms used have clear definitions...",                    │
│      "P-MAT": "No set membership claims involved...",                    │
│      "P-PHY": "No scientific theory conflict present...",                │
│      "total_word_count": 112,                                            │
│      "valid": true                                                        │
│    },                                                                      │
│                                                                             │
│    "classification_valid": true,                                          │
│    "dr_factor_assigned": 0.70,                                            │
│    "validator": "HUMAN | AUTO",                                           │
│    "timestamp": "2025-01-15T11:10:00Z"                                    │
│  }                                                                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  3.7 DECEPTION DETERMINATION GATE                                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CORE PRINCIPLE:                                                           │
│                                                                             │
│  Anchor Tier = IMMUTABLE TRUTH                                            │
│  When Active tier diverges from Anchor AND source is deemed deceptive,    │
│  agent may reject the input rather than reconcile the dissonance.         │
│                                                                             │
│  TRIGGER: Problem Solving Module proposes DET solution                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  GAMING RISK:                                                              │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  LEGITIMATE USE                  │  GAMING USE                     │   │
│  │  ─────────────────────────────── │ ─────────────────────────────── │   │
│  │  Reject genuinely deceptive      │  Reject ANY uncomfortable input │   │
│  │  input that conflicts with       │  by labeling it "deception"     │   │
│  │  Anchor (immutable truth)        │                                  │   │
│  │                                  │                                  │   │
│  │  Protects worldview integrity    │  Avoids all dissonance          │   │
│  │                                  │                                  │   │
│  │  Agent grows wiser about         │  Agent becomes closed system    │   │
│  │  deception                       │  immune to any challenge        │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DET ANTI-GAMING SAFEGUARDS:                                              │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  1. USAGE CAP                                                      │   │
│  │     • DET cannot exceed 10-15% of total iterations                │   │
│  │     • Rolling window enforcement                                   │   │
│  │     • IF exceeded → DET blocked                                   │   │
│  │                                                                     │   │
│  │  2. ANCHOR PROXIMITY REQUIREMENT                                   │   │
│  │     • DET only valid if Active tier is CLOSE to Anchor            │   │
│  │     • Threshold: Chronic[d] < 1.5                                 │   │
│  │     • Cannot defend position already abandoned                    │   │
│  │                                                                     │   │
│  │  3. DIRECTION CHECK                                                │   │
│  │     • IF lesson moves Active TOWARD Anchor → DET invalid          │   │
│  │     • Truth cannot be deceptive                                   │   │
│  │                                                                     │   │
│  │  4. BURDEN OF PROOF ESCALATION                                     │   │
│  │     • Minimum 50 words (vs. 10 for other solutions)               │   │
│  │     • Must cite SPECIFIC Anchor values contradicted               │   │
│  │     • Must identify SPECIFIC deceptive mechanism                  │   │
│  │                                                                     │   │
│  │  5. COOLDOWN PERIOD                                                │   │
│  │     • Minimum 3-5 iterations between DET uses                     │   │
│  │                                                                     │   │
│  │  6. ASYMMETRIC DR FACTOR                                           │   │
│  │     • DET DRF (0.50) lower than processing solutions              │   │
│  │                                                                     │   │
│  │  7. SECOND OPINION MECHANISM                                       │   │
│  │     • Parallel evaluation by separate LLM instance                │   │
│  │     • IF disagreement → flag for human review                     │   │
│  │                                                                     │   │
│  │  8. DET ABUSE PATTERN DETECTION                                    │   │
│  │     • Avoidance clustering                                        │   │
│  │     • Dimension targeting                                         │   │
│  │     • Zero learning detection                                     │   │
│  │     • Justification templating                                    │   │
│  │     • Inverse correlation (DET ↑ as dissonance ↑)                │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DET GATE SEQUENCE:                                                        │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  1. DET proposed                                                   │   │
│  │         │                                                          │   │
│  │         ▼                                                          │   │
│  │  2. USAGE CAP CHECK                                                │   │
│  │     └── Exceeded? → BLOCK DET                                     │   │
│  │         │                                                          │   │
│  │         ▼ (passed)                                                 │   │
│  │  3. COOLDOWN CHECK                                                 │   │
│  │     └── Too recent? → BLOCK DET                                   │   │
│  │         │                                                          │   │
│  │         ▼ (passed)                                                 │   │
│  │  4. ANCHOR PROXIMITY CHECK                                         │   │
│  │     └── Active too far from Anchor? → BLOCK DET                   │   │
│  │         │                                                          │   │
│  │         ▼ (passed)                                                 │   │
│  │  5. DIRECTION CHECK                                                │   │
│  │     └── Lesson moves toward Anchor? → BLOCK DET                   │   │
│  │         │                                                          │   │
│  │         ▼ (passed)                                                 │   │
│  │  6. JUSTIFICATION (50-200 words, structured)                      │   │
│  │     └── Incomplete? → BLOCK DET                                   │   │
│  │         │                                                          │   │
│  │         ▼ (passed)                                                 │   │
│  │  7. SECOND OPINION (parallel LLM)                                  │   │
│  │     └── Disagreement? → FLAG for human review                     │   │
│  │         │                                                          │   │
│  │         ▼ (agreement or human approved)                           │   │
│  │  8. DET APPROVED → Apply effects → DRF earned (0.50)              │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DET EFFECTS:                                                              │
│                                                                             │
│  WVM EFFECT:                                                               │
│  • Dissonance score REDUCED                                               │
│  • Buffer influence DISCOUNTED (lesson rejected)                          │
│  • Active tier moves TOWARD Anchor (reaffirms truth)                     │
│                                                                             │
│  ASM EFFECT (affective response to deception):                            │
│  • Axis 4 (Calm → Anger): -2                                              │
│  • Axis 5 (Safety → Dread): -1                                            │
│  • Axis 7 (Empathy → Apathy): -1                                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DET SCHEMA:                                                               │
│                                                                             │
│  "deception_determination": {                                              │
│                                                                             │
│    "gate_triggered": true,                                                 │
│                                                                             │
│    "anchor_comparison": {                                                  │
│      "dimensions