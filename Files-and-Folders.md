### Filter node_modules
```
Get-ChildItem -Recurse -Filter *test* | Where-Object { $_.FullName.Contains("node_modules") -ne $true }
```
### Current Directory, PSCommandPath

```
function Get-ScriptDirectory {
    Split-Path -parent $PSCommandPath
}
$currentDir = Get-ScriptDirectory
Write-Output "Current Directory: $currentDir" 
```

### Title:	How to search for a folder with Powershell - Stack Overflow
  * Url:	https://stackoverflow.com/questions/19091750/how-to-search-for-a-folder-with-powershell/19092542
```
ls c:\test *key* -Recurse -Directory
ls *jasmine* -Recurse -Directory
```

### Title:	powershell - Progress during large file copy (Copy-Item & Write-Progress?) - Stack Overflow
  * Url:	https://stackoverflow.com/questions/2434133/progress-during-large-file-copy-copy-item-write-progress


```
Function Copy-WithProgress
{
    [CmdletBinding()]
    Param
    (
        [Parameter(Mandatory=$true,
            ValueFromPipelineByPropertyName=$true,
            Position=0)]
        $Source,
        [Parameter(Mandatory=$true,
            ValueFromPipelineByPropertyName=$true,
            Position=0)]
        $Destination
    )

    $Source=$Source.tolower()
    $Filelist=Get-Childitem "$Source" –Recurse
    $Total=$Filelist.count
    $Position=0

    foreach ($File in $Filelist)
    {
        $Filename=$File.Fullname.tolower().replace($Source,'')
        $DestinationFile=($Destination+$Filename)
        Write-Progress -Activity "Copying data from '$source' to '$Destination'" -Status "Copying File $Filename" -PercentComplete (($Position/$total)*100)
        Copy-Item $File.FullName -Destination $DestinationFile
        $Position++
    }
}

```