# AD Group Policy & Software Deployment - Tech Journal

## Creating an OU via PowerShell

Use `New-ADOrganizationalUnit` to create an OU under your domain:
```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=jake,DC=local"
```

## Deleting an OU via PowerShell

OUs created via the GUI have accidental deletion protection enabled by default. Attempting to delete without disabling it first will throw an access denied error. Fix:
```powershell
# Disable protection first
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=jake,DC=local" -ProtectedFromAccidentalDeletion $false

# Then delete
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=jake,DC=local" -Confirm:$false
```

## Moving Items to a New OU

Use `Move-ADObject` piped from `Get-ADComputer` or `Get-ADUser`:
```powershell
Get-ADComputer -Identity "WKS01-jake" | Move-ADObject -TargetPath "OU=Software Deploy,DC=jake,DC=local"
Get-ADUser -Identity "jake" | Move-ADObject -TargetPath "OU=Software Deploy,DC=jake,DC=local"
```

## Searching the Event Log via PowerShell

Use `Get-WinEvent` to filter the System log for the GPO software install event:
```powershell
Get-WinEvent -LogName System | Where-Object {
    $_.ProviderName -eq "Application Management Group Policy" -and
    $_.Message -like "*PuTTY*succeeded*"
} | Select-Object -First 1 | Format-List TimeCreated, Id, Message
```