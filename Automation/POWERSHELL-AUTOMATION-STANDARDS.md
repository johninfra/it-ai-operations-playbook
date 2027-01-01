# PowerShell Automation Engineering Standards

## Objective
Make administrative PowerShell automation predictable, secure, testable, supportable, and safe to operate.

## Engineering requirements
1. Use approved, supported modules and document minimum versions.
2. Prefer documented cmdlets/APIs over brittle UI automation.
3. Parameterize inputs; do not hard-code tenant IDs, domains, usernames, passwords, or production resource identifiers.
4. Validate all input and resolve targets by stable identifiers.
5. Use least-privilege identities and scoped permissions.
6. Never embed credentials, client secrets, certificates, or tokens in source.
7. Use supported secure authentication, preferably managed identity or certificate-based app authentication where appropriate.
8. Make destructive operations opt-in and require explicit target confirmation.
9. Support WhatIf and Confirm for state-changing functions where supported.
10. Use structured logs and meaningful exit codes.
11. Fail closed when authorization or target validation fails.
12. Make scripts idempotent where practical.
13. Test success, invalid input, permission failure, missing objects, and partial failure.
14. Document prerequisites, permissions, expected output, and rollback.

## Safe execution pattern
The following is a template. Replace placeholder validation with environment-specific checks and test outside production first.

~~~powershell
[CmdletBinding(SupportsShouldProcess = $true, ConfirmImpact = 'High')]
param(
    [Parameter(Mandatory)]
    [ValidateNotNullOrEmpty()]
    [string]$Identity,

    [Parameter(Mandatory)]
    [ValidateSet('Disable', 'Enable')]
    [string]$Operation
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

try {
    # Resolve by stable identifier and confirm exactly one match.
    $matches = @(Get-ADUser -Identity $Identity -ErrorAction Stop)
    if ($matches.Count -ne 1) {
        throw "Expected exactly one identity match; found $($matches.Count)."
    }

    $target = $matches[0]
    if ($PSCmdlet.ShouldProcess($target.DistinguishedName, "$Operation account")) {
        switch ($Operation) {
            'Disable' { Disable-ADAccount -Identity $target -ErrorAction Stop }
            'Enable'  { Enable-ADAccount -Identity $target -ErrorAction Stop }
        }

        $verified = Get-ADUser -Identity $target -Properties Enabled
        if (($Operation -eq 'Disable' -and $verified.Enabled) -or
            ($Operation -eq 'Enable' -and -not $verified.Enabled)) {
            throw 'Post-change validation failed.'
        }
    }
}
catch {
    Write-Error -ErrorRecord $_
    exit 1
}
~~~

The template requires the ActiveDirectory module and appropriate rights. It does not replace change approval, identity verification, or recovery planning. Test WhatIf behavior before operational use.

## Logging
Prefer structured records with ISO 8601 timestamp, script/version, correlation ID, execution identity, stable target ID, operation/outcome, duration, and error category. Do not log secrets, tokens, full authentication headers, or unnecessary personal data. Protect logs and apply retention policy.

## Reliability
Use bounded retries only for transient failures. Add backoff/jitter for rate-limited APIs. Do not retry non-idempotent writes without checking whether the first attempt succeeded. Make partial completion visible. Return non-zero exit codes for failed runs.

## Release checklist
- [ ] Peer code review
- [ ] Syntax/lint checks passed
- [ ] Unit tests passed
- [ ] Non-production integration test passed
- [ ] Least-privilege permissions verified
- [ ] Dry-run output reviewed
- [ ] Target scope and exclusions verified
- [ ] Logging and secret redaction tested
- [ ] Rollback documented
- [ ] Owner and support path assigned
