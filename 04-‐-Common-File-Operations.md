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

