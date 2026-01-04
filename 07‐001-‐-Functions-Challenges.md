Use these additional challenges to further strengthen your PowerShell skills. Try to implement, test, and improve each function as you progress!


### 01-Challenge: The Patient Sanitiser (Input Validation)
**Scenario:**
You receive a raw CSV of new patient registrations. Some entries have inconsistent casing or extra spaces. 

**Goal:** Create a function called Invoke-PatientDataSanitiser.

**Requirements:**
- Accept a string for FirstName and LastName.
- Accept a string for PatientID that must follow the format PT- followed by 5 digits (e.g., PT-12345). Use a ValidatePattern attribute.
- The function should return a PSCustomObject where the names are properly capitalised (Title Case), and whitespace is trimmed.
- **Bonus:** Add a "DateOfBirth" parameter that validates the date is not in the future.


### Solution: Invoke-PatientDataSanitiser

```powershell
function Invoke-PatientDataSanitiser {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$FirstName,

        [Parameter(Mandatory)]
        [string]$LastName,

        [Parameter(Mandatory)]
        [ValidatePattern('^PT-\d{5}$')]
        [string]$PatientID,

        [Parameter()]
        [ValidateScript({ $_ -le (Get-Date) })]
        [datetime]$DateOfBirth
    )

    $sanitizedFirst = ($FirstName.Trim() -replace '\s+', ' ').ToLower().Split(' ') | ForEach-Object { $_.Substring(0,1).ToUpper() + $_.Substring(1) } -join ' '
    $sanitizedLast  = ($LastName.Trim() -replace '\s+', ' ').ToLower().Split(' ') | ForEach-Object { $_.Substring(0,1).ToUpper() + $_.Substring(1) } -join ' '

    [PSCustomObject]@{
        FirstName   = $sanitizedFirst
        LastName    = $sanitizedLast
        PatientID   = $PatientID
        DateOfBirth = if ($PSBoundParameters.ContainsKey('DateOfBirth')) { $DateOfBirth } else { $null }
    }
}
```

**Usage Example:**
```powershell
Invoke-PatientDataSanitiser -FirstName '  jOhn  ' -LastName '  doE  ' -PatientID 'PT-12345' -DateOfBirth '2000-05-10'
```

**Output:**
```
FirstName   : John
LastName    : Doe
PatientID   : PT-12345
DateOfBirth : 5/10/2000 12:00:00 AM
```

### 02-Challenge: The BMI Calculator (Logic & Pipeline)
**Scenario:**
A clinic needs a tool to categorise patients based on their vital signs quickly.

**Goal:** Create a function called Get-PatientBMIStatus.

**Requirements:**
- Accept WeightKg and HeightCm as decimals.
- Calculate the BMI using the formula: $BMI = \frac{weight(kg)}{[height(m)]^2}$
- Use a switch statement to return a status: "Underweight" (< 18.5), "Normal" (18.5–24.9), "Overweight" (25–29.9), or "Obese" (30+).
- Ensure the function can accept input from the Pipeline so you can process a list of patients at once.


### Solution: Get-PatientBMIStatus
I've included a guided solution to the challenge below. You can explore other routes. But if you are facing a difficult situation, you can use this as a basis. You might find techniques you haven't encountered yet. Do not worry, as there are ways to introduce them to you.

This solution demonstrates the Pipeline. Notice the ValueFromPipelineByPropertyName attribute; this allows you to pipe an object (like a row from a CSV) directly into the function.

```powershell
function Get-PatientBMIStatus {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipelineByPropertyName)]
        [decimal]$WeightKg,

        [Parameter(Mandatory, ValueFromPipelineByPropertyName)]
        [decimal]$HeightCm
    )
    process {
        $heightM = $HeightCm / 100
        $bmi = if ($heightM -ne 0) { [math]::Round($WeightKg / ($heightM * $heightM), 1) } else { 0 }
        $status = switch ($bmi) {
            { $_ -lt 18.5 } { 'Underweight'; break }
            { $_ -ge 18.5 -and $_ -lt 25 } { 'Normal'; break }
            { $_ -ge 25 -and $_ -lt 30 } { 'Overweight'; break }
            { $_ -ge 30 } { 'Obese'; break }
            default { 'Unknown' }
        }
        [PSCustomObject]@{
            WeightKg = $WeightKg
            HeightCm = $HeightCm
            BMI      = $bmi
            Status   = $status
        }
    }
}
```

**Usage Example (Single Patient):**
```powershell
Get-PatientBMIStatus -WeightKg 70 -HeightCm 175
```

**Usage Example (Pipeline):**
```powershell
$patients = @(
    @{ WeightKg = 50; HeightCm = 160 },
    @{ WeightKg = 68; HeightCm = 170 },
    @{ WeightKg = 85; HeightCm = 175 },
    @{ WeightKg = 110; HeightCm = 165 }
)
$patients | Get-PatientBMIStatus
```

**Sample Output:**
```
Weight (kg) Height (cm) BMI  Status      
-------- -------- ---- ----------- 
50       160      19.5 Normal      
68       170      23.5 Normal      
85       175      27.8 Overweight  
110      165      40.4 Obese       
```


### 04-Challenge: The Audit Logger (Error Handling & IO)
**Scenario:**
You need to log access to sensitive patient records. If a log file doesn't exist, the function should handle it gracefully.

**Goal:** Create a function called Write-PatientAccessLog.

**Requirements:**
- Parameters for Username, PatientID, and AccessType (e.g., View, Edit, Delete).
- Use a try/catch block to attempt to append this data to a .csv or .log file.
- If the directory for the log doesn't exist, the catch block should create it automatically.
- The log entry must include a timestamp using Get-Date.


### Guided Solution: Write-PatientAccessLog
This challenge introduces Error Handling (try/catch). This ensures that if the server is down or a file is locked, your script doesn't just "crash"—it handles the situation gracefully.

```powershell
function Write-PatientAccessLog {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)]
        [string]$Username,

        [Parameter(Mandatory)]
        [string]$PatientID,

        [Parameter(Mandatory)]
        [ValidateSet('View','Edit','Delete')]
        [string]$AccessType,

        [string]$LogPath = "$PSScriptRoot\Logs\PatientAccess.log"
    )
    $timestamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss'
    $logEntry = "$timestamp,$Username,$PatientID,$AccessType"
    try {
        Add-Content -Path $LogPath -Value $logEntry -ErrorAction Stop
    } catch {
        $dir = Split-Path $LogPath -Parent
        if (-not (Test-Path $dir)) {
            New-Item -Path $dir -ItemType Directory -Force | Out-Null
        }
        Add-Content -Path $LogPath -Value $logEntry
    }
}
```

**Usage Example:**
```powershell
Write-PatientAccessLog -Username 'alice' -PatientID 'PT-12345' -AccessType 'View'
```

**Result:**
A log entry like this will be appended to the log file (and the directory will be created if needed):
```
2026-01-04 14:30:00,alice,PT-12345,View
```