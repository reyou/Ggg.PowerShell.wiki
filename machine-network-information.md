***
* https://docs.microsoft.com/en-us/powershell/scripting/getting-started/cookbooks/collecting-information-about-computers?view=powershell-6
***
### net
```
The syntax of this command is:

NET
    [ ACCOUNTS | COMPUTER | CONFIG | CONTINUE | FILE | GROUP | HELP |
      HELPMSG | LOCALGROUP | PAUSE | SESSION | SHARE | START |
      STATISTICS | STOP | TIME | USE | USER | VIEW ]
```
***
### Get-CimInstance
```
Get-CimInstance CIM_ComputerSystem
```
![](https://i.imgur.com/m7sQ9jO.png)
***
### Get-WmiObject / Network information
```
Get-WmiObject Win32_NetworkAdapterConfiguration | Where IPEnabled
Get-WmiObject Win32_NetworkAdapterConfiguration | Where IPEnabled | Select IPSubnet, DNSServerSearchOrder, IpAddress
```
***