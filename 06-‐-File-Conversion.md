# PowerShell: Converting CSV to JSON and Pipe-Delimited Text

This lesson demonstrates how to use PowerShell to read a CSV file and convert its contents to both JSON and pipe-delimited plain-text formats. These examples are helpful for data transformation, reporting, and interoperability.

## 1. Convert CSV to JSON

```powershell
# Path to the input CSV file
$folderPath = Join-Path $PSScriptRoot "..\codescripts"
$csvPath = Join-Path $folderPath "UCLA_MATERNAL_PATIENTS_20251214_v1.csv"

# Read the CSV file into PowerShell objects
$csvData = Import-Csv -Path $csvPath

# Convert CSV data to JSON and save to a file
$jsonOutputPath = "converted_output.json"
$csvData | ConvertTo-Json | Set-Content -Path $jsonOutputPath
Write-Host "CSV data has been converted to JSON and saved to $jsonOutputPath"
```
<img width="952" height="330" alt="image" src="https://github.com/user-attachments/assets/443193c0-0625-4192-be2c-dc92f252fd7f" />

## 2. Convert CSV to Pipe-Delimited Plain Text

```powershell
# Path to the input CSV file
$folderPath = Join-Path $PSScriptRoot "..\codescripts"
$csvPath = Join-Path $folderPath "UCLA_MATERNAL_PATIENTS_20251214_v1.csv"

# Read the CSV file into PowerShell objects
$csvData = Import-Csv -Path $csvPath

# Convert to plain text using ConvertTo-Csv with pipe delimiter
$txtOutputPath = "output_pipe_delimited.txt"
$csvData | ConvertTo-Csv -NoTypeInformation -Delimiter "|" | Set-Content -Path $txtOutputPath -Encoding UTF8
Write-Host "CSV data has been converted to plain text (pipe-delimited) and saved to $txtOutputPath"

# Remove quotes from the output file if pipeline delimiter is used
(Get-Content -Path $txtOutputPath) | ForEach-Object { $_ -replace '"', '' } | Set-Content -Path $txtOutputPath -Encoding UTF8
Write-Host "Quotes removed from the pipe-delimited text file at $txtOutputPath"
```

## 3. Convert JSON to CSV and Tab-Separated Text

```powershell
# Path to the input JSON file
$folderPath = Join-Path $PSScriptRoot "..\codescripts"
$jsonPath = Join-Path $folderPath "CHOP_EHR_Patient_20251213_v1.json"
# Read the JSON file into PowerShell objects
$jsonData = Get-Content -Raw -Path $jsonPath | ConvertFrom-Json
# Convert JSON data to CSV and save to a file
$csvOutputPath = "output_from_json.csv"
$jsonData | ConvertTo-Csv -NoTypeInformation | Set-Content -Path $csvOutputPath -Encoding UTF8
Write-Host "JSON data has been converted to CSV and saved to $csvOutputPath"

# Additionally, convert JSON data to a tab-separated text file
$tsvOutputPath = "output_from_json_tab_separated.txt"
$jsonData | ConvertTo-Csv -NoTypeInformation -Delimiter "`t" | Set-Content -Path $tsvOutputPath -Encoding UTF8
Write-Host "JSON data has been converted to tab-separated text and saved to $tsvOutputPath"
```

## Explanations
1. `Import-Csv` reads the CSV file and creates an array of objects.
2. `ConvertTo-Json` converts the objects to JSON format.
3. `ConvertTo-Csv -Delimiter "|"` creates a pipe-separated text file.
4. `Set-Content` writes the output to the specified files.
5. The quote removal step is useful for creating cleaner pipe-delimited files for downstream systems.

## Teaching Tips
- Show how to use `Import-Csv` and `ConvertTo-Json` for data transformation.
- Demonstrate the use of custom delimiters with `ConvertTo-Csv`.
- Explain why quotes may appear in CSV output and how to remove them.
- Discuss encoding options (e.g., UTF8) for compatibility.