# Setting up ESXI:

* Browse to HTTP://super-ipmi5.cyber.local
* Login with cncs-sysadmin (password was sent to us)

## Mount the ISO through CD-ROM Image
* Share Host = foster-synology.cyber.local
* Path = \480-share\VMware-VMvisor...
* User = 480 guest
* Password = (password)
* Click Mount
* (This did not work for me so Devin had to put a flash drive into my system that brought me to the ESXi install screen)

## Using the interface to set up ESXi
* Go to Remote Control > HTML5 > click HTML5 button
* Reboot the box and press f11 to go into bios when asked
* Pick the UEFI virtual box
* I chose the Samsung SSD to install ESXi
* Choose to overwrite and enter to continue
* root (password)

## Configure ESXi
* Press f2
* Configure network (IP = 192.168.3.15, Subnet = 255.255.255.0, Gateway = 192.168.3.250)
* Set DNS hostname to super5
* Custom DNS to cyber.local
* Apply the changes

## Test server
* https://super5.cyber.local
* Login with root (password)

## Configure server
* Delete extra storage
* New datastore (datastore2-super5)

# Setting up ISO directory, vSwitch, Portgroup, and First VM:

## Getting the ISO's we need
* Go into the larger datastore in storage and click (datastore browser)
* Click "Create Directory" and call it "isos"
* Click upload a file and browse to (\\foster-synology.cyber.local\480-SHARE\isos)
* Take both Vyos and xUbuntu

## Getting Portgroups and vSwitches
* Go to Networking
### Adding LAN and WAN
* Create a new virtual switch called "480-WAN"
* Click x on the uplink and then add
* Add a port group called "480-WAN" and tie it to the virtual WAN switch
* Repeat for 480-LAN

## Setting up first VM
* Go to Host > Virtual Machines > "Create VM"
* Create a new virtual machine > Name="480-fw5" > ESXi 6.5 > Linux > Debian 9
* Store it on datastore2
* Memory = 1024, Disk = 8GB and thin provisioned, Network adapter1 = VM Network, Network adapter2 = 480-WAN, Network adapter = 480-LAN, CD Drive = vyos isos on datastore2
* Power on the VM (Make sure in settings the ISO is "connected")

## Configuring the new Vyos VM
* vyos/vyos to login
* install image (do defaults)
* configure > delete interfaces ethernet eth0 hw-id (repeat for eth1) > commit > save
* set interfaces ethernet eth0 address dhcp > commit > save
* Power off and take a snapshot
### Setting up IP's and Gateway
* del interfaces ethernet eth0 address dhcp
* set interfaces ethernet eth0 address 192.168.3.45/24
* set interfaces ethernet eth1 address 10.0.17.2/24
* set protocols static route 0.0.0.0/0 next-hop 192.168.3.250 (gateway)
### Setting up DNS
* set system name-server 192.168.4.4
* set system name-server 192.168.4.5
* set service dns forwarding listen-address 10.0.17.2
* set service dns forwarding allow-from 10.0.17.0/24
### Setting up NAT
* set nat source rule 10 outbound-interface eth0
* set nat source rule 10 source address 10.0.17.0/24
* set nat source rule 10 translation address masquerade

# Setting up Xubuntu-wan and finishing milestone:

## Setting up Xubuntu
* Create a new VM called "xubuntu-wan" and choose linux/ubuntu (x64)
* Memory = 3072, Disk1/Disk2 = 16 GB, Network = VM Network (temporary), CD Drive = ISO File
* Start the machine and do the default configuration
* sudo apt-get install git
* git clone https://github.com/gmcyber/480share
* cd 480share
* chmod +x ubuntu-sealer.sh
* ./ubuntu-sealer.sh

## Configuring xubuntu
* Created a named sudo user (bgates17)
* Go to network connections > wired connection 1 > IPv4 Settings
* Change to manual, Ip = 10.0.17.100, Netmask = 24, Gateway/DNS = 10.0.17.2