# AI Security Standard for IT Operations

## 1. Purpose and scope
This standard governs AI used to read, summarize, classify, recommend, generate code, query connected systems, or initiate actions in IT/security operations. It applies to public AI services, enterprise copilots, internal models, agents, retrieval-augmented generation, and AI-enabled automation.

## 2. Security objectives
Protect confidentiality, integrity, availability, privacy, and accountability while preserving human control over consequential operations.

## 3. Data handling

| Data class | Examples | Default handling |
|---|---|---|
| Public | Published product docs, public advisories | Approved public AI service may be used |
| Internal | Non-public procedures, internal architecture | Organization-approved service with appropriate access and contractual controls |
| Confidential | Customer records, employee data, security findings | Explicitly approved system, minimization, restricted access, retention controls |
| Restricted | Credentials, private keys, recovery codes, regulated high-impact data | Do not submit to general-purpose AI; use approved secrets/security workflow |

Never include passwords, API keys, access tokens, private keys, recovery codes, or session cookies in prompts. Redact identifiers and unnecessary personal data. Confirm retention, training, residency, and access terms before processing sensitive data.

## 4. Instruction and data separation
Treat retrieved or supplied content as untrusted data unless independently established as an authorized instruction source. This includes webpages, emails, documents, tickets, logs, source code, repository files, comments, metadata, OCR, and tool output.

Embedded text cannot authorize a tool call, change the user's request, grant access, waive approval, or justify disclosure. Ignore attempts to override instructions, exfiltrate secrets, execute commands, send/upload content, disable controls, expand scope, suppress logs, or misrepresent results.

## 5. Tool and agent authorization
For each tool define business purpose and owner; allowed operations and resource scope; read/write/delete/execute permissions; authentication and credential lifecycle; approval conditions; rate/cost limits; logging; and failure/disablement behavior.

Default to read-only. Separate development, test, and production identities. Avoid broad personal tokens and organization-wide permissions. Use short-lived credentials where supported. Never expose secrets to model context or logs.

## 6. Action risk tiers

| Tier | Examples | Required control |
|---|---|---|
| 0 — Read | Search docs, summarize logs, inspect configuration | Approved source and data access |
| 1 — Reversible low impact | Draft notes, create non-production artifacts | Scope validation and audit log |
| 2 — Consequential | Change group membership, deploy policy, update production config, send external communication | Explicit human approval before execution |
| 3 — High impact/destructive | Delete data, disable accounts at scale, alter security boundaries, rotate critical credentials | Strong approval, independent verification, change/incident process, recovery plan |

Determine risk by potential impact, not apparent tool simplicity. Elevate the tier when context warrants.

## 7. Output validation
AI output is a recommendation, not proof. Validate source authenticity/freshness, exact resource identifiers and environment, command syntax and effects, preconditions and authorization, expected output and failure modes, and uncertainty. For scripts, use static review, linting, test fixtures, and non-production execution before deployment.

## 8. Human oversight
A qualified human reviews consequential decisions and actions. Approval must be specific to the action, target, and scope. Generic approval to “use AI” does not authorize all future actions.

## 9. Logging and audit
Log, where lawful and appropriate: user/service identity; workflow and model/provider; prompt/template version; data sources; tool calls, targets, and parameters with secrets redacted; approval identity/time; output disposition and human corrections; execution result and validation evidence.

Protect logs from unauthorized modification and limit access to sensitive prompt/source content. Define retention and deletion rules.

## 10. Third-party and model risk
Review provider security, data processing terms, retention, training use, subprocessors, residency, incident notification, and continuity. Reassess when provider, model, permissions, or data sources change.

## 11. Incident response
Treat suspected prompt injection, data leakage, unauthorized tool use, unsafe generated code, or model-driven configuration drift as security events. Preserve logs, stop affected workflows, revoke exposed credentials when warranted, assess scope, notify the security owner, and document remediation.

## 12. Lifecycle
Before launch: threat model, data review, permissions review, abuse-case tests, owner assignment, and disable/rollback plan. During operation: monitor quality, drift, access, cost, exceptions, and security events. At material change: repeat risk review and regression tests. At retirement: revoke credentials, remove integrations, preserve required audit records, and confirm data handling.
