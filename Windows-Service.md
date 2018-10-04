
```
$serviceName = "qqq www eee"
Clear-Host
Write-Host "Running Services"
# Filter by name and Format List
Get-Service | Where-Object {$_.Name.Contains($serviceName)} | Format-List -Property *
```