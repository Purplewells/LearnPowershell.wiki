# The Anatomy of JSON and PowerShell Objects
Before writing scripts, you need to understand how PowerShell "sees" external data. PowerShell doesn't work with raw text; it converts JSON into PSCustomObjects.

* Key Concepts: JSON syntax vs. PowerShell Hash tables.
* Core Cmdlet: ConvertFrom-Json.

Exercise: Create a simple config.json file representing a user (Name, Role, Status) and use PowerShell to access the "Role" property.

Module 1: The Anatomy of JSON and PowerShell Objects
To build data-driven scripts, you first need to understand the relationship between JSON (the storage format) and PSCustomObjects (the format PowerShell uses to actually do work).

## 1. What is JSON?
JSON (JavaScript Object Notation) is a lightweight text format for storing and transporting data. In the world of automation, it is the "gold standard" because it is both human-readable and machine-readable.

### The Syntax Rules:

- Objects are wrapped in curly braces { }.
- Arrays (lists) are wrapped in square brackets [ ].
- Data is stored in key/value pairs (e.g., "Name": "Server01").

Keys and Strings must be wrapped in double quotes.

## 2. JSON vs. PowerShell: The "Translation"
PowerShell cannot natively "read" a JSON string to perform logic. If you import a JSON file without converting it, PowerShell simply sees a single, unusable string of text.

To make the data actionable, we use the ConvertFrom-Json cmdlet. This transforms the text into a PSCustomObject, allowing you to use dot notation (e.g., $Data.Name) to access information.

Feature	JSON Syntax	PowerShell Object Syntax
| Feature        | JSON Syntax                | PowerShell Object Syntax | Result / Accessed Value |
|---------------|----------------------------|--------------------------|-------------------------|
| Simple Field  | `{ "Status": "Active" }`   | `$Object.Status`         | `Active`                |
| List / Array  | `[ "A", "B", "C" ]`        | `$Object[0]`             | `A`                     |
| Nested Data   | `{ "User": { "ID": 1 } }`  | `$Object.User.ID`        | `1`                     |


## 3. Deep Dive: The Transformation Process
When you run ConvertFrom-Json, PowerShell looks at every "Key" in your JSON and turns it into a Property.

**Important Note**: PowerShell is generally case-insensitive, but JSON is often case-sensitive when used in web APIs. However, once you convert JSON into a PowerShell object, you can usually refer to $Data.username or $Data.UserName interchangeably.

```Powershell
# This is a raw string (looks like a JSON file)
$jsonRaw = '{
    "ServerName": "SQL-PROD-01",
    "IPAddress": "10.0.0.5",
    "Roles": ["Database", "Reporting"]
}'

# Conversion happens here
$JsonObject = $jsonRaw | ConvertFrom-Json

# Now we can access specific pieces of data
Write-Host "Connecting to: $($JsonObject.ServerName)"
Write-Host "Primary Role: $($JsonObject.Roles[0])"
```