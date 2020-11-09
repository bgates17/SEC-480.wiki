# Milestone 8.1 Deploying a DC:
* All of my files and code can be found [here!](https://github.com/bgates17/SEC-480)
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
### Vyos Static Mapping
* Create a yml file called vyos-static-mapping and ansible_provision_8.txt for this (can be found in code)
* ansible-playbook -i ansible_provision_8.txt --ask-pass vyos-static-mapping.yml
* IP = 10.0.5.5
* MAC = 00:50:56:80:a3:7e
* You can check to see if it worked by going onto vyos and typing "show service dhcp-server"
### Start dc-blue5
* Get-VM -Name dc-blue5 | Start-VM
* ssh deployer@10.0.5.5 and check ipconfig /all to make sure everything worked
* ssh vyos@10.0.5.2 and type "tail -n 200 /var/log/messages | grep 10.0.5.5" to see the DORA packets
### Ansible Production 8
* Create ansible_production_8.txt file
* Test with "ansible domain_controller -m win_ping -i ansible_production_8.txt --ask-pass"
### Windows Networking
* Create windows-networking.yml and dhcp-to-static.ps1.j2
* Run with "ansible-playbook -i ansible_production_8.txt --ask-pass windows-networking.yml"
* Test with an ssh into 10.0.5.5 and checking "ipconfig /all"
* Ping google.com
### (If ping to google doesn't work)
* A tracert showed me that the ping was stopping at 480-fw
* Traffic wasn't being allowed out from the 10.0.5.0/24 network
* set nat source rule 20 outbound-interface eth0
* set nat source rule 20 source address 10.0.5.0/24
* set nat source rule 20 translation address masquerade
### Windows Domain
* Create windows-domain.yml
* Run it with "ansible-playbook -i ansible_production_8.txt --ask-pass windows-domain.yml"
* Test it with "ssh deployer@blue5@10.0.5.5" and do a "whoami" and "hostname"

# Milestone 8.2 Creating OU's:
## Creating Files
* Create a file called "create-ou.ps1.j2". This will be for the commands that actually make the OU's on the system using powershell
* Create a file called "create-ou.yml". This will be used as a template to send over the ps1 script made above
## Run the playbook
* ansible-playbook -i ansible_production_8.txt --ask-pass create-ou.yml
## Check the results
* Make sure everything worked correctly by using the command on the system "Get-ADObject -Filter { ObjectClass -eq 'organizationalunit' }"

# Milestone 8.3 Deploying vanhalen:
## Vanhalen Setup
### Create the VM
* Run cloner2.ps1 to deploy a linked server-2019-gui VM
### Static Map to Vyos
* Modify provision_8 to have correct "static_map_Name" of "vanhalen"
* Run "ansible-playbook -i ansible_provision_8.txt --ask-pass vyos-static-mapping.yml"
* Turn on the VM with "start-vm"
* ssh deployer@10.0.5.6 to check the ipconfig /all
* shh vyos@10.0.5.2 to check the show service dhcp-server
### Windows Networking with Static IP
* Modify provision_8 and add vanhalen with its IP and hostname to [domain_controller]
* Run ansible-playbook -i ansible_production_8.txt --ask-pass windows-networking.yml
### Joining the Domain and DNS
* Create a script called "domain-joiner.yml"
* Run the script with "ansible-playbook -i ansible_production_8.txt --ask-pass domain-joiner.yml
* Check to see if it worked by "ssh deployer@blue5.local@10.0.5.5" and "GET-ADComputer"
* Log into vanhalen "ssh deployer@blue5.local@10.0.5.6" and do a "whoami" and "hostname"

# Milestone 8.4 Win10 LTSC, Workstations 1 and 2
## Deploying VM's
* Grab the .iso file from \\foster-synology.cyber.local\ and throw it in the isos folder
* Create a new VM with the iso and call it workstation.base
* Start the VM and begin configuring it with the base configuration
* Turn off the box and create a snapshot called "Base"
* Deploy 2 wks's using cloner2
## Configuring Workstations
* Get-VM "wks-*" | Start-VM
* GetIP "wks-1"
* GetIP "wks-2"
### Domain Join the Workstations
* Add the workstations to the production_8 file
* Change the domain-joiner.yml to manage windows_workstations and change the OU path to workstations not servers
* Run "ansible-playbook -i ansible_production_8.txt --ask-pass domain-joiner.yml
* Test with "ssh deployer@blue5@10.0.5.81"
* Also test by "ssh deployer@blue5@10.0.5.5" and typing "Get-ADComputer
### Install tools onto workstations using chocolatey
* Create a script called "windows-software.yml" and configure it
* Run the script with "ansible-playbook -i ansible_production_8.txt --ask-pass windows-software.yml"
* Check to make sure everything installed by "ssh deployer@blue5@10.0.5.81" and typing "choco list --localonly"

# Milestone 8.5 Power and RDP:
## Power Script
* Create a file called power.yml and configure it
* Run "ansible-playbook -i ansible_production_8.txt --ask-pass power.yml"
* Test by going on wks and doing "powercfg -list"
## RDP Script
* Create a file called rdp.yml and configure it
* Make sure hosts are all windows boxes except dc-blue5
* ansible-playbook -i ansible_production_8.txt --ask-pass rdp.yml
* Try to RDP into one of the boxes using administrator@blue5.local