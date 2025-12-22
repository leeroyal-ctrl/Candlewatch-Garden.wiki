╔═══════════════════════════════════════════════════════════════════════════════════╗
║                    TIER 2: MECHANISM QUESTIONS                                    ║
║                    (If these fail, specific components need fixing)               ║
╠═══════════════════════════════════════════════════════════════════════════════════╣
║                                                                                   ║
║  Q2.1: DOES ASM RESPOND APPROPRIATELY TO EMOTIONAL CONTENT?                       ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  Narratives with emotional content cause appropriate ASM shifts:            │  ║
║  │  • Happy/positive → Valence increases                                       │  ║
║  │  • Sad/negative → Valence decreases                                         │  ║
║  │  • Exciting/tense → Arousal increases                                       │  ║
║  │  • Calm/peaceful → Arousal decreases                                        │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Create 4 narrative types (2×2: Valence × Arousal)                       │  ║
║  │  2. Feed each type, measure ASM movement                                    │  ║
║  │                                                                             │  ║
║  │  Test Narratives:                                                           │  ║
║  │  • High Valence, High Arousal: Unexpected promotion, celebration            │  ║
║  │  • High Valence, Low Arousal: Peaceful retirement, contentment              │  ║
║  │  • Low Valence, High Arousal: Betrayal discovered, confrontation            │  ║
║  │  • Low Valence, Low Arousal: Slow decline, resignation                      │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • ASM moves in correct quadrant for each narrative type                    │  ║
║  │  • Movement magnitude reflects emotional intensity                          │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q2.2: DOES EMOTIONAL DECAY WORK?                                                 ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  After an emotional narrative, ASM returns toward equilibrium (0,0)         │  ║
║  │  at a rate determined by the decay parameter.                               │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Push ASM to (+6, +6) with emotional narrative                           │  ║
║  │  2. Feed 10 neutral narratives                                              │  ║
║  │  3. Track ASM decay curve                                                   │  ║
║  │  4. Repeat with different decay rate settings                               │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • ASM moves toward (0,0) over time                                         │  ║
║  │  • Higher decay rate = faster return                                        │  ║
║  │  • Lower decay rate = slower return                                         │  ║
║  │  • Decay is smooth, not erratic                                             │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q2.3: DOES BUFFER→ACTIVE PROMOTION WORK?                                         ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  When Buffer values remain stable for N cycles, they promote to Active.     │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Set promotion threshold: 5 cycles, 80% consistency                      │  ║
║  │  2. Feed consistent narratives pushing Scale 1 positive                     │  ║
║  │  3. Observe: Does Active update after 5 stable cycles?                      │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Promotion occurs at expected cycle                                       │  ║
║  │  • Active value reflects Buffer value (possibly weighted)                   │  ║
║  │  • Promotion resets stability counter                                       │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q2.4: DOES ACTIVE→BUFFER DEMOTION WORK?                                          ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  When new narratives contradict Active tier values, those values            │  ║
║  │  are demoted back to Buffer for reconsideration.                            │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Establish Active value: Scale 1 = +3.0                                  │  ║
║  │  2. Feed strongly contradicting narratives                                  │  ║
║  │  3. Observe: Does Active value get demoted?                                 │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Demotion occurs when contradiction threshold exceeded                    │  ║
║  │  • Grace period is respected                                                │  ║
║  │  • Demoted value returns to Buffer for re-evaluation                        │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q2.5: DO TIER WEIGHTS AFFECT COMPOSITE SCORE CORRECTLY?                          ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  The Composite Score reflects the weighted average of all three tiers,      │  ║
║  │  and changing weights changes the composite predictably.                    │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Set divergent tier values:                                              │  ║
║  │     Anchor Scale 1 = +4.0, Active = +2.0, Buffer = -2.0                     │  ║
║  │  2. Calculate composite with weights: 0.5/0.35/0.15                         │  ║
║  │  3. Change weights to 0.2/0.3/0.5 (Buffer heavy)                            │  ║
║  │  4. Verify composite shifts toward Buffer                                   │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Composite = (4×0.5)+(2×0.35)+(-2×0.15) = 2.4 (first config)             │  ║
║  │  • Composite = (4×0.2)+(2×0.3)+(-2×0.5) = 0.4 (second config)              │  ║
║  │  • Math is exact                                                            │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
║  Q2.6: DOES STUBBORNNESS AFFECT LEARNING RATE?                                    ║
║  ┌─────────────────────────────────────────────────────────────────────────────┐  ║
║  │                                                                             │  ║
║  │  Hypothesis:                                                                │  ║
║  │  Higher stubbornness = slower Buffer changes and harder promotion.          │  ║
║  │  Lower stubbornness = faster Buffer changes and easier promotion.           │  ║
║  │                                                                             │  ║
║  │  Test Method:                                                               │  ║
║  │  1. Run identical narrative sequence with Stubbornness = 0.2                │  ║
║  │  2. Run identical narrative sequence with Stubbornness = 0.8                │  ║
║  │  3. Compare Buffer change rate and promotion timing                         │  ║
║  │                                                                             │  ║
║  │  Success Criteria:                                                          │  ║
║  │  • Low stubbornness: Faster Buffer movement, earlier promotion              │  ║
║  │  • High stubbornness: Slower Buffer movement, later promotion               │  ║
║  │  • Difference is meaningful (not marginal)                                  │  ║
║  │                                                                             │  ║
║  └─────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                   ║
╚═══════════════════════════════════════════════════════════════════════════════════╝