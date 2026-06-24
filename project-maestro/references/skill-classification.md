# Skill Classification Guide

## How to Classify Unrecognized Skills

When you encounter a skill not listed in the standard discipline buckets, read its
`description:` field and classify it by the **verb it performs** and the **artifact
it produces**:

| Description Contains...       | Likely Bucket                   |
|--------------------------------|---------------------------------|
| "test", "coverage", "QA"       | Quality & Testing               |
| "security", "vulnerability"    | Security                        |
| "deploy", "CI/CD", "pipeline"  | DevOps & Infrastructure         |
| "database", "migration", "ETL" | Data / Backend                  |
| "React", "CSS", "UI", "design" | Frontend                        |
| "API", "REST", "GraphQL"       | Backend                         |
| "ML", "model", "training"      | Data / AI / ML                  |
| "document", "report", "PDF"    | Documentation                   |
| "ESP32", "firmware", "MQTT"    | Domain-Specific (Embedded)      |
| "architecture", "design pattern"| Architecture & Design          |
| "cloud", "AWS", "GCP", "Azure" | DevOps & Infrastructure         |
| "prompt", "LLM", "RAG"         | Data / AI / ML                  |

If the skill spans multiple buckets (e.g., `senior-fullstack` covers Frontend + Backend),
list all applicable buckets separated by `/`.

---

## Relevance Scoring Edge Cases

### When the project is early-stage (prototype)
- Reduce weight of: documentation, advanced QA, performance optimization
- Increase weight of: architecture (get structure right early), security (never too early)
- Skip: anything that assumes a completed feature set

### When the project is pre-production / near-launch
- Increase weight of: QA, security audit, DevOps, performance, documentation
- Critical: Any skill that validates production-readiness

### When the project is already in production
- Increase weight of: observability, testing coverage, security hardening
- Be careful about: architecture refactors that could break live systems
- Suggest: phased rollout plans within the execution plan

### Domain-Specific Skills
Always check: is the project's domain served by a domain-specific skill?
- ESP32 / embedded project → `esp32-sensor-engineer` is 🔴 Critical
- ThingsBoard / IoT dashboards → `thingsboard-architect` is 🔴 Critical
- M365 tenant → `ms365-tenant-manager` is 🔴 Critical
- AWS infrastructure → `aws-solution-architect` is 🟡 High

Domain-specific skills should rank higher than generic skills when they match,
because they carry specialized knowledge that generic skills don't.

---

## Multi-Skill Phases

Sometimes two skills should run together in the same phase because they're
complementary and share context:

| Good Pairing                        | Why                                          |
|-------------------------------------|----------------------------------------------|
| `senior-security` + `senior-secops` | SecOps covers operational; Security covers code |
| `tdd-guide` + `senior-qa`           | TDD sets up unit tests; QA adds E2E strategy |
| `senior-architect` + `tech-stack-evaluator` | Architecture informed by stack analysis |
| `senior-frontend` + `frontend-design` | Component quality + visual design system |
| `code-reviewer` + `senior-qa`       | Code review finds issues; QA verifies fixes  |
| `senior-backend` + `senior-data-engineer` | API design + data pipeline together     |

When pairing skills, note which one leads (primary) and which follows (secondary).

---

## Skills to Never Skip for Certain Project Types

### Any web application
- Never skip: `senior-security` (auth, OWASP top 10, CSP headers)
- Never skip: `tdd-guide` or `senior-qa` (untested web apps are time bombs)

### Any IoT / embedded project
- Never skip: `esp32-sensor-engineer` (if ESP32-based)
- Never skip: `thingsboard-architect` (if ThingsBoard integration exists)
- Security is critical — embedded devices are notoriously under-secured

### Any ML / data system
- Never skip: `senior-data-engineer` (data quality is model quality)
- Never skip: `senior-ml-engineer` (deployment + monitoring gaps are common)

### Any B2B / SaaS product
- Never skip: `senior-security` (enterprise clients require compliance evidence)
- Never skip: documentation skills (procurement requires docs)

### Pre-production / launch
- Never skip: `senior-devops` (deployment pipeline must be solid)
- Never skip: `senior-qa` (QA sign-off is launch gate)
