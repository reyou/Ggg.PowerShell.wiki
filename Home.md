### select the values of one property
* https://stackoverflow.com/questions/5176815/select-the-values-of-one-property-on-all-objects-of-an-array-in-powershell

```
ls | select -Property Name
```
```
$fileInfo = get-item "C:\temp\log.txt"
Write-Output $fileInfo | select -Property Name, CreationTime, LastWriteTime, LastAccessTime | Format-List   
```
```
Get-Service | select -Property *
Get-Service | Sort-Object -Property Status
```

### Create a file in the current directory
```
$ New-Item -Path . -Name "testfile1.txt" -ItemType "file" -Value "This is a text string."
```
### Powershell script to start Chrome
```
$pathToChrome = 'C:\Program Files (x86)\Google\Chrome\Application\chrome.exe'
$tempFolder = '--user-data-dir=c:\temp' # pick a temp folder for user data
$startmode = '--start-fullscreen' # '--kiosk' is another option
$startPage = 'https://stackoverflow.com'

Start-Process -FilePath $pathToChrome -ArgumentList $tempFolder, $startmode, $startPage
```

### Copy-Item
  * Url:	https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.management/copy-item?view=powershell-6
```
Copy-Item "C:\Logfiles\mar1604.log.txt" -Destination "C:\Presentation"
```
```
Copy-Item "C:\Logfiles\*" -Destination "C:\Drawings" -Recurse
```

### Delete/Remove File and Folders
```
$ Remove-Item .\foldertodelete -Force -Recurse
```

### Get-Content
```
$ Get-Content .\README.md
```

### Web Request
* https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-6
```
Invoke-WebRequest 'http://www.contoso.com/login/'
```
***


### PowerShell One-Liner: Creating and Modifying an Environment Variable
* Url:	https://www.itprotoday.com/powershell/powershell-one-liner-creating-and-modifying-environment-variable

````
[Environment]::SetEnvironmentVariable("chrome", "C:\Program Files (x86)\Google\Chrome\Application\", "Machine")
````

***

### windows - List all environment variables from command line? - Stack Overflow
  * Url:	https://stackoverflow.com/questions/5327495/list-all-environment-variables-from-command-line

```
$ Get-ChildItem Env:
```

### Chocolatey

* Title:	Installation
  * Url:	https://chocolatey.org/docs/installation

```
Set-ExecutionPolicy Bypass -Scope Process -Force; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
```
***
### Version
```
$PSVersionTable
```
```
Name                           Value                                                                                                                                                                                                                    
----                           -----                                                                                                                                                                                                                    
PSVersion                      5.1.14393.1944                                                                                                                                                                                                           
PSEdition                      Desktop                                                                                                                                                                                                                  
PSCompatibleVersions           {1.0, 2.0, 3.0, 4.0...}                                                                                                                                                                                                  
BuildVersion                   10.0.14393.1944                                                                                                                                                                                                          
CLRVersion                     4.0.30319.42000                                                                                                                                                                                                          
WSManStackVersion              3.0                                                                                                                                                                                                                      
PSRemotingProtocolVersion      2.3                                                                                                                                                                                                                      
SerializationVersion           1.1.0.1    
```

***
###  Run Process
```
function GggRunProcess($filePath, $argumentList) {
    $pinfo = New-Object System.Diagnostics.ProcessStartInfo
    $pinfo.FileName = $filePath
    $pinfo.RedirectStandardError = $true
    $pinfo.RedirectStandardOutput = $true
    $pinfo.UseShellExecute = $false
    $pinfo.Arguments = $argumentList
    $p = New-Object System.Diagnostics.Process
    $p.StartInfo = $pinfo
    $p.Start() | Out-Null
    $p.WaitForExit()
    $stdout = $p.StandardOutput.ReadToEnd()
    $stderr = $p.StandardError.ReadToEnd()
    Write-Host "stdout: $stdout"
    Write-Host "stderr: $stderr"
    Write-Host "exit code: " + $p.ExitCode
}
```

### Special characters
  * https://ss64.com/ps/syntax-esc.html
Special characters are used to format/position string output.
```
  `0  Null
   `a  Alert bell/beep
   `b  Backspace
   `f  Form feed (use with printer output)
   `n  New line
   `r  Carriage return
 `r`n  Carriage return + New line
   `t  Horizontal tab
   `v  Vertical tab (use with printer output)
```
***