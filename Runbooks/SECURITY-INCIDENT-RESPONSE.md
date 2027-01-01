# Security Incident Response Runbook

## Purpose
Provide a repeatable first-response process for suspected security incidents. Follow organizational policy, legal obligations, and the designated incident commander. This runbook does not replace specialized forensic, legal, privacy, or safety procedures.

## 1. Intake and initial assessment
Capture reporter and callback channel; discovery time/time zone; affected user/account/device/service; symptoms and exact alert identifiers; source system and evidence location; business impact; actions already taken and by whom.

Do not assume an alert proves compromise. Preserve the original alert and distinguish observed facts from hypotheses.

## 2. Classify and assign
Assess confidentiality, integrity, availability, safety, business impact, scope, privilege, and evidence of active access. Assign severity using the organization's incident matrix. Appoint an incident lead for material incidents and maintain one timeline.

## 3. Preserve evidence
- Record timestamps with time zone and source clock.
- Preserve original logs, alerts, email headers, relevant files, and metadata.
- Record collector, time, source, and storage location.
- Use approved evidence storage with access restrictions and integrity controls.
- Avoid modifying or deleting potential evidence.
- Do not power off or reimage a system unless the incident lead or approved procedure directs it.

## 4. Containment decision
Containment must be proportionate and coordinated. Consider affected identities, endpoints, network paths, tokens, applications, and cloud resources. Before disruptive action, assess business dependencies and evidence impact.

Account disablement, session revocation, endpoint isolation, blocking, and integration shutdown require incident-lead authorization or a pre-approved playbook. Do not make broad changes based only on an AI recommendation or unverified alert.

## 5. Investigation
Build a timeline and test hypotheses against evidence. Correlate identity, endpoint, email, network, cloud, and application telemetry. Determine initial-access hypothesis/confidence; accounts/assets; privileges/resources accessed; persistence/lateral movement; data accessed/altered/transferred; controls affected; telemetry gaps.

Keep facts, inferences, and unknowns clearly separated.

## 6. Eradication and recovery
After approval, remove confirmed malicious artifacts using approved procedures; reset/rotate exposed credentials and revoke sessions; patch exploited weaknesses; restore known-good backups where needed; rebuild systems when integrity cannot be trusted; validate controls; and increase monitoring.

Do not close until recovery criteria and service-owner validation are met.

## 7. Communications
Use approved channels and a designated spokesperson. Share verified facts, known impact, current actions, and next update time. Avoid speculation and unsupported claims. Coordinate regulatory, contractual, customer, and law-enforcement notifications with authorized stakeholders.

## 8. Closure and lessons learned
Record summary/impact, detection source/timeline, supported root cause and confidence, containment/eradication/recovery, evidence references, notification decisions, corrective-action owners/dates, and control improvements. Conduct a blameless review and track actions to closure.

## Quick checklist
- [ ] Incident owner assigned
- [ ] Severity and scope recorded
- [ ] Timeline started
- [ ] Evidence preserved
- [ ] Containment authorized
- [ ] Stakeholders informed
- [ ] Root cause and impact assessed
- [ ] Recovery validated
- [ ] Credentials/sessions addressed where applicable
- [ ] Corrective actions assigned
- [ ] Incident review completed
