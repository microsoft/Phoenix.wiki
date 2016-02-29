# Azure Pack Connector (Phoenix)

# Known Issues

## Installation may fail when using SQL cluster

**ISSUE:**
The installer may not be able to create database files on a backend SQL cluster.

**WORKAROUND:**
Manually create the databases using the supplied DACPAC files. Additionally, you will need to create a SQL user and grant DBO permissions on necessary databases to be used in the connection strings in C:\inetpub\MgmtSvc-CmpWapExtension\web.config and C:\Program Files (x86)\Compute Management Pack\MSIT\CmpWorkerService\CmpWorkerService.exe.config

## ASP.NET Error in Application Log, 400 status code in Azure Pack portal.

**ISSUE:**
In certain cases, a DLL conflict may cause an incorrect version of System.Net.Http.Formatting.dll to be compiled into the installer resulting in a YSOD and error message in the Application log.

**WORKAROUND:**
Copy the appropriate version of System.Net.Http.Formatting.dll from the C:\Phoenix\Packages\Microsoft.AspNet.WebApi.Client.5.2.3\lib\net45 folder into the C:\inetpub\MgmtSvc-CmpWapExtension\bin folder of your Azure Pack Connector installation and recycle the application pool.

## Shutting down a VM may cause the IP address to change. 

**ISSUE:**
The CMP Service stores the initial IP at deployment time only. After a subsequent boot of the VM, the IP address may change. Attempting an RDP connection to the VM from the tenant portal may result in an RDP file using the IP granted at deployment time, instead of the new IP address, causing the connection to fail.

**WORKAROUND:**
Update the IP address of the VM in the AddressFromVM column of the CMPWAP_DB.dbo.CmpRequests table.

# FAQ's

## Security Certificates

Azure Pack Connector requires a X.509 certificate for encryption and SSL purposes. These can be self-signed, public, or generated from enterprise PKI.