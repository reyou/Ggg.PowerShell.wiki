* https://stackoverflow.com/questions/5176815/select-the-values-of-one-property-on-all-objects-of-an-array-in-powershell

```
ls | select -Property Name
```

```
$fileInfo = get-item "C:\temp\log.txt"
Write-Output $fileInfo | select -Property Name, CreationTime, LastWriteTime, LastAccessTime | Format-List   
```