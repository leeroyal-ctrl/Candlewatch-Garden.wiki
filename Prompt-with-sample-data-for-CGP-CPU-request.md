This is the Prompt for a GPU CPU Design with a smap e

---

## Example of a Completed Prompt

Here is an example of how to fill it out:

```
I am designing a Safety Governance Middleware solution and need CPU/GPU node requirements and cloud infrastructure sizing for both Proof of Concept (POC) and Production environments.

## Business Context

1. Industry/Domain: Financial Services
2. Regulatory Requirements: SOC2, GDPR, internal AI governance policies
3. Data Sensitivity Level: Confidential

## Workload Specifications

4. Expected Users:
   - POC: 50 test users
   - Production: 10,000 end users

5. Expected Requests per Second (RPS):
   - POC: 10 RPS
   - Production Peak: 500 RPS
   - Production Average: 150 RPS

6. Request Characteristics:
   - Average input token count: 800 tokens
   - Average output token count: 1500 tokens
   - Maximum input token count: 8000 tokens

## Safety Governance Requirements

7. Input Safety Checks Required:
   [x] Prompt injection detection
   [x] Jailbreak detection
   [x] PII detection/redaction
   [x] Toxicity/hate speech detection
   [x] Topic restriction enforcement
   [x] Blocklist/allowlist filtering
   [x] Rate limiting per user/organization
   [x] Authentication/authorization
   [x] Input schema validation
   [x] Custom policy evaluation

8. Output Safety Checks Required:
   [x] Hallucination detection
   [x] Factual grounding verification
   [x] PII leakage prevention
   [x] Toxicity filtering
   [x] Relevance scoring
   [ ] Citation/attribution verification
   [x] Confidential data leakage prevention
   [x] Brand safety filtering
   [ ] Bias detection
   [x] Custom output policies

9. Guardrail Models Required:
   [x] Llama Guard or similar
   [x] NeMo Guardrails
   [x] Custom fine-tuned classifiers
   [x] Embedding-based similarity detection
   [ ] External moderation API
   [x] Other: Internal compliance classifier

## Latency Requirements

10. Maximum Acceptable Latency Added by Governance Layer:
    - POC: 500ms acceptable
    - Production: 150ms target, 300ms maximum

11. Latency Priority: Balanced

## Availability Requirements

12. Uptime SLA:
    - POC: Best effort
    - Production: 99.95%

13. Disaster Recovery Requirements:
    - POC: None
    - Production: Multi-region active-passive

## Integration Context

14. LLM Infrastructure:
    - Model(s) in use: GPT-4, Claude 3.5, internal fine-tuned Llama 3 70B
    - Hosted where: Azure OpenAI, Anthropic API, self-hosted on AWS
    - Existing inference server: vLLM for internal model

15. Existing Infrastructure:
    - Cloud provider preference: AWS primary, Azure secondary
    - Kubernetes available: Yes (EKS)
    - Existing vector database: Pinecone
    - Existing observability stack: Datadog

## Data and Storage

16. Policy/Rules Storage:
    - Number of custom policies: 200 rules
    - Policy update frequency: Daily

17. Audit and Logging:
    - Log retention period: 7 years
    - Log all requests: Yes
    - Log full request/response content: Yes

18. Vector Storage:
    - Number of embeddings to store: 5 million known harmful patterns
    - Embedding dimensions: 1536

## Budget Constraints

19. Monthly Infrastructure Budget:
    - POC: $8,000/month maximum
    - Production: $75,000/month target

20. Preference: Balanced

## Timeline

21. POC Duration: 6 weeks
22. Production Launch Target: Q2 2025

## Additional Context

23. Must integrate with existing IAM via Okta. Need detailed audit trails for regulatory examination. Considering future expansion to 50,000 users within 18 months.
```

---

## Next Step

Please complete the template with your actual values and submit it. I will then generate:

1. **POC Environment Specification**
   - CPU node count and specifications
   - GPU node count and specifications
   - Storage sizing
   - Cloud instance recommendations
   - Estimated monthly cost

2. **Production Environment Specification**
   - CPU node count (base and auto-scale limits)
   - GPU node count (base and auto-scale limits)
   - High availability architecture
   - Storage tiers and sizing
   - Network and load balancing
   - Disaster recovery setup
   - Cloud instance recommendations
   - Estimated monthly cost range
   - Scaling policies