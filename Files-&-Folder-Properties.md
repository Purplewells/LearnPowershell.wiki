# Overview of Files & Folders 
Below is a general summary of the role of Files and Folders in Digital Data Management
 - Files and folders are essential for organising, storing, and managing digital information.
 - Files hold individual units of data, such as documents, images, or records.
 - Folders group related files, making it easier to locate, access, and manage information.
 - This structure supports efficient workflows, data security, backup, and collaboration.
 - Logical organisation of files and folders ensures scalability, data integrity, and compliance with policies.

Let's begin our journey with file and folder (directory) exploration using the PowerShell cmdlet Get-ChildItem.

 This script retrieves and lists all child items (files and directories) in the current directory. It can be run in a PowerShell environment.
 **Usage**:
 1. Open PowerShell.
 2. Navigate to the directory where this script is located.
 3. Execute the script by typing `.\001-get_childitems.ps1`.
 Note: Ensure you have the necessary permissions to access the directory contents.

A pictorial view of the help information. It provides guidance on using the help system and reading parameter specifications.

```
Get-Help Get-ChildItem
```
<img width="937" height="284" alt="image" src="https://github.com/user-attachments/assets/f746988c-3b9e-444c-9958-2c5b8f602418" />


```
Get-ChildItem
```
<img width="669" height="183" alt="image" src="https://github.com/user-attachments/assets/9b87b724-99fa-4487-a366-3bcc8c234074" />

## 001 - List files in current folder
Let's list all the directories and files in the current directory. The results in this execution are more granular in the output.
```
Get-ChildItem -Path .\FileStorage
```
<img width="1009" height="442" alt="image" src="https://github.com/user-attachments/assets/eef4a8c3-97db-4a5f-a982-237d54f0da44" />

## 002 - Specific file pattern selection
```
Get-ChildItem -Path .\FileStorage -Filter *.pdf
```
**Explanation:**
Get-ChildItem: Lists files and folders in a directory.
* -Path .\FileStorage: Looks inside the [FileStorage] folder in the current directory.
* -Filter *.pdf: Only returns files with a .pdf
Other applicable usage scenarios
```
Get-ChildItem -Path .\FileStorage -Filter *.csv
```
In this instance, we are only interested in files with the .csv extension that exist in the .\FileStorage folder specified 
<img width="763" height="203" alt="image" src="https://github.com/user-attachments/assets/4d3b6823-b728-4560-8acb-922cb8513ca1" />

## 003 - Retrieve names 
```
Get-ChildItem -Name .\FileStorage
```
<img width="793" height="410" alt="image" src="https://github.com/user-attachments/assets/460e7cc9-d9a9-4748-aeb9-5b6e1a11fd61" />

Note here that 👍 
* Only the file names are shown, making the output simpler and easier to use in scripts or loops.
* No metadata (like size or date) is included.
* Useful when you need the names for further processing (e.g., passing to another command).
* If there were subfolders, their names would also appear in the list.

## 004 - Select specific properties

```
Get-ChildItem | Select-Object Name, Length, LastWriteTime, Root, FullName, Extension, CreationTime 
``` 
The **Get-ChildItem**: Lists files and folders in the current directory.
* |: Pipes the output to the following command.
* Select-Object Name, Length, LastWriteTime, Root, FullName, Extension, CreationTime: Chooses specific properties to display for each item.

**Result:**
The output will be a table showing only the selected details for each file/folder:

* Name: File or folder name.
* Length: File size (folders show blank).
* LastWriteTime: Last modified date/time.
* Root: The root directory.
* FullName: Full path.
* Extension: File extension.
* CreationTime: When the item was created.
**Implication:**
<img width="810" height="373" alt="image" src="https://github.com/user-attachments/assets/245e8a3e-e2a1-422e-a9e7-a9b00463ef71" />

You get a customised, detailed view of each item, making it easier to analyse or report on files and folders. This is useful for audits, inventory, or further processing.

## 005 - Format the output for the above command
```
Get-ChildItem | Select-Object Name, Length, LastWriteTime, Root, FullName, Extension, CreationTime | Format-Table -AutoSize
```
<img width="1377" height="194" alt="image" src="https://github.com/user-attachments/assets/63b3522d-490b-4a12-9c7e-69f02bab074e" />
* Format-Table -AutoSize: Formats the output as a table and automatically adjusts column widths for better readability.

**Result:**
You get a neatly formatted table that shows only the selected properties for each file/folder, with columns sized to fit the data. This makes the output easier to read and analyse.
