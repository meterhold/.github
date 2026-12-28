# MeterHold™

**In-account B2B AI gross-margin, per-tenant credit holds, and agent cost circuit breakers on AWS DynamoDB.**

Enforce pre-execution integer micro-USD holds (`TENANT#{id}`), automatic flagship-to-fast model tier-down, paid-tool deduplication, and deterministic 3-turn loop salvage inside your own AWS account—before OpenAI, Anthropic, Amazon Bedrock, Gemini, or paid agent tools spend the budget. Prompts, completions, and provider API keys never leave your VPC.

> Built by **[Composite Logic LLC](https://www.compositelogic.com)** · MIT License · [Interactive Live Lab](https://www.compositelogic.com/meterhold)

---

## Try It in 60 Seconds (Zero AWS Credentials)

Run an offline executive Margin Autopsy against the built-in 5-tenant B2B dataset or your own OpenAI, Anthropic, Langfuse, LiteLLM, or Bedrock usage CSV:

```bash
npx meterhold@latest replay --sample --html ./margin-autopsy.html
```

---

## Production Performance & Invariants

| Guarantee | Verified Behavior |
| :--- | :--- |
| **In-Region Pre-Auth Latency** | `19.0 ms` p50 (`27.9 ms` p95) on ARM64 Lambda + DynamoDB (`164 B` payload) |
| **Zero-Overshoot Burst Control** | `10/10` concurrent burst requests held strictly within integer micro-USD budget (`$0.00` overshoot) |
| **Zero-Risk Shadow Rollout** | `enforcement_mode = "shadow"` observes real production traffic (`WOULD_DENY` / `WOULD_DOWNGRADE`) before flipping hard `429` cutoffs |
| **Zero Data Custody** | Prompts, completions, raw tool arguments, and provider API keys never touch MeterHold |

---

## Repositories & Distribution

| Artifact | Purpose | Install / Link |
| :--- | :--- | :--- |
| **[`meterhold/meterhold`](https://github.com/meterhold/meterhold)** | Core AWS Lambda + DynamoDB ledger engine, OpenAPI spec, CLI (`replay`), TypeScript SDK, & Python SDK | `npm i meterhold` · `pip install meterhold` |
| **[`meterhold/terraform-aws-meterhold`](https://github.com/meterhold/terraform-aws-meterhold)** | Official AWS Terraform module (Lambda ARM64, DynamoDB table, IAM-first auth, optional Shadow mode & Ledger Stream) | [`meterhold/meterhold/aws`](https://registry.terraform.io/modules/meterhold/meterhold/aws/latest) |
| **Interactive Sandbox & Docs** | Live browser Chaos/Burst simulator, BYO Model Stack payback calculator, & AWS FinOps estimator | [`compositelogic.com/meterhold`](https://www.compositelogic.com/meterhold) |
| **Machine-Readable Spec** | Concise LLM/agent integration specification for coding assistants | [`compositelogic.com/meterhold/llms.txt`](https://www.compositelogic.com/meterhold/llms.txt) |
