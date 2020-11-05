# Milestone 8.1 Deploying a DC:
## Prerequisites

### Windows Core 2019 Setup
* Create a new VM called server-2019-core from the core windows server 2019 iso file
* Make sure disk is thinly provisioned
* Start the VM but make sure ISO is connected
* Change the password during setup
### Creating admin user
* net user /add deployer (password)
* net localgroup administrators deployer /add
* WMIC USERACCOUNT WHERE Name='deployer' SET PasswordExpires=FALSE
### In 'sconfig'
* Change time zone to EST
* Install all updates
* Set updates to manual
### Set up SSH for Easy Access
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType Automatic
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
* New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowershell\v1.0\powershell.exe" -PropertyType String -Force
### Finishing Touches
* Restart
* Take a snapshot called "Base"

## Tasks
### Deploying dc-blue5
* Run cloner2.ps1 and do a linked clone of 2019 core
### Getting Mac Address
* Get-VM "dc-blue5" | Get-NetworkAdapter | Select-Object Parent, Name, MacAddress
