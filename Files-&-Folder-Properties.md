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
