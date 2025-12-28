# Test-Path Quick Reference

This lesson provides you with  a concise reference for the PowerShell `Test-Path` cmdlet and its parameter options.

## Synopsis
`Test-Path` verifies whether a path (file, directory, registry key, etc.) exists. It works across PowerShell providers (FileSystem, Registry, Certificate, etc.) and returns a boolean value (`True` / `False`).

---

## Parameters and Usage

- `-Path` (string[])
  - One or more paths to test. Supports wildcards and provider-qualified paths.
  - Positional parameter.
  - Example: `Test-Path -Path .\file.txt`

- `-LiteralPath` (string[])
  - One or more literal paths. Does not interpret wildcards. Use when paths contain characters like `[]` or `*` that should be taken literally.
  - Example: `Test-Path -LiteralPath 'C:\path[1]\file.txt'`

- `-PathType` (`Any` | `Leaf` | `Container`)
  - Filter by the item kind:
    - `Any` — file or directory (default when omitted).
    - `Leaf` — file (or provider equivalent, e.g., registry value).
    - `Container` — directory (or provider equivalent, e.g., registry key).
  - Example: `Test-Path -Path C:\temp -PathType Container`

- `-IsValid` (switch)
  - Tests only whether the path string is syntactically valid for the provider; does not attempt to resolve or locate the item.
  - Useful to validate user input before attempting to create or open a path.
  - Example: `Test-Path -Path '::bad::path' -IsValid`

- Provider-qualified paths
  - `Test-Path` works across providers. Example for registry: `Test-Path -Path 'HKLM:\SOFTWARE\MyCompany\MyKey' -PathType Container`

- Output & behavior
  - Returns boolean (`True` / `False`) and is safe to use in conditionals.
  - Does not throw if path doesn't exist (unless `-ErrorAction` is changed).
  - Accepts arrays: `Test-Path -Path @('a.txt','b.txt')`.

- Common parameters
  - Standard common parameters apply (e.g., `-Verbose`, `-ErrorAction`, `-ErrorVariable`).

---

## Examples

- Basic existence check

```powershell
if (Test-Path -Path 'C:\temp\notes.txt') {
  Write-Host 'File exists'
} else {
  Write-Host 'File missing'
}
```

- Literal path (no wildcard expansion)

```powershell
Test-Path -LiteralPath 'C:\some[weird]\file.txt'
```

- Check only for directory

```powershell
Test-Path -Path 'C:\inetpub\wwwroot' -PathType Container
```

- Validate path syntax without resolving

```powershell
Test-Path -Path 'C:\::bad::path' -IsValid
```

- Check registry key exists

```powershell
Test-Path -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion' -PathType Container
```

- Check multiple paths (returns array of booleans)

```powershell
Test-Path -Path @('C:\a.txt','C:\b.txt')
```

---

## Tips

- Use `-LiteralPath` when taking user input for paths to avoid accidental wildcard matches.
- Use `-PathType` to disambiguate files vs directories when you require a specific type.
- For scripting, prefer testing before performing destructive operations (create/delete) to avoid unexpected errors.

## See also
- `Get-Help Test-Path -Full`
- `Get-Item`, `Get-ChildItem`, `Test-Connection`

---

_This file was generated to provide a compact cheat-sheet suitable for a GitHub repository._
