# Safety Governance Middleware Sizing Questionnaire
## Minimum POC Specifications

---

## Business Context

**1. Industry/Domain:** General Enterprise

**2. Regulatory Requirements:** None specific (POC phase)

**3. Data Sensitivity Level:** Internal

---

## Workload Specifications

**4. POC Users:** 10

**5. Production Users:** TBD after POC

**6. POC RPS:** 5

**7. Production Peak RPS:** TBD after POC

**8. Production Average RPS:** TBD after POC

**9. Average Input Token Count:** 500

**10. Average Output Token Count:** 1000

**11. Maximum Input Token Count:** 4000

---

## Input Safety Checks Required (mark with X)

**12a. [X] Prompt injection detection**

**12b. [X] Jailbreak detection**

**12c. [X] PII detection/redaction**

**12d. [X] Toxicity/hate speech detection**

**12e. [ ] Topic restriction enforcement**

**12f. [X] Blocklist/allowlist filtering**

**12g. [X] Rate limiting per user/organization**

**12h. [X] Authentication/authorization**

**12i. [X] Input schema validation**

**12j. [ ] Custom policy evaluation**

**12k. [ ] Other (specify):**

---

## Output Safety Checks Required (mark with X)

**13a. [ ] Hallucination detection**

**13b. [ ] Factual grounding verification**

**13c. [X] PII leakage prevention**

**13d. [X] Toxicity filtering**

**13e. [ ] Relevance scoring**

**13f. [ ] Citation/attribution verification**

**13g. [X] Confidential data leakage prevention**

**13h. [ ] Brand safety filtering**

**13i. [ ] Bias detection**

**13j. [ ] Custom output policies**

**13k. [ ] Other (specify):**

---

## Guardrail Models Required (mark with X)

**14a. [X] Llama Guard or similar**

**14b. [ ] NeMo Guardrails**

**14c. [ ] Custom fine-tuned classifiers**

**14d. [X] Embedding-based similarity detection**

**14e. [ ] External moderation API**

**14f. [ ] Other (specify):**

---

## Latency Requirements

**15. POC Latency Budget (ms):** 500

**16. Production Latency Target (ms):** TBD after POC

**17. Production Latency Maximum (ms):** TBD after POC

**18. Latency Priority:** Balanced

---

## Availability Requirements

**19. POC Uptime SLA:** Best effort

**20. Production Uptime SLA:** TBD after POC

**21. POC Disaster Recovery:** None

**22. Production Disaster Recovery:** TBD after POC

---

## LLM Infrastructure

**23. Model(s) in Use:** GPT-4 or Claude 3.5 Sonnet (API-based)

**24. LLM Hosting Location:** OpenAI API or Anthropic API

**25. Existing Inference Server:** None

---

## Existing Infrastructure

**26. Cloud Provider Preference:** AWS

**27. Kubernetes Available (yes/no):** No (use managed services for POC)

**28. Existing Vector Database:** None (provision for POC)

**29. Existing Observability Stack:** None (use CloudWatch for POC)

---

## Policy/Rules Storage

**30. Number of Custom Policies:** 10

**31. Policy Update Frequency:** Weekly

---

## Audit and Logging

**32. Log Retention Period:** 30 days

**33. Log All Requests (yes/no):** Yes

**34. Log Full Request/Response Content (yes/no):** Yes

---

## Vector Storage

**35. Number of Embeddings to Store:** 100,000

**36. Embedding Dimensions:** 1536

---

## Budget Constraints

**37. POC Monthly Budget:** $3,000

**38. Production Monthly Budget:** TBD after POC

**39. Optimization Preference:** Cost

---

## Timeline

**40. POC Duration:** 4 weeks

**41. Production Launch Target:** TBD after POC

---

## Additional Context

**42. Other Constraints or Requirements:** Minimal infrastructure complexity. Prefer managed services where possible. Goal is to validate safety governance approach before scaling.

---

# Minimum POC Infrastructure Recommendation

Based on the above specifications:

## CPU Nodes

| Component | Instance Type | Count | Monthly Cost |
|-----------|---------------|-------|--------------|
| Governance API Server | t3.large (2 vCPU, 8GB) | 1 | $60 |
| Policy Engine | t3.medium (2 vCPU, 4GB) | 1 | $30 |
| Redis Cache | t3.small (2 vCPU, 2GB) | 1 | $15 |

## GPU Nodes

| Component | Instance Type | Count | Monthly Cost |
|-----------|---------------|-------|--------------|
| Llama Guard / Embedding Service | g4dn.xlarge (1x T4, 16GB GPU, 4 vCPU, 16GB RAM) | 1 | $380 |

## Storage

| Component | Type | Size | Monthly Cost |
|-----------|------|------|--------------|
| PostgreSQL (policies/audit) | RDS db.t3.micro | 20GB | $15 |
| Vector Database | Pinecone Starter or pgvector on RDS | 100K vectors | $0-70 |
| Logs | CloudWatch Logs | 10GB | $5 |
| Object Storage | S3 | 50GB | $1 |

## Network

| Component | Monthly Cost |
|-----------|--------------|
| Load Balancer (ALB) | $20 |
| Data Transfer | $10 |

---

## POC Cost Summary

| Category | Monthly Cost |
|----------|--------------|
| CPU Compute | $105 |
| GPU Compute | $380 |
| Database/Storage | $91 |
| Network | $30 |
| LLM API Costs (estimated) | $500-1000 |
| **Total Infrastructure** | **~$606** |
| **Total with LLM API** | **~$1,100-1,600** |

---

## POC Architecture Diagram

```
Users (10)
    ↓
Application Load Balancer
    ↓
Governance API Server (t3.large)
    ↓
┌─────────────────────────────────────┐
│         CPU Processing              │
│  • Auth/Rate Limiting               │
│  • Input Validation                 │
│  • Blocklist Filtering              │
│  • Policy Evaluation                │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│         GPU Processing              │
│  • Llama Guard (g4dn.xlarge)        │
│  • Embedding Generation             │
│  • Toxicity Classification          │
└─────────────────────────────────────┘
    ↓
External LLM API (OpenAI/Anthropic)
    ↓
┌─────────────────────────────────────┐
│       Output Processing (CPU)       │
│  • PII Leakage Check                │
│  • Toxicity Filtering               │
│  • Confidential Data Check          │
└─────────────────────────────────────┘
    ↓
Response to User

Supporting Services:
• PostgreSQL (RDS) - Policies, Audit Logs
• Redis - Caching, Rate Limiting
• Pinecone/pgvector - Vector Similarity
• CloudWatch - Monitoring/Logging
• S3 - Long-term Log Storage
```

---

## Notes

- Single availability zone acceptable for POC
- No redundancy required
- Manual deployment acceptable (no CI/CD required)
- Can scale GPU node down when not in use to reduce costs
- Consider spot instances for GPU to reduce costs by 60-70%