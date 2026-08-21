# 🔐 AI Compliance & Audit Monitoring — n8n Workflow

Part of a **10-workflow Security Automation Blueprint** built in n8n.
This is **Workflow #7**: an AI-powered system that continuously scans for missing or expired compliance documents so audit gaps get caught weeks before an audit — not the night before.

---

## 📌 Business Problem

Missing or expired compliance documents typically surface at the worst possible time — during last-minute audit prep — turning a routine audit into a fire drill.

**Goal:** Keep audit-readiness at 95%+ at all times, and close document gaps in under 5 days.

**Closure states:** `Gap-Identified` → `Owner-Notified` → `Resolved / Escalated`

---

## ⚙️ How It Works (Workflow Execution Sequence)

| Step | Node | App / Service | Action |
|------|------|----------------|--------|
| 1 | Schedule Trigger (daily) | n8n | Runs the daily compliance checklist scan |
| 2 | Webhook Trigger | n8n | Receives new regulation feed updates |
| 3 | Manual Trigger | n8n | Runs on-demand audit preparation |
| 4 | HTTP Request | Google Workspace / Drive, SharePoint | Pulls documents & evidence |
| 5 | Code node | n8n | Maps controls to evidence |
| 6 | AI Agent | OpenAI / Claude API | Analyzes compliance gaps |
| 7 | IF | n8n | Routes the gap by severity |
| 8 | HTTP Request / Gmail | Gmail | Sends a personalized reminder to the document owner |
| 9 | Postgres / Airtable | Database | Persists the gap record |
| 10 | PDF Generator | n8n | Creates the audit-readiness report |
| 11 | Slack | Slack | Sends a digest to the compliance team |

---

## 🧩 Input & Validation

- **Input fields:** `control_id`, `framework`, `document_reference`
- **Validation:** Checks that `control_id` exists in the checklist; rejects/flags it otherwise

---

## 🤖 AI / Decision Logic

- **Input:** Checklist + document metadata
- **Output:** Missing/expired flag + a personalized reminder draft

---

## 🚦 Risk-Based Approval Matrix

| Severity | Action |
|----------|--------|
| **Low** (minor document gap) | Auto-reminder, no escalation needed |
| **Medium** | Notify both owner and manager if no response within 7 days |
| **High / Critical** (regulatory-mandatory control missing) | Immediate escalation with compliance-lead approval |

---

## ✅ Actions

- Checklist scan, gap detection, owner mapping
- Personalized reminders, escalation chain, monthly executive summary

---

## 📤 Output Schema

```
gap_id
control_id
framework
owner
status
reminder_count
resolved_at
```

---

## 🔎 Audit & Correlation ID

- Idempotency derived from `run-date + trigger-source hash`
- `correlation_id` attached to every gap record for full traceability

---

## 🛡️ Security Controls

- Drive/SharePoint access uses a **read-only** service account
- Reminder emails never embed sensitive document content — links only

---

## 🔁 Reliability & Error-Handling

- If the Drive pull fails → backoff retry (3x), distinguishing access-errors from missing documents
- If a reminder email fails → falls back to a Slack DM
- If the AI Agent is down → that day's run is marked `incomplete` and the compliance team is notified

---

## 📈 Monitoring / KPI / SLA

- Audit-readiness score trend
- Gap closure time
- Reminder response rate

---

## 🧪 Test & Failure Scenarios

- Access-denied folder test
- AI unavailable fallback test
- Duplicate checklist-run test

---

## ♻️ Rollback, Recovery & Data Retention

- A wrong gap flag can be manually dismissed, with reasoning logged
- **Retention:** Checklist history kept for 7 years (compliance mandate)

---

## 📋 Runbook / SOP

- If the AI Agent is down → enable a rule-based static checklist scan (fallback mode)
- **Escalation path:** Document Owner → Manager → Compliance Lead

---

## 🎯 Expected Output

A daily checklist run, gap-based personalized reminders, and a monthly executive-ready audit report.

---

## 🧱 Tech Stack

- **Orchestration:** n8n
- **AI:** OpenAI / Claude API
- **Storage:** Google Drive, SharePoint, Postgres / Airtable
- **Notifications:** Gmail, Slack
- **Reporting:** PDF Generator

---

## 📂 Part of the Security Automation Blueprint

This workflow is #7 of 10 in a larger enterprise-grade Security Automation Blueprint, which also covers:

1. AI-Powered Threat Intelligence Aggregator
2. Employee Security Incident Reporting System
3. Automated Compliance & Audit Log Aggregator
4. SOC Alert Enrichment
5. Predictive SSL/Domain Expiry & Auto-Renewal Orchestrator
6. Lost Asset & Device Tracking
7. **AI Compliance & Audit Monitoring** ← this workflow
8. Zero-Touch Employee Offboarding Security System
9. *(and more)*

---

## 📜 License

Add your license here (e.g., MIT, or a commercial license if this is a Gumroad product).

---

## 🙋 Contact

Built by **Zarin Tasnim Shaily** — AI Automation Specialist.
Feel free to reach out for questions, collaboration, or customization requests.
