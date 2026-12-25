# Production Non-Negotiables ("Zero Room for Error" Notes)

A living field manual of production failure modes, blast-radius controls, and enterprise guardrails gathered while working through *GenAI on Google Cloud*.

---

## Chapter 1: Foundation Models, Prompting & Agent Anatomy

### 1. Runaway Agent Loops (`while True:` is Forbidden in Production)
An unbounded agent loop (`while True:`) in a notebook is annoying; in an automated backend it can cause a multi-thousand-dollar bill or a self-inflicted outage within minutes.

#### Where It Turns Catastrophic
- **Event-Driven Autoscaling (Pub/Sub + Cloud Run)**: A burst of 1,000 queued events spawns 1,000 concurrent agent containers. A stuck loop on a frontier model with `HIGH` thinking multiplies ~$0.50/5-min by 1,000x + Pro pricing → **$2,000+ every 5 minutes** ($24,000+/hr).
- **Quadratic Context Growth (`state.append`)**: Because every agent turn re-sends the entire `state` history, cumulative input tokens grow quadratically ($O(N^2)$) until hitting the 1M-token context ceiling (crossing into higher >200k long-context pricing tiers along the way).
- **Agent-to-Agent Webhook Ping-Pong**: Agent A writes to Slack/Jira/DB → webhook triggers Agent B → triggers Agent A. Per-agent step caps (`max_steps=5`) **do not** stop cross-service event loops!
- **Expensive or Mutating Tools Inside the Loop**: Often worse than LLM token spend—e.g., triggering unpartitioned BigQuery scans ($6.25/TB per tool call), paid 3rd-party APIs, duplicate customer emails/refunds, or exhausting Postgres connection pools.
- **Shared Quota Starvation (Self-DDoS)**: Stuck background workers consume 100% of a GCP project's Vertex AI Tokens-Per-Minute (TPM) quota, causing `429 RESOURCE_EXHAUSTED` errors for live customer traffic.

#### Mandatory Production Circuit Breakers
1. **Hard Step Cap (`for step in range(MAX_STEPS):`)**: Never write `while True:`. Cap every ReAct loop (typically 5–15 steps) and fail closed/escalate if exceeded.
2. **Per-Run Token & Wall-Clock Budget**: Track cumulative `usage_metadata.total_token_count` inside the loop and enforce strict request timeouts (e.g., Cloud Run timeout + SDK HTTP timeout).
3. **Tool Idempotency & Blast-Radius Limits**: Mutating tools must require idempotency keys (or human-in-the-loop approval for high-stakes actions), and data tools (like BigQuery) must set `maximum_bytes_billed`.
4. **Loop Prevention on Event Buses**: Tag agent-authored events/comments (`actor: bot` / correlation IDs + hop count TTL) and drop self-triggered webhooks at ingress.
5. **Quota Isolation & GCP Billing Alerts**: Separate batch/background agents into their own GCP project (or separate Vertex AI quota pool) from latency-sensitive user traffic, with automated GCP Budget Alerts.
