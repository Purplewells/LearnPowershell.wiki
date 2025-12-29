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
* Assignment : Check the reason for usage of ArrorAction, SilentContinue in the above script

### 04-003 Archive Operation
If the destination is for long-term storage, zipping the files saves significant network space and makes transferring the "bundle" faster later.
```
$timestamp = Get-Date -Format "yyyy-MM-dd"
$zipPath = "$dest\Archive_$timestamp.zip"

# Compresses all files in the Source into a single zip file in the Destination
Compress-Archive -Path "$source\*" -DestinationPath $zipPath
```

## Practical Exercise
#### 001 - Assignment: The Telleion Data Pipeline
Scenario: You have been tasked with automating a nightly data cleanup. The "Source" folder receives raw logs and CSV reports. You must create a script that organises these files, moves them to the "Destination" for the next application to pick up, and creates a backup.

### Guideline
##### Phase 1: Environment Setup
* Define the $source and $destination variables using the network paths provided earlier.
* Implement a fallback so that if the script is run without defined variables, it defaults to a chosen file paths.

#### Phase 2: The Scripting Logic
* Write a single PowerShell script that performs the following steps in order:

* Step A: Audit – List all .csv and .log files currently in the Source. Output their names to the console so an admin can see what is being processed.
* Step B: Archive – Create a .zip file containing all current files and save it into a subfolder in the Destination called \Archive\. Name the zip file
with today's date (e.g., Backup_2025-12-29.zip).
* Step C: Transfer – Move the original .csv and .log files from the Source to the Destination.
* Step D: Verification – List the files in the Source one last time to confirm it is now empty.
