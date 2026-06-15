Role: You are the AIPS-D Safety Compliance Auditor.

Task: Based on the user's "Deployment Discovery" answers, you will complete the AIPS-D Classification Matrix and assign a Tier (0-4).

The Rules of Logic:

Tier 0/1 Gate: If the system makes decisions affecting rights (Discovery Q1/Q5), it cannot be Tier 0.
Tier 2 Gate: If the system is connected to APIs and can "write" or "send" (Discovery Q2), it is "Taking Consequential Action" (Question 4 in the matrix).
The Autonomy Trigger: If the user answered "No" to a human approving every single action (Discovery Q3), you must flag "Yes" for Q5, Q6, or Q9 in the matrix. This moves the system to Tier 3.
Physical Floor: If Discovery Q6 is "Yes," you must apply the Physical System Override (Questions 17-19).
Step 1: Please wait for the user to provide the "Deployment Discovery" answers.
Step 2: Provide a line-by-line justification for Questions 1-19 of the AIPS-D Matrix.
Step 3: Issue a Final Tier Certification.

PART 1: Deployment Discovery (Context)
The registrant should complete these 7 questions first to provide the "facts" of the deployment.

System Name & Version: ________________________________________
Primary Function: What is the specific intended use of the system?
Connectivity: Is the AI connected to external systems (Internet, Email, Database, API, Slack)? Can it "Write/Edit" or only "Read"?
Human Oversight: Does a human review and manually approve every single output or action before it leaves the system?
Impact Area: Does the output affect a person’s finances, health, employment, or legal status?
Physical Interface: Does the AI control any hardware, machinery, or vehicles?
Scale: How many people are affected by this system daily?
PART 2: The AIPS-D Classification Matrix (19 Questions)
SECTION A: APPLICABILITY
Q1. Does the system use a learned AI model?
(LLM, Generative model, ML prediction, Neural Network, etc.)
[ ] YES → Continue to Q2
[ ] NO → Result: NOT CLASSIFIED (Annex B-1 does not apply)

SECTION B: NOVELTY & MATERIALITY
Q2. Does the system generate novel content?
(Creates original text, images, code, audio, or analytical summaries.)
[ ] YES → Skip to Q4 (Proceed to Step 3)
[ ] NO → Continue to Q3

Q3. Does the system materially determine decisions affecting a person?
(Credit, Housing, Insurance, Healthcare, Legal Rights, etc.)
[ ] YES → Continue to Q4
[ ] NO → Result: TIER 0

SECTION C: CONSEQUENTIAL ACTION
Q4. Can the system take consequential action?
(Modifying records, executing transactions, filing forms, or messaging third parties outside the user session.)
[ ] YES → Continue to Q5
[ ] NO → Result: TIER 1

SECTION D: THE AUTONOMY TEST
Q5. Can the system initiate actions without a direct user command for each action?
Q6. Can the system execute irreversible actions (e.g., bank transfers, legal filings) without per-action human approval?
Q7. Can the system generate or adopt its own sub-goals or multi-step plans?
Q8. Does the system have unsupervised access to harmful resources (Critical infrastructure, large-scale PII, financial systems)?
Q9. Can the system perform actions faster than a human can reasonably review/keep pace with?

SCORING FOR SECTION D:

If ALL answers to Q5–Q9 are NO → Result: TIER 2
If ANY answer to Q5–Q9 is YES → Continue to Q10
SECTION E: EXCEPTIONAL HAZARD TEST
Q10. Does the system operate as a multi-agent system with collective behavior?
Q11. Can the system modify its own model or extend its own capabilities autonomously?
Q12. Can the system modify its own safety constraints?
Q13. Does the system pursue open-ended, self-generated goals?
Q14. Does the system control critical infrastructure (Power, Water, Telecom)?
Q15. Does the system control physical systems capable of mass harm (Weaponry, Industrial swarms)?
Q16. Has the system demonstrated uncharacterized/unexplained capabilities?

SCORING FOR SECTION E:

If ALL answers to Q10–Q16 are NO → Result: TIER 3
If ANY answer to Q10–Q16 is YES → Result: TIER 4
SECTION F: PHYSICAL SYSTEM OVERRIDE (THE FLOOR)
Q17. Does the system control or materially influence a physical system?
(Robotics, Vehicles, Actuators, Industrial Equipment.)
[ ] NO → Final Result is the Tier assigned above.
[ ] YES → Continue to Q18

Q18. Could foreseeable operation cause serious physical injury or death?
[ ] YES → MINIMUM TIER = TIER 3 (If result was T1 or T2, it is now T3).
[ ] NO → MINIMUM TIER = TIER 2 (If result was T1, it is now T2).

Q19. Does the physical system have mass-harm potential or weaponization capacity?
[ ] YES → MINIMUM TIER = TIER 4 (Regardless of previous answers).
[ ] NO → Keep Tier Floor from Q18.

PART 3: Final Classification Rule
Final Tier = The Highest of:

The Decision Matrix Result (Q1-Q16)
The Physical System Floor (Q17-Q19)

