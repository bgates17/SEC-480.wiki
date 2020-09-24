# Setting up vCenter:
## Getting the ISO
* Go to Datastore 2 and click upload
* \\foster-synology.cyber.local\480-share\
* Mount the new ISO to xubuntu

## Setting up vCenter
* Double click on the CD file
* In terminal: cd /media/bgates17/VMware\ VCSA/
* cd vcsa-ui-installer/lin64/
* ./installer
* Click install
* Set ESXi host to: super5.cyber.local
* (Issue I had with ESXi resolution: set service DNS forwarding system)
* Set to datastore2 with thin mode
* 480-WAN, 10.0.17.3, vcenter.ben.local, 24, 10.0.17.2, 10.0.17.4
* Login to vsphere and create a new datacenter called 480-ben and add host super5.cyber.local