### Get Top N Most Expensive Processes
```
Get-Process | Sort-Object -Property WorkingSet -Descending | Select-Object -First 20 -Property Id, Name, WorkingSet, @{Name='WorkingSet-MB';Expression={($_.WorkingSet/1MB)}}, @{Name='WorkingSet-GB';Expression={($_.WorkingSet/1GB)}}, TotalProcessorTime | Format-Table
```
### Get by name

```
$ Get-Service | select -Property *
$ Get-Service | Where-Object {$_.Name.Contains("Tracking")} | Format-List
```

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
### Running Services
```
Get-Service | Where-Object {$_.Status -eq "Running" } | Sort-Object {$_Name}
Get-Service | Where-Object -Property Status -EQ "Running"
```
### Export to file
```
Get-Service | Where-Object {$_.Status -eq "Running" } | Sort-Object {$_Name} > "C:\temp\InitialRunningServices.txt"
```


 