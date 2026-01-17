# *Looping Constructs, State Machines, and Self-Healing Scripts*

This section continues naturally from **Decision-Making Constructs** and focuses on **controlled repetition, state awareness, and resilient automation**, hallmarks of production-grade PowerShell.


## Part 1: Looping Constructs in PowerShell

Loops allow a program to **repeat actions until a condition is met** or until all items in a collection are processed.

> Traditional principle:  
> *A loop must always have a clear exit.*


## 1. `foreach` Loop (Most Common)

### Purpose

Use `foreach` to process **each object in a collection**.

### Syntax

```powershell
foreach ($item in $collection) {
    # process item
}
```

Example: Processing Files

```PowerShell
$files = Get-ChildItem "C:\Logs"

foreach ($file in $files) {
    Write-Host "Processing $($file.Name)"
}
```
#### Why foreach Is Preferred
- Readable
- Object-safe
- Minimal risk of infinite loops

### 2. ForEach-Object (Pipeline Loop)
Purpose

Used inside pipelines, especially when data is streamed.

#### Example
```PowerShell
Get-ChildItem "C:\Logs" | ForEach-Object {
    Write-Host "Found $($_.Name)"
}
```
#### When to Use

- Simple transformations
- Streaming large datasets

> Avoid complex logic inside ForEach-Object.
> Prefer foreach for clarity.


### 3. for Loop (Counter-Based)
#### Purpose

Best when you need explicit control over iteration count.

#### Syntax
```PowerShell
for ($i = 0; $i -lt 5; $i++) {
    Write-Host "Iteration $i"
}

```

#### Example Retry Logic
```PowerShell
for ($attempt = 1; $attempt -le 3; $attempt++) {
    Write-Host "Attempt $attempt"
}

```
### Practical Examples 
#### Bulk File Renaming
Imagine you have a folder full of raw log files named log1.txt, log2.txt, etc.. This is causing the company's file server space issues and you need to prepend the current date to all of them for archiving.

```PowerShell
# 1. Gather the collection
$Files = Get-ChildItem -Path "C:\Logs\*.txt"
$DatePrefix = Get-Date -Format "yyyy-MM-dd"

# 2. Iterate and Rename
foreach ($File in $Files) {
    $NewName = "$DatePrefix-$($File.Name)"
    Rename-Item -Path $File.FullName -NewName $NewName
    Write-Host "Renamed $($File.Name) to $NewName" -ForegroundColor Cyan
}
```

#### Bulk User Provisioning (The "HR Data" Import)
```PowerShell
# 1. Import data from a CSV file ( create a file to use )
$NewEmployees = Import-Csv -Path "C:\HR\NewHires.csv"

foreach ($Person in $NewEmployees) {
    # 2. Construct a unique username (e.g., FirstInitial + LastName)
    $Username = "$($Person.FirstName.Substring(0,1))$($Person.LastName)".ToLower()
    
    Write-Host "Creating account for $($Person.FirstName) $($Person.LastName) [$Username]..." -ForegroundColor Yellow
    
    # 3. Create the user (This is a mock-up of the command)
    # New-ADUser -Name "$($Person.FirstName) $($Person.LastName)" -SamAccountName $Username -Department $Person.Department
}
```

#### Log File Searching for Errors
Imagine you have 50 different log files and you need to find every line that contains the word "Critical" or "Fatal," and then save those specific lines to a new "Master Error Log."

```PowerShell
$Logs = Get-ChildItem -Path "C:\App\Logs\*.log"
$MasterErrorLog = "C:\App\Logs\TotalErrors.txt"

foreach ($LogFile in $Logs) {
    # Search the content of the current file
    $Errors = Get-Content $LogFile.FullName | Select-String -Pattern "CRITICAL", "FATAL"
    
    if ($Errors) {
        # If errors were found, add them to our master file
        $Errors | Out-File -FilePath $MasterErrorLog -Append
        Write-Host "Found $($Errors.Count) errors in $($LogFile.Name)" -ForegroundColor Red
    }
}
```
#### The Realistic Log Generator

``` PowerShell
$Path = "$HOME\Desktop\SmartLogs"    # change to your own path
if (!(Test-Path $Path)) { New-Item -Path $Path -ItemType Directory }

$Levels = @("INFO", "WARNING", "ERROR")

foreach ($FileNum in 1..5) {
    $CurrentFile = "$Path\Log_$FileNum.txt"
    $LogEntries = @()

    # Inner Loop: Generate 20 random lines per file
    foreach ($Line in 1..20) {
        $Time = (Get-Date).AddMinutes(-$Line).ToString("yyyy-MM-dd HH:mm:ss")
        $Level = $Levels | Get-Random
        $Message = "System event $Line occurred on process $(Get-Random -Minimum 1000 -Maximum 9999)"
        
        $LogEntries += "[$Time] [$Level] $Message"
    }

    # Save the entries to the file
    $LogEntries | Out-File -FilePath $CurrentFile
}

Write-Host "Generated 5 realistic log files with random errors for testing!" -ForegroundColor Cyan
```