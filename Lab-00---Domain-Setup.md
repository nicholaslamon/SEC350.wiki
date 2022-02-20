### No idea why I don't have this written down somewhere...

On your Management server, Select "Add Roles and features" and select the `Active Directory Domain Services` and `DNS Server`, let them install. Promote the server to a Domain Controller, and then in the new popup, select the `new forest` option and enter the domain name.

Click thru the rest, and you're done!

# Uh, here's a powershell script that will do it all for you

##############################################

####Windows PowerShell script for AD DS Deployment####

##############################################

Import-Module ADDSDeployment

Install-ADDSForest `

-CreateDnsDelegation:$false `

-DatabasePath "C:\Windows\NTDS" `

-DomainMode "WinThreshold" `

-DomainName "VirtualGyanis.Com" `

-DomainNetbiosName "VIRTUALGYANIS" `

-ForestMode "WinThreshold" `

-InstallDns:$true `

-LogPath "C:\Windows\NTDS" `

-NoRebootOnCompletion:$false `

-SysvolPath "C:\Windows\SYSVOL" `

-Force:$true

############### End of Script ####################