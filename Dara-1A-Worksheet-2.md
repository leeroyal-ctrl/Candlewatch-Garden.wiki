markdown
## Key Specs (Reference)

**Architecture:**
- Three-tier worldview: Anchor (immutable), Active (slow), Buffer (fast)
- 5 dimensions: [Care, Fairness, Loyalty, Authority, Purity] = [6,4,3,7,5]
- Dissonance = variance across tiers
- Learning rates: Buffer=0.3, Active=0.05

**Modules:**
1. WVM (Worldview Module) - manages three tiers
2. Memory - stores episodes
3. Pattern Analyzer - classifies trajectories (excursion-return, sustained-shift, etc.)
4. ASM - Affect Grid (valence/arousal) from dissonance
5. Dissonance Register - tracks baseline, alerts
6. DRM - [TO BE DESIGNED] action selection + learning

**Input:** Folk tales with moral lessons
**Goal (Q1A):** Prove dissonance is functional signal that drives adaptive strategies

**Current Status:**
- WVM, Memory, Pattern Analyzer, ASM, Register: Designed ✅
- DRM: Incomplete ⚠️ (need to finalize action space, learning algorithm, reward function)