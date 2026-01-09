# PowerShell Control Flow – Advanced Topics  
*Looping Constructs, State Machines, and Self-Healing Scripts*

This section continues naturally from **Decision-Making Constructs** and focuses on **controlled repetition, state awareness, and resilient automation**—hallmarks of production-grade PowerShell.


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

Example: Processing Files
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