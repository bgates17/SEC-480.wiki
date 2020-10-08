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

## PowerCLI Base VM's
* Get-VM
### Setting the variables
* $basevm = Get-VM -Name "CentOS7"
* $basevm
* $snapshot = Get-Snapshot -VM $basevm -Name "Base"
* $snapshot
* $vmhost = Get-VMHost -Name super5.cyber.local
* $vmhost
* $dstore = Get-Datastore -Name datastore2-super5
* $dstore
* $folder = Get-Folder -Name "BASE-VMS"
* $folder
### Using the variables to create linked clones
* $newvm = New-VM -Name "centOS7.base.linked" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder
### In vSphere on Base-VMS
* Clone to Virtual Machine
* Name = centos7.base, and put it in the same folder
* Take a snapshot on the new base VM and call it "Base" and then delete the linked clone
### Do the same thing for all other VMS
* Change $basevm and $snapshot variable to correct VMs and then run the same command but with the New-VM -Name

## Setting up FOG
* On CentOS7 IP = 10.0.17.5/24, Gateway = 10.0.17.2, DNS = 10.0.17.4, Domain = ben.local, hostname = fog
* On dc add PTR and A Record for fog.ben.local
* useradd ben, passwd ben, usermod -aG wheel ben
### Setting up new partition
* fdisk /dev/sdb
* n
* p
* "defaults for the rest"
* w

* fdisk -l
* mkfs.ext4 /dev/sdb1
### Edit /etc/fstab file
* nano /etc/fstab
* Type in "/dev/sdb1 (tab) /images (tab) ext4 (tab) defaults (tab) 0 0"

* mkdir /images
* mount -a
* log into named user
* mkdir foginstall
* cd foginstall/
### Download git
* sudo yum install git
### Update Firewall before installing Fog
* sudo firewall-cmd --zone=public --add-service=https --permanent
* do the same for ssh, tftp, ftp, MySQL, mountd, nfs, proxy-dhcp, and rpc-bind
### Fog install
* git clone https://github.com/fogproject/fogproject.git
* cd /fogproject/bin/
* sudo ./installfog.sh
### Fog Setup
* Browse to https://fog/fog/management
* Click Install/Update now
* Press enter on the install
* Log in with fog (password)
* Change the default password

## Capture and Deploy
* Create a linked clone of xubuntu-base and call it "xubuntu-fog-capture-target" (shown above how to do)
* Make sure to go into the new VM's setting and have it boot to BIOS on the next startup
### Create a new image on fog's server
* Call it = xubuntu.20.04-f20, OS = linux, image type = MPI (Not Resizable) single disk
### Add 66 and 67 to DHCP
* Go to dc and DHCP manager
* Go to Scope Options and add 66 (Value = 10.0.17.5) and 67 (Value = undionly.kpxe)
### Fog Target setup
* Launch the target
* Go to boot menu -> Move network boot to the top of the list and hit f10
* Do a quick registration and power the VM off after it gets back to DHCP
### Fog host capture
* Go to fog hosts and list all
* Set the host image to xubuntu
* Go to tasks, list all tasks, and click on the capture button
* Boot up the target VM again and wait for the capture
### Create a new VM
* Call the VM xubuntu-fog-deploy and give it 2 gb of ram and make sure it is on WAN and boot to bios is set
* Set it to network boot
* Deploy this time
* Type in fog credentials and pick the fog image
### Do the same for another VM
* I did the same thing for CentOS7