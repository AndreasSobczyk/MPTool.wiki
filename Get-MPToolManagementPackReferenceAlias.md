#Get-MPToolManagementPackReferenceAlias
Gets the alias of a reference management pack in a specific management pack.

###Parameters
* **ManagementServerFQDN** [string] – FQDN of the management server.
* **ManagementPackName** [string] – Name of the management pack to find alias in.
* **ManagementPackReferenceName** [string] – Name of the management pack to get the alias for.

###Example 
Gets the management pack alias for Contoso.Library in the Contoso.Monitoring Management Pack
```PowerShell
Get-MPToolManagementPackReferenceAlias -ManagementServerFQDN "scom01.contoso.com" `
-ManagementPackName "Contoso.Monitoring" `
-ManagementPackReferenceName "Contoso.Library"
```
