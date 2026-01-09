# Conditions to Controlled Logic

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

Practical Example: Checking Service Status
Imagine you are writing a script to ensure a specific service (like Print Spooler) is running.

```PowerShell
$serviceName = "Spooler"
$service = Get-Service -Name $serviceName

if ($service.Status -eq 'Running') {
    Write-Host "The $serviceName service is already healthy." -ForegroundColor Green
} elseif ($service.Status -eq 'Stopped') {
    Write-Warning "The $serviceName service is stopped. Attempting to start..."
    Start-Service -Name $serviceName
} else {
    Write-Error "The $serviceName service is in an unknown state."
}

```

### 2.1.4 Comparison Operators
In PowerShell, we don’t use symbols like == or >. Instead, we use hyphenated operators.
| Operator | Description      | Example              |
|---------:|------------------|----------------------|
| `-eq`    | Equals           | `$x -eq 10`          |
| `-ne`    | Not Equals       | `$x -ne 10`          |
| `-gt`    | Greater Than     | `$age -gt 18`        |
| `-lt`    | Less Than        | `$count -lt 5`       |
| `-like`  | Wildcard match   | `$name -like "S*"`   |

##### Notes

- PowerShell intentionally avoids symbolic operators (==, !=) in favour of readable, English-style operators
- This design improves script clarity and long-term maintainability—especially in automation and ops scripts

```PowerShell
$files = Get-ChildItem "C:\Logs"

foreach ($file in $files) {
    Write-Host "Processing $($file.Name)"
}
```

### Section 2.1.5: The if Statement
Purpose: Use if when evaluating a single, clear condition.
```
if (Test-Path "C:\Logs\app.log") {
    Write-Host "Log file exists"
}
```

### Section 3: if / else
Purpose: Handles binary outcomes: success or failure, exists or missing.

##### Example
```PowerShell
if (Test-Path "C:\Data") {
    Write-Host "Data folder found"
} else {
    Write-Host "Data folder missing"
}

```
### Section 4: elseif Chains
Purpose:
Evaluates multiple related conditions in order. Using the elseif construct allows a dev to chain multiple conditions in order

Example
```PowerShell
$service = Get-Service -Name "Spooler"

if ($service.Status -eq "Running") {
    Write-Host "Service is running"
}
elseif ($service.Status -eq "Stopped") {
    Write-Host "Service is stopped"
}
else {
    Write-Host "Service is changing state"
}
```
```Powershell
if ((Test-Path "C:\Data") -and ($env:USERNAME -ne "Guest")) {
    Write-Host "Access granted"
}
```

## Section 4: The switch Statement: Efficient Branching

If you find yourself writing five or more elseif statements, use a switch. It’s cleaner, faster, and more readable when checking a single variable against many potential values.

Practical Example: Menu Systems or Log Parsing
Let's categorise a server's health based on an error code.
```PowerShell
$errorCode = 404

switch ($errorCode) {
    200 { "Success: Resource found." }
    401 { "Error: Unauthorized access." }
    404 { "Error: Resource not found." }
    500 { "Error: Internal Server Error." }
    Default { "Unknown Status Code." }
}
```

### 4.1.1 Advanced Switch: Using Wildcards
The switch statement is incredibly powerful because it can handle patterns, not just exact values.
> Example
```PowerShell
$fileName = "Daily_Backup_2023.zip"

switch -wildcard ($fileName) {
    "*.zip"  { "This is a compressed archive." }
    "*.txt"  { "This is a plain text file." }
    "Daily*" { "This is a scheduled daily task file." }
}
```

### 4.1.2 Logical Operators (Combining Decisions)
Sometimes a decision depends on more than one factor. We use logical operators to join conditions.

* -and: Both conditions must be True.
* -or: At least one condition must be True.
* -not (or ! ): Reverses the logic (True becomes False).

#### Practical Example: Disk Space Alert
```PowerShell
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='C:'"
$freeSpaceGB = $disk.FreeSpace / 1GB

# Logic: Alert if space is low AND it's a production server
if ($freeSpaceGB -lt 10 -and $env:COMPUTERNAME -like "PROD*") {
    Send-MailMessage -Subject "Critical Disk Space on $env:COMPUTERNAME" -Body "Only $freeSpaceGB GB left!"
}
```