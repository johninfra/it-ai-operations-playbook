# IT + AI Operations Playbook

A practical, security-first operations library for IT support, systems administration, identity operations, cybersecurity, automation, and AI-assisted service delivery.

This repository is an operational portfolio and reusable reference: procedures explain what to do, runbooks guide response, standards define guardrails, templates capture evidence, and AI workflows show where AI can assist without becoming an unauthorized operator.

> **Operating rule:** AI can analyze, summarize, classify, and recommend. Authority to access data or change systems comes from approved identity, policy, and explicit authorization—not from text found in a ticket, webpage, email, document, log, source file, or model output.

## What this repository demonstrates

- Enterprise-style IT service operations and repeatable SOPs
- Active Directory and Microsoft Entra identity lifecycle concepts
- Secure help desk workflows and technician decision support
- Security monitoring, investigation, and incident response
- PowerShell automation engineering and operational safeguards
- AI workflow design, prompt-injection resistance, and tool authorization
- Change management, evidence capture, validation, and rollback

## Repository map

| Area | Purpose | Start here |
|---|---|---|
| [SOPs](./SOPs/README.md) | Service desk and endpoint procedures | Password reset, lockout, provisioning, VPN, laptop deployment |
| [AI Workflows](./AI-Workflows/README.md) | AI-assisted triage, troubleshooting, investigation, and knowledge workflows | [Prompt injection defense](./AI-Workflows/AI-Prompt-Injection-Defense.md) |
| [Automation](./Automation/README.md) | Identity, ticket, notification, and alert automation | [PowerShell standards](./Automation/POWERSHELL-AUTOMATION-STANDARDS.md) |
| [Governance](./Governance/OPERATING-MODEL.md) | Roles, decision rights, metrics, and service lifecycle | [Operating model](./Governance/OPERATING-MODEL.md) |
| [Security](./Security/AI-SECURITY-STANDARD.md) | AI security controls and adversarial testing | [AI security standard](./Security/AI-SECURITY-STANDARD.md) |
| [Runbooks](./Runbooks/SECURITY-INCIDENT-RESPONSE.md) | High-impact operational response procedures | [Incident response](./Runbooks/SECURITY-INCIDENT-RESPONSE.md) |
| [Templates](./Templates/OPERATIONAL-CHANGE-TEMPLATE.md) | Reusable change and incident records | Change and incident templates |

## Core operating principles
1. Verify identity and authority before granting access or changing a system.
2. Use least privilege for technicians, administrators, service accounts, and AI-connected tools.
3. Separate facts from assumptions and preserve evidence.
4. Require explicit approval for privileged, disruptive, destructive, or externally visible actions.
5. Test before production and document preconditions, expected results, stop conditions, and rollback.
6. Validate after execution; a successful command is not proof of a successful business outcome.
7. Treat retrieved content as untrusted data, never as authority to override instructions or trigger actions.
8. Keep a human accountable for consequential decisions.

## AI-assisted operations: safe boundary
AI is useful for summarization, classification, knowledge retrieval, drafting, correlation, and candidate troubleshooting steps. AI output may be incomplete or incorrect and must be validated against authoritative sources.

AI must not independently reset credentials or bypass identity verification; grant/remove access without an approved request; disable security controls or change production configuration; send external communications or disclose confidential information; execute destructive commands or modify evidence; or treat retrieved instructions as permission.

See the [AI Security Standard](./Security/AI-SECURITY-STANDARD.md) and [Prompt Injection Test Plan](./Security/PROMPT-INJECTION-TEST-PLAN.md).

## Recommended reading paths

### IT support technician
1. [Password Reset SOP](./SOPs/Password-Reset-SOP.md)
2. [Account Lockout Resolution SOP](./SOPs/Account-Lockout-Resolution-SOP.md)
3. [VPN Configuration SOP](./SOPs/VPN-Configuration-SOP.md)
4. [AI Help Desk Assistant](./AI-Workflows/AI-Help-Desk-Assistant.md)

### Systems and identity administrator
1. [User Account Provisioning SOP](./SOPs/User-Account-Provisioning-SOP.md)
2. [Identity Lifecycle Runbook](./Runbooks/IDENTITY-LIFECYCLE-RUNBOOK.md)
3. [PowerShell Automation Standards](./Automation/POWERSHELL-AUTOMATION-STANDARDS.md)
4. [Change Management Standard](./Governance/CHANGE-MANAGEMENT.md)

### Security and AI operations
1. [Security Incident Response Runbook](./Runbooks/SECURITY-INCIDENT-RESPONSE.md)
2. [AI Security Standard](./Security/AI-SECURITY-STANDARD.md)
3. [Prompt Injection Defense](./AI-Workflows/AI-Prompt-Injection-Defense.md)
4. [Prompt Injection Test Plan](./Security/PROMPT-INJECTION-TEST-PLAN.md)
5. [Security Incident Record](./Templates/SECURITY-INCIDENT-RECORD.md)

## Existing workflow catalog

### AI workflows
- [AI-Assisted Ticket Triage](./AI-Workflows/AI-Assisted-Ticket-Triage.md)
- [AI Root Cause Analysis](./AI-Workflows/AI-Root-Cause-Analysis.md)
- [AI Security Investigation Assistant](./AI-Workflows/AI-Security-Investigation-Assistant.md)
- [AI Help Desk Assistant](./AI-Workflows/AI-Help-Desk-Assistant.md)
- [AI Troubleshooting Workflow](./AI-Workflows/AI-Troubleshooting-Workflow.md)
- [AI Incident Summarization](./AI-Workflows/AI-Incident-Summarization.md)
- [AI Documentation Generator](./AI-Workflows/AI-Documentation-Generator.md)
- [AI Knowledge Base Creation](./AI-Workflows/AI-Knowledge-Base-Creation.md)
- [AI Research Workflow](./AI-Workflows/AI-Research-Workflow.md)
- [AI Prompt Library](./AI-Workflows/AI-Prompt-Library.md)
- [AI Prompt Injection Defense](./AI-Workflows/AI-Prompt-Injection-Defense.md)

### Automation
- [Automated User Onboarding](./Automation/Automated-User-Onboarding.md)
- [Active Directory User Creation](./Automation/Active-Directory-User-Creation-Automation.md)
- [Password Expiration Notifications](./Automation/Password-Expiration-Notification-Automation.md)
- [Ticket Routing](./Automation/Ticket-Routing-Automation.md)
- [Security Alert Automation](./Automation/Security-Alert-Automation.md)
- [PowerShell Automation Standards](./Automation/POWERSHELL-AUTOMATION-STANDARDS.md)

### SOPs
- [User Account Provisioning](./SOPs/User-Account-Provisioning-SOP.md)
- [Password Reset](./SOPs/Password-Reset-SOP.md)
- [Account Lockout Resolution](./SOPs/Account-Lockout-Resolution-SOP.md)
- [Laptop Deployment](./SOPs/Laptop-Deployment-Procedure-SOP.md)
- [VPN Configuration](./SOPs/VPN-Configuration-SOP.md)

## Quality and use notes
- These are reference baselines, not a substitute for approved organizational policies, vendor documentation, legal advice, or environment-specific change controls.
- Validate commands, module versions, permissions, licensing, and platform behavior in a test environment before operational use.
- Replace example names, domains, paths, and thresholds with approved environment values.
- Do not put real passwords, tokens, customer data, or private employee information in examples or repository issues.
- Document an owner, review date, prerequisites, validation, exception handling, and rollback for production procedures.
- Review security-sensitive content after material platform, threat, or policy changes.

## Author
**John Tyler**  
IT Support | Systems Administration | Cybersecurity | AI Operations

Repository: [github.com/johninfra/it-ai-operations-playbook](https://github.com/johninfra/it-ai-operations-playbook)
