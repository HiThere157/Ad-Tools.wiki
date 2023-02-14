# AzureAD Module
The AzureAD Powershell Module is required to use Azure Active Directory Functions within AD-Tools. If you do not plan to use these features, this module is not required.

## Install
Either for the entire Machine (Administrator Privileges required):
```powershell
Install-Module AzureAD
```
or only for your User Account:
```powershell
Install-Module AzureAD -Scope CurrentUser
```

## Verify Installation
Verify the Installation with the following Command:
```powershell
Get-Module -ListAvailable -Name AzureAD
```
Example:

![image](https://user-images.githubusercontent.com/50298235/218868987-0a006b7f-ab96-4773-8c19-c1a5396cd252.png)

# Active Directory Module
The Active Directory Module is included in the Remote Server Administration Tools (RSAT). Administrator Privileges are required.

## Install
The easiest Installation Method is Powershell
```powershell
Add-WindowsCapability –Online –Name “Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0”
```

## Verify Installation
Verify the Installation with the following Command:
```powershell
Get-Module -ListAvailable -Name ActiveDirectory
```
Example:

![image](https://user-images.githubusercontent.com/50298235/218870102-dc0c7e80-2a05-42cb-85c6-d9a9b3b158b1.png)
