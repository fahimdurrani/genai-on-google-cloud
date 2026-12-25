# GenAI on Google Cloud — Learning Record & Production Notes

A living record of hands-on builds, core chapter takeaways, and production "zero room for error" guardrails.

---

## Chapter 1: Foundation Models, Prompting & Agent Anatomy

### What I Built (`chapter-1/colabs/ch1_practice.ipynb`)
1. Benchmarked `thinking_config` (`MINIMAL` → `HIGH`) for latency vs. thought-token cost.
2. Steered tone & policy with `system_instruction` + multi-turn few-shot `contents`.
3. Locked output into guaranteed JSON using a Pydantic `BaseModel` schema (`Literal`).
4. Wired a real multi-step Agent Loop (Model + Tools + State + `MAX_AGENT_STEPS` Orchestration).

### Core Concepts Proved
- Save `HIGH` thinking for hard problems; use `MINIMAL` for fast, high-volume tasks.
- Put few-shot examples in `contents` for one-off classifiers, and inside `system_instruction` for multi-turn chatbots.
- Use **RAG / Tools** for changing facts, **Schemas** for strict formatting, and **Fine-tuning** only for specialized style/skills.
- LLMs never run code directly—your Python loop runs the tools and feeds results back into `state`.
- Production agents always need hard step caps (`MAX_AGENT_STEPS`) and rate limits so loops can't run wild.

### Production Deep Dive: Runaway Agent Loops (`while True:` is Forbidden)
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
