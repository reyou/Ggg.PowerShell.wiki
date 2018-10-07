***
* https://stackoverflow.com/questions/1183183/path-of-currently-executing-powershell-script  
### Path of currently executing powershell script 
```
function Get-ScriptDirectory
{
  $Invocation = (Get-Variable MyInvocation -Scope 1).Value
  Split-Path $Invocation.MyCommand.Path
}
$currentDir = Get-ScriptDirectory
Write-Output "Current Directory: $currentDir" 
```