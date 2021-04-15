## Creating an OU in Powershell

```powershell
New-ADOrganizationalUnit -Name "Software Deploy"
```

## Moving Computer and User Object to an OU in Powershell

```powershell
Move-ADObject –Identity “CN=WKS01-ANDREW,OU=Computers,DC=ANDREW,DC=LOCAL” -TargetPath "OU=Test OU,DC=ANDREW,DC=LOCAL"
Move-ADObject –Identity “CN=andrew.bikowicz,OU=Users,DC=ANDREW,DC=LOCAL” -TargetPath "OU=Test OU,DC=ANDREW,DC=LOCAL"
```


## Deleting an OU in Powershell

```powershell
Set-ADObject -ProtectedFromAccidentalDeletion:$false -Identity "OU=Test OU,DC=ANDREW,DC=LOCAL"
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=ANDREW,DC=LOCAL"
```

## Searching Event Log via Powershell

Use the following command to search event logs:

`Get-EventLog -LogName <name, ie. System, Security, etc.> -EntryType <level, ie. Information, Error, etc.> -Source <log source, ie. Application Management, etc.>`

Example:

```powershell
Get-EventLog -LogName System -EntryType Information -Source "Application Management Group Policy"
```