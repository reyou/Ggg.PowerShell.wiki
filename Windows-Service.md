
```
$serviceName = "qqq www eee"
while($true){
Clear-Host
Write-Host "Running Services"
# Filter by name and Format List
Get-Service | Where-Object {$_.Name.Contains($serviceName)} | Format-List -Property *
Start-Sleep -Seconds 3
}
```

 