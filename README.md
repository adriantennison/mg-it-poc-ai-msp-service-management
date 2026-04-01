# AI MSP Service Management Platform

**POC #19 — MG IT Solutions**  
**Target:** UK Managed Service Providers seeking specialist AI partner  
**Cost:** ~£60-150/month vs £200k+/year traditional NOC headcount  

## Market Context
- 58% of UK MSPs actively seeking specialist AI partners (Computer Weekly, 2026)
- ConnectWise + zofiQ acquisition: 20% more endpoints per technician, 50% fewer reactive hours
- MG IT differentiator: **business-layer AI** + **partner-led delivery** (not vendor lock-in)

## Lambda Functions (8 total, ARM64)
| Function | Memory | Purpose |
|----------|--------|---------|
| ticket-ingestor | 4GB | Normalise from ConnectWise/Autotask/HaloPSA |
| ai-triage-engine | 16GB | Claude 3.5 Sonnet: classify, prioritise, match resolved tickets |
| anomaly-detector | 8GB | Statistical baseline + AI anomaly classification |
| auto-remediation | 8GB | 20+ SSM Run Command playbooks |
| escalation-router | 4GB | SLA-aware: P1 → PagerDuty, P2 → Slack, P3 → queue |
| predictive-maintenance | 16GB | Device health scoring, RUL estimation, failure prediction |
| report-generator | 8GB | Monthly AI-generated client reports with health scores |
| nl-query | 8GB | NL queries: "Which client had most P1s last month?" |

## Auto-Remediation Playbooks (20+)
- Disk space cleanup, Windows/Linux service restart
- SSL certificate expiry warnings (30/14/7 day)
- Patch compliance drift, network connectivity restoration
- Account lockout self-service triggers

## PSA Integration
ConnectWise Manage, Autotask PSA, HaloPSA, generic webhook

## Deployment
```bash
sam build
sam deploy --guided --stack-name ai-msp-service-mgmt --region eu-west-2
```

---
*Built by MG IT Solutions — AI & Cloud Services, Northampton, UK*
