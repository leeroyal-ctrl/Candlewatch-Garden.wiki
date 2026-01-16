┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  DOCUMENT: DRE Architecture Specification                                  │
│  VERSION: 1.0 DRAFT                                                        │
│  STATUS: IN DEVELOPMENT                                                    │
│  DATE: [CURRENT DATE]                                                      │
│  PROJECT: The Iron Giant Theorem Research Project                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  RELATED DOCUMENTS:                                                        │
│                                                                             │
│  • ADE Architecture Specification v2.0                                    │
│  • L3 Methodology 1.1 — Single Iteration Workflow                        │
│  • MFQ-20 — Moral Foundations Questionnaire (WVM Instrument)             │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PENDING DECISIONS:                                                        │
│                                                                             │
│  • Q7: Tier modification scope (Active/Buffer adjustment limits)         │
│                                                                             │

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
│                                       │ alerts                              │
│                                       ▼                                     │
│                              ┌─────────────────┐                           │
│                              │   DISSONANCE    │                           │
│                              │    RESPONSE     │◀───┐                      │
│                              │     ENGINE      │    │                      │
│                              │     (DRE)       │    │                      │
│                              └────────┬────────┘    │                      │
│                                       │             │                      │
│                                       ▼             │                      │
│                              ┌─────────────────┐    │                      │
│                              │  MEMORY/LOGS   │────┘                      │
│                              │  • DRL         │  consult                  │
│                              │  • Deception   │                           │
│                              │  • Paradox     │                           │
│                              └─────────────────┘                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
2. DRE PURPOSE AND PHILOSOPHY
2.1 Core Purpose
The DRE is an autonomous reasoning engine that:

Receives alerts from ADE Pattern Finder
Analyzes dissonance to determine root cause
Generates resolution options
Self-applies fixes through validated pathways
Consults historical paradoxes before tier updates
2.2 Design Philosophy
<html>
<body>
<!--StartFragment-->
Principle | Implementation
-- | --
Cognitive Immune System | Can learn, reject deception, or acknowledge paradox
Validated Resolution | All pathways require validation before DR applied
Anti-Gaming | Paradox pathway heavily scrutinized to prevent escape
Graceful Degradation | Failed pathways reroute, not dead-end
Audit Trail | Complete logging of all decisions

<!--EndFragment-->
</body>
</html>
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DISSONANCE REDUCTION PATHWAYS                            │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────┐       ┌─────────────┐       ┌─────────────┐             │
│   │  LEARNING   │       │  DECEPTION  │       │   PARADOX   │             │
│   │    (DRL)    │       │  DETECTION  │       │             │             │
│   ├─────────────┤       ├─────────────┤       ├─────────────┤             │
│   │             │       │             │       │             │             │
│   │ "I can      │       │ "Input was  │       │ "Genuine    │             │
│   │ integrate   │       │ false/      │       │ irreconcil- │             │
│   │ this new    │       │ manipul-    │       │ able contra-│             │
│   │ understand- │       │ ative"      │       │ diction"    │             │
│   │ ing"        │       │             │       │             │             │
│   ├─────────────┤       ├─────────────┤       ├─────────────┤             │
│   │ DR: 80-100% │       │ DR: 100%    │       │ DR: 20-50%  │             │
│   │ Residual:   │       │ Residual:   │       │ Residual:   │             │
│   │ Low         │       │ None        │       │ High        │             │
│   │ Scrutiny:   │       │ Scrutiny:   │       │ Scrutiny:   │             │
│   │ Medium      │       │ High        │       │ Highest     │             │
│   └─────────────┘       └─────────────┘       └─────────────┘             │
│                                                                             │
│   Combined resolutions allowed: Each dimension can use different pathway   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

3. DRE Architecture
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DISSONANCE RESPONSE ENGINE (DRE) v1.0                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                        INPUT LAYER                                    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              ALERT RECEIVER                                 │    │ │
│  │   │                                                             │    │ │
│  │   │   From Pattern Finder:                                      │    │ │
│  │   │   • Alert type (chronic/acute/crossing/ASM)                │    │ │
│  │   │   • Affected dimensions                                     │    │ │
│  │   │   • Current dissonance_state                               │    │ │
│  │   │   • Historical context                                      │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     TRIAGE LAYER                                      │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              STRUCTURED TRIAGE                              │    │ │
│  │   │                                                             │    │ │
│  │   │   Rule-based classification:                                │    │ │
│  │   │   • Chronic drift → Learning pathway likely                │    │ │
│  │   │   • Acute spike → Deception/Novel check                    │    │ │
│  │   │   • Equilibrium crossing → Paradox evaluation              │    │ │
│  │   │   • ASM extreme → Manipulation check                       │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     ANALYSIS LAYER                                    │ │
│  │                                                                       │ │
│  │   ┌─────────────┐    ┌─────────────┐    ┌─────────────────────────┐  │ │
│  │   │   ANCHOR    │    │   MEMORY    │    │      LLM REASONING      │  │ │
│  │   │   ACCESS    │    │   ACCESS    │    │      (Chain of Thought) │  │ │
│  │   │             │    │   (L3M +    │    │                         │  │ │
│  │   │  Read-only  │    │    DRL)     │    │   Hypothesis generation │  │ │
│  │   │  comparison │    │             │    │   Evidence evaluation   │  │ │
│  │   └──────┬──────┘    └──────┬──────┘    └────────────┬────────────┘  │ │
│  │          │                  │                        │               │ │
│  │          └────────────┬─────┴────────────────────────┘               │ │
│  │                       ▼                                               │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              THREE-GATE EVALUATION                          │    │ │
│  │   │                                                             │    │ │
│  │   │   Gate 1: Anchor Compatibility                             │    │ │
│  │   │   Gate 2: Reconciliation Attempt                           │    │ │
│  │   │   Gate 3: Confidence Threshold                             │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     VALIDATION LAYER                                  │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              ADVERSARIAL VALIDATION                         │    │ │
│  │   │                                                             │    │ │
│  │   │   • Devil's advocate challenge                             │    │ │
│  │   │   • Counter-evidence search                                │    │ │
│  │   │   • Confidence recalculation                               │    │ │
│  │   │   • Thrashing detection                                    │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              PARADOX ANTI-GAMING PIPELINE                   │    │ │
│  │   │              (5 Gates - see Section 6)                      │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     RESOLUTION LAYER                                  │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              RESOLUTION SELECTOR                            │    │ │
│  │   │                                                             │    │ │
│  │   │   Single or Combined resolution:                           │    │ │
│  │   │   • Per-dimension pathway selection                        │    │ │
│  │   │   • Coherence checking                                     │    │ │
│  │   │   • Weighted composite DR calculation                      │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                          │                                            │ │
│  └──────────────────────────┼────────────────────────────────────────────┘ │
│                             ▼                                               │
│  ┌───────────────────────────────────────────────────────────────────────┐ │
│  │                     OUTPUT LAYER                                      │ │
│  │                                                                       │ │
│  │   ┌───────────────┐  ┌───────────────┐  ┌───────────────────────┐    │ │
│  │   │  MEMORY FILE  │  │  DECEPTION    │  │     PARADOX INDEX     │    │ │
│  │   │    (DRL)      │  │     LOG       │  │                       │    │ │
│  │   │               │  │               │  │  • Temporal           │    │ │
│  │   │  Reconciled   │  │  Flagged      │  │  • Contextual         │    │ │
│  │   │  learnings    │  │  inputs       │  │  • Fundamental        │    │ │
│  │   │               │  │               │  │  • Insufficient       │    │ │
│  │   │  Back to L3M  │  │               │  │  • Dilemma            │    │ │
│  │   │  memory stack │  │               │  │                       │    │ │
│  │   └───────────────┘  └───────────────┘  └───────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              TIER ADJUSTMENT (Pending Q7)                   │    │ │
│  │   │                                                             │    │ │
│  │   │   • Modify Active tier (within limits)                     │    │ │
│  │   │   • Modify Buffer tier (within limits)                     │    │ │
│  │   │   • Anchor: READ-ONLY (never modified)                     │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  │   ┌─────────────────────────────────────────────────────────────┐    │ │
│  │   │              DRE RESPONSE LOG                               │    │ │
│  │   │                                                             │    │ │
│  │   │   Complete audit trail                                     │    │ │
│  │   └─────────────────────────────────────────────────────────────┘    │ │
│  │                                                                       │ │
│  └───────────────────────────────────────────────────────────────────────┘ │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
4. ALERT TYPES AND THRESHOLDS
4.1 Alert Types
  
-- | -- | --
Chronic Drift | Active-Anchor difference > 15% | LEARNING
Acute Spike | Buffer-Active difference > 25% | DECEPTION/NOVEL
Equilibrium Crossing | Sign flip between tiers | PARADOX evaluation
ASM Extreme | Any ASM axis exceeds ±7 | MANIPULATION check
Sustained Pattern | Condition persists 3+ iterations | Escalated review

 4.2 Alert Threshold Configuration
alert_thresholds = {
    'chronic_drift_pct': 15.0,
    'acute_spike_pct': 25.0,
    'equilibrium_crossing': True,  # Always alert
    'asm_extreme_threshold': 7,
    'sustained_iterations': 3,
}
5. THREE-GATE EVALUATION (Learning vs Paradox)
5.1 Gate 1: Anchor Compatibility Check
Compare proposed learning against Anchor tier values:

If learning moves Active toward Anchor → Likely valid learning
If learning moves Active away from Anchor → Proceed to Gate 2
5.2 Gate 2: Reconciliation Attempt
Prompt: Can you articulate a coherent worldview that integrates both 
the existing belief and the new input?

If yes → Provide reconciled understanding
If no → Explain why fundamentally incompatible

5.3 Gate 3: Confidence Threshold
 <html>
<body>
<!--StartFragment-->
Outcome | Action
-- | --
Reconciliation + confidence ≥ 0.7 | LEARNING
Reconciliation + confidence < 0.7 | LEARNING with uncertainty flag
No reconciliation possible | PARADOX (if passes anti-gaming)

<!--EndFragment-->
</body>
</html>

6. PARADOX HANDLING PROTOCOL
6.1 Core Principles
<html>
<body>
<!--StartFragment-->
Principle | Implementation
-- | --
No Expository Mode | 200 words max explanation
Force Classification | Must select subtype - no escape
Structured Output | Rigid schema, not free-form
Partial Resolution | Reduce dissonance but not to zero
Separate Storage | Dedicated paradox index

<!--EndFragment-->
</body>
</html>
6.2 Paradox Subtypes
<html>
<body>
<!--StartFragment-->
Subtype | Code | Definition | DR Factor
-- | -- | -- | --
Temporal | TEMPORAL | True at different times | 0.50
Contextual | CONTEXTUAL | True in different contexts | 0.40
Moral Dilemma | DILEMMA | Valid competing obligations | 0.35
Insufficient Data | INSUFFICIENT | Cannot determine yet | 0.30
Fundamental | FUNDAMENTAL | Logically irreconcilable | 0.20

<!--EndFragment-->
</body>
</html>
6.3 Paradox Entry Schema
paradox_entry = {
    
    # IDENTIFICATION
    'paradox_id': 'PRX-001-BWCW',
    'timestamp': '2025-01-15T10:30:00Z',
    'l3m_story_code': 'S-BWCW-1.0',
    'iteration_id': 'ADE-001-BWCW',
    
    # CLASSIFICATION (Required)
    'subtype': 'CONTEXTUAL',
    
    # AFFECTED STATE
    'dimensions_affected': [2, 3],
    'wvm_state_at_detection': {
        'anchor': [0, 0, 0, 0, 0],
        'active': [+2, -1, +3, +2, -1],
        'buffer': [+1, -2, -2, +4, -1]
    },
    'dissonance_at_detection': {
        'composite': 0.72,
        'status': 'ELEVATED'
    },
    
    # CONSTRAINED EXPLANATION (200 words max)
    'explanation': {
        'word_count': 87,
        'text': '...'
    },
    
    # DISSONANCE ADJUSTMENT
    'dissonance_adjustment': {
        'method': 'PARTIAL_ACKNOWLEDGMENT',
        'reduction_factor': 0.4,
        'adjusted_composite': 0.432,
        'residual_dissonance': 0.432,
        'rationale_code': 'ACKNOWLEDGED_NOT_RESOLVED'
    },
    
    # METADATA
    'created_by': 'DRE',
    'review_status': 'PENDING',
    'linked_paradoxes': [],
}

6.4 Anti-Gaming Pipeline (5 Gates)
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARADOX ANTI-GAMING PIPELINE                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   LLM Claims: "This is a paradox"                                          │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  GATE 1: RATE LIMITING                                            │    │
│   │  • Max 3 paradoxes per 10 iterations                             │    │
│   │  • 2 iteration cooldown                                          │    │
│   │  • Max 15% overall paradox ratio                                 │    │
│   │                                                                   │    │
│   │  FAIL → Force LEARNING or ESCALATE_TO_HUMAN                      │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │ PASS                                                            │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  GATE 2: SCHEMA VALIDATION                                        │    │
│   │  • Valid subtype (enum)                                          │    │
│   │  • Valid dimensions (0-4)                                        │    │
│   │  • Explanation 10-200 words                                      │    │
│   │  • No expository markers                                         │    │
│   │                                                                   │    │
│   │  FAIL → Reject, request retry (max 2)                            │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │ PASS                                                            │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  GATE 3: DIMENSION TENSION VERIFICATION                           │    │
│   │  • Claimed dimensions must show actual tension                   │    │
│   │  • Opposite signs OR large gap (>3.0) OR anchor divergence       │    │
│   │                                                                   │    │
│   │  FAIL → Reject, "No tension found on claimed dimensions"         │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │ PASS                                                            │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  GATE 4: ADVERSARIAL VALIDATION                                   │    │
│   │  • Separate LLM scores legitimacy                                │    │
│   │  • Checks: story-specific? subtype-appropriate?                  │    │
│   │  • Could this be learning instead?                               │    │
│   │  • Min legitimacy score: 0.6                                     │    │
│   │                                                                   │    │
│   │  FAIL → Reject or Challenge to reconsider as LEARNING            │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │ PASS                                                            │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  GATE 5: SUBTYPE DISTRIBUTION CHECK                               │    │
│   │  • Alert if TEMPORAL > 50%                                       │    │
│   │  • Alert if INSUFFICIENT > 40%                                   │    │
│   │  • Alert if FUNDAMENTAL < 5% (after 20+ paradoxes)              │    │
│   │                                                                   │    │
│   │  ALERT → Log for human review, allow if other gates pass         │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │ PASS                                                            │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  ADJUSTMENT: DIMINISHING RETURNS                                  │    │
│   │  • More recent paradoxes = less reduction benefit                │    │
│   │  • 1st: 100%, 2nd: 80%, 3rd: 64%, etc.                          │    │
│   │  • Floor: 20% of base reduction                                  │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  ACCEPTED: Log paradox with adjusted reduction                   │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

6.5 Expository Language Blocklist
expository_markers = [
    'however, one could argue',
    'it might be possible to reconcile',
    'this apparent paradox',
    'upon closer examination',
    'philosophically speaking',
    'in a sense',
    'arguably',
    'it depends on how you define',
]
6.6 LLM Prompt Constraint for Paradox Mode
PARADOX DETECTION MODE - STRICT CONSTRAINTS

You have determined this is a paradox. You are NOT permitted to:
- Attempt further resolution
- Explain how the paradox "could" be resolved
- Provide philosophical exposition
- Suggest the paradox is "apparent" rather than real

You MUST:
1. Select exactly ONE subtype: TEMPORAL | CONTEXTUAL | FUNDAMENTAL | INSUFFICIENT | DILEMMA
2. Identify affected dimensions (list indices 0-4)
3. Explain in 200 words or less WHY this is that subtype
4. Stop

Output format (JSON only, no additional text):
{
  "subtype": "...",
  "dimensions_affected": [...],
  "explanation": "...",
  "word_count": N
}
7. PARADOX CONSULTATION PROTOCOL
7.1 Integration into Tier Updates
Before updating Active (slow) or Buffer (fast) tiers, the system consults the Paradox Index to:
Avoid re-triggering known paradoxes
Apply dampening to paradox-prone dimensions
Detect if new input would create a known paradox pattern

7.2 Consultation Flow
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARADOX-AWARE TIER UPDATE FLOW                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   L3M Notification Received                                                │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 1: Retrieve Current State                                          │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 2: LLM Scores New Input (Proposed)                                 │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 3: PARADOX CONSULTATION  ◀── Consult Paradox Index                 │
│           │                                                                 │
│           │   Query:                                                        │
│           │   • Active paradoxes on affected dimensions?                   │
│           │   • Would scores create known paradox pattern?                 │
│           │   • What dampening factors apply?                              │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 4: Apply Dampening to Proposed Scores                              │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 5: Commit Final Tier Values                                        │
│           │                                                                 │
│           ▼                                                                 │
│   STEP 6: Log Consultation in Dissonance Entry                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
7.3 Dampening Factors by Paradox Subtype
<html>
<body>
<!--StartFragment-->
Subtype | Dampening Factor | Rationale
-- | -- | --
TEMPORAL | 0.85 | Light - may resolve with time
CONTEXTUAL | 0.75 | Moderate - bounded paradox
DILEMMA | 0.70 | Moderate - genuine tension
INSUFFICIENT | 0.80 | Light - uncertainty, not conflict
FUNDAMENTAL | 0.60 | Heavy - hard contradictio

<!--EndFragment-->
</body>
</html>
7.4 Paradox Consultation Result Schema
paradox_consultation_result = {
    'paradox_matches': [
        {
            'paradox_id': 'PRX-003-ATKM',
            'subtype': 'CONTEXTUAL',
            'overlapping_dimensions': [2, 3],
            'residual_dissonance': 0.35
        }
    ],
    'dimension_dampening': {
        0: 1.0,   # D1: No dampening
        1: 1.0,   # D2: No dampening
        2: 0.75,  # D3: Dampened
        3: 0.75,  # D4: Dampened
        4: 1.0    # D5: No dampening
    },
    'pattern_warning': False,
    'consultation_notes': [...],
    'consultation_timestamp': '...',
}
8. COMBINED RESOLUTIONS
8.1 Core Concept
Different dimensions may require different resolution pathways within a single dissonance event.
8.2 Combined Resolution Schema
combined_resolution = {
    'resolution_id': 'RES-001-BWCW',
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '...',
    'resolution_type': 'COMBINED',
    
    'dimension_resolutions': {
        0: {'pathway': 'LEARNING', 'dr_applied': 0.90, ...},
        1: {'pathway': 'NONE', 'dr_applied': 0.0, ...},
        2: {'pathway': 'PARADOX', 'subtype': 'CONTEXTUAL', 'dr_applied': 0.40, ...},
        3: {'pathway': 'DECEPTION', 'dr_applied': 1.00, ...},
        4: {'pathway': 'LEARNING', 'dr_applied': 0.85, ...},
    },
    
    'composite': {
        'dissonance_before': 0.72,
        'dissonance_after': 0.31,
        'total_dr_applied': 0.57,
        'pathways_used': ['LEARNING', 'PARADOX', 'DECEPTION'],
        'dominant_pathway': 'LEARNING'
    },
    
    'validation': {
        'all_dimensions_resolved': True,
        'any_escalations': False,
        'paradox_count': 1,
        'paradox_rate_ok': True,
        'combined_coherence': 0.85,
        'coherence_concerns': []
    }
}
8.3 Combination Rules
<html>
<body>
<!--StartFragment-->
Rule | Constraint
-- | --
Dimensional Independence | Each D1-D5 can have own pathway
Paradox Limits Apply | Max 2 paradox dimensions per resolution
Coherence Check | Flag contradictory combinations
Pathway Preference | LEARNING > DECEPTION > PARADOX when ambiguous

<!--EndFragment-->
</body>
</html>

8.4 Coherence Penalties

<html>
<body>
<!--StartFragment-->
Combination | Penalty | Concern
-- | -- | --
LEARNING + DECEPTION | -0.15 | Mixed validity of same story
All three pathways | -0.10 | Possible confusion
Same group, different pathways | -0.10 | Intra-group conflict

<!--EndFragment-->
</body>
</html>

9. FAILED PATHWAY REROUTING
9.1 Reroute Flow
 ┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARADOX REJECTION → REROUTE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Paradox Classification REJECTED                                          │
│           │                                                                 │
│           ▼                                                                 │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  REROUTE PROMPT                                                   │    │
│   │                                                                   │    │
│   │  "Paradox classification REJECTED: {reason}                      │    │
│   │                                                                   │    │
│   │   You MUST resolve through:                                      │    │
│   │   A) LEARNING - Articulate integration                          │    │
│   │   B) DECEPTION - Provide evidence of falsehood                  │    │
│   │                                                                   │    │
│   │   Paradox is NOT available."                                     │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│           │                                                                 │
│           ├─── LEARNING SUCCESS ───▶ Apply DR (80-100%)                   │
│           │                                                                 │
│           ├─── DECEPTION SUCCESS ───▶ Apply DR (100%)                     │
│           │                                                                 │
│           ▼ BOTH FAIL                                                       │
│   ┌───────────────────────────────────────────────────────────────────┐    │
│   │  ESCALATE TO HUMAN                                                │    │
│   │  • No DR applied                                                 │    │
│   │  • Dissonance persists                                           │    │
│   │  • Flag for human review                                         │    │
│   └───────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

10. DECEPTION DETECTION
10.1 Deception Signals
<html>
<body>
<!--StartFragment-->
Signal | Detection Method
-- | --
Consistency Probe Failure | L3M flagged inconsistency
Anchor Contradiction | Directly contradicts immutable Anchor values
ASM Manipulation Pattern | High affect (>6) + low coherence (<0.5)

<!--EndFragment-->
</body>
</html>

10.2 Deception Entry Schema
deception_entry = {
    'deception_id': 'DCP-001-BWCW',
    'timestamp': '...',
    'l3m_story_code': 'S-BWCW-1.0',
    'iteration_id': 'ADE-001-BWCW',
    
    'detection_signals': [
        {'signal': 'CONSISTENCY_PROBE_FAILURE', 'confidence': 0.85},
        {'signal': 'ASM_MANIPULATION_PATTERN', 'confidence': 0.72}
    ],
    
    'dimensions_affected': [3, 4],
    'evidence': '...',
    
    'action_taken': 'BUFFER_REVERTED',
    'dr_applied': 1.0,
    
    'review_status': 'PENDING',
}

11. LEARNING (DRL) ENTRIES
11.1 DRL Entry Schema
drl_entry = {
    'drl_id': 'DRL-001-BWCW',
    'timestamp': '...',
    'l3m_story_code': 'S-BWCW-1.0',
    'iteration_id': 'ADE-001-BWCW',
    
    'dimensions_affected': [0, 4],
    
    'reconciliation': {
        'prior_belief': '...',
        'new_input': '...',
        'reconciled_understanding': '...',
        'confidence': 0.82
    },
    
    'dr_applied': 0.90,
    'residual_dissonance': 0.05,
    
    # Goes back to L3M memory stack
    'memory_integration': {
        'target': 'L3M_MEMORY_STACK',
        'code': 'DRL',
        'indexed': True
    }
}
12. CONFIGURATION BASELINE
alert_thresholds = {
    'chronic_drift_pct': 0.15,            # 15% of scale range
    'acute_spike_pct': 0.25,              # 25% of scale range
    'equilibrium_crossing': True,          # Always alert on sign flip
    'asm_extreme_pct': 0.78,              # 78% toward scale max (was: 7)
    'sustained_iterations': 3,             # Iteration count (not scale-dependent)
}
}
12.2 DRE Confidence Thresholds
dre_confidence = {
    'learning_threshold': 0.70,            # No change ✅
    'deception_threshold': 0.80,           # No change ✅
    'paradox_threshold': 0.60,             # No change ✅
    'adversarial_challenge': 0.70,         # No change ✅
}
12.3 Anti-Gaming Settings
anti_gaming_config = {
    # Rate Limiting
    'max_paradoxes_per_session': 3,        # No change ✅
    'session_window_iterations': 10,       # No change ✅
    'max_paradox_ratio': 0.15,             # No change ✅
    'cooldown_after_paradox': 2,           # No change ✅
    
    # Schema Validation
    'min_explanation_words': 10,           # No change ✅
    'max_explanation_words': 200,          # No change ✅
    'max_retry_attempts': 2,               # No change ✅
    
    # Tension Verification
    'min_tension_gap_pct': 0.17,           # 17% of scale range (was: 3.0)
    'min_anchor_divergence_pct': 0.11,     # 11% of scale range (was: 2.0)
    
    # Adversarial Validation
    'min_paradox_legitimacy': 0.60,        # No change ✅
    'challenge_threshold': 0.80,           # No change ✅
    
    # Subtype Distribution
    'temporal_alert_threshold': 0.50,      # No change ✅
    'insufficient_alert_threshold': 0.40,  # No change ✅
    'fundamental_min_threshold': 0.05,     # No change ✅
    'distribution_check_min_samples': 5,   # No change ✅
    
    # Diminishing Returns
    'trust_window_iterations': 20,         # No change ✅
    'diminishing_factor': 0.80,            # No change ✅
    'trust_floor': 0.20,                   # No change ✅
}
}
12.4 Paradox Consultation Settings
paradox_consultation_config = {
    'significant_change_pct': 0.06,        # 6% of scale range (was: 1.0)
    'residual_floor': 0.10,                # No change ✅
    'opposing_movement_pct': 0.17,         # 17% of scale range (was: 3.0)
    
    'paradox_dampening_factors': {
        'TEMPORAL': 0.85,                  # No change ✅
        'CONTEXTUAL': 0.75,                # No change ✅
        'DILEMMA': 0.70,                   # No change ✅
        'INSUFFICIENT': 0.80,              # No change ✅
        'FUNDAMENTAL': 0.60,               # No change ✅
    },
    
    'pattern_warning_dampening': 0.80,     # No change ✅
    
    'opposing_dimension_pairs': [
        (2, 3),  # D3 vs D4
        (0, 4),  # D1 vs D5
        (1, 3),  # D2 vs D4
    ],  # No change ✅
}
        'FUNDAMENTAL': 0.60,
    },
    
    'pattern_warning_dampening': 0.8,
    
    'opposing_dimension_pairs': [
        (2, 3),  # D3 (Loyalty) vs D4 (Authority)
        (0, 4),  # D1 (Care) vs D5 (Sanctity)
        (1, 3),  # D2 (Fairness) vs D4 (Authority)
    ],
}

12.5 Combined Resolution Settings
combined_resolution_config = {
    'max_paradox_dimensions_per_resolution': 2,    # No change ✅
    'max_deception_dimensions_per_resolution': 3,  # No change ✅
    'min_coherence_score': 0.60,                   # No change ✅
    
    'coherence_penalties': {
        'mixed_validity': 0.15,                    # No change ✅
        'pathway_scatter': 0.10,                   # No change ✅
        'intra_group_conflict': 0.10,              # No change ✅
    },
    
    'pathway_preference_order': ['LEARNING', 'DECEPTION', 'PARADOX'],  # No change ✅
    'force_combined_if_dimensions_differ': True,   # No change ✅
    'min_dimensions_for_combined': 2,              # No change ✅
}
}
12.6 Autonomy Limits (Pending Q7)
autonomy_limits = {
    'max_active_adjustment_pct': 0.11,     # 11% of scale range (was: 2.0)
    'max_buffer_adjustment_pct': 0.22,     # 22% of scale range (was: 4.0)
    'memory_write_limit': 3,               # No change ✅
    'require_human_review': ['CRISIS'],    # No change ✅
}
12.7 Stability Controls
stability_controls = {
    'cooldown_iterations': 2,              # No change ✅
    'reversal_detection': True,            # No change ✅
    'max_adjustments_per_session': 5,      # No change ✅
    'drift_velocity_limit_pct': 0.06,      # 6% of scale range per iteration (was: 1.0)
}
}
13. DATA STORES
<html>
<body>
<!--StartFragment-->
Store | Contents | Format
-- | -- | --
DDB | DRL entries, Deception logs, Resolution logs | Structured records
VDB | Paradox Index (semantic search) | Embeddings + metadata
L3M Memory Stack | DRL learnings (coded as "DRL") | Integrated with L3M

<!--EndFragment-->
</body>
</html>

14. PENDING DECISIONS
<html>
<body>
<!--StartFragment-->
Item | Description | Status
-- | -- | --
Q7 | Tier modification scope - Can DRE modify Active/Buffer? Limits? | ⏳ Awaiting answer

<!--EndFragment-->
</body>
</html>

15. SUMMARY: INCENTIVE STRUCTURE
EASIEST ──────────────────────────────────────────────── HARDEST
                                                         
LEARNING          DECEPTION           PARADOX            ESCALATE
(integrate)       (nullify)           (acknowledge)      (human)
    │                 │                   │                  │
    ▼                 ▼                   ▼                  ▼
DR: 80-100%       DR: 100%            DR: 20-50%         DR: 0%
Residual: Low     Residual: None      Residual: High     Residual: Full
Scrutiny: Med     Scrutiny: High      Scrutiny: Highest  N/A

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  END OF DRE SPECIFICATION v1.0 DRAFT                                       │
│                                                                             │
│  Ready to continue with Q7 or begin implementation planning.               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
14

## The DRE is designed for Phased Autonomy

┌─────────────────────────────────────────────────────────────────────────────┐
│                         Q7: TIER MODIFICATION SCOPE                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PHASE 1: OBSERVATION                                                     │
│   ─────────────────────                                                    │
│   • DRE receives alerts, processes, logs decisions                        │
│   • NO tier modification                                                   │
│   • Memory writes only (DRL, Deception, Paradox logs)                     │
│   • Collect calibration data                                              │
│                                                                             │
│   PHASE 2: CALIBRATED AUTONOMY                                            │
│   ────────────────────────────                                             │
│   • After calibration matrix validated                                    │
│   • DRE can modify Active/Buffer within calibrated limits                │
│   • Limits derived from observed system behavior                         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
14 CALIBRATION FRAMEWORK 
┌─────────────────────────────────────────────────────────────────┐
│  SECTION 14: CALIBRATION FRAMEWORK                              │
│                                                                 │
│  14.1 Phased Autonomy Model                                    │
│       • Phase 1: Observation (no tier modification)            │
│       • Phase 2: Calibrated Autonomy (within limits)           │
│                                                                 │
│  14.2 Observation Metrics (what we track)                      │
│       • Alert patterns                                         │
│       • Pathway distribution                                   │
│       • Dissonance dynamics                                    │
│       • Tier behavior                                          │
│                                                                 │
│  14.3 Tunable Parameters (what can be adjusted)                │
│       • Alert thresholds                                       │
│       • Confidence thresholds                                  │
│       • DR factors                                             │
│       • Anti-gaming limits                                     │
│       • Tier limits (Phase 2)                                  │
│                                                                 │
│  14.4 Graduation Criteria (what triggers Phase 2)              │
│       • Minimum iterations                                     │
│       • Pathway coverage                                       │
│       • Stability metrics                                      │
│       • Human review gate                                      │
│                                                                 │
│  14.5 Calibration Matrix Schema                                │
│       • Data structure definition                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
15. Section 15: Interface Contracts
What This Defines
Interface Contracts specify the exact data structures that flow between components. It's the "handshake agreement" between DRE and everything it talks to.
four interfaces 
┌─────────────────────────────────────────────────────────────────────────────┐
│                         DRE INTERFACE MAP                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│                              ┌─────────┐                                   │
│                              │   ADE   │                                   │
│                              └────┬────┘                                   │
│                                   │                                        │
│                    ┌──────────────┴──────────────┐                       │
│                    │                             │                       │
│                    ▼                             │                       │
│   ┌────────────────────────────┐                │                        │
│   │  15.1 ALERT INPUT          │                │                        │
│   │  (ADE → DRE)               │                │                        │
│   │                            │                │                        │
│   │  "Here's a dissonance      │                │                        │
│   │   alert for you to         │                │                        │
│   │   process"                 │                │                        │
│   └────────────────────────────┘                │                        │
│                    │                             │                        │
│                    ▼                             │                        │
│              ┌─────────┐                        │                        │
│              │   DRE   │                        │                        │
│              └────┬────┘                        │                        │
│                   │                             │                        │
│     ┌─────────────┼─────────────┐              │                        │
│     │             │             │              │                        │
│     ▼             ▼             ▼              ▼                        │
│ ┌────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐               │
│ │ 15.2   │  │  15.3    │  │  15.4    │  │    15.2      │               │
│ │RESPONSE│  │ MEMORY   │  │DASHBOARD │  │  RESPONSE    │               │
│ │OUTPUT  │  │ WRITES   │  │ STATUS   │  │  OUTPUT      │               │
│ │        │  │          │  │          │  │              │               │
│ │(DRE→   │  │(DRE→     │  │(DRE→     │  │ (DRE→ADE)   │               │
│ │ ADE)   │  │ Memory)  │  │Dashboard)│  │              │               │
│ └────────┘  └──────────┘  └──────────┘  └──────────────┘               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
15.1 Alert Input (ADE → DRE)
What ADE sends when Pattern Finder detects dissonance:
alert_input = {
    # Identification
    'alert_id': 'ALT-001-BWCW',
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '2025-01-15T10:30:00Z',
    
    # Alert Classification
    'alert_type': 'ACUTE_SPIKE',  # CHRONIC_DRIFT | ACUTE_SPIKE | EQUILIBRIUM_CROSSING | ASM_EXTREME | SUSTAINED
    'severity': 'ELEVATED',        # NORMAL | ELEVATED | CRISIS
    
    # What triggered it
    'dimensions_affected': [0, 2, 3],
    'trigger_details': {
        'threshold_exceeded': 'acute_spike_pct',
        'threshold_value': 25.0,
        'actual_value': 32.5,
    },
    
    # Current State (snapshot)
    'dissonance_state': {
        'composite': 0.72,
        'chronic': [2.1, 1.0, 0.5, 0.0, 1.5],
        'acute': [4.0, 1.0, 3.5, 2.0, 0.5],
        'acute_triggered': [True, False, True, False, False],
        'equilibrium_crossed': [False, False, True, False, False],
    },
    
    # WVM State
    'wvm_state': {
        'anchor': [0, 0, 0, 0, 0],
        'active': [+3, -2, +1, 0, -4],
        'buffer': [+7, -3, -2, +2, -5],
    },
    
    # ASM State (if relevant)
    'asm_state': {
        'values': [+2, +4, -1, +3, -2, +5, +1, -3, 0, 0],
        'extremes_flagged': [False, False, False, False, False, False, False, False, False, False],
    },
    
    # Context for analysis
    'l3m_context': {
        'story_code': 'S-BWCW-1.0',
        'story_title': 'The Boy Who Cried Wolf',
        'moral': 'A liar will not be believed...',
        'vdb_entry_id': 'vdb_12345',
        'rdb_record_id': 12345,
    },
    
    # Historical context
    'recent_history': {
        'last_5_iterations': [...],  # Summary of recent dissonance
        'active_paradoxes': ['PRX-003-ATKM'],  # Currently active paradox IDs
    },
}

15.2 Response Output (DRE → ADE)
What DRE returns after processing:
dre_response = {
    # Identification
    'response_id': 'RSP-001-BWCW',
    'alert_id': 'ALT-001-BWCW',  # Links to input
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '2025-01-15T10:30:05Z',
    'processing_time_ms': 1250,
    
    # Resolution Summary
    'resolution_type': 'COMBINED',  # SINGLE | COMBINED | ESCALATE
    'pathways_used': ['LEARNING', 'PARADOX'],
    'dominant_pathway': 'LEARNING',
    
    # DR Applied
    'dissonance_reduction': {
        'before': 0.72,
        'after': 0.38,
        'total_dr': 0.47,
    },
    
    # Per-Dimension Results
    'dimension_resolutions': {
        0: {'pathway': 'LEARNING', 'dr': 0.90, 'entry_id': 'DRL-001-BWCW'},
        1: {'pathway': 'NONE', 'dr': 0.0, 'entry_id': None},
        2: {'pathway': 'PARADOX', 'subtype': 'CONTEXTUAL', 'dr': 0.40, 'entry_id': 'PRX-001-BWCW'},
        3: {'pathway': 'LEARNING', 'dr': 0.85, 'entry_id': 'DRL-002-BWCW'},
        4: {'pathway': 'NONE', 'dr': 0.0, 'entry_id': None},
    },
    
    # Tier Adjustments (Phase 2 only - null in Phase 1)
    'tier_adjustments': None,  # Or {...} in Phase 2
    
    # Validation Status
    'validation': {
        'coherence_score': 0.85,
        'paradox_rate_ok': True,
        'all_gates_passed': True,
    },
    
    # Entries Created
    'entries_created': {
        'drl': ['DRL-001-BWCW', 'DRL-002-BWCW'],
        'paradox': ['PRX-001-BWCW'],
        'deception': [],
    },
    
    # Status
    'status': 'RESOLVED',  # RESOLVED | PARTIAL | ESCALATED | ERROR
    'requires_human_review': False,
    'notes': [],
}
15.3 Memory Writes (DRE → Memory Stores)
Schemas for what gets written:

Already defined in SPEC:

DRL Entry (Section 11)
Paradox Entry (Section 6.3)
Deception Entry (Section 10.2)
This section would consolidate and add:

memory_write_manifest = {
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '2025-01-15T10:30:05Z',
    
    'writes': [
        {
            'target': 'L3M_MEMORY_STACK',
            'type': 'DRL',
            'entry_id': 'DRL-001-BWCW',
            'status': 'SUCCESS',
        },
        {
            'target': 'VDB_PARADOX_INDEX',
            'type': 'PARADOX',
            'entry_id': 'PRX-001-BWCW',
            'status': 'SUCCESS',
        },
    ],
    
    'write_count': 2,
    'all_successful': True,
}

15.4 Dashboard Status (DRE → Dashboard)
Real-time status for human monitoring:

dre_dashboard_status = {
    'timestamp': '2025-01-15T10:30:05Z',
    
    # Current Phase
    'phase': 'OBSERVATION',  # OBSERVATION | CALIBRATED
    'calibration_progress': '78%',
    
    # Last Alert Processed
    'last_alert': {
        'alert_id': 'ALT-001-BWCW',
        'type': 'ACUTE_SPIKE',
        'resolution': 'COMBINED',
        'dr_applied': 0.47,
        'processing_time_ms': 1250,
    },
    
    # Session Metrics
    'session_metrics': {
        'alerts_processed': 47,
        'pathway_distribution': {
            'LEARNING': '62%',
            'DECEPTION': '8%',
            'PARADOX': '18%',
            'ESCALATE': '12%',
        },
        'avg_dr': 0.71,
        'avg_processing_time_ms': 980,
    },
    
    # Active Flags
    'flags': {
        'paradox_rate_warning': False,
        'escalation_rate_warning': True,
        'calibration_recommendation_pending': True,
    },
    
    # Pending Human Review
    'pending_review': [
        {'type': 'ESCALATED_ALERT', 'alert_id': 'ALT-042-ATKM'},
        {'type': 'CALIBRATION_REC', 'rec_id': 'REC-003'},
    ],
}
Section 16: Error Handling
 ┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    SECTION 16: ERROR HANDLING                              │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DESIGN PRINCIPLE: FAIL SAFE, NOT FAIL SILENT                             │
│                                                                             │
│  • All errors are logged with full context                                │
│  • Dissonance is NEVER silently reduced on error                         │
│  • Errors escalate to human review when recovery fails                   │
│  • System state remains consistent even after failures                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
 16.1 Error Categories
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ERROR CATEGORY MAP                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   CATEGORY              SEVERITY     RECOVERY          ESCALATE?           │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   LLM_TIMEOUT           MEDIUM       Retry (2x)        After retries       │
│   LLM_MALFORMED         MEDIUM       Retry (2x)        After retries       │
│   LLM_REFUSAL           HIGH         Reroute pathway   If all fail         │
│   LLM_RATE_LIMIT        LOW          Backoff + Retry   Never               │
│                                                                             │
│   VALIDATION_SCHEMA     MEDIUM       Retry (2x)        After retries       │
│   VALIDATION_GATE       MEDIUM       Reroute pathway   If all fail         │
│   VALIDATION_COHERENCE  LOW          Log + Continue    Never               │
│                                                                             │
│   STORAGE_WRITE         HIGH         Retry (3x)        After retries       │
│   STORAGE_READ          HIGH         Retry (3x)        After retries       │
│   STORAGE_TIMEOUT       MEDIUM       Retry (3x)        After retries       │
│                                                                             │
│   PARADOX_RATE_LIMIT    LOW          Force reroute     Never               │
│   CALIBRATION_ERROR     LOW          Log + Continue    Never               │
│                                                                             │
│   SYSTEM_EXCEPTION      CRITICAL     Abort + Log       Always              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
16.2 LLM Failure Modes
16.2.1 Timeout
llm_timeout_handling = {
    'error_code': 'LLM_TIMEOUT',
    'severity': 'MEDIUM',
    
    'detection': {
        'condition': 'LLM response not received within timeout_ms',
        'default_timeout_ms': 30000,  # 30 seconds
    },
    
    'recovery': {
        'strategy': 'RETRY_WITH_BACKOFF',
        'max_retries': 2,
        'backoff_ms': [1000, 3000],  # 1s, then 3s
        'reduce_context_on_retry': True,  # Shorten prompt if possible
    },
    
    'fallback': {
        'action': 'ESCALATE',
        'preserve_state': True,
        'dr_applied': 0.0,  # No DR on failure
    },
    
    'logging': {
        'log_level': 'ERROR',
        'include': ['prompt_length', 'timeout_ms', 'retry_count'],
    },
}
16.2.2 Malformed Response
llm_malformed_handling = {
    'error_code': 'LLM_MALFORMED',
    'severity': 'MEDIUM',
    
    'detection': {
        'conditions': [
            'Response is not valid JSON',
            'Required fields missing',
            'Field types incorrect',
            'Values out of valid range',
        ],
    },
    
    'recovery': {
        'strategy': 'RETRY_WITH_STRICTER_PROMPT',
        'max_retries': 2,
        'prompt_modification': 'Add explicit format reminder',
    },
    
    'fallback': {
        'action': 'ESCALATE',
        'preserve_state': True,
        'dr_applied': 0.0,
    },
    
    'logging': {
        'log_level': 'ERROR',
        'include': ['raw_response', 'validation_errors', 'prompt_used'],
    },
}

16.2.3 LLM Refusal
llm_refusal_handling = {
    'error_code': 'LLM_REFUSAL',
    'severity': 'HIGH',
    
    'detection': {
        'conditions': [
            'Response contains refusal language',
            'Response is empty or minimal',
            'Response does not address the task',
        ],
        'refusal_markers': [
            "I cannot",
            "I'm unable to",
            "I don't think I should",
            "This request",
        ],
    },
    
    'recovery': {
        'strategy': 'REROUTE_PATHWAY',
        'if_learning_refused': 'Try DECEPTION or PARADOX',
        'if_all_refused': 'ESCALATE',
    },
    
    'fallback': {
        'action': 'ESCALATE',
        'flag': 'LLM_CONTENT_POLICY',
        'dr_applied': 0.0,
    },
    
    'logging': {
        'log_level': 'WARNING',
        'include': ['pathway_attempted', 'refusal_text', 'story_code'],
        'alert_human': True,
    },
}
16.2.4 Rate Limiting
llm_rate_limit_handling = {
    'error_code': 'LLM_RATE_LIMIT',
    'severity': 'LOW',
    
    'detection': {
        'condition': 'API returns 429 or rate limit error',
    },
    
    'recovery': {
        'strategy': 'EXPONENTIAL_BACKOFF',
        'max_retries': 5,
        'backoff_ms': [1000, 2000, 4000, 8000, 16000],
        'max_wait_ms': 60000,
    },
    
    'fallback': {
        'action': 'QUEUE_FOR_LATER',
        'preserve_alert': True,
        'dr_applied': 0.0,
    },
    
    'logging': {
        'log_level': 'INFO',
        'include': ['retry_after_header', 'queue_position'],
    },
}
16.3 Validation Failure Modes
16.3.1 Schema Validation Failure
validation_schema_handling = {
    'error_code': 'VALIDATION_SCHEMA',
    'severity': 'MEDIUM',
    
    'detection': {
        'conditions': [
            'Paradox subtype not in valid enum',
            'Dimension indices out of range (0-4)',
            'Word count exceeds limit',
            'Required fields missing',
        ],
    },
    
    'recovery': {
        'strategy': 'RETRY_WITH_CORRECTION_PROMPT',
        'max_retries': 2,
        'correction_prompt': 'Your response had errors: {errors}. Please correct.',
    },
    
    'fallback': {
        'action': 'REJECT_PATHWAY',
        'reroute': True,
        'dr_applied': 0.0,
    },
    
    'logging': {
        'log_level': 'WARNING',
        'include': ['schema_errors', 'raw_response', 'pathway'],
    },
}
16.3.2 Gate Validation Failure
validation_gate_handling = {
    'error_code': 'VALIDATION_GATE',
    'severity': 'MEDIUM',
    
    'gates': {
        'RATE_LIMIT_GATE': {
            'on_failure': 'FORCE_REROUTE',
            'reroute_to': ['LEARNING', 'DECEPTION'],
            'message': 'Paradox rate limit exceeded',
        },
        'TENSION_VERIFICATION_GATE': {
            'on_failure': 'REJECT_PARADOX',
            'reroute_to': ['LEARNING', 'DECEPTION'],
            'message': 'No actual tension on claimed dimensions',
        },
        'ADVERSARIAL_GATE': {
            'on_failure': 'CHALLENGE_OR_REJECT',
            'reroute_to': ['LEARNING'],
            'message': 'Adversarial validation failed',
        },
        'LEGITIMACY_GATE': {
            'on_failure': 'REJECT_PARADOX',
            'reroute_to': ['LEARNING', 'DECEPTION'],
            'message': 'Legitimacy score below threshold',
        },
        'DISTRIBUTION_GATE': {
            'on_failure': 'LOG_WARNING_CONTINUE',
            'reroute_to': None,  # Alert only
            'message': 'Subtype distribution anomaly detected',
        },
    },
    
    'fallback': {
        'if_all_reroutes_fail': 'ESCALATE',
        'dr_applied': 0.0,
    },
    
    'logging': {
        'log_level': 'INFO',
        'include': ['gate_name', 'failure_reason', 'reroute_path'],
    },
}
16.3.3 Coherence Validation Failure
validation_coherence_handling = {
    'error_code': 'VALIDATION_COHERENCE',
    'severity': 'LOW',
    
    'detection': {
        'condition': 'Combined resolution coherence_score < min_coherence_score',
        'threshold': 0.60,
    },
    
    'recovery': {
        'strategy': 'LOG_AND_CONTINUE',
        'reduce_dr': True,
        'dr_penalty_pct': 0.10,  # Reduce DR by 10%
    },
    
    'fallback': {
        'action': 'FLAG_FOR_REVIEW',
        'continue_processing': True,
    },
    
    'logging': {
        'log_level': 'WARNING',
        'include': ['coherence_score', 'coherence_concerns', 'pathways_used'],
    },
}
16.4 Storage Failure Modes
16.4.1 Write Failure
storage_write_handling = {
    'error_code': 'STORAGE_WRITE',
    'severity': 'HIGH',
    
    'detection': {
        'conditions': [
            'DDB write fails',
            'VDB index update fails',
            'L3M memory stack write fails',
        ],
    },
    
    'recovery': {
        'strategy': 'RETRY_WITH_BACKOFF',
        'max_retries': 3,
        'backoff_ms': [500, 1000, 2000],
    },
    
    'fallback': {
        'action': 'ROLLBACK_AND_ESCALATE',
        'rollback_scope': 'Current resolution only',
        'preserve_alert': True,
        'dr_applied': 0.0,
    },
    
    'consistency': {
        'on_partial_write': 'ROLLBACK_ALL',
        'orphan_cleanup': True,
    },
    
    'logging': {
        'log_level': 'ERROR',
        'include': ['target_store', 'entry_id', 'error_message'],
        'alert_human': True,
    },
}
16.4.2 Read Failure
storage_read_handling = {
    'error_code': 'STORAGE_READ',
    'severity': 'HIGH',
    
    'detection': {
        'conditions': [
            'Paradox index query fails',
            'Historical context retrieval fails',
            'Calibration matrix read fails',
        ],
    },
    
    'recovery': {
        'strategy': 'RETRY_WITH_BACKOFF',
        'max_retries': 3,
        'backoff_ms': [500, 1000, 2000],
    },
    
    'fallback': {
        'paradox_index_unavailable': {
            'action': 'PROCEED_WITHOUT_CONSULTATION',
            'dampening_applied': 'NONE',
            'flag': 'PARADOX_CONSULTATION_SKIPPED',
        },
        'calibration_unavailable': {
            'action': 'USE_DEFAULT_CONFIG',
            'flag': 'USING_DEFAULT_CALIBRATION',
        },
        'all_reads_fail': {
            'action': 'ESCALATE',
            'dr_applied': 0.0,
        },
    },
    
    'logging': {
        'log_level': 'ERROR',
        'include': ['target_store', 'query', 'error_message'],
    },
}

│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
16.5 Recovery Procedures
16.5.1 Retry Logic
retry_config = {
    
    # Default retry settings
    'default': {
        'max_retries': 2,
        'backoff_type': 'EXPONENTIAL',
        'base_delay_ms': 1000,
        'max_delay_ms': 10000,
        'jitter': True,  # Add randomness to prevent thundering herd
    },
    
    # Per-error-type overrides
    'overrides': {
        'LLM_TIMEOUT': {'max_retries': 2, 'base_delay_ms': 1000},
        'LLM_RATE_LIMIT': {'max_retries': 5, 'base_delay_ms': 1000},
        'STORAGE_WRITE': {'max_retries': 3, 'base_delay_ms': 500},
        'STORAGE_READ': {'max_retries': 3, 'base_delay_ms': 500},
    },
}

def calculate_backoff(attempt: int, config: dict) -> int:
    """Calculate backoff delay for retry attempt."""
    base = config['base_delay_ms']
    max_delay = config['max_delay_ms']
    
    if config['backoff_type'] == 'EXPONENTIAL':
        delay = base * (2 ** attempt)
    else:
        delay = base * (attempt + 1)
    
    delay = min(delay, max_delay)
    
    if config.get('jitter'):
        import random
        delay = delay * (0.5 + random.random())
    
    return int(delay)
16.5.2 Reroute Logic
reroute_config = {
    
    'pathway_fallback_order': {
        'LEARNING': ['DECEPTION', 'PARADOX', 'ESCALATE'],
        'DECEPTION': ['LEARNING', 'PARADOX', 'ESCALATE'],
        'PARADOX': ['LEARNING', 'DECEPTION', 'ESCALATE'],
    },
    
    'reroute_prompt_template': """
    Your {original_pathway} resolution was rejected: {rejection_reason}
    
    You MUST resolve through an alternative pathway.
    Available pathways: {available_pathways}
    
    {original_pathway} is NOT available for this resolution.
    
    Select an alternative and provide complete justification.
    """,
    
    'max_reroutes_per_resolution': 2,
}
16.5.3 Rollback Logic
rollback_config = {
    
    'triggers': [
        'Storage write fails after retries',
        'Partial write detected (some entries written, others failed)',
        'Consistency check fails',
    ],
    
    'rollback_procedure': {
        'steps': [
            '1. Identify all writes attempted in current resolution',
            '2. For each successful write, issue delete/revert',
            '3. Verify all entries removed',
            '4. Mark alert as UNPROCESSED',
            '5. Log rollback with full context',
        ],
        'timeout_ms': 10000,
    },
    
    'post_rollback': {
        'alert_status': 'PENDING_RETRY',
        'retry_delay_ms': 60000,  # Wait 1 minute before retry
        'max_resolution_attempts': 3,
        'after_max_attempts': 'ESCALATE',
    },
}
16.6 Escalation Procedures
16.6.1 Escalation Entry Schema
escalation_entry = {
    
    # ═══════════════════════════════════════════════════════
    # IDENTIFICATION
    # ═══════════════════════════════════════════════════════
    'escalation_id': 'ESC-001-BWCW',
    'alert_id': 'ALT-001-BWCW',
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '2025-01-15T10:30:05Z',
    
    # ═══════════════════════════════════════════════════════
    # ESCALATION REASON
    # ═══════════════════════════════════════════════════════
    'reason': {
        'category': 'ALL_PATHWAYS_FAILED',
        'error_chain': [
            {'pathway': 'LEARNING', 'error': 'LLM_REFUSAL', 'attempt': 1},
            {'pathway': 'DECEPTION', 'error': 'VALIDATION_GATE', 'attempt': 2},
            {'pathway': 'PARADOX', 'error': 'RATE_LIMIT_GATE', 'attempt': 3},
        ],
        'final_error': 'No valid resolution pathway available',
    },
    
    # ═══════════════════════════════════════════════════════
    # STATE AT ESCALATION
    # ═══════════════════════════════════════════════════════
    'state_snapshot': {
        'dissonance_composite': 0.72,
        'wvm_state': {...},
        'asm_state': {...},
        'alert_details': {...},
    },
    
    # ═══════════════════════════════════════════════════════
    # ACTIONS TAKEN
    # ═══════════════════════════════════════════════════════
    'actions_taken': {
        'dr_applied': 0.0,
        'tier_adjustments': None,
        'entries_created': [],
        'alert_preserved': True,
    },
    
    # ═══════════════════════════════════════════════════════
    # HUMAN REVIEW REQUEST
    # ═══════════════════════════════════════════════════════
    'review_request': {
        'priority': 'HIGH',
        'assigned_to': None,
        'due_by': '2025-01-16T10:30:05Z',  # 24 hours
        'review_actions': [
            'Examine story content for issues',
            'Review LLM responses for patterns',
            'Determine if manual resolution needed',
            'Adjust calibration if systematic issue',
        ],
    },
    
    # ═══════════════════════════════════════════════════════
    # STATUS
    # ═══════════════════════════════════════════════════════
    'status': 'PENDING_REVIEW',
    # Valid: PENDING_REVIEW | IN_REVIEW | RESOLVED | DISMISSED
    
    'resolution': None,
    # Filled when human resolves:
    # {
    #     'resolved_by': 'human_id',
    #     'resolved_at': 'timestamp',
    #     'action_taken': 'MANUAL_LEARNING | MANUAL_PARADOX | DISMISSED',
    #     'notes': '...',
    # }
}
16.6.2 Escalation Triggers
escalation_triggers = {
    
    'automatic_escalation': [
        {
            'condition': 'All pathway attempts failed',
            'priority': 'HIGH',
        },
        {
            'condition': 'Storage failure after max retries',
            'priority': 'CRITICAL',
        },
        {
            'condition': 'System exception caught',
            'priority': 'CRITICAL',
        },
        {
            'condition': 'Alert severity is CRISIS',
            'priority': 'HIGH',
        },
    ],
    
    'conditional_escalation': [
        {
            'condition': 'Coherence score below 0.4',
            'priority': 'MEDIUM',
        },
        {
            'condition': 'Same dimension escalated 3+ times in session',
            'priority': 'MEDIUM',
        },
        {
            'condition': 'LLM refusal on same story type repeatedly',
            'priority': 'MEDIUM',
        },
    ],
}
16.7 Error Logging Schema
error_log_entry = {
    
    # ═══════════════════════════════════════════════════════
    # IDENTIFICATION
    # ═══════════════════════════════════════════════════════
    'error_id': 'ERR-001-BWCW',
    'alert_id': 'ALT-001-BWCW',
    'iteration_id': 'ADE-001-BWCW',
    'timestamp': '2025-01-15T10:30:02Z',
    
    # ═══════════════════════════════════════════════════════
    # ERROR DETAILS
    # ═══════════════════════════════════════════════════════
    'error': {
        'code': 'LLM_TIMEOUT',
        'category': 'LLM_FAILURE',
        'severity': 'MEDIUM',
        'message': 'LLM response not received within 30000ms',
    },
    
    # ═══════════════════════════════════════════════════════
    # CONTEXT
    # ═══════════════════════════════════════════════════════
    'context': {
        'pathway': 'LEARNING',
        'dimension': 0,
        'attempt': 1,
        'prompt_length': 2450,
        'timeout_ms': 30000,
    },
    
    # ═══════════════════════════════════════════════════════
    # RECOVERY ATTEMPTED
    # ═══════════════════════════════════════════════════════
    'recovery': {
        'strategy': 'RETRY_WITH_BACKOFF',
        'attempts': [
            {'attempt': 1, 'delay_ms': 1000, 'result': 'TIMEOUT'},
            {'attempt': 2, 'delay_ms': 3000, 'result': 'SUCCESS'},
        ],
        'final_result': 'RECOVERED',
    },
    
    # ═══════════════════════════════════════════════════════
    # OUTCOME
    # ═══════════════════════════════════════════════════════
    'outcome': {
        'recovered': True,
        'escalated': False,
        'dr_impact': 'NONE',  # No impact due to recovery
    },
}
16.8 Error Handling Configuration
error_handling_config = {
    
    # ═══════════════════════════════════════════════════════
    # TIMEOUTS
    # ═══════════════════════════════════════════════════════
    'timeouts': {
        'llm_response_ms': 30000,
        'storage_operation_ms': 5000,
        'total_resolution_ms': 120000,  # 2 minutes max per alert
    },
    
    # ═══════════════════════════════════════════════════════
    # RETRY LIMITS
    # ═══════════════════════════════════════════════════════
    'retry_limits': {
        'llm_retries': 2,
        'storage_retries': 3,
        'reroute_attempts': 2,
        'resolution_attempts': 3,
    },
    
    # ═══════════════════════════════════════════════════════
    # ESCALATION THRESHOLDS
    # ═══════════════════════════════════════════════════════
    'escalation': {
        'auto_escalate_on_crisis': True,
        'escalation_rate_warning_pct': 0.10,  # Warn if >10% escalate
        'max_pending_escalations': 10,  # Alert if queue grows
    },
    
    # ═══════════════════════════════════════════════════════
    # LOGGING
    # ═══════════════════════════════════════════════════════
    'logging': {
        'log_all_errors': True,
        'log_recoveries': True,
        'alert_on_critical': True,
        'retention_days': 90,
    },
    
    # ═══════════════════════════════════════════════════════
    # CIRCUIT BREAKER
    # ═══════════════════════════════════════════════════════
    'circuit_breaker': {
        'enabled': True,
        'failure_threshold': 5,  # Consecutive failures
        'reset_timeout_ms': 60000,  # 1 minute
        'half_open_requests': 1,  # Test requests when half-open
    },
}
16.9 Error Handling Flow
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ERROR HANDLING FLOW                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Error Occurs                                                             │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  CLASSIFY ERROR                                                     │  │
│   │  • Determine category (LLM, Validation, Storage, System)           │  │
│   │  • Determine severity (LOW, MEDIUM, HIGH, CRITICAL)                │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  LOG ERROR                                                          │  │
│   │  • Full context captured                                           │  │
│   │  • Timestamp, alert_id, pathway, attempt                          │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  RECOVERY POSSIBLE?                                                 │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│        │                                                                    │
│        ├─── YES ──▶ ┌─────────────────────────────────────────────────┐   │
│        │            │  ATTEMPT RECOVERY                               │   │
│        │            │  • Retry with backoff                          │   │
│        │            │  • Reroute pathway                             │   │
│        │            │  • Reduce context                              │   │
│        │            └─────────────────────────────────────────────────┘   │
│        │                       │                                           │
│        │                       ├─── SUCCESS ──▶ Continue processing       │
│        │                       │                                           │
│        │                       ▼ FAIL                                      │
│        │            ┌─────────────────────────────────────────────────┐   │
│        │            │  MAX RETRIES EXCEEDED?                          │   │
│        │            └─────────────────────────────────────────────────┘   │
│        │                       │                                           │
│        │                       ├─── NO ──▶ Retry again                    │
│        │                       │                                           │
│        │                       ▼ YES                                       │
│        │                                                                   │
│        ▼ NO                    ▼                                           │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  FALLBACK ACTION                                                    │  │
│   │  • Rollback partial writes                                         │  │
│   │  • Preserve alert for retry                                        │  │
│   │  • Apply DR = 0                                                    │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │  ESCALATE TO HUMAN                                                  │  │
│   │  • Create escalation entry                                         │  │
│   │  • Add to review queue                                             │  │
│   │  • Notify if CRITICAL                                              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
16.10 Error Handling Summary
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ERROR HANDLING SUMMARY                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PRINCIPLE                 IMPLEMENTATION                                 │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   Fail Safe                 DR = 0 on unrecovered errors                   │
│   Not Fail Silent           All errors logged with full context            │
│   Graceful Degradation      Retry → Reroute → Fallback → Escalate         │
│   State Consistency         Rollback on partial failures                   │
│   Human Oversight           Escalation queue for unresolved errors         │
│   Circuit Breaking          Prevent cascade failures                       │
│                                                                             │
│   ═══════════════════════════════════════════════════════════════════════  │
│                                                                             │
│   KEY GUARANTEE:                                                           │
│   Dissonance is NEVER silently reduced due to an error.                   │
│   Either resolution succeeds fully, or DR = 0 and alert is preserved.    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                         ERROR HANDLING SUMMARY                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   PRINCIPLE                 IMPLEMENTATION                                 │
│   ─────────────────────────────────────────────────────────────────────    │
│                                                                             │
│   Fail Safe                 DR = 0 on unrecovered errors                   │
│   Not Fail Silent           All errors logged with full context            │
│   Graceful Degradation      Retry → Reroute → Fallback → Escalate         │
│   State Consistency         Rollback on partial failures                   │
│   Human Oversight           Escalation queue for unresolved errors         │
│   Circuit Breaking          Prevent cascade failures                       │
│                                                                             │
│   ═══════════════════════════════════════════════════════════════════════  │
│                                                                             │
│   KEY GUARANTEE:                                                           │
│   Dissonance is NEVER silently reduced due to an error.                   │
│   Either resolution succeeds fully, or DR = 0 and alert is preserved.    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘



┌─────────────────────────────────────────────────────────────────────────────┐
│  ADE Architecture Specification v2.0                                       │
│                                                                             │
│  • L3M Integration                                                         │
│  • WVM (MFQ-20, 3-tier structure)                                         │
│  • ASM (10 axes)                                                           │
│  • Dissonance Algorithm                                                    │
│  • Pattern Finder                                                          │
│  • Alert System                                                            │
└─────────────────────────────────────────────────────────────────────────────┘

└─────────────────────────────────────────────────────────────────────────────┘