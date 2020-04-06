# New-MPToolManagementPack
Creates a new empty management pack in SCOM. 
Returns an object of [Microsoft.EnterpriseManagement.Configuration.ManagementPack]

### Parameters
* **ManagementServerFQDN** [string] – FQDN of the management server.
* **ManagementPackName** [string] – Name of the new management pack.
* **ManagementPackDescription** [string] – Description of the new management pack.
* **ManagementPackDisplayName** [string] – (Optional) Display Name of the new management pack.

###Example 
Creates a new management pack with the name Contoso.Monitoring, Description and DisplayName.
```PowerShell
New-MPToolManagementPack -ManagementServerFQDN "scom01.contoso.com" `
-ManagementPackName "Contoso.Monitoring" `
-ManagementPackDisplayName "Contoso Monitoring" `
-ManagementPackDescription "This is a Contoso Monitoring MP"
```