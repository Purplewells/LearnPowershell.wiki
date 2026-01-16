# Course Overview

Iteration is the backbone of automation. Every serious PowerShell script—whether for system administration, DevOps, data processing, or reporting—relies on iterating over collections of data.

## Iteration Fundamental
Iteration is the process of repeatedly executing a block of code for each item in a collection or while a condition remains true.

In PowerShell, iteration is commonly used to:

* Process files
* Loop through users, services, or processes
* Apply logic repeatedly
* Automate repetitive tasks

### The foreach Statement (Foundation Loop)
```PowerShell
foreach ($item in $collection) {
    # code
}
```

```PowerShell
$names = "Alice", "Bob", "Charlie"

foreach ($name in $names) {
    Write-Host "Hello $name"
}
```
#### Explanation

* $collection is evaluated once
* $item represents the current element
* The loop ends automatically

#### Usage Scenarios
* Reading lists
* Processing results from Get-Command, Get-Service
* Safest loop for beginners

### Iteration Over Powershell Objects

```powerShell
$services = Get-Service

foreach ($service in $services) {
    Write-Host "$($service.Name) - $($service.Status)"
}
```
- The key insight here is that Powershell loops over objects, not text. This is a major advantage over older scripting languages.
- The foreach loop construct is the fastest way to process pre-collected data. The foreach ($item in $collection) syntax. It is faster than the pipeline because it doesn't have the overhead of the pipeline manager.

To truly master the foreach statement, it helps to see how it solves real-world administrative headaches. These three examples move from simple file manipulation to multi-system management.

## 1. Bulk File Renaming (The "Cleanup" Tool)
Imagine you have a folder full of raw log files named log1.txt, log2.txt, etc., and you need to prepend the current date to all of them for archiving.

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
**Why this works:** We use $File.FullName to give PowerShell the exact path and $File.Name to build the new string. The foreach loop ensures that even if there are 5,000 files, the script handles them one by one without getting lost.

### "Self-Healing" Services
On certain occasions in a production environment, certain services (like a Print Spooler or a custom App Service) must always be running. This script checks a list and tries to "fix" any that are down.

```PowerShell
# 1. Define the critical services
$CriticalServices = @("Spooler", "W32Time", "BensWorkstation")

# 2. Loop through the list
foreach ($SvcName in $CriticalServices) {
    $Service = Get-Service -Name $SvcName
    
    if ($Service.Status -eq 'Stopped') {
        Write-Warning "Service $SvcName is stopped! Attempting to start..."
        Start-Service -Name $SvcName
    } else {
        Write-Host "Service $SvcName is running normally." -ForegroundColor Green
    }
}
```
In this example I demonstrate how logic works inside iteration. By nesting an if statement inside the foreach loop, you transform a simple list into an active troubleshooting tool.