### Title:	Get-SqlInstance (sqlserver) | Microsoft Docs
  * Url:	https://docs.microsoft.com/en-us/powershell/module/sqlserver/get-sqlinstance?view=sqlserver-ps
```
Get-SqlInstance -ServerInstance $env:computername | select *
```

### Command
***
```
$SQLServer = "qqq"
$SQLDBName = "www"
$uid ="eee"
$pwd = "rrr"
$SqlQuery = "SELECT * from sys.tables;"
$SqlConnection = New-Object System.Data.SqlClient.SqlConnection
$SqlConnection.ConnectionString = "Server=$SQLServer;Database=$SQLDBName;uid=$uid;pwd=$pwd;Trusted_Connection=no"
$SqlCmd = New-Object System.Data.SqlClient.SqlCommand
$SqlCmd.CommandText = $SqlQuery
$SqlCmd.Connection = $SqlConnection
$SqlAdapter = New-Object System.Data.SqlClient.SqlDataAdapter
$SqlAdapter.SelectCommand = $SqlCmd
$DataSet = New-Object System.Data.DataSet
$SqlAdapter.Fill($DataSet)

write-output $DataSet.Tables[0] 
```
***