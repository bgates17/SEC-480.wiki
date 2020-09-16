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