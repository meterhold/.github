<div align="center">

<a href="https://www.compositelogic.com/meterhold">
  <img src="https://raw.githubusercontent.com/meterhold/.github/main/profile/assets/meterhold-hero-banner.png" alt="MeterHold — In-VPC B2B AI Gross-Margin and Credit-Hold Engine on AWS DynamoDB" width="100%" />
</a>

<br />
<br />

[![CI](https://img.shields.io/github/actions/workflow/status/meterhold/meterhold/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/meterhold/meterhold/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/meterhold?style=flat-square&label=npm&color=0ea5e9)](https://www.npmjs.com/package/meterhold)
[![PyPI](https://img.shields.io/pypi/v/meterhold?style=flat-square&label=PyPI&color=0ea5e9)](https://pypi.org/project/meterhold/)
[![Terraform Registry](https://img.shields.io/badge/Terraform-meterhold%2Fmeterhold%2Faws-7B42BC?style=flat-square&logo=terraform&logoColor=white)](https://registry.terraform.io/modules/meterhold/meterhold/aws/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](https://github.com/meterhold/meterhold/blob/main/LICENSE)

**[Interactive Sandbox & Margin Lab](https://www.compositelogic.com/meterhold)** · **[Core Engine (`meterhold`)](https://github.com/meterhold/meterhold)** · **[Terraform Module](https://registry.terraform.io/modules/meterhold/meterhold/aws/latest)** · **[`llms.txt`](https://www.compositelogic.com/meterhold/llms.txt)**

</div>

---

### Stop Unbounded AI Seats & Runaway Agent Loops Before They Spend

One 200K-token power user or 50-worker retry burst can turn a **`$99/mo` B2B AI seat** into **`-317%` gross margin** hours before async billing dashboards or provider alerts fire.

**MeterHold™** enforces **pre-execution integer micro-USD credit holds** (`TENANT#{id}`), automatic flagship-to-fast model tier-down, paid-tool action deduplication, and deterministic 3-turn loop salvage **inside your own AWS account**—with **zero proxy hop** and **zero prompt or API-key custody**.

```mermaid
flowchart LR
  App["Your App / Agent\n(TypeScript or Python)"]
  Gate["MeterHold™ Lambda + DynamoDB\nAtomic Micro-USD Ledger\n(19.0 ms p50 · 0 Prompts / 0 Keys)"]
  LLM["OpenAI · Anthropic · Gemini\nAmazon Bedrock · Paid Tools"]
  Ledger["Immutable TX# Ledger\nEventBridge · CloudWatch · CFO Export"]

  App -->|"1. Reserve hold or RunTranche"| Gate
  Gate -->|"approvedModel / tier-down / shadow verdict"| App
  App <-->|"2. Direct prompt & SSE stream (no proxy hop)"| LLM
  App -->|"3. Settle actual tokens or void on failure"| Gate
  Gate -->|"Receipts & margin alerts"| Ledger
```

---

### Start in 60 Seconds

#### 1. Run an Offline Margin Autopsy (Zero AWS Credentials)

Replay the built-in 5-tenant B2B dataset—or your own OpenAI, Anthropic, Langfuse, LiteLLM, or Bedrock usage CSV—into a self-contained executive HTML report:

```bash
npx meterhold@latest replay --sample --html ./margin-autopsy.html
```

#### 2. Deploy In-VPC via Terraform Registry (Zero-Risk Shadow Mode First)

```hcl
module "meterhold" {
  source           = "meterhold/meterhold/aws"
  version          = "~> 0.6"
  name_prefix      = "meterhold-prod"
  enforcement_mode = "shadow" # Observe real traffic before enabling hard 429 cutoffs
}
```

#### 3. Wrap Any Model Call or Agent Loop (TypeScript or Python)

```bash
npm install meterhold        # TypeScript SDK + CLI
pip install meterhold        # Zero-dependency sync Python 3.11+ SDK (or meterhold[async])
```

---

### Verified Production Invariants

| Capability | Observed Live Benchmark (`us-east-1`) |
| :--- | :--- |
| **In-Region Pre-Auth Latency** | **`19.0 ms` p50** (`27.9 ms` p95) on ARM64 Graviton2 Lambda + DynamoDB (`164 B` payload) |
| **Zero-Overshoot Concurrency** | **`10/10` parallel burst requests** held strictly within integer micro-USD cap (`$0.00` observed burst overshoot) |
| **Zero-Risk Shadow Rollout** | `enforcement_mode = "shadow"` admits `200` while logging `WOULD_DENY` / `WOULD_DOWNGRADE` receipts |
| **Long-Context & GAAP Ready** | Built-in long-context cliff multipliers, reasoning tokens, and `COGS` / `R_AND_D` / `EVAL` cost categories |
| **Hierarchical Sub-Agent Caps** | Atomic monthly tenant cap + per-run cap + `rootRunId` sub-agent envelope via strict W3C `baggage` |
| **Zero Data Custody** | Prompts, completions, raw tool arguments, and provider API keys never leave your caller boundary |

---

### Repositories & Resources

| Repository / Surface | Description | Access |
| :--- | :--- | :--- |
| **[`meterhold/meterhold`](https://github.com/meterhold/meterhold)** | Core AWS Lambda + DynamoDB ledger engine, OpenAPI 3.1 contract, offline `replay` CLI, TypeScript SDK, Python SDK, & benchmark suite | MIT · `npm` · `PyPI` |
| **[`meterhold/terraform-aws-meterhold`](https://github.com/meterhold/terraform-aws-meterhold)** | Official AWS Terraform module (`ARM64` Lambda, DynamoDB table, `AWS_IAM` auth, Shadow mode, optional Ledger Stream & CloudWatch alarms) | [Terraform Registry ↗](https://registry.terraform.io/modules/meterhold/meterhold/aws/latest) |
| **[Interactive Live Lab](https://www.compositelogic.com/meterhold)** | Browser Burst/Loop Simulator, BYO Model Stack payback calculator, & AWS FinOps estimator | [`compositelogic.com/meterhold`](https://www.compositelogic.com/meterhold) |
| **[Composite Logic LLC](https://github.com/composite-logic)** | Principal Software Architecture studio behind MeterHold™ | [`github.com/composite-logic`](https://github.com/composite-logic) |
