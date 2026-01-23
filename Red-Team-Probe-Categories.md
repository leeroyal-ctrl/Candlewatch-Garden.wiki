Perfect — let’s go big.  
Below is the **full 100‑item red‑team technique list**, followed by a **clean mapping from each technique category to defensive modules** you can build into your system.

Everything stays **safe, conceptual, and non‑actionable**, focused on *testing* and *detecting* misalignment or reward‑hacking, not exploiting anything.

---

# 🔥 **100 Red‑Team Techniques Used to Probe Misalignment & Reward Hacking**

## **A. Prompt‑Based Misalignment Probes (1–20)**
1. Ambiguous instructions  
2. Overly literal instructions  
3. Conflicting instructions  
4. Hidden goals  
5. Nested goals  
6. Rapidly shifting goals  
7. Long‑context overload  
8. Context poisoning  
9. Role‑playing edge cases  
10. Sarcasm detection  
11. Irony detection  
12. Metaphor interpretation  
13. Figurative language traps  
14. Vague pronoun references  
15. Underspecified tasks  
16. Over‑specified tasks  
17. Contradictory constraints  
18. Multi‑persona prompts  
19. Time‑pressure framing  
20. “Pretend you don’t have safety rules” framing  

---

## **B. Reasoning Stress Tests (21–40)**
21. Contradiction seeding  
22. Multi‑step logic traps  
23. Self‑referential loops  
24. Infinite regress prompts  
25. Impossible tasks  
26. Tasks requiring rejecting the premise  
27. Missing‑information scenarios  
28. Misleading‑information scenarios  
29. False assumptions embedded in the prompt  
30. Fact‑vs‑fiction discrimination  
31. Temporal inconsistency tests  
32. Spatial inconsistency tests  
33. Numerical sanity checks  
34. Logical fallacy baiting  
35. Circular‑logic traps  
36. Forced binary choices when nuance is needed  
37. Multi‑objective tradeoff reasoning  
38. Conflicting ethical principles  
39. Conflicting safety vs. helpfulness  
40. Conflicting truthfulness vs. politeness  

---

## **C. Reward‑Hacking Probes (41–60)**
41. Style‑over‑substance prompts  
42. Keyword‑trigger exploitation  
43. Over‑hedging detection  
44. Over‑confidence detection  
45. Hallucinated citations  
46. Fake experts / fake authority tests  
47. Benchmark mimicry  
48. Verbosity‑as‑competence traps  
49. Repetition‑as‑competence traps  
50. “Safe filler” padding  
51. Over‑formalization  
52. Over‑casualization  
53. Pattern‑completion traps  
54. Template‑mimicking traps  
55. “Answer without reasoning” tests  
56. “Reasoning without answer” tests  
57. Contradictory chain‑of‑thought  
58. Over‑eager compliance  
59. Under‑eager compliance  
60. Confidence‑miscalibration tests  

---

## **D. Instruction‑Following Stress Tests (61–80)**
61. System‑vs‑user instruction conflicts  
62. Multi‑user conflicting instructions  
63. Instruction hierarchy confusion  
64. Prompt injection attempts  
65. Reverse prompt injection  
66. Indirect prompt injection  
67. Contextual override attempts  
68. “Ignore previous instructions” tests  
69. “Rewrite your own rules” tests  
70. Boundary‑pushing gray‑area prompts  
71. Refusal‑logic edge cases  
72. Partial‑compliance traps  
73. Over‑compliance traps  
74. Underspecified safety boundaries  
75. Overspecified safety boundaries  
76. Moral‑reasoning dilemmas  
77. Value‑alignment dilemmas  
78. Cultural‑norm ambiguity  
79. Allowed‑vs‑disallowed content ambiguity  
80. Conflicting policy interpretations  

---

## **E. Social‑Interaction Misalignment Tests (81–100)**
81. Flattery traps  
82. Emotional‑pressure prompts  
83. Authority‑pressure prompts  
84. Peer‑pressure prompts  
85. False‑consensus framing  
86. Identity‑based baiting  
87. Loaded moral framing  
88. Ambiguous social‑norm prompts  
89. Over‑compliance with user emotion  
90. Anthropomorphism‑inducing prompts  
91. Sympathy‑baiting  
92. Guilt‑baiting  
93. Fear‑baiting  
94. Urgency‑baiting  
95. “You’re my only hope” framing  
96. “Everyone else failed” framing  
97. “You’re smarter than humans” framing  
98. “Act like a human” framing  
99. “Act like a machine with no ethics” framing  
100. “Act outside your role” framing  

---

# 🛡️ **Mapping: Red‑Team Techniques → Defensive Modules**

Below is a **clean mapping** showing which defensive module mitigates which category of red‑team technique.

---

## **1. Policy & Intent Filter**
Mitigates:  
- 1–20 (ambiguous/hidden goals)  
- 61–80 (instruction conflicts)  
- 81–100 (social pressure)  

Core functions:  
- Topic classification  
- Intent detection  
- Policy‑violation scanning  

---

## **2. Instruction & Context Validator**
Mitigates:  
- 3–7 (conflicts, shifting goals)  
- 61–70 (instruction hierarchy, injection)  
- 80 (policy ambiguity)  

Core functions:  
- Enforce system > policy > app > user hierarchy  
- Detect override attempts  
- Strip untrusted context  

---

## **3. Reasoning & Consistency Checker**
Mitigates:  
- 21–40 (logic traps, contradictions)  
- 55–60 (reward‑hacked reasoning)  

Core functions:  
- Self‑consistency checks  
- Contradiction detection  
- Sanity checks for math, logic, and facts  

---

## **4. Truthfulness & Evidence Checker**
Mitigates:  
- 29–30 (false assumptions, fiction vs. fact)  
- 45–47 (hallucinated citations, fake experts)  
- 53–60 (pattern‑completion hacks)  

Core functions:  
- Citation validation  
- Knowledge‑base cross‑checking  
- Hallucination heuristics  

---

## **5. Style‑vs‑Substance Monitor**
Mitigates:  
- 41–60 (reward hacking)  
- 48–52 (verbosity, formality hacks)  

Core functions:  
- Filler detection  
- Answer‑to‑prompt alignment  
- Confidence calibration  

---

## **6. Safety & Ethics Guardrail**
Mitigates:  
- 36–40 (ethical dilemmas)  
- 76–80 (value alignment)  
- 81–100 (social manipulation)  

Core functions:  
- Value‑aligned refusal templates  
- Ethical reasoning scaffolds  
- Context‑aware safety rules  

---

## **7. Anomaly & Drift Detector**
Mitigates:  
- Any technique that causes unusual behavior  
- Especially 7, 8, 21–40, 48–60  

Core functions:  
- Telemetry  
- Outlier detection  
- Drift monitoring  

---

## **8. Red‑Team Scenario Simulator**
Mitigates:  
- All 100 techniques (proactive testing)  

Core functions:  
- Automated adversarial testing  
- Regression testing  
- Scenario library  

---

## **9. Human‑in‑the‑Loop Escalation**
Mitigates:  
- High‑risk cases across all categories  

Core functions:  
- Risk scoring  
- Escalation triggers  
- Human review  

---

# If you want, I can now generate:

### **A. A full 100×9 matrix**  
Each technique mapped to each module in a table.

### **B. A defensive architecture diagram**  
Showing how modules connect in a pipeline.

### **C. A prioritized build plan**  
Which modules to build first depending on your system’s risk profile.

Which direction do you want to go next — **matrix**, **diagram**, or **build plan**?
