# Product Requirements Document — Incident Investigator

---

## 1. Problem Statement

On-call engineers spend **45+ minutes manually diagnosing production incidents** before they can act on them. That time is lost to:

- Correlating signals across disconnected tools — CloudWatch, Datadog, PagerDuty, Slack — with no unified view
- Context-switching at 3am with partial information and high cognitive load
- Writing postmortems from scratch after the incident, often days later when details are already fuzzy
- Repeating the same investigative steps across incidents that share root cause patterns

The result: slower mean time to detect (MTTD), slower mean time to resolve (MTTR), and postmortems that are either late, shallow, or never written at all. At scale, this compounds — a SEV-1 at $42K/min revenue impact is not a documentation problem, it's a triage speed problem.

**This tool replaces the first 45 minutes of manual investigation with a 10-second AI-generated report**, giving engineers a structured starting point rather than a blank terminal.

---

## 2. Target Personas

### Primary: On-Call SRE
**Who:** Individual contributor, paged at any hour, responsible for detecting and resolving incidents  
**Pain:** Manually correlates logs, metrics, and runbooks under time pressure; burns cognitive energy before doing any real work  
**What they need:** Instant classification, ranked root cause hypotheses, and a concrete first action — so they can validate or rule out the most likely cause in under 5 minutes

### Secondary: DevOps Lead
**Who:** Senior engineer or tech lead who owns the reliability posture of one or more services  
**Pain:** Postmortems are inconsistent or delayed; no feedback loop from incidents to prevention  
**What they need:** Structured postmortem drafts automatically generated from incident data, plus P1/P2/P3 action items with owner assignments they can take directly into a sprint

### Tertiary: Engineering Manager
**Who:** Manages a team of engineers, accountable to leadership for uptime and incident response quality  
**Pain:** No visibility into incident patterns across services; hard to prioritize reliability investments  
**What they need:** Aggregated incident summaries and trend data to make the case for reliability work and report up

---

## 3. Success Metrics

| Metric | Baseline (today) | Target (6 months) | How measured |
|--------|-----------------|-------------------|--------------|
| Mean Time to Detect (MTTD) | ~45 min manual triage | < 5 min with AI assist | Time from alert fire to root cause hypothesis confirmed |
| Mean Time to Resolve (MTTR) | Varies by team | 30% reduction | PagerDuty incident duration, before/after cohort comparison |
| Postmortem completion rate | ~40% of SEV-1/SEV-2 incidents get a postmortem | > 90% | Count of incidents with a filed postmortem doc |
| Postmortem time-to-draft | 2–4 hours manual | < 5 minutes | Time from incident close to first draft in doc system |
| Engineer-reported confidence at T+5min | Unknown baseline | > 70% report high confidence in root cause direction | In-app thumbs up/down on root cause section |
| False lead rate | Unknown baseline | < 20% of P1 root causes rated incorrect by engineer | Post-resolution feedback rating |

**North star metric:** Reduction in engineer-hours spent per incident, measured as (MTTD + MTTR + postmortem time) before vs. after adoption.

---

## 4. Feature Prioritization

### P0 — Must ship for v1 (core value delivery)

| Feature | Rationale |
|---------|-----------|
| AI-generated root cause hypotheses with confidence scores | This is the core value proposition. Without it, the tool is just a log viewer. |
| Structured postmortem draft (Impact, Timeline, Root Cause, Action Items) | Highest-leverage output — engineers spend more cumulative time on postmortems than on triage itself |
| Incident classification (one-sentence incident type) | Gives on-call a mental model in seconds; reduces time to pick the right runbook |
| P1/P2/P3 prevention actions with owner assignment | Converts the investigation into an actionable artifact that survives beyond the incident |
| Pre-loaded scenario browser | Needed for demo/prototype validation before live data integration is built |

### P1 — Ship in next iteration (meaningfully improves utility)

| Feature | Rationale |
|---------|-----------|
| Custom incident input (paste your own logs + metrics) | Removes the "toy scenario" limitation; makes the tool usable on real incidents |
| Thumbs up/down feedback on root cause section | Starts building a signal corpus for prompt improvement and model fine-tuning |
| Copy-to-clipboard for postmortem draft | Friction reduction — engineers won't use the output if they have to manually reformat it |
| Shareable investigation URL | Enables async collaboration; on-call can share context with teammates without re-explaining |

### P2 — Future iteration (expands reach and stickiness)

| Feature | Rationale |
|---------|-----------|
| CloudWatch Logs Insights integration | Replaces fake log data with real data; required for production use cases |
| PagerDuty webhook trigger | Auto-starts an investigation the moment an alert fires, before the engineer even opens their laptop |
| Saved investigation history per service | Enables pattern detection across incidents; feeds the reliability roadmap |
| Slack bot integration | Meets engineers where they already work; reduces tool switching during active incidents |
| Multi-service / multi-account view | Required for platform teams managing 10+ services across multiple AWS accounts |

---

## 5. How This Scales to a Real AWS Product

The prototype demonstrates the core AI investigation loop. Scaling it to a production-grade AWS observability product requires the following:

### CloudWatch Integration
Replace static log scenarios with live data pulled from CloudWatch Logs Insights and CloudWatch Metrics. The investigation agent queries the last N minutes of logs from the affected service at alert time, runs anomaly correlation across log groups, and feeds the result into the same Claude prompt. This requires an IAM role with `logs:StartQuery`, `logs:GetQueryResults`, and `cloudwatch:GetMetricData` permissions scoped to the target account.

### PagerDuty / Alerting Webhook
Register a webhook on PagerDuty (or OpsGenie, AWS CloudWatch Alarms) that fires `POST /api/investigate` the moment a SEV-1/SEV-2 incident is created. The investigation runs in the background and the report is ready by the time the on-call engineer opens the incident. This eliminates the manual trigger step entirely.

### Multi-Account Observability
Enterprise AWS customers run workloads across dozens of accounts. The investigation agent needs to assume cross-account IAM roles via AWS Organizations to pull logs and metrics from any account in the estate. A central "observability account" pattern — where all CloudWatch data is streamed to a single account via metric streams and log subscriptions — simplifies this considerably.

### Model Feedback Loop
Every time an engineer rates a root cause hypothesis (correct / incorrect / partially correct), that signal is stored. Over time, this corpus is used to:
1. Fine-tune the system prompt with higher-quality examples
2. Build a retrieval layer (RAG) that surfaces similar past incidents as additional context
3. Train a classifier that routes different incident types to different specialist prompts (database incidents vs. network incidents vs. deployment regressions have different diagnostic patterns)

### Compliance and Data Residency
Log data contains PII and infrastructure topology details. A production system needs: log data to stay in the customer's AWS account (never sent to a third-party API without sanitization), an option to use Amazon Bedrock instead of the Anthropic API to satisfy data residency requirements, and audit logging of every AI-generated investigation output.

### Pricing Model
Usage maps cleanly to a consumption model: charge per investigation run, with a flat platform fee for always-on PagerDuty integration. Enterprise contracts can negotiate reserved capacity. Free tier: 10 investigations/month to drive adoption.

---

## 6. Open Questions

These are the questions a PM would need to answer before committing to a production roadmap:

**On the core experience:**
- What is the minimum viable accuracy threshold for root cause suggestions before engineers trust the tool enough to act on it without double-checking? Do we need 70% accuracy? 90%?
- Should the tool recommend specific remediation commands (e.g., `aws lambda update-function-configuration --timeout 60`) or stay at the advisory level? What's the liability exposure if a recommended action makes an incident worse?
- How do we handle novel incident types the model has never seen? Does a low-confidence output do more harm than no output?

**On data and privacy:**
- What log fields need to be redacted before being sent to the Anthropic API? (IP addresses, user IDs, payment tokens, etc.) Who owns that sanitization layer — the product or the customer?
- Can customers opt into sharing anonymized incident data to improve the model? What's the consent mechanism?

**On distribution:**
- Is this a standalone product or a feature inside an existing observability platform (Datadog, Grafana, AWS Console)? The integration strategy changes the entire go-to-market.
- Who is the economic buyer — the SRE team, the VP of Engineering, or the platform/infrastructure team? This determines pricing, procurement path, and which success metrics matter most in a sales conversation.

**On the model:**
- How do we version and roll back the AI model without breaking investigations that reference prior output? If Claude's behavior changes in a new model version, historical postmortems may become inconsistent with new outputs.
- Should the system use a single generalist model or a pipeline of specialized agents (one for log analysis, one for root cause ranking, one for postmortem writing)?
