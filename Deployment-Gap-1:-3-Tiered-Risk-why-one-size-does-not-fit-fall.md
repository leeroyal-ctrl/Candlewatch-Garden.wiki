Post 3: "Tiered Risk: Why One Size Fits Nothing"
The Deployment Gap — Series One: The Framework Architecture

Triage exists for a reason.

Picture a hospital's emergency department. A patient with a broken wrist and a patient in cardiac arrest are not the same situation. Routing them through the same intake process — the same speed, the same resources, the same urgency — doesn't protect anyone. It wastes capacity where stakes are low and fails the patient where stakes are high.

Now picture an AI harness deployment framework with no tiers. A creative writing assistant (April) and an autonomous clinical decision support tool (Dr. Jane) enter commerce under the same compliance requirements: the same audit burden, the same documentation standards. The result is identical to bad triage. The April will cost too much and require needless pre-testing on issues it will never Face. Dr. Jane will miss vital quality assurance testing that makes it safe for a sick human.  

Neither outcome is acceptable. One-size-fits-all compliance doesn't protect the public. It just makes the framework unworkable — and unworkable frameworks get ignored.

_**Here is a reasonable principle: compliance cost should scale with capability and risk. That's what tiering does. And tiering is what makes specialized AI products commercially viable at scale.**_

## The Commercial Case for Tiering

Frontier AI research is expensive, yet The products deployed around adequate models are where the revenue lives. The places we know about now are,  specialized tools for law, medicine, finance, education, infrastructure, defense. And More deployments will emerge for a generation. The more of those products that can reach the market, the more capital flows back to fund the next generation of frontier research. That's the virtuous cycle we've been tracing through this series.

But specialized products require specialization to be commercially viable. A builder developing a "contract review deployed product for mid-market law firms", or even a lawn mower, is operating in a different risk environment than a builder developing an "autonomous diagnostic deployed product for rural hospitals," or an autonomous robot. If they all face the same compliance burden, the products cannot cost effectively and safely scale. It may be simpler for the Frontier LLM builder, but running your company like its just a software exposes you and your customers to unacceptable risk and escalating cost.

One risk tier for all AI creates bureaucracy or skips governance. Risk classification that applies oversight proportionate to actual stakes and autonomy is what makes the system work. Agility at Scale.

## Tiering solves this by letting the market segment naturally

Not all AI systems warrant the same level of scrutiny. High-impact models require stricter controls. Lower impact models require lighter controls and this makes the lower tiers more commercially live. Knowing the tiers creates standards developers can design and budget for, reasonable documentation, appropriate review (or only Quality assurance if no review is needed.) Builders in higher-risk domains face proportionate requirements. Tiers limit more rigorous, more auditable, more logging, more disclosure to these kinds of deployed products because the stakes justify it. The framework becomes something you can actually build a business plan around.

## The Public-Interest Case for Tiering

Where AI is deployed in high-stakes domains — clinical decision support, credit underwriting, criminal justice, critical infrastructure — the consequences of failure are serious, sometimes irreversible, and often distributed across people who had no say in whether the product was deployed. High-risk classification depends on the domain, the capacity the model acquires with given tools, and its human oversight (or lack thereof.) Healthcare, employment, credit (consequential vs. advisory),. The question isn't just what the product does in a demo; it's what happens when it fails in the field, to whom, and whether they can recover.

AI risk classification is the systematic categorization of AI systems based on their potential for harm — considering harm severity, the probability of that harm occurring, and whether the damage can be reversed. Agility at Scale A framework that concentrates its most demanding requirements on these products is doing what product safety law is designed to do: protecting the people most exposed to the worst outcomes.

The inverse is equally important. Stratifying risks by severity and scale allows organizations to allocate resources proportionally to potential likelihood and impact. This tiered approach to governance means both comprehensive risk management and appropriate special handling for potentially catastrophic scenarios, balancing safety with continued innovation.Frontier Model Forum Tiering isn't a gift to lower-tier builders. It's a rational allocation of limited regulatory attention. You get to concentrate scrutiny where it belongs because you've thoughtfully defined where it doesn't belong.

 

What follows is an illustration, not a specification. The specific tier boundaries, the criteria for each, and the compliance obligations attached to each are exactly the kind of questions that require industry expertise, standards body engagement, and regulatory process to answer well. I'm not trying to resolve them here. I'm trying to make the architecture legible.

Think of five tiers, numbered zero through four.

Tier 0 — De minimus A Covered System deployment is Tier 0 where: (a) it uses covered model mechanisms;
(b) it does not generate novel content; and limited to inbound Rag.
(c) it does not make or materially determine decisions having a material effect on a person.
Tier 0 generally includes systems limited to classification, filtering, ranking, recommendation, prediction, or similar bounded operations that do not independently create novel output and do not produce material-effect determinations about persons
 General purpose, no held-out domain claims. A general-purpose assistant that makes no specific domain claims, operates under human oversight, and is not sold into regulated use cases. The compliance requirement is primarily disclosure: what it is, what it isn't, what known limitations it carries. No pre-market review. Registration only. Examples: general productivity assistants, creative writing tools, consumer-facing chat interfaces.


Tier 1 — Domain-adjacent, advisory only. Products making soft domain claims — "useful for legal research," "helpful for fitness planning" — but explicitly advisory, with human final authority, and not marketed into regulated professional practice. Disclosure plus basic performance documentation against defined accuracy floors. Examples: a consumer-facing legal FAQ tool, a dietary guidance app, an entry-level coding assistant.
A Covered System deployment is Tier 1 where: (a) it generates novel content;
(b) it cannot take consequential action; and
(c) no higher tier or classification floor applies.

Tier 1 generally includes systems in which the human user remains the sole actor outside the user session and the system’s outputs do not by themselves alter external systems, records, legal relations, or third-party communications.

Tier 2 — Standard Risk , Specialized and consequential, human in the loop. Products embedded in consequential decisions — HR screening, loan pre-qualification, educational assessment — but with human review before final action. Meaningful compliance: documented performance benchmarks, bias and fairness testing, audit trails, disclosure to affected individuals. Periodic post-market monitoring. 

Examples: a recruiting screening tool, a mortgage pre-approval assistant, an adaptive tutoring system.

Tier 3 — Higher Hazard High-stakes, limited autonomy, regulated domain. Products operating in clinical, legal, financial, or infrastructure contexts with meaningful decision weight — not merely advisory. Pre-market performance review, rigorous documentation, audit rights, incident reporting, and ongoing post-market surveillance. Examples: a clinical decision support system, an autonomous underwriting engine, a legal research tool sold into active case management.

Tier 4 — Exceptional Hazard Autonomous, safety-critical, high reversibility cost. Products operating with significant autonomy in safety-critical environments where failures could cause serious harm at scale — and where recovery is difficult or impossible. The most demanding pre-market review, mandatory third-party audit, continuous monitoring, public incident reporting, and clear liability allocation. These are domains where AI could lower barriers to conducting attacks against critical infrastructure, or where the potential impacts to public safety and security could be severe and felt on a large scale. Frontier Model Forum Examples: AI-embedded critical infrastructure control systems, autonomous medical devices, systems with meaningful national security implications.

To be clear: these numbers, these names, and these examples are placeholders. The purpose of sketching them is to show that the tier structure has an internal logic — and that the logic is proportionality, not arbitrary bureaucracy.

What Determines a Tier

I'm thinking there are at least five consequential variables: 

1. **Use domain** healthcare, employment, credit — is a primary driver of high-risk classification.GLACIS Domain tells you something about the regulatory context that already exists, the vulnerability of the people involved, and the standards infrastructure that can be leveraged.

2. **Decision autonomy**. How much of the consequential decision does the product make without human review? The level of decision autonomy is one of the critical classification variables, alongside data sensitivity, affected population size, and reversibility.Agility at Scale A product that flags for human review is materially different from one that acts.

3. **Scale **How many people are affected, at what frequency? A product used by one hospital is a different risk surface than one deployed across a national health system. Scale multiplies whatever the underlying risk profile is.

4. **Reversibility** This is the variable that gets underweighted in most conversations. What distinguishes AI risk from general risk management is the interplay of harm severity, harm probability, and reversibility of harm — dimensions that traditional frameworks weren't designed to capture.Agility at Scale A wrongly denied loan has a path to appeal. A wrongly performed diagnostic action during a procedure may not.

5.** Held-out claims** What does the product claim to do? A product that explicitly claims clinical accuracy for diagnostic use has made a commitment that a general-purpose tool has not. Claims drive the tier as much as capability does. This is where marketing and compliance have to talk to each other — because a product that is built to one standard and sold as another is a mismatch the framework has to resolve.

The Hard Questions

Who classifies, and who reviews the classification? The builder classifying their own product against tier criteria is a starting point, not an endpoint. Some products will be straightforward. Others will sit at tier boundaries where the classification is genuinely contested. The framework needs a process for that — and a body with the technical competence to adjudicate it — that isn't so slow it becomes a bottleneck to deployment.

What triggers movement between tiers? Automated reclassification triggers — based on performance degradation, data distribution shifts, or regulatory changes — ensure that governance keeps pace with operational reality.Agility at Scale A product sold as Tier 1 that begins to be used as Tier 3 in practice, or that adds capabilities that push it up the scale, needs a mechanism to move. The framework has to be dynamic, not a one-time gate at launch.

How does this interact with state authority? Federal tiering establishes a floor. States will retain authority over many of the domains where higher-tier products operate — healthcare licensing, legal practice, financial regulation. The framework needs to be designed so that federal tier standards and state domain authority reinforce each other rather than create compliance contradictions.

What about general-purpose systems? General-purpose AI systems can be deployed in multiple fields and with different tasks, some of which were unintended by the developers. This definition could also include open-source AI models. Indeed, if the intended purposes are not foreseeable, due to their scalability and vast flexibility, neither are the fundamental values that AIs would affect and based on which their risk would be categorized.SpringerLink A foundation model accessed through an API isn't the same as a deployed product — but it can become many deployed products. The parent-child architecture from Post 1 matters here: the product layer is where tier assignment lives, and the framework needs clear rules about when API access alone triggers obligations.

How does sandbox handoff work? Products coming out of the deployment sandbox carry performance data that should directly inform tier classification. That's one of the things the sandbox is for. The process for translating sandbox findings into tier assignments — and for handling products that performed differently in the sandbox than they do in production — is a design problem that deserves real attention.

What Tiering Is Not
A few disarmings, because this architecture gets misread.

Tiering is not a bottleneck. The purpose of a tiered framework is to reduce friction for lower-risk products, not add friction uniformly. Most products that want to come to market quickly should be able to. The higher tiers impose more — but those impositions are proportionate to what's actually at stake.

Tiering is not permanent assignment. Products move. Capabilities expand. Use cases drift. The organizations that struggle most are the ones where classification happens only once — at deployment — and never gets revisited. AI risk classification should occur at design, procurement, deployment, and during periodic re-evaluation stages. Context changes. A model that was low-risk when processing anonymized data becomes high-risk when connected to personally identifiable information.Agility at Scale The framework has to accommodate that.

Tiering is not a substitute for domain expertise. The framework sets the structure. The content of the standards within each tier — what accuracy means for a clinical tool, what fairness requires in credit underwriting, what audit means for an infrastructure system — has to be developed with the people who understand those domains. That's not a limitation; it's the design. Federal product safety law creates the framework. The technical standards that give the framework teeth are built collaboratively.

Tiering is not a penalty for ambition. A Tier 4 product isn't a bad product. It's a product operating in a high-stakes environment where the public has a legitimate interest in knowing it was built and tested to a correspondingly high standard. The builders developing those products are doing some of the most important work in the field. The framework should treat them accordingly — rigorous, yes, but with a defined path to market, not an indefinite waiting room.

Where Industry Expertise Matters Most
I'll close with what I see as the honest ask to the builders, labs, and standards professionals who are best positioned to shape this.

The tier variables I've described — use domain, autonomy, scale, reversibility, held-out claims — are the right starting vocabulary. But they need to be specified. What counts as "high autonomy" in a clinical context? What scale threshold changes the risk surface? What documentation satisfies "audit trail" for a Tier 3 product in financial services? If you can't explain a model's decision, you can't govern itclarifai — and the standards that make decisions explainable in each domain are domain-specific knowledge that no framework drafter can supply from first principles.

The people who build these products know where the tier boundaries are ambiguous. They know which classification variables are easy to measure and which ones are contested. They know where the compliance burden, if designed badly, becomes a barrier rather than a floor. Monitoring cadence by tier — continuous automated monitoring for high-risk systems, periodic reviews for minimal risk — is the kind of operational specificityAgility at Scale that has to emerge from practice, not just from policy drafting.

That's the invitation. Not to fight the tiers, but to help get them right.

The more specialized products you ship, the more you can spend on making your frontier model smarter. And the more precisely the tiers are drawn, the more confident smaller builders can be that specialization is a viable business — not a compliance minefield.

Next in the series: Post 4 — "Product Safety, Not Speech Regulation." The constitutionally durable path to a national AI market runs through product safety law, not content regulation. Here's why the non-compulsion principle matters — and what it protects.

