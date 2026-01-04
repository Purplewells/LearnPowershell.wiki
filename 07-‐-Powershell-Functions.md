# PowerShell Functions: A Beginner's Guide

## Section 01 - What Are PowerShell Functions?

- **Functions** are reusable blocks of code that perform specific tasks.
- They help organise scripts, avoid repetition, and make code easier to read and maintain.
- Functions (Method) can accept input (parameters), process data, and return results.

## Section 02 - Parts of a PowerShell Function

1. **Function Declaration**
   - Starts with the `function` keyword and a clear Verb-Noun name.
   - Example: `function Get-UserInfo { ... }`
2. **Parameter Block**
   - Defines input parameters using `param(...)`.
   - Allows your function to accept arguments.
   - Example: `param([string]$Name, [int]$Age)`
3. **CmdletBinding (Optional)**
   - `[CmdletBinding()]` enables advanced features like parameter validation and pipeline support.
4. **Function Body**
   - The code inside `{ ... }` that performs the task.
   - Should be focused, readable, and well-structured.
5. **Output/Return**
   - Use `return` or just output values (PowerShell returns the last value by default).
   - Output should be predictable and useful.
6. **Comments/Documentation**
   - Add comments or a help block (`<# ... #>`) to explain what the function does, its parameters, and usage.

## Section 03 - How to Write Good Functions

- **Clear Purpose:** Does one thing and does it well.
- **Descriptive Name:** Follows Verb-Noun format, easy to understand.
- **Parameter Validation:** Checks input for correctness.
- **Reusable:** Can be used in different scripts or modules.
- **Documented:** Includes comments/help for users.
- **Consistent Output:** Returns results in a predictable format (object, string, etc.).
- **Error Handling:** Handles errors gracefully and informs the user.

**Example of a Good Function:**
A good function is easy to use, easy to read, and easy to maintain!
```powershell
function Get-Square {
    [CmdletBinding()]
    param([Parameter(Mandatory)] [int]$Number)
    # Returns the square of a number
    $Number * $Number
}
```

## Section 04 - How to Use Functions in PowerShell Scripts

**Calling a Function:**
```powershell
Get-Greeting -Name "Ben"
```
- You call a function by its name and pass parameters.

**Advanced Usage:**
- Functions can be stored in scripts or modules for reuse.
- You can use `[CmdletBinding()]` for advanced features (like parameter validation).
- Functions can output objects, which can be piped to other commands.

**Example with Output:**
```powershell
function Get-Square {
    param([int]$Number)
    $Number * $Number
}
Get-Square -Number 5  # Outputs: 25
```
I will add more explanation to the different parts of this function to help you better understand.

Think of a function like a medical prescription: it has a name, it takes specific "ingredients" (inputs), and it produces a result.

Here is the breakdown of each part:

#### 1. The Keyword: function
This tells PowerShell, "I am about to define a reusable block of code." It loads the logic into memory so you can call it later by name, just like you would call Get-Service or Stop-Process.

#### 2. The Name: Get-Square
Following the Verb-Noun naming convention (standard in PowerShell) makes your code professional.

Verb: Get (what is it doing?)

Noun: Square (what is it acting upon?)

#### 3. The Parameters: param([int]$Number)
This is the "Input" section.

param(...): This block defines what information the function needs to work.

[int]: This is a Type Constraint. It forces the input to be an integer (a whole number). If someone tries to pass a word like "Hello" to PowerShell, it will throw an error immediately.

$Number: This is the variable name that holds the input value inside the function.

#### 4. The Script Block: { ... }
Everything inside the curly braces is the "work" the function performs.

$Number * $Number: This is the logic. In PowerShell, the result of the last line executed is automatically "returned" (sent back to the user).


## Section 05 - Example from This Project: Get-ProviderIdFromFilename

This function extracts the provider ID from a filename, following the project's naming convention.

```powershell
function Get-ProviderIdFromFilename {
    param([string]$filename)
    # Assumes filename pattern: [ProviderID]_[SourceType]_[DataType]_[Date]_[Version].[ext]
    $base = [System.IO.Path]::GetFileNameWithoutExtension($filename)
    $parts = $base -split '_'
    if ($parts.Count -ge 1) { return $parts[0] }
    return $null
}
```

**How it works:**
- Removes the file extension.
- Splits the base name by underscores.
- Returns the first part (the provider ID).

**How to use this function in a PowerShell script:**
```powershell
# Example usage in a script
$filename = "MAYO_EHR_PATIENT_20260101083002_V1.json"
$providerId = Get-ProviderIdFromFilename -filename $filename
Write-Host "Provider ID is: $providerId"  # Output: Provider ID is: MAYO
```

**Why use [System.IO.Path]::GetFileNameWithoutExtension?**
- `[System.IO.Path]` is a .NET class that provides robust methods for handling file and path strings.
- `GetFileNameWithoutExtension` removes both the directory path and the file extension, leaving just the base name.
- It works correctly even if the filename includes dots or is in a nested folder.

**Example:**
```powershell
$filename = "C:\\Data\\MAYO_EHR_PATIENT_20260101083002_V1.json"
$base = [System.IO.Path]::GetFileNameWithoutExtension($filename)
# $base is "MAYO_EHR_PATIENT_20260101083002_V1"
```

**Summary:**
Using `[System.IO.Path]` ensures your code is reliable, cross-platform, and handles edge cases better than manual string splitting.

This function is useful for extracting provider IDs for validation and processing in your ETL workflows. 

## Section 06 - How to Unit Test Functions in PowerShell

**Using Pester:**
1. Install Pester:
   ```powershell
   Install-Module -Name Pester -Force
   ```
2. Write a test file (e.g., MyFunction.Tests.ps1):
   ```powershell
   . $PSScriptRoot\..\MyFunctions.ps1

   Describe "Get-ProviderIdFromFilename" {
       It "returns the correct provider ID from filename" {
           $result = Get-ProviderIdFromFilename -filename "MAYO_EHR_PATIENT_20260101083002_V1.json"
           $result | Should -Be "MAYO"
       }
       It "returns $null for an invalid filename" {
           $result = Get-ProviderIdFromFilename -filename "invalidfile.txt"
           $result | Should -Be $null
       }
   }
   ```
3. Run the tests:
   ```powershell
   Invoke-Pester -Path .\MyFunction.Tests.ps1
   ```

## Section 07 - Alternative Ways to Validate Functions (Without Pester)

1. **Manual Testing in the Console**
   ```powershell
   $result = Get-ProviderIdFromFilename -filename "MAYO_EHR_PATIENT_20260101083002_V1.json"
   Write-Host "Result: $result"  # Should output: MAYO
   ```
2. **Write Inline Test Scripts**
   ```powershell
   $result = Get-ProviderIdFromFilename -filename "MAYO_EHR_PATIENT_20260101083002_V1.json"
   if ($result -eq "MAYO") { Write-Host "Test passed" } else { Write-Host "Test failed" }
   ```
3. **Use Try/Catch for Error Handling**
   ```powershell
   try {
       $result = Get-ProviderIdFromFilename -filename $null
       Write-Host "Result: $result"
   } catch {
       Write-Host "Error caught: $($_.Exception.Message)"
   }
   ```

**Summary:**
- You can validate functions by running them with test inputs and checking outputs manually or with simple scripts.
- This is useful for quick checks, debugging, or when you don’t want to set up Pester.
- For robust, repeatable testing, Pester is recommended, but manual/scripted tests are a valid alternative for small cases.

## Section 08 - How to Reference a PowerShell Function from Another Script

To use a function defined in one PowerShell script from another script, you need to "**dot-source**" the script containing the function. Dot-sourcing loads the function into your current session, allowing you to call it directly.

**Example:**
Suppose you have:
- `BaseCallFunction.ps1` (contains your function)
- `MainScript.ps1` (where you want to use the function)

**Step 1: Dot-source the function script in your main script**
```powershell
. $PSScriptRoot\BaseCallFunction.ps1
```
- The dot (`.`) followed by a space and the path loads all functions from `BaseCallFunction.ps1` into your current script.

**Step 2: Call the function as usual**
```powershell
$result = Get-ProviderIdFromFilename -filename "MAYO_EHR_PATIENT_20260101083002_V1.json"
```

**Tips:**
- Use `$PSScriptRoot` for relative paths to ensure portability.
- You can dot-source multiple scripts if needed.

**Summary:**
Dot-source the script containing the function, then call the function in your script. This is the standard way to reuse functions across PowerShell scripts.

## Section 09 - More Examples of PowerShell Function Uses

### 1. Utility Functions
**Example: Convert Celsius to Fahrenheit**
```powershell
function ConvertTo-Fahrenheit {
    param([double]$Celsius)
    ($Celsius * 9/5) + 32
}
# Usage:
ConvertTo-Fahrenheit -Celsius 25  # Output: 77
```

### 2. Data Filtering
**Example: Get Even Numbers from a List**
```powershell
function Get-EvenNumbers {
    param([int[]]$Numbers)
    $Numbers | Where-Object { $_ % 2 -eq 0 }
}
# Usage:
Get-EvenNumbers -Numbers @(1,2,3,4,5,6)  # Output: 2 4 6
```

### 3. File Operations
**Example: Count Lines in a File**
```powershell
function Get-LineCount {
    param([string]$Path)
    (Get-Content $Path | Measure-Object).Count
}
# Usage:
Get-LineCount -Path "C:\Temp\myfile.txt"
```

### 4. System Information
**Example: Get Free Disk Space**
```powershell
function Get-FreeDiskSpace {
    param([string]$Drive = 'C')
    Get-PSDrive -Name $Drive | Select-Object Name, Free
}
# Usage:
Get-FreeDiskSpace -Drive 'C'
```

### 5. Error Handling
**Example: Safe Division**
```powershell
function Divide-Safely {
    param([double]$Numerator, [double]$Denominator)
    if ($Denominator -eq 0) { return 'Error: Division by zero' }
    $Numerator / $Denominator
}
# Usage:
Divide-Safely -Numerator 10 -Denominator 2  # Output: 5
Divide-Safely -Numerator 10 -Denominator 0  # Output: Error: Division by zero
```

**Summary:**
PowerShell functions can be used for calculations, filtering, file and system operations, error handling, and much more. They make your scripts modular, reusable, and easier to maintain.


**Summary:**
PowerShell functions can be used for calculations, filtering, file and system operations, error handling, and much more. They make your scripts modular, reusable, and easier to maintain.

---

## Section 10 - Scenario-Based Challenge Exercises

### Beginner
1. **Square a Number**
   - Write a function that takes an integer and returns its square.
   - Example: Input: 4 → Output: 16

2. **Personalized Greeting**
   - Write a function that takes a name and returns "Hello, <name>!"
   - Example: Input: "Sam" → Output: "Hello, Sam!"

### Intermediate
3. **Filter Odd Numbers**
   - Write a function that takes an array of numbers and returns only the odd numbers.
   - Example: Input: 1,2,3,4 → Output: 1,3

4. **Count Lines in a File**
   - Write a function that takes a file path and returns the number of lines in the file.

5. **Leap Year Checker**
   - Write a function that checks if a given year is a leap year.
   - Example: Input: 2024 → Output: $true

### Advanced
6. **CSV Row Filter**
   - Write a function that reads a CSV file and returns all rows where a specified column matches a given value.
   - Example: Input: file, column="Status", value="Active"

7. **Folder Size Calculator**
   - Write a function that takes a folder path and returns the total size (in bytes) of all files in that folder and its subfolders.

8. **Filename Parser**
   - Write a function that accepts a filename in the format [ProviderID]_[Type]_[Date].ext and returns an object with ProviderID, Type, and Date properties. (You can utilise sample files provided in this repository)

### Expert
9. **Process Killer with Report**
   - Write a function that takes a list of process names, kills all matching processes, and returns a report of which were killed and which were not found.

10. **Recursive Log Error Counter**
    - Write a function that recursively searches a folder for all .log files, reads each, and returns the total number of lines containing the word "error" (case-insensitive).

Could you try to solve each challenge in order and test your functions using the techniques described in this guide? Good luck and happy scripting!

Signed

_Benjamin Ohene-Adu_

