### Title:	How to List All User Accounts on a Windows System Using PowerShell
  * Url:	https://www.lepide.com/how-to/list-all-user-accounts-on-a-windows-system-using-powershell.html
```
$env:computername
Get-LocalUser
Get-LocalUser | Select *
```
