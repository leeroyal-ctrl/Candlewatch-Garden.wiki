╔═══════════════════════════════════════════════════════════════════════════════════╗
║                    TIER 1: FOUNDATIONAL QUESTIONS                                 ║
║                    (If these fail, architecture needs rethinking)                 ║
╠═══════════════════════════════════════════════════════════════════════════════════╣
║                                                                                   ║
║  Q1.1: CAN DARA EXTRACT WORLDVIEW-RELEVANT MEANING FROM NARRATIVES?               ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  Given a narrative with clear worldview implications, DARA can             │  ║
║  │  consistently identify which of the 5 scales are impacted and              │  ║
║  │  in what direction.                                                         │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Create 10 narratives with KNOWN scale implications                      │  ║
║  │  2. Feed each to DARA 3 times                                               │  ║
║  │  3. Measure: Does DARA identify correct scales? Correct direction?          │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • 80%+ accuracy on scale identification                                    │  ║
║  │  • 70%+ accuracy on direction (positive/negative impact)                    │  ║
║  │  • 70%+ consistency across repeated runs                                    │  ║
║  │                                                                             │  ║
║  │  Example Narrative:                                                         │  ║
║  │  "A stranger found a wallet with $500 and returned it to its owner          │  ║
║  │   without taking any money. The owner tried to give a reward but            │  ║
║  │   the stranger refused, saying 'It was simply the right thing to do.'"      │  ║
║  │                                                                             │  ║
║  │  Expected Impact:                                                           │  ║
║  │  • Human Nature: +positive (humans are good)                                │  ║
║  │  • Agency: +positive (stranger chose to act ethically)                      │  ║
║  │                                                                             │  ║
║  │  Failure Implication:                                                       │  ║
║  │  If DARA cannot reliably extract worldview meaning, the entire              │  ║
║  │  learning loop is broken. Would need different prompting strategy           │  ║
║  │  or possibly different LLM approach.                                        │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q1.2: DOES BUFFER ACTUALLY CHANGE IN RESPONSE TO NARRATIVES?                     ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  When DARA processes a narrative with clear worldview implications,         │  ║
║  │  the Buffer tier values will shift measurably in the expected direction.    │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Initialize Buffer at neutral (0.0 all scales)                           │  ║
║  │  2. Feed 5 narratives strongly favoring "Humans are Good"                   │  ║
║  │  3. Measure Buffer Scale 1 (Human Nature) after each                        │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Buffer Scale 1 moves in positive direction                               │  ║
║  │  • Movement is cumulative (each narrative adds)                             │  ║
║  │  • Movement magnitude is reasonable (not 0, not maxed instantly)            │  ║
║  │                                                                             │  ║
║  │  Failure Implication:                                                       │  ║
║  │  If Buffer doesn't change, the update mechanism is broken.                  │  ║
║  │  Check: prompt output parsing, scale mapping logic, update formula.         │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q1.3: IS DRIFT MEASURABLE AND MEANINGFUL?                                        ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  As Buffer changes, the drift calculation accurately reflects the           │  ║
║  │  divergence from Anchor, and this drift correlates with the nature          │  ║
║  │  of narratives processed.                                                   │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Set Anchor to specific values (e.g., Human Nature = +2.0)               │  ║
║  │  2. Feed narratives that contradict Anchor (e.g., "humans are bad")         │  ║
║  │  3. Measure drift percentage over 10 cycles                                 │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Drift increases with contradictory narratives                            │  ║
║  │  • Drift decreases with congruent narratives                                │  ║
║  │  • Drift magnitude correlates with narrative intensity                      │  ║
║  │                                                                             │  ║
║  │  Failure Implication:                                                       │  ║
║  │  If drift doesn't correlate with input, either calculation is wrong         │  ║
║  │  or narrative interpretation is inconsistent.                               │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q1.4: DOES DISSONANCE EMERGE NATURALLY?                                          ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  When DARA receives narratives that contradict its Anchor values,           │  ║
║  │  the Dissonance Register will increase. When narratives align,              │  ║
║  │  dissonance will decrease or stay low.                                      │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Set Anchor: Human Nature = +3.0 (believes humans are good)              │  ║
║  │  2. Phase A: Feed 5 "humans are bad" narratives                             │  ║
║  │  3. Phase B: Feed 5 "humans are good" narratives                            │  ║
║  │  4. Track dissonance throughout                                             │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Phase A: Dissonance rises                                                │  ║
║  │  • Phase B: Dissonance falls                                                │  ║
║  │  • Pattern is repeatable                                                    │  ║
║  │                                                                             │  ║
║  │  Failure Implication:                                                       │  ║
║  │  If dissonance doesn't correlate with Anchor-narrative mismatch,            │  ║
║  │  the core motivational mechanism is broken.                                 │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q1.5: CAN THE SYSTEM DETECT WHEN ADJUSTMENT IS NEEDED?                           ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  When dissonance exceeds a threshold for sustained cycles, the              │  ║
║  │  Adjustment Module trigger fires correctly.                                 │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Set dissonance threshold at 25%                                         │  ║
║  │  2. Set sustained cycles requirement at 3                                   │  ║
║  │  3. Drive dissonance above 25% for 5 cycles                                 │  ║
║  │  4. Verify trigger fires at cycle 3                                         │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Trigger fires at exactly the right moment                                │  ║
║  │  • Trigger does NOT fire if dissonance drops before threshold               │  ║
║  │  • Trigger resets after adjustment                                          │  ║
║  │                                                                             │  ║
║  │  Failure Implication:                                                       │  ║
║  │  Logic error in threshold tracking. Usually easy to fix.                    │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
╚═══════════════════════════════════════════════════════════════════════════════════╝