I am designing a Safety Governance Middleware solution and need CPU/GPU node requirements and cloud infrastructure sizing for both Proof of Concept (POC) and Production environments.

## Business Context

1. Industry/Domain: [e.g., financial services, healthcare, retail, general enterprise]
2. Regulatory Requirements: [e.g., SOC2, HIPAA, GDPR, PCI-DSS, none specific]
3. Data Sensitivity Level: [e.g., public, internal, confidential, highly restricted]

## Workload Specifications

4. Expected Users:
   - POC: [number of test users]
   - Production: [number of end users]

5. Expected Requests per Second (RPS):
   - POC: [estimated RPS]
   - Production Peak: [estimated peak RPS]
   - Production Average: [estimated average RPS]

6. Request Characteristics:
   - Average input token count: [e.g., 500 tokens]
   - Average output token count: [e.g., 1000 tokens]
   - Maximum input token count: [e.g., 4000 tokens]

## Safety Governance Requirements

7. Input Safety Checks Required (select all that apply):
   [ ] Prompt injection detection
   [ ] Jailbreak detection
   [ ] PII detection/redaction
   [ ] Toxicity/hate speech detection
   [ ] Topic restriction enforcement
   [ ] Blocklist/allowlist filtering
   [ ] Rate limiting per user/organization
   [ ] Authentication/authorization
   [ ] Input schema validation
   [ ] Custom policy evaluation
   [ ] Other: [specify]

8. Output Safety Checks Required (select all that apply):
   [ ] Hallucination detection
   [ ] Factual grounding verification
   [ ] PII leakage prevention
   [ ] Toxicity filtering
   [ ] Relevance scoring
   [ ] Citation/attribution verification
   [ ] Confidential data leakage prevention
   [ ] Brand safety filtering
   [ ] Bias detection
   [ ] Custom output policies
   [ ] Other: [specify]

9. Guardrail Models Required:
   [ ] Llama Guard or similar
   [ ] NeMo Guardrails
   [ ] Custom fine-tuned classifiers
   [ ] Embedding-based similarity detection
   [ ] External moderation API (e.g., OpenAI Moderation, Perspective API)
   [ ] Other: [specify]

## Latency Requirements

10. Maximum Acceptable Latency Added by Governance Layer:
    - POC: [e.g., 500ms acceptable]
    - Production: [e.g., 100ms target, 200ms maximum]

11. Latency Priority: [e.g., latency-critical, balanced, accuracy-critical]

## Availability Requirements

12. Uptime SLA:
    - POC: [e.g., best effort]
    - Production: [e.g., 99.9%, 99.95%, 99.99%]

13. Disaster Recovery Requirements:
    - POC: [e.g., none]
    - Production: [e.g., single region, multi-region, active-active]

## Integration Context

14. LLM Infrastructure:
    - Model(s) in use: [e.g., GPT-4, Claude, Llama 3, Mistral, internal model]
    - Hosted where: [e.g., OpenAI API, Azure OpenAI, AWS Bedrock, self-hosted]
    - Existing inference server: [e.g., vLLM, Triton, TGI, none]

15. Existing Infrastructure:
    - Cloud provider preference: [e.g., AWS, GCP, Azure, multi-cloud, on-premises]
    - Kubernetes available: [yes/no]
    - Existing vector database: [e.g., Pinecone, Weaviate, pgvector, none]
    - Existing observability stack: [e.g., Datadog, Prometheus/Grafana, Splunk, none]

## Data and Storage

16. Policy/Rules Storage:
    - Number of custom policies: [e.g., 50 rules]
    - Policy update frequency: [e.g., daily, weekly, real-time]

17. Audit and Logging:
    - Log retention period: [e.g., 30 days, 1 year, 7 years]
    - Log all requests: [yes/no]
    - Log full request/response content: [yes/no]

18. Vector Storage (if applicable):
    - Number of embeddings to store: [e.g., 1 million known harmful patterns]
    - Embedding dimensions: [e.g., 1536]

## Budget Constraints (Optional)

19. Monthly Infrastructure Budget:
    - POC: [e.g., $5,000/month maximum]
    - Production: [e.g., $50,000/month target]

20. Preference: [e.g., optimize for cost, optimize for performance, balanced]

## Timeline

21. POC Duration: [e.g., 4 weeks]
22. Production Launch Target: [e.g., Q3 2025]

## Additional Context

23. Any specific constraints, requirements, or context not covered above:
[free text]