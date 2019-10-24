* https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object?view=powershell-6  
* https://ss64.com/ps/syntax-arrays.html

```
$items = New-Object System.Collections.ArrayList
$items.Add('E:\qqq.config')
$items.Add('E:\www.config') 

while ($true) {
    Clear-Host
    $items | ForEach-Object -Process {
    $fileInfo = get-item $_ 
    Write-Output $fileInfo | select -Property Name, CreationTime, LastWriteTime, LastAccessTime | Format-List    
    }   
    
    Start-Sleep -Seconds 3
} 
```

### Remove node_modules recursively
```
Clear-Host
$s = "C:\load-from-web-service\intro1";
Function Remove-NodeModules($rootFolder) {
    Write-Host "Processing Root: $rootFolder" -ForegroundColor "yellow"
    $children = Get-ChildItem $rootFolder
    $children | ForEach-Object {
        $child = get-item $_.FullName; 
        Write-Host "Processing Child: $($child.FullName)" -ForegroundColor "yellow"
        if ($child.PSIsContainer -eq $true) {
            if ($child.Name -eq "node_modules") {
                # Remove-Item $child -Force -Recurse
                Get-ChildItem $child.FullName -Recurse | Remove-Item -Recurse -Force -Confirm:$false
                return;
            }
            else {
                return Remove-NodeModules $child.FullName
            }
        }       

    }
}
Remove-NodeModules $s
```