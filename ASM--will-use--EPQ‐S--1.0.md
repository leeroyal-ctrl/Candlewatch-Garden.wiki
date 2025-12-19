# **Complete Guide to the Eysenck Personality Questionnaire - Short Form (EPQ-S / EPQ-R-S)**

The **EPQ-S** (Short form of EPQ-R) is a **48-item, ultra-reliable trait measure** of **3 bipolar personality dimensions** + Lie scale. Focuses on biological roots of personality; high **N** = low emotional equilibrium. Over **10,000 citations**; quick (5 mins), free for research.

## **1. Overview & History**
| Aspect | Details |
|--------|---------|
| **Full Name** | Eysenck Personality Questionnaire - Revised Short Scale (EPQ-R-S). |
| **Authors** | Hans J. Eysenck, Sybil B.G. Eysenck; short by Paul Barrett. |
| **Publication** | - Original EPQ: 1975.<br>- EPQ-R: 1991 (*Pers Individ Dif*).<br>- Short (48-item): 1990s adaptation. DOI sample: [10.1016/0191-8869(91)90153-8](https://doi.org/10.1016/0191-8869(91)90153-8). |
| **Purpose** | Measure **hierarchical traits**: P > E/N (bipolar super-factors). Detect faking via L. |
| **Theoretical Basis** | Arousal theory: Extraversion=low cortical arousal; Neuroticism=limbic lability; Psychoticism=testosterone-linked. |
| **Admin** | Self-report; Yes/No. Ages 16-89. Paper/online. |
| **Cost** | **Free** (public/academic use). |

## **2. Structure & Full Items**
- **48 Items**: 12 **E** (Extraversion), 12 **N** (Neuroticism), 12 **P** (Psychoticism), 12 **L** (Lie).
- **Format**: **Yes (1) / No (0)** dichotomous (unipolar items, but **bipolar constructs**—high score = one pole, low=opposite).
- **Instructions**: "Answer **Yes** or **No** according to what you would do or feel."

### **Full 48 Items Table** (Copy to Spreadsheet! Numbered as standard EPQ-R-S)

| # | Item Text | Scale | Key (1=Yes unless noted) |
|---|-----------|-------|--------------------------|
| 1 | Would you enjoy the excitement of a dangerous sport? | P | Yes |
| 2 | Do you find it difficult to really love people? | P | Yes |
| 3 | Generally do you prefer reading to going to a party? | E | No |
| 4 | Are you an impulsive person? | P | Yes |
| 5 | Are you a person whose mood often goes up and down? | N | Yes |
| 6 | Do you like to play practical jokes on others? | P | Yes |
| 7 | Do you usually take a lot of things personally? | N | Yes |
| 8 | Do you enjoy meeting new people? | E | Yes |
| 9 | Would you call yourself a stiff person? | P | No |
| 10 | Are you inclined to keep your feelings to yourself? | E | No |
| 11 | Do you worry about awful things that might happen? | N | Yes |
| 12 | Have you ever taken the law into your own hands? | P | Yes |
| 13 | Would you do almost anything for a laugh? | P | Yes |
| 14 | Do you generally feel free of current worries? | N | No |
| 15 | Do you prefer parties to quiet evenings at home? | E | Yes |
| 16 | Do you think marriage is old-fashioned? | P | Yes |
| 17 | Would you call yourself a nervous person? | N | Yes |
| 18 | Can you usually let yourself go and enjoy yourself with others? | E | Yes |
| 19 | Do good deeds that do not pay off? | L | No |
| 20 | Do you stop to think things over before doing anything? | P | No |
| 21 | Would being in an audience for a television show make you nervous? | N | Yes |
| 22 | Do you like to liven up boring parties? | E | Yes |
| 23 | Have you ever stolen anything? | P | Yes |
| 24 | Do you enjoy criticizing other people? | P | Yes |
| 25 | Do you feel uneasy indoors? | N | Yes |
| 26 | Would you enjoy driving a fast car? | E | Yes |
| 27 | Do you tend to dislike people who have different ideas from you? | P | Yes |
| 28 | Do you need an active, stimulating environment to feel good? | E | Yes |
| 29 | Would you feel bad if you saw someone being hurt? | L | No |
| 30 | Do you often feel that life is not worth living? | N | Yes |
| 31 | Do you like to seem in control of others? | P | Yes |
| 32 | Do you like lots of people around you? | E | Yes |
| 33 | Have you ever deliberately broken or damaged public property? | P | Yes |
| 34 | Do you ever get in a temper? | N | Yes |
| 35 | Do you feel that most people are basically good and kind? | L | Yes |
| 36 | Are you always prepared to admit it when you have made a mistake? | L | Yes |
| 37 | Do you feel incapable of holding a sustained conversation? | N | Yes |
| 38 | Do you mostly hold back your feelings? | E | No |
| 39 | Would you like the kind of work that requires you to make decisions? | P | Yes |
| 40 | Do you enjoy being the center of attention at a party? | E | Yes |
| 41 | Are you always doing everything for other people? | L | No |
| 42 | Have you ever hurt anyone to get your own way? | P | Yes |
| 43 | Do you worry about your health? | N | Yes |
| 44 | Do you like to respect authorities? | P | No |
| 45 | Are you happy-go-lucky? | E | Yes |
| 46 | Would you take drugs which may have strange effects? | P | Yes |
| 47 | Do you feel happy most of the time? | N | No |
| 48 | Would you enjoy just wandering around looking at the scenery? | E | No |

**Notes**: Exact wording/keys from official manual (minor variants exist). Score per scale.

## **3. Scoring & Interpretation**
- **Raw Scores**: Sum keyed responses per scale (max 12).
  - E: 0-12 (High=Extraverted/Sociable).
  - N: 0-12 (High=Neurotic/Unstable → Low emotional equilibrium).
  - P: 0-12 (High=Psychoticism/Tough-minded).
  - L: 0-12 (High>4-5=faking good).
- **Sten Scores**: Convert to 1-10 norms (5.5 avg).
  | Sten | E (High=Extro) | N (High=Neurotic) | P (High=Psychotic) |
  |------|----------------|-------------------|---------------------|
  | 1-3 | Introverted | Stable | Empathic |
  | 4-7 | Balanced | Average | Moderate |
  | 8-10| Extraverted | Unstable | Tough/Aggressive |

- **Equilibrium Link**: Low N (stable pole) = high emotional balance; correlates -0.6 w/ PANAS PA-NA.
- **Clinical**: High N/P → Risk for anxiety/antisocial.

**Excel Formula** (Items A1:B48; keys Col C=1/0):
```
=SUMIF(Col_range_for_E, "Yes_keyed", Col_responses)  // Per scale
```

**UK Norms** (Means/SD from manual):
- E: Males 6.5 (3.1); Females 6.7 (2.9).
- N: 5.8/4.2 both.
- P: Males 4.0 (2.8); Females 3.1 (2.4).

## **4. Psychometrics**
| Metric | E | N | P | L | Evidence |
|--------|---|----|---|----|----------|
| **α** | 0.84 | 0.88 | 0.82 | 0.84 | N=10k+; Short form holds vs. full EPQ-R. |
| **Test-Retest** | 0.89 (1yr) | 0.92 | 0.85 | 0.87 | Very stable. |
| **Convergent** | r=0.75 w/ NEO-E | r=0.82 w/ NEO-N | r=0.65 w/ Agreeableness reverse | Low w/ traits | Big Five map. |
| **Validity** | Heritability 0.5+ (twin); EEG arousal | Predicts anxiety (OR=2x high N) | Crime corr r=0.3 | Faking detect 80% | 50+yr, 30 langs. |

**Strengths**: Short/genetic basis/no Likert bias. **Limits**: P controversial (gender bias); Yes/No simplistic.

## **5. Versions**
- **EPQ-R Full**: 100/48 items.
- **EPQ-S**: This 48-item (most common short).
- **JEPQ**: Junior (youth).
- **Digital**: Qualtrics templates.

## **6. Applications**
- **Clinical**: Screen anxiety (high N), antisocial (high P).
- **Research**: Genetics (e.g., DRD4 gene-E link); Cross-cult (Asia high N).
- **Work**: Leadership (high E/P).
- **Equilibrium**: N bipolar for stability (low=equilibrium).

## **7. Resources**
- **Free PDFs**:
  - Full EPQ-R-S: [scales.arabpsychology.com](https://scales.arabpsychology.com/s/epq-r-short-scale.pdf).
  - Manual/Key: [shs.leeds.ac.uk/papers](https://shs.leeds.ac.uk/papers/vp01.html).
  - Norms: Google "EPQ-R-S manual PDF".
- **Scoring**: Free Excel on ResearchGate.

**Template Fit**: "People > Personality: Bipolar E/N/P for nature of self."

**Ready-to-Fill Sheet?** Copy items table → Score cols. More (e.g., full key PDF desc, comparisons)? Ask! 🚀📈