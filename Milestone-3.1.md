# Setting up AD:

## Starting up the ISO
* Go to datastore2 and download the Win server ISO file
* Create a new VM called server-2019-gui5, Windows 2016 or later
* Add another hard disk and make sure both are thin provisioned
* Change network to VM network and connect cd drive to the ISO

## Configuring server-2019-gui
* Go to cmd and type "sconfig"
* Set updates to manual, change the timezone to EST, and do all updates

## Adding a user (using PowerShell)
* NET USER deployer "password" /add /y /expires:never
* NET LOCALGROUP administrators deployer /add

## Setting up SSH
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType Automatic
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
* New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force
* Use Disk Cleanup

## Continue Set-Up of DC
* Set network to WAN
* Changed hostname to "dc"
* IP = 10.0.17.4, Subnet = 255.255.255.0, Gateway/DNS = 10.0.17.2

## Using PowerShell
* Add-WindowsFeature AD-Domain-Services
* Install-ADDSForest -DomainName ben.local -InstallDNS (Restart may be required before this command)
* [AD Resource](https://www.dell.com/support/article/en-us/how10253/installing-active-directory-domain-services-and-promoting-the-server-to-a-domain-controller?lang=en)
* Install-WindowsFeature DHCP -IncludeManagementTools
* netsh dhcp add securitygroups (adds admin and users groups on dhcp server)
* Restart-Service dhcpserver
* Add-DhcpServerInDC -DnsName dc.ben.local -IPAddress 10.0.17.4 (Add's DHCP to authorized list in AD)
* Add-DhcpServerv4Scope -name "dcScope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
* Set-DhcpServerv4OptionValue -DnsDomain ben.local -DnsServer 10.0.17.4
* Set-DhcpServerv4OptionValue -Router 10.0.17.2
* Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.ben.local"
* Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "ben.local" -IPv4Address "10.0.17.3"
* [DHCP Resource](https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-deploy-wps)

## Enable Remote Desktop
* Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -name "fDenyTSConnections" -value 0
* Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
* Enable remote desktop through settings

## Finalizing for Video
* On xubuntu change dns to 10.0.17.4 and domain to ben.local
* On dc add vyos A and PTR records on 10.0.17.2
* Also add xubuntu