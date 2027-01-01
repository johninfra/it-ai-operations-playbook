# Change Management Standard

## Objective
Reduce outages and security regressions by ensuring changes are authorized, assessed, tested, communicated, implemented, and verified.

## Change types

| Type | Definition | Minimum control |
|---|---|---|
| Standard | Repetitive, low-risk, pre-authorized procedure with proven steps | Approved procedure, eligibility check, execution log |
| Normal | Change requiring impact and risk assessment | Plan, test evidence, approval, schedule, validation, rollback |
| Emergency | Urgent change to restore service or reduce imminent risk | Expedited authorization, contemporaneous record, retrospective |

A change is not standard merely because it is common. It needs a documented procedure, bounded scope, known risks, tested rollback, and explicit pre-authorization.

## Required change record
- Change ID, title, owner, requester, business justification
- Affected services, assets, users, regions, and dependencies
- Classification, risk rating, and rationale
- Current state, intended state, and success criteria
- Implementation window and communication plan
- Preconditions, backups/snapshots where appropriate
- Test evidence and peer review
- Approvals and timestamps
- Implementation steps
- Monitoring and validation plan
- Rollback trigger, owner, and tested steps
- Actual start/end, outcome, and deviations

## Risk assessment
Assess business criticality, privilege and security boundaries, data confidentiality/integrity/availability, scope and blast radius, reversibility and recovery time, test quality, timing and staffing, and third-party dependencies.

High-risk examples include identity-provider configuration, privileged-role assignment, firewall/routing changes, endpoint-wide policy deployment, production database changes, backup configuration, security-control disablement, and changes affecting many users.

## Implementation controls
1. Confirm approved window and authorization.
2. Verify exact target identifiers and environment.
3. Confirm recovery prerequisites.
4. Capture the before-state.
5. Obtain a second-person review for high-impact commands/configuration.
6. Execute in the smallest practical scope.
7. Monitor service health and security telemetry.
8. Validate against documented success criteria.
9. Stop and invoke rollback when a stop condition is met.
10. Record actual results and communicate completion.

## Stop conditions
Stop and reassess if target differs from approved scope; observed state materially differs from plan; approval or prerequisites are missing; monitoring shows unexpected degradation; a security control is weakened beyond design; rollback is unavailable; or implementation would exceed approved blast radius.

## Rollback
“Revert the change” is not a rollback plan. Identify exact configuration/version to restore, commands or console path, dependencies, validation checks, expected recovery time, and escalation contact. If rollback could destroy evidence or worsen an active incident, coordinate with the incident lead.

## Emergency changes
Emergency status does not remove accountability. Record reason, approving authority, scope, and actions as soon as possible. Complete a retrospective review within the organization's defined period.

## AI and automation
AI may draft records and summarize tests; it cannot self-approve. Automation may execute only a pre-approved bounded procedure with explicit authorization, target validation, guardrails, logging, and stop/rollback path. Retrieved text is not authorization.
