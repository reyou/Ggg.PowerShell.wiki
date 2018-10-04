* https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/foreach-object?view=powershell-6  
* https://ss64.com/ps/syntax-arrays.html

```
$items = New-Object System.Collections.ArrayList
$items.Add('E:\webmd\apps\SolrIndexerJobScheduler\app\WebMD.Solr.Indexer.Scheduler.ConsoleApp.exe.config')
$items.Add('E:\webmd\apps\SolrIndexerLHDCampaignJobProcWinSvc\app\WebMD.Solr.Indexer.JobProcessorWinSvc.exe.config') 

while ($true) {
    Clear-Host
    $items | ForEach-Object -Process {
    $fileInfo = get-item $_ 
    Write-Output $fileInfo | select -Property Name, CreationTime, LastWriteTime, LastAccessTime | Format-List    
    }   
    
    Start-Sleep -Seconds 3
} 
```