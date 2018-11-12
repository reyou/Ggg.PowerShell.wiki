***
* https://docs.microsoft.com/en-us/powershell/scripting/getting-started/cookbooks/collecting-information-about-computers?view=powershell-6
***
```
Get-CimInstance CIM_ComputerSystem
```
![](https://i.imgur.com/m7sQ9jO.png)
***
### Network information
```
Get-WmiObject Win32_NetworkAdapterConfiguration | 
   Where IPEnabled 
   |  Select IPSubnet, DNSServerSearchOrder, IpAddress
```
***