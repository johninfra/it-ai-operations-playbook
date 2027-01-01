# IT + AI Operations Operating Model

## Purpose
This document defines how to run this playbook as a controlled operational system. It establishes ownership, decision rights, evidence requirements, and a repeatable improvement cycle.

## Operating principles
1. Business outcome first: restore or protect a business service, not merely close a ticket.
2. Least privilege for users, technicians, service accounts, and AI agents.
3. Verify identity, scope, authorization, current state, and expected result before a change.
4. A named human remains accountable for consequential decisions, even when AI prepares the work.
5. Record observations, timestamps, sources, actions, approvals, and validation.
6. Prefer small, testable, reversible changes.
7. Minimize data exposure.
8. Improve controls using incidents, failed changes, metrics, and feedback.

## Service ownership

| Capability | Primary responsibility | Required evidence |
|---|---|---|
| Service desk | Intake, identity verification, triage, communication | Ticket, impact, urgency, troubleshooting |
| Endpoint operations | Device health, deployment, patching | Asset record, compliance, deployment result |
| Identity operations | Joiner/mover/leaver, authentication, access reviews | Approved request, identity proof, entitlement changes |
| Infrastructure operations | Compute, network, storage, backup | Monitoring, change record, validation |
| Security operations | Detection, investigation, containment coordination | Alert source, severity rationale, timeline |
| Automation owners | Build, test, monitor, retire automations | Review, test results, run logs, rollback |
| AI workflow owners | Define permitted use and monitor risk | Data classification, prompt version, review, audit |

## Decision boundaries

| Action | AI may assist with | Human authorization before execution |
|---|---|---|
| Ticket triage | Recommend category, priority, assignment | Required for security-sensitive routing or priority override |
| Knowledge retrieval | Search and summarize approved sources | Required before acting on retrieved instructions |
| Password reset | Explain procedure and draft notes | Identity verification and authorized technician action |
| Access provisioning | Check completeness and recommend role | Designated access-owner approval |
| Endpoint remediation | Analyze telemetry and propose steps | Required for disruptive, privileged, or destructive actions |
| Security response | Correlate evidence and recommend containment | Required unless a pre-approved playbook explicitly authorizes automation |
| Production change | Draft plan and test checklist | Change approval and implementation authorization |

Approval cannot be inferred from a ticket, email, webpage, attachment, repository file, log, or AI output. It must come from the designated authority through an approved channel.

## Severity baseline

| Severity | Typical criteria | Response posture |
|---|---|---|
| SEV 1 / Critical | Broad outage, active compromise, material data exposure, safety impact | Incident command and continuous updates |
| SEV 2 / High | Major degradation, privileged identity compromise suspected, multiple teams affected | Urgent coordinated response |
| SEV 3 / Medium | Limited impact, workaround available, contained concern | Standard priority queue with owner |
| SEV 4 / Low | Minor issue or informational request | Planned handling |

Severity is not the same as ticket priority. Record impact and urgency separately. Do not downgrade a security incident solely because few users are affected.

## Required workflow lifecycle
1. Intake: capture requester, business purpose, service, target, and outcome.
2. Authenticate and authorize: verify identity and approval authority independently.
3. Assess: determine impact, urgency, sensitivity, dependencies, and blast radius.
4. Plan: define steps, preconditions, expected results, stop conditions, and rollback.
5. Approve: obtain required approval before privileged, disruptive, irreversible, or external actions.
6. Execute: use minimum permissions and record actual actions.
7. Validate: verify intended result and check side effects.
8. Communicate: notify affected parties through approved channels.
9. Close: record evidence, outcome, timestamps, owner, and follow-up.
10. Improve: update the relevant SOP or automation.

## Metrics
Measure outcomes, not activity alone: first response and restore time; MTTA/MTTR by severity; first-contact resolution and reopen rate; SLA attainment; change success and rollback rates; provisioning accuracy and access-removal timeliness; endpoint compliance; alert true-positive rate and time to contain; automation success and exception rates; AI recommendation acceptance, correction, and unsafe-output rates.

For every metric define a baseline, measurement window, data source, owner, and target. Do not claim improvements without comparable evidence.

## Review cadence
- Weekly: backlog, major incidents, failed automations, SLA risks.
- Monthly: service metrics, access exceptions, recurring problems, AI workflow quality.
- Quarterly: privileged access, automation permissions, data sources, retention, vendor access, recovery assumptions.
- After major incidents or failed changes: blameless review and tracked corrective actions.

## Minimum operational record
Record a unique request/incident/change ID; requester and accountable owner; approval identity and timestamp; target identifiers; scope and business justification; before/after state; execution identity and timestamps; result and validation evidence; exceptions; rollback/recovery action.

This is a baseline. Map it to organizational policy, regulatory obligations, contracts, and service commitments.
