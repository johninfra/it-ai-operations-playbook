# Identity Lifecycle Runbook: Joiner, Mover, Leaver

## Purpose
Control identity creation, role changes, access reviews, and termination across Active Directory, Microsoft Entra ID, SaaS applications, and connected systems. Adapt steps to the organization's authoritative HR and identity sources.

## Control requirements
- HR or an authorized sponsor is the source of truth for employment status and effective dates.
- A manager or application/data owner approves business access.
- IT verifies request completeness and executes only approved changes.
- Privileged access requires separate justification, approval, and stronger controls.
- Shared accounts require formal exception, inventory, and controls.
- Prefer approved role/group patterns over ad hoc direct grants.
- Deliver credentials and recovery factors only through approved secure processes.
- Log and independently validate all changes.

## Joiner
1. Receive approved request with unique worker identifier, manager, department, role, location, worker type, start date, and required systems.
2. Verify sponsor and approval authority.
3. Check duplicate identities using authoritative identifiers, not display name alone.
4. Determine baseline access from approved role catalog.
5. Obtain application-owner approval for non-baseline access.
6. Create identity in designated source and synchronize per architecture.
7. Assign groups and licenses from approved mappings.
8. Configure authentication enrollment and required security controls.
9. Prepare equipment and validate access without putting credentials in tickets.
10. Record completion and exceptions.

Do not enable access before the approved start time without an authorized exception.

## Mover
1. Receive approved role, department, manager, location, or employment-type change.
2. Confirm effective date and authoritative source.
3. Compare current access with target role.
4. Identify access to remove as well as access to add.
5. Obtain new application-owner approvals.
6. Remove obsolete access by the effective time.
7. Add approved new access.
8. Review privileged roles, group nesting, licenses, mailbox/delegation, VPN, and SaaS entitlements.
9. Validate and document exceptions.

Avoid additive-only role changes. Explicitly evaluate stale access.

## Leaver
1. Verify termination/contract-end event and exact effective time from authoritative source.
2. Determine whether departure is security-sensitive; coordinate with HR and Security.
3. At approved time, disable sign-in and revoke sessions/tokens according to platform capability and policy.
4. Remove privileged roles, groups, VPN, remote access, and SaaS access.
5. Recover company devices, badges, keys, and assets.
6. Preserve mailbox, files, and records according to legal hold/retention; do not delete by default.
7. Transfer business-resource ownership through approved processes.
8. Remove licenses only after retention and dependencies are checked.
9. Verify deprovisioning across connected systems; assign exceptions with owners and deadlines.
10. Close with evidence.

For sensitive departures, coordinate sequencing and evidence preservation with Security. Do not alert the subject prematurely if that could compromise an investigation.

## Access request decision checklist
- Is requester authenticated?
- Is target identity unambiguous?
- Is business purpose documented?
- Is approver authorized for this resource?
- Is entitlement least-privilege and time-bounded where possible?
- Does it create segregation-of-duties or privileged-access risk?
- Is effective date clear?
- Is action reversible and auditable?

## Validation and exceptions
Verify grants and required removals. Check effective access rather than relying only on group display. Stop and escalate if approval is missing, source records conflict, identity matching is ambiguous, target is unclear, or action grants broad/privileged access. Never invent approval or choose the most permissive option.

## Evidence
Retain request ID, authoritative event reference, approver, effective date/time, identity and target identifiers, before/after access state, executor, timestamps, validation, and unresolved exceptions.
