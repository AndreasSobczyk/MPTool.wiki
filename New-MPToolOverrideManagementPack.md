#New-MPToolOverrideManagementPack
Creates a management pack for overrides of another management pack.
Returns an object of [Microsoft.EnterpriseManagement.Configuration.ManagementPack] for the override MP

###Parameters
* **ManagementServerFQDN** [string] – FQDN of the management server.
* **ManagementPackName** [string] – Name of the management pack which you want to create an override mp for.
* **ManagementPackDescription** [string] – (Optional) Description of the new override management pack.
* **ManagementPackPrefix** [string] – (Optional) Prefix for the override management pack, fx. company name.

###Example 
Creates a new management pack with the name Contoso.Monitoring, Description and DisplayName
```PowerShell
New-MPToolManagementPack -ManagementServerFQDN "scom01.contoso.com" `
-ManagementPackName "Contoso.Monitoring" `
-ManagementPackDisplayName "Contoso Monitoring" `
-ManagementPackDescription "This is a Contoso Monitoring MP"
```