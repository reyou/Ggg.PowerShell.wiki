### Get Top N Most Expensive Processes
```
Get-Process | Sort-Object -Property WorkingSet -Descending | Select-Object -First 20 -Property Id, Name, MainWindowTitle, WorkingSet, @{Name = 'WorkingSet (MB)'; Expression = { ($_.WorkingSet / 1MB) } }, @{Name = 'WorkingSet (GB)'; Expression = { ($_.WorkingSet / 1GB) } }, @{Name = 'Available Memory (GB)'; Expression = { (Get-WmiObject Win32_OperatingSystem | Select-Object -Property TotalVisibleMemorySize).TotalVisibleMemorySize / 1MB } }, @{Name = 'Free Memory (GB)'; Expression = { (Get-WmiObject Win32_OperatingSystem | Select-Object -Property FreePhysicalMemory).FreePhysicalMemory / 1MB } }, TotalProcessorTime | Format-Table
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

### Get Most Expensive Process
```
Get-Process | Sort-Object -Property WorkingSet -Descending | Select-Object -First 1 -Property *
```
```
Name                       : sqlservr
Id                         : 6724
PriorityClass              :
FileVersion                :
HandleCount                : 1182
WorkingSet                 : 548478976
PagedMemorySize            : 1308155904
PrivateMemorySize          : 1308155904
VirtualMemorySize          : -724414464
TotalProcessorTime         :
SI                         : 0
Handles                    : 1182
VM                         : 42225258496
WS                         : 548478976
PM                         : 1308155904
NPM                        : 311664
Path                       :
Company                    :
CPU                        :
ProductVersion             :
Description                :
Product                    :
__NounName                 : Process
BasePriority               : 8
ExitCode                   :
HasExited                  :
ExitTime                   :
Handle                     :
SafeHandle                 :
MachineName                : .
MainWindowHandle           : 0
MainWindowTitle            :
MainModule                 :
MaxWorkingSet              :
MinWorkingSet              :
Modules                    :
NonpagedSystemMemorySize   : 311664
NonpagedSystemMemorySize64 : 311664
PagedMemorySize64          : 1308155904
PagedSystemMemorySize      : 594456
PagedSystemMemorySize64    : 594456
PeakPagedMemorySize        : 2000646144
PeakPagedMemorySize64      : 2000646144
PeakWorkingSet             : 1243738112
PeakWorkingSet64           : 1243738112
PeakVirtualMemorySize      : -468209664
PeakVirtualMemorySize64    : 42481463296
PriorityBoostEnabled       :
PrivateMemorySize64        : 1308155904
PrivilegedProcessorTime    :
ProcessName                : sqlservr
ProcessorAffinity          :
Responding                 : True
SessionId                  : 0
StartInfo                  : System.Diagnostics.ProcessStartInfo
StartTime                  :
SynchronizingObject        :
Threads                    : {6728, 8504, 8652, 12016...}
UserProcessorTime          :
VirtualMemorySize64        : 42225258496
EnableRaisingEvents        : False
StandardInput              :
StandardOutput             :
StandardError              :
WorkingSet64               : 548478976
Site                       :
Container                  :
```
 