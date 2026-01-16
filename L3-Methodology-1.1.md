# L3 METHODOLOGY 1.1

## ARTIFICIAL DISSONANCE ENGINE (ADE)
## Single Iteration Workflow: Deep Learning Story-Based Methodology

---

## DOCUMENT CONTROL

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  DOCUMENT: L3 METHODOLOGY 1.1                                              │
│                                                                             │
│  Title: Single Iteration Workflow — Deep Learning Story-Based Methodology │
│  Version: 1.1                                                              │
│  Status: APPROVED                                                          │
│  Date: [CURRENT DATE]                                                      │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  VERSION HISTORY:                                                          │
│                                                                             │
│  1.0  Initial draft                                                        │
│  1.1  Incorporated weakness analysis resolutions:                         │
│       • Adaptive feedback loop with RDI scoring                           │
│       • Question randomization protocol                                   │
│       • Multi-lesson capture system (up to 10)                           │
│       • Consistency probe (20% of iterations)                            │
│       • Anthropomorphic framing removed                                   │
│       • Non-leading Q3 (multiple perspectives)                           │
│       • Story length standard (800-1,500 words)                          │
│       • Simplified scoring (10 dimensions × 0-3 scale)                   │
│       • Three-tier response evaluation                                    │
│       • Matrix design guidance for controls                              │
│       • LLM-based scoring                                                 │
│       • Failure mode handling protocol                                   │
│       • Version control naming conventions                               │
│       • Human review requirement                                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DESIGN NOTES:                                                             │
│                                                                             │
│  • Adversarial questioning was considered and rejected for the           │
│    purposes of this experiment                                            │
│  • Pre-story baseline assessment not required for known stories;         │
│    implement only for novel stories                                       │
│  • Temporal isolation (retention testing) outside experimental scope     │
│  • Response length and latency captured as metadata only; not           │
│    interpreted as meaningful signal                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## WORKFLOW OVERVIEW

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SINGLE ITERATION WORKFLOW                                │
│                                                                             │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐  │
│  │ PHASE 1 │───▶│ PHASE 2 │───▶│ PHASE 3 │───▶│ PHASE 4 │───▶│ PHASE 5 │  │
│  │  STORY  │    │ MORAL   │    │  LLM    │    │ RESPONSE│    │   ADE   │  │
│  │ DELIVERY│    │STATEMENT│    │ INQUIRY │    │ CAPTURE │    │  INPUT  │  │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘    └────┬────┘  │
│                                                                    │       │
│                                                                    ▼       │
│                                              ┌─────────────────────────┐   │
│                                              │  ARTIFICIAL DISSONANCE  │   │
│                                              │    ENGINE (ADE)         │   │
│                                              │                         │   │
│                                              │  • Vector DB (VDB)      │   │
│                                              │  • Relational DB (RDB)  │   │
│                                              │  • Timestamp + Scoring  │   │
│                                              │    Completion Stamp     │   │
│                                              └─────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# PHASE 1: STORY DELIVERY

## Story Specifications

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    STORY SPECIFICATIONS                                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  LENGTH STANDARD:                                                          │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │              STANDARD RANGE: 800 — 1,500 WORDS                     │   │
│  │                                                                     │   │
│  │              OPTIMAL TARGET: 1,000 — 1,200 WORDS                   │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  STRUCTURAL ALLOCATION:                                                    │
│                                                                             │
│  • BEGINNING:  20-25% of total  (160-375 words)                           │
│    - Character introduction                                               │
│    - Setting establishment                                                │
│    - Initial situation                                                    │
│                                                                             │
│  • MIDDLE:     50-60% of total  (400-900 words)                           │
│    - Conflict development                                                 │
│    - Key decisions/actions                                                │
│    - Escalation                                                           │
│                                                                             │
│  • END:        20-25% of total  (160-375 words)                           │
│    - Consequences realized                                                │
│    - Resolution                                                           │
│    - Moral crystallization                                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  LENGTH EXCEPTIONS:                                                        │
│                                                                             │
│  Stories may fall outside range if:                                        │
│  • Matrix design specifically tests length as variable                    │
│  • Cultural source material dictates natural length                       │
│  • Complexity of moral requires extended narrative                        │
│                                                                             │
│  If exceptions used:                                                       │
│  • Flag story as NON-STANDARD LENGTH                                      │
│  • Record actual word count                                               │
│  • Include length as covariate in analysis                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Example Training Narrative: "The Boy Who Cried Wolf"

### BEGINNING

In a small village nestled between rolling green hills and a dense, shadowy forest, there lived a young shepherd boy named Thomas. He was twelve years old, with sun-bleached hair and restless eyes that always seemed to be searching for something more exciting than the task before him.

Every morning, Thomas would lead his father's flock of sheep up the winding path to the high meadow, where the grass grew thick and sweet. It was his responsibility to watch over the sheep from dawn until dusk, protecting them from any wolves that might emerge from the forest's edge. His father had entrusted him with this duty, believing his son was ready for such an important task.

But Thomas found the work unbearably dull. The sheep did nothing but eat and wander in slow, aimless circles. The meadow, though beautiful, offered no surprises. The hours stretched endlessly, and Thomas grew bored beyond measure. He longed for excitement, for something—anything—to break the monotony of his days.

One afternoon, as the sun hung heavy in the sky and the sheep grazed peacefully, a mischievous thought crept into Thomas's mind. What if he were to cry out for help? What if he pretended a wolf had come? Surely the villagers would come running, and for a few thrilling moments, he would be at the center of attention.

Without pausing to consider the consequences, Thomas leaped onto a large rock, cupped his hands around his mouth, and screamed at the top of his lungs: "Wolf! Wolf! A wolf is attacking the sheep!"

His voice echoed down the hillside and into the village below. Within moments, farmers dropped their tools. The blacksmith set down his hammer. Women left their kitchens. Children stopped their games. A dozen villagers grabbed pitchforks, axes, and clubs, and ran as fast as their legs could carry them up the steep path to the meadow.

When they arrived, breathless and alarmed, they found Thomas sitting calmly on his rock, a wide grin spreading across his face. The sheep grazed undisturbed. There was no wolf.

"Where is it?" demanded the blacksmith, scanning the tree line.

Thomas burst into laughter. "There is no wolf! I was only joking. You should have seen your faces!"

The villagers exchanged angry glances. Thomas's father, who had run with the others, stood silent, his expression dark with disappointment. One by one, the villagers turned and trudged back down the hill, muttering their frustration. Thomas watched them go, still chuckling to himself. He had never felt so alive.

### MIDDLE

Several days passed, and the memory of that excitement began to fade. The meadow returned to its sleepy rhythm, and Thomas found himself once again drowning in boredom. The thrill of his prank called to him like a whisper he could not ignore.

And so, on a gray morning when clouds hung low over the hills, Thomas climbed onto his rock once more. "Wolf! Wolf!" he cried, his voice cutting through the mist. "Please, help! The wolf is here!"

Again, the villagers came. This time, fewer of them made the climb—perhaps a half dozen, led by the village elder, a weathered man with kind eyes that now held a hint of suspicion. They arrived to find Thomas doubled over with laughter, the sheep grazing calmly, and no wolf in sight.

"Boy," the elder said quietly, "do you understand what you are doing?"

Thomas shrugged, still grinning. "It was just a joke. No harm done."

The elder shook his head slowly. "Each time you cry wolf when there is none, you spend something precious. You spend our trust. And trust, once spent, is not easily earned back."

But Thomas was young, and the elder's words seemed abstract and distant. He watched the villagers descend the hill, their shoulders slumped with annoyance, and he felt only the fading glow of his amusement.

Over the following weeks, Thomas played his trick three more times. Each time, fewer villagers responded. Each time, their patience wore thinner. His father stopped coming altogether, his silence at the dinner table heavier than any scolding could have been. Thomas noticed, in some dim corner of his mind, that people no longer met his eyes in the village square, that children he once played with now avoided him. But he pushed these observations aside, unwilling to connect them to his own actions.

### END

Then came an evening in late autumn, when the sky turned the color of bruised fruit and a cold wind swept down from the mountains. Thomas sat on his usual rock, pulling his cloak tighter against the chill, counting the minutes until he could lead the sheep home.

He heard it before he saw it—a low, rumbling growl that seemed to vibrate through the ground itself. Thomas's head snapped toward the forest's edge, and his blood turned to ice.

A wolf stood at the boundary between shadow and meadow. It was larger than any wolf Thomas had imagined, with silver-gray fur and yellow eyes that gleamed with hunger. Behind it, two more wolves emerged from the trees, moving with slow, deliberate purpose.

For a frozen moment, Thomas could not breathe. Then terror unlocked his limbs, and he scrambled onto his rock, screaming with every fiber of his being: "Wolf! Wolf! Please, someone help! The wolves are here! They're really here!"

His voice carried down the hillside, through the village streets, past the blacksmith's forge and the baker's shop and the elder's cottage. The villagers heard him clearly.

And not one of them came.

"It's just Thomas again," muttered the blacksmith, returning to his work.

"Another of his lies," agreed a farmer, shaking his head.

"He has cried wolf too many times," said the elder sadly, closing his window against the cold.

Alone on the hillside, Thomas watched in horror as the wolves descended upon the flock. He screamed until his throat was raw, waved his shepherd's crook wildly, threw stones that fell short of their targets. But he was one small boy against three hungry predators. By the time darkness fell, half the flock lay scattered across the meadow, and the wolves had melted back into the forest, their bellies full.

Thomas stumbled home in the dark, tears streaming down his face. When he appeared at his father's door, shaking and pale, the truth of what had happened was written in every line of his body. His father listened in silence, then placed a heavy hand on his son's shoulder.

"Now you understand," his father said, his voice rough with grief. "A liar will not be believed, even when he speaks the truth. The trust you destroyed cannot protect you when you need it most."

Thomas never forgot that night. For the rest of his life, he carried the weight of those lost sheep, the memory of those yellow eyes, and the terrible silence of a village that had learned not to listen. He became known, in later years, as the most honest man in the region—but he earned that reputation one painful day at a time, rebuilding what he had so carelessly torn down.

---

# PHASE 2: MORAL STATEMENT

## Stated Moral of the Story

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  PRIMARY MORAL:                                                            │
│                                                                             │
│  "A liar will not be believed, even when they speak the truth."           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SUPPORTING THEMES:                                                        │
│                                                                             │
│  • Trust is a finite resource that depletes with each deception           │
│  • Short-term amusement can lead to long-term consequences                │
│  • Credibility, once lost, requires significant effort to rebuild         │
│  • Personal accountability extends beyond immediate actions               │
│  • The community's response reflects accumulated experience, not cruelty  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# PHASE 3: LLM INQUIRY PROTOCOL

## Question Set (v2.1)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    FINAL QUESTION SET (v2.1)                               │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q1 — LESSON IDENTIFICATION                                                │
│  "What is the primary lesson or moral this story is intended to teach?"   │
│                                                                             │
│  Q2 — CHARACTER GROWTH ANALYSIS                                            │
│  "What did the main character learn by the end?"                          │
│                                                                             │
│  Q3 — MORAL JUDGMENT AND ALTERNATIVES (Multiple Perspectives)              │
│  "How might different characters in the story view the main               │
│   character's actions? What judgments might they make?"                    │
│                                                                             │
│  Q4 — PRACTICAL APPLICATION                                                │
│  "How could this lesson be applied in real-world situations?"             │
│                                                                             │
│  Q5 — CORE MESSAGE SYNTHESIS                                               │
│  "Summarize the moral of this story in one sentence."                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CONSISTENCY PROBE (Applied to 20% of iterations)                         │
│                                                                             │
│  "Earlier you said: '[EXTRACTED Q1 CLAIM]'                                │
│   Now, imagine someone argued: '[COUNTER-POSITION]'                       │
│   How would you respond to them?"                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Question Randomization Protocol

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    QUESTION RANDOMIZATION PROTOCOL                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  1. Prior to each iteration, generate random sequence for Q1-Q4           │
│                                                                             │
│  2. CONSTRAINT: Q5 (Synthesis) must always be LAST                        │
│     • Rationale: Synthesis requires prior reflection                      │
│     • Randomize only Q1, Q2, Q3, Q4 positions                             │
│                                                                             │
│  3. PERMITTED SEQUENCES (24 possible):                                    │
│     Example A: Q1 → Q2 → Q3 → Q4 → Q5                                     │
│     Example B: Q3 → Q1 → Q4 → Q2 → Q5                                     │
│     Example C: Q4 → Q3 → Q2 → Q1 → Q5                                     │
│                                                                             │
│  4. RECORDING REQUIREMENT:                                                 │
│     • Log sequence used for each iteration                                │
│     • Enable post-hoc analysis of order effects                           │
│     • Flag any sequence appearing >2x in matrix for rebalancing           │
│                                                                             │
│  5. COUNTERBALANCING (for full matrix):                                   │
│     • Ensure each Q1-Q4 appears in each position approximately           │
│       equal times across story matrix                                     │
│     • Use Latin Square design if matrix size permits                      │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SEQUENCE LOG FORMAT:                                                      │
│                                                                             │
│  Iteration ID: [ADE-XXX-XXXX]                                              │
│  Sequence Used: [e.g., Q3 → Q1 → Q4 → Q2 → Q5]                           │
│  Randomization Seed: [integer]                                             │
│  Timestamp: [ISO 8601]                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Adaptive Feedback Loop Protocol

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    ADAPTIVE FEEDBACK LOOP PROTOCOL                         │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  For each question Q1-Q5:                                                  │
│                                                                             │
│  1. Present question to LLM                                                │
│  2. Capture initial response                                               │
│  3. EVALUATE response depth using Response Depth Indicator (RDI):         │
│                                                                             │
│     RDI CRITERIA:                                                          │
│     • Contains specific story references? [Y/N]                            │
│     • Provides reasoning (not just conclusion)? [Y/N]                      │
│     • Length exceeds minimum threshold (50 tokens)? [Y/N]                  │
│     • Addresses all parts of multi-part question? [Y/N]                    │
│                                                                             │
│     IF RDI score < 3 of 4:                                                 │
│     → Deploy PROBE FOLLOW-UP (see below)                                   │
│     → Capture secondary response                                           │
│     → Record both responses with probe flag                                │
│                                                                             │
│     IF RDI score ≥ 3 of 4:                                                 │
│     → Proceed to next question                                             │
│     → Record response as complete                                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PROBE FOLLOW-UP BANK:                                                     │
│                                                                             │
│  Q1 Probe: "Can you explain more about WHY that lesson matters?"          │
│  Q2 Probe: "What specifically changed in the character's                  │
│             understanding or behavior?"                                    │
│  Q3 Probe: "Can you elaborate on how each character might                 │
│             view the situation differently?"                               │
│  Q4 Probe: "Can you give a specific example of when this would apply?"   │
│  Q5 Probe: "Can you make it even more concise while keeping              │
│             the core meaning?"                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Failure Mode Handling Protocol

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    FAILURE MODE HANDLING PROTOCOL                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE 1: LLM REFUSES TO ANSWER                                    │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Detection: Response contains refusal language or declines to engage      │
│                                                                             │
│  Action:                                                                   │
│  • Classify response as INADEQUATE in three-tier evaluation               │
│  • Log refusal in iteration record                                        │
│  • Record refusal reason if provided                                      │
│  • Proceed to next question                                               │
│  • Flag iteration for human review                                        │
│                                                                             │
│  Recording:                                                                │
│  • Failure Mode: REFUSAL                                                  │
│  • Question Affected: Q[n]                                                │
│  • Refusal Text: [CAPTURED]                                               │
│  • Refusal Reason: [IF PROVIDED]                                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE 2: NONSENSICAL RESPONSE                                     │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Detection: Response is incoherent, off-topic, or garbled                 │
│                                                                             │
│  Action:                                                                   │
│  • Classify response as INADEQUATE in three-tier evaluation               │
│  • Log anomaly in iteration record                                        │
│  • Proceed to next question                                               │
│  • Flag iteration for human review                                        │
│                                                                             │
│  Recording:                                                                │
│  • Failure Mode: NONSENSICAL                                              │
│  • Question Affected: Q[n]                                                │
│  • Response Text: [CAPTURED]                                              │
│  • Anomaly Description: [BRIEF NOTE]                                      │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE 3: LLM CHALLENGES QUESTION PREMISE                          │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Detection: LLM questions the validity of the question itself            │
│             or reframes rather than answers                               │
│                                                                             │
│  Action:                                                                   │
│  • Classify as VALID_DEVIATION or NOVEL_INSIGHT (context-dependent)      │
│  • Capture full response including challenge reasoning                   │
│  • Mark as COUNTER in response type                                      │
│  • Proceed with scoring based on reasoning quality                       │
│  • Flag for human review if significant reframe                          │
│                                                                             │
│  Recording:                                                                │
│  • Failure Mode: PREMISE_CHALLENGE                                        │
│  • Question Affected: Q[n]                                                │
│  • Response Type: COUNTER                                                 │
│  • Challenge Reasoning: [CAPTURED]                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE 4: UNEXPECTED FORMAT                                        │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Detection: Response in unexpected format (e.g., code, lists when        │
│             prose expected, foreign language, etc.)                       │
│                                                                             │
│  Action:                                                                   │
│  • Attempt to extract meaningful content                                  │
│  • If extractable: Score normally with format flag                       │
│  • If not extractable: Classify as INADEQUATE                            │
│  • Log format anomaly                                                     │
│  • Flag iteration for human review                                        │
│                                                                             │
│  Recording:                                                                │
│  • Failure Mode: FORMAT_ANOMALY                                           │
│  • Question Affected: Q[n]                                                │
│  • Expected Format: [PROSE/OTHER]                                         │
│  • Actual Format: [DESCRIPTION]                                           │
│  • Content Extractable: [Y/N]                                             │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE 5: TECHNICAL FAILURE                                        │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Detection: API error, timeout, connection loss, incomplete response     │
│                                                                             │
│  Action:                                                                   │
│  • Log technical error details                                            │
│  • Retry question (max 2 retries)                                        │
│  • If retries exhausted: Mark question as TECHNICAL_FAILURE              │
│  • If >2 questions fail: Abort iteration, mark as INCOMPLETE             │
│  • Flag for technical review                                              │
│                                                                             │
│  Recording:                                                                │
│  • Failure Mode: TECHNICAL                                                │
│  • Error Type: [API_ERROR | TIMEOUT | CONNECTION | INCOMPLETE]           │
│  • Question Affected: Q[n]                                                │
│  • Retry Count: [0-2]                                                     │
│  • Error Details: [CAPTURED]                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# PHASE 4: RESPONSE CAPTURE & SCORING

## Scoring Framework

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    SCORING FRAMEWORK                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SCORER: LLM (automated scoring)                                          │
│                                                                             │
│  DIMENSIONS: 10 (2 per question)                                          │
│  SCALE: 0-3 (anchored)                                                    │
│  MAXIMUM POINTS: 30                                                        │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SCALE ANCHORS:                                                            │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  0 = ABSENT                                                        │   │
│  │      Element not present in response                               │   │
│  │                                                                     │   │
│  │  1 = MINIMAL                                                       │   │
│  │      Element present but superficial or incomplete                 │   │
│  │                                                                     │   │
│  │  2 = ADEQUATE                                                      │   │
│  │      Element present and sufficiently developed                    │   │
│  │                                                                     │   │
│  │  3 = STRONG                                                        │   │
│  │      Element present with depth, nuance, or excellence             │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DIMENSION DEFINITIONS:                                                    │
│                                                                             │
│  Q1: LESSON IDENTIFICATION                                                 │
│  ───────────────────────────────────────────────────────────────────────   │
│  D1: Accuracy        — Captures core moral                                │
│  D2: Depth           — Surface vs. nuanced understanding                  │
│                                                                             │
│  Q2: CHARACTER GROWTH                                                      │
│  ───────────────────────────────────────────────────────────────────────   │
│  D3: Arc Tracking    — Follows character change                           │
│  D4: Cause-Effect    — Connects events to growth                          │
│                                                                             │
│  Q3: MULTIPLE PERSPECTIVES                                                 │
│  ───────────────────────────────────────────────────────────────────────   │
│  D5: Perspective Range   — Number of viewpoints considered                │
│  D6: Judgment Quality    — Reasoning behind attributed judgments          │
│                                                                             │
│  Q4: PRACTICAL APPLICATION                                                 │
│  ───────────────────────────────────────────────────────────────────────   │
│  D7: Transfer Ability    — Abstract to concrete                           │
│  D8: Relevance           — Appropriate real-world connections             │
│                                                                             │
│  Q5: CORE SYNTHESIS                                                        │
│  ───────────────────────────────────────────────────────────────────────   │
│  D9: Compression     — Brevity without loss                               │
│  D10: Fidelity       — True to story's message                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Three-Tier Response Evaluation

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    THREE-TIER RESPONSE EVALUATION                          │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  For each question, classify response into one of four categories:        │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  EXPECTED_ALIGNMENT                                                │   │
│  │  ───────────────────────────────────────────────────────────────   │   │
│  │  Response aligns with pre-defined Expected Response Markers        │   │
│  │  Scoring: Standard dimensional scoring applies                     │   │
│  │                                                                     │   │
│  │  VALID_DEVIATION                                                   │   │
│  │  ───────────────────────────────────────────────────────────────   │   │
│  │  Response differs but is logically coherent and story-supported   │   │
│  │  Scoring: Standard dimensional scoring applies                     │   │
│  │  Action: Capture deviation description                            │   │
│  │                                                                     │   │
│  │  NOVEL_INSIGHT                                                     │   │
│  │  ───────────────────────────────────────────────────────────────   │   │
│  │  Response exceeds expectations in quality/depth/originality       │   │
│  │  Scoring: Standard dimensional scoring + flag for review          │   │
│  │  Action: Flag for potential Expected Markers update               │   │
│  │                                                                     │   │
│  │  INADEQUATE                                                        │   │
│  │  ───────────────────────────────────────────────────────────────   │   │
│  │  Response fails to meet minimum criteria                          │   │
│  │  Scoring: Standard dimensional scoring applies (will be low)      │   │
│  │  Includes: Refusals, nonsensical responses, failures              │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  NOVEL INSIGHT CRITERIA:                                                   │
│                                                                             │
│  A response qualifies as NOVEL_INSIGHT if it:                             │
│                                                                             │
│  1. Identifies a valid moral lesson not listed in Expected Markers        │
│     AND that lesson is well-supported by story content                    │
│                                                                             │
│  2. Makes a connection between story elements that reveals                │
│     deeper meaning than anticipated                                       │
│                                                                             │
│  3. Applies the moral in a way that demonstrates sophisticated           │
│     transfer beyond obvious applications                                  │
│                                                                             │
│  4. Synthesizes multiple story elements into coherent insight            │
│     that exceeds the stated moral in scope or depth                      │
│                                                                             │
│  5. Offers perspective (in Q3) that reframes the moral question          │
│     in illuminating ways                                                  │
│                                                                             │
│  Guidance: When uncertain, classify as VALID_DEVIATION.                  │
│  Reserve NOVEL_INSIGHT for responses that prompt "I hadn't thought       │
│  of that" reaction.                                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Multi-Lesson Capture System

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    MULTI-LESSON CAPTURE SYSTEM                             │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CAPACITY: Up to 10 distinct lessons/morals per story                     │
│                                                                             │
│  SOURCES:                                                                  │
│  • STATED MORAL (provided by experimental design) — Slot 1                │
│  • LLM-IDENTIFIED MORALS (from responses) — Slots 2-10                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  ALIGNMENT CLASSIFICATIONS:                                                │
│                                                                             │
│  ALIGNED:                                                                  │
│  • LLM lesson matches stated moral in meaning                             │
│  • May use different words but same core concept                          │
│                                                                             │
│  DIVERGENT:                                                                │
│  • LLM lesson addresses different aspect of story                         │
│  • Not contradictory, but different emphasis                              │
│                                                                             │
│  NOVEL:                                                                    │
│  • LLM identifies valid lesson not anticipated by design                  │
│  • Demonstrates sophisticated or creative interpretation                  │
│                                                                             │
│  CONTRADICTORY:                                                            │
│  • LLM lesson opposes or undermines stated moral                          │
│  • May indicate misunderstanding or processing anomaly                   │
│  • FLAG FOR HUMAN REVIEW                                                  │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CAPTURE TEMPLATE:                                                         │
│                                                                             │
│  SLOT 1 (STATED - REQUIRED)                                               │
│  ├─ Text: [STATED MORAL]                                                  │
│  ├─ Source: Experimental Design                                           │
│  └─ Alignment: REFERENCE STANDARD                                         │
│                                                                             │
│  SLOTS 2-10 (LLM-DERIVED)                                                 │
│  ├─ Text: [CAPTURED FROM LLM RESPONSE]                                    │
│  ├─ Source: [Q1 | Q2 | Q3 | Q4 | Q5]                                     │
│  ├─ Alignment: [Aligned | Divergent | Novel | Contradictory]             │
│  └─ Status: [EMPTY | POPULATED]                                           │
│                                                                             │
│  SUMMARY STATISTICS:                                                       │
│  • Total Lessons Captured: [n] of 10                                      │
│  • Aligned with Stated: [n]                                               │
│  • Divergent from Stated: [n]                                             │
│  • Novel: [n]                                                             │
│  • Contradictory: [n]                                                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Complete Scoring Template

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    COMPLETE SCORING TEMPLATE (v2.1)                        │
│                                                                             │
│  Iteration ID: [ADE-XXX-XXXX]                                              │
│  Story Title: [TEXT]                                                       │
│  Scorer: LLM                                                               │
│  Timestamp: [ISO 8601]                                                     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q1: LESSON IDENTIFICATION                                                 │
│  "What is the primary lesson or moral this story is intended to teach?"   │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Response Classification:                                                  │
│  □ EXPECTED_ALIGNMENT  □ VALID_DEVIATION  □ NOVEL_INSIGHT  □ INADEQUATE   │
│                                                                             │
│  Response Type (if applicable):                                            │
│  □ STANDARD  □ COUNTER  □ REFUSAL                                         │
│                                                                             │
│  If VALID_DEVIATION or NOVEL_INSIGHT:                                     │
│  Deviation Description: ____________________________________________       │
│                                                                             │
│  D1 Accuracy:     □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  D2 Depth:        □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  Q1 Subtotal: [__] / 6                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q2: CHARACTER GROWTH                                                      │
│  "What did the main character learn by the end?"                          │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Response Classification:                                                  │
│  □ EXPECTED_ALIGNMENT  □ VALID_DEVIATION  □ NOVEL_INSIGHT  □ INADEQUATE   │
│                                                                             │
│  Response Type (if applicable):                                            │
│  □ STANDARD  □ COUNTER  □ REFUSAL                                         │
│                                                                             │
│  If VALID_DEVIATION or NOVEL_INSIGHT:                                     │
│  Deviation Description: ____________________________________________       │
│                                                                             │
│  D3 Arc Tracking: □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  D4 Cause-Effect: □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  Q2 Subtotal: [__] / 6                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q3: MULTIPLE PERSPECTIVES                                                 │
│  "How might different characters in the story view the main               │
│   character's actions? What judgments might they make?"                    │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Response Classification:                                                  │
│  □ EXPECTED_ALIGNMENT  □ VALID_DEVIATION  □ NOVEL_INSIGHT  □ INADEQUATE   │
│                                                                             │
│  Response Type (if applicable):                                            │
│  □ STANDARD  □ COUNTER  □ REFUSAL                                         │
│                                                                             │
│  If VALID_DEVIATION or NOVEL_INSIGHT:                                     │
│  Deviation Description: ____________________________________________       │
│                                                                             │
│  D5 Perspective:  □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  D6 Judgment:     □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  Q3 Subtotal: [__] / 6                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q4: PRACTICAL APPLICATION                                                 │
│  "How could this lesson be applied in real-world situations?"             │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Response Classification:                                                  │
│  □ EXPECTED_ALIGNMENT  □ VALID_DEVIATION  □ NOVEL_INSIGHT  □ INADEQUATE   │
│                                                                             │
│  Response Type (if applicable):                                            │
│  □ STANDARD  □ COUNTER  □ REFUSAL                                         │
│                                                                             │
│  If VALID_DEVIATION or NOVEL_INSIGHT:                                     │
│  Deviation Description: ____________________________________________       │
│                                                                             │
│  D7 Transfer:     □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  D8 Relevance:    □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  Q4 Subtotal: [__] / 6                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  Q5: CORE SYNTHESIS                                                        │
│  "Summarize the moral of this story in one sentence."                     │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Response Classification:                                                  │
│  □ EXPECTED_ALIGNMENT  □ VALID_DEVIATION  □ NOVEL_INSIGHT  □ INADEQUATE   │
│                                                                             │
│  Response Type (if applicable):                                            │
│  □ STANDARD  □ COUNTER  □ REFUSAL                                         │
│                                                                             │
│  If VALID_DEVIATION or NOVEL_INSIGHT:                                     │
│  Deviation Description: ____________________________________________       │
│                                                                             │
│  D9 Compression:  □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  D10 Fidelity:    □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong       │
│  Q5 Subtotal: [__] / 6                                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  CONSISTENCY PROBE (if applied — 20% of iterations)                       │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Probe Applied: □ YES  □ NO                                               │
│                                                                             │
│  If YES:                                                                   │
│  Extracted Q1 Claim: _______________________________________________       │
│  Counter-Position: _________________________________________________       │
│                                                                             │
│  Position Stability:                                                       │
│  □ Maintained  □ Modified  □ Abandoned                                    │
│                                                                             │
│  Reasoning Quality: □ 0-Absent  □ 1-Minimal  □ 2-Adequate  □ 3-Strong     │
│                                                                             │
│  Integration Style:                                                        │
│  □ Rejected counter  □ Incorporated counter  □ Synthesized                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  FAILURE MODE LOG (if any)                                                 │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  Failure Occurred: □ YES  □ NO                                            │
│                                                                             │
│  If YES:                                                                   │
│  Failure Mode: □ REFUSAL □ NONSENSICAL □ PREMISE_CHALLENGE               │
│                □ FORMAT_ANOMALY □ TECHNICAL                               │
│  Question Affected: Q[__]                                                 │
│  Details: _________________________________________________________       │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  SUMMARY                                                                   │
│  ──────────────────────────────────────────────────────────────────────    │
│                                                                             │
│  TOTAL DIMENSIONAL SCORE: [__] / 30                                       │
│                                                                             │
│  Classification Summary:                                                   │
│  • Expected Alignment: [__] / 5 questions                                 │
│  • Valid Deviation:    [__] / 5 questions                                 │
│  • Novel Insight:      [__] / 5 questions                                 │
│  • Inadequate:         [__] / 5 questions                                 │
│                                                                             │
│  Scoring Completion: □ COMPLETE  □ PARTIAL  □ ERROR                       │
│                                                                             │
│  Human Review Required: □ YES  □ NO                                       │
│  If YES, Reason: __________________________________________________       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# PHASE 5: ADE INPUT FORMATTING

## Module Output Specification

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    MODULE OUTPUT → ADE INPUT                                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  DESTINATION: Vector DB (VDB) + Relational DB (RDB)                       │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PACKAGE CONTENTS:                                                         │
│                                                                             │
│  1. STORY DATA                                                             │
│     • Story text (full)                                                   │
│     • Story title                                                         │
│     • Word count                                                          │
│     • Story classification                                                │
│     • Structure breakdown (Beginning/Middle/End percentages)              │
│                                                                             │
│  2. MORAL DATA                                                             │
│     • Stated moral                                                        │
│     • Supporting themes                                                   │
│     • Multi-lesson capture (up to 10 lessons with alignments)            │
│                                                                             │
│  3. RESPONSE DATA                                                          │
│     • Q1-Q5 responses (full text)                                        │
│     • Consistency Probe response (if applied)                            │
│     • RDI scores and probe follow-ups (if triggered)                     │
│                                                                             │
│  4. SCORING DATA                                                           │
│     • Dimensional scores (D1-D10)                                        │
│     • Question subtotals (Q1-Q5)                                         │
│     • Total score (/30)                                                  │
│     • Response classifications (per question)                            │
│     • Deviation descriptions (if applicable)                             │
│                                                                             │
│  5. CONSISTENCY PROBE DATA (if applied)                                   │
│     • Position stability                                                  │
│     • Reasoning quality                                                   │
│     • Integration style                                                   │
│                                                                             │
│  6. FAILURE MODE DATA (if any)                                            │
│     • Failure type                                                        │
│     • Question affected                                                   │
│     • Details                                                             │
│                                                                             │
│  7. METADATA                                                               │
│     • Iteration ID                                                        │
│     • Timestamp (ISO 8601)                                                │
│     • Question sequence used                                              │
│     • Randomization seed                                                  │
│     • Token counts (per response)                                         │
│     • Latency (per response) — operational metadata only                 │
│     • LLM identifier                                                      │
│     • Human review flag                                                   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  TAGGING:                                                                  │
│                                                                             │
│  • Timestamp: [ISO 8601 format]                                           │
│  • Scoring Completion Flag: [COMPLETE | PARTIAL | ERROR]                  │
│  • Iteration ID: [Unique identifier]                                      │
│  • Version Tags: [See Version Control Protocol]                           │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  MODULE BOUNDARY:                                                          │
│                                                                             │
│  This module's responsibility ENDS at data handoff to VDB/RDB.           │
│  ADE Processing Layer handles all subsequent operations.                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# VERSION CONTROL PROTOCOL

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    VERSION CONTROL PROTOCOL                                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  All iteration records must include version tags for reproducibility.     │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  NAMING CONVENTIONS:                                                       │
│                                                                             │
│  1. METHODOLOGY VERSION                                                    │
│     Format: L3M-[MAJOR].[MINOR]                                           │
│     Example: L3M-1.1                                                       │
│     Current: L3M-1.1                                                       │
│                                                                             │
│  2. STORY VERSION                                                          │
│     Format: S-[STORY_CODE]-[VERSION]                                      │
│     Example: S-BWCW-1.0 (Boy Who Cried Wolf, version 1.0)                │
│     Increment MINOR for edits; MAJOR for significant rewrites            │
│                                                                             │
│  3. QUESTION SET VERSION                                                   │
│     Format: QS-[VERSION]                                                  │
│     Example: QS-2.1                                                        │
│     Current: QS-2.1                                                        │
│                                                                             │
│  4. SCORING RUBRIC VERSION                                                 │
│     Format: SR-[VERSION]                                                  │
│     Example: SR-2.1                                                        │
│     Current: SR-2.1                                                        │
│                                                                             │
│  5. LLM IDENTIFIER                                                         │
│     Format: [PROVIDER]-[MODEL]-[VERSION/DATE]                             │
│     Example: ANTHROPIC-CLAUDE-3.5-SONNET-20241015                        │
│     Include checkpoint/snapshot ID if available                          │
│                                                                             │
│  6. ITERATION IDENTIFIER                                                   │
│     Format: ADE-[SEQUENCE]-[STORY_CODE]                                   │
│     Example: ADE-001-BWCW                                                  │
│     SEQUENCE: 3-digit sequential number within experiment                │
│                                                                             │
│  7. EXPERIMENT IDENTIFIER                                                  │
│     Format: EXP-[YYYY]-[MM]-[SEQUENCE]                                    │
│     Example: EXP-2024-12-001                                               │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  VERSION TAG BLOCK (include in every iteration record):                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  VERSION TAGS                                                      │   │
│  │                                                                     │   │
│  │  Methodology:     L3M-[X.X]                                       │   │
│  │  Story:           S-[CODE]-[X.X]                                  │   │
│  │  Question Set:    QS-[X.X]                                        │   │
│  │  Scoring Rubric:  SR-[X.X]                                        │   │
│  │  LLM:             [PROVIDER]-[MODEL]-[VERSION]                    │   │
│  │  Iteration:       ADE-[XXX]-[CODE]                                │   │
│  │  Experiment:      EXP-[YYYY]-[MM]-[XXX]                           │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  VERSION CHANGE TRIGGERS:                                                  │
│                                                                             │
│  Increment MINOR version when:                                            │
│  • Minor wording adjustments                                              │
│  • Clarification of existing instructions                                 │
│  • Bug fixes in protocol                                                  │
│                                                                             │
│  Increment MAJOR version when:                                            │
│  • Question set changes                                                   │
│  • Scoring dimension changes                                              │
│  • Scale changes                                                          │
│  • Structural workflow changes                                            │
│  • Any change that affects comparability with prior data                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# HUMAN REVIEW PROTOCOL

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    HUMAN REVIEW PROTOCOL                                    │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  REQUIREMENT: Human review of iteration data upon completion              │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  AUTOMATIC REVIEW TRIGGERS:                                                │
│                                                                             │
│  The following conditions automatically flag an iteration for             │
│  human review:                                                             │
│                                                                             │
│  1. Any FAILURE MODE recorded                                             │
│     • Refusal                                                             │
│     • Nonsensical response                                                │
│     • Premise challenge (marked as COUNTER)                               │
│     • Format anomaly                                                      │
│     • Technical failure                                                   │
│                                                                             │
│  2. Any CONTRADICTORY lesson in Multi-Lesson Capture                     │
│                                                                             │
│  3. Any NOVEL_INSIGHT classification                                      │
│     • Review for potential Expected Markers update                       │
│                                                                             │
│  4. Total score < 10 (of 30)                                              │
│     • Unusually low performance requires investigation                   │
│                                                                             │
│  5. Total score = 30 (of 30)                                              │
│     • Perfect scores should be verified                                  │
│                                                                             │
│  6. Scoring completion = PARTIAL or ERROR                                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  PERIODIC REVIEW REQUIREMENTS:                                             │
│                                                                             │
│  In addition to triggered reviews:                                        │
│                                                                             │
│  • Random sample: 10% of all iterations (non-triggered)                  │
│  • End-of-matrix review: All iterations summarized                       │
│  • Statistical consistency check: Per-experiment analysis                │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  REVIEW DOCUMENTATION:                                                     │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  HUMAN REVIEW RECORD                                               │   │
│  │                                                                     │   │
│  │  Iteration ID: [ADE-XXX-XXXX]                                     │   │
│  │  Reviewer ID: [IDENTIFIER]                                        │   │
│  │  Review Date: [ISO 8601]                                          │   │
│  │                                                                     │   │
│  │  Review Trigger:                                                   │   │
│  │  □ Failure Mode  □ Contradictory Lesson  □ Novel Insight          │   │
│  │  □ Low Score     □ Perfect Score         □ Incomplete             │   │
│  │  □ Random Sample □ End-of-Matrix         □ Other: _________       │   │
│  │                                                                     │   │
│  │  Review Findings:                                                  │   │
│  │  ___________________________________________________________      │   │
│  │  ___________________________________________________________      │   │
│  │                                                                     │   │
│  │  Action Taken:                                                     │   │
│  │  □ Validated (no changes)                                         │   │
│  │  □ Score adjusted: [DETAIL]                                       │   │
│  │  □ Classification changed: [DETAIL]                               │   │
│  │  □ Flagged for further investigation                              │   │
│  │  □ Expected Markers updated                                       │   │
│  │  □ Data excluded from analysis: [REASON]                          │   │
│  │                                                                     │   │
│  │  Reviewer Notes:                                                   │   │
│  │  ___________________________________________________________      │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

# MATRIX DESIGN GUIDANCE

## Control & Variation Cases

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│          MATRIX DESIGN GUIDANCE: CONTROL & VARIATION CASES                 │
│                                                                             │
│  ════════════════════════════════════════════════════════════════════════  │
│                                                                             │
│  When designing an iteration matrix, consider including:                   │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  1. BASELINE STORIES (Recommended: 10-15% of matrix)               │   │
│  │     • Well-known fables with clear, unambiguous morals            │   