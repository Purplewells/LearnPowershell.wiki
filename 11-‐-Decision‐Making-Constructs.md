# Decision-Making Constructs: From Simple Conditions to Controlled Logic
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