##Access Denied:
``# Grant Deployment User "GrantAccessToProcessIdentity" for WebApplication
``Write-Verbose "Grant user '$($params.InstallAccount.UserName)' Access To Process Identity for '$($params.Url)'..."
``(New-Object -Type Microsoft.SharePoint.SPSite -ArgumentList $params.Url).WebApplication.GrantAccessToProcessIdentity($params.InstallAccount.UserName)
``Write-Verbose "Done."

