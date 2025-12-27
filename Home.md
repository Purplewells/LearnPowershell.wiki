
 This beginner-level introduction to PowerShell demonstrates how to explore folders and files on a Windows Filesystem using the Get-ChildItem cmdlet.
 1. Let's you specify a path to a directory.
 2. Retrieves and lists all files and folders within that directory.
 3. Displays the output in the console for user review.
 4. Useful for understanding the structure and contents of a specified folder.

#### The Get-ChildItem command explained :
The Get-ChildItem lists the child items (files, folders, and provider items) at a specified location. If no folder or file is specified, the cmdlet uses the current directory as the default value. It returns FileInfo/DirectoryInfo (or provider-specific) objects that you can pipe to other cmdlets.

```powershell
   Get-ChildItem -Path "C:\Users\adub\Downloads\Process Migration Planning\dtsExpeditors"
```

<img width="677" height="336" alt="image" src="https://github.com/user-attachments/assets/0d048dd8-e0ac-4b0f-b71c-5d044e796360" />
<br>Example output

Below are listed common parameters that can be used in conjunction with the GetChildItem cmdlet:
* **Common parameters:** -Path, -Recurse, -Filter, -Include, -Exclude, -File, -Directory, -Hidden, -Force
* **Aliases:** gci, ls, dir
* These parameters also work with other PowerShell providers (e.g., registry: HKLM:\)

Instruction 👍 
-- Type each of the commands provided below into a PowerShell IDE
-- Execute the following command individually
-- Observe each behaviour 
-- Try to understand each output 

```
 Get-ChildItem
 Get-ChildItem -Path C:\Temp -Recurse -File -Filter *.txt
 Get-ChildItem -Path. -Directory
 Get-ChildItem HKLM:\Software
```

## Get-ChildItem — Common parameters
-Path: Specifies one or more locations to list (defaults to the current directory).
```
Example: Get-ChildItem -Path C:\Temp
```
The **-Recurse** enumeration operator recursively lists items at the specified location and all child folders, as shown below. Could you type the command into a PowerShell-friendly IDed and observe the output?
```Powershell
Example: Get-ChildItem -Path C:\Temp -Recurse
```
**-Filter**: Provider-level filter (usually more efficient than -Include) with support for wildcards.
```
Example: Get-ChildItem -Path C:\Temp -Filter *.txt
```
**-Include**: Include only items that match these patterns (works when contents are enumerated).
```Example: Get-ChildItem -Path C:\Temp\* -Include *.log
```

**-Exclude**: Exclude items that match these patterns from results.
```
Example: Get-ChildItem -Path C:\Temp\* -Exclude *.bak
```
**-File**: Return only files (FileSystem provider only). This would list only the file(s) specified as a parameter filter.
```
Example: Get-ChildItem -Path C:\Temp -File
```
**-Directory**: Return only directories (FileSystem provider only). Use your path in place of C:\Temp
```
 Example: Get-ChildItem -Path C:\Temp -Directory
```

**-Hidden**: Return only items with the hidden attribute (FileSystem provider attribute).
```
 Example: Get-ChildItem -Path C:\Temp -Hidden
```
#### -Force: Include hidden/system items and normally hidden provider items (does not bypass ACLs).
```
Example: Get-ChildItem -Path C:\Temp -Recurse -Force
```
## Aliases: gci, ls, dir
*  Provider note: `Get-ChildItem` works with other providers (e.g., registry). Example: Get-ChildItem HKLM:\HARDWARE
