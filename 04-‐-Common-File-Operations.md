To demonstrate these operations practically, I have adapted the PowerShell scripts to use your specific network paths. Each example includes the command and a brief explanation of what happens "under the hood."

| Operation | Description | Best For... |
| :--- | :--- | :--- |
| **Copy** | Duplicates files to the destination while keeping the originals. | Backups or staging data. |
| **Move** | Transfers files to the destination and deletes them from the source. | Processing queues or clearing space. |
| **Sync** | Matches the destination to the source (adds new, updates changed). | Mirroring folders or keeping environments aligned. |
| **Archive** | Compresses files from the source into a `.zip` in the destination. | Long-term storage of old logs/data. |

### 04-001 Copy Operation

Use this when you need to process data in the destination without removing the original source file.
The following code snippet will Copy all .csv files from Source to Destination
The -**Force** attribute overwrites files in the destination if they already exist
```
$source = "\\InhouseApps\LIVE\Agilence\Ben\Source"
$dest = "\\InhouseApps\LIVE\Agilence\Ben\Destination"
Copy-Item -Path "$source\*.csv" -Destination $dest -Force
```
### 04-002 Move Operation
The move command is ideal for a processing queue ( alot of files). Once a file is moved to the destination, the source folder is empty, preventing the same file from being processed twice.
```
# Move all .log files. This effectively "cleans" the source folder.
Move-Item -Path "$source\*.log" -Destination $dest -ErrorAction SilentlyContinue
```
* Assignment: Check the reason for usage of ArrorAction, SilentContinue in the above script

### 04-003 Archive Operation
If the destination is for long-term storage, zipping the files saves significant network space and makes transferring the "bundle" faster later.
```
$timestamp = Get-Date -Format "yyyy-MM-dd"
$zipPath = "$dest\Archive_$timestamp.zip"

# Compresses all files in the Source into a single zip file in the Destination
Compress-Archive -Path "$source\*" -DestinationPath $zipPath
```

# Practical Exercises
## 001 Challenge - The Telleion Data Pipeline
Scenario: You have been tasked with automating a nightly data cleanup. The "Source" folder receives raw logs and CSV reports. You must create a script that organises these files, moves them to the "Destination" for the next application to pick up, and creates a backup.

### Guideline
#### Phase 1: Environment Setup
* Define the $source and $destination variables using the network paths provided earlier.
* Implement a fallback so that if the script is run without defined variables, it defaults to a chosen file path.

#### Phase 2: The Scripting Logic
* Write a single PowerShell script that performs the following steps in order:
* Step A: Audit – List all .csv and .log files currently in the Source. Output their names to the console so that the processing can be observed.
* Step B: Archive – Create a .zip file containing all current files and save it into a subfolder in the Destination called \Archive\. Name the  
          zip file with today's date (e.g., Backup_2025-12-29.zip).
* Step C: Transfer – Move the original .csv and .log files from the Source to the Destination.
* Step D: Verification – List the files in the Source one last time to confirm it is now empty.

### Guided Code To Challenge 001 - 
```PowerShell
# 1. Environment Setup & Fallback Logic
$source = $source ?? "\\bhxappfs01\InhouseApps\LIVE\Agilence\Ben\Source"
$dest = $dest ?? "\\bhxappfs01\InhouseApps\LIVE\Agilence\Ben\Destination"

# Create specific archive subfolder path
$archiveDir = Join-Path -Path $dest -ChildPath "Archive"
$timestamp = Get-Date -Format "yyyy-MM-dd"
$zipPath = Join-Path -Path $archiveDir -ChildPath "Backup_$($timestamp).zip"

Write-Host "--- Starting Agilence Data Pipeline ---" -ForegroundColor Cyan

# 2. Step A: Audit (Listing files)
Write-Host "Step A: Auditing Source Folder..."
$filesToProcess = Get-ChildItem -Path $source -File -Include *.csv, *.log
if ($filesToProcess.Count -eq 0) {
    Write-Host "No files found to process. Exiting." -ForegroundColor Yellow
    exit
}
$filesToProcess | Select-Object Name, Length | Format-Table

# 3. Step B: Archive
Write-Host "Step B: Creating Backup Archive..." -NoNewline
if (-not (Test-Path $archiveDir)) { New-Item -Path $archiveDir -ItemType Directory | Out-Null }
Compress-Archive -Path $filesToProcess.FullName -DestinationPath $zipPath -Force
Write-Host " [DONE]" -ForegroundColor Green

# 4. Step C: Transfer (Move)
Write-Host "Step C: Moving files to Destination..." -NoNewline
Move-Item -Path $filesToProcess.FullName -Destination $dest -Force
Write-Host " [DONE]" -ForegroundColor Green

# 5. Step D: Verification
Write-Host "Step D: Verifying Source is empty..."
$remainingFiles = Get-ChildItem -Path $source -File
if ($remainingFiles.Count -eq 0) {
    Write-Host "Verification Success: Source is clear." -ForegroundColor Green
} else {
    Write-Warning "Verification Warning: Some files remain in Source."
}

Write-Host "--- Pipeline Complete ---" -ForegroundColor Cyan

```


## 002 Challenge - The "Clinical Lab Reconciler"
Scenario: The Akosombo Hospital’s Lab Information System (LIS) stores patient results in a source folder as .csv files. However, the system sometimes drops "Empty" files (0 KB) due to network glitches or "Old" files that have already been processed.

### Your Objective: 
Build a robust PowerShell "Reconciler" that ensures only valid, non-empty, recent data reaches the clinical team in the Destination.

### The Technical Requirements and Guidelines
##### 1. The "Architecture" Fallback
Ensure your script uses the standard $source and $dest paths but includes a health check: If the source network path is unreachable, the script must stop and display a "Critical: Pharmacy Network Offline" error in red.

##### 2. The "Quality Gate" (Filtering)
Modify your file listing logic. A file is only "Valid" if it meets these three criteria:
 * Extension: Must be .csv.
 * Integrity: Must be greater than 0 KB (no empty files)
 * Freshness: Must have been created within the last 24 hours.

##### 3. The "Chain of Custody" (Logging)
* In healthcare, we need an audit trail.
* Before moving anything, create a text file in the Destination called reconciliation_log.txt.
* Inside that log, append a line for every file moved: [Timestamp] - MOVED: [FileName] - SIZE: [KB].

##### 4. The "Safe Handoff"
* Move only the "Valid" files to the Destination.
* Discard (Delete) any files that are 0 KB (these are considered "Corrupt Heartbeats").

The clue
"In data quality, we trust no one. We verify the path, the size, and the action. A successful script isn't one that just works; it's one that tells you exactly why it didn't work when things go wrong."

### Sketching Your Thoughts

**Advice** : 

Whenever you are given a problem to solve, make an effort to sketch or have a mental picture of the potential solution you've thought about. This discipline allows you to be methodical in your approach while organising your thoughts to solve the problem. Having a sketch provides an opportunity to revisit your design decisions pictorially and use it as a communication tool with counterparts or team members. You may use any form of sketching, e.g., pen and paper or digital tools.

```mermaid
flowchart TD
    A[Start Script] --> B[Initialize Paths<br/>Source, Destination and <br/> Log File]
    B --> C{Source Path Exists?}
    C -- No --> D[CRITICAL Error<br/>Write-Host Red<br/>Terminate Script]
    C -- Yes --> E[Define Yesterday<br/>Now - 1 Day]
    E --> F[Get CSV Files from Source]
    F --> G{For Each File}
    G --> H[Capture Timestamp]
    H --> I{Is File Size > 0?}
    I -- No --> J[Discard Corrupt File<br/>Delete or Move File<br/>Continue Loop]
    I -- Yes --> K{Created Within Last 24 Hours?}
```
### Guide to a potential solution
```PowerShell
# 1. Initialization & Counters
$source = $source ?? "\\bhxappfs01\InhouseApps\LIVE\Agilence\Ben\Source"
$dest   = $dest ?? "\\bhxappfs01\InhouseApps\LIVE\Agilence\Ben\Destination"
$quarantinePath = Join-Path -Path $dest -ChildPath "Quarantine"

$stats = @{ Processed = 0; Quarantined = 0; Stale = 0 }

# 2. Health Check
if (-not (Test-Path $source)) {
    Write-Host "CRITICAL: Source Path Unreachable." -ForegroundColor Red
    return
}

# 3. Execution Logic
$files = Get-ChildItem -Path $source -File -Filter *.csv
$yesterday = (Get-Date).AddDays(-1)

foreach ($file in $files) {
    if ($file.Length -eq 0) {
        Move-Item -Path $file.FullName -Destination $quarantinePath -Force
        $stats.Quarantined++
        continue
    }

    if ($file.CreationTime -ge $yesterday) {
        Move-Item -Path $file.FullName -Destination $dest -Force
        $stats.Processed++
    } else {
        $stats.Stale++
    }
}

# 4. The Architect's Dashboard (Final Summary)
Write-Host "`n--- RECONCILIATION SUMMARY REPORT ---" -ForegroundColor Cyan
$stats.GetEnumerator() | Select-Object @{Name="Status";Expression={$_.Key}}, @{Name="Count";Expression={$_.Value}} | Format-Table -AutoSize
```

Signed: _Benjamin Ohene-Adu_
