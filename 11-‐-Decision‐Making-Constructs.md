# Decision-Making Constructs: From Simple Conditions to Controlled Logic

In this course it is intended to take you from a basic understanding of PowerShell scripts to building intelligent, responsive automation. In PowerShell, decision-making is the "brain" of your script, allowing it to react differently based on the data it encounters.

PowerShell decision logic follows a long, proven lineage from procedural scripting (Batch, VBScript, Bash) to modern object-oriented shells.
I do start here with clear, predictable control flow, with the intent then build upward—never skipping fundamentals.

Rule of thumb:
> If you cannot explain why a script made a decision, the script is not finished.

## Section 1: Understanding Conditions in PowerShell
### 1.1 What Is a Condition?

A condition is an expression that evaluates to:

- $true
- $false

PowerShell conditions are usually formed using:

- Comparison operators (-eq, -gt, etc.)
- Logical operators (-and, -or, -not)
- Cmdlets that return Boolean values (Test-Path, Test-Connection)


## Section2: The if, elseif, else Construct
### 2.1 Purpose

Use if when:

- You are evaluating one primary condition
- Logic flows in a linear decision path

### 2.1.1 Syntax
```PowerShell
if (condition) {
    # execute if true
}
elseif (condition) {
    # execute if previous conditions were false
}
else {
    # execute if all conditions were false
}

```

### 2.1.2 The File Existence 
```PowerShell
$file = "C:\Logs\app.log"

if (Test-Path $file) {
    Write-Host "Log file exists"
} else {
    Write-Host "Log file missing"
}

```
- ✔ Uses a cmdlet that returns a Boolean
- ✔ Reads cleanly and predictably

### 2.1.3 Multiple Conditions – Service Status
```PowerShell
$service = Get-Service -Name "Spooler"

if ($service.Status -eq 'Running') {
    Write-Host "Service is running"
}
elseif ($service.Status -eq 'Stopped') {
    Write-Host "Service is stopped"
}
else {
    Write-Host "Service is in an intermediate state"
}

```