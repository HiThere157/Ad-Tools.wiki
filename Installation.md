# AzureAD Module
The AzureAD Powershell Module is required to use Azure Active Directory Functions within AD-Tools. If you do not plan to use these features, this module is not required.

## Powershell Install
Install the Module for your User Account with the following Command:
```powershell
Install-Module AzureAD -Scope CurrentUser
```
alternatively, install the Module for all Users on the Machine with the following Command (`Administrator Privileges are required`):
```powershell
Install-Module AzureAD
```

## Verify Installation
```powershell
Get-Module -ListAvailable -Name AzureAD
```

<br>
<br>

# RSAT Tools
The ActiveDirectory Module is included in the Remote Server Administration Tools (RSAT). Additional Information: [Microsoft Docs](https://docs.microsoft.com/en-us/windows-server/remote/remote-server-administration-tools) (`Administrator Privileges are required`)

## Powershell Install
Install the RSAT Tools with the following Command:
```powershell
Add-WindowsCapability –Online –Name “Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0”
```

## Verify Installation
```powershell
Get-Module -ListAvailable -Name ActiveDirectory
```
