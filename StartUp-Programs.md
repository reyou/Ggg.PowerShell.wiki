```
# https://github.com/reyou/Ggg.PowerShell/wiki/StartUp-Programs
# programs
$gitKraken = "C:\Users\aozdemir\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Axosoft, LLC\GitKraken.lnk"
$hipchat = "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\HipChat\HipChat.lnk"
$vs2017 = "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Visual Studio 2017.lnk"
$ssms = "C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Microsoft SQL Server 2016\Microsoft SQL Server Management Studio.lnk"

# add items
$items = New-Object System.Collections.ArrayList
$items.Add($gitKraken)
$items.Add($hipchat)
$items.Add($vs2017)
$items.Add($ssms)

# start process
$items | ForEach-Object -Process {
    $fileInfo = get-item $_ 
    Start-Process $fileInfo -Verb runAs    
}   

```