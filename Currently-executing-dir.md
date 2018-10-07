***
* https://stackoverflow.com/questions/1183183/path-of-currently-executing-powershell-script  
### Path of currently executing powershell script 
```
function Get-ScriptDirectory {
    Split-Path -parent $PSCommandPath
}
$currentDir = Get-ScriptDirectory
Write-Output "Current Directory: $currentDir" 
```