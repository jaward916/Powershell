# PowerShell Scripts

This repository contains Windows administration and troubleshooting scripts, with several scripts specifically aimed at Epicor ERP 10 server preparation or tuning.

Most scripts make system-level changes, require elevated privileges, or use services and assemblies that are not present on every machine. Review and test a script in a non-production environment before running it.

## General use

- Run Windows PowerShell as Administrator for scripts that install features, change registry settings, manage IIS, or use protected system services.
- Match scripts to the operating system and Epicor ERP 10 environment named in their comments.
- Some scripts contain sample values or placeholders that must be replaced before use.
- Scripts do not include a common configuration framework or automated test suite.

## Script reference

| Script | Purpose | Notable prerequisites or usage |
|---|---|---|
| [`ERP10_installAppserverRoles2016.ps1`](ERP10_installAppserverRoles2016.ps1) | Installs Windows Server 2016 roles and features required for Epicor ERP 10. Also configures Windows Search to start automatically. | Run as Administrator. The script performs installation and may require a reboot. It names Epicor Help as the reason Windows Search is needed. |
| [`ERP10_InstallAppserverRoles2012Listed.ps1`](ERP10_InstallAppserverRoles2012Listed.ps1) | Lists a Windows Server 2012/R2 Epicor ERP 10 role and feature installation for preview. | Run as Administrator. The script currently includes `-WhatIf`; remove it to perform the installation. It uses `Install-WindowsFeature`. |
| [`ERP10_InstallAppServerRoles2008R2Listed.ps1`](ERP10_InstallAppServerRoles2008R2Listed.ps1) | Lists Windows Server 2008 R2 roles and features associated with Epicor ERP 10. | Run as Administrator. The script is saved in UTF-16 encoding and uses `Add-WindowsFeature`. |
| [`IIS_AppPoolManagement.ps1`](IIS_AppPoolManagement.ps1) | Runs IIS application-pool operations with `appcmd`. | The script recycles started pools, starts stopped pools, and then stops started pools in sequence. It is intended for IIS hosts and should be reviewed carefully because the final operation stops pools that were started at the start of the script. |
| [`SQL_GetLicenseKeys.ps1`](SQL_GetLicenseKeys.ps1) | Retrieves product keys for SQL Server instances and writes the results to the desktop. | Requires Microsoft SQL Server SMO assemblies. Defaults to the local computer, but the function also accepts server names, a Central Management Server, or a file of server names. Remote queries require registry access and the Remote Registry service. It writes `SQLKeys.txt` to the current user's desktop. |
| [`TestCredential.ps1`](TestCredential.ps1) | Prompts for credentials and reports whether they validate. | Uses `Get-Credential`, Windows account APIs, and domain or local-machine credential validation. Run where the target account context is reachable. The script prints `$true` or `$false` from `Test-Credential`. |
| [`Windows_TCPPortRegFix.ps1`](Windows_TCPPortRegFix.ps1) | Raises Windows ephemeral-port limits by setting `MaxUserPort` and `TcpTimedWaitDelay`. | Requires elevated privileges. The script comments indicate this was commonly used when Epicor ERP and SharePoint ran on the same server. It changes `HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters`. |
| [`Windows_HTTP2_RegHack.ps1`](Windows_HTTP2_RegHack.ps1) | Disables HTTP/2 for TLS and cleartext HTTP on Windows 2016/IIS hosts. | Requires elevated privileges. It writes `EnableHttp2Tls` and `EnableHttp2Cleartext` under `HKLM\System\CurrentControlSet\Services\HTTP\Parameters`. The code comments indicate this can address Windows IIS authentication binding issues. |
| [`Windows_DisableIESC.ps1`](Windows_DisableIESC.ps1) | Disables Internet Explorer Enhanced Security Configuration on Windows Server. | Requires elevated privileges and changes the Active Setup registry component for the current server. |
| [`Windows_GetDomainDN.ps1`](Windows_GetDomainDN.ps1) | Reads the Active Directory root domain naming context. | Uses the ADSI `RootDSE` object and prints the `rootDomainNamingContext`. Run from a machine with access to an Active Directory domain. |
| [`Windows_DISM_Cleanup.ps1`](Windows_DISM_Cleanup.ps1) | Runs DISM health and component-store cleanup commands. | Designed for Windows Server boot cleanup and requires elevated privileges. Includes component cleanup with `/resetbase` and superseded package cleanup; review restart requirements and the effect on ability to uninstall superseded updates. |
| [`SelfSignedCertHack.ps1`](SelfSignedCertHack.ps1) | Installs a process-level certificate-policy class that accepts HTTPS certificates. | Intended to be placed at the top of scripts that call HTTPS endpoints using self-signed certificates. It disables certificate validation, so use only in a controlled environment and prefer trusted certificates where possible. |
| [`ChocoVSTSFeed.ps1`](ChocoVSTSFeed.ps1) | Installs or upgrades Chocolatey and upgrades a package from an Azure/VSTS NuGet v2 package feed. | Requires elevation; it restarts the script through an Administrator process. Replace all placeholder package, feed, user, and PAT values before use. The PAT needs package-read rights. Do not commit a real token to the repository. |
