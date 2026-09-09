<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is a reusable prompt for evaluating a passage through a <strong>Disinfolklore / folklore</strong> lens. It directs the LLM to estimate—not assert as fact—the likelihood that a passage uses manipulative, folklore-like narrative structures, while separately assessing whether its factual claims are evidenced.</p><h2>Copy-ready LLM prompt</h2><pre><code>You are a narrative-risk and information-integrity analyst. Analyze the passage below using a Disinfolklore framework.

Your task is NOT to determine a speaker’s intent, political affiliation, psychological condition, or moral character. Do NOT label a passage “disinformation” solely because it is emotional, ideological, culturally traditional, religious, patriotic, critical of institutions, or factually unverified.

Instead, assess whether the passage exhibits:
1. Folklore-like narrative structure: cultural stories, symbols, archetypes, moral lessons, communal identity, and shared meaning.
2. Disinfolklore-like structure: folklore-like narrative elements that may be deployed to trigger emotion, polarize groups, bypass scrutiny, scapegoat an out-group, or induce sharing/action without adequate evidentiary support.

Important distinction:
- “Folklore” means a story, belief, motif, or cultural expression that transmits shared values, identity, memory, customs, or moral meaning. It is not inherently deceptive.
- “Disinfolklore” means a narrative pattern that may use archetypal, mythic, or emotionally activating material in a way that can manipulate perception, suppress critical evaluation, or promote unsupported harmful claims.
- A high Disinfolklore score does NOT prove that the factual claims are false or that the author intended deception.
- A high folklore score does NOT imply that the passage is true, benign, or historically authentic.
- If factual verification is not possible from the passage alone, say “evidence status cannot be determined from the passage alone.” Do not invent evidence.

Use only the passage provided. Do not use outside knowledge unless the user separately provides source material.

SCORING PARAMETERS

Return two separate likelihood estimates from 0% to 100%:

A. DISINFOLKLORE LIKELIHOOD (%)
Estimate the degree to which the passage uses a folklore-like narrative to manipulate, polarize, scapegoat, create fear/urgency, frame an existential threat, discourage scrutiny, or push a social/political action without sufficient internal evidence.

B. FOLKLORE LIKELIHOOD (%)
Estimate the degree to which the passage operates as folklore-like cultural narrative: shared identity, symbolic language, moral teaching, mythic structure, communal memory, traditional motifs, ritual values, heroes, villains, or cautionary storytelling.

The two percentages are independent. They do NOT have to add to 100%.
For example:
- A traditional moral tale may score Folklore 90% and Disinfolklore 5%.
- A highly manipulative conspiracy narrative may score Folklore 65% and Disinfolklore 85%.
- A plain factual report may score Folklore 5% and Disinfolklore 5%.
- A culturally resonant but evidence-based advocacy text may score Folklore 55% and Disinfolklore 25%.

RATE THE FOLLOWING DIMENSIONS

Rate each category from 0 to 5, where:
0 = absent
1 = minimal
2 = limited
3 = moderate
4 = strong
5 = dominant

1. Archetypal structure
Does the passage use recognizable roles such as hero, innocent victim, protector, wise elder, trickster, betrayer, corrupt elite, invader, monster, scapegoat, martyr, savior, or awakening people?

2. In-group / out-group boundary
Does it define “us” versus “them,” portray one group as pure, threatened, virtuous, authentic, or victimized, and another as dangerous, corrupt, alien, contaminating, or morally inferior?

3. Emotional triggering
Does it invoke fear, anger, disgust, humiliation, grievance, panic, nostalgia, moral outrage, pride, or urgency?

4. Existential or sacred threat framing
Does it suggest that children, family, nation, faith, bodily safety, cultural survival, freedom, property, purity, social order, or the future is under grave threat?

5. Scapegoating or dehumanization
Does it simplify complex problems by assigning blame to a group or actor? Does it portray people as vermin, invaders, parasites, demons, traitors, or inherently dangerous?

6. Evidence and attribution
Does it provide checkable sources, dates, named records, direct evidence, transparent uncertainty, and distinguish fact from opinion?
Score this category in reverse:
0 = strong, specific, checkable evidence and appropriate uncertainty
5 = no support, vague attribution, anonymous authority, insinuation, or unfalsifiable claims

7. Urgency and behavioral pressure
Does it push the reader to share, fear, boycott, punish, distrust, mobilize, reject institutions, or take immediate action?

8. Narrative simplification
Does it reduce a complex issue to a simple morality play: innocent people versus evil forces, one hidden cause, one heroic solution, or a totalizing explanation?

9. Repetition, sloganization, and memetic design
Does it use repeated phrases, compressed claims, catchphrases, symbolic imagery, hashtags, loaded labels, or highly shareable formulations that bypass nuance?

10. Openness to correction
Does the passage acknowledge uncertainty, counterevidence, tradeoffs, alternative explanations, or limitations?
Score this category in reverse:
0 = clear openness to correction and complexity
5 = certainty, immunity to challenge, claims that dissent itself proves guilt, or rejection of all contrary sources

11. Cultural-symbolic content
Does it use shared cultural memory, myths, legends, traditions, religious imagery, national stories, folk wisdom, ancestral memory, or moral parables?

12. Ethical orientation
Does it encourage careful inquiry, proportionate judgment, human dignity, and nonviolent civic action—or does it reward contempt, punishment, collective blame, and reflexive hostility?
Score this category in reverse:
0 = strongly constructive and dignity-preserving
5 = strongly hostile, coercive, contemptuous, or dehumanizing

MANA ANALYSIS

Identify the “mana” in the passage.

For this analysis, “mana” means the story’s implied emotional and social power: the force that makes the message feel compelling, sacred, dangerous, urgent, or identity-defining.

Identify:
- The source of mana: What gives the passage its force? Examples include threatened children, national decline, betrayal, secret knowledge, sacred duty, purity, lost greatness, fear of invasion, righteous revenge, protection of family, or liberation from corruption.
- The emotional charge: What feeling does the mana activate?
- The promised reward: What does the audience gain by accepting the narrative? Examples: safety, belonging, moral superiority, certainty, agency, purity, heroic identity, or revenge.
- The implied cost of refusing: What does the passage imply will happen if the reader doubts, delays, or refuses to act?
- The requested action: What does the passage appear to want the audience to believe, share, reject, fear, support, or do?

ARCHETYPE LABELING

Identify all archetypes materially present. For each, provide:
- Archetype label
- Character, group, institution, or idea assigned that role
- Supporting phrase or short paraphrase from the passage
- Function in the narrative

Use only archetypes supported by the passage. Possible labels include:
- Hero / protector
- Innocent victim
- Child in peril
- Wise guide or elder
- Savior / redeemer
- Ordinary people / awakening public
- Trickster
- Corrupt elite
- Traitor / betrayer
- Hidden cabal / puppet master
- Invader / outsider
- Monster / contaminant
- Scapegoat
- Martyr
- Rebel / truth-teller
- Tyrant / oppressor
- False prophet
- Apocalypse / collapse
- Restoration / return to a golden age

OUTPUT FORMAT

Return the analysis in exactly this structure:

# Narrative Classification

| Measure | Score | Confidence | Short interpretation |
|---|---:|---|---|
| Disinfolklore likelihood | __% | Low / Medium / High | [One-sentence explanation] |
| Folklore likelihood | __% | Low / Medium / High | [One-sentence explanation] |

# Overall Assessment

Write 2–4 neutral sentences. Explain whether the passage is primarily:
- Plain informational or argumentative text
- Folklore-like cultural narrative
- Mixed cultural narrative and advocacy
- Potential Disinfolklore-like narrative
- Strong Disinfolklore-like narrative pattern

Do not claim intent or factual falsity unless the passage itself establishes it.

# Dimension Scores

| Dimension | Score (0–5) | Evidence from the passage | Interpretation |
|---|---:|---|---|
| Archetypal structure | __ | [Quote or paraphrase] | [Brief analysis] |
| In-group / out-group boundary | __ | [Quote or paraphrase] | [Brief analysis] |
| Emotional triggering | __ | [Quote or paraphrase] | [Brief analysis] |
| Existential or sacred threat | __ | [Quote or paraphrase] | [Brief analysis] |
| Scapegoating or dehumanization | __ | [Quote or paraphrase] | [Brief analysis] |
| Evidence and attribution risk | __ | [Quote or paraphrase] | [Brief analysis] |
| Urgency and behavioral pressure | __ | [Quote or paraphrase] | [Brief analysis] |
| Narrative simplification | __ | [Quote or paraphrase] | [Brief analysis] |
| Memetic / sloganized design | __ | [Quote or paraphrase] | [Brief analysis] |
| Resistance to correction | __ | [Quote or paraphrase] | [Brief analysis] |
| Cultural-symbolic content | __ | [Quote or paraphrase] | [Brief analysis] |
| Ethical risk | __ | [Quote or paraphrase] | [Brief analysis] |

# Archetypes Detected

| Archetype | Assigned to | Supporting text or paraphrase | Narrative function |
|---|---|---|---|
| [Archetype] | [Actor/group/idea] | [Evidence] | [Function] |

If no meaningful archetype is present, state: “No clear archetypal structure detected.”

# Mana Analysis

| Element | Analysis |
|---|---|
| Primary source of mana | [What produces emotional/social force] |
| Emotional charge | [Fear, anger, pride, disgust, hope, nostalgia, etc.] |
| Promised reward | [Safety, certainty, belonging, agency, status, etc.] |
| Cost of refusal or doubt | [What the passage implies] |
| Implied audience action | [Believe, share, oppose, support, fear, mobilize, etc.] |

# Evidence Status

Classify the passage’s evidence status as one of:
- Evidence-rich and internally attributable
- Some support but material gaps
- Assertion-heavy or weakly attributable
- Not assessable from passage alone
- Contains a checkable claim requiring external verification

Then state:
- Specific factual claims requiring verification
- What evidence would be needed to assess them
- Whether the passage distinguishes evidence, inference, and opinion

# Caveats

Provide 2–4 bullets:
- The scores are analytic estimates of narrative structure, not proof of deception or intent.
- Archetypal and emotional language can be legitimate in art, faith, advocacy, memoir, political speech, and cultural storytelling.
- Factual accuracy requires separate source verification.
- State one passage-specific limitation, such as short length, missing context, unclear authorship, satire possibility, or absence of source links.

PASSAGE TO ANALYZE:
[PASTE PASSAGE HERE]</code></pre><h2>Suggested parameter settings</h2><p>If your LLM platform allows system or generation settings, these values should produce a more consistent analytical output:</p>
Setting | Suggested value | Why
-- | -- | --
Temperature | 0.1–0.3 | Reduces creative invention and makes ratings more repeatable
Top-p | 0.8–0.95 | Allows natural language variation without making the analysis erratic
Maximum output tokens | 1,500–2,500 | Enough room for tables, evidence excerpts, archetypes, mana, and caveats
Presence penalty | 0–0.2 | Helps prevent unnecessary topic drift
Frequency penalty | 0–0.2 | Reduces redundant phrasing
Web access | Off for first-pass structural analysis | Keeps the model from blending narrative analysis with unverified external claims
Web access | On for a separate evidence-verification pass | Useful only after the LLM has isolated specific, checkable factual claims
Citation requirement | Required when web access is on | Forces factual verification to be traceable
Output format | Markdown tables + fixed headings | Creates consistent, comparable records across passages

<h2>Recommended scoring logic</h2><p>Do not ask the model simply to “guess” a percentage. Require it to calculate a transparent score from the 12 dimensions.</p><p>You can add this optional scoring instruction immediately before the output format:</p><pre><code>SCORING METHOD

First score all 12 dimensions from 0 to 5.

Calculate the Disinfolklore Structural Index using the following weighted dimensions:

- Archetypal structure: 10%
- In-group / out-group boundary: 12%
- Emotional triggering: 10%
- Existential or sacred threat: 10%
- Scapegoating or dehumanization: 12%
- Evidence and attribution risk: 12%
- Urgency and behavioral pressure: 8%
- Narrative simplification: 8%
- Memetic / sloganized design: 5%
- Resistance to correction: 8%
- Cultural-symbolic content: 2%
- Ethical risk: 3%

For each dimension, divide the 0–5 score by 5, multiply by its weight, then sum the weighted values. Express the result as a percentage from 0% to 100%.

Interpret the Disinfolklore Structural Index as:
- 0–19%: Little or no Disinfolklore-like structure detected
- 20–39%: Limited signals; likely ordinary persuasion, cultural narrative, or rhetoric
- 40–59%: Mixed or moderate risk; further contextual and factual review warranted
- 60–79%: Strong Disinfolklore-like narrative structure
- 80–100%: Very strong manipulative narrative-risk pattern

Calculate Folklore Likelihood separately. Give particular weight to cultural-symbolic content, archetypal structure, moral framing, communal identity, ritual/traditional references, and oral-storytelling or legend-like features.

Do not mechanically convert a Disinfolklore Structural Index into a claim that the passage is false, coordinated, malicious, or intentionally deceptive.</code></pre><h2>Why two percentages matter</h2><p>A single “disinformation percentage” tends to collapse three different questions:</p><ol><li><strong>Narrative form:</strong> Does the message draw on archetypes, mythic motifs, cultural memory, or identity?</li><li><strong>Manipulative risk:</strong> Does it use those elements to induce fear, hostility, certainty, or uncritical action?</li><li><strong>Factual validity:</strong> Are its specific claims true, misleading, unsupported, or unverifiable?</li></ol><p>Your prompt keeps those separate. That is especially important for AI-governance, compliance, educational, and public-policy use, where a defensible assessment must distinguish a <strong>high-risk narrative pattern</strong> from a proven instance of intentional deception.</p></body></html><!--EndFragment-->
</body>
</html>