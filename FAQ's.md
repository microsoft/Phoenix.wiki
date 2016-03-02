## Security Certificates

Azure Pack Connector requires a X.509 certificate for encryption and SSL purposes. These can be self-signed, public, or generated from enterprise PKI.

## Daily Refresh Service

If a subscription exists in the CMP_DB.dbo.ServiceProviderAccounts table, the API will use it to query Azure for updated information regarding regions, operating systems, and VM sizes. This occurs when the application pool is started or recycled.

## Azure Regions

You can globally enable or disable Azure Regions by setting the IsActive flag in the CMPWAP_DB.dbo.VmOS table. Change the AzureCatalougeSyncTargetRegion setting in C:\inetput\MgmtSvc-CmpWapExtension\web.config to control which regions are populated in the table by the daily refresh service.

## Operating Systems

You can globally enable or disable Operating Systems by setting the IsActive flag in the CMPWAP_DB.dbo.AzureRegion table. Change the AzureCatalougeSyncTargetPublisher setting in C:\inetput\MgmtSvc-CmpWapExtension\web.config to control which OSes are populated in the table by the daily refresh service.

## VM Sizes

You can globally enable or disable VM Sizes by setting the IsActive flag in the CMPWAP_DB.dbo.VmSize table.
