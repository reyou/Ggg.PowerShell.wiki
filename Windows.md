### Title:	Restart-WebAppPool (webadminstration) | Microsoft Docs
  * Url:	https://docs.microsoft.com/en-us/powershell/module/webadminstration/restart-webapppool?view=winserver2012-ps

```
# https://docs.microsoft.com/en-us/powershell/module/webadminstration/restart-webapppool?view=winserver2012-ps
$items = Get-IISAppPool
Write-Host $items.Length "items found."
$items | ForEach-Object {    
    Write-Host "Recycle Start`n"
    $_ | Select-Object -Property Name, State
    Restart-WebAppPool $_.Name 
    Write-Host "Recycle End`n"
}
```

![](https://i.imgur.com/ENfwWBJ.png)


***


### Title:	How to List All User Accounts on a Windows System Using PowerShell
  * Url:	https://www.lepide.com/how-to/list-all-user-accounts-on-a-windows-system-using-powershell.html
```
$env:computername
Get-LocalUser
Get-LocalUser | Select *
```
