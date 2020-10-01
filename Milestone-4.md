# Bare Metal Provisioning using FOG:

## Setting up Centos on vCenter
* Login with administrator@vshpere.local (password)
* Pull down the CentOS7 image to datastore2
* Add a second disk with 30gb of storage. Make sure both are thin provision.
* Set the ISO and use VM Network for now
* Start the machine up and begin configuring. (Notes: Install on the first drive, select infrastructure under software, turn on network, add deployer user)
* Do a yum -y update and yum clean all and sys-unconfig
* Edit settings and change to the client device, and take a snapshot.
* Change to 480-WAN and fire the system up

## Powershell, PowerCLI, and vCenter Connection
* sudo snap install powershell --classic
* sudo snap install code --classic
* code --install-extension ms-vscode.Powershell
* pwsh
* Install-Module VMWare.PowerCLI -Scope CurrentUser
* Set-PowerCLIConfiguration -InvalidCertification Ignore
* Set-PowerCLIConfiguration -ParticipateInCeip $false -Scope User
* Connect-VIServer -Server vcenter.ben.local (User: administrator@vsphere.local)

