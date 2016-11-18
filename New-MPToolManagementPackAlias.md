#New-MPToolManagementPackAlias
Generates Management Pack alias and returns the string by removing “.” (DOTs) in Management Pack Name.

###Parameters
* **ManagementPackName** [string] – The name of the Management Pack to generate the alias for.

###Example 
Generate MP Alias for Contoso.Monitoring, returns "ContosoMonitoring"
```PowerShell
New-MPToolManagementPackAlias -ManagementPackName 'Contoso.Monitoring'
```
