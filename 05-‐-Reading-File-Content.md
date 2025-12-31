# PowerShell File Reading Examples

This document presents various methods for reading files in PowerShell, highlighting the advantages and disadvantages of each approach. These examples are helpful for my students' understanding of these concepts.

## 1. Reading Files Using Absolute Path

```powershell
# Specify the folder and file name
$folderPath = "C:\Users\benad\source\repos\PowershellTutorials\CodeScripts"
$fileName = "UCLA_MATERNAL_PATIENTS_20251214_v1.csv"
$filePath = Join-Path $folderPath $fileName

# Check if the file exists
if (Test-Path $filePath) {
    # Read the file content
    $content = Get-Content $filePath
    # Output the content
    $content
} else {
    Write-Host "File not found: $filePath"
}
```

**Pros:**
- Simple and easy to understand.
- Explicitly specifies the file location, so there’s no ambiguity about which file is being accessed.
- Useful for quick scripts on your own machine, where the path will not change.

**Cons:**
- Not portable: The script will only work on your machine or in environments with the same folder structure and username.
- Hard to share: Others will need to edit the path to run the script on their systems.
- Not flexible: If you move the script or the data file, you must update the hardcoded path.
- Not environment-agnostic: Won’t work well across dev, test, and prod environments with different directory layouts.

---

## 2. Using Relative Path from Script Location

```powershell
# Specify the folder and file name using relative path
$folderPath = Join-Path $PSScriptRoot "..\FileStorage"
$fileName = "UCLA_MATERNAL_PATIENTS_20251214_v1.csv"
$filePath = Join-Path $folderPath $fileName

# Check if the file exists
if (Test-Path $filePath) {
    $content = Get-Content $filePath
    $content
} else {
    Write-Host "File not found: $filePath"
}
```

**Why use relative paths?**
- Portability: The script will work on any machine, as long as the folder structure relative to the script is the same.
- Version control: Avoids hardcoding absolute paths, which may differ between environments.
- Collaboration: Team members can run the script from their own workspaces without editing file paths.
- Deployment: Scripts can be moved or deployed to new locations without breaking file references.

**Summary:**
Relative paths make scripts easier to share, maintain, and run in different environments.

---

## 3. Error Handling Example with Relative Path

```powershell
$folderPath = Join-Path $PSScriptRoot "..\codescripts"
$fileName = "UCLA_MATERNAL_PATIENTS_20251214_v1.csv"
$filePath = Join-Path $folderPath $fileName
if (Test-Path $filePath) {
    $content = Get-Content $filePath
    $content
} else {
    Write-Host "File not found: $filePath"
}
```

**Note:**
- `$PSScriptRoot` is only set when running a script file. If you run these lines directly in the PowerShell console, `$PSScriptRoot` will be empty, which will cause errors. Always run scripts that use `$PSScriptRoot` from a `.ps1` file.

---

## Teaching Tips
- Demonstrate both absolute and relative path approaches.
- Emphasise the importance of portability and collaboration.
- Show how to use `$PSScriptRoot` for robust script design.
- Discuss error handling for missing files.

---

Feel free to copy, modify, and use these examples in your own PowerShell learning journey! Nevertheless, I think you should type the code yourself. It's essential to make the mistakes, typos, and syntax errors now. Formulates the art of fixing code issues, a valuable skill.
