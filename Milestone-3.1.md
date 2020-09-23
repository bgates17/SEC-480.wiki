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

## Using PowerShell to do the rest
* Add-WindowsFeature AD-Domain-Services
* Install-ADDSForest -DomainName ben.local -InstallDNS (Restart may be required before this command)
* [Resource Used](https://www.dell.com/support/article/en-us/how10253/installing-active-directory-domain-services-and-promoting-the-server-to-a-domain-controller?lang=en)
