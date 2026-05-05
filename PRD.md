# Product Requirements Document — Incident Investigator

## Overview

Incident Investigator is an AI-powered AWS incident analysis tool. A user selects a pre-loaded production incident scenario, clicks a button, and receives a structured investigation report: classification, plain-English summary, root cause analysis with confidence scores, prioritized remediation steps, and a postmortem draft ready to copy into a wiki.

It is a prototype inspired by real-world AWS DevOps Agent problems — the kind of incidents that surface at 3am and require fast, structured thinking under pressure.

**Live URL:** https://incident-investigator.vercel.app
**Repo:** https://github.com/Shivangi-png1/incident-investigator

---

## Problem

When a production incident fires, engineers must simultaneously triage, investigate root causes, coordinate response, and draft a postmortem — often while exhausted and under time pressure. The cognitive load is high and the output quality is inconsistent. There is no fast, structured way to go from raw logs and metrics to an actionable investigation report.

---

## Goals

- Reduce time-to-root-cause during incident triage
- Produce consistent, structured postmortem drafts without manual effort
- Demonstrate the viability of LLM-powered incident investigation as a product pattern

---

## Users

**Primary:** DevOps / SRE engineers responding to production incidents
**Secondary:** Engineering managers reviewing postmortems, teams running incident retros

---

## Scenarios (v1)

Three pre-loaded AWS incident scenarios ship with the prototype:

| # | Name | Severity | Service | Region |
|---|------|----------|---------|--------|
| 1 | Lambda Timeout Cascade | SEV-1 | checkout-service | us-east-1 |
| 2 | RDS Connection Exhausted | SEV-2 | user-profile-api | eu-west-1 |
| 3 | ECS Deployment Regression | SEV-2 | order-service | ap-southeast-1 |

Each scenario includes: incident title, severity badge, timestamp, service/region, three key metrics (p99 latency, error rate, affected users), and a scrollable log stream with timestamped, colour-coded log lines.

---

## Features

### Scenario Browser
- Tab-based navigation between the three scenarios
- Switching tabs clears previous investigation results
- Incident card renders: title, severity badge (SEV-1 red / SEV-2 yellow), timestamp, service, metric cards, log block

### AI Investigation
- Single "Run AI Investigation" button triggers the flow
- Button shows a spinner and "Agent investigating…" text during the API call
- Calls `POST /api/investigate` with the scenario's prompt
- Results fade in with a smooth animation on completion

### Investigation Output
- **Classification badge** — one-sentence incident type label
- **Summary** — 2–3 sentence plain-English explanation
- **Root cause analysis** — up to 3 causes with animated confidence bars (CSS width transition)
- **Prevention & remediation** — 4 actions with P1/P2/P3 priority badges and owning team
- **Postmortem draft** — full postmortem with ## Impact, ## Timeline, ## Root Cause, ## Action Items sections; copy-to-clipboard button

### Error Handling
- Anthropic API errors (including billing/credit errors) surface the actual `.error.message` string
- Missing content on a successful HTTP response shows a descriptive fallback message
- All errors display in a styled error box beneath the button

---

## Technical Architecture

### Stack
- **Frontend:** Single HTML file (`public/index.html`) — vanilla JS, no framework, no build step
- **Backend:** Vercel Serverless Function (`api/investigate.js`) — Node.js ESM, proxies to Anthropic API
- **Hosting:** Vercel (static `public/` + serverless `api/`)
- **AI model:** `claude-sonnet-4-20250514` via Anthropic Messages API

### Data Flow
```
Browser → POST /api/investigate { prompt }
       → Vercel Function → POST api.anthropic.com/v1/messages
       → Claude responds with JSON text
       → Function returns raw Anthropic response
       → Frontend parses content[0].text as JSON
       → Renders structured results
```

### Prompt Design
Each scenario sends a structured system prompt instructing Claude to respond **only** with a specific JSON schema (no markdown). The user message includes all incident metadata and explicitly repeats the required JSON shape. The frontend strips backtick fences as a fallback in case Claude wraps the JSON anyway.

### API Key
`ANTHROPIC_API_KEY` is read from environment variables server-side. It is never exposed to the client.

---

## Non-Goals (v1)

- Real-time log ingestion from AWS CloudWatch / Datadog
- User accounts, authentication, or saved investigations
- Custom scenario input (users cannot paste their own logs)
- Mobile-native app
- Multi-model support

---

## Future Directions

- **Live data integration** — connect to CloudWatch Logs Insights, Datadog, or PagerDuty to investigate real incidents rather than pre-loaded scenarios
- **Custom scenario input** — let users paste log blocks and metrics directly
- **Saved investigations** — persist results per incident ID with a shareable link
- **Slack / PagerDuty bot** — trigger investigation from an alert and post the report to a channel
- **Confidence calibration** — let users rate root cause accuracy to improve prompts over time
- **Multi-cloud support** — GCP, Azure equivalents of the existing AWS scenarios
