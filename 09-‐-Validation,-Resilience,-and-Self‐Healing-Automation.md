# Module 8: Validation, Resilience, and Self-Healing Automation in PowerShell

## Overview

As automation matures, correctness becomes more important than speed.  
Production PowerShell scripts must assume **bad input, partial failure, and unexpected state**.

This module brings everything together by focusing on:

- Validation of external data
- Defensive execution
- Idempotency
- Self-healing behavior

The goal is **boring, predictable automation** that survives real-world conditions.


## Why Validation Matters
```
External data comes from:
- Humans
- Files
- APIs
- Other systems

All of them fail.

-- Never trust external input
-- Validation is not optional.
---

## Validating JSON Configuration

```powershell
if (-not $config.Services) {
    throw "Invalid configuration: Services section missing"
}
```

## Validating Required Properties

```powershell
$requiredProperties = "Enabled", "RestartIfStopped"

foreach ($prop in $requiredProperties) {
    if (-not $serviceConfig.PSObject.Properties.Name.Contains($prop)) {
        throw "Missing property: $prop"
    }
}

Fail early. Fail clearly.

## Type Validation

```powershell
if ($serviceConfig.Enabled -isnot [bool]) {
    throw "Enabled must be a boolean value"
}
```

Do not assume correct types.

---

## Safe Defaults Pattern

```powershell
$restartAllowed = $serviceConfig.RestartIfStopped ?? $false
```

Defaults prevent catastrophic behavior.

---

## Idempotency: Safe to Run Multiple Times

A script is **idempotent** if running it multiple times produces the same result.

```powershell
$service = Get-Service IIS

if ($service.Status -ne "Running") {
    Start-Service IIS
}
```

Never blindly execute actions.

---

## State-Based Execution

```powershell
if ((Get-Service IIS).Status -eq "Running") {
    Write-Host "IIS already running"
    return
}
```

State always comes before action.

---

## Retry with Limits

```powershell
$maxRetries = 3

for ($i = 1; $i -le $maxRetries; $i++) {

    Restart-Service IIS
    Start-Sleep -Seconds 10

    if ((Get-Service IIS).Status -eq "Running") {
        break
    }

    if ($i -eq $maxRetries) {
        throw "Service failed after $maxRetries attempts"
    }
}
```

Retries must have boundaries.

---

## Self-Healing Pattern

Self-healing scripts detect failure, attempt remediation, and escalate if needed.

```powershell
if ((Get-Service IIS).Status -ne "Running") {
    Restart-Service IIS
}
```

This is remediation — not panic.

---

## Escalation Strategy

```powershell
try {
    Restart-Service IIS
}
catch {
    Write-EventLog `
        -LogName Application `
        -Source "Automation" `
        -EventId 5001 `
        -Message "Failed to restart IIS"
}
```

Automation must know when to stop.

---

## Health Checks as First-Class Citizens

```powershell
function Test-ServiceHealth {
    param ($ServiceName)

    $service = Get-Service $ServiceName -ErrorAction SilentlyContinue
    return $service -and $service.Status -eq "Running"
}
```

Health checks should be reusable.

---

## Observability and Logging

```powershell
$timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
Add-Content "automation.log" "$timestamp - IIS restarted"
```

If it is not logged, it did not happen.

---

## Fail Closed, Not Open

```powershell
if (-not $config.AllowAutoRemediation) {
    Write-Host "Auto remediation disabled"
    return
}
```

Default behavior should be conservative.

---

## Validation Pipeline Pattern

1. Load external data
2. Validate structure
3. Validate types
4. Apply defaults
5. Execute decisions
6. Verify outcome

---

## Common Failure Patterns

* Skipping validation
* Infinite retries
* Silent failures
* Blind execution
* Overconfidence in external systems

---

## Design Principles

* Assume failure
* Prefer explicit over implicit
* State over intention
* Logs over guesswork
* Stability over cleverness

---

## Key Takeaways

* Validation protects systems
* Idempotency enables safety
* Self-healing requires restraint
* Automation must be predictable

---

## Course Summary

You now have a complete decision-driven automation model:

* Modules 1–4: External data fundamentals
* Module 5: Rules engines
* Module 6: CSV bulk decisions
* Module 7: API-driven decisions
* Module 8: Validation and self-healing

---

## Final Thought

> Automation succeeds not when it acts —
> but when it knows when **not** to act.

---

## Next Steps

* Introduce JSON Schema validation
* Implement approval workflows
* Combine with Scheduled Tasks
* Integrate with DSC
* Build a central decision service

```

If you want, I can now:

- Package this as a **complete GitHub Wiki structure**
- Add **labs and exercises per module**
- Convert this into a **formal PowerShell training curriculum**
- Create **enterprise-ready templates**

Just tell me how you want to continue.
```
