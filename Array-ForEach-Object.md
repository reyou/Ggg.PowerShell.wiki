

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